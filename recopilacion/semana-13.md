# Recopilación de actividades — Semana 13

**Periodo:** domingo 1 al sábado 7 de noviembre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF; ArturoGomezGz sin actividad) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** PRs, issues y commits de los repos de LetsEven vía API de GitHub (UTC). Con actividad propia: even-checkout-core (repo personal, monorepo de las 5 apps de comensal; ahora sí revisado) y even-backend (cierre del issue #538).
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

**Enfoque principal (confirmado por Arturo):** la semana fue casi en su totalidad **even-checkout-core**, una *propuesta de arquitectura* para pasar del esquema actual de un repositorio por app (5, casi idénticas entre sí) a un repositorio con un **core de módulos compartidos**, para mejorar calidad, escalabilidad y mantenibilidad y, sobre todo, **incorporar pruebas automáticas en todas las apps sin repetir código**. Estructura: npm workspaces + Turborepo; `apps/` (5 apps + checkout-demo) y `packages/` (`@even/payments`, `api-client`, `ui`, `cart`, `e2e`, `tsconfig`, `eslint-config`); Next 16/React 19 en una sola versión; CI con typecheck, lint, test, build y E2E Playwright (Desktop Chrome y Pixel 7, red cerrada con mocks del backend). Nota: los PRs #1–#17 del esqueleto/migración son del 29–30 oct (semana 12); esta semana: validación (#18–#23), #24, #25.

**Situación distinta a la semana 12:** casi todos los PRs de la org esta semana (~100 mergeados en backend, admin-portal, main-portal, crew, agent y las 5 apps) tienen commits de **leo-garcia-even** y PR abierto por la cuenta compartida `LetsEven`; ninguno de ArturoGomezDTF/Gz ni de "claude" bajo la cuenta de Arturo. Por eso **no se les atribuyen a Arturo**; van como contexto del equipo. Hay además PRs de FabianLetseven (wallet caching Apple/Google Pay, customer_name, main-portal).

Lo propio de Arturo: (1) pruebas de pago contra dev y 6 issues en even-checkout-core (2 nov); (2) PR #24 (vencimiento de tarjeta a 30 años + paso OTP inmediato); (3) PR #25 (portar al monorepo los cambios de los repos originales + comisión por servicio; 8 commits, +10,191/−4,535; creado 6 nov, mergeado 9 nov); (4) issue backend #538 (abierto por él el 26 oct) cerrado el 4 nov. Jueves 5 y sábado 7 sin actividad propia; domingo 1 sin actividad.

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 2 | Pruebas de pago con Playwright contra previews Vercel → Railway dev → Supabase DEV → EcartPay sandbox (rest. 15, suc. 1): éxito, rechazo + reintento, doble clic en las 5 apps; 13 cobros = 13 `payment_transactions` con `ecartpay_order_id` distintos. | checkout-core issue #18 |
| Lun 2 | Hallazgos: precio ~2.3 % mayor en Tap Order & Pay y FlexBill; total de order-confirm ≠ cobrado en Pick & Go; FlexBill llama `/users/info` decenas de veces; seed para Tap & Pay en dev (fila insertada primero por error en el proyecto principal de Supabase, borrada y verificada); CORS solo con alias estable en previews. | issues #19 #20 #21 #22 #23 |
| Lun 2 | `getCardExpiryYears()` (30 años, incluye 2050; antes solo hasta 2035) en `@even/payments`, usado por las 5 apps; paso OTP se muestra de inmediato con botón "Enviando…" (14 archivos). 26/26 tareas turbo OK. | checkout-core PR #24 (mergeado 2 nov) |
| Mié 4 | Cierre del issue #538 (confirm marcaba descuentos usados sin verificar dueño), abierto en la auditoría de la semana 12. | even-backend #538 |
| Vie 6 | Port de lo posterior al commit base de cada repo original (TOP 31, P&G 32, T&P 25, FlexBill 32, Room 21 commits) y comisión por servicio en `@even/payments` (2/2 P&G y Room; 4/0 TOP, FlexBill, Tap & Pay), `docs/comisiones.md`, mocks E2E. Mergeado el 9 nov. | checkout-core PR #25 |

## 3. Decisiones técnicas

- **Por qué el monorepo:** las 5 apps comparten casi todo (pagos, cliente HTTP, UI, comisiones); una corrección hay que copiarla 5 veces y automatizar pruebas es impráctico. Se descartaron repos separados y una librería publicada aparte (versionado/publicación en cada cambio).
- Cambios del original sobre código ya reemplazado por paquetes compartidos → se llevan al paquete (`@even/api-client`, `@even/payments`), no se reintroducen copias.
- `card-selection`: combinar caché de órdenes wallet (original) con `isDefinitiveWalletRejection` (monorepo); la orden rechazada se evalúa fuera del callback.
- Comisión por servicio como espejo de `SERVICE_COMMISSION_RATES` del backend (tabla única + alias; tarifas por ítem derivadas).
- Hallazgos que tocan dinero (#19, #20): documentar y validar con negocio, no corregir.
- OTP: mostrar el paso al instante; no se toca backend (latencia del proveedor de SMS).

## 4. Contexto del equipo (no es de Arturo)

Merges de leo-garcia-even vía cuenta `LetsEven`: even-backend #573–#593 (Menú por Horario/orderable_from #589; comisión 0/4 en FlexBill y Tap & Pay #587; terms_events #585; abrir cuenta POS desde QR #582; push a cocina #592; detalle de cambios del POS #579; fix menú >1000 platillos #577; enforce-availability #576), admin-portal #83–#92 (rediseño /menu #88), even-crew #3–#9 (PWA 1.21–1.22), even-agent #2–#3 (1.10.x), 5 apps de comensal y main-portal #54–#57. De FabianLetseven: wallet caching (5 repos), customer_name (#590), main-portal #55/#58. PRs abiertos al 10 nov: backend #607 y agent #4 (LetsEven), #566 y #542 (Arturo, de semanas previas), tap-and-pay #29 (Arturo).

## 5. Evidencias

- even-checkout-core: PR #24, #25; issues #18–#23 · even-backend: issue #538
- https://github.com/LetsEven/even-checkout-core/pull/25 · /pull/24

## 6. Notas y pendientes

- Aprendizajes: redactados con las palabras de Arturo (10 nov). Reporte completo, sin draft.
- Confirmar con Arturo si algo de los PRs de `LetsEven` sí fue trabajo suyo (la atribución sale de los autores de commits).
- API solo da fecha UTC. Faltan horas (la universidad no las pide).
