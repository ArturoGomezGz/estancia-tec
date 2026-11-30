# Recopilación de actividades — Semana 8

**Periodo:** domingo 27 de septiembre al sábado 3 de octubre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** commits, PRs e issues de los 11 repos de LetsEven. Solo even-backend tiene commits propios en la semana (merges de PR); además hay PRs abiertos el 2 oct en main-portal y admin-portal. No hubo actividad el sábado 3.
**Estado:** borrador de notas (no es el reporte final). No se revisó la actividad del resto del equipo en esta semana.

---

## 1. Resumen

Arturo cerró la rama `docs/openapi` de even-backend: documentación automática de la API (OpenAPI generado desde bloques `@openapi` y esquemas de zod) con validación de entradas en modo `observar` en 370 rutas y esquemas de salida de ~431 rutas. El PR integrador #436 (209 commits, +60,952 / −874 líneas, 289 archivos) se mergeó a `main` el 1 oct. Durante el cierre encontró defectos reales (escritura libre en `users`, query en camelCase, fuga de la llave de Facturapi). El 2 oct pasó de documentar a corregir seguridad: abrió el issue #450 y los PRs #451–#454 más dos PRs de frontend (se mergearon el 5 oct, ya fuera de la semana).

Cifras: 7 PRs mergeados en la semana (#433, #436, #439, #440, #442, #443, #444), 1 PR cerrado y reemplazado (#434), 4 PRs de seguridad abiertos el 2 oct (#451–#454) + 2 de frontend (admin-portal #52, main-portal #36), 2 issues creados (#435, #450).

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Dom 27 | Esquemas de zod en modo `observar` montados en 370 rutas (lotes 1–5), sin rechazar nada todavía; rutas muertas/duplicadas (#419, #422, #423) sin esquema. Mergeado el mismo día. | PR #433 |
| Dom 27 | Checklist de lo que falta para cerrar la documentación/validación (`docs/05-pendientes-cierre-openapi.md`) como PR en borrador para discutirlo; #434 se cerró y se reabrió como #436. | PRs #434, #436 |
| Dom 27 | Issue con dos bugs detectados armando esquemas: el chat de soporte de comensal exige rol admin y `tap-pay/dashboard/metrics` llega en camelCase y el backend lo lee en snake_case. | Issue #435 |
| Lun 28 | Esquemas de salida de ~431 rutas como documentación estática (sin middleware ni cambio en runtime); ~25 códigos de estado corregidos de 200 a 201; 61 rutas de #419–#423 ocultas de la spec publicada hasta resolver su issue. 213 suites / 4,936 pruebas en verde. Documentó hallazgos (fuga de `facturapi_api_key`, `syncToken` en claro, posible 500 por tipo de columna en una RPC, valores que violan un CHECK). | PR #439 |
| Mar 29 | Corrección de hallazgos sueltos: lista blanca de columnas editables en `PUT /api/users/:clerkUserId` (antes escribía cualquier clave del body) y `tap-pay/dashboard/metrics` acepta camelCase. | PR #440 |
| Mar 29 – Mié 30 | Corpus real de peticiones de main-portal (con super-admin), partners-portal y admin-portal: 66 entradas nuevas medidas contra el código de los frontends (corpus de 218 a 284); dos esquemas que rechazaban tráfico legítimo se corrigieron. | PR #442 |
| Mié 30 | Integración de `main` en `docs/openapi` resolviendo conflictos y documentación de la ruta nueva `PUT /api/cart/items/:id` (entrada, salida y corpus); `.gitleaksignore` con 10 fingerprints de fixtures inventados para destrabar el check de Gitleaks (que también fallaba en `main`). 216 suites / 5,126 pruebas en verde. | PRs #443, #444 |
| Mié 30 – Jue 1 | PR #436 marcado listo para revisión (30 sep) y mergeado a `main` el 1 oct por LetsEven. | PR #436 |
| Vie 2 | Issue de seguridad P0: la llave live de Facturapi de cada restaurante salía en claro en respuestas de la API. Corrección en backend (columnas explícitas + saneador que devuelve `facturapi_configured`) y adaptación de admin-portal y main-portal, con orden de despliegue (frontends antes que backend). | Issue #450; PRs even-backend #454, admin-portal #52, main-portal #36 |
| Vie 2 | Seguridad de rutas públicas: `payment-providers/client/:clientId` exige sesión y dueño (#420, PR #451); eliminación de las rutas admin/debug de clientes de eCartPay sin autenticación, que nadie llamaba (#419, PR #452); auth y propiedad en `/api/users/*` (#421, PR #453, en borrador hasta que 4 frontends manden token; se descubrió que `order-history` devolvía transacciones de todos los usuarios). | PRs #451, #452, #453 (mergeados 5 oct) |

## 3. Decisiones técnicas

- **Esquemas de entrada en modo `observar` primero:** valida y registra lo que rechazaría sin rechazar; se revisan días de logs antes de pasar cada ruta a `exigir` (evita repetir un incidente previo, #377).
- **Salidas como documentación estática, sin middleware de respuesta:** cero cambio de comportamiento en runtime y diff de rutas/controllers solo de comentarios.
- **Ocultar 61 rutas de #419–#423 de la spec publicada** (decisión del 28 sep) en vez de documentarlas: tienen un defecto de seguridad abierto y publicarlas sería publicar como contrato algo que va a cambiar; la documentación se conserva en el código con un test que evita que la lista se desincronice.
- **Corpus real de los frontends** en vez de esquemas escritos solo leyendo el controller, porque sin él pasar a `exigir` rechazaría tráfico legítimo.
- **Acordado no resolver los issues de seguridad antes de mergear la documentación;** se resolvieron justo después (vie 2).
- **Eliminar en vez de proteger** las rutas admin/debug de eCartPay (#419): ningún frontend las llamaba.
- **Orden de despliegue en #450:** frontends compatibles con ambos backends primero, backend después, para no romper portales; mismo criterio de PR en borrador para #453 hasta que los 4 frontends manden token.
- **Ignorar por fingerprint y no por ruta** en Gitleaks para no esconder un secreto real futuro.
- **Pendiente de decisión de producto:** qué agente atiende el chat de soporte de comensal (#435 bug 1); no se abrió a comensales porque el agente actual es el de administración.

## 4. Contexto del equipo (misma semana)

No se recopiló en esta pasada. `main` recibió #432, #437, #438 y #441 de otros desarrolladores antes del 30 sep (incluye `PUT /api/cart/items/:id` y limitadores de rate de los agentes de IA).

## 5. Evidencias

- Repo: https://github.com/LetsEven/even-backend
- PRs mergeados en la semana: [#433](https://github.com/LetsEven/even-backend/pull/433) · [#436](https://github.com/LetsEven/even-backend/pull/436) · [#439](https://github.com/LetsEven/even-backend/pull/439) · [#440](https://github.com/LetsEven/even-backend/pull/440) · [#442](https://github.com/LetsEven/even-backend/pull/442) · [#443](https://github.com/LetsEven/even-backend/pull/443) · [#444](https://github.com/LetsEven/even-backend/pull/444)
- PRs abiertos el 2 oct (mergeados 5 oct): [#451](https://github.com/LetsEven/even-backend/pull/451) · [#452](https://github.com/LetsEven/even-backend/pull/452) · [#453](https://github.com/LetsEven/even-backend/pull/453) · [#454](https://github.com/LetsEven/even-backend/pull/454) · [admin-portal#52](https://github.com/LetsEven/admin-portal/pull/52) · [main-portal#36](https://github.com/LetsEven/main-portal/pull/36)
- Issues creados: [#435](https://github.com/LetsEven/even-backend/issues/435) (27 sep), [#450](https://github.com/LetsEven/even-backend/issues/450) (2 oct).
- Commits de merge: 5cb2984 (#433), 9e2bc52 (#439), 56d992f (#440), 6aa831c (#442), 0ae5306 (#443), 88afd48 (#444).

## 6. Notas y pendientes

- Los commits de la semana en la rama principal son merges de PR; el trabajo fino está dentro de los PRs (#436 solo suma 209 commits).
- Varios cuerpos de PR dicen "Generated with Claude Code": el trabajo se hizo con apoyo de Claude, igual que en semanas previas.
- El mapeo de semanas (sem 1 = 9–15 ago) es una interpretación. Las horas por semana no salen de GitHub.
- Los aprendizajes del reporte son borrador basado en los PRs; Arturo debe corregirlos con sus palabras.
