# Recopilación de actividades — Semana 14

**Periodo:** domingo 8 al sábado 14 de noviembre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** búsqueda de PRs de ArturoGomezDTF vía API de GitHub (fechas UTC), docs del repo LetsEven/even-core-services (antes even-checkout-core; repo ahora público) y PRs de even-pick-and-go. Los PRs figuran a nombre de Arturo y se hicieron con Claude Code.
**Estado:** borrador de notas. Lo no confirmado está marcado con (?).

---

## 1. Resumen

Semana de **preparación de la salida a producción** de las apps de comensal y arranque del **rediseño sobre el monorepo**. 51 PRs de Arturo creados en el periodo (47 en even-core-services y 4 en even-pick-and-go; 23 el 13 y 16 el 14 solo en core-services). Ninguno en even-backend.

## 2. Actividades por día

| Fecha | Actividad | Evidencia |
|---|---|---|
| Dom 8 (UTC) | PR #25 (port de los repos originales + comisiones) queda mergeado en main (en el reporte 13 figura 9-nov; la API marca el 8). | core PR #25 |
| Dom 8–Lun 9 | Foto de actividad de producción (main-portal, 312 transacciones; Supabase en solo lectura): Pick & Go 182 órdenes/30 d, Saku By Miyako 91 % de las órdenes reales, Tap Order & Pay pico de un día, Tap & Pay/FlexBill/Room Service sin pagos, Apple Pay 58 % de cobros, 14 de 175 intentos rechazados. Plan de despliegue v2 (fases 0–6, checklist C1–C16, rollback). 18 intentos `charging` (hipótesis: órdenes de wallet anticipadas, por verificar en EcartPay) y 9 `unknown`. | core PR #26; docs/actividad-2026-11-08.md; docs/plan-despliegue-migracion.md |
| Lun 9–Mar 10 | `ASSET_PREFIX` configurable (Pick & Go) y badge de entorno por variable. | core PR #27, #28 |
| Mar 10–Mié 11 | Rewrites de Vercel solo para Dataframe Café (id 15) → monorepo; excluir esas rutas de la CSP del middleware viejo. | even-pick-and-go PR #104 (mergeado 11), #105 |
| Mié 11 | Notas NEXT_PUBLIC_*; `ASSET_PREFIX` en turbo; decisión canary = Sainte Marianne (id 29); archivo de dominio de Apple Pay sin extensión. | core PR #29, #30, #31, #32 |
| Jue 12 | Error visible cuando falla un pago con Google Pay. | core PR #33 |
| Vie 13 | Canary: rewrite de Sainte Marianne (29) y exención de CSP. Confirmado por Arturo (23-nov): canary activo y funcionando. | pick-and-go PR #106, #111 |
| Vie 13 | Fase 0 de unificación: tema compartido, gray/green y hex a tokens, lint, Loader y TermsCheckbox/TermsUpdateToast al core. | core PR #34–#44 |
| Vie 13 | Pick & Go: bienvenida animada, banner, cabecera compacta, hamburguesa/píldora; CSP con nonce; test de vencimiento dependiente de zona horaria. | core PR #45–#51 (#47–#48 incluidos) |
| Vie 13–Sáb 14 | Rediseño del menú a @even/ui (Pick & Go y luego Room Service, Tap Order & Pay, FlexBill): tarjeta de producto, menú flotante de vidrio, flujo de compra con transiciones/esqueletos, detalle de pedido, pedidos anteriores y reordenar directo, precarga carrito→propina→pago. | core PR #52–#72 |

## 3. Decisiones técnicas

- **Rewrite de Vercel por restaurante** (multi-zonas): mismo dominio → no se rompen Apple Pay, CORS ni sesiones; rollback < 2 min. Descartados: resolvedor del backend a subdominio nuevo (no transparente), cambio total de dominio (queda para cutover), Rolling Release (por tráfico, ~5 órdenes/día sin señal).
- Pick & Go primero (uso sostenido, sin POS de mesa); Saku (id 12) al final y fuera de vie–dom. Canary Sainte Marianne: valida carga/pago/confirmación, no estadística.
- Dataframe Café (15) y Polotab son restaurantes de prueba (confirmado por Arturo 9-nov). Cambio transparente: no se avisa a los restaurantes.
- Fase 0 sin cambio visual y con lint contra colores sueltos.

## 4. Contexto del equipo (no es de Arturo)

No revisado a fondo esta semana (los PRs de la org no se atribuyen a Arturo salvo los listados arriba). Backend: 25 commits del 6 al 8-nov (monitoreo, cocina, caché de CORS).

## 5. Pendientes por confirmar con Arturo

- Estado de PRs #542, #566 (even-backend) y #29 (even-tap-and-pay): siguen **abiertos** al 23-nov. ¿Modo exigir, #422 B, #378? No aparecen en PRs/issues propios del periodo.
- Reuniones, acceso a Railway/Vercel/Supabase de producción (esperaba tenerlo lun–mar).
- Aprendizajes: redactados con las palabras de Arturo (23-nov). Reporte completo, sin draft.
