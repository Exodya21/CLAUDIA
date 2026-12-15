# Informe técnico · Super Ficha Laboral

Fecha del informe: 15/12/2026 · Fuente: código del repositorio (rama de trabajo) y `LEEME_TRASPASO.md`
Estado verificado: **155 de 155 pruebas automáticas superadas** (`npm test`), sin errores de carga.

---

## 1. Para qué la queremos

### 1.1 El problema

Las entrevistas iniciales las hace un asesor ubicado en Colombia, sin especialización en derecho laboral español. Los casos son sobre todo trabajadoras y trabajadores **sin autorización de trabajo**: empleadas de hogar (internas o externas) y personas del régimen general. Con la entrevista hay que:

1. Recoger hechos completos y coherentes (fechas, empleadores, jornada, salarios, despido, pruebas).
2. Detectar a tiempo los **plazos urgentes** (despido: 20 días hábiles).
3. Calcular lo que se reclama (diferencias con el SMI o el convenio, vacaciones, pagas, indemnizaciones, mora).
4. Redactar la **papeleta de conciliación** con la redacción del despacho y ante el organismo competente.

Sin herramienta, el abogado recibe la información incompleta y desordenada, rehace preguntas y calcula a mano.

### 1.2 El objetivo

La Super Ficha convierte la entrevista en un proceso guiado que termina en un **borrador de papeleta revisable por el abogado**:

| Quién | Qué hace con la ficha |
|---|---|
| Asesor | Sigue las preguntas paso a paso, con pistas en lenguaje sencillo; ve qué falta, qué se contradice y qué es urgente. |
| Abogado | Revisa, decide (calificación, acumulación, coempleadores, sede, forma de cálculo) y descarga la papeleta en Word con el formato del despacho. |
| Despacho | Obtiene datos estructurados de cada caso, preparados para integrarse con MNProgram en el futuro. |

### 1.3 Lo que **no** es

- No sustituye la validación jurídica: la papeleta **nunca se envía sola** y las frases nuevas salen marcadas «Variante nueva: pendiente de aprobación».
- No da fechas de caducidad definitivas; solo estimaciones prudentes.
- No convierte lo que dice el cliente en hechos probados.
- Hoy es un **prototipo con datos ficticios**: no hay usuarios, ni almacenamiento seguro, ni cifrado. **No deben introducirse datos reales** hasta disponer de la infraestructura del punto 7.

---

## 2. Arquitectura

### 2.1 Una sola página, sin servidor

Todo es un único archivo, `super_ficha_laboral.html` (≈1,8 MB), que se abre en cualquier navegador. No tiene dependencias externas ni conexión a internet: la generación de Word, la lectura de .docx (ZIP + XML con `DecompressionStream`) y los cálculos se hacen en el propio navegador.

La página se construye uniendo las piezas de `fuente/` con `python3 herramientas/construir.py` (o `npm run build`):

```
head.html (estilos y contenedores)
 + v5_original.js   ficha original v5 de la abogada (se conserva entera; se abre desde la revisión)
 + app.js           pantalla de inicio, tipos de ficha A/B/C, utilidades comunes (objeto SF)
 + territorio.js    8.132 municipios: partido judicial, juzgado de lo social, sede MN
 + orgt.js          organismos de conciliación por provincia (tabla del despacho)
 + fc.js            MOTOR: modelo de datos, cálculos, evaluación, plazos, papeleta, pruebas (objeto FC)
 + fc_docx.js       Word (papeleta y ficha) generado a mano, sin librerías
 + fc_ui.js         pantallas y botones de las fichas
 + fc_import.js     relleno desde un Word libre, interpretado por Claude
 + fc_plantilla.js  relleno desde la plantilla de entrevista en Word, sin Claude
 + window.CONVENIOS catálogo generado a partir de convenios/<carpeta>/resumen.json
```

### 2.2 Tipos de ficha

