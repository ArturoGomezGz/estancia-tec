# Estancia profesional — Reportes semanales

Este repositorio reúne los **reportes semanales** de mi estancia profesional del Tecnológico de Monterrey (Instituto Tecnológico y de Estudios Superiores de Monterrey), realizada en **Dataframe**.

## ¿Qué son los reportes?

Cada semana (de domingo a sábado) la universidad solicita un reporte breve, de máximo 3 cuartillas, sobre las actividades realizadas en la estancia. Cada reporte tiene una portada y un cuerpo con cuatro secciones:

1. **Introducción:** resumen autosuficiente de la semana y su periodo.
2. **Actividades:** qué se hizo cada día y con qué resultado (referenciando PRs e issues).
3. **Decisiones técnicas:** qué se eligió, por qué y qué se descartó.
4. **Aprendizajes:** lo aprendido durante la semana.

Los reportes se redactaron a partir de notas de recopilación hechas con el historial de commits, pull requests e issues de la semana.

## Contenido

Carpeta [`reportes/`](reportes/), un archivo `.docx` por semana:

| Semana | Archivo |
|---|---|
| 3 | `reporte-semana-03.docx` |
| 4 | `reporte-semana-04.docx` |
| 5 | `reporte-semana-05.docx` |
| 6 | `reporte-semana-06.docx` |
| 7 | `reporte-semana-07.docx` |
| 8 | `reporte-semana-08.docx` |
| 9 | `reporte-semana-09.docx` |
| 10 | `reporte-semana-10.docx` |
| 11 | `reporte-semana-11.docx` |
| 12 | `reporte-semana-12.docx` |
| 13 | `reporte-semana-13.docx` |
| 14 | `reporte-semana-14.docx` |
| 15 | `reporte-semana-15.docx` |

## Avances

Carpeta [`avances/`](avances/), entregables de avance solicitados por la universidad:

| Avance | Archivo |
|---|---|
| Primer avance | `primer-avance.docx` |
| Segundo avance | `segundo-avance.docx` |

## Reporte final

Carpeta [`reporte-final/`](reporte-final/):

| Archivo | Descripción |
|---|---|
| `reporte-final.docx` | Reporte final (editable) |
| `reporte-final-compilado.pdf` | Reporte final compilado con el primer y segundo avance |
| `instrucciones-reporte-final.pdf` | Formato solicitado por la universidad |

**Pendiente:** el reporte final aún contiene puntos resaltados en amarillo por actualizar, y el reporte de la semana 16 todavía no existe.

## Recopilación

Carpeta [`recopilacion/`](recopilacion/): notas semanales (`semana-03.md` a `semana-15.md`) hechas con commits, PRs e issues, a partir de las cuales se redactaron los reportes.

La semana 1 corresponde al 9–15 de agosto de 2026; las semanas 1 y 2 aún no están incluidas.

## Dataframe

**Dataframe** es la empresa donde realizo mi estancia. Trabajo en el equipo de desarrollo de software de uno de sus proyectos, Even.

## Even

**Even** es el proyecto en el que trabajo (repositorios de la organización `LetsEven` en GitHub). Es una plataforma para restaurantes que incluye un backend, portales de administración, una app para el personal y varias apps para comensales (pago de cuenta, Tap & Pay, FlexBill, entre otras), además de la integración con un sistema de punto de venta (POS) y con procesadores de pago.

Mi trabajo en Even durante estas semanas se ha concentrado en:

- **Calidad y DevOps del backend:** diagnóstico, pruebas automatizadas, CI, manejo centralizado de errores y logging estructurado.
- **Seguridad y validación:** validación de entradas, documentación de la API con OpenAPI y cierre de rutas sin autenticación.
- **Integración con el POS PoloTab:** sincronización de menú y cuadre de pagos.
- **Flujos de pago:** endurecimiento de los cobros y propuesta de arquitectura de monorepo para las apps de comensal.
