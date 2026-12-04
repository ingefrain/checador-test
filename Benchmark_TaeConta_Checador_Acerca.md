# Benchmarking funcional y UX de TaeConta para Checador Acerca

Fecha: 3 de diciembre de 2026 · Revisión de la cuenta de prueba y referencias seleccionadas.

**Conclusión:** priorizar en Acerca el recorrido incorporar personal → checar → revisar jornada → exportar. Las integraciones de TaeConta ofrecen referencias, pero su dependencia de nómina y densidad administrativa añaden fricción.

**Alcance y evidencia.** C = comprobado mediante interacción; O = observado en interfaz, ayuda o captura; H = hipótesis o recomendación. Abrir un formulario comprueba su acceso, no su guardado ni sus reglas. La cuenta estaba sin trabajadores, horarios, centros ni períodos disponibles. No se crearon registros, guardaron configuraciones, conectaron cuentas o dispositivos, aceptaron permisos de cámara/ubicación ni instalaron programas. El informe omite información sensible y enlaces individuales.

## 1. Funcionalidades observadas y recorridos comprobados

Pasos: clics principales desde el menú hasta el punto alcanzado; no representan operaciones completas cuando no se guardó.

| Área | Inicio y pasos comprobados | Información y resultado; límite de verificación |
|---|---|---|
| Asistencia diaria | **C:** Asistencias → abrir Período (2). Asistencias → Ver listado (2). | **O:** filtros por trabajador, sucursal, período y fechas; totales de asistencia, faltas y retardos. **C:** el selector informó que no había períodos y el listado quedó vacío. El tablero diario pidió período de nómina. No se comprobó una jornada con datos. |
| Jornadas, entrada y salida | **C:** Estadísticas → Consultar (2). | **O:** salidas pendientes, jornadas completas, horas por trabajador y cumplimiento semanal; el reporte ofrece entrada, salida y origen. **C:** la consulta por fechas finalizó sin registros. No se verificaron cálculos, detalle de marcajes, correcciones ni turnos nocturnos. |
| Descansos | **C:** Horarios → Nuevo horario → Domingo (3). | **O:** entrada, salida, “Hora de Comida” y “Fin de Descanso” por día; controles para día activo y ubicación. **C:** cambiar de día mostró su configuración. No se guardó ni se comprobó el registro de descansos o descansos múltiples. |
| Faltas justificadas e incidencias | **C:** Asistencias → Falta justificada (2). | **O:** trabajador, fecha, motivo de hasta 2,000 caracteres y justificante PDF/imagen de hasta 10 MB. **C:** abrió el formulario, con envío deshabilitado al estar vacío. No se comprobó alta, revisión, resolución o historial de incidencias; las facultades de incidencias aparecen en el formulario de supervisores. |
| Estadísticas | **C:** Estadísticas → Consultar (2). | **O:** puntualidad, retardos, faltas, pendientes de salida, horas semanales, distribución y tendencias. **C:** mostró “Consultando…” y después resultados vacíos. La meta visible de 48 h no debe trasladarse como regla a Acerca. |
| Reportes y exportaciones | **C:** Asistencias → Exportar PDF (2); también se pulsó Exportar Excel. **C:** acceso a Reportes dinámicos (1). | **O:** PDF consolidado o ZIP por sucursal; la separación estaba deshabilitada por falta de sucursales autorizadas. Excel pasó por “Generando…” y regresó al botón: descarga y contenido no verificados. El constructor pide nombre, fuente, columnas y fechas; ofrece guardar, previsualizar y exportar PDF/CSV. No se guardó una definición ni se validó un archivo final. |
| Incorporación de trabajadores | **C:** Trabajadores → Agregar trabajador (2). | **O:** identidad y contacto, puesto/departamento, ingreso/baja, horario, sucursal, parámetros de pago, fiscales y bancarios en un panel largo. **C:** apertura y cancelación; obligatoriedad y guardado no comprobados. |
| Horarios | **C:** Horarios → Nuevo horario (2). | **O:** nombre, semana, días, cuatro horas, modo libre y botones “Programar configuración” y “Aplicar a todos”. La ayuda anuncia cambios desde una fecha. No se ejecutaron esos botones ni se comprobó la vigencia. |
| Centros y geocercas | **C:** Sucursales → Agregar (2). | **O:** nombre, mapa/búsqueda, coordenadas, radio inicial de 100 m, estado activo y ubicación actual. **C:** apertura y cancelación. No se solicitó ubicación ni se probó aceptación/rechazo dentro o fuera del radio. |
| Checador externo | **C:** QR de asistencia → Abrir dirección (2). | **O:** validación facial, ubicación y prueba de vida con dos parpadeos. **C:** abrió el checador y mostró cámara inactiva y fallo al obtener ubicación. No hubo marcaje. La frase de éxito formaba parte de las indicaciones: no se interpretó como confirmación real. |
| Supervisores | **C:** Usuarios de asistencia → Crear usuario (2). | **O:** cuenta, alcance de sucursales y permisos por área/acción. La pantalla aclara que son supervisores, no el listado de trabajadores. No se creó acceso ni se probó el aislamiento entre ámbitos. |