| Ficha | Caso | Motor |
|---|---|---|
| A | Régimen general **con** permiso de trabajo | Formulario de `app.js` |
| B | Régimen general **sin** papeles | Motor de la C con `reg='general'` (convenio colectivo, empresa con CIF) |
| C | Empleada de hogar **sin** papeles | Motor completo `fc.js` (RD 1620/2011, presencia, internas, cuidados) |

Si en una ficha B o C se declara permiso de trabajo, la evaluación avisa de que la ficha no corresponde y propone la A.

### 2.3 Modelo de datos

- Cada ficha es un objeto JSON con `id` estable (`F-AAAAMMDD-XXXX`), versión `v:2` y contenido `c`.
- Las personas tienen id propio y el resto de la ficha las referencia (un nombre no se escribe dos veces).
- **Tres capas separadas**, base del diseño:
  1. Lo que **declara el cliente** (`c.*`).
  2. Lo que **se calcula** (`FC.calcT1`, `FC.calcT2`, `FC.calcJ`, `FC.totales`…), nunca guardado como dato.
  3. Lo que **decide el abogado** (`c.abg`): calificación, acumulación, coempleadores, sede, pagas, forma de vacaciones…
- `FC.migrate` / `FC.normalize` actualizan fichas antiguas; las fichas B de la versión 1 se siguen abriendo con el formulario anterior.
- Persistencia actual: solo memoria del navegador. «Copia de seguridad» exporta el JSON en texto y «Recuperar» lo vuelve a cargar.

---

## 3. Cómo funciona la entrevista (pasos)

| Paso | Contenido clave | Controles técnicos |
|---|---|---|
| 0 Filtro | Otro abogado, papeleta o demanda previa, qué reclama | Si no quiere que lo estudiemos: solo contacto (`FC.soloContacto`) |
| 1 Cliente | Identidad, documento, nacionalidad, contacto, padrón, domicilio, cargo sindical | Letra de control de DNI/NIE (`FC.nifCheck`), país emisor, gentilicio en femenino, prefijo telefónico |
| 2 Empleadores y lugares | Fechas, empleadores (y coempleadores), centros, quién vivía en la casa, contrato, autorización, altas | CIF validado (`FC.cifCheck`); CP → provincia → municipio → juzgado de lo social |
| 3 Tareas / Puesto y convenio | C: personas de la casa y cuidadas (dependencia, grado…). B: cargo, categoría, convenio | Menores solo con su edad; carga del `resumen.json` del convenio |
| 4 Jornada | Periodos y semanas modelo con turnos | Turnos que cruzan medianoche, descansos, nocturnidad 22–6, avisos RD 1620/2011 |
| 5 Salarios | Fijo o mes a mes, por horas, pagas, último mes, mes del alta | Botón «Crear los meses del año de reclamación» (`FC.ventana`) |
| 6 Vacaciones | Periodos disfrutados y pagados | Dos formas de descuento calculadas a la vez |
| 7 ¿Qué pasó? | Despido, renuncia, fallecimiento, sigue trabajando; 12 preguntas del despido; burofax; cronología | Plazo de 20 días hábiles con alerta urgente |
| 8 Pruebas | Llaves, audios, conversaciones, una ficha por prueba | Nunca se piden contraseñas |
| 9 Revisión | Pendientes, contradicciones, cálculos, tablas; modo abogado | `FC.evaluate` produce bloqueos, avisos y contradicciones |
| 10 Papeleta | Borrador, Word con formato del despacho, texto | `FC.pap`, `FC.papText`, `fc_docx.js` |

Toda pregunta admite «No lo sabe», «Añadir explicación libre» y marca de obligatoria.

---

## 4. Motor de cálculo (`fc.js`)

Reglas validadas con el despacho; **no se cambian sin el abogado**.

### 4.1 Salario debido

