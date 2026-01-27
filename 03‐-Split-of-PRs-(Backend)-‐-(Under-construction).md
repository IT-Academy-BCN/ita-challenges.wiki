## 📄 INTRODUCCIÓN

Esta guía explica **cómo trocear tareas en Mini Pull Requests** para que cada merge a `develop` sea **deploy-safe**, fácil de revisar y sin **código muerto**. Distinguimos dos casuísticas:

1. **PRs independientes**
2. **PRs relacionadas (stacked)**

Para evitar exponer funcionalidades a medias:
- **Hoy** (sin feature flags): usamos **contract-first** y/o devolvemos **501** en [1/3] (o **stub funcional** si FE está bloqueado).
- **Mañana** (cuando dispongamos de feature flags): las usaremos **OFF por defecto** para desarrollar de forma incremental sin exponer la feature.

## 🎯 OBJETIVOS

1. **Mini PRs** (100–300 LOC, ≤6–8 ficheros) con una sola responsabilidad.
2. **Deploy-safe**: cualquier merge a `develop` no rompe nada ni expone rutas a medias.
3. **Vertical slices**: contrato (DTO/OpenAPI) → caso de uso → adapter mínimo (o refactor/bugfix acotado).
4. **Feature flags** obligatorios (OFF por defecto) o **versionado de API** (`/v2`) para cambios *breaking*.
5. **Compatibilidad** en API y DB: cambios **additive**; migraciones **expand → switch → contract**.
6. **Trazabilidad y calidad**: PR enlaza ticket, explica cómo probar; CI con lint + tests (unidad e integración) + build.

## 🧩 CONTEXTO & CASUÍSTICAS

En esta guía nos centraremos en los dos casos que más hacemos hoy:

1) **Nuevos endpoints**
2) **Refactor de endpoints existentes**

Si más adelante detectamos otros tipos de cambio (migraciones de DB complejas, performance, etc.), los añadiremos como anexo.

Trabajamos con dos tipos de PR:

**1) PRs independientes**  
- Funcionan solas y apuntan a `develop`.  
- Úsalas para bugfixes, índices, refactors internos o ajustes compatibles de contrato/DB.

**2) PRs relacionadas (stacked)**  
- Forman una pila secuencial; cada PR apunta a la anterior.  
- Úsalas para trabajo **secuencial** (p. ej., nuevo endpoint en 2–3 pasos).  
- Regla: si hoy se mergea la PR #1, `develop` sigue estable y sin rutas a medias.

🌍 ENTORNOS (HOY → MAÑANA)

**Hoy**
- Único entorno: `develop`.
- No tenemos feature flags: aplicamos **contract-first + PRs stacked** y, si hace falta, **501 vs stub funcional** según el bloqueo del FE.

**Mañana (AWS)**
- `develop` → Develop, `main` → Staging; promoción a Prod por tag/release.
- Aquí sí podremos añadir **feature flags por entorno** (OFF por defecto).

## 🧪 EJEMPLOS INTRODUCTORIOS (rápidos)

NOTA: La **Issue es la tarea** del kanban de GitHub.

### PRs independientes (cambio compatible)
**Issue:** #210 — CHALLENGES – GET /itachallenge/api/v1/challenge/challenges/{challengeId} debe devolver 404 si no existe
**Rama:** `fix/210-get-by-id-404`  
**Título PR:** `fix: #210 GET /challenges/{id} devuelve 404 si no existe`

**Alcance (1 PR):**
- Ajustar caso de uso: si no existe, lanzar `NotFoundException`.
- Mapear `NotFoundException` → **404** con `@ControllerAdvice`.
- Tests: **integración (WebTestClient) obligatoria**; **unitarios** solo si se modifica la lógica del service o el mapeo global de errores.

**Deploy-safe:** sin endpoints nuevos ni cambios de contrato/DB.

---

### PRs relacionadas (stacked) — nuevo endpoint

**Issue:** `#123` — FAVORITES – crear `POST /itachallenge/api/v1/challenge/favorites/{challengeId}`

**Pila de PRs y nombres:**

1) **[1/3]**  
   - **Rama:** `feat/123-01-favorite-setup`  
   - **Título PR:** `[1/3] #123 Favorites — setup y contrato`  
   - **Alcance:**  
     - Contrato (OpenAPI/DTO si aplica).  
     - Controller **stub** (sin lógica real) y **sin exponer funcionalidad al usuario**.  
     - **Test de integración**: confirma que el endpoint **no está operativo** todavía (deploy-safe).

2) **[2/3]**  
   - **Rama:** `feat/123-02-happy-path`  
   - **Título PR:** `[2/3] #123 Favorites — happy path vertical (stub repo)`  
   - **Alcance:**  
     - Caso de uso + **adapter stub** (in-memory) para flujo mínimo.  
     - **Tests**: unidad (use case) + integración (status 201/204 y contrato HTTP).

3) **[3/3]**  
   - **Rama:** `feat/123-03-persist`  
   - **Título PR:** `[3/3] #123 Favorites — persistencia e índices`  
   - **Alcance:**  
     - Repositorio real + **índices** (**additive**).  
     - Validaciones y manejo de errores (duplicados, ids inválidos).  
     - **Tests**: repositorio + integración.

**Deploy-safe:** cada PR se puede mergear sin romper nada ni dejar la funcionalidad a medias para el usuario.

## 🔧 PROCEDIMIENTO GIT (INDISPENSABLE)