**Revisión secundaria.** **C/O:** Carga masiva de trabajadores abre en dos pasos y muestra plantilla Excel/CSV, catálogos y especificaciones desplegables; no se descargó ni importó. La captura de horarios añade días y cruce al día siguiente, sin comprobar su procesamiento. WhatsApp estaba sin conexión, anuncia cobro separado y requiere crear conexión mediante QR; no se inició. Huella muestra asociación entre usuarios del equipo y trabajadores, dispositivos y última comunicación; distingue un equipo declarado validado de modelos candidatos. Windows Hello expone instalación, actualización y ayuda; ésta declara que la huella se registra en Windows, afirmación no auditada. Registro facial muestra selección de trabajador y diagnóstico técnico extendido; no se capturaron rostros.

## 2. Soluciones UX que merece la pena adoptar

- **O → H:** listados primero y alta bajo demanda, con cancelación clara.
- **O → H:** explicar junto al campo sus consecuencias: baja sin borrar historia, alcance del supervisor y asignación de centro.
- **O → H:** separar jornada completa de salida pendiente y mostrar el origen de los registros. Ayuda a detectar qué requiere atención.
- **C/O → H:** estados de consulta en curso, formatos y límites de adjuntos visibles, y acciones deshabilitadas cuando falta un requisito. Acerca debería explicar también cómo resolverlo.
- **O → H:** edición semanal visual, mapa con radio y plantillas con ejemplos/catálogos.

## 3. Aspectos que debemos evitar

- **C/O:** exigir un período de nómina para consultar el tablero diario cuando estadísticas sí admite fechas. **H:** abrir Acerca en “Hoy”, sin preparación de nómina.
- **O:** el alta concentra asistencia, pago y fiscalidad; el listado incluye banco y domicilio fiscal. **H:** pedir primero lo indispensable para checar y relegar datos opcionales.
- **O:** alternancia entre trabajador/colaborador, sucursal/centro y comida/descanso; “Usuarios de asistencia” requiere explicar que son supervisores. **H:** vocabulario consistente y responsabilidades claras.
- **O:** diagnóstico facial y mensajes sobre fuentes persistidas, IDs o definiciones versionadas en la operación normal. **H:** detalle técnico bajo ayuda o soporte.
- **C/O:** contadores en cero antes de disponer de información y abundancia de paneles vacíos. **H:** distinguir “sin configurar”, “sin registros” y un cero calculado.
- **O:** “Aplicar a todos” no precisa su alcance y los días incluyen dos botones “M”. **H:** nombres completos/accesibles y confirmación explícita del alcance antes de guardar.
- **C/O:** en el checador, indicaciones de éxito conviven con errores de cámara/ubicación. **H:** reservar el comprobante de éxito para una recepción confirmada y mostrar la siguiente acción ante el fallo.

## 4. Oportunidades de diferenciación para Acerca

Son **H comerciales**, no ventajas demostradas ni carencias generales confirmadas de TaeConta.

1. **Comenzar con lo mínimo:** empresa, personal, centro/medio de checado y horario cuando corresponda; mostrar qué falta para operar.
2. **Supervisión por excepciones:** “quién está trabajando”, “quién tiene salida pendiente” y “qué aclaraciones requieren revisión”, con acceso al detalle.
3. **Checado claro y verificable:** entrada, descanso, regreso y salida intencionales, recibo persistente y recuperación sin duplicados.
4. **Operación en campo:** presentar captura asistida y estados offline/sincronización sólo conforme a capacidades ya aceptadas y validadas.
5. **Confianza para trabajador y empresa:** distinguir previsto, registrado, calculado y ajustado; conservar originales y explicar las correcciones.

