# Acerca: puntos de checado y geocercas

**Documento funcional y técnico de referencia · 4 de diciembre de 2026**  
**Propósito:** explicar la configuración en mapa y la validación de cercanía para completar el diseño de Checador Acerca.  
**Estado:** propuesta para revisión. No constituye autorización para modificar código, datos ni reglas vigentes.

## 1. Qué debe resolver Acerca

Un punto de checado indica **en qué lugar y mediante qué acceso puede registrarse una entrada, descanso, regreso o salida**. Su geocerca delimita la zona desde la que se permite una operación cuando la política exige ubicación.

La geocerca compara dos posiciones distintas: **el lugar configurado por la empresa** y **la ubicación que reporta el dispositivo en ese momento**. La primera no debe moverse automáticamente al recibir la segunda.

Para una pyme, el alta inicial debería permitir configurar un centro, un punto y un círculo en una sola experiencia. Después de guardar, la persona responsable debe entender dónde se puede checar y qué ocurrirá si el teléfono no logra ubicar al trabajador.

| Concepto | Función en Acerca |
|---|---|
| Centro de trabajo u obra | Contexto operativo: oficina, taller u obra; tiene responsables y personal autorizado. |
| Punto de checado | Acceso lógico asociado con un centro: por ejemplo, “Acceso principal”. Puede utilizar QR/NFC u otra modalidad admitida. |
| Geocerca | Regla espacial: coordenada de referencia y radio permitido, además de su vigencia y política. |
| Placa QR o etiqueta NFC | Medio para abrir el acceso al punto. Su lectura no demuestra presencia ni identidad y no registra automáticamente asistencia. |
| Marcaje | Acción intencional recibida y confirmada por el servidor. Conserva su contexto y resultado de ubicación. |

**Propuesta de alcance:** comenzar con círculos. Cada punto debe resolver **una sola configuración de geocerca vigente**. En un centro pequeño basta un punto y una zona. Si varios accesos comparten la misma zona, pueden heredarla de una configuración común; si están alejados, requieren zonas diferenciadas. Antes de decidir dónde guardar coordenadas, hay que revisar los modelos existentes de Acerca. Evitar dos radios editables —en centro y punto— sin una precedencia explícita.

