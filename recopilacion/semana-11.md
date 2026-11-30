# Recopilación de actividades — Semana 11

**Periodo:** domingo 18 al sábado 24 de octubre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** PRs mergeados e historial de commits de los repos de LetsEven (zona horaria México, UTC-6). Con actividad: even-backend, admin-portal, even-tap-order-pay, even-flexbill. Sin actividad en la semana: even-pick-and-go, main-portal, even-room-service, even-tap-and-pay, even-crew, partners-portal, even-agent.
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Semana de actividad alta (31 PRs mergeados: 24 en even-backend, 4 en admin-portal, 2 en even-tap-order-pay, 1 en even-flexbill). El eje fue la integración de Even con el POS PoloTab, validada en vivo en el entorno dev contra un plan de casos E2E (códigos D-xx y F1/F3/F5): pagos y cierre de cuentas de FlexBill y Tap & Pay llegando al POS, sincronización de menú y modificadores, y varios huecos del flujo de pago (descuentos, órdenes de wallet, `confirmOrder` sin cobro verificado). Domingo 18 sin actividad.

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 19 | FlexBill/Tap & Pay con PoloTab: el check ya no se abre con id `"undefined"` y los logs dejan de publicar el token Bearer del POS; pagos de Tap & Pay con referencia `EVEN-<orden>` (D-29) y reintento de pagos fallidos en el POS con estado `payment_failed` (D-28); webhook de PoloTab valida `restaurantId` y soporta cuentas de Tap & Pay encima; mesas nuevas con `restaurant_id`. | PRs #495, #496, #497 |
| Lun 19 | FlexBill: se deja de guardar `pos_folio` (bigint) con el UUID de PoloTab (error 22P02, D-35); los pagos parciales y el cierre llegan a PoloTab (faltaba `credentials_schema`, D-36) y la orden se finaliza al cubrir el total. Opciones de personalización con el mismo nombre reciben cada una su id; opción nueva en campo ya subido actualiza el grupo en vez de duplicarlo. | PRs #498, #499, #502, #503, #508 |
| Lun 19 | even-flexbill: `next` 15.5.7 → 15.5.28 por 3 CVE que bloqueaban el deploy en Railway. | even-flexbill #86 |
| Lun 19 – Mar 20 | Aviso cuando un platillo sin mapeo no viaja al POS (F3-05: orden con $45.02 cobrados llegó a PoloTab con total 10, `synced` sin error). Pruebas unitarias + integración (Postgres desechable) de los reintentos de `pos_order_sync`. | PRs #513, #514 |
| Mar 20 | El cambio de precio en Even llega a PoloTab (F1-06; se probaron 4 variantes de `price` contra la API en dev). Reintento de push de modificadores reusa el grupo creado (F1-08; PoloTab no tiene DELETE de grupos). Botón desactivar/reactivar integración POS: se hizo, se revirtió a petición de Arturo y se rehízo contra la rama que despliega dev. | PRs #515–#519; admin-portal #69–#71 |
| Mié 21 | `confirmOrder` de Tap Order & Pay exigía cobro verificado (D-30): antes creaba orden `paid` sin cobro con el precio del cliente. Se retomó el PR #505 (cerrado) sobre la rama de integración. | PR #520 (cierra #506) |
| Mié 21 – Jue 22 | Reducir o borrar un platillo en FlexBill ajusta la orden de PoloTab (D-37). Descuentos: liberar si eCartPay rechaza (D-16, #509) y reservar el descuento de platillo antes de cobrar (D-17, #492). Una orden de wallet por cobro y rechazo de `baseAmount` 0 (D-34) + guard en front. Propina real y "Cargo de servicio" en pantalla (D-33). Sync de menú: mover categoría, producto repetido, cambios vinculados, secciones desde Even (F1-17/18/19/23/25) con checklist en admin-portal. | backend #522, #523, #524, #525; admin-portal #72; tap-order-pay #51, #52 |
| Vie 23 | Merge de todo lo anterior a la rama de integración. Seguimientos hallados al validar en vivo: descuento de cuenta que quedaba `used` si fallaba la reserva del de platillo; batch de FlexBill también escribía `pos_folio` con UUID; "Traer" convertía `dropdown-quantity` en `checkboxes`. Merge de `main` a `polotab-pos-integration` (7 conflictos; 263 suites, 5795 tests). | backend #527, #528, #529, #530 |

Pendiente al cierre de la semana (fuera del periodo): admin-portal #73 y tap-order-pay #56 (integración PoloTab) se cerraron el 26–27 oct.

## 3. Decisiones técnicas

- **Id de línea sin migración (D-37):** PoloTab guarda `dish_order.id` en `orderItems[].id`; se descartó reutilizar `pos_folio` (bigint) o agregar columna.
- **Revertir descuento solo ante rechazo definitivo:** 4xx de la API excepto 408/409/425/429; los fallos ambiguos (red, 5xx) no revierten para no permitir doble uso.
- **Reservar el descuento de platillo antes de cobrar** (`claimed → used`, todo o nada) en vez de cerrarlo en `confirmOrder`.
- **Reutilizar la orden de wallet** con clave por usuario/monto/items (TTL 5 min, en memoria); limitación documentada con varias instancias.
- **Mostrar la propina real** (decisión de Arturo, D-33): el 10% se calcula sobre el consumo y la comisión va en "Cargo de servicio".
- **Revertir y rehacer** el botón de integración POS contra la rama que despliega dev, no contra `main`.
- **No finalizar en silencio:** orden con platillos sin mapeo queda `synced` pero con `sync_error` y warning; pagos fallidos pasan a `payment_failed` con reintento y backoff.
- Al fusionar `main`, `POST /branch/:branchId/sync-menu` estaba sin autenticación; se agregó `portalBranch`.

## 4. Contexto del equipo

No se revisó actividad de otros desarrolladores esta semana (fuera del alcance de esta recopilación). Los PRs de Arturo se generaron en hilos de trabajo asistidos por Claude bajo su cuenta ("Requested by Arturo").

## 5. Evidencias

- Repos: even-backend, admin-portal, even-tap-order-pay, even-flexbill (github.com/LetsEven/…)
- even-backend: #495 #496 #497 #498 #499 #502 #503 #508 #513 #514 #515 #516 #517 #518 #519 #520 #522 #523 #524 #525 #527 #528 #529 #530 (cerrado sin merge: #505)
- admin-portal: #69 #70 #71 #72 · even-tap-order-pay: #51 #52 (cerrado sin merge: #55) · even-flexbill: #86
- Issues referenciados en los PRs: #492, #506, #509, #501, #491 (no se verificó quién los creó).
- Ej.: https://github.com/LetsEven/even-backend/pull/523 · /pull/522 · /pull/530

## 6. Notas y pendientes

- Aprendizajes: reflexión de Arturo (flujo de desarrollo en la nube con Railway), redactada en primera persona.
- Falta: horas/dedicación (si la universidad las pide).
- Varias validaciones en vivo quedaron pendientes por deploys pausados en Railway (incidente mencionado en #525); no se afirma que estén validadas.