Validar con pymes el ahorro de tiempo y la disposición de pago; este análisis no los demuestra.

## 5. Mejoras recomendadas para el MVP

Propuestas para revisar en la conversación de diseño. El esfuerzo es relativo: **B** = interfaz acotada; **M** = varios recorridos/estados; **A** = integración o reglas amplias. No son estimaciones de calendario. No se auditó el código de Acerca; si una capacidad ya existe, se recomienda completar o validar su experiencia, no reconstruirla.

| Orden | Mejora propuesta | Utilidad y facilidad para el cliente | Esfuerzo |
|---|---|---|---|
| P0 · 1 | Completar checado → recibo → consulta de jornada, incluidos espera, error y reintento. | Muy alta: termina la tarea principal y permite saber si quedó registrada. | M |
| P0 · 2 | Asistencia de hoy por centro/persona/estado, con pendientes y enlace al detalle. | Muy alta: revisión diaria directa, sin depender de nómina. | M |
| P0 · 3 | Alta mínima de personal y ficha unificada con horario, centro y acceso según necesidad. | Alta: menos captura y menos confusión entre persona y cuenta. | M |
| P0 · 4 | Revisar faltas/aclaraciones con motivo, evidencia, estado y trazabilidad, conservando originales. | Alta: resuelve excepciones sin perder la historia. | M–A |
| P0 · 5 | Reporte fijo por fechas con exportación básica y estados de jornadas incompletas. | Alta: resultado útil para administración sin construir una definición. | M |
| P1 · 6 | Completar horarios/asignación con resumen semanal, descanso, vigencia y cruce de día explícito. | Alta: reduce interpretaciones y cambios involuntarios. | M |
| P1 · 7 | Completar centro/geocerca con radio visible y mensajes de ubicación interior, exterior o indeterminada. | Alta para clientes que usan ubicación; configuración guiada. | M |
| P1 · 8 | Estados vacíos orientados a la acción, vocabulario consistente y métricas básicas explicadas. | Alta: aclara el siguiente paso; retirar datos técnicos suele ser sencillo. | B–M |
| P2 · 9 | Importación simple con previsualización, errores por fila y resultado comprensible. | Alta cuando el volumen de personal justifique la preparación del archivo. | M–A |

Validación propuesta: incorporar personal, checar, localizar la jornada y obtener el reporte entendiendo cualquier bloqueo. No se repitió aquí la prueba integral de Acerca.

## 6. Funcionalidades que conviene posponer

- Constructor libre de reportes, múltiples definiciones y ZIP por sucursal: comenzar con reportes fijos útiles.
- WhatsApp: diferir hasta validar necesidad, costos y operación de vinculación/soporte.
- Reconocimiento facial, lectores biométricos y Windows Hello: requieren validación específica, dispositivos, instalación o tratamiento biométrico; no son requisito para vender el primer recorrido de asistencia.
- Prenómina, cálculos salariales y exigencia de datos fiscales/bancarios: mantenerlos fuera de la incorporación básica.
- Rankings y analítica extensa: priorizar métricas explicables y registros completos.

**Pendiente de comprobación:** alta y asignaciones guardadas, jornada con entrada/descanso/regreso/salida, cruce nocturno, incidencia resuelta, geocerca real y archivos exportados. Verificarlos requeriría autorización previa para datos ficticios y, en ciertos casos, un entorno/dispositivo de prueba. Ninguna ausencia de comprobación significa que TaeConta carezca de la función.

**Fuentes:** navegación autorizada de [TaeConta](https://taeconta.com/panel/empresa/asistencias); capturas seleccionadas de [asistencia](https://github.com/ingefrain/checador-test/blob/main/asistencias/inicio.JPG), [carga de horarios](https://github.com/ingefrain/checador-test/blob/main/horarios/cargamasiva.JPG) y [reportes](https://github.com/ingefrain/checador-test/blob/main/reportes-dinamicos/inicio.JPG); documento de contexto de Acerca `ACERCA_ETAPA_INTERMEDIA_DISENO_FUNCIONAL_UX.md`. Las capturas respaldan observaciones visuales, no operaciones exitosas. Este informe es una referencia de diseño; no aprueba implementación ni modifica el alcance del producto.
