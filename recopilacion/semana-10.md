# Recopilación de actividades — Semana 10

**Periodo:** domingo 11 al sábado 17 de octubre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** PRs (búsqueda `author:ArturoGomezDTF`) y historial de commits de even-backend; PRs de admin-portal y even-crew. Fechas en hora de México (UTC-6). No se encontraron issues creados por Arturo esta semana.
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Semana dedicada a la integración de Even con el POS PoloTab. Hubo 22 PRs abiertos con la cuenta de Arturo (10 en even-backend mergeados, 2 más de backend abiertos el viernes y mergeados el 19 oct, 8 en admin-portal y 2 en even-crew); 20 se mergearon dentro de la semana. Casi todos los PRs vienen de sesiones de Claude Code dirigidas por Arturo (rama `claude/project-thread-*`, texto "Requested by Arturo"); los únicos commits propios de Arturo en even-backend son 9 merge commits. En el reporte conviene presentarlo como trabajo dirigido, revisado y mergeado por Arturo con asistencia de IA.

Dos bloques: (1) sincronización de menú Even ↔ PoloTab (mar 13) y (2) cuadre de pagos Tap & Pay / POS (vie 16).

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 12 | Pruebas en vivo en dev de la sincronización de menú; las reproducciones (H16, N1, N2, N5, N7, N8) alimentaron el PR #478. | cuerpo de PR #478 |
| Mar 13 | Sincronización de menú Even ↔ PoloTab: "Traer" ya no duplica productos repetidos en varias categorías, no borra la clasificación de secciones, compara `custom_fields` por contenido; "Enviar" ahora reporta fallos y manda la clasificación (bebidas) y limpia productos huérfanos. | PR #478 |
| Mar 13 | "Traer" borra en Even lo borrado en PoloTab y nuevo endpoint `POST /branch/:id/sync-menu` (traer + enviar bajo un mismo candado). Borrar un platillo en Even lo borra también en PoloTab (best-effort); fix de `credentials_schema` al borrar. | backend #479, #480, #481 |
| Mar 13 | Interfaz en admin-portal: opción "Sincronizar", menú Sync POS (portal para que no se recorte, primera opción, icono, etiqueta), badge "SIN POS" que se actualiza, aviso al borrar un platillo vinculado. | admin-portal #59–#65 |
| Mar 13 – Mié 14 | even-crew: fix de login de Clerk en navegador (400 Origin/Authorization fuera de Tauri). admin-portal: acciones del encabezado de Menú sin encimarse en pantallas angostas (verificado con Playwright en 9 anchos). | crew #1; admin-portal #67 |
| Mié 14 | even-crew: en tap-pay aplicar el pago antes de registrar la transacción (evita movimiento sin pago). Mergeado el vie 16. | crew #2 |
| Vie 16 | Tap & Pay: `get_tap_pay_order_by_id` devolvía 500 (RPC con `table_number integer`, columna ya `text`); se lee la orden en código sin tocar migraciones. | backend #484 |
| Vie 16 | PoloTab: no re-ofrecer cuentas saldadas ni acumular pagos (una orden llegó a 6 pagos, $300 sobre $50). Órdenes pagadas que nunca llegan al POS quedan registradas para reintento; propina de partes divididas ya no consume el saldo ni se manda doble al POS. | backend #485, #486 |
| Vie 16 | Descuento por platillo viaja a PoloTab (Even cobraba $8, PoloTab registraba $10); reintentos espaciados 0/5/15/60/180 min; endpoint para cerrar una orden en el POS desde el portal; finalizar la orden al cubrir el total en Tap & Pay. | backend #487, #488, #489 |
| Vie 16 (noche) | Abiertos: FlexBill abre el check sin id `"undefined"` y los logs ya no publican el token del POS (#495); referencia de pago de Tap & Pay (D-29) y reintento de pagos fallidos (D-28) (#496). Mergeados el lun 19. | backend #495, #496 |

Sin actividad de Arturo: domingo 11, jueves 15 y sábado 17.

## 3. Decisiones técnicas

- **Corregir en código y no con migración** (#484): el RPC `get_tap_pay_order_by_id` quedó con el tipo viejo tras una migración que olvidó redefinirlo; se evitó tocar migraciones "por ahora" y se documentó que lo esperado es recrear el RPC con `table_number text` y volver a `rpc`.
- **Borrado en el POS best-effort** (#480): si PoloTab falla, el platillo se borra igual en Even y la respuesta reporta `pos.failed`; se borra primero en el POS porque la cascada elimina el mapeo del que sale el id.
- **No borrar si hay duda** (#479): categoría borrada = falta en `allGroupIds`; si la consulta falla devuelve `null` y no se borra nada; si otra sucursal usa la sección, solo se desvincula.
- **Reintentos con espera creciente** (#487): intervalo fijo de 2 min × 5 intentos dejaba órdenes en `failed_max_retries` tras una caída de 3 h; ahora 0/5/15/60/180 min.
- **Pago fallido deja la fila en `payment_failed`** (#496) para que el job de reconciliación la reintente reutilizando el folio y sin riesgo de pago doble (`applyTender` no anexa a orden saldada).
- **Cierre de orden solo en PoloTab** (#489): en otros POS `closeOrder` es otro `applyTender` (doble pago).
- **Orden de operaciones en crew** (crew #2): en tap-pay aplicar el pago y luego registrar; en Flex Bill se conserva el orden porque el backend recalcula la comisión.
- **Seguridad:** se dejó de loguear el Bearer del POS (#495); anotado que conviene rotar el token.

## 4. Contexto del equipo (misma semana)

- Leo García: add-ons ligados enviados a Soft Restaurant (#475), dedupe de consulta en `/complete` (#476), fix de Google Pay (redirectUrl), `table_service` a PoloTab.
- Fabián de la Cruz: TK-0084 verificación de pago al confirmar, TK-0086, promociones con usos múltiples/ilimitados (#490).
- Sin actividad en el rango: even-flexbill, even-pick-and-go, even-tap-order-pay, even-room-service, even-tap-and-pay, main-portal, partners-portal, even-agent.

## 5. Evidencias

- Backend: [#478](https://github.com/LetsEven/even-backend/pull/478) · [#479](https://github.com/LetsEven/even-backend/pull/479) · [#480](https://github.com/LetsEven/even-backend/pull/480) · [#481](https://github.com/LetsEven/even-backend/pull/481) · [#484](https://github.com/LetsEven/even-backend/pull/484) · [#485](https://github.com/LetsEven/even-backend/pull/485) · [#486](https://github.com/LetsEven/even-backend/pull/486) · [#487](https://github.com/LetsEven/even-backend/pull/487) · [#488](https://github.com/LetsEven/even-backend/pull/488) · [#489](https://github.com/LetsEven/even-backend/pull/489) · [#495](https://github.com/LetsEven/even-backend/pull/495) · [#496](https://github.com/LetsEven/even-backend/pull/496)
- admin-portal: #59, #60, #61, #62, #63, #64, #65, #67 · even-crew: #1, #2
- Merge commits propios (backend): 0581e75, a76d113, d0813e3, 8236846, c09a754, b1870f9, d808c96, eade05d, c232347

## 6. Notas y pendientes

- La mayor parte del código la generaron sesiones de Claude Code; Arturo dirigió y mergeó. Confirmar con Arturo cómo quiere redactar su participación.
- Aprendizajes del reporte están inferidos de PRs/commits: **requieren revisión de Arturo**.
- Horas dedicadas: no salen de GitHub.