- **Hogar (C):** SMI con prorrata (mensual × 14 / 12). Horas pagables: 40 h efectivas + hasta 20 h de presencia; lo que excede de 40 h efectivas cuenta como presencia. Tope de 60 h (2.136,75 € con el SMI de 2026). Función `FC.horasPag`.
- **Régimen general (B):** el mayor entre la tabla del convenio de su categoría (base + pluses + prorrata de pagas, o anual / 12) y el SMI anual (`FC.salB`), en proporción a la jornada respecto a la del convenio (`FC.fracB`, máximo 1).
- SMI cargados: 2024 (1.134 €), 2025 (1.184 €) y 2026 (1.221 €), verificados. **2023 sin verificar**: ese año no se calcula.

### 4.2 Tablas

1. **Diferencias salariales (T1)**, mes a mes dentro del **año de reclamación** (`FC.ventana`: desde el mismo mes del año anterior, o desde el inicio si es más reciente, hasta el fin de la relación). Meses incompletos siempre entre 30. Un mes sin datos no cuenta como impagado salvo que se marque «No cobró».
2. **Vacaciones (T2):** días trabajados × 30 / 360 (máx. 30 por año, redondeado a 2 decimales), menos lo disfrutado. Base = SMI con prorrata × horas / 40 (máx. 40 h). Se calculan dos formas (restar días o restar dinero) y se usa la mayor, salvo que el abogado elija otra (también «en cada año, la más favorable»).
3. **Pagas extraordinarias** (si se eligen «por separado»).
4. **Mes del alta** y **último mes trabajado**, con tabla y párrafo propios.
5. **Situaciones especiales** (embarazo, permisos, baja, violencia con pruebas, fallecimiento del empleador): aviso, despido nulo cuando procede y tabla de indemnización; fallecimiento del empleador = un mes de salario a 40 h.

### 4.3 Totales

Diferencias + vacaciones + otras partidas − lo abonado al finalizar = **Total Principal**; **mora del 10 %** sobre el Total Principal (indemnizaciones incluidas); **Total Pendiente**, también en letra (`FC.letras`).

### 4.4 Jornada y plazos

- `FC.calcJ` suma horas efectivas, de presencia y nocturnas por semana modelo y avisa si se superan 40 h efectivas, 20 h de presencia, si hay menos de 12 h entre jornadas (10 h en internas) o menos de 36 h de descanso semanal.
- Plazo del despido: 20 días hábiles (lunes a viernes, sin festivos) como **estimación prudente**; la alerta sale aunque falten otros datos.

---

## 5. Territorio y organismo

- `territorio.js` (generado desde el CSV del mapa con `csv_a_territorio.py`): por municipio, partido judicial, **juzgado de lo social** y sede MN.
- `orgt.js` (generado desde el PDF con `pdf_a_organismos.py`): organismo de conciliación por provincia. Por defecto, la del **lugar de trabajo**; si el abogado elige el domicilio del empleador (art. 10.1 LRJS), cambia.
- Ceuta y Melilla no están en la tabla: la papeleta sale «PENDIENTE DE VALIDACIÓN TERRITORIAL».
- Google Maps: solo un botón que abre la búsqueda; la marca «comprobada» se quita sola si cambia la dirección. No hay validación automática (necesitaría clave de API y servidor).

---

## 6. Entradas y salidas

### 6.1 Formas de rellenar la ficha

| Vía | Archivo | Cómo funciona | Coste |
|---|---|---|---|
| Entrevista directa | `fc_ui.js` | El asesor contesta en pantalla | — |
| Plantilla de entrevista en Word | `fc_plantilla.js` | Lee las tablas «Pregunta \| Respuesta» por título (también por estilo P1/P2 o Heading 1/2), con respuestas a la derecha o debajo; fechas, horas, importes y sí/no se normalizan. **Determinista, sin IA** | Gratis |
| Word libre | `fc_import.js` | Extrae el texto del .docx y Claude lo interpreta (capacidad `sample` de la página publicada) | Consumo de IA |
| Convenio colectivo | skills `convenio-colectivo-aplicable` y `convenio-a-markdown` | Se identifica el convenio y se genera `resumen.json`, que la ficha B importa o lleva en su catálogo | Fuera de la página |
| Ficha de empresa (axesor) | `app.js` / `fc.js` | Se pega el texto de la página y Claude rellena los datos de la empresa | Consumo de IA |

