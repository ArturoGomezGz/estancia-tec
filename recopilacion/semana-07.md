# Recopilación de actividades — Semana 7

**Periodo:** domingo 20 al sábado 26 de septiembre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** historial de commits, PRs e issues de los 11 repos de LetsEven. Solo even-backend tiene actividad de Arturo esta semana (los otros 10 repos: 0 commits suyos en el periodo).
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Semana de mucha actividad, toda en even-backend, en tres frentes: (1) cierre de hallazgos de DevOps (#337 apagado ordenado, #338 rate limiting) y dos fixes de observabilidad (#396, #397); (2) documentación automática de la API con OpenAPI (#416: 356 rutas, generada desde zod y comentarios) y, a partir de ella, detección y reporte de 6 issues de seguridad por rutas sin autenticación (#419–#424); (3) arranque de la validación de entradas con zod en modo `observar` (>330 rutas con `validate()`; el PR #433 las reúne en 370 y se mergeó el domingo 27, ya semana 8).

Cifras: 103 commits propios (reparto hora de México: lun 5, mié 15, jue 60, vie 23), 5 PRs mergeados en la semana (#396, #397, #402, #403, #416), 6 issues de seguridad creados (#419–#424), ~40 commits de esquemas + ~40 de montaje de `validate()`.

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 21 | Merge de #396 (`/health/supabase` respondía 200 siempre porque desestructuraba campos que supabase-js no devuelve; ahora detecta errores reales, handler extraído a `healthController.js`, 4 pruebas) y #397 (loguear el error de `verifyToken` en Clerk main/partners portal, sin exponer el token; 8 pruebas). Ambos PRs se abrieron el 17 sep. | PR #396, #397; commit 88f53f7; issues #394, #395 |
| Lun 21 | Rate limiting propio en endpoints públicos (#338): `express-rate-limit` con tres niveles (auth 10/15 min, cobro 20/min por IP+invitado, base 120/min), configurable por variables de entorno, con aviso en log si una variable es inválida y `.env.template.rate-limiting`. | PR #402; commits 979cb1f, a2a4cb4, 1396fd6 |
| Lun 21 | Red de seguridad del proceso (#337): handlers de `uncaughtException`/`unhandledRejection`, apagado ordenado ante SIGTERM/SIGINT (cierra HTTP, Socket.IO y cron jobs, con timeout forzado), 4 pruebas, y `.nvmrc`/`engines` fijando Node. | PR #403; commit 104d2d5 |
| Mié 23 | Merge de #402 (con ajuste de Leo: `trust proxy` para la IP real detrás de Railway) y #403. **Incidente:** tras el merge de #403 producción quedó en bucle de `CRASHED`: fijé Node 20 y `@supabase/realtime-js` exige Node 22+; el CI no lo detectó porque los tests no crean el cliente real de Supabase. Leo lo corrigió ~12 min después pasando a Node 22. | PR #403, #402, #417 (fix); commits d4c7c8d, 12e2507 |
| Mié 23 | Documentación OpenAPI de la API (sobre el setup de swagger-jsdoc de Leo): schemas generados desde los esquemas de zod (`z.toJSONSchema()` nativo de zod v4, sin dependencia nueva) para flexBill y pagos (#332); codemod que convirtió comentarios existentes a bloques `@openapi` en los 47 archivos de rutas; resúmenes escritos a mano en 7 archivos; luego documenté las 15 rutas de pagos pendientes, menú, impresoras, imágenes/vouchers/tickets y el 401 en 242 rutas con credencial. Resultado: 356 paths, spec OpenAPI 3.0 válido, 1416 pruebas en verde. | PR #416 (mergeado vie 25); commits 7a49e0c, f2b82f2, f6143fb, 033e2d8, a9d2b57, e8a877b, adc82db, 9a3b2df, c48c3b6, 8f8ea5b, 7da3d69 |
| Mié 23 | Al recorrer la pila de Express listé las rutas sin autenticación (178 de 460) y abrí 6 issues de seguridad: #419 (admin/debug de eCartPay: listar y borrar clientes), #420 (cambiar el proveedor de cobro de un restaurante), #421 (leer/modificar cualquier usuario), #422 (CRUD de menú y precios sin auth + RLS abierta), #423 (34 rutas de POS e impresoras), #424 (~117 rutas por clasificar). Corregí #423 el 24 sep tras revisar los frontends (no todas las rutas debían protegerse con `adminPortalAuth`). | issues #419–#424 |
| Mié 23 – Jue 24 | `validate()` expone esquemas, modo y ruta; la documentación OpenAPI de cada petición sale de su `validate()` (una sola fuente). | commits 60d9be3, 48ec9b0 |
| Jue 24 | Definí orquestador (opus) y desarrollador (sonnet) como agentes y el inventario `docs/04-zod-entradas-pendientes.md` de rutas sin `validate()`; con eso fui subiendo esquemas de zod en modo `observar` por lotes (Tap & Pay, Room Service, Pick & Go, carrito, auth, reviews, usuarios, facturación, POS, kitchen, campaigns, admin-portal y main-portal), cada esquema contrastado con el corpus real de peticiones de los frontends. ~60 commits ese día. Corrección: `items[]` de Pick & Go según su llamador real. | commits 8e0f0d3, f3f9a9d, 88ce848 y serie `feat(validacion)` |
| Vie 25 | Lotes 4 y 5: GETs con solo query y solo params (comensal, main-portal, super-admin, admin-portal, POS, impresoras, tap-order/room-order/tap-pay) y esquema del cuerpo de `PUT /payment-providers/client/:clientId`. Total de la semana: >330 rutas con `validate()` en `observar` (no rechaza nada todavía). | commits 024ecad…282934a; PR #433 (mergeado dom 27) |
| Vie 25 | Merge de #416 (documentación OpenAPI). | PR #416 |

## 3. Decisiones técnicas

- **Rate limit con tres niveles y store en memoria:** el servicio corre en una sola instancia (sin Redis); límites por IP+invitado en cobro para no compartir cupo detrás de un mismo NAT; desactivado en `NODE_ENV=test`. Se dejó fuera extender el patrón de caché a POS/proveedor de pago (pieza más grande).
- **Apagado ordenado en módulo aparte (`gracefulShutdown.js`)** para probarlo sin puerto real ni matar el proceso de test.
- **OpenAPI desde zod:** el mismo objeto que valida la petición la documenta, con `z.toJSONSchema()` nativo (sin librería nueva) y un codemod sobre comentarios existentes en vez de reescribir a mano las 47 archivos.
- **Salidas de la API como documentación estática** (decidido después, #439) en vez de `validate()` de respuesta: rechazar la propia respuesta por un desajuste de docs invierte el riesgo que `observar` evita. *(Decisión de la semana 8; mencionar solo si Arturo quiere.)*
- **Zod en modo `observar` antes de `exigir`:** registra lo que rechazaría pero no rechaza; se revisan logs y luego ruta por ruta se pasa a exigir.
- **Issues de seguridad con alcance acotado:** #423 corregido el 24 sep (solo las rutas que llama el admin portal llevan `adminPortalAuth`; `agent-status` y `attempt-order` quedan para decisión aparte porque las llaman los frontends de comensal).
- **Corregir hacia adelante (#417) en vez de revertir #403:** el apagado ordenado no tenía relación con el fallo, solo la versión fijada.

## 4. Contexto del equipo (misma semana)

Desarrollo de Leo García (leo-garcia-xquisito) y Fabián de la Cruz en even-backend (los demás repos no se revisaron a detalle):
- Seguridad de base de datos: revocar EXECUTE de RPCs SECURITY DEFINER, bloquear el schema `public` a `service_role`, split de clientes Supabase (service_role para datos, anon solo auth), cifrado en reposo (AES-256-GCM) de credenciales POS (#404–#408, #425–#431).
- eCartPay webhook: diagnóstico de cabeceras, corrección de la firma y de la unidad del timestamp (ms), dedupe de reintentos (#409–#414); TK-0085 doble cobro (#415); dejar de loguear llaves de eCartPay en claro.
- OpenAPI: setup inicial con swagger-jsdoc (Leo, 22 sep); fix de Node 22 (#417); gitleaks + ZAP pasivo (#418); enlaces de Even Crew 1.17.5 (#401).
- Sin commits propios de Arturo en los otros 10 repos de la org.

## 5. Evidencias

- Repo: https://github.com/LetsEven/even-backend
- PRs mergeados esta semana: [#396](https://github.com/LetsEven/even-backend/pull/396) · [#397](https://github.com/LetsEven/even-backend/pull/397) · [#402](https://github.com/LetsEven/even-backend/pull/402) · [#403](https://github.com/LetsEven/even-backend/pull/403) · [#416](https://github.com/LetsEven/even-backend/pull/416). Relacionados fuera del periodo: [#433](https://github.com/LetsEven/even-backend/pull/433) (zod, 27 sep), [#417](https://github.com/LetsEven/even-backend/pull/417) (fix Node 22, de Leo).
- Issues creados (23 sep): [#419](https://github.com/LetsEven/even-backend/issues/419) · [#420](https://github.com/LetsEven/even-backend/issues/420) · [#421](https://github.com/LetsEven/even-backend/issues/421) · [#422](https://github.com/LetsEven/even-backend/issues/422) · [#423](https://github.com/LetsEven/even-backend/issues/423) · [#424](https://github.com/LetsEven/even-backend/issues/424). (#435 se creó el 27 sep, semana 8.)
- Commits clave: 88f53f7, 979cb1f, 104d2d5, 7a49e0c, 7da3d69, 8e0f0d3, 60d9be3, 282934a.

## 6. Notas y pendientes

- **Para que Arturo confirme:** (a) los aprendizajes del reporte son borrador basado en commits/PRs; (b) si quiere o no mencionar el incidente de Node 20 en el reporte (está en Aprendizajes); (c) horas dedicadas.
- Los commits de Arturo aparecen con la identidad `Arturo Gomez` (cuenta ArturoGomezGz) y los PRs con `ArturoGomezDTF`; ambas cuentas se consideraron suyas, como en la semana 3.
- Muchos PRs/commits de la semana traen coautoría de Claude (`Generated with Claude Code`), y el trabajo de zod se hizo con agentes (orquestador/desarrollador).
- Recuento del reparto de commits por día usa hora de México (UTC-6). Lun 21: 5 · Mié 23: 15 · Jue 24: 60 · Vie 25: 23. Sin commits suyos mar 22 ni sáb 26.
- Mapeo de semanas: sem 1 = 9–15 ago, así que sem 7 = 20–26 sep.
- El trabajo de zod llega a `main` el dom 27 (semana 8) con #433; en este reporte se cuenta como trabajo de la semana 7 porque los commits son del 24–25.
- Estado de #402/#403: ambos se abrieron el 21 sep y se mergearon el 23.

---
## Plantilla reutilizable (otras semanas)
1. Periodo y fuentes · 2. Resumen · 3. Actividades por día · 4. Decisiones técnicas · 5. Contexto del equipo · 6. Evidencias · 7. Notas y pendientes
