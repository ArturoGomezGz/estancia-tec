# Recopilación de actividades — Semana 6

**Periodo:** domingo 13 al sábado 19 de septiembre de 2026
**Nota:** Dataframe AI es la empresa; el proyecto es Even.
**Estudiante:** Arturo Gómez (GitHub: ArturoGomezDTF) · **Empresa:** Dataframe AI · **Proyecto:** Even (org LetsEven)
**Fuentes:** historial de commits, PRs e issues de los 11 repos de LetsEven (actividad de Arturo en even-backend y even-tap-and-pay; el resto del equipo en los demás).
**Estado:** borrador de notas (no es el reporte final).

---

## 1. Resumen

Semana concentrada en lunes 14 y jueves 17. Arturo cerró el issue #334 (errores descartados en silencio) con el PR #389, y abrió dos frentes de validación de entrada del issue #332: un hotfix de dinero (#390) y la infraestructura de validación con zod en modo observación (#391). El jueves 17 se mergearon los tres, además del PR #16 de even-tap-and-pay (recálculo del monto en backend). Ese mismo día encontró dos huecos más (health check roto y catch de auth sin log), abrió los issues #394 y #395 y los PRs #396 y #397 (mergeados el 21 sep).

Cifras: 6 PRs de Arturo con actividad en la semana (#389, #390, #391, #396, #397 en even-backend; #16 en even-tap-and-pay), 2 issues creados (#394, #395), ~9 commits propios dentro del periodo (más 7 del PR #389 hechos el 11 sep). Suite de pruebas: 1,078 → 1,119 → 1,185 → 1,237 → 1,399 → 1,403.
Sin actividad propia: miércoles 16, viernes 18 y sábado 19 (lun 14 y jue 17 concentran todo). Sin cambios en los demás 9 repos.

## 2. Actividades por día (Arturo)

| Fecha | Actividad | Evidencia |
|---|---|---|
| Lun 14 | Cierre de #334 (PR #389): la regla `promise-rejection-discarded` de Semgrep (44 `.catch(() => {})`), poda de patrones redundantes en las reglas (la verificación "romper la regla" salía en verde), y documentación (plan y catálogo: 53 sitios reales contra los 3 del hallazgo H-08; se retira la arista #336 → #334). El PR junta 7 commits del 11 y 14 sep: helper `bestEffort`, 4 correcciones de catch, regla `empty-catch-block`, migración de 42 `.catch`. | commits 17d2cf7, 206e5c4, 9a7351f (y bc83b75, 3bf1422, 229145b, 38d183b, ad6beb1, 9c31f5d del 11 sep); PR #389 |
| Lun 14 | Hotfix de montos en el cobro (#332 parte 0): validar `tipAmount`, `baseAmount`, `amount` y `quantity`. Con `tipAmount: -290` una cuenta de $300 se cobraba en $10.23; una propina como cadena concatenaba y el payout salía en $19,555.54 en vez de $214.90; un `amount` no numérico borraba pagos previos de la mesa. Además `encodeURIComponent` en `ecartpayService.getOrder` (path traversal con `%2F`). 107 pruebas nuevas. | commit 671fcb1; PR #390 |
| Lun 14 | Validación de entrada con zod (#332 parte 1): middleware `validate` con modos `observar` / `exigir`, primitivas (dinero, ids, mesa, cantidades), esquemas de pagos y Flex Bill montados en observación, y un corpus de llamadas reales de los 6 frontends (repo, commit, archivo:línea). 159 pruebas nuevas; el corpus ya detectó un fallo de zod 4 antes de producción. | commit 758085a; PR #391 |
| Jue 17 | Merge de #390, #391 y #389 (16:29, 16:31 y 17:52 UTC); cierra #334. También se mergeó el PR #16 de even-tap-and-pay (mandar `id_tap_pay_order`, `payment_type`, `selected_item_ids` para que el backend recalcule el monto; abierto el 8 sep). | PRs #390, #391, #389, even-tap-and-pay#16 |
| Jue 17 | Dos huecos encontrados al medir #334: `/health/supabase` respondía siempre 200 porque desestructuraba campos que `supabase-js` no devuelve (issue #394, PR #396, 4 pruebas, handler extraído a `healthController.js`); y el `catch` de `verifyToken` de Clerk (main y partners portal) descartaba el error sin log (issue #395, PR #397, 8 pruebas, sin registrar token). Ambos PRs se mergearon el 21 sep. | commits 8a1d7e3, 4ac54b4; issues #394, #395; PRs #396, #397 |

## 3. Decisiones técnicas

- **zod y no ajv** (aunque ajv ya estaba instalado): `coerceTypes` de ajv acepta `true → 1` y `"Infinity"` como monto y ajv no transforma; en zod el criterio de dinero es una primitiva de tres líneas. ajv se queda para los esquemas guardados en base. zod 4.6.2 fijada exacta, sin dependencias transitivas.
- **Modo observación antes de rechazar:** un esquema escrito leyendo el código del cliente es una hipótesis, no una medición (lección de #377: mergeado y revertido en una hora porque rechazaba `custom_fields` como cadena JSON). Una ruta pasa a `exigir` tras ≥ 7 días sin registros de tráfico legítimo.
- **Reglas del esquema:** prohibido `z.coerce.*`, `looseObject` (para no podar claves que el controller lee), todo opcional es `.nullish()`, el borde valida forma y no estado, y el valor recibido nunca va al log (la misma ruta se montará sobre `/payment-methods`, con datos de tarjeta).
- **Separar el hotfix de dinero (#390) de la infraestructura (#391):** el primero cambia comportamiento, el segundo no; la regla dura del plan es no mezclarlos.
- **Semgrep y no `no-empty` de ESLint** para #334: `no-empty` ignora bloques con comentario (6 de 9) y no ve los 44 `.catch`.
- **No corregir la ruta rota del push de "Nueva orden"** dentro de #389 (cocina no lo recibe desde el commit 9d69ba9 de mayo): reactivarlo es un cambio de producto con riesgo de notificaciones duplicadas; solo se deja un `warn` por orden. (El 18 sep Leo García corrigió la ruta: commit 9238004.)
- **PRs chicos y alcance explícito (#396, #397):** no se tocan los ~233 sitios similares ni los ~12 catch restantes; quedan como seguimiento escrito en los issues. Para poder probar el health check se extrajo el handler porque `app.js` completo rompe bajo Jest (ESM en node_modules).
- **Verificar la verificación:** romper cada patrón de la regla por separado y exigir arnés en rojo; mutación de control en #390 (77 de 107 pruebas en rojo) y #391 (3 en rojo al pasar a `exigir`).

## 4. Contexto del equipo (misma semana)

Desarrollo de Leo García (leo-garcia-xquisito) y commits de la cuenta compartida "Even":

- **even-backend:** historial con folio, nombre y método de pago + endpoint de ticket en PDF (#393), carrera que dejaba dispositivos offline (#392), integración Givex: menú, ciclo de orden y fixes (#399), aclaración de precio con comisión escondida (#398), Excel de transacciones con hoja "Cobros" (desglose por pago), migración de fan-out de métricas del dashboard, fix de provincia Givex, reintento de print jobs sin impresora activa, y fix del `require` roto que bloqueaba el push de cocina (18 sep).
- **Frontends de comensal (even-tap-order-pay, even-pick-and-go, even-flexbill, even-room-service, even-tap-and-pay):** descarga de ticket PDF, comisión plana 2 %/2 %, precio inflado por ítem y quitar la línea de comisión del desglose, imágenes de Givex en CSP, `origin` en custom_fields.
- **admin-portal:** manda el id de cuenta al exportar el Excel (hoja "Cobros").
- Sin actividad: main-portal, even-crew, partners-portal, even-agent.

## 5. Evidencias

- Repos: https://github.com/LetsEven/even-backend · https://github.com/LetsEven/even-tap-and-pay
- PRs even-backend: [#389](https://github.com/LetsEven/even-backend/pull/389) · [#390](https://github.com/LetsEven/even-backend/pull/390) · [#391](https://github.com/LetsEven/even-backend/pull/391) · [#396](https://github.com/LetsEven/even-backend/pull/396) · [#397](https://github.com/LetsEven/even-backend/pull/397)
- PR even-tap-and-pay: [#16](https://github.com/LetsEven/even-tap-and-pay/pull/16)
- Issues creados (17 sep): [#394](https://github.com/LetsEven/even-backend/issues/394), [#395](https://github.com/LetsEven/even-backend/issues/395). Cerrado: #334 (por #389).
- Commits clave: 17d2cf7, 206e5c4, 9a7351f, 671fcb1, 758085a, 8a1d7e3, 4ac54b4.

## 6. Notas y pendientes

- Los commits de Arturo salen con la identidad `Arturo Gomez` / arturogomezgz04@gmail.com (login `ArturoGomezGz`), no con `ArturoGomezDTF`; los PRs sí los abre `ArturoGomezDTF`. Confirmar que ambas cuentas son suyas.
- Hay 2 commits de la cuenta compartida "Even" (Excel con hoja "Cobros", migración de métricas del dashboard) con coautoría de Claude que podrían ser trabajo de Arturo; no se incluyeron en la tabla por no poder atribuirlos. Confirmar con Arturo.
- Los commits del PR #389 del 11 sep (semana 5) se mencionan porque el PR se terminó y mergeó en esta semana.
- #396 y #397 se mergearon el 21 sep (semana 7); se reportan por haberse construido y abierto el 17.
- Los aprendizajes del reporte se infirieron de los commits y PRs: Arturo debe revisarlos y reescribirlos con sus palabras.
- Falta: horas/dedicación (solo si la universidad las pide).

---
## Plantilla reutilizable (otras semanas)
1. Periodo y fuentes · 2. Resumen · 3. Actividades por día · 4. Decisiones técnicas · 5. Contexto del equipo · 6. Evidencias · 7. Notas y pendientes