Todas las vías **solo rellenan lo que está vacío** y listan lo que falta.

### 6.2 Resultados

- **Papeleta de conciliación** (Word y texto): Arial 12, justificado, sangría 1,24 cm, interlineado 1,5; fechas 01.01.2026; cuatro fórmulas de «DICE»; plural automático con varios empleadores; tablas con cabecera gris; párrafos tomados de los escritos modelo de `datos/`.
- **Ficha en Word** con todas las preguntas y respuestas en orden, más un resumen para el abogado.
- **Excel de preguntas** (`documentacion/Superficha - preguntas y respuestas.xlsx`), generado recorriendo la ficha en el navegador (`preguntas_extraer.js` + `preguntas_excel.py`).

---

## 7. Calidad, límites y lo que falta para producción

### 7.1 Calidad

- 155 pruebas en `FC.runTests()` (cálculos, plazos, papeleta, importadores) y una prueba de punta a punta con Node + jsdom (`npm test`). Estado actual: 155/155, sin errores.

### 7.2 Pendiente de validar por el abogado

- Variantes de redacción marcadas (jornada distinta según el día, modalidad por horas, despido por WhatsApp, párrafo de pagas por separado).
- SMI de 2023; indemnización del hogar (33 días/año, tope 24 mensualidades tras el RDL 16/2022); compensación entre meses pagados por encima del mínimo.
- Dos posibles erratas en la tabla de organismos (Canarias y País Vasco).
- Ficha B: el relleno desde Word libre usa aún las preguntas de la C; no calcula horas extra, antigüedad ni pluses por día.

### 7.3 Infraestructura necesaria antes de usar datos reales

| Necesidad | Motivo |
|---|---|
| Usuarios, contraseñas y roles (asesor / abogado) | Solo el abogado valida y edita lo jurídico |
| Almacenamiento seguro con historial (autor, fecha, valor anterior) | Hoy todo se pierde al cerrar la página |
| Gestión documental protegida | Los archivos de prueba solo viven en la memoria del navegador |
| Correo saliente real | Comprobación del correo del cliente |
| API de Google Maps con clave | Validación automática de direcciones |
| Integración con MNProgram | Identificador de cliente y expediente (no hay conexión ni endpoints comprobados) |
| Calendario de festivos por comunidad | Afinar los plazos |
| Política de tratamiento de datos para la IA | Las vías con Claude envían texto de la entrevista al modelo |

---

## 8. Mantenimiento

1. Editar el archivo correspondiente en `fuente/`.
2. `npm run build` (une todo en `super_ficha_laboral.html`).
3. `npm test` (requiere `npm i` para instalar jsdom): deben pasar todas las pruebas.
4. Para añadir un convenio: procesarlo con la skill `convenio-a-markdown` en `convenios/<carpeta>/` y volver a construir.

Criterios que no se deben romper: no inventar redacción, municipios ni organismos; no poner botones que no funcionen; no pedir contraseñas; no enviar escritos automáticamente; no dar plazos definitivos.

---

## 9. Qué hace Claude exactamente dentro de la Super Ficha

La página pide a claude.ai dos permisos al abrirse: `sample` (pedir a Claude que lea un texto y devuelva datos) y `downloads` (guardar archivos). Si la ficha se abre fuera de claude.ai, esos permisos no existen: las opciones con Claude se ocultan o avisan, y todo lo demás funciona igual.

