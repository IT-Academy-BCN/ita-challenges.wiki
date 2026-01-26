## 📄 INTRODUCCIÓN

Esta guía explica **cómo trocear tareas en Mini Pull Requests** para que cada merge a `develop` sea **deploy-safe**, fácil de revisar y sin **código muerto**. Distinguimos dos casuísticas:

1. **PRs independientes**
2. **PRs relacionadas (stacked)**

Usamos **feature flags** (OFF por defecto) o **versionado de API** para evitar exponer funcionalidades a medias. La guía vale **hoy** (solo `develop`) y seguirá valiendo **mañana** cuando tengamos `develop` / `staging` / `main`.

## 🎯 OBJETIVOS

1. **Mini PRs** (100–300 LOC, ≤6–8 ficheros) con una sola responsabilidad.
2. **Deploy-safe**: cualquier merge a `develop` no rompe nada ni expone rutas a medias.
3. **Vertical slices**: contrato (DTO/OpenAPI) → caso de uso → adapter mínimo (o refactor/bugfix acotado).
4. **Feature flags** obligatorios (OFF por defecto) o **versionado de API** (`/v2`) para cambios *breaking*.
5. **Compatibilidad** en API y DB: cambios **additive**; migraciones **expand → switch → contract**.
6. **Trazabilidad y calidad**: PR enlaza ticket, explica cómo probar; CI con lint + tests (unidad e integración) + build.

## 🧩 CONTEXTO & CASUÍSTICAS

Este repo es una **API REST** sin terceros. Nuestro trabajo típico:
- Nuevos endpoints
- Refactors de endpoints
- Cambios de modelo/DB compatibles

Trabajamos con dos tipos de PR:

**1) PRs independientes**  
- Funcionan solas y apuntan a `develop`.  
- Úsalas para bugfixes, índices, refactors internos o ajustes compatibles de contrato/DB.

**2) PRs relacionadas (stacked)**  
- Forman una pila secuencial; cada PR apunta a la anterior.  
- Úsalas para trabajo **secuencial** (p. ej., nuevo endpoint en 2–3 pasos).  
- Regla: si hoy se mergea la PR #1, `develop` sigue estable y sin rutas a medias.