El documento de [diseño funcional de Acerca](https://chatgpt.com/library?file_id=libfile_fde3_f-de0830d11a108191932261de34798345_1db25cafbf6081918f874256be9c88b4&account_id=personal) ya distingue centros, puntos, medios QR/NFC, marcajes e incidencias. También prevé ubicación puntual y estados interior, exterior e indeterminado. Aquí se concreta una alternativa para esa experiencia; no se afirma haber auditado su implementación actual.

## 2. Qué se comprobó en TaeConta

**C = operación comprobada; O = opción observada; P = propuesta para Acerca; NC = no comprobado.**

| Evidencia | Alcance y aprendizaje |
|---|---|
| **O:** menú “Sucursales”, pantalla “Centros de Trabajo”. | Ofrece nombre, mapa/búsqueda, latitud, longitud, radio en metros, estado activo y ubicación actual. El radio inicial observado fue 100 m. |
| **C:** apertura y cancelación del alta individual. | Se comprobó el acceso al formulario. No se guardó un centro desde el mapa ni se verificó cómo responde el marcador al pulsar o arrastrar. |
| **C:** importación de dos centros ficticios. | La plantilla usa Nombre, Latitud, Longitud, Radio_Metros y Activo. La previsualización mostró dos filas válidas y se guardaron ambas. |
| **C:** centros de ensayo persistentes. | C01: 0.1, 0.1, radio 100 m; C02: 0.1, 0.2, radio 150 m. Nombres claramente “ENSAYO … NO OPERATIVO”. No representan lugares de trabajo reales. |
| **C:** asignación de centro a trabajadores. | Se verificó al reabrir la ficha; también persistió un cambio de C01 a C02. No se comprobó su efecto sobre marcajes anteriores. |
| **O:** horarios con opción de ubicación requerida. | Sugiere que la exigencia puede depender de la configuración. No se comprobó su precedencia frente a otras reglas. |
| **NC:** checar dentro, fuera o en el borde. | No se capturó la posición física del dispositivo ni se hicieron marcajes geolocalizados. No se conoce la fórmula, tolerancia, antigüedad admitida o tratamiento real de la precisión de TaeConta. |

El recorrido observado fue **Sucursales → Agregar → nombre, posición, radio y activo → Guardar**. Los pasos de selección efectiva en mapa y guardado individual quedaron sin verificar. La creación real comprobada ocurrió mediante importación.

Fuentes: [benchmarking inicial](https://github.com/ingefrain/checador-test/blob/main/Benchmark_TaeConta_Checador_Acerca.md) y [segunda etapa operativa](https://chatgpt.com/library?file_id=libfile_fde3_f-59be8554155c8191af1a9700892b4681_1db25cafbf6081918f874256be9c88b4&account_id=personal). Las reglas y pantallas propuestas desde este punto **no se atribuyen a TaeConta**.

## 3. Alta propuesta: del centro al punto en el mapa

### Recorrido del administrador

1. **Abrir el centro y elegir “Agregar punto”.** Mostrar nombre del centro, nombre del punto y estado.
2. **Elegir la posición.** Buscar una dirección, pulsar en el mapa o capturar coordenadas. La búsqueda presenta una sugerencia; la persona confirma el lugar exacto.
3. **Ajustar el marcador.** Permitir arrastrarlo y mantener sincronizados marcador, latitud, longitud y círculo.
4. **Definir el radio en metros.** Mostrar el círculo de cobertura, el valor numérico y su significado: “Se validará la ubicación del dispositivo dentro de esta zona”.
5. **Definir la política y el alcance.** Indicar si exige ubicación, quién puede utilizar el punto y qué modalidades están admitidas.
6. **Revisar y guardar.** Resumen con centro, punto, posición y radio. Tras respuesta del servidor, mostrar el punto guardado y su acceso QR/NFC conforme al mecanismo existente.

**“Usar mi ubicación” debe ser una acción explícita.** Sirve al administrador que se encuentra físicamente en el lugar. Antes de guardar, debe confirmar el marcador: el dispositivo puede ubicarlo en una calle o edificio cercano. No activar seguimiento continuo ni solicitar ubicación para navegar por el catálogo.

### Campos y validaciones

| Campo | Regla propuesta |
|---|---|
| Centro y nombre del punto | Obligatorios; centro de la organización y dentro del ámbito del administrador. Nombre comprensible, sin exigir IDs visibles. |
| Posición | Selección explícita. El centro inicial del mapa no cuenta como una posición elegida. |
| Latitud / longitud | Valores finitos; latitud entre −90 y 90 y longitud entre −180 y 180. El cero es válido. Conservar signos y evitar inversión de campos. |
| Radio | Número positivo en metros, con límite máximo definido por producto. No confundir radio con diámetro. |
| Exigencia de ubicación | Regla explícita, aplicable a las modalidades y eventos definidos. No deducirla de que exista un mapa. |
| Estado y vigencia | Activo y desde cuándo aplica. Desactivar impide nuevos usos según la política, conservando historia. |
| Personal autorizado | Asignación o alcance vigente. La cercanía por sí sola no autoriza a checar. |
| Nota de ubicación | Opcional: acceso, piso o referencia. No sustituye a las coordenadas. |

Las coordenadas pueden quedar en una sección de detalle, pero deben estar disponibles como alternativa accesible al mapa. La captura debe manejar decimales sin convertir silenciosamente una coma decimal en miles.

### Cómo elegir el centro del círculo

Ubicarlo en el área donde realmente se permite checar: acceso, recepción o zona de reunión. Una dirección postal identifica un inmueble, pero puede colocar el marcador lejos del acceso utilizado.

El radio debe cubrir el área operativa prevista y probarse en sitio. **100 m es un ejemplo inicial, no una recomendación universal.** En un local pequeño podría cubrir negocios vecinos; en una obra amplia podría excluir personal autorizado. Ampliarlo para resolver cualquier fallo de GPS reduce el valor del control.

Un círculo valida distancia horizontal: no identifica piso, interior del edificio, puerta utilizada ni recorrido. Dos puntos superpuestos necesitan un destino explícito, no una selección silenciosa del “más cercano”.

## 4. Qué ocurre al checar

1. La persona abre el punto y se identifica mediante la modalidad autorizada.
2. El servidor verifica organización, relación laboral, punto, centro y permisos vigentes.
3. La persona elige la acción: entrada, inicio de descanso, regreso o salida.
4. Si esa operación exige ubicación, el navegador solicita una medición puntual y muestra el estado de captura.
5. El servidor valida la medición, calcula distancia y decide conforme a la política.
6. Sólo una recepción confirmada produce el comprobante de marcaje. Un fallo de ubicación debe conservar una explicación y una vía de resolución.

| Condición | Resultado esperado |
|---|---|
| Identidad, relación o ámbito no autorizado | No registrar, aunque la posición esté dentro. |
| Punto inactivo o de otra organización | No registrar; no revelar información ajena. |
| Ubicación no requerida para la modalidad | Registrar conforme a las demás reglas; ubicación “No requerida”, no “Dentro”. |
| Ubicación requerida y resultado interior | Continuar con la validación del evento y confirmar si se guarda. |
| Resultado exterior | Informar que está fuera de la zona; no ampliar el radio automáticamente. |
| Resultado indeterminado | Ofrecer reintento o canal autorizado de aclaración. No convertirlo en presencia confirmada. |
| QR/NFC abierto sin acción de checado | No generar marcaje. |

**Entrada y salida deben tener una regla explícita.** Es posible que una empresa quiera exigir cercanía en ambas. Si una salida queda bloqueada porque el trabajador ya salió, Acerca debe permitir una aclaración o captura asistida autorizada según sus facultades, con evidencia y motivo. No inventar la hora de salida ni cerrar la jornada automáticamente.

El centro asignado al trabajador, el punto utilizado y el centro asociado al evento son conceptos distintos. Estar cerca de otro centro permitido no cambia por sí solo el destino de una operación iniciada en un punto concreto.

## 5. Restricción de cercanía y precisión

### Datos necesarios

- **R:** radio autorizado de la geocerca, en metros.
- **d:** distancia calculada por el servidor entre el punto configurado y la posición reportada.
- **a:** precisión horizontal estimada que reporta el dispositivo, en metros.
- **Antigüedad:** diferencia entre la medición y su recepción, con controles de tiempo.

La API del navegador proporciona una estimación de ubicación y precisión; puede usar diferentes fuentes. No garantiza la posición física real. Por eso, incluso una medición aparentemente precisa es evidencia limitada, no una prueba absoluta de presencia. Véase la [especificación de geolocalización del W3C](https://www.w3.org/TR/geolocation/).

### Regla propuesta de tres resultados

Para evitar decisiones engañosas cerca del borde, utilizar el margen de precisión como **criterio operativo de incertidumbre**:

| Resultado | Condición propuesta | Interpretación |
|---|---|---|
| **Interior** | d + a ≤ R | La estimación, con su margen reportado, cabe dentro de la zona. |
| **Exterior** | d − a > R | La estimación, con ese margen, queda fuera. |
| **Indeterminado** | Cualquier otro caso | El margen cruza o toca el límite exterior; pedir mejor medición o revisión. |

Antes de estas comparaciones, rechazar como no evaluables las coordenadas inválidas, mediciones demasiado antiguas o precisión insuficiente. El margen reportado **no es un límite físico certificado**: estas fórmulas son una política propuesta, pendiente de validar con teléfonos reales.

**No usar “radio permitido + precisión” para aprobar.** Una medición mala terminaría permitiendo checar desde más lejos. Tampoco sumar una tolerancia oculta que el administrador no pueda comprender.

Ejemplos con **R = 100 m** y precisión admitida hasta 50 m:

| Distancia d | Precisión a | Resultado propuesto | Motivo |
|---|---|---|---|
| 60 m | 20 m | Interior | 60 + 20 = 80 ≤ 100. |
| 80 m | 20 m | Interior | El límite interior se acepta por política inclusiva. |
| 90 m | 20 m | Indeterminado | El margen cruza el borde. |
| 120 m | 20 m | Indeterminado | El margen aún toca la zona. |
| 130 m | 20 m | Exterior | 130 − 20 = 110 > 100. |
| 10 m | 200 m | Indeterminado | La precisión supera el máximo; no debe aprobarse por cercanía aparente. |

### Valores iniciales para un piloto, no reglas aprobadas

| Parámetro | Propuesta de ensayo | Criterio para ajustarlo |
|---|---|---|
| Radio | 100 m como ejemplo de formulario | Dimensiones y entorno de cada centro; evitar cobertura ajena innecesaria. |
| Precisión máxima | 50 m | Disponibilidad real en teléfonos, interiores y zonas de trabajo. |
| Antigüedad máxima al recibir | 30 segundos | Equilibrio entre frescura y conectividad; no confiar sólo en el reloj del teléfono. |
| Tiempo de espera inicial | 10 segundos | Ofrecer reintento comprensible si vence. |
| Caché solicitada | maximumAge: 0 | Pedir una medición nueva; validar igualmente su tiempo al recibirla. |
| Solicitud de precisión | enableHighAccuracy: true | Es una preferencia del navegador, no una garantía de GPS o exactitud. |

Estos números requieren pruebas de campo. Una política demasiado estricta puede impedir operar aun dentro del lugar. El piloto debe medir reintentos, resultados indeterminados y aclaraciones, sin convertir el radio en una solución automática a todos los fallos.

## 6. Experiencia del trabajador y errores

Usar una medición puntual al iniciar la acción. En una aplicación web, la geolocalización depende de un contexto seguro, permisos y disponibilidad del dispositivo; los parámetros de solicitud se describen en [MDN: getCurrentPosition](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition).

| Estado | Mensaje orientativo y siguiente acción |
|---|---|
| Obteniendo ubicación | “Estamos consultando tu ubicación”. Mostrar espera y una salida clara. |
| Permiso denegado | “El navegador no permitió acceder a tu ubicación”. Explicar cómo habilitarlo o utilizar la alternativa autorizada. No repetir solicitudes en bucle. |
| Ubicación no disponible | “El dispositivo no pudo determinar tu ubicación”. Permitir revisar los servicios de ubicación y reintentar. |
| Tiempo agotado | “No obtuvimos ubicación a tiempo”. Reintentar sin duplicar la intención de checado. |
| Precisión insuficiente | “La ubicación todavía no es suficientemente precisa”. Permitir nueva medición; nunca pedir que abandone un lugar seguro. |
| Fuera de zona | “Estás fuera de la zona permitida para este punto”. Mostrar distancia aproximada y acceso a aclaración si procede. |
| Posición antigua o configuración cambiada | “Necesitamos actualizar la ubicación antes de continuar”. Mantener la acción elegida. |
| Confirmación del servidor | “Entrada registrada”, hora y comprobante. Reservar el éxito para un resultado efectivamente guardado. |
| Respuesta interrumpida | “No pudimos confirmar el resultado”. Consultar la misma operación antes de enviarla como nueva. |

Los errores estándar distinguen permiso denegado, posición no disponible y tiempo agotado; no deben transformarse todos en “fuera del radio”. Referencia: [MDN: códigos de error](https://developer.mozilla.org/en-US/docs/Web/API/GeolocationPositionError/code).

Si se muestra mapa al trabajador, distinguir **círculo permitido**, **posición reportada** y **margen de precisión** con etiquetas, no sólo colores. El mapa es ayuda visual: que no carguen sus imágenes no debe alterar un cálculo válido ni aprobar una posición desconocida.

## 7. Responsabilidades técnicas para Laravel y PostgreSQL

Esta sección describe responsabilidades, no rutas ni tablas existentes. Primero debe localizarse la implementación actual de Acerca para reutilizarla.

| Capa | Responsabilidad |
|---|---|
| Navegador | Selección del punto, captura de ubicación, estado de espera y presentación del resultado. Una comprobación local sólo sirve de orientación. |
| Laravel | Autenticación y ámbito, validación de datos, política vigente, cálculo canónico de distancia, decisión de ubicación, secuencia del evento e idempotencia. |
| PostgreSQL | Configuración vigente, versiones o evidencia suficiente del cambio, marcaje y contexto de decisión; conservación de originales. |
| Reportes | Separar asignación, lugar del evento, resultado de ubicación y filtros de consulta. |

### Validación del servidor

El navegador no debe decidir mediante un campo “estoy dentro”. El servidor obtiene el punto y su geocerca desde datos autorizados, verifica el ámbito y vuelve a calcular la distancia. Tampoco debe confiar en un identificador de organización enviado por el cliente.

Contrato lógico de captura, sujeto a los mecanismos ya existentes:

| Entrada del dispositivo | Origen autoritativo o comprobación |
|---|---|
| Punto y acción solicitada | Punto resuelto y autorizado por servidor; acción válida para la jornada. |
| Latitud, longitud y precisión | Validar formato, rango y coherencia. Son datos reportados por el dispositivo, no hechos garantizados. |
| Momento de medición | Contrastar con recepción del servidor y contexto de la solicitud; detectar antigüedad o fechas incoherentes. |
| Identificador de operación | Usarlo para reconocer reintentos y devolver el mismo comprobante cuando ya existe. |
| Referencia de configuración mostrada | Comparar con la vigente; no aceptarla como fuente de coordenadas o permisos. |

Secuencia conceptual:

~~~
resolver identidad, ámbito, punto e intención
si la operación ya fue confirmada: devolver su comprobante
cargar y comprobar configuración y política vigentes
si cambió la configuración usada en la captura: pedir actualización
si se exige ubicación: validar medición y calcular resultado
si falta un requisito: devolver causa y siguiente acción
validar transición de jornada y guardar una sola vez
devolver comprobante persistente
~~~

La idempotencia debe cubrir reintentos por pérdida de respuesta, sin permitir reutilizar una clave con contenido diferente. Las comprobaciones y el guardado necesitan protección frente a concurrencia.

Una página abierta antes de mover o desactivar el punto no debe seguir operando con la versión anterior. Ante un cambio durante la captura, pedir actualización; no reinterpretar silenciosamente el resultado. Esto no obliga a recalcular marcajes históricos.

### Distancias: metros y orden de coordenadas

Si Acerca ya calcula distancias correctamente, conservar una única implementación del servidor y probarla. No es necesario instalar una extensión para elaborar este diseño.

**Si se utiliza PostGIS**, la variante geography de [ST_DWithin](https://postgis.net/docs/ST_DWithin.html) trabaja con metros; una geometría de latitud/longitud no debe tratar grados como metros. Al construir el punto, [ST_MakePoint](https://postgis.net/docs/ST_MakePoint.html) recibe **X = longitud, Y = latitud**, con el sistema de referencia correspondiente. Un chequeo binario de distancia no sustituye las reglas de precisión, permisos o vigencia.

Para un MVP también puede servir un cálculo geodésico ya existente y probado. Documentar su aproximación y utilizarlo de forma consistente en la decisión y los reportes, sin redondear antes de decidir.

### Mapa: círculo real, no un dibujo fijo

En Leaflet, [Circle](https://leafletjs.com/reference-1.9.4.html#circle) usa radio en metros; CircleMarker usa píxeles. El círculo de la geocerca debe representar metros y conservarlos al cambiar el zoom. Leaflet usa normalmente pares **[latitud, longitud]**, distinto del orden X/Y anterior.

Distinguir biblioteca de mapas, proveedor de imágenes y buscador de direcciones. Para comercializar el SaaS, elegir servicios compatibles con el uso esperado y mantener atribución. El servidor público estándar de imágenes de OpenStreetMap tiene una [política de uso](https://operations.osmfoundation.org/policies/tiles/), no ofrece garantía de disponibilidad y no permite usarlo como fuente de descarga masiva para mapas offline. La validación de distancia no necesita consultar esas imágenes.

## 8. Evidencia, cambios y excepciones

### Qué conservar

Por cada decisión incorporada al registro, conservar al menos: punto y centro del evento, versión de configuración/política, radio y referencia espacial utilizados, distancia calculada, precisión, resultado y motivo, modalidad, hora reportada y recepción del servidor. La retención de coordenadas exactas debe justificarse y limitarse a lo necesario; no duplicarlas en todos los logs.

Separar **resultado geográfico** de **estado de registro**: una ubicación interior no significa que el marcaje se haya guardado; una solicitud rechazada no es una entrada. Si se conservan intentos fallidos para diagnóstico, identificarlos como intentos, con acceso y retención limitados.

Al editar posición o radio, registrar quién, cuándo, motivo y vigencia. Aplicar los cambios a nuevas operaciones; no mover sobre el mapa los hechos históricos ni borrar su configuración de referencia.

### Alcance de la evidencia

- La ubicación pertenece al dispositivo. En una terminal compartida o captura asistida no es automáticamente la posición individual de cada trabajador.
- QR/NFC facilita llegar al punto, pero puede copiarse o compartirse. No sustituye identificación ni controles de acceso.
- Recalcular en servidor evita confiar en una decisión del cliente; no hace imposible falsificar datos de ubicación enviados por un dispositivo.
- No usar IP como sustituto equivalente del GPS. No pedir seguimiento permanente para una validación puntual.
- Restringir consulta de coordenadas a los perfiles y ámbitos pertinentes. No exponerlas en enlaces públicos ni incluir datos personales en la placa.

### Sin conexión y aclaraciones

Cuando la modalidad exige validación online, no mostrar confirmación definitiva sin recepción del servidor. En la captura asistida/offline ya contemplada por Acerca, mantener separados **pendiente de sincronización**, **recibido para revisión** e **incorporado**, según su contrato existente. No añadir aquí una nueva promesa de funcionamiento offline.

Conservar contexto de la captura y su configuración; no sustituir una ubicación antigua por la posición del teléfono al sincronizar. Si no puede acreditarse frescura o política aplicable, tratarlo como caso pendiente de revisión. No omitir silenciosamente el control.

La aclaración debe conservar el motivo y el hecho original; su resolución requiere las facultades vigentes. No otorgar al residente ni al trabajador permisos nuevos por resolver un problema de GPS.

### Reportes sin ambigüedad

En el ensayo de TaeConta, un mismo caso sin coordenadas mostró centro asignado en CSV, “-” en PDF y “Todas las ubicaciones” en Excel. Acerca debe exportar campos con el mismo significado:

| Campo | Significado |
|---|---|
| Centro asignado | Asignación laboral aplicable, con su referencia temporal. |
| Centro / punto del evento | Destino al que quedó vinculado el marcaje. |
| Validación de ubicación | Interior, exterior, indeterminada o no requerida; con causa cuando proceda. |
| Distancia y precisión | Valores reportables si existen y el perfil puede consultarlos; no inventar cero cuando faltan. |
| Filtro del reporte | Alcance de la consulta, separado de cada fila. |

Una falta justificada sin marcaje no debe aparecer como presencia dentro de una geocerca.

## 9. Casos compactos para criterios de aceptación

**Todos son pruebas propuestas para Acerca, no resultados operativos comprobados en TaeConta.** Usar datos sintéticos en un entorno de prueba; las pruebas físicas requieren una persona autorizada en el lugar, sin falsear su posición.

Para GEO-05 a GEO-10: R = 100 m, precisión máxima = 50 m, antigüedad máxima = 30 s y demás requisitos válidos.

| ID | Entrada u operación | Resultado esperado |
|---|---|---|
| GEO-01 | Abrir alta sin seleccionar posición. | No guardar el centro inicial del mapa como ubicación elegida. |
| GEO-02 | Elegir punto y arrastrar marcador. | Coordenadas y círculo se actualizan juntos; al reabrir persiste lo guardado. |
| GEO-03 | Cambiar zoom y radio 100 → 150 m. | El zoom no altera el radio; el cambio numérico sí modifica cobertura. |
| GEO-04 | Latitud 91, radio 0; después coordenada válida con un componente 0. | Rechazar valores inválidos; aceptar el cero geográfico cuando corresponda. |
| GEO-05 | d = 60, a = 20, medición reciente. | Interior; puede continuar la operación. |
| GEO-06 | d = 80, a = 20. | Interior por límite inclusivo propuesto. |
| GEO-07 | d = 90, a = 20; luego d = 120, a = 20. | Indeterminado en ambos; sin marcaje confirmado por esa ubicación. |
| GEO-08 | d = 130, a = 20. | Exterior; no ampliar el radio. |
| GEO-09 | d = 10, a = 200. | Indeterminado por precisión insuficiente. |
| GEO-10 | Medición de 31 s, fecha futura incoherente o precisión ausente. | No aprobar; pedir medición válida con causa específica. |
| GEO-11 | Denegar permiso o agotar espera. | Error adecuado, acción conservada y reintento sin duplicados. |
| GEO-12 | Modalidad con ubicación no requerida. | No solicitarla por defecto; registrar “No requerida”. |
| GEO-13 | Posición interior, pero punto ajeno, inactivo o persona no autorizada. | No registrar ni revelar información de otra organización. |
| GEO-14 | Dos zonas superpuestas; operación iniciada en punto A. | Evaluar A y sus permisos; no cambiar a B silenciosamente. |
| GEO-15 | Abrir QR/NFC sin elegir acción. | Ningún marcaje nuevo. |
| GEO-16 | Guardado exitoso con respuesta perdida; repetir clave de operación. | Un solo marcaje y recuperación del mismo comprobante. |
| GEO-17 | Cambiar radio o desactivar punto durante la captura. | Exigir actualización; mantener intactos los registros anteriores. |
| GEO-18 | Salida fuera de zona o solicitud offline no confirmada. | Sin salida inventada ni éxito falso; ofrecer revisión/modalidad autorizada. |
| GEO-19 | Exportar evento con ubicación y falta justificada sin coordenadas. | Mismos significados en pantalla/CSV/PDF/Excel; ausencia de datos explícita. |
| GEO-20 | Terminal asistida registra a otra persona. | Identificar modalidad y actor; no atribuir su GPS como dispositivo personal del trabajador. |

Además de estos casos, probar en campo con permisos denegados, interiores, señal irregular y teléfonos representativos. El piloto verifica usabilidad y disponibilidad de precisión; no demuestra invulnerabilidad del dispositivo.

## 10. Orden recomendado y decisiones por revisar

Esfuerzo relativo, sin auditoría de código: **B = cambio acotado; M = varias capas o estados; A = alcance amplio**.

| Prioridad | Trabajo | Utilidad operativa | Esfuerzo |
|---|---|---|---|
| P0 | Alta unificada, marcador, círculo en metros, resumen y persistencia. | El cliente configura y entiende dónde puede checar. | M |
| P0 | Autorización en servidor y una política de geocerca vigente por punto. | Evita confundir cercanía con permiso y configuraciones contradictorias. | M |
| P0 | Resultados interior/exterior/indeterminado/no requerida y errores accionables. | Permite operar con ubicación imperfecta sin falsos éxitos. | M |
| P0 | Comprobante, reintento idempotente y contexto histórico. | Reduce duplicados y permite aclarar qué ocurrió. | M–A |
| P1 | Reportes coherentes y resolución autorizada de excepciones. | Facilita supervisión y soporte. | M |
| P1 | Importación con previsualización de coordenadas/radios y errores por fila. | Acelera clientes con varios centros; secundaria para una pyme con uno. | M |
| Después | Polígonos, zonas complejas y automatizaciones por proximidad. | Valor limitado hasta validar el círculo y los flujos principales. | A |

Antes de implementar, revisar: **dónde reside la configuración existente**, qué puntos comparten zona, radio y precisión del piloto, antigüedad admitida, eventos/modalidades que exigen ubicación, tratamiento de salidas exteriores y quién puede resolver excepciones.

No añadir seguimiento continuo, registro automático al entrar en una zona ni biometría como requisito derivado de esta propuesta. La prioridad es un checado intencional, comprensible y comprobable.

**Uso posterior con Codex:** contrastar este documento con los servicios y contratos actuales; convertir únicamente las decisiones aprobadas en cambios y pruebas. Los casos GEO sirven como material reutilizable de aceptación, sin autorizar por sí mismos una implementación.