| Función | Dónde | Qué recibe Claude | Qué devuelve | Archivo |
|---|---|---|---|---|
| Rellenar desde una **ficha antigua en Word libre** | Paso 0, recuadro «Ficha antigua» | El texto del .docx (hasta 150.000 caracteres) | JSON con las respuestas; solo se rellenan preguntas vacías | `fc_import.js` |
| **Leer un convenio** en PDF, Word o texto | Ficha B, paso 3, «Leer el convenio con Claude» | Las partes relevantes del convenio (≈140.000 caracteres) | Tablas, pluses, jornada, pagas, vacaciones, IT y preaviso, con el artículo de cada dato | `fc_ui.js` |
| **Datos de la empresa desde axesor** | Ficha B, paso 2, «Pegar la ficha de axesor» | El texto copiado de la página de la empresa | Razón social, domicilio social, CNAE, actividad y administrador; avisa si el CIF no coincide | `fc_ui.js` |
| Descargar los Word | Paso 10 | Nada (no es IA): solo el permiso de descarga | — | `fc_ui.js` (`FC.dl`) |

Fuera de la página, en Claude Code, están las skills `convenio-colectivo-aplicable` (identifica el convenio; la ficha prepara la petición con «Copiar la petición») y `convenio-a-markdown` (convierte el convenio en `resumen.json` para el catálogo).

**Sin Claude** (código fijo, sin coste y siempre igual): la lectura de la plantilla de entrevista, todos los cálculos, plazos, avisos y contradicciones, el juzgado y el organismo, la redacción de la papeleta y la generación de los Word.

---

## 10. Conexión con MNProgram mediante la plantilla Word

No hay conexión directa (API) entre MNProgram y la Super Ficha. El puente es un archivo: la plantilla «Ficha de entrevista inicial» en Word.

### 10.1 Circuito

1. **En MNProgram**: se rellena la plantilla «Ficha de entrevista inicial» del expediente y se descarga en Word (.docx).
2. **En la Super Ficha**: se abre una ficha nueva (B o C) y, en el paso 0, recuadro **«Ficha nueva (plantilla Ficha de entrevista inicial)»**, se pulsa «Subir plantilla en Word» o se arrastra el archivo.
3. La página lee el Word **sin Claude** (`fc_plantilla.js`) y rellena **solo las preguntas vacías**.
4. Aparece un resumen: respuestas cargadas, respuestas a revisar (nombres partidos en nombre y apellidos, direcciones escritas en una línea, horarios…), preguntas obligatorias sin responder (con enlace a su paso) y datos que no estaban en el Word.
5. El asesor completa lo que falta en la ficha y sigue hasta la revisión y la papeleta.

Si se sube la plantilla en el recuadro de «Ficha antigua», la página la reconoce y la lee igualmente sin Claude.

### 10.2 Cómo reconoce y lee el Word

- **Reconocimiento**: el documento debe contener el texto «FICHA DE ENTREVISTA INICIAL» y al menos una tabla con la cabecera **«Pregunta | Respuesta»**.
- **Apartados**: los títulos de nivel 1 deben estar **numerados** («1. DATOS DEL CLIENTE» … «14. CRONOLOGÍA…», más «DATOS DE LA ENTREVISTA»). El nivel se detecta por el estilo (Título 1/2, Heading 1/2 o P1/P2, en cualquier idioma).
- **Respuestas**: a la derecha de la pregunta o en la fila de debajo. Si una pregunta se ha movido a otro apartado, se encuentra igual siempre que aparezca una sola vez en el documento.
- **Normalización**: fechas en cualquier formato habitual («06/11/2026», «6 de noviembre de 2026»), horas («8h», «8:30», «8,5»), importes en euros, sí/no, tratamiento D./D.ª.
- Tabla de jornada (días, horas de inicio y fin, descansos) → semanas modelo; tabla de lo percibido (mes, año, importe, neto) → meses de salario; cronología → una entrada por párrafo.
- En la ficha B, si el convenio escrito coincide con uno solo del catálogo, se carga.
- Lo que no tiene casilla propia va a «Observaciones» («De la plantilla…»). Las direcciones importadas quedan sin la marca «comprobada» de Google Maps.

