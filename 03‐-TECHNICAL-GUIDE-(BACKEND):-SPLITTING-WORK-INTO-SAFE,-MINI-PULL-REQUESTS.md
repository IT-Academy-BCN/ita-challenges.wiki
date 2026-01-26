## 🧾 INTRODUCCIÓN**

Esta guía explica **cómo trocear cualquier tarea en Mini Pull Requests** para que cada merge a `develop` sea **seguro (deploy-safe)**, fácil de revisar y no deje **código muerto**. 

Distinguimos dos casuísticas que se detallaran más adelante:

1. **PRs independientes**
2. **PRs relacionadas (stacked)**

## 🎯 OBJECTIVES 

1. **Mini PRs** (100–300 LOC, ≤6–8 files) con una sola responsabilidad.
2. **Deploy-safe**: cualquier merge a `develop` no rompe nada ni expone rutas a medias.
3. **Feature flags** obligatorios (OFF por defecto) o **API versioning** (`/v2`) para cambios breaking.
4. **Vertical slices**: contrato (DTO/OpenAPI) + caso de uso + adapter mínimo (o refactor/bugfix acotado).
5. **Compatibilidad** en API y DB: cambios **additive**; migraciones **expand → switch → contract**.
6. **Trazabilidad y calidad**: PR enlaza ticket y explica cómo probar; CI con lint + tests (unidad e integración) + build.





