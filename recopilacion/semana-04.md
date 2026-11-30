# Recopilación de actividades — Semana 4

**Periodo:** domingo 30 de agosto al sábado 5 de septiembre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** commits, PRs e issues de los 11 repos de LetsEven (API de GitHub). Solo even-backend tiene actividad de Arturo esta semana; main-portal, even-flexbill y admin-portal sin commits suyos.
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Arturo cerró el issue #329 (errores de Supabase que fallaban en silencio), descubrió y corrigió que el job de seguridad Semgrep SAST llevaba desde el 30 de junio sin escanear nada pero en verde, cerró #331 (logger estructurado: de 1,860 `console.*` a 0, con regla que impide reintroducirlos), abrió la parte 1 de #330 (manejador central de errores) con un aviso a los frontends (#374) y empezó #333 (auditoría de montos de cobro).

Cifras: 4 PRs mergeados (#363, #365, #368, #371) más el merge de #356 (abierto el 28 ago, mergeado el 31); ~30 commits propios del 31 ago al 4 sep; 2 issues creados (#364, #374); pruebas 292 → 336 → 434 → 509 (el 509 sale del commit de #330, sin PR visible).

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 31 ago | Merge de #356 (parte 1 de #329). Rebase y conteo real de sitios (71, no 73: −7 falsos positivos de Prettier, +2 ocultos tras el alias `dbClient`). Se migra el rollback de "tarjeta fantasma" (hotfix de otro dev que reintrodujo el patrón). | PR #356; commits 44718b0, 5fa299f |
| Lun 31 – Mar 1 sep | #329 parte 2: 25 sitios de facturación, pagos e identidad (10 `assert`, 15 `log`), clasificación escrita antes de tocar código (`docs/02`); 292 → 331 pruebas, verificadas por mutación. | PR #363 (mergeado 1 sep) |
| Lun 31 ago | Detecta al revisar el CI de #363 que `Semgrep SAST` crashea (`invalid rule severity value: MEDIUM`) y reporta verde. Abre #364, acota con búsqueda binaria de logs que se rompió el 30 jun 2026 (138 PRs mergeados con un check sin valor). Arreglo: se retira `semgrep-action` deprecada, `semgrep==1.175.0` fijado y guardián (`check_semgrep_ran.py`) que falla si no hay escaneo real (≥100 reglas). Triaje: 6 hallazgos, ninguno en la app. | Issue #364; PR #365 (mergeado 1 sep) |
| Mar 1 sep | #329 parte 3: 51 sitios restantes (8 `assert`, 43 `log`) y la regla pasa a escaneo completo bloqueante, con guarda que falla si el escaneo no mira archivos. Cierra #329. Hallazgo: el delete-then-insert de recetas ignoraba el error del delete (inventario mal descontado). | PR #368 (mergeado 1 sep); 2d51800, 675f712, 208de6b |
| Mié 2 – Jue 3 sep | #331 completo: logger `pino` + `requestId` (AsyncLocalStorage) + redacción PCI; codemod con `@babel/parser` que migra 1,860 `console.*` a 0 en 6 lotes por riesgo; regla Semgrep (AST) que impide reintroducirlos y arnés `check_local_rules_fire.py` que prueba cada regla contra un fixture. 406 → 434 pruebas. | PR #371 (mergeado 3 sep); 484b666…f71ef5d |
| Jue 3 sep | #330 parte 1: `AppError` y manejador central de errores (509 pruebas, con servidor real); se descubre que no hace falta `asyncHandler` en Express 5. Issue #374 avisa a los tres frontends que el texto de los 5xx va a cambiar y pregunta si alguien lo lee para decidir; se corrige el orden de migración al encontrar un segundo contrato (78 respuestas con `error` como objeto, 56 en `paymentController`). | Commits 38a0991, e2984f6, 45f0b1e; issue #374 |
| Vie 4 sep | #333 (montos que pone el cliente): auditoría de flujos de pago (48 lecturas de `req.body` con monto, 6 sitios que confían en el cliente), prueba que congela el inventario (434 → 488 pruebas) y el habilitador `montoAutoritativo.js` sin enchufar a ningún cobro. | Commits 74743bd, 8d2e8e6, bf23c26, 0c5f996 |

## 3. Decisiones técnicas

- **`assert` vs `log` por criterio escrito (6 criterios):** default `assert`; `log` si la escritura ocurre tras un efecto externo irreversible (p. ej. CFDI timbrado: lanzar invitaría al reintento y a un segundo timbrado), si rompería un camino degradado que funciona, o si cortar detendría un lote que atiende a muchos. `assert` exige un `catch` que lo reciba (Socket.IO no captura rechazos async y #337 documenta que el proceso no tiene `unhandledRejection`).
- **Invertir el orden #331 antes que #330:** #331 es aditivo y #330 reescribe 395 `res.status(500)` que consumen tres frontends; un manejador central sin logging estructurado detrás no aporta.
- **Codemod versionado en vez de editar 1,860 sitios a mano:** el revisor puede auditar la regla y las excepciones, no 1,860 cambios.
- **`console.log` → `info`, no `debug`:** traducir a la par conserva lo que hoy sale en producción; re-nivelar es decisión por sitio.
- **Regla de #331 con AST y no regex:** hay 32 líneas con `console.` en comentarios que una regla textual marcaría.
- **Un check verde no dice qué corrió:** guardianes que fallan si el escaneo no corre (Semgrep) y arnés de fixtures por regla.
- **Contrato de errores:** `success: false` siempre, `error` se conserva como campo de compatibilidad, `code` hereda el vocabulario existente de `type`, no se emiten dos formas a la vez, y `paymentController`/`userController` se migran al final.
- **Cierre honesto:** documentar qué NO resuelve cada cierre (p. ej. #331 no re-nivela ni consolida eventos; doble timbrado de `invoiceController:364` queda como derivado).

## 4. Contexto del equipo (misma semana, even-backend)

Leo García, Fabián de la Cruz y la cuenta compartida "Even" (~47 commits): TK-0078 descuentos personales por usuario (FlexBill, Tap Order & Pay, Pick & Go, Room Service, reflejo en cheque POS), promociones por cuenta y QR (#373), endpoint de credenciales POS (#375), datos fiscales desde admin-portal (#376), integración Givex (menú y ciclo de órdenes), super-admin: transacciones fallidas de eCartPay, fix `incorrect_cvc`, endpoint de pagos con exportación Excel y vouchers (6 sep), fix TK-0046 (excluir marcadores de staff de Crew). #362 (rename `.semgrep-rules`) es de Leo y destapó el crash de Semgrep.

## 5. Evidencias

- Repo: https://github.com/LetsEven/even-backend
- PRs: [#356](https://github.com/LetsEven/even-backend/pull/356) · [#363](https://github.com/LetsEven/even-backend/pull/363) · [#365](https://github.com/LetsEven/even-backend/pull/365) · [#368](https://github.com/LetsEven/even-backend/pull/368) · [#371](https://github.com/LetsEven/even-backend/pull/371)
- Issues creados: [#364](https://github.com/LetsEven/even-backend/issues/364) (31 ago), [#374](https://github.com/LetsEven/even-backend/issues/374) (3 sep). Cerrados por su trabajo: #329 (PR #368), #331 (PR #371), #364.
- Commits clave: 44718b0, 879c63a, 208de6b, 484b666, 14acf3a, 5eb9e70, 38a0991, 45f0b1e, 74743bd, bf23c26.

## 6. Notas y pendientes

- La búsqueda por login `ArturoGomezDTF` no devuelve commits; sus commits salen con autor `Arturo Gomez` / arturogomezgz04@gmail.com (ya anotado en semana 3). Casi todos los commits traen coautoría de Claude.
- Los commits de #330 (parte 1) y #333 (parte 1) del 3–4 sep aparecen en main, pero no encontré un PR propio dentro de la semana; #330 y #374 se cerraron después (8–11 sep). No se reportan como "PR mergeado".
- Aprendizajes: redactados con las palabras de Arturo (28 oct); marcados como completos. Las horas dedicadas siguen pendientes.
