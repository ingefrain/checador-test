# TaeConta: segunda etapa de benchmarking operativo

**Complemento del [informe inicial](https://github.com/ingefrain/checador-test/blob/main/Benchmark_TaeConta_Checador_Acerca.md).** Pruebas del 3 de diciembre de 2026, con la cuenta en período de prueba activo.

**Resultado principal:** quedaron guardados **2 de los 6 trabajadores previstos**, los **2 horarios**, los **2 centros**, una falta justificada ficticia y una definición de reporte. Se descargaron y analizaron Excel, PDF y CSV. Los cuatro trabajadores restantes quedaron bloqueados por la falta de más RFC de ensayo del proveedor y el rechazo de duplicados. No se inventaron otros RFC.

**C** = operación comprobada; **O** = opción o regla observada; **P** = comprobación parcial; **B** = prueba bloqueada; **H** = propuesta para Acerca. Un resultado esperado es un criterio independiente de prueba, no una descripción del comportamiento de TaeConta.

## 1. Escenario y límites efectivos

| Recurso | Estado final comprobado |
|---|---|
| T01 / ENS-T01 | Alta individual; ingreso 01/12/2026; H01 y C01 asignados y verificados al reabrir. |
| T02 / ENS-T02 | Alta por importación; ingreso 01/12/2026; inicialmente H01/C01; cambio a H02/C02 guardado y verificado al reabrir. |
| T03–T05 | Filas de ensayo excluidas por RFC vacío. No se guardaron. |
| T06 | Fila de ensayo rechazada porque reutilizaba el RFC de T01. No se guardó. |
| H01, ID 114 | Lunes a viernes, 08:00–17:00; descanso 14:00–15:00. |
| H02, ID 115 | Lunes a viernes, 22:00–06:00; descanso 02:00–03:00. Guardado mediante alta individual. El cálculo nocturno con marcajes no se comprobó. |
| C01, ID 132 / C02, ID 133 | “ENSAYO ACERCA … NO OPERATIVO”; coordenadas ficticias 0.1/0.1 y 0.1/0.2; radios 100 y 150 m; activos. |
| Incidencia 4081 | T01, 02/12/2026, falta justificada; motivo de ensayo y PDF claramente ficticio. |
| Reporte REP01 | “ENSAYO ACERCA REP01 ASISTENCIA”; 14 columnas, rango 01–03/12/2026; una fila exportada. |

Los únicos RFC utilizados fueron los dos ejemplos de las plantillas: PELJ800101ABC y ROMA920202XYZ. No se utilizaron sus nombres, contactos, cuentas bancarias, CURP o NSS de ejemplo. El salario 500 y la periodicidad 04 de T02 son parámetros ficticios del ensayo de importación; no se ejecutaron cálculos ni operaciones de nómina reales.

No se modificaron registros ajenos al ensayo, Acerca, código, prototipos ni bases de datos de Acerca. No se eliminaron registros ni se restableció la cuenta. No se conectaron servicios, dispositivos o cuentas; no se capturaron biometría ni posición del dispositivo.

## 2. Plantillas e incorporación

Se descargaron las tres plantillas XLSX y el CSV de trabajadores. Se leyeron sus hojas y tipos de datos; las importaciones usaron copias con los ejemplos sustituidos.

| Plantilla | Requeridos según la interfaz (O) | Opcionales según la interfaz/plantilla (O) |
|---|---|---|
| Trabajadores: 22 columnas | RFC, Nombre, Fecha_Inicio, Salario_Diario, Periodicidad_Pago. | Horario_ID, Sucursal_ID, CURP, NSS, número de empleado, teléfono, correo, departamento, puesto, banco/cuenta, SDI, código postal, contrato, jornada, régimen y riesgo. |
| Horarios: 11 columnas | Nombre, Hora_Entrada, Hora_Salida. | Descansos, días, cruce de día, descripción, modo libre, tipo de salida y ubicación requerida. |
| Centros: 5 columnas | Nombre, Latitud, Longitud, Radio_Metros. | Activo. |

**C:** el alta individual rechazó RFC vacío y aceptó un RFC de ejemplo sin exigir salario, periodicidad o fecha de ingreso. La fecha se añadió después. La carga masiva declara requisitos distintos; sólo se probó negativamente la omisión del RFC, no cada campo obligatorio.

**C:** la plantilla actualizada incluyó catálogos de horarios 114/115 y centros 132/133. La relación se captura por ID; al abrir la ficha de T02 se comprobaron las asignaciones importadas. La primera plantilla, descargada sin horarios, contenía el ID 57 como ejemplo: no debe confundirse un valor ilustrativo con un catálogo vigente.

| Caso | Entrada y operación | Resultado comprobado | Esperado independiente / fricción / recomendación (H) |
|---|---|---|---|
| Alta individual | T01 sin RFC; después RFC de ejemplo. | Error junto al campo; alta guardada al completarlo. | Informar requisitos antes del envío y conservar lo capturado. Acerca debe pedir sólo los datos necesarios para asistencia. |
| Importar centros | Dos filas con nombre, coordenadas y radio. | Previsualización: 2 válidos; guardado: 2 centros. | Buena referencia: validar, mostrar alcance y confirmar cantidades. |
| Importar horario | H02, 22:00–06:00, cruce SI y descanso nocturno. | Previsualización válida; 0 guardados. La interfaz informó que el método POST de la ruta de carga no estaba soportado. | Validación previa y guardado deben ser coherentes. No se exploró ni llamó esa ruta directamente. |
| Alternativa individual | Mismo H02 en el editor semanal; aplicar a todos y desactivar sábado/domingo. | Persistieron cinco días y las cuatro horas nocturnas. | Mostrar explícitamente “salida al día siguiente”; falta comprobar la interpretación de marcajes. |
| Importar trabajadores | Cinco filas T02–T06: una nueva válida, tres sin RFC y una con RFC de T01. | Previsualización: 2 válidos y 3 “con advertencias”, aunque las filas decían “Error”. Se procesaron 2: T02 guardado y T06 rechazado por duplicado. Total final: 2 trabajadores. | Validar duplicados antes de confirmar. Distinguir errores de advertencias y resumir todas las filas: 1 guardada, 3 excluidas, 1 rechazada. |
| Cambiar asignaciones | T02 de H01/C01 a H02/C02. | Cambio persistente, comprobado al reabrir. | Explicar vigencia y conservar historia. Sin marcajes anteriores no se pudo probar el efecto temporal. |
| Justificar falta | T01, 02/12, motivo y PDF ficticio. | Registro manual 4081, sin entrada/salida; detalle conserva motivo y adjunto. | Conservar evidencia y diferenciar ausencia justificada, injustificada y jornada incompleta. |

No se volvió a importar un lote ya procesado ni se generaron registros adicionales para forzar duplicados.

## 3. Asistencia, jornadas y estadísticas

**C:** el tablero diario siguió exigiendo un período de nómina, no disponible en esta cuenta. El listado por fechas sí mostró el registro sin período. No se creó nómina para desbloquearlo.

**C:** para la falta justificada, el listado mostró “Falta: Sí” y el detalle “Pendiente de salida”, aun sin entrada. Estadísticas mostró cero salidas pendientes. La justificación se entiende al leer motivo y adjunto; no queda diferenciada en el estado general.

**C:** estadísticas mostró una falta, 100% de faltas sobre un registro evaluable, cero asistencias y cero jornadas completas. Incluyó a T01 en el listado de retardos acumulados con cero retardos. El resumen de asistencia llamó “Total de colaboradores” a 1, aunque existen 2 trabajadores.

**C/O:** ambos trabajadores aparecen con meta semanal de 48 h, cero cumplidas y diferencia −48 h. Con descanso de una hora no trabajado, los horarios de ensayo suman 40 h y 35 h semanales. No se comprobó si la meta de 48 h es una política configurable; no puede atribuirse a los horarios creados ni adoptarse como regla para Acerca.

**B:** en los accesos revisados de asistencia, detalle, horarios, cargas y navegación no se encontró alta manual de entradas/salidas, importación histórica ni simulador. El detalle permite notas y justificantes, no mostró edición de horas. Esto limita esta sesión y no demuestra que el producto carezca de esos mecanismos. No se intentaron eludir controles biométricos o de ubicación.

**O:** el modo libre ofrece asuntos de ingreso, eventos intermedios y salida, y opción de cruzar día; su ayuda menciona movimientos auditados. Se inspeccionó sin guardar un tercer horario. No se comprobaron descansos múltiples reales.

## 4. Reportes descargados y contraste

Los tres formatos contienen el mismo caso de ensayo; se contrastaron sus datos, no sólo la descarga.

| Formato | Estructura y utilidad comprobadas | Problema o límite |
|---|---|---|
| Excel | Hojas “Indicadores” y “Detalle Asistencias”; 15 columnas de detalle y una fila. Indicadores numéricos para conteos. | Fecha de detalle y porcentaje como texto. La fila muestra “Todas las ubicaciones” como sucursal y estado “Falta”; no incluye el motivo ni el justificante. |
| PDF | Dos páginas: resumen semanal y detalle. Conserva motivo y nombre/enlace del justificante. | El detalle muestra inicio/fin de comida 14:00/15:00 sin que se hayan registrado esos movimientos. Presenta sucursal “-”. El resumen extiende visualmente la semana fuera del rango 01–03/12. |
| CSV dinámico | Una cabecera de 14 campos y una fila; fecha ISO, número de empleado, centro asignado y ID 4081. “No registrado” en entrada, salida, comidas y horas. | Estado “Falta” sin distinguir justificación. No había columnas de motivo/justificación entre las opciones observadas. |

**Hallazgo prioritario:** el PDF muestra horas de descanso coincidentes con el horario previsto, mientras Excel y CSV las dejan sin registrar. La presentación no aclara ese origen. No hay evidencia de marcajes de descanso. Acerca debe separar previsto, registrado y calculado, y exportar el mismo significado en todos los formatos.

**C:** guardar REP01 habilitó previsualización y exportación; la previsualización y el CSV tuvieron una fila. La auditoría mostró creación, previsualización y exportación. Tras exportar, la selección visible de columnas pasó a cero; volver a seleccionar la definición recuperó las 14 columnas. No se guardó ese estado vacío.

## 5. Casos reutilizables para Acerca

El paquete incluye datos, operaciones, resultados observados, expectativas independientes, fricción y recomendaciones en JSON. Las expectativas usan una **política de ensayo propuesta**: tolerancia cero y descansos no trabajados; deberán revisarse en el diseño de Acerca.

| Caso | Datos de prueba propuestos | Expectativa independiente | Estado en TaeConta |
|---|---|---|---|
| J01 Completa | 08:00, descanso 14:00–15:00, salida 17:00. | 480 min trabajados; jornada completa. | B: sin canal de marcajes disponible. |
| J02 Retardo | Entrada 08:12; resto igual. | Retardo 12 min; trabajo 468 min. | B. |
| J03 Salida anticipada | Salida 16:30; resto igual. | Anticipación 30 min; trabajo 450 min. | B. |
| J04 Descanso fijo | Descanso real 14:05–15:05. | Conservar horas reales; 60 min de descanso y 480 trabajados. | P: horario fijo guardado; marcajes B. |
| J05 Múltiples descansos | 10:00–10:10 y 14:00–15:00; 08:00–17:00. | Dos descansos, 70 min; trabajo 470 min. | O del modo libre; operación B. |
| J06 Incompleta | Sólo entrada 08:00. | Salida pendiente; duración sin cerrar; no inventar salida. | B. |
| J07 Justificada | T01, 02/12, motivo y PDF; sin marcajes. | Ausencia justificada; sin salida pendiente ni horas fabricadas. | C: registro y exportaciones; diferencias descritas arriba. |
| J08 Tiempo adicional | Salida 18:00; descanso de una hora. | Trabajo 540 min; 60 adicionales, separados de autorización/pago. | B. |
| J09 Cambio de centro | C01 en D1; cambio vigente a C02 en D2. | Conservar centro histórico de cada hecho y vigencia. | P: asignación cambiada; historia con marcajes B. |
| J10 Nocturna | 22:00–06:00 del día siguiente; descanso 02:00–03:00. | Una jornada anclada a la entrada; trabajo 420 min. | P: horario guardado; cálculo con marcajes B. |

No se presentan estas expectativas como cálculos comprobados de TaeConta ni como criterios ya aprobados para implementar.

## 6. Prioridades para el MVP

| Prioridad | Recomendación concreta (H) | Valor para el cliente | Esfuerzo relativo |
|---|---|---|---|
| P0 | Unificar estados: ausencia justificada/injustificada, jornada abierta/completa y pendiente de revisión. | Evita interpretar una ausencia como salida olvidada. | Medio. |
| P0 | Separar horario previsto, hechos registrados y cálculo; mantener coherencia entre pantalla, Excel, PDF y CSV. | Confianza en asistencia y reportes. | Medio–alto. |
| P0 | Completar checado, comprobante, detalle y reporte básico por fechas, sin depender de nómina. | Recorrido cotidiano completo. | Medio. |
| P1 | Importación con validación de servidor previa, errores por fila, duplicados y balance final de todas las filas. | Incorporación rápida y recuperación clara. | Medio–alto. |
| P1 | Ficha mínima de personal y asignaciones con vigencia comprensible. Evitar fiscalidad obligatoria para asistencia. | Menos captura y soporte. | Medio. |
| P1 | Explicar población de indicadores y origen de metas; diferenciar centro asignado de centro del marcaje. | Comparaciones interpretables. | Bajo–medio. |

Mantener pospuestos biometría, Windows Hello, WhatsApp, prenómina y un constructor extenso de reportes. La exportación fija, consistente y verificable aporta valor antes de esas integraciones.

**Entrega reutilizable:** JSON de casos y manifestación del estado final, entradas XLSX de ensayo, justificante ficticio y las tres exportaciones originales. No incluye capturas rutinarias ni herramientas de automatización.

**Condiciones para ampliar la comprobación:** cuatro identificadores de ensayo adicionales admitidos por el proveedor y un mecanismo ordinario de captura/simulación de marcajes. De no existir, los escenarios bloqueados deben reproducirse directamente en un entorno de prueba de Acerca durante su validación autorizada. Este complemento no autoriza implementación ni convierte propuestas en decisiones aprobadas.
