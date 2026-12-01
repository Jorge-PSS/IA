# Pipeline documental (sesión 12)

Extracción estructurada, generación con plantilla y validación (comprobaciones deterministas y juez). La estructura y las cifras salen del código y de las herramientas; el LLM solo redacta. Enunciado completo en `sesion_12_documentacion/ejercicios/PRACTICA_12.md`.

| Reto | Entrada | Documento generado |
| --- | --- | --- |
| R1 · DevAssist | Un fichero de código | Informe de revisión: incumplimientos de la guía (`comprobar_estilo`), pruebas propuestas con su resultado (`ejecutar_pruebas`) y propuesta de refactorización explicada |
| R2 · InfraPilot | Una petición de entorno | Solicitud de cambio para el CAB: resumen, recursos, Terraform (`generar_terraform`), coste (`estimar_coste`), cumplimiento (`validar_peticion`), plan de marcha atrás y ventana propuesta |
| R3 · PMO Copilot | Las actas de la semana y el backlog | Informe de estado semanal con historias propuestas a partir de las acciones (validadas con `problemas_preparacion`) |

Los documentos generados se guardan en `salidas/` con la huella del prompt y el modelo usados.
