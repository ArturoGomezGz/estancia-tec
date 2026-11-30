# Recopilación de actividades — Semana 12

**Periodo:** domingo 25 al sábado 31 de octubre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF; sin actividad de ArturoGomezGz) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** PRs (por fecha de merge y de creación), issues y commits de los repos de LetsEven vía API de GitHub (zona UTC; fechas por día calendario). Con actividad: even-backend, even-tap-order-pay, admin-portal, even-flexbill, even-tap-and-pay (PR abierto), even-pick-and-go (PR abierto). Sin actividad: even-room-service, main-portal, even-crew, partners-portal, even-agent. even-checkout-core (repo personal) no se revisó.
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Semana centrada en dos cosas: (1) el merge a `main` de la integración con el POS PoloTab (even-backend #463: 90 commits, +11,449/−312; admin-portal #73; tap-order-pay #56) el lun 26 y el mar 27, y (2) endurecer los flujos de pago tras una auditoría de seguridad: cuentas marcadas como pagadas sin cobro verificado, confirmaciones con monto/precios del cliente, descuentos consumidos sin dueño. 19 PRs mergeados (9 even-backend, 5 even-tap-order-pay, 3 admin-portal, 2 even-flexbill); 5 PRs abiertos al cierre. Domingo 25 sin actividad; jueves 29 y sábado 31 sin PRs.

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 26 | Para destrabar el merge de PoloTab a `main`: dos hallazgos de Semgrep (`supabase-error-discarded`) en `applyDeletedFromPOS`, el error de desvincular mapeos ahora se registra con `logSupabaseError`; `npm audit` fallaba por avisos nuevos (body-parser, multer, zod): `npm audit fix` y zod 4.6.2→4.6.7. Se mergeó la integración PoloTab completa (catálogo, órdenes, pagos, mesas y webhook). | backend #544, #545, #463 |
| Lun 26 | admin-portal: integración PoloTab a `main`; ocultar "Sincronizar" en restaurantes sin PoloTab y mostrar fallos de borrado en el POS. even-flexbill: `next` a 15.5.28 y documentación. | admin-portal #73, #75, #76; flexbill #89 |
| Lun 26 | Convención de precio inflado/comisión por servicio documentada (solo comentarios) en backend, flexbill y tap-order-pay; en Tap Order & Pay se oculta el cargo de servicio dentro de la propina para que todas las pantallas muestren el mismo desglose. Manejo de rechazos de orden wallet y `payment_rejected` en card-selection. | backend #547; flexbill #88; tap-order-pay #57, #58; pick-and-go #89 (abierto) |
| Lun 26 | Auditoría de seguridad de pagos: se abrieron los issues #534 (Tap & Pay marca cuentas pagadas sin verificar cobro), #535 (Pick & Go/Room Service permiten marcar órdenes pagadas sin auth), #537 (confirm con precios del cliente) y #538 (descuentos sin verificar dueño). Se corrigió `POST /payment-transactions` para validar el saldo de la cuenta (409 `order_already_paid` / `amount_exceeds_remaining`, #500) y se eliminó `POST /tap-pay/orders/:orderId/pay` (modos muertos, −788 líneas, #493). | backend #539, #540 |
| Lun 26 | Abiertos: verificación de cobro y auth de staff en rutas de pago (nueva tabla `tap_pay_charge_claims`; cierra #534/#535), validación de dueño en `mark_user_discount_used` (#538), y companion en tap-and-pay que envía `ecartpay_order_id` en abonos. | backend #542, #543; tap-and-pay #29 (abiertos) |
| Mar 27 | Validar tarjeta guardada antes de marcar `chargeAttempted` (evita 502 `charge_unconfirmed` sin haber llamado a eCartPay; 422 `stored_card_invalid`, #507). Confirmar tap order contra el carrito del servidor (409 `payment_amount_mismatch` y rastro `confirm_rejected_after_charge` en `pci_audit_logs`, #536). Lo mismo en Pick & Go y Room Service con helper `montoCobradoVsCarrito` y valores de precio/cantidad tomados del servidor (#541, cierra #537). | backend #532, #536, #541 |
| Mar 27 | tap-order-pay: propina real (D-33) y guard de orden wallet (D-34) a `main`; la propina que llega al POS no se infla (decisión del equipo); wallet solo se oculta ante rechazos 4xx, no 5xx pasajeros (comentario de revisión en #56). | tap-order-pay #56, #59, #60 |
| Mié 28 | Se cerró sin merge #533 (reserva del descuento de platillo, D-17) por quedar portada a `main` en otro PR. | backend #533 |
| Vie 30 | Refactor sin cambio de comportamiento: constantes fiscales (IVA 16 %, factor 1.16, comisión 2 %) centralizadas en `src/config/fiscal.js` con prueba que las fija. | backend #566 (abierto) |

## 3. Decisiones técnicas

- **Eliminar, no corregir, `POST /orders/:id/pay`:** ningún frontend lo llama (verificado en 7 repos) y arreglarlo implicaba un tercer camino de cobro duplicando `/api/payments`.
- **El total esperado sale del carrito del servidor**, no del front: cobrado < carrito (tolerancia $1 en tap order; 0.01 en Pick & Go/Room Service) → 409 y rastro en `pci_audit_logs` para conciliar; cobrado ≥ carrito con otro total del front → se acepta y se registra el calculado. Sin reembolso automático (queda registro).
- **Validar contra `base_amount`, no total cobrado**, en `payment-transactions`, porque el total incluye propina y comisión.
- **Un cobro puede cubrir varios platillos:** claims por cargo+alcance cuya suma no exceda lo cobrado; el claim se libera si el abono falla.
- **Rutas sin cliente → solo personal del restaurante dueño** (Pick & Go / Room Service payment-status y mark-paid).
- **Descuentos fallan cerrado:** `mark_user_discount_used` exige dueño y se elimina el overload de 3 argumentos; despliegue coordinado migración + backend.
- **Propina no inflada hacia el POS** (decisión del equipo): se muestra el % y se calcula la propina real; wallet solo se oculta ante rechazo definitivo (4xx).
- **Constantes fiscales centralizadas** sin tocar `SERVICE_COMMISSION_RATES`.

## 4. Contexto del equipo

No se revisó actividad de otros desarrolladores. Los PRs se generaron en hilos asistidos por Claude bajo la cuenta de Arturo ("Requested by Arturo"); en tap-order-pay #56/#57 hay revisión de Leo.

## 5. Evidencias

- even-backend: #463 #532 #536 #539 #540 #541 #544 #545 #547 (mergeados); #542 #543 #566 (abiertos); #533 (cerrado sin merge). Issues #534 #535 #537 #538.
- even-tap-order-pay: #56 #57 #58 #59 #60 · admin-portal: #73 #75 #76 · even-flexbill: #88 #89
- Abiertos: even-tap-and-pay #29, even-pick-and-go #89
- Ej.: https://github.com/LetsEven/even-backend/pull/463 · /pull/536 · /pull/541

## 6. Notas y pendientes

- Aprendizajes del reporte: basados en PRs, **para revisión de Arturo**.
- La API solo da fecha UTC; el commit/merge nocturno podría caer en otro día en hora de México.
- Faltan horas (la universidad no las pide).
