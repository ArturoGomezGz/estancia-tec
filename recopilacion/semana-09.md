# Recopilación de actividades — Semana 9

**Periodo:** domingo 4 al sábado 10 de octubre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** commits y PRs de los 11 repos de LetsEven (ventana 4 oct 00:00 – 10 oct 23:59, hora de México). Hay actividad de Arturo en even-backend, even-flexbill, even-pick-and-go, even-tap-order-pay, even-room-service, admin-portal y main-portal. Sin actividad suya: even-tap-and-pay, partners-portal, even-crew, even-agent.
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Semana con actividad alta. Dos líneas de trabajo:

1. **Seguridad del backend (4–7 oct):** cierre de agujeros de autenticación detectados en la auditoría de rutas: eliminar rutas de eCartPay admin/debug sin auth (#419), exigir sesión y dueño en pagos por cliente (#420) y en `/api/users/*` (#421), quitar la llave de Facturapi de las respuestas (#450), autenticar las rutas de `/api/pos` (#423) y eliminar las rutas de escritura de `/api/menu` (#422 parte A). Los PRs de #421 y #450 cambian contrato, así que se acompañaron de PRs en 6 frontends (token en historial de pedidos, `facturapi_configured`).
2. **Integración PoloTab (8–9 oct):** correcciones y pruebas sobre la rama `polotab-pos-integration` (PR #463 de Leo, mergeado a main el 26 oct): cifrado de credenciales al renovar token, pago duplicado al POS, pruebas unitarias, webhook que no pierde eventos.

También: ESLint + Prettier + Husky (#336), variable CORS_EXTRA_ORIGINS, actualización de Next en main-portal por CVEs.

Cifras (PRs mergeados esta semana): 12 PRs en even-backend (#451, #452, #453, #454, #459, #460, #461, #467, #468, #469, #470, #471) + 7 en frontends. 1 PR cerrado sin merge (#465).

## 2. Actividades por día (Arturo)

Fechas en hora de México (UTC−6).

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 5 | Merge de 4 PRs de seguridad abiertos el 2 oct: **#451** (exigir sesión y dueño del clientId en `/api/payment-providers/client/:clientId`, #420; PUT excluye a `gerente_sucursal`), **#452** (eliminar 5 rutas admin/debug de clientes eCartPay sin auth, #419; nadie las llamaba en 10 repos), **#454** (`facturapi_api_key` ya no sale en ninguna respuesta; ahora `facturapi_configured`, #450; 14 pruebas fallan si se quita el saneador), **#453** (auth y propiedad en las 6 rutas `/api/users/*`, #421; hallazgo: `GET /order-history` devolvía transacciones de todos los usuarios). | PRs #451–#454; issues #419–#421, #450 |
| Lun 5 | Frontends para no romperse con #421 y #450: token de Supabase en el historial de pedidos de flexbill (#76), pick-and-go (#71), tap-order-pay (#40) y room-service (#38); `facturapi_configured` en admin-portal (#52) y main-portal (#36). Hechos con la cuenta personal (identidad `ArturoGomezGz`). | even-flexbill#76, even-pick-and-go#71, even-tap-order-pay#40, even-room-service#38, admin-portal#52, main-portal#36 |
| Mar 6 – Mié 7 | **#459** autenticar las rutas de `/api/pos` (#423): 32 de 35 rutas protegidas; nuevo middleware `posPortalAuth` que elige la cadena de Clerk (admin vs main portal) leyendo el `iss` del JWT sin verificar y luego verificando la firma; 3 rutas quedan públicas a propósito (agent-status, attempt-order, GET printers para even-crew). 223 suites / 5,378 pruebas. Incluye subir proxy-addr y sharp por advisories de `npm audit`. | PR #459 (+671/−76) |
| Mar 6 – Mié 7 | **#460** eliminar las 7 rutas de escritura de `/api/menu` (#422 parte A): sin auth y sin llamador vivo (−833 líneas); se conservan los 5 GET. La parte B (RLS) queda pendiente, por eso #422 no se cierra. | PR #460 |
| Mar 6 – Mié 7 | **#461** ESLint + Prettier + lint-staged + Husky (#336): reglas en `warn` (147 avisos, 0 errores) y Prettier solo sobre archivos en commit. Leo la extendió con job de CI no bloqueante y formateó `src` completo (#464). | PR #461 (+1,682/−169), #464 |
| Mié 8 (tarde) | **#468** volver a cifrar credenciales de PoloTab al renovar token (se escribían en claro en `pos_integrations`). Abrió **#465** (extraer constantes fiscales a `src/config/fiscal.js`); quedó sin merge. | PR #468; PR #465 (cerrado) |
| Mié 8 – Jue 9 | **#467** no mandar un segundo pago al POS al cerrar orden prepagada (SoftRestaurant/Givex recibían dos `apply_payment`; agentes < 1.5.3 lo registraban como pago extra); **#469** pruebas unitarias de PoloTab y de los cambios de pago/orden (`docs/07-pruebas-polotab.md`, un hallazgo marcado `it.failing`); **#470** webhook de PoloTab: si falla una escritura se libera el claim y responde 500 para que PoloTab reintente, y los estatus solo avanzan (`pending < preparing < cooking < ready < delivered`). 11 pruebas nuevas fallan sin el cambio. | PRs #467, #469, #470 |
| Jue 9 | **#471** `CORS_EXTRA_ORIGINS` (orígenes https extra por entorno, para frontends en otra cuenta de Vercel; sin la variable el comportamiento no cambia). main-portal #45: subir Next a 14.2.35 por CVEs HIGH que bloqueaban el deploy en Railway. | PR #471; main-portal#45 |

## 3. Decisiones técnicas

- **Borrar en vez de proteger** (#452, #460): si nadie llama la ruta y es destructiva, eliminarla reduce más superficie que ponerle auth. Se verificó buscando llamadores en los repos.
- **Secure by default con válvula temporal** (#453): el backend exige token por defecto; `USERS_AUTH_MODO=observar` solo deja pasar `GET order-history` sin credencial y registra quién falta. PR en borrador hasta tener los 4 frontends listos.
- **Cambios de contrato acompañados de PRs de frontend** (#453/#454): backend y frontends se coordinan; el PR lista archivo:línea de cada llamador y no se despliega hasta actualizarlos.
- **`posPortalAuth` lee el `iss` sin verificar** solo para elegir qué llaves usar; un `iss` falsificado solo falla con 401 (#459).
- **Dejar rutas públicas a propósito y documentarlo** (agent-status, attempt-order, GET printers) en lugar de romper even-crew, que no se puede forzar a actualizar.
- **Webhook idempotente pero reintentable** (#470): liberar el claim ante error y responder 500; estatus solo hacia adelante. Pendiente confirmar con PoloTab su política de reintentos ante 5xx.
- **Prettier solo sobre archivos en commit** (#461) para no hacer reformateo masivo; el formateo inicial de `src` se hizo aparte (#464) y se ignora en `git blame`.
- **Rotación de llaves de Facturapi:** el PR #454 cierra la fuga hacia adelante pero no invalida lo expuesto; la decisión de rotar se dejó abierta (acción sobre cuentas reales de clientes).

## 4. Contexto del equipo (misma semana)

- **Leo García (leo-garcia-xquisito):** integración PoloTab (#463: catálogo, órdenes, pagos, mesas; webhook con bearer token; mapeo de mesas), CSP para imágenes de PoloTab en todos los frontends, deploys de Vercel solo en `main`, fix de scroll iOS, migración de Clerk admin a producción (#472), even-crew 1.18.0, Menú por Horario estricto + zona horaria por sucursal (#474).
- **Fabián de la Cruz:** TK-0010 (trazabilidad de registros de usuario por restaurante; endpoint paginado #458 y modal en main-portal), TK-0011 (traducciones), TK-0107 (triggers de dish_order, #466), TK-0086 (eCartPay sin listar clientes, #473), TK-0112.
- **Cuenta compartida "Even":** rediseño del sidebar de main-portal (TK-0114), reversión de roles internos de marketing, correcciones de dashboard.
- Sin actividad: even-agent.

## 5. Evidencias

- Repo: https://github.com/LetsEven/even-backend
- PRs backend: [#451](https://github.com/LetsEven/even-backend/pull/451) · [#452](https://github.com/LetsEven/even-backend/pull/452) · [#453](https://github.com/LetsEven/even-backend/pull/453) · [#454](https://github.com/LetsEven/even-backend/pull/454) · [#459](https://github.com/LetsEven/even-backend/pull/459) · [#460](https://github.com/LetsEven/even-backend/pull/460) · [#461](https://github.com/LetsEven/even-backend/pull/461) · [#467](https://github.com/LetsEven/even-backend/pull/467) · [#468](https://github.com/LetsEven/even-backend/pull/468) · [#469](https://github.com/LetsEven/even-backend/pull/469) · [#470](https://github.com/LetsEven/even-backend/pull/470) · [#471](https://github.com/LetsEven/even-backend/pull/471) · [#465 (sin merge)](https://github.com/LetsEven/even-backend/pull/465)
- PRs frontend: even-flexbill#76, even-pick-and-go#71, even-tap-order-pay#40, even-room-service#38, admin-portal#52, main-portal#36, main-portal#45.
- Issues trabajados: #419, #420, #421, #422 (parte A), #423, #336, #450.
- Commits de Arturo/Claude clave: 573c98b, e8e3867, 1241cb4, f59053b, b9c2df6, 7e27c46, 482b354, 0593680, 2808814.

## 6. Notas y pendientes

- Los PRs de Arturo salen con dos identidades: `ArturoGomezDTF` (dataframeai) y `ArturoGomezGz` (gmail, los PRs de frontend del lunes 5). Casi todos los commits del código fueron escritos con Claude (coautoría o autoría `claude`); el PR lo abre/mergea Arturo.
- Los PRs #451–#454 se abrieron el 2 oct (semana 8); aquí se cuentan por el merge (5 oct) y el trabajo de integración con frontends. Revisar si Arturo prefiere atribuirlos a la semana 8.
- #467–#470 se mergearon a la rama `polotab-pos-integration` (PR #463 de Leo), no a `main`; #463 llegó a main el 26 oct.
- No verificado: creación de los issues #419–#423/#450 (parecen del 1–2 oct), horas dedicadas, reuniones y revisiones de código a otros (no salen de commits).
- Aprendizajes del reporte: **borrador basado en commits; Arturo debe corregirlos con sus palabras**.
