# SecurityForge · S000 · Discovery y arquitectura inicial

Estado propuesto. El alcance adoptado para diseñar es la revisión de repositorios y pull requests autorizados. El propietario del producto decide el piloto y aprueba las decisiones que vinculan el arranque del MVP. Presupuesto adicional inicial de USD 0 como supuesto de trabajo. Repositorio público por decisión del propietario.

## Objetivo y límites

Un mantenedor debe poder responder qué hallazgo introdujo un cambio, qué acción requiere y qué decidió la política. La unidad de evaluación es el par base/candidato de Git, vinculado a una versión de política y a cobertura observada. El piloto usa un solo ecosistema de dependencias, por seleccionar, y dos familias de hallazgos. Se difieren infraestructura, monitoreo en producción, interfaz web, corrección automática y activación de bloqueos de CI.

## Metodología

Discovery → Project Manifest → ADR → criterios verificables → plan de bootstrap → revisión de alcance → Sprint 001. Git conserva la decisión, la especificación y la evidencia. CACCP recupera rama, HEAD, referencias, checkpoint y handoff. Una comprobación de esquema acredita forma y trazabilidad. Cada criterio requiere evidencia del comportamiento y un dictamen independiente antes de declararse aceptado.

## Funciones y criterios

| Requisito | Función propuesta | Criterio y evidencia esperada en S001 |
|---|---|---|
| SF-R01 | Importar y normalizar reportes de secretos y dependencias de herramientas defensivas existentes. Registrar estado y versión por origen. | AC-001. Dos fixtures sintéticos válidos producen hallazgos normalizados. Un formato desconocido o una importación parcial deja cobertura incompleta. Pruebas de contrato por adaptador. |
| SF-R02 | Comparar resultados del mismo alcance en base y candidato. Distinguir hallazgos nuevos, previos e indeterminados. | AC-002. Mover una línea conserva la identidad de un hallazgo. Una base ausente o incompatible deja la comparación indeterminada. Casos de regresión con fixtures comparables e incompatibles. |
| SF-R03 | Evaluar política versionada con severidad, cobertura y excepciones aprobadas, acotadas y con caducidad. | AC-003. Un hallazgo nuevo que cruza el umbral bloquea. Una excepción vigente y aplicable se registra. En el instante de vencimiento vuelve a aplicar la regla. Pruebas de tabla con reloj explícito. |
| SF-R04 | Emitir salida JSON versionada y resumen de CLI que vinculen revisión, política, cobertura y acción. | AC-004. Entradas idénticas, incluido el instante de evaluación, producen un dictamen estable. El valor de un secreto sintético se omite de la salida y de los errores. Pruebas de esquema, repetición y redacción. |

## Contrato de decisión propuesto

| Situación | Estado | Salida CLI |
|---|---|---|
| Existe un hallazgo confirmado que la política bloquea | BLOQUEADO. Si también falta cobertura, el reporte conserva ese dato. | 10 |
| Falta un reporte requerido, su vigencia es insuficiente o la base es incompatible y no existe un bloqueo confirmado | INCOMPLETO | 20 |
| Cobertura requerida completa y sin hallazgos bloqueantes | APROBADO | 0 |

La política y las excepciones aplicadas proceden de una fuente confiable definida por el mantenedor. Un cambio en evaluación puede proponer una política para revisión posterior. El piloto limita tamaño de entrada y tiempo de ejecución, valida archivos como datos y evita ejecutar scripts del repositorio evaluado. La evidencia sobre secretos conserva regla y ubicación, sin guardar el valor. Para dependencias se incluye ecosistema, identificador y versión observada. La red se limita a fuentes de advisories aprobadas si algún adaptador la requiere.

## Decisiones propuestas

- **DC-001 · Núcleo local y adaptadores de reportes.** Consumir reportes desde una CLI con evaluador determinista. Frente a construir escáneres propios, se reduce mantenimiento de reglas y catálogos. Queda el costo de validar cambios de formato, versiones y cobertura. Python 3.12+ es candidato de bootstrap, pendiente de revisión.
- **DC-002 · Introducción gradual.** Iniciar con reporte informativo sobre un repositorio piloto, medir falsos positivos y latencia, y aprobar por separado el cambio a bloqueo. Se reduce el riesgo de frenar PR por deuda histórica a cambio de posponer enforcement. Medir p50/p95, proporción de ejecuciones completas y hallazgos descartados tras revisión. Fijar límites a partir de esa evidencia.
- **DC-003 · Integración con PipelineForge mediante contrato JSON y códigos de salida.** Permite iterar los dos repositorios por separado. Requiere pruebas de compatibilidad entre versiones cuando exista integración real.

## Plan y salida del sprint

| Tarea | Entregable | Estado |
|---|---|---|
| S000-01 | Discovery y Project Manifest validados por CLI | Validado en Discovery |
| S000-02 | Definición del producto, ADR y matriz de criterios | Propuesto, revisión pendiente |
| S000-03 | Perfil y plan de bootstrap de solo lectura | Plan inicial validado localmente |
| S000-04 | Checkpoint y handoff verificables por Git | Validado en Discovery |
| S000-05 | Decisión del propietario sobre ecosistema, repositorio piloto, stack y plan exacto | Pendiente |

La salida de S000 requiere revisión independiente del alcance, contratos y evidencia, más resolución de las decisiones de S000-05 que sean necesarias para el siguiente sprint. S001 implementaría normalización, comparación y motor de políticas con fixtures. La integración con PipelineForge se valida en un sprint posterior.
