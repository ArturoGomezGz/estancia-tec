# Recopilación de actividades — Semana 5

**Periodo:** domingo 6 al sábado 12 de septiembre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** commits de los PRs, PRs e issues de los 11 repos de LetsEven (consultados vía GitHub; fechas de commits en UTC, hora local = UTC-6). Con actividad de Arturo: even-backend (trabajo principal) y 4 repos cliente (even-tap-and-pay, even-pick-and-go, even-room-service, even-tap-order-pay). Sin actividad propia visible: even-flexbill, main-portal, admin-portal, even-crew, even-agent, partners-portal.
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Dos frentes en even-backend. (1) **#333 / H-07: el servidor calcula el monto y el precio, el cliente solo propone.** Partes 2–5a: techo de Tap & Pay, precio resuelto contra `menu_items` en 7 escrituras, consumo contabilizado desde `cart_items` en los 3 `confirmOrder` y recálculo del monto en los 3 handlers de cobro; 4 PRs de cliente. Se mergeó el 9 sep (#377) y se revirtió ese mismo día por un 500 en `POST /api/cart`; Arturo halló la causa y lo reintrodujo en #380 con 8 hallazgos extra (mergeado 11 sep). (2) **#330 / H-04: manejador de errores central.** Partes 2–4: migración de 1,086 sitios por tandas, 2 reglas nuevas de Semgrep y validación final (#379, mergeado 11 sep). También abrió #378 (idempotencia) y cerró #374 (aviso a frontends).

