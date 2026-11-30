# Recopilación de actividades — Semana 15

**Periodo:** domingo 15 al sábado 21 de noviembre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** PRs de ArturoGomezDTF vía API de GitHub (UTC), PR #649 de even-backend, repo ArturoGomezDTF/even-bridge, ramas `integration/core-unification` y `redesign` de even-core-services.
**Nota:** Even Bridge (even-bridge PR #1 y even-backend PR #649, 15-nov) **excluido del reporte por indicación de Arturo**; sigue aquí solo como registro.
**Estado:** borrador de notas. Lo no confirmado está marcado con (?).

---

## 1. Resumen

Semana de **unificación del core** (fases 0–5, ~25 PRs del 19–20), mejoras de **Even Crew** y llevar el diseño de Pick & Go a las otras apps. 38 PRs de Arturo creados en el periodo (core-services 35, backend 1 (#649, Bridge), even-bridge 1 (Bridge), pick-and-go 1).

## 2. Actividades por día

| Fecha | Actividad | Evidencia |
|---|---|---|
| Sáb 14–Dom 15 | Pulido Pick & Go: foto duplicada/hoja en blanco, cierre arrastrando, transición estilo App Store, carrito vacío, columna centrada. | core PR #72–#77 |
| Dom 15–Lun 16 | Even Crew: Mesas unificada + `crewConfig` por sucursal, usuario en barra superior, sucursal en Ajustes, confirmar antes de salir; ajuste de `permissions.test`. | core PR #78–#81 |
| Lun 16 | Diseño de Pick & Go a Room Service, Tap Order & Pay, FlexBill y Tap & Pay; E2E de Pick & Go sobre HTTPS. | core PR #82, #83 |
| Mar 17 | Regresar Dataframe Café al Pick & Go anterior. Motivo (Arturo): pruebas. | pick-and-go PR #113 |
| Jue 19 | Unificación fases 0–1: FlowCard, compuerta de datos, PaymentResult (animación de pago), PaidReceipt, esqueletos exactos, estilos/keyframes compartidos, servicios de facturación/tickets/caché wallet, piezas de comensal (`@even/ui/diner`), Pepper/SupportTab, textos en `@even/i18n`. | core PR #84–#98 |
| Jue 19–Vie 20 | Fases 2–3: componentes compartidos con el diseño de main; auth, navegación y sockets al core. Next 16.4.6 por aviso de seguridad. | core PR #99, #100, #101 |
| Vie 20 | Fase 4: `createServicePayments` reemplaza los 5 `commissionCalculator`, MSI, propina sin redondeo (igual al backend), `useSavedCardCharge`, `isConfirmRetryable` unificado, builders de payload, `useWalletPayments` (4b). Fase 5: `buildCsp`/`applySecurityHeaders`, `withEvenTranspile` con check, `createOpengraphImage`, metadata/fuentes, `createTextFileRoute` para `.well-known`. | core PR #102, #103, #104, #105 |
| Vie 20 | Fix del archivo de dominio de Apple Pay sin extensión (#106); PR de integración final **abierto** (#107); fix i18n estático (#97). | core PR #106, #107 (open), #97 |

## 3. Decisiones técnicas

- Unificar por fases, un PR por fase a rama de integración, sin cambiar comportamiento ni diseño ni montos → revisable y revertible por piezas.
- Propina por porcentaje sin redondeo en todas las apps (igual que el backend); PG y RS reintentan `/confirm` con el predicado de TOP.
- En la rama de integración también aparecen (no PR propio, ¿decisión de Arturo? ?): Google Pay deshabilitado temporalmente en Pick & Go; descuentos personales por pieza, tarjeta de lealtad.

## 4. Pendientes por confirmar con Arturo

- PR #107 abierto: ¿se revisa/mergea esta semana? PRs #542, #566, #29 siguen abiertos.
- Reuniones, aprobaciones del equipo.
- Aprendizajes: redactados con las palabras de Arturo (23-nov). Reporte completo, sin draft.