### 10.3 Comprobación (15/12/2026)

| Word | Reconocido | Respuestas cargadas | A revisar |
|---|---|---|---|
| `PLANTILLA_FICHA_LABORAL_RELLENA_FICTICIA.docx` (orden original numerado) | Sí | 60 | 13 |
| `PLANTILLA_FICHA_RELLENA_FICTICIA.docx` (orden original numerado) | Sí | 60 | 12 |
| `PLANTILLA_FICHA_VACIA_REORGANIZADA.docx` (ENCABEZADO, DICE, PRIMER HECHO…) | Sí | 0 | — |

**Importante:** desde el cambio del 18/11/2026 solo se lee el **orden original con apartados numerados**. Un Word con la organización «ENCABEZADO, DICE, PRIMER HECHO…» se reconoce como plantilla, pero sus respuestas no llegan a la ficha (salvo preguntas únicas). La plantilla que use MNProgram tiene que ser la de apartados numerados, o hay que volver a activar la lectura de la reorganizada.

### 10.4 Reglas para que la plantilla de MNProgram funcione

- No cambiar los títulos numerados ni la cabecera «Pregunta | Respuesta».
- No cambiar el texto de las preguntas (se buscan por su inicio, sin tildes ni mayúsculas).
- Guardar en .docx (los .doc antiguos no se leen).
- Si MNProgram usa campos de combinación, el Word descargado debe llevar el valor ya escrito (la página ignora los códigos de campo y lee el texto visible).

### 10.5 Plantilla real de MNProgram (revisada el 15/12/2026)

La plantilla que se usa en MNProgram está guardada, vacía y sin datos de autor, en `documentacion/PLANTILLA_MN_ACTUAL_VACIA.docx`.

- **Es compatible:** tiene el orden original con apartados numerados (1 a 14 y «Datos de la entrevista»). Sus preguntas coinciden una a una con la plantilla ficticia de prueba, que carga 60 respuestas.
- **MNProgram rellena las respuestas con campos de combinación** (`persovalores_personalizableNNN`, `clientes_…`). La Super Ficha ignora el código del campo y lee el valor escrito, así que funciona.
- **MNProgram escribe «0» en las casillas numéricas vacías** de la tabla de jornada (hora de inicio, hora final, descanso) y de lo percibido (año, importe). Antes del 15/12/2026, un «0» en la hora se leía como medianoche (por ejemplo, lunes de 00:00 a 22:00) y un mes con año «0» se perdía. Ahora:
  - una hora escrita solo «0» se trata como vacía y sale un aviso para revisar (la medianoche se escribe 0:00 o 24:00);
  - un mes con año vacío o «0» toma el año de las filas vecinas y sale un aviso.
- **Casillas sin campo de MNProgram en esta versión**, que quedan vacías en el Word aunque el dato esté en MNProgram:
  - «1. Datos del cliente»: nombre completo, correo, NIF/CIF, fecha de nacimiento, teléfono, provincia, población, código postal y dirección (solo «Movil» tiene campo);
  - «¿Cuándo empezó a trabajar?» y «¿Cuándo terminó de trabajar?» del apartado 1;
  - «2. Antes de empezar»: otro abogado, papeleta o demanda previa y sus fechas, si quiere que se estudie el caso y qué quiere reclamar;
  - «Datos de la entrevista»: fecha de realización.

  En la versión anterior de la plantilla, varias de esas casillas sí tenían campo (`clientes_snifcli`, `clientes_fechanacimiento`, `clientes_stelefonocli`, `clientes_sprovinciacli`, `clientes_spoblacioncli`, `clientes_scodpostalcli`, `clientes_sdomiciliocli`, `persovalores_personalizable217` a `221` y `301`/`302`, `persovaloresmul_personalizablemul222`, `CREATEDATE`). Conviene volver a insertarlos en la plantilla de MNProgram. Mientras tanto, la Super Ficha marca esos datos como pendientes y el asesor los completa en la ficha.