Cifras: 3 PRs backend con actividad (#377, #379, #380), 4 PRs cliente abiertos (#16, #27, #28, #53; mergeados el 17 sep), ~45 commits propios en la semana, issues #378 (creado) y #374 (cerrado).

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 7 | #333 parte 2: `payChooseAmount`/`payEqualShare` rechazan un monto mayor al saldo **antes de escribir**; una orden inexistente ya no se reporta como cobro exitoso. 28 pruebas nuevas. Corrección escrita de su propio diagnóstico (el techo sí existe como constraint; falla *cuándo* llega). | 9b44e73, 1ac0e15, b8dfe2a; PR #377 |
| Lun 7 | #333 parte 3: `precioDelMenu.js` (45 pruebas) + `precioAutoritativoService.js`; el precio de un platillo se resuelve contra `menu_items` en 7 puntos de escritura (Flex Bill, Pick & Go, Room Service, carrito). Auditó los 6 repos frontend: la fórmula es idéntica y `commissionCalculator` tiene 7 copias, no 3 (H-09). | 1f12eb4, e74d75e, 13d6d25, a8fd072; PR #377 |
| Lun 7 | #333 parte 4: consumo (`base_amount`) recalculado desde `cart_items` en los 3 `confirmOrder` (21 + 18 pruebas). Parte 5a: `montoDeCobro.js` y recálculo del monto en `processPayment`, Apple Pay y Google Pay (aditivo, 683 pruebas). 34 mutaciones verificadas. | 77f5221, 548edfd, 26efe62, 8bdd152; PR #377 |
| Lun 7 – Mar 8 | #330 parte 2: migración al manejador central por tandas: tap-order (77 sitios, 82 pruebas de caracterización), tap-and-pay/partners (37), admin/main-portal y shared con codemod (724), pagos y usuario (87). Parte 3: regla de Semgrep que impide reintroducir `res.status(4xx/5xx).json`. | f14447f, f84458b, 9d8fc37, 3c01764, 4d91fb5, 3da4806; PR #379 |
| Lun 7 (tarde) | 4 PRs de cliente que mandan `cartItemId` / `id_tap_pay_order`, para que el backend recalcule (opcionales, sin despliegue coordinado). | tap-and-pay#16, pick-and-go#53, room-service#27, tap-order-pay#28 |
| Mar 8 | PR #377 (#333). Issue #378 (idempotencia): `generateIdempotencyId()` no es clave de idempotencia, `createOrderWithToken` sale sin `reference_id`, `payment_transactions` sin índice único. Cierre de #374 (aviso a frontends). `MontoInvalidoError` declara su estado HTTP (409/400). | #377; issues #378, #374; 7ca1acb |
| Mar 8 (tarde) | #330: remedición de cifras de la Parte 2; fiscalDataController, 6 `catch` con estado dinámico, regla `error-response-dynamic-status` (28 sitios, 14 migrados, 13 anotados, 1 nuevo). | ff7d969, 32108d8, be737d7, b6769c5, d5e91e9 |
| Mié 9 | #377 se mergea (13:50 local); ~1 h después Leo lo revierte (781696c): `POST /api/cart` devolvía 500 con `opcion_inexistente`. Arturo diagnostica: `menu_items.custom_fields` llega como **string JSON** (el admin-portal lo escribe así) y `indexarOpciones` solo aceptaba array; el repo ya lo documentaba en `userDiscountsService.js:22`. Abre #380: revierte el revert, `normalizarCamposDeMenu` tolera array/string/doble encodeado, un fallo del menú degrada pero el error del cliente no, y el `statusCode` de los errores de precio se respeta en los 7 sitios. | PR #380; a864b8d, c001f2a |
| Mié 9 | Recorrido de los flujos de cobro tras el incidente: 8 fallos más, 2 con costo monetario (el recálculo anulaba descuentos de cuenta y cobraba completo; `base_amount` registrado por encima de lo cobrado), `select-items` sumaba ids ajenos o ya pagados, `choose-amount` sin `baseAmount` tumbaba pagos válidos, tolerancia de 1 centavo vs. constraint exacto, historial de Flex Bill sin descuento, selección de forma desconocida cobraba cero. 20 pruebas nuevas, 729 en verde. | f982239, 9d483ba, a7965f9; PR #380 |
| Mié 9 | #330 partes 2a.2/2b.2: 160 sitios restantes (144 codemod + 16 a mano) en pick-and-go, flex-bill, cart, roomOrder; reglas de Semgrep sobre todo `src/controllers`; encontró 2 manejadores que competían con el central (catch-all de `app.js`, `cartRoutes`/`menuRoutes`). Reconcilia con el revert de #377. Abre PR #379. | bd8b233, e630769, 529e05e, 7a6d9f3, ebd035b; PR #379 |
| Jue 10 – Vie 11 | CI de #380: cobertura de `precioDelMenu.js` de 98.79 % a 100 %; `logger.test.js` fallaba según el reloj (epoch con "123") y se corrigió. Integra `main` en ambas ramas; 1,084 pruebas. `kitchenRoutes` no le pasaba `next` al controller. | 5ce7578, d42e555, 4aa4f88, 29851b4 |
| Vie 11 | Merge de #379 (17:41Z) y #380 (20:06Z). | PRs #379, #380 |

## 3. Decisiones técnicas

- **Sustituir y registrar la divergencia, no rechazar** (salvo `choose-amount` sobre el saldo): es lo que Flex Bill ya hacía; dos comportamientos para el mismo problema en el mismo handler sería peor.
- **Recálculo aditivo:** sin identificador verificable el cobro es igual que antes y queda contado como no verificado; permite mergear sin coordinar despliegues con 4 frontends.
- **Consumo desde `cart_items`, no desde `menu_items`:** el precio de promos/descuentos personales lo resuelve el RPC `add_to_cart`; recomponer desde el menú habría cobrado de más.
- **No resolver server-side con descuentos de cuenta:** aplicar el porcentaje exige saber sobre qué base va; improvisarlo es lo que llevó a #377.
- **Idempotencia aparte (#378):** ataca *cuántas veces* se cobra, no *cuánto*; su incógnita está en cuatro frontends.
- **Reintroducir #333 en un PR con causa raíz + pruebas** en vez de parchear a ciegas; distinguir "sin opciones" de "no pude leerlas"; fallo del menú degrada, error del cliente sube (si no, un `optionId` inventado sería un extra gratis).
- **#330: migrar por tandas de menor a mayor riesgo, codemod versionado con pruebas, y reglas de Semgrep como garantía**; las respuestas 5xx dejan de exponer `error.message` (nombres de tabla/constraint).
- **Aviso previo a frontends (#374)** antes de cambiar el contenido de los mensajes 5xx.

## 4. Contexto del equipo (misma semana)

- Leo García (leo-garcia-xquisito) revirtió #377 el 9 sep (781696c) por el 500 en producción; #381 (pos-peek-batch y caché de acceso a sucursal) se mergeó a `main` durante el trabajo de #379.
- Pendiente de revisar: actividad del resto del equipo en los demás repos (no se recopiló en detalle para esta semana).

## 5. Evidencias

- Repo: https://github.com/LetsEven/even-backend
- PRs backend: [#377](https://github.com/LetsEven/even-backend/pull/377) · [#379](https://github.com/LetsEven/even-backend/pull/379) · [#380](https://github.com/LetsEven/even-backend/pull/380)
- PRs cliente: [tap-and-pay#16](https://github.com/LetsEven/even-tap-and-pay/pull/16) · [pick-and-go#53](https://github.com/LetsEven/even-pick-and-go/pull/53) · [room-service#27](https://github.com/LetsEven/even-room-service/pull/27) · [tap-order-pay#28](https://github.com/LetsEven/even-tap-order-pay/pull/28) (mergeados el 17 sep)
- Issues: [#378](https://github.com/LetsEven/even-backend/issues/378) (creado 8 sep), [#374](https://github.com/LetsEven/even-backend/issues/374) (cerrado 8 sep); cierran #330 (PR #379) y reintroducen #333 (PR #380).
- Revert: 781696c.

## 6. Notas y pendientes

- Los commits de Arturo aparecen como `Arturo Gomez` (gmail); los de esta semana llevan coautoría de Claude.
- La actividad se reconstruyó desde los commits de cada PR (la rama principal aún no los mostraba por autor). Las fechas son en hora local aproximada (UTC-6).
- No se encontraron comentarios/reviews propios en otros PRs; no se revisó el chat del equipo.
- Aprendizajes: redactados a partir de la reflexión de Arturo (28 oct): cómo se comunican backend y frontends; confiar en el monto/precio del cliente es riesgo y posible vulnerabilidad; el incidente de `custom_fields` (cadena vs. arreglo) vino de no tener claro qué forma entrega el cliente/base.
- Falta: horas dedicadas (solo si la universidad las pide).
