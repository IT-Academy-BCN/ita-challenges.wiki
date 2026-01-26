**🧾 INTRODUCCIÓN**

Esta guía explica **cómo trocear cualquier tarea en Mini Pull Requests** para que cada merge a `develop` sea **seguro (deploy-safe)**, fácil de revisar y no deje **código muerto**. Distinguimos dos casuísticas —**PRs independientes** y **PRs relacionadas (stacked)**— y usamos **feature flags (OFF por defecto)** o **versionado** para evitar exponer funcionalidades a medias. Es válida **hoy** (único entorno `develop`) y seguirá funcionando **mañana** cuando tengamos `develop`/`staging`/`main`.