### PRs independientes
- **Base:** `develop`
- **Rama:** `<type>/<ISSUE>-<slug>` → ej. `fix/210-get-by-id-404`
- **Título PR:** `<type>: #<ISSUE> <resumen>` → ej. `fix: #210 GET ... 404`
- **Reglas:** CI verde; descripción con `curl` y plan de rollback.

### PRs relacionadas (stacked)
1) Abre **[1/N]** desde `develop`  
   - **Rama:** `feat/<ISSUE>-01-<slug>` → ej. `feat/123-01-favorite-setup`  
   - **Título PR:** `[1/N] #<ISSUE> <resumen>`
2) Abre **[2/N]** desde la rama anterior (base = **[1/N]**)  
   - **Rama:** `feat/<ISSUE>-02-<slug>` → ej. `feat/123-02-happy-path`
3) Al mergear **[1/N]**  
   - Cambia la base de **[2/N]** a `develop`, `git rebase`, `git push --force-with-lease`.

- **Títulos PR (stack):** `[N/M] #<ISSUE> <resumen>` → ej. `[2/3] #123 Favorites — happy path`
- **Naming recomendado:** `feat/<ISSUE>-01-setup`, `feat/<ISSUE>-02-happy-path`, `feat/<ISSUE>-03-persist`

## 🧪 EJEMPLO DETALLADO — PRs STACKED (1/3, 2/3, 3/3)
### Ejemplo que engloba POST / GET / DELETE en 3 PRs stacked

**Objetivo:** que el ejemplo sirva para **crear**, **listar** y **eliminar** (CRUD mínimo) y gestione el desbloqueo del Front.

### Endpoints del ejemplo
- `POST   /itachallenge/api/v1/challenge/favorites/{challengeId}` → añade favorito
- `GET    /itachallenge/api/v1/challenge/favorites` → lista favoritos
- `DELETE /itachallenge/api/v1/challenge/favorites/{challengeId}` → elimina favorito

---

## [0] Contract agreement (antes de empezar a implementar)
Acordar con Front:

**Status codes (mínimos):**
- POST: `201` (ok)
- GET: `200` (lista) o `204` (si vacío, según convención)
- DELETE: `204` (ok)

**Errores:**
- `400` invalid params
- `404` not found (si challenge no existe / favorito no existe)
- `409` conflict (duplicado en POST)

**DTOs:**
- Qué devuelve el GET (lista de ids o lista de objetos)

> Resultado esperado: la Issue queda con ejemplos `curl`, ejemplos JSON y reglas de status codes.

---

## ✅ Decisión en [1/3]: 501 vs Stub funcional
**Por defecto** el [1/3] es *contract-only* y devuelve **501 Not Implemented** (endpoint existe, pero aún no hay lógica).

**Excepción (cuando FE está bloqueado por integración):**
se permite un **stub funcional** (sin DB) que responda **201/200/204** con el *shape* acordado.

**Requisito si se usa stub funcional:**
- Indicarlo explícitamente en la PR: `STUB: no persistence yet`
- Listar limitaciones (sin DB, se pierde al reiniciar, validaciones mínimas, etc.)

---

## 🧱 [1/3] Contrato + endpoints + tests de contrato

**Rama:** `feat/<ISSUE>-01-favorites-contract`  
**Base:** `develop`  
**PR title:** `[1/3] #<ISSUE> Favorites — contract + endpoints`

### Qué incluye
- Añadir endpoint (POST/GET/DELETE) en el controller
- Añadir anotaciones OpenAPI (`@Operation`, `@ApiResponse`, `@Schema`)
- Añadir DTOs mínimos (si aplican)
- Añadir tests de integración para validar contrato y status codes

### Comportamiento
- **Opción A (por defecto):** devolver `501` en los 3 endpoints (contract-only)
- **Opción B (si FE está bloqueado):** stub funcional (sin DB) devolviendo `201/200/204`

### Qué valida el test (mínimo)
- POST devuelve `501` (o `201` si stub funcional)
- GET devuelve `501` (o `200/204` si stub funcional)
- DELETE devuelve `501` (o `204` si stub funcional)

---

## 🧩 [2/3] Use case + validaciones + errores principales

**Rama:** `feat/<ISSUE>-02-favorites-usecase`  
**Base:** `feat/<ISSUE>-01-favorites-contract`  
**PR title:** `[2/3] #<ISSUE> Favorites — use case + validations`

### Qué incluye

- Caso de uso real (application/service)
- Validaciones y errores:
  - POST duplicado → `409`
  - DELETE inexistente → `404`
  - parámetros inválidos → `400`
- Mantener el contrato HTTP acordado
- Tests: unitarios (si aplica) + integración (status y contrato)

> Nota: aquí todavía puede seguir sin DB, usando una interfaz de repo y una implementación temporal.

---

## 🗄️ [3/3] Persistencia real + índices + hardening

**Rama:** `feat/<ISSUE>-03-favorites-persist`  
**Base:** `feat/<ISSUE>-02-favorites-usecase`  
**PR title:** `[3/3] #<ISSUE> Favorites — persistence + indexes`

### Qué incluye

- Repositorio real (Mongo/JPA)
- Ajustes finales (errores/edge cases)
- Tests de persistencia + integración

---

## 🔁 Rebase al mergear (evitar arrastrar cambios)

Cuando se mergea `[1/3]` en `develop`, rebasea `[2/3]` contra `develop`:

```bash
git checkout feat/123-02-favorites-usecase
git fetch origin
git rebase origin/develop
git push --force-with-lease