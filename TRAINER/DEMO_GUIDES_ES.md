# Guías de demo · Aplicaciones de negocio y automatización con Power Platform

Solo para el formador. Una guía por demo, en el orden del curso. Cada demo dura unos 15 minutos. La sesión 2 tiene tres labs en clase (L2.1, L2.2 y L2.4, más el L2.3 como opcional) y tres demos: el L2.2 (flujo instantáneo) no lleva demo propia, porque va justo después del Bloque B (Condición y Switch) y reutiliza lo que enseñó la D2.1; la D2.3 (tarjetas adaptables) va justo después del Bloque C y abre paso al Bloque D y al L2.4 de aprobaciones. El guion completo de la sesión 2, minuto a minuto, está en `SESION_2_GUION_ES.md`. Cada bloque tiene dos partes: **Pasos**, lo que haces en pantalla, numerado en el orden exacto; y **Qué decir**, el texto que puedes leer en voz alta casi palabra por palabra.

| Demo | Sesión | Título | Antes del lab |
|------|--------|--------|---------------|
| D1.1 | 1 · 16 dic | Recorrido por los portales de creación | L1.1 |
| D1.2 | 1 · 16 dic | Construir una pantalla a mano | L1.2 |
| D2.1 | 2 · 18 dic | Anatomía de un flujo y su historial de ejecuciones | L2.1 |
| D2.2 | 2 · 18 dic | Expresiones sin miedo | L2.3 (opcional) |
| D2.3 | 2 · 18 dic | Tarjetas adaptables: preguntar en Teams y esperar la respuesta | L2.4 |
| D3.1 | 3 · 1 feb | Galería y formulario construidos a mano | L3.1 |
| D3.2 | 3 · 1 feb | Filtros, LookUp y contenedores | L3.2 |
| D4.1 | 4 · 2 feb | Una aprobación de principio a fin | L4.1 |
| D4.2 | 4 · 2 feb | De un botón a un flujo | L4.2 |
| D5.1 | 5 · 3 feb | Try, Catch y Responder | L5.1 |
| D5.2 | 5 · 3 feb | Publicar, compartir y supervisar (extra, no está en el deck) | L5.2 |

Todo el código de las demos, listo para copiar y pegar, está en el [apéndice al final](#apéndice--código-para-copiar).

## Consejos generales

- Pon el zoom del navegador al 125 % para que la última fila pueda leer la barra de fórmulas.
- Ten un segundo perfil del navegador con una cuenta de "compañero" iniciada, para la demo de compartir.
- Cambia el nombre de cada control que crees durante una demo: estás enseñando el hábito, no solo la funcionalidad.
- Cuando algo falle en directo, no lo escondas: abre el error, léelo en voz alta y arréglalo, porque eso es exactamente lo que tendrán que hacer ellos solos.

> **Nota sobre las fórmulas.** Las fórmulas de Power Fx están escritas con coma como separador de argumentos y punto y coma para encadenar, que es la sintaxis por defecto. Si en el entorno del curso Power Apps usa la configuración regional española para las fórmulas, cambia `,` por `;` y `;` por `;;` al escribirlas. Los nombres de las propiedades (Items, Width, OnSelect…) y de las funciones no se traducen.

---

## D1.1 · Recorrido por los portales de creación

**Objetivo.** Antes de que nadie construya nada, que sepan dónde vive cada cosa: entornos, aplicaciones, flujos, datos y conexiones.

**Preparación.**
1. Inicia sesión en make.powerapps.com en el entorno del curso.
2. Comprueba que ya hay al menos una aplicación y un flujo creados, para que las listas no salgan vacías.
3. Abre una segunda pestaña con make.powerautomate.com.

### 1 · El selector de entornos (2 min)

**Pasos**
1. Señala el nombre del entorno en la esquina superior derecha.
2. Haz clic para abrir el selector y enseña la lista de entornos.
3. Ciérralo sin cambiar de entorno.

**Qué decir.** "Lo primero que quiero que miréis no está en el centro de la pantalla, está aquí arriba, en la esquina. Esto es el entorno. Pensad en un entorno como un contenedor independiente para aplicaciones, flujos y datos. Todo lo que construyáis vive dentro de un entorno y no ve lo que hay en los demás. Lo normal es que vuestra empresa tenga uno predeterminado, donde todo el mundo puede crear, y otros para desarrollo y producción. Durante el curso vamos a trabajar todos en este, así que comprobad ahora que veis el mismo nombre que yo."

### 2 · El menú de la izquierda (3 min)

**Pasos**
1. Recorre el menú de la izquierda de arriba abajo: **Inicio**, **Crear**, **Aplicaciones**, **Tablas**, **Flujos**, **Soluciones**.
2. Abre **Más** y haz clic en **Conexiones**.
3. Enseña la lista de conexiones y vuelve a **Inicio**.

**Qué decir.** "A la izquierda tenemos toda la plataforma en un solo menú. Aplicaciones es la lista de apps que son vuestras o que os han compartido. Tablas es Dataverse, la base de datos de la plataforma; en este curso no la vamos a usar, pero está bien saber que está aquí. Flujos os lleva a Power Automate. Soluciones es la forma en que TI empaqueta aplicaciones y flujos para moverlos de pruebas a producción; volveremos a ello el último día. Y Conexiones es algo que la gente olvida: cada vez que os conectáis a Excel, a Outlook o a Teams, se guarda aquí una conexión con vuestra identidad. Si un día una aplicación deja de funcionar porque habéis cambiado la contraseña, aquí es donde se arregla."

### 3 · Formas de empezar una aplicación (4 min)

**Pasos**
1. Desde **Inicio**, enseña las opciones para empezar: **Empezar con datos**, **Empezar con un diseño de página** / en blanco y las plantillas.
2. Si está disponible, señala el cuadro de Copilot.
3. No crees nada todavía; solo enséñalo.

**Qué decir.** "Hay varias formas de empezar. Podéis describirle la aplicación a Copilot, podéis empezar a partir de datos, a partir de una plantilla o desde una pantalla en blanco. En el primer laboratorio empezamos con datos, porque en un par de minutos tenéis una aplicación funcionando y luego la desmontamos para entenderla. En el segundo empezamos en blanco, porque así es como se aprende qué hace cada pieza."

### 4 · El lado de Power Automate (4 min)

**Pasos**
1. Cambia a la segunda pestaña (make.powerautomate.com).
2. Señala el selector de entornos: es el mismo.
3. Abre **Mis flujos**.
4. Abre **Crear** y enseña los tres tipos: automatizado, instantáneo y programado.
5. Enseña **Plantillas**.
6. Abre **Aprobaciones**.

**Qué decir.** "Esta es la otra mitad del curso, Power Automate. El mismo selector de entornos, la misma idea. En Crear ya podéis ver los tres tipos de flujo que construiremos el viernes: los automatizados, que arrancan cuando pasa algo; los instantáneos, que arrancan cuando alguien pulsa un botón; y los programados, que arrancan a una hora concreta. Y aquí, Aprobaciones, que es la bandeja de entrada de todas las aprobaciones que enviáis o recibís. Hoy solo miramos; en febrero construimos."

### 5 · Cierre (2 min)

**Qué decir.** "Así que, tres cosas que quiero que os llevéis de este recorrido: comprobad siempre el entorno, recordad que las conexiones llevan vuestra identidad, y tened presente que las aplicaciones y los flujos viven uno al lado del otro. Ahora vamos a abrir OneDrive y a generar nuestra primera aplicación."

---

## D1.2 · Construir una pantalla a mano

**Objetivo.** Enseñar cómo se construye una pantalla con contenedores y controles, y la idea central de Power Fx: las fórmulas se recalculan solas.

**Preparación.**
1. Crea y guarda de antemano una aplicación de lienzo en blanco, formato teléfono, para no esperar a que cargue el estudio.
2. Ábrela y cierra el cuadro de bienvenida.

### 1 · Orientación en el estudio (2 min)

**Pasos**
1. Señala la **vista de árbol** a la izquierda.
2. Señala el **lienzo** en el centro.
3. Señala el **panel de propiedades** a la derecha.
4. Señala la **barra de fórmulas** arriba y abre el desplegable de propiedades que tiene a la izquierda.

**Qué decir.** "Esto es Power Apps Studio. A la izquierda tenéis la vista de árbol, que es la lista de todo lo que hay en la pantalla. En el centro, el lienzo, que es lo que verá el usuario. A la derecha, las propiedades de lo que tengáis seleccionado. Y arriba, la barra más importante de toda la herramienta: la barra de fórmulas. A su izquierda elegís una propiedad y a la derecha escribís su valor. Si habéis usado Excel, ya sabéis cómo funciona: cada propiedad es como una celda, y una celda puede contener un valor o una fórmula."

### 2 · Cabecera en un contenedor horizontal (3 min)

**Pasos**
1. Inserta un **Contenedor horizontal**.
2. Cámbiale el nombre a `conHeader`.
3. Pon `Width` = `Parent.Width`, `Height` = `80` y `Fill` = `RGBA(0, 32, 96, 1)`.
4. Dentro del contenedor, inserta una **Etiqueta de texto** con el texto `"Nueva solicitud de vacaciones"` y color de texto blanco.
5. Activa **Ancho flexible** en la etiqueta.
6. Dentro del mismo contenedor, inserta un icono de **Información**.

**Qué decir.** "En lugar de soltar una etiqueta en la pantalla y moverla con el ratón, la meto dentro de un contenedor. El contenedor decide por mí dónde se colocan sus hijos. Fijaos en lo que pasa cuando más adelante ensanche la pantalla: el título crece y el icono se queda a la derecha. Y fijaos también en que le cambio el nombre al contenedor nada más crearlo. En una aplicación real vais a tener cincuenta controles, y Label1, Label2, Label3 es justo como las aplicaciones se vuelven imposibles de mantener."

### 3 · Controles de formulario en un contenedor vertical (4 min)

**Pasos**
1. Debajo de la cabecera, inserta un **Contenedor vertical**.
2. Dentro, inserta una **Entrada de texto** y llámala `txtReason`.
3. Inserta un **Desplegable**, llámalo `drpType` y pon en `Items`: `["Vacation", "Personal", "Training"]`.
4. Inserta dos **Selectores de fecha**: `dtpStart` y `dtpEnd`.

**Qué decir.** "Ahora un contenedor vertical para el formulario. Dentro, los controles de siempre: una entrada de texto para el motivo, un desplegable cuyos elementos escribo como una pequeña tabla entre corchetes, y dos selectores de fecha. Nada de esto está conectado todavía a datos; hoy diseñamos la experiencia, y el viernes la guardamos."

### 4 · Una fórmula que se recalcula sola (3 min)

**Pasos**
1. Inserta una etiqueta y llámala `lblDays`.
2. En su propiedad `Text` escribe:
   `"Days: " & (DateDiff(dtpStart.SelectedDate, dtpEnd.SelectedDate, TimeUnit.Days) + 1)`
3. Pulsa **Reproducir** (F5).
4. Cambia la fecha de fin y señala cómo cambia el número de días.

**Qué decir.** "Este es el momento de hoy que quiero que recordéis. Escribo el texto de esta etiqueta como una fórmula que usa las dos fechas. No escribo 'cuando cambie la fecha, actualiza la etiqueta'. Simplemente digo qué es la etiqueta. Y ahora mirad: cambio la fecha de fin y el número de días cambia solo. Eso es lógica declarativa, exactamente igual que en Excel: cuando cambia una celda de la que dependéis, se recalcula. Casi todo en Power Apps funciona así."

### 5 · Validación sin código (2 min)

**Pasos**
1. Vuelve al editor y selecciona `lblDays`.
2. En su propiedad `Color` escribe:
   `If(dtpEnd.SelectedDate < dtpStart.SelectedDate, Color.Red, Color.Black)`
3. Inserta un **Botón**.
4. En su propiedad `DisplayMode` escribe:
   `If(IsBlank(txtReason.Text) || dtpEnd.SelectedDate < dtpStart.SelectedDate, DisplayMode.Disabled, DisplayMode.Edit)`
5. Reproduce la app: pon las fechas al revés y deja el motivo vacío para enseñar que el botón se desactiva; luego corrígelo.

**Qué decir.** "Y la misma idea nos da la validación. El color de la etiqueta es una fórmula: rojo si las fechas están al revés. El botón se activa o se desactiva con una fórmula. En ningún momento escribo un mensaje de error; la pantalla simplemente no deja que el usuario siga hasta que los datos tienen sentido."

### 6 · Cierre (1 min)

**Qué decir.** "En el laboratorio vais a construir esta pantalla, una segunda pantalla con un resumen, la navegación entre las dos y una foto. Poned nombre a los controles, usad contenedores, y si algo no se recalcula, comprobad en qué propiedad habéis escrito la fórmula."

---

## D2.1 · Anatomía de un flujo y su historial de ejecuciones

**Objetivo.** Primer contacto con Power Automate: desencadenador, acciones, contenido dinámico, una primera expresión, pruebas y lectura del historial de ejecuciones.

**Preparación.**
1. Abre make.powerautomate.com en el entorno del curso.
2. Crea en OneDrive la carpeta `Demo/Receipts`.
3. Ten un PDF en el escritorio listo para arrastrarlo.
4. Abre Teams en otra pestaña.

### 1 · Bienvenida y las tres ideas (2 min)

**Pasos**
1. Sin tocar nada todavía, deja en pantalla la página de inicio de Power Automate.

**Qué decir.** "El martes la protagonista era la aplicación. Hoy el protagonista es el proceso. Un flujo tiene tres ingredientes: un desencadenador, que decide cuándo se ejecuta; acciones, que son los pasos; y conexiones, que son las identidades que usan esas acciones. Y aquí está el detalle que más sorpresas da en las empresas: el flujo se ejecuta con las conexiones de su propietario, no con las de la persona que lo ha provocado."

### 2 · Crear desde cero (3 min)

**Pasos**
1. Ve a **Crear** → **Flujo de nube automatizado**.
2. Elige el desencadenador **Cuando se crea un archivo** (OneDrive para la Empresa).
3. En la carpeta, selecciona `/Demo/Receipts`.
4. Añade la acción **Obtener metadatos de archivo**.
5. En el campo del archivo, abre el panel de contenido dinámico y haz clic en **Identificador de archivo**.

**Qué decir.** "Creo un flujo automatizado y elijo el desencadenador: cuando se crea un archivo en esta carpeta. Luego la primera acción: obtener los metadatos del archivo. ¿Veis este panel? Eso es el contenido dinámico: todo lo que han producido los pasos anteriores. Hago clic en Identificador de archivo y estoy pasando la salida del desencadenador a la entrada de la acción. Así se construye un flujo, paso a paso, cada uno usando lo que han producido los anteriores."

### 3 · Una primera expresión (3 min)

**Pasos**
1. Añade la acción **Inicializar variable**, nombre `extension`, tipo cadena.
2. En el valor, abre el editor de expresiones y escribe:
   `toLower(last(split(outputs('Get_file_metadata')?['body/Name'], '.')))`
3. Acepta la expresión.

**Qué decir.** "A veces el valor que necesitamos no está en la lista y hay que calcularlo. Eso es una expresión. Quiero la extensión del archivo: parto el nombre por el punto, me quedo con el último trozo y lo paso a minúsculas. Un aviso: estas expresiones no son Power Fx, son otro lenguaje con otros nombres de funciones. Por ejemplo, concat en lugar del ampersand. La buena noticia es que vais a usar las mismas diez funciones una y otra vez."

### 4 · Probarlo (3 min)

**Pasos**
1. Haz clic en **Guardar**.
2. Haz clic en **Probar** → **Manualmente** → **Probar**.
3. Arrastra el PDF a la carpeta `Demo/Receipts` de OneDrive.
4. Espera a que el flujo se ejecute (puede tardar hasta un minuto).

**Qué decir.** "Ahora lo pruebo. Hago clic en Probar, Manualmente, y el flujo se queda esperando el evento. Subo un PDF… y esperamos. Es buen momento para contaros que muchos desencadenadores no son instantáneos: comprueban cada cierto tiempo. Hasta un minuto es normal. Si después de cinco minutos no ha pasado nada, entonces sí buscamos un problema."

### 5 · Historial de ejecuciones (3 min)

**Pasos**
1. Abre la ejecución que acaba de terminar.
2. Haz clic en el desencadenador y enseña sus entradas y salidas (el archivo).
3. Haz clic en la variable y enseña su valor (`pdf`).
4. Vuelve a la página de detalles del flujo y enseña el historial de ejecuciones de 28 días.

**Qué decir.** "Y esta es la pantalla más útil de Power Automate. Cada ejecución queda registrada con lo que entró en cada paso y lo que salió. Hago clic en el desencadenador: aquí está el archivo. Hago clic en la variable: aquí está 'pdf'. Cuando un compañero os diga 'el flujo no ha funcionado', no abráis el diseñador: abrid el historial de ejecuciones, buscad esa ejecución y buscad el primer paso que esté en rojo."

### 6 · Cierre (1 min)

**Qué decir.** "En el laboratorio completáis este flujo con una condición, un registro en Excel y un mensaje en Teams. Después del descanso, en el Lab 2.2, construís un flujo instantáneo que podéis lanzar desde el móvil."

---

## D2.2 · Expresiones sin miedo

**Objetivo.** Enseñar un flujo programado con una lista filtrada, variables, un bucle y cómo leer cada iteración.

**Preparación.**
1. Sube `Expenses_demo.xlsx` y `ExpenseCategories_demo.xlsx` a OneDrive.
2. Ten creado un flujo programado con el desencadenador **Periodicidad**, para empezar directamente por la configuración.

### 1 · La periodicidad bien hecha (2 min)

**Pasos**
1. Abre el desencadenador **Periodicidad**.
2. Despliega las opciones avanzadas.
3. Pon la zona horaria de Madrid (UTC+01:00).
4. En los días, marca de lunes a viernes.
5. En las horas, pon `8`.

**Qué decir.** "Un flujo programado no es más que un flujo cuyo desencadenador es el reloj. Hay dos detalles que marcan la diferencia entre un flujo que funciona y uno que molesta a todo el mundo: la zona horaria, porque si no se ejecuta en UTC, una hora antes de lo que creéis; y los días, porque nadie quiere el resumen de gastos un domingo."

### 2 · Filtrar donde están los datos (3 min)

**Pasos**
1. Añade la acción **Enumerar filas presentes en una tabla** sobre la tabla de gastos.
2. En las opciones avanzadas, en **Consulta de filtro**, escribe: `Status eq 'Submitted'`
3. Cambia el nombre de la acción a `List expenses`.

**Qué decir.** "Leo la tabla, pero no quiero todas las filas, solo las enviadas. Podría leerlo todo y comprobar cada fila dentro de un bucle, pero es mucho mejor pedirle a Excel directamente las filas correctas con este filtro. Menos filas, menos vueltas al bucle, un flujo más rápido. Y le cambio el nombre a la acción. Enseguida veréis por qué: su nombre pasa a formar parte de cada expresión que la usa."

### 3 · Variables antes del bucle (2 min)

**Pasos**
1. Añade **Inicializar variable** `rows`, tipo Matriz, valor `[]`.
2. Añade **Inicializar variable** `total`, tipo Flotante, valor `0`.
3. Añade **Inicializar variable** `alerts`, tipo Entero, valor `0`.
4. Añade otra **Enumerar filas presentes en una tabla** sobre la tabla de categorías y cámbiale el nombre a `List categories`.
5. Comprueba que las tres están en el nivel superior del flujo, antes de cualquier bucle.

**Qué decir.** "Las variables se inicializan en el nivel superior del flujo, nunca dentro de un bucle. Dentro del bucle solo las modificamos, con Incrementar o con Anexar."

### 4 · El bucle y una comparación (4 min)

**Pasos**
1. Añade **Aplicar a cada uno** y en **Seleccionar una salida de los pasos anteriores** pon (expresión):
   `outputs('List_expenses')?['body/value']`
2. Dentro, añade **Filtrar matriz**:
   - **Desde** (expresión): `outputs('List_categories')?['body/value']`
   - Pasa la condición a **modo avanzado** y escribe:
     `@equals(item()?['Category'], items('Apply_to_each')?['Category'])`
3. Añade un **Redactar**, llámalo `Limit` y en **Entradas** pon (expresión):
   `float(first(body('Filter_array'))?['MaxAmount'])`
4. Añade un **Redactar**, llámalo `Amount` y en **Entradas** pon (expresión):
   `float(items('Apply_to_each')?['Amount'])`
5. Añade una **Condición**: a la izquierda `outputs('Amount')`, operador **es mayor que**, a la derecha `outputs('Limit')` (las dos como expresión).
6. En la rama **Sí**, añade **Incrementar variable** `alerts` con valor `1`.

**Qué decir.** "Para cada gasto, busco su categoría en la segunda tabla con Filtrar matriz, que es como un filtro sin bucle, me quedo con el límite usando first() y comparo. Si está por encima del límite, aumento el contador de alertas. Es la misma idea que un BUSCARV en Excel, y en febrero escribiréis lo mismo en Power Apps con LookUp; cambia el lenguaje, la idea no."

### 5 · Leer cada iteración (3 min)

**Pasos**
1. Haz clic en **Probar** → **Manualmente** → **Ejecutar flujo**.
2. Abre la ejecución y despliega el bucle.
3. Con las flechas, muévete entre iteraciones.
4. En dos o tres gastos, enseña `Amount`, `Limit` y el resultado de la condición.

**Qué decir.** "Cuando un flujo tiene un bucle, el historial de ejecuciones os deja ir iteración a iteración. Aquí está el gasto número uno: importe 85, límite 60, condición verdadera. El siguiente: importe 30, condición falsa. Si una línea del correo os parece mal, así es como averiguáis por qué."

### 6 · Cierre (1 min)

**Qué decir.** "En el laboratorio terminaréis este flujo con una tabla HTML y un único correo, y solo si hay algo pendiente. Mejor ningún correo que un correo vacío."

---

## D2.3 · Tarjetas adaptables: preguntar en Teams y esperar la respuesta

**Objetivo.** Justo después del Bloque C. Enseñar qué es una tarjeta adaptable (un JSON que Teams pinta), diseñarla en el diseñador oficial, enviarla desde un flujo a una persona del público, esperar su respuesta y usar lo que ha contestado. Prepara el terreno para las aprobaciones: una aprobación es una tarjeta adaptable que Microsoft ya ha hecho por nosotros.

**Preparación.**
1. Abre en una pestaña `https://adaptivecards.io/designer` y en **Select host app** elige **Microsoft Teams - Light**.
2. Ten el JSON de la tarjeta (apéndice, D2.3) copiado en el portapapeles o en un bloc de notas.
3. Pide antes de empezar el correo de un voluntario del público: va a recibir la tarjeta en su Teams.
4. Ten Teams abierto en otra pestaña con tu cuenta.

### 1 · Qué es una tarjeta adaptable (3 min)

**Pasos**
1. En el diseñador, pega el JSON en el **Card Payload Editor** de abajo.
2. Enseña arriba la tarjeta pintada y haz clic en cada elemento: el título (`TextBlock`), la tabla de datos (`FactSet`), las opciones (`Input.ChoiceSet`), el comentario (`Input.Text`) y el botón (`Action.Submit`).
3. Cambia **Select host app** a **Outlook** y luego vuelve a Teams: la misma tarjeta se adapta al sitio donde se pinta.
4. Arrastra un elemento nuevo (por ejemplo una **Image** o un **Input.Date**) y enseña cómo cambia el JSON de abajo; después deshazlo.

**Qué decir.** "Una tarjeta adaptable no es una imagen ni un formulario de Forms: es un JSON que describe qué hay en la tarjeta, y es Teams, Outlook o la app que sea quien decide cómo pintarlo para que encaje con su estilo. Por eso se llama adaptable. Hay tres familias de piezas: elementos que muestran cosas, como textos, imágenes o esta tabla de datos; entradas, que son lo que la persona rellena; y acciones, que son los botones. Fijaos en el `id` de cada entrada, `answer` y `comment`, porque es justo el nombre con el que nos llegará la respuesta al flujo. Y nadie escribe este JSON a mano: se diseña aquí y se copia."

### 2 · Enviarla desde un flujo (4 min)

**Pasos**
1. En Power Automate, **Crear** → **Flujo de nube instantáneo**, nombre `D2.3 Missing receipt card`, desencadenador **Desencadenar un flujo manualmente**.
2. Añade **Publicar tarjeta adaptable y esperar una respuesta** (Microsoft Teams) y cámbiale el nombre a `Ask about receipt`.
3. Publicar como **Bot de flujo**, Publicar en **Chat con bot de flujo**, Destinatario el correo del voluntario.
4. En **Mensaje**, pega el JSON de la tarjeta.
5. En **Actualizar mensaje** escribe `Thanks, Finance has your answer.` y en **Debe actualizar la tarjeta** elige **Sí**.

**Qué decir.** "Hay dos acciones parecidas: Publicar tarjeta, que la envía y sigue, y Publicar tarjeta y esperar una respuesta, que es la que nos interesa: el flujo se queda parado hasta que alguien pulsa el botón. Pego el JSON tal cual sale del diseñador. Y esto de actualizar el mensaje es un detalle que los usuarios agradecen: cuando contestan, la tarjeta se sustituye por un texto, así no la vuelven a contestar dos veces. Un truco: en el JSON puedo meter contenido dinámico con arroba-llaves, por ejemplo el importe que venga de un Excel, igual que en un correo."

### 3 · Que conteste el público (3 min)

**Pasos**
1. **Guardar** → **Probar** → **Manualmente** → **Ejecutar flujo**.
2. Pide al voluntario que abra el chat con **Workflows** (o **Power Automate**) en Teams y lo enseñe o lo lea en voz alta.
3. Que intente pulsar **Send** sin elegir nada: sale el error de campo obligatorio.
4. Que elija **I lost it**, escriba un comentario y pulse **Send**. La tarjeta cambia por el texto de agradecimiento.

**Qué decir.** "Le llega en su Teams, como un chat del bot. Fijaos en que la validación de obligatorio la hace la propia tarjeta, sin una línea de lógica en el flujo. Y mientras tanto, nuestro flujo lleva todo este rato esperando. Ahora contesta… y la tarjeta se actualiza."

### 4 · Usar la respuesta (3 min)

**Pasos**
1. Abre la ejecución y haz clic en `Ask about receipt`: enseña en las salidas el bloque `data` con `answer` y `comment`, y `responder` con quién ha contestado.
2. Edita el flujo y añade **Publicar mensaje en un chat o canal** (Bot de flujo, chat con bot de flujo, a ti mismo) con el mensaje del apéndice, que usa `body/data/answer`, `body/data/comment` y `body/responder/displayName`.
3. Vuelve a ejecutarlo con el mismo voluntario (o con otro) y enseña el mensaje que te llega.

**Qué decir.** "La respuesta llega aquí, en data, con el mismo nombre que le pusimos al id de cada entrada. A partir de aquí es un dato más: lo puedo meter en un Switch según lo que haya elegido, escribirlo en un Excel o mandárselo a otra persona. Fijaos también en responder: sé quién ha contestado sin preguntárselo."

### 5 · De la tarjeta a la aprobación (2 min)

**Pasos**
1. Deja en pantalla la tarjeta en el diseñador y, a su lado, la acción **Iniciar y esperar una aprobación** sin rellenar.

**Qué decir.** "Esto es potentísimo para preguntas libres: encuestas, confirmaciones, pedir un dato que falta. Pero si lo que quiero es un sí o un no con historial, recordatorios, varios aprobadores y que también llegue por correo y al móvil, no hace falta que diseñe la tarjeta: eso es exactamente lo que hace el conector de Aprobaciones, que por debajo es una tarjeta adaptable que Microsoft ya ha montado. Es lo que vemos ahora y lo que vais a construir en el último lab."

---

## D3.1 · Galería y formulario construidos a mano

**Objetivo.** Conectar una tabla de Excel y construir a mano el patrón lista–formulario, para que entiendan Items, Selected, Item y SubmitForm.

**Preparación.**
1. Sube `VacationRequests_demo.xlsx` a tu OneDrive y asegúrate de que está cerrado en Excel.
2. Ten creada una aplicación de teléfono en blanco.
3. Pon tu propio correo en dos o tres filas de la columna `Requester`, para que la galería filtrada no salga vacía.

### 1 · Conectar la tabla (2 min)

**Pasos**
1. Abre **Datos** → **Agregar datos**.
2. Elige **OneDrive para la Empresa**.
3. Navega hasta el libro y selecciónalo.
4. Marca la tabla `Requests` y conecta.

**Qué decir.** "Primero conectamos los datos. Acordaos de la regla del miércoles: el conector de Excel solo ve tablas, no rangos, y el archivo tiene que estar en OneDrive o en SharePoint. Fijaos también en que he cerrado el libro antes de conectar; si está abierto en el Excel de escritorio, la aplicación puede encontrarlo bloqueado cuando intente escribir."

### 2 · La galería (3 min)

**Pasos**
1. Inserta una **Galería vertical**.
2. Pon `Items` = `Requests`.
3. En la plantilla, selecciona la etiqueta del título y pon en `Text`: `ThisItem.Reason`. Selecciona la del subtítulo y pon en `Text`: `ThisItem.StartDate`.
4. Cambia `Items` por:
   `SortByColumns(Filter(Requests, Requester = User().Email), "StartDate", SortOrder.Descending)`
5. Señala el triángulo amarillo de advertencia y pasa el ratón por encima para leer el mensaje de delegación.

**Qué decir.** "Una galería muestra muchos registros. Su propiedad Items es la tabla que se muestra, y dentro de la plantilla, ThisItem significa la fila actual. Ahora la filtro para que cada persona vea solo sus solicitudes, y la ordeno para que la más reciente salga primero. Y mirad este triángulo amarillo. Vamos a leerlo juntos: dice que esta fórmula no se puede delegar. Con Excel, Power Apps descarga las primeras quinientas filas y las filtra en vuestro dispositivo. Con veinte filas nunca lo vais a notar. Con cinco mil, la aplicación mostraría datos incompletos y no os avisaría."

### 3 · Demostrar el límite de delegación (2 min)

**Pasos**
1. Abre **Configuración** → **General** → **Límite de filas de datos**.
2. Cámbialo a `5`.
3. Vuelve a la galería y enseña que ahora trabaja solo con las cinco primeras filas.
4. Vuelve a **Configuración** y déjalo otra vez en `500`.

**Qué decir.** "Os lo demuestro. Pongo el límite en cinco filas. Ahora la galería solo trabaja con las cinco primeras filas de la tabla, aunque la fórmula no ha cambiado. Por eso, para aplicaciones de equipo reales con muchos datos, pasamos a SharePoint o a Dataverse, que filtran en el servidor. Lo vuelvo a dejar en quinientas."

### 4 · El formulario (4 min)

**Pasos**
1. Crea una pantalla nueva y llámala `scrForm`.
2. Inserta un **Formulario de edición** y llámalo `frmRequest`.
3. Pon `DataSource` = `Requests` e `Item` = `galRequests.Selected`.
4. Selecciona la tarjeta del campo `Type` y desbloquéala (**Desbloquear para cambiar propiedades**).
5. Borra la entrada de texto de la tarjeta e inserta en su lugar un **Desplegable**. Llámalo `drpType` y pon:
   - `Items`: `["Vacation", "Personal", "Training"]`
   - `Default`: `Parent.Default`
6. En la propiedad `Update` de la tarjeta escribe `drpType.Selected.Value`.
7. Si la tarjeta muestra un error rojo, es porque alguna propiedad apuntaba al control que has borrado (normalmente `DataCardValue…`). Ábrela y cámbiala por `drpType`.

**Qué decir.** "Un formulario muestra un solo registro. ¿Cuál? El que tenga en su propiedad Item, y aquí le digo: el que el usuario ha seleccionado en la galería. Esa única línea es el enlace entre las dos pantallas. Ahora bien, Excel me da todas las columnas como texto, así que el formulario me pone cuadros de texto. Yo quiero un desplegable para el tipo, así que desbloqueo la tarjeta, sustituyo el control y le digo a la tarjeta qué tiene que guardar con su propiedad Update. Una tarjeta es una cajita con dos trabajos: mostrar un valor, con Default, y guardar un valor, con Update."

### 5 · Guardar y los valores por defecto que faltan (3 min)

**Pasos**
1. En la pantalla del formulario, inserta un icono de **Marca de verificación** con `OnSelect` = `SubmitForm(frmRequest)`.
2. En la galería, pon `OnSelect` = `EditForm(frmRequest); Navigate(scrForm)`.
3. En la pantalla de la galería, inserta un icono **Más** con `OnSelect` = `NewForm(frmRequest); Navigate(scrForm)`.
4. Selecciona `frmRequest` y en `OnSuccess` escribe:
   ```
   If(
       IsBlank(Self.LastSubmit.RequestId),
       Patch(
           Requests,
           Self.LastSubmit,
           {
               RequestId: "VR-" & Text(Now(), "yyyymmddhhmmss"),
               Requester: User().Email,
               Status: "Pending"
           }
       )
   );
   Back()
   ```
5. Reproduce la app y crea una solicitud nueva.
6. Abre el libro de Excel y enseña la fila nueva con su ID, su estado y tu correo.

**Qué decir.** "SubmitForm guarda lo que tenga el formulario. Pero Excel no tiene valores por defecto ni numeración automática, así que ¿quién pone el ID y el estado? La aplicación. En OnSuccess, justo después de guardar, hago un Patch sobre el registro que acabo de guardar, que está en Self.LastSubmit, y le añado el ID y el estado 'Pending'. Voy a crear una y abro el libro… y ahí está, con su ID, su estado y mi correo."

### 6 · Cierre (1 min)

**Qué decir.** "En el laboratorio construís esta misma aplicación, con selectores de fecha y un botón de borrar, y además vais a modificar un registro sin formulario, usando Patch directamente desde la galería."

---

## D3.2 · Filtros, LookUp y contenedores

**Objetivo.** Enseñar cómo combinar filtros, leer de una segunda tabla con LookUp, calcular totales y hacer que la pantalla sea adaptable.

**Preparación.**
1. Ten una aplicación de tableta con **Escalar para ajustar** desactivado.
2. Conéctala a `Expenses` y `Categories`.
3. Deja ya montados el contenedor raíz, el de filtros y el de la lista (partes 2 y 3 de L3.2), para empezar directamente con las fórmulas.
4. Ten ya insertados un desplegable de categoría, uno de estado y la galería.

### 1 · Filtros combinados (4 min)

**Pasos**
1. Comprueba los `Items` de los desplegables:
   - `drpCategory`: `Ungroup(Table({Items: ["All"]}, {Items: Distinct(Categories, Category)}), Items)`
   - `drpStatus`: `["All", "Submitted", "Approved", "Rejected"]`
2. Selecciona la galería `galExpenses` y en `Items` escribe, en varias líneas (Mayús+Intro):
   ```
   With(
       {
           base: Filter(
               Expenses,
               (drpCategory.Selected.Value = "All" || Category = drpCategory.Selected.Value) &&
               (drpStatus.Selected.Value = "All" || Status = drpStatus.Selected.Value)
           )
       },
       Search(base, txtSearch.Text, "Description")
   )
   ```
3. Cambia los filtros en modo reproducción para enseñar que funcionan juntos.

**Qué decir.** "Los usuarios casi nunca filtran por una sola cosa. Quieren esta categoría, este estado y una palabra en la descripción. El truco para el 'Todos' es este: la condición es verdadera si el desplegable dice All, o si la columna coincide. La doble barra significa 'o'. Y uso With para ponerle un nombre, base, a la tabla filtrada, y así el resto de la fórmula se puede leer. Las fórmulas largas no son un problema si se pueden leer; escribidlas en varias líneas, así."

### 2 · LookUp contra una segunda tabla (4 min)

**Pasos**
1. En la plantilla de la galería, inserta una etiqueta.
2. En su propiedad `Text` escribe:
   `If(Value(ThisItem.Amount, "en-US") > LookUp(Categories, Category = ThisItem.Category, Value(MaxAmount, "en-US")), "Above limit", "Within policy")`
3. En su propiedad `Color` escribe:
   `If(Value(ThisItem.Amount, "en-US") > LookUp(Categories, Category = ThisItem.Category, Value(MaxAmount, "en-US")), Color.Red, Color.Green)`
4. Explícalo sin construirlo entero: para un interruptor `tglOverLimit` que muestre solo los gastos por encima del límite, el `Items` sería este (enséñalo en pantalla o en la pizarra):
   ```
   Filter(
       Expenses As e,
       !tglOverLimit.Value ||
       Value(e.Amount, "en-US") >
           LookUp(Categories, Category = e.Category, Value(MaxAmount, "en-US"))
   )
   ```

**Qué decir.** "Cada categoría tiene un importe máximo en otra tabla. LookUp va a esa tabla y trae un solo valor: el límite de la categoría de este gasto. Filter devuelve muchas filas, LookUp devuelve una. Ahora cada gasto nos dice si supera la política o no. Y si quiero un interruptor que muestre solo los que superan el límite, necesito el mismo LookUp dentro del Filter, y ahí uso As para ponerle nombre al gasto. Si no, dentro del LookUp, 'Category' sería ambiguo: ¿es la categoría del gasto o la de la tabla de categorías?"

### 3 · Totales (2 min)

**Pasos**
1. Inserta una etiqueta fuera de la galería.
2. En su propiedad `Text` escribe:
   `CountRows(galExpenses.AllItems) & " claims · " & Text(Sum(galExpenses.AllItems, Value(Amount, "en-US")), "#,##0.00 €")`
3. Cambia un filtro y enseña cómo se actualiza el total.

**Qué decir.** "Los totales son una sola fórmula sobre AllItems de la galería. Cambiad un filtro y el total le sigue, por la misma razón por la que el miércoles los días seguían a las fechas."

### 4 · Diseño adaptable delante de ellos (4 min)

**Pasos**
1. Selecciona el contenedor de filtros y pon en `Width`:
   `If(App.Width < 700, Parent.Width, 300)`
2. Selecciona el contenedor del cuerpo y pon `LayoutWrap` = `true` (en el panel es **Ajustar**).
3. Reproduce la app con la ventana del navegador ancha.
4. Estrecha la ventana poco a poco hasta tamaño móvil y enseña cómo los filtros saltan encima de la lista.
5. Vuelve a ensancharla.

**Qué decir.** "Y ahora la parte que más le gusta a la gente. Escalar para ajustar está desactivado, así que la aplicación usa el tamaño real de la ventana. Le digo al panel de filtros: si la aplicación mide menos de setecientos píxeles de ancho, ocupa todo el ancho; si no, trescientos. El contenedor del cuerpo se ajusta. Mirad: en ancho, los filtros están a la izquierda; estrecho la ventana, como si fuera un móvil, y los filtros saltan encima de la lista. La misma aplicación, una sola fórmula."

### 5 · Cierre (1 min)

**Qué decir.** "En el laboratorio vais a construir además una cesta de revisión con una colección, que es una tabla que vive en memoria mientras la aplicación está abierta, y vais a aprobar varios gastos a la vez con ForAll y Patch."

---

## D4.1 · Una aprobación de principio a fin

**Objetivo.** La práctica guiada del temario: un archivo que se sube a SharePoint, la aprobación del responsable y el resultado notificado en Teams.

**Preparación.**
1. En el equipo de Teams del curso, en la pestaña **Archivos** del canal, crea las carpetas `Pending demo`, `Approved demo` y `Rejected demo`.
2. Deja el flujo ya empezado con el desencadenador y **Obtener propiedades del archivo**, para empezar directamente por la aprobación.
3. Ten un PDF listo para subir.
4. Abre Teams en otra pestaña con la cuenta que vas a usar como aprobador.

### 1 · Por qué una biblioteca y no el correo (2 min)

**Pasos**
1. Deja en pantalla las tres carpetas del canal.

**Qué decir.** "Hoy la aprobación típica es esta: adjunto un PDF a un correo, mi responsable contesta 'OK' tres días después y seis meses más tarde nadie encuentra ese correo. Lo que queremos es que la carpeta lleve el proceso: dejáis el archivo, el responsable decide desde Teams, el archivo se mueve solo y queda registro de quién aprobó qué y cuándo."

### 2 · La acción de aprobación (4 min)

**Pasos**
1. Añade la acción **Iniciar y esperar una aprobación**.
2. En el tipo, elige **Aprobar/rechazar: primero en responder**.
3. En **Título** pon (expresión):
   `concat('Aprobar: ', outputs('Get_file_properties')?['body/{FilenameWithExtension}'])`
4. En **Asignado a**, pon tu correo.
5. En **Detalles** pega:
   ```
   **Subido por:** @{outputs('Get_file_properties')?['body/Author/DisplayName']}

   **Archivo:** @{outputs('Get_file_properties')?['body/{FilenameWithExtension}']}
   ```
6. En **Vínculo del elemento** pon `@{outputs('Get_file_properties')?['body/{Link}']}` y en **Descripción del vínculo del elemento**: `Abrir documento`.

**Qué decir.** "La acción clave es Iniciar y esperar una aprobación. Elijo el tipo: primero en responder, así que con un aprobador basta. El título incluye el nombre del archivo, los detalles le dicen al aprobador quién lo ha subido, y el vínculo del elemento pone en la aprobación un botón que abre el documento. Eso es importante: el aprobador nunca debería tener que ir a buscar el archivo."

### 3 · Aprobar desde Teams (3 min)

**Pasos**
1. Haz clic en **Probar** → **Manualmente**.
2. Sube el PDF a la carpeta `Pending demo`.
3. Cambia a la pestaña de Teams y abre la aplicación **Aprobaciones** o la notificación de actividad.
4. Escribe un comentario y pulsa **Aprobar**.
5. Comenta que la misma aprobación ha llegado también por correo.

**Qué decir.** "Subo el archivo… y en un momento aparece la aprobación en Teams. También ha llegado por correo, con botones, y a la aplicación móvil de Power Automate. El aprobador elige dónde contestar. Escribo un comentario y apruebo. Fijaos en que el flujo ha estado esperando todo este tiempo; una aprobación puede esperar hasta treinta días."

### 4 · Actuar según el resultado (4 min)

**Pasos**
1. Añade una **Condición**: a la izquierda (expresión) `outputs('Start_and_wait_for_an_approval')?['body/outcome']`, operador **es igual a**, a la derecha `Approve`.
2. En la rama **Sí**, añade **Mover archivo**: archivo = `@{outputs('Get_file_properties')?['body/{FullPath}']}`, carpeta de destino = `Approved demo`.
3. Añade **Publicar mensaje en un chat o canal** de Teams: publicar como **Flow bot**, en **Chat con el bot de Flow**, destinatario = `@{outputs('Get_file_properties')?['body/Author/Email']}`.
4. En el mensaje pega:
   ```
   Tu archivo @{outputs('Get_file_properties')?['body/{FilenameWithExtension}']} ha sido aprobado por @{first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['responder/displayName']}.

   Comentarios: @{first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['comments']}
   ```
5. Abre la ejecución y enseña el archivo movido y el mensaje en Teams.

**Qué decir.** "Después de la decisión, una condición sobre el resultado. Si se aprueba, el archivo se mueve a Approved y el autor recibe un mensaje en Teams con el nombre del aprobador y sus comentarios. Y fijaos en este first() de la expresión. Una aprobación puede tener varios aprobadores, así que sus respuestas vienen como una lista. Con first() me quedo con la única que hay, y evito que Power Automate me meta un bucle por su cuenta."

### 5 · Cierre (2 min)

**Qué decir.** "En el laboratorio construís todo el flujo, incluido el camino de rechazo y un registro en Excel. Si no tenéis permisos en la biblioteca de SharePoint, el laboratorio os explica cómo hacerlo con carpetas de OneDrive; el flujo es exactamente el mismo con otro desencadenador."

---

## D4.2 · De un botón a un flujo

**Objetivo.** Enseñar el patrón de integración: la aplicación recoge los datos y el flujo los procesa, con el desencadenador de Power Apps (V2) y `Run()`.

**Preparación.**
1. Ten construida la aplicación mínima de la parte 1 de L4.2: entrada de texto, desplegable, dos selectores de fecha, entrada del responsable, botón y galería.
2. Comprueba que está conectada a `VacationRequests_demo.xlsx`.

### 1 · Por qué no escribir directamente desde la aplicación (2 min)

**Pasos**
1. Deja la aplicación abierta en el estudio.

**Qué decir.** "Ayer la aplicación escribía directamente en Excel, y estaba bien. Pero imaginad que enviar una solicitud también tiene que avisar al responsable, mandar un correo de confirmación y, quizá mañana, actualizar un sistema de RR. HH. Si todo eso vive en la aplicación, cada cambio obliga a volver a publicarla. Si vive en un flujo, la aplicación solo dice 'aquí tienes la solicitud' y el flujo hace el resto, con su propio historial de ejecuciones."

### 2 · Crear el flujo desde el estudio (4 min)

**Pasos**
1. En el estudio, abre el panel de **Power Automate**.
2. Haz clic en **Crear nuevo flujo** → **Crear desde cero**.
3. Comprueba que el desencadenador es **Cuando Power Apps llama a un flujo (V2)**.
4. Añade seis entradas, en este orden, todas de **Texto** salvo `Days` (**Número**): `Reason`, `Type`, `StartDate`, `EndDate`, `Days`, `Manager`.

**Qué decir.** "Creo el flujo desde dentro de la aplicación, así ya queda vinculado. El desencadenador es 'Cuando Power Apps llama a un flujo', versión dos. Aquí declaro los parámetros que espera el flujo, cada uno con un nombre y un tipo. Seis entradas. Este es el contrato entre la aplicación y el flujo."

### 3 · Lo que hace el flujo (3 min)

**Pasos**
1. Añade un **Redactar**, llámalo `RequestId` y en **Entradas** pon (expresión):
   `concat('VR-', formatDateTime(utcNow(), 'yyyyMMddHHmmss'))`
2. Añade **Agregar una fila a una tabla** sobre `Requests` y rellena:
   - `RequestId`: `@{outputs('RequestId')}`
   - `Requester` (expresión): `triggerOutputs()?['headers/x-ms-user-email']`
   - `Reason`, `Type`, `StartDate`, `EndDate`, `Days`, `Manager`: la entrada del mismo nombre desde el contenido dinámico del desencadenador
   - `Status`: `Pending`
3. Añade **Publicar mensaje en un chat o canal**: publicar como **Flow bot**, en **Chat con el bot de Flow**, destinatario = la entrada `Manager`, mensaje:
   ```
   Nueva solicitud @{outputs('RequestId')} de @{triggerOutputs()?['headers/x-ms-user-email']}: @{triggerBody()?['text_1']} del @{triggerBody()?['text_2']} al @{triggerBody()?['text_3']}.
   ```
   (si las claves `text_…` no te cuadran, inserta las entradas desde el contenido dinámico)
4. Añade **Enviar un correo electrónico (V2)**: Para = `@{triggerOutputs()?['headers/x-ms-user-email']}`, Asunto = `Solicitud @{outputs('RequestId')} recibida`, Cuerpo = `Hemos recibido tu solicitud. Tu responsable la revisará en breve.`
5. Guarda el flujo.

**Qué decir.** "El flujo construye el ID, añade la fila, avisa al responsable en Teams y confirma al empleado por correo. Y aquí un detalle de seguridad: ¿quién es el solicitante? No se lo pregunto a la aplicación. El desencadenador ya me dice quién ha llamado al flujo, en esta cabecera. Si la aplicación enviara el solicitante como parámetro, un usuario espabilado podría mandar la dirección de otra persona."

### 4 · Llamarlo con Run() (3 min)

**Pasos**
1. Selecciona `btnSend` y abre su `OnSelect`.
2. Empieza a escribir el nombre del flujo y deja que IntelliSense lo complete.
3. Completa la llamada (el nombre del flujo, el que te ponga IntelliSense):
   ```
   'Submitvacationrequest-...'.Run(
       txtReason.Text,
       drpType.Selected.Value,
       Text(dtpStart.SelectedDate, "yyyy-mm-dd"),
       Text(dtpEnd.SelectedDate, "yyyy-mm-dd"),
       DateDiff(dtpStart.SelectedDate, dtpEnd.SelectedDate, TimeUnit.Days) + 1,
       txtManager.Text
   );
   Notify("Solicitud enviada", NotificationType.Success);
   Reset(txtReason)
   ```
4. Reproduce la app y envía una solicitud.
5. Enseña el mensaje de Teams, el correo y la fila nueva en Excel.

**Qué decir.** "En el botón escribo el nombre del flujo, punto, Run, e IntelliSense me enseña los parámetros en el mismo orden en que los declaré. Las fechas van como texto, en el mismo formato que usamos en Excel. Reproduzco la aplicación, envío una solicitud… y ahí está el mensaje de Teams, el correo y la fila nueva."

### 5 · Verlo desde el lado del flujo (2 min)

**Pasos**
1. Abre el historial de ejecuciones del flujo.
2. Abre la última ejecución y enseña las salidas del desencadenador.

**Qué decir.** "Y en el lado del flujo, la ejecución muestra los parámetros exactamente como los envió la aplicación. Un último aviso que os va a ahorrar tiempo: si cambiáis las entradas del flujo, quitadlo de la aplicación y volved a añadirlo, o la aplicación seguirá llamando a la versión antigua."

---

## D5.1 · Try, Catch y Responder

**Objetivo.** Un flujo que devuelve un resultado a la aplicación, con los errores gestionados dentro del flujo y en la aplicación.

**Preparación.**
1. Ten construido el flujo del certificado de L5.1 hasta **Crear vínculo para compartir**, dentro del ámbito `Try`.
2. Ten la aplicación con la galería y el botón de PDF.
3. Comprueba que hay una solicitud aprobada en el libro.

### 1 · De "dispara y olvida" a pregunta y respuesta (2 min)

**Pasos**
1. Deja en pantalla la aplicación con el botón de PDF.

**Qué decir.** "Ayer la aplicación enviaba datos y no esperaba nada. Hoy la aplicación hace una pregunta y espera la respuesta: dame un certificado en PDF de esta solicitud. La aplicación no sabe crear PDF, pero un flujo sí, y luego le devuelve el enlace."

### 2 · Generar el PDF (3 min)

**Pasos**
1. Abre el flujo y despliega el ámbito `Try`.
2. Recorre las acciones en orden: **Obtener una fila**, **Redactar** con el HTML, **Crear archivo** `.html`, **Convertir archivo** a PDF, **Crear archivo** `.pdf`, **Eliminar archivo** del `.html` y **Crear vínculo para compartir**.

**Qué decir.** "Dentro de este ámbito que se llama Try tengo todo lo que puede fallar. Leo la solicitud, construyo una pequeña página HTML con los datos, la guardo en OneDrive, le pido a OneDrive que la convierta a PDF, guardo el PDF, borro el HTML temporal y creo un enlace para verlo. Nada exótico: acciones estándar de OneDrive."

### 3 · Responder a la aplicación (3 min)

**Pasos**
1. Después de `Try`, añade **Responder a una aplicación o flujo de Power**.
2. Define tres salidas de **Texto**:
   - `status`: `ok`
   - `pdfurl`: `@{outputs('Create_share_link')?['body/link/webUrl']}`
   - `message`: `Certificado generado`
3. Guarda el flujo.
4. En la aplicación, pon en el `OnSelect` del botón (el nombre del flujo, el que te ponga IntelliSense):
   ```
   Set(gblResult, 'GenerateCertificatePDF'.Run(ThisItem.RequestId));
   If(
       gblResult.status = "ok",
       Launch(gblResult.pdfurl),
       Notify(gblResult.message, NotificationType.Error)
   )
   ```
5. Reproduce la app, pulsa el botón y enseña el certificado que se abre.

**Qué decir.** "Con esta acción, Responder, el flujo le contesta a la aplicación. Defino tres salidas: un estado, el enlace y un mensaje. En el lado de la aplicación, Run ahora devuelve un registro; lo guardo en una variable y, si el estado es ok, abro el enlace. La aplicación espera la respuesta hasta dos minutos. Vamos a probar… y aquí está el certificado."

### 4 · El ámbito Catch (4 min)

**Pasos**
1. Añade un ámbito `Catch` después de `Try`.
2. En `Catch`, abre **Configurar ejecución después de** y marca solo **ha fallado** y **ha agotado el tiempo de espera**.
3. Dentro de `Catch`, añade **Filtrar matriz**:
   - **Desde** (expresión): `result('Try')`
   - Condición en **modo avanzado**: `@equals(item()?['status'], 'Failed')`
4. Añade **Agregar una fila a una tabla** en la tabla de registro y rellena:
   - `Timestamp`: `@{utcNow()}`
   - `RequestId`: `@{triggerBody()?['text']}`
   - `FailedAction`: `@{first(body('Filter_array'))?['name']}`
   - `Error`: `@{first(body('Filter_array'))?['error']?['message']}`
5. Añade **Responder a una aplicación o flujo de Power** con:
   - `status`: `error`
   - `pdfurl`: (vacío)
   - `message`: `No hemos podido crear el certificado. Inténtalo de nuevo más tarde.`
6. Añade **Terminar** con estado **Con errores**.
7. Rompe a propósito **Obtener una fila** (pon una columna clave incorrecta) y guarda.
8. Lanza el botón desde la aplicación y enseña: el mensaje amable, la fila del registro y la ejecución en rojo.
9. Arregla la acción y guarda.

**Qué decir.** "Ahora seamos realistas: algún día algo va a fallar. Power Automate no tiene una palabra clave try-catch, pero los ámbitos más el 'ejecutar después de' hacen lo mismo. Este segundo ámbito solo se ejecuta si el primero ha fallado o ha agotado el tiempo. Dentro, busco qué acción ha fallado, la registro en Excel para TI, le contesto a la aplicación con un mensaje educado y termino la ejecución como fallida para que salga en rojo en el historial. Voy a romper el flujo a propósito… El usuario ve 'no hemos podido crear el certificado', no un error técnico, y TI tiene en el registro la acción exacta que ha fallado."

### 5 · El segundo nivel, IfError (2 min)

**Pasos**
1. En la aplicación, cambia el `OnSelect` del botón por:
   ```
   Set(
       gblResult,
       IfError(
           'GenerateCertificatePDF'.Run(ThisItem.RequestId),
           {
               status: "error",
               pdfurl: "",
               message: "No se ha podido contactar con el servicio. Inténtalo más tarde."
           }
       )
   );
   If(
       gblResult.status = "ok",
       Launch(gblResult.pdfurl),
       Notify(gblResult.message, NotificationType.Error)
   )
   ```
2. En Power Automate, desactiva el flujo.
3. Pulsa el botón en la aplicación y enseña el mensaje.
4. Vuelve a activar el flujo.

**Qué decir.** "¿Y si el flujo ni siquiera puede contestar, porque está desactivado o se ha perdido la conexión? Ese es el segundo nivel: IfError alrededor del Run, en la aplicación. Necesitáis los dos niveles: Catch para los errores dentro del flujo, e IfError para cuando el flujo no está."

---

## D5.2 · Publicar, compartir y supervisar (demo extra antes de L5.2)

**No está en el deck:** la agenda pasa directamente del Bloque B al laboratorio. Si hay tiempo, hazla como un recorrido en directo de 10 minutos al empezar L5.2; si no, usa estos pasos mientras te mueves por el aula.

**Objetivo.** Enseñar las versiones, el doble permiso (aplicación y datos) y Monitor antes de que las parejas lo hagan por su cuenta.

**Preparación.**
1. Ten una aplicación pequeña publicada al menos una vez.
2. Abre un segundo perfil del navegador con la cuenta de un compañero que no tenga acceso a tu archivo de OneDrive.

### 1 · Guardar no es publicar (3 min)

**Pasos**
1. Cambia el título de la aplicación y haz clic en **Guardar** (sin publicar).
2. Desde la lista de aplicaciones, ábrela con **Reproducir** y enseña que sigue saliendo la versión antigua.
3. Vuelve al estudio y haz clic en **Publicar**.
4. Vuelve a reproducirla y enseña el título nuevo.
5. Ve a **Detalles** → **Versiones** y señala **Restaurar**.

**Qué decir.** "Guardar conserva vuestro trabajo; publicar decide qué ejecutan los usuarios. He cambiado el título y he guardado, pero si abro la aplicación como usuario, sigo viendo la antigua. Ahora publico, y ahora sí la ven. Y aquí, en Versiones, se guarda cada versión. Restaurar no borra nada: copia una versión antigua encima, como una versión nueva."

### 2 · Dos permisos (4 min)

**Pasos**
1. Haz clic en **Compartir** y comparte la aplicación con la cuenta del compañero.
2. Ábrela en el segundo perfil del navegador y enseña el error de datos.
3. En OneDrive, comparte el archivo de Excel con esa cuenta con permiso de edición.
4. Recarga la aplicación en el segundo perfil y enseña que ya funciona.

**Qué decir.** "Esta es la llamada a soporte más habitual después de la puesta en marcha. Comparto la aplicación con mi compañera, la abre y le da un error. La aplicación está compartida; los datos, no. El archivo de Excel tiene sus propios permisos, y la aplicación nunca los regala. Comparto el archivo y ahora funciona. En producción, compartid las dos cosas con un grupo de seguridad, nunca persona a persona, y no dejéis nunca los datos en el OneDrive personal de nadie."

### 3 · Monitor (3 min)

**Pasos**
1. En el estudio, abre **Herramientas avanzadas** → **Monitor**.
2. Usa la aplicación un poco (navega, filtra).
3. Señala una llamada a datos, su duración y el número de filas que ha devuelto.

**Qué decir.** "Por último, cuando un usuario os diga que la aplicación va lenta, abrid Monitor. Aquí aparece cada llamada a los datos, con lo que ha tardado y lo que ha devuelto. La mayoría de las veces la lentitud es una llamada grande a los datos que podéis filtrar o guardar en caché."

---

## Apéndice · Código para copiar

Todo el código de las demos, ordenado por control y propiedad, listo para pegar. Sintaxis por defecto: coma entre argumentos y `;` para encadenar. Si el entorno usa la configuración regional española, cambia `,` por `;` y `;` por `;;`.

> Las expresiones de Power Automate usan los nombres internos que crea la interfaz en inglés (`Get_file_metadata`, `Apply_to_each`, `Filter_array`…). Si cambias el nombre de una acción o tienes la interfaz en español, usa el nombre de tu flujo con guiones bajos en lugar de espacios.

### D1.2 · Construir una pantalla a mano

**conHeader**
```
Width:  Parent.Width
Height: 80
Fill:   RGBA(0, 32, 96, 1)
```

**drpType · Items**
```
["Vacation", "Personal", "Training"]
```

**lblDays · Text**
```
"Days: " & (DateDiff(dtpStart.SelectedDate, dtpEnd.SelectedDate, TimeUnit.Days) + 1)
```

**lblDays · Color**
```
If(dtpEnd.SelectedDate < dtpStart.SelectedDate, Color.Red, Color.Black)
```

**Botón · DisplayMode**
```
If(
    IsBlank(txtReason.Text) || dtpEnd.SelectedDate < dtpStart.SelectedDate,
    DisplayMode.Disabled,
    DisplayMode.Edit
)
```

### D2.1 · Anatomía de un flujo y su historial de ejecuciones

**Inicializar variable `extension` (cadena) · Valor (expresión)**
```
toLower(last(split(outputs('Get_file_metadata')?['body/Name'], '.')))
```

### D2.2 · Expresiones sin miedo

**List expenses · Consulta de filtro**
```
Status eq 'Submitted'
```

**Variables (nivel superior, antes del bucle)**
```
rows    → Matriz    → []
total   → Flotante  → 0
alerts  → Entero    → 0
```

**Filtrar matriz (dentro de Aplicar a cada uno)**
```
Desde:
@{outputs('List_categories')?['body/value']}

Condición (modo avanzado):
@equals(item()?['Category'], items('Apply_to_each')?['Category'])
```

**Redactar Limit**
```
float(first(body('Filter_array'))?['MaxAmount'])
```

**Redactar Amount**
```
float(items('Apply_to_each')?['Amount'])
```

**Condición**
```
outputs('Amount')   es mayor que   outputs('Limit')
```

**Rama Sí →** Incrementar variable `alerts` en `1`

### D2.3 · Tarjetas adaptables: preguntar en Teams y esperar la respuesta

**Ask about receipt · Mensaje (JSON de la tarjeta, también para el diseñador)**
```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.4",
  "body": [
    {
      "type": "TextBlock",
      "text": "Missing receipt",
      "weight": "Bolder",
      "size": "Large",
      "color": "Accent"
    },
    {
      "type": "TextBlock",
      "text": "Finance cannot find the receipt for this expense. Can you help us?",
      "wrap": true
    },
    {
      "type": "FactSet",
      "facts": [
        { "title": "Expense", "value": "EXP-0001" },
        { "title": "Description", "value": "Accommodation - Online" },
        { "title": "Amount", "value": "255,75 €" }
      ]
    },
    {
      "type": "Input.ChoiceSet",
      "id": "answer",
      "label": "What happened?",
      "isRequired": true,
      "errorMessage": "Choose an option",
      "style": "expanded",
      "choices": [
        { "title": "I will upload it today", "value": "Upload today" },
        { "title": "I lost it", "value": "Lost" },
        { "title": "This expense is not mine", "value": "Not mine" }
      ]
    },
    {
      "type": "Input.Text",
      "id": "comment",
      "label": "Comment",
      "placeholder": "Anything Finance should know",
      "isMultiline": true
    }
  ],
  "actions": [
    { "type": "Action.Submit", "title": "Send" }
  ]
}
```

Para meter datos de un paso anterior, sustituye un valor del JSON por contenido dinámico, por ejemplo `"value": "@{outputs('Get_expense')?['body/Amount']} €"`.

**Publicar mensaje en un chat o canal · Mensaje**
```
@{outputs('Ask_about_receipt')?['body/responder/displayName']} answered: @{outputs('Ask_about_receipt')?['body/data/answer']}. Comment: @{outputs('Ask_about_receipt')?['body/data/comment']}
```

### D3.1 · Galería y formulario construidos a mano

**galRequests · Items (primera versión)**
```
Requests
```

**galRequests · Items (filtrada y ordenada)**
```
SortByColumns(
    Filter(Requests, Requester = User().Email),
    "StartDate",
    SortOrder.Descending
)
```

**Plantilla de la galería · título y subtítulo (Text)**
```
ThisItem.Reason
```
```
ThisItem.StartDate
```

**frmRequest**
```
DataSource: Requests
Item:       galRequests.Selected
```

**drpType dentro de la tarjeta Type**
```
Items:   ["Vacation", "Personal", "Training"]
Default: Parent.Default
```

**Tarjeta Type · Update**
```
drpType.Selected.Value
```

**Icono de verificación · OnSelect**
```
SubmitForm(frmRequest)
```

**galRequests · OnSelect**
```
EditForm(frmRequest); Navigate(scrForm)
```

**Icono Más · OnSelect**
```
NewForm(frmRequest); Navigate(scrForm)
```

**frmRequest · OnSuccess**
```
If(
    IsBlank(Self.LastSubmit.RequestId),
    Patch(
        Requests,
        Self.LastSubmit,
        {
            RequestId: "VR-" & Text(Now(), "yyyymmddhhmmss"),
            Requester: User().Email,
            Status: "Pending"
        }
    )
);
Back()
```

### D3.2 · Filtros, LookUp y contenedores

**drpCategory · Items**
```
Ungroup(
    Table(
        {Items: ["All"]},
        {Items: Distinct(Categories, Category)}
    ),
    Items
)
```

**drpStatus · Items**
```
["All", "Submitted", "Approved", "Rejected"]
```

**galExpenses · Items**
```
With(
    {
        base: Filter(
            Expenses,
            (drpCategory.Selected.Value = "All" || Category = drpCategory.Selected.Value) &&
            (drpStatus.Selected.Value = "All" || Status = drpStatus.Selected.Value)
        )
    },
    Search(base, txtSearch.Text, "Description")
)
```

**Etiqueta de política (plantilla) · Text**
```
If(
    Value(ThisItem.Amount, "en-US") >
        LookUp(Categories, Category = ThisItem.Category, Value(MaxAmount, "en-US")),
    "Above limit",
    "Within policy"
)
```

**Etiqueta de política · Color**
```
If(
    Value(ThisItem.Amount, "en-US") >
        LookUp(Categories, Category = ThisItem.Category, Value(MaxAmount, "en-US")),
    Color.Red,
    Color.Green
)
```

**Opcional · interruptor «solo por encima del límite» (con As)**
```
Filter(
    Expenses As e,
    !tglOverLimit.Value ||
    Value(e.Amount, "en-US") >
        LookUp(Categories, Category = e.Category, Value(MaxAmount, "en-US"))
)
```

**Etiqueta de totales · Text**
```
CountRows(galExpenses.AllItems) & " claims · " &
Text(Sum(galExpenses.AllItems, Value(Amount, "en-US")), "#,##0.00 €")
```

**Contenedor de filtros · Width**
```
If(App.Width < 700, Parent.Width, 300)
```

**Contenedor del cuerpo · LayoutWrap**
```
true
```

### D4.1 · Una aprobación de principio a fin

**Título de la aprobación**
```
concat('Aprobar: ', outputs('Get_file_properties')?['body/{FilenameWithExtension}'])
```

**Detalles (Markdown)**
```
**Subido por:** @{outputs('Get_file_properties')?['body/Author/DisplayName']}

**Archivo:** @{outputs('Get_file_properties')?['body/{FilenameWithExtension}']}
```

**Vínculo del elemento**
```
@{outputs('Get_file_properties')?['body/{Link}']}
```

**Condición**
```
outputs('Start_and_wait_for_an_approval')?['body/outcome']   es igual a   Approve
```

**Nombre del aprobador**
```
first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['responder/displayName']
```

**Comentarios del aprobador**
```
first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['comments']
```

**Mensaje de Teams al autor**
```
Tu archivo @{outputs('Get_file_properties')?['body/{FilenameWithExtension}']} ha sido aprobado por @{first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['responder/displayName']}.

Comentarios: @{first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['comments']}
```

### D4.2 · De un botón a un flujo

**Redactar RequestId**
```
concat('VR-', formatDateTime(utcNow(), 'yyyyMMddHHmmss'))
```

**Agregar una fila · Requester**
```
triggerOutputs()?['headers/x-ms-user-email']
```

**btnSend · OnSelect** (deja que IntelliSense ponga el nombre real del flujo)
```
'Submitvacationrequest-...'.Run(
    txtReason.Text,
    drpType.Selected.Value,
    Text(dtpStart.SelectedDate, "yyyy-mm-dd"),
    Text(dtpEnd.SelectedDate, "yyyy-mm-dd"),
    DateDiff(dtpStart.SelectedDate, dtpEnd.SelectedDate, TimeUnit.Days) + 1,
    txtManager.Text
);
Notify("Solicitud enviada", NotificationType.Success);
Reset(txtReason)
```

### D5.1 · Try, Catch y Responder

**Redactar HTML (dentro de Try)**
```
<html><body style="font-family:Segoe UI,Arial;padding:40px">
<h1>Certificado de vacaciones</h1>
<p><b>ID:</b> @{outputs('Get_a_row')?['body/RequestId']}</p>
<p><b>Solicitante:</b> @{outputs('Get_a_row')?['body/Requester']}</p>
<p><b>Tipo:</b> @{outputs('Get_a_row')?['body/Type']}</p>
<p><b>Desde:</b> @{outputs('Get_a_row')?['body/StartDate']} &nbsp; <b>Hasta:</b> @{outputs('Get_a_row')?['body/EndDate']}</p>
<p><b>Días:</b> @{outputs('Get_a_row')?['body/Days']}</p>
<p><b>Estado:</b> @{outputs('Get_a_row')?['body/Status']}</p>
<p style="color:#888">Generado el @{formatDateTime(utcNow(), 'dd/MM/yyyy HH:mm')}</p>
</body></html>
```

**Nombres de archivo** (si `text` no cuadra, elige la entrada desde el contenido dinámico)
```
concat('cert_', triggerBody()?['text'], '.html')
```
```
concat('cert_', triggerBody()?['text'], '.pdf')
```

**Responder (rama OK, después de Try)**
```
status:  ok
pdfurl:  @{outputs('Create_share_link')?['body/link/webUrl']}
message: Certificado generado
```

**Catch · Filtrar matriz**
```
Desde:
@{result('Try')}

Condición (modo avanzado):
@equals(item()?['status'], 'Failed')
```

**Catch · fila de registro en Excel**
```
Timestamp:    @{utcNow()}
RequestId:    @{triggerBody()?['text']}
FailedAction: @{first(body('Filter_array'))?['name']}
Error:        @{first(body('Filter_array'))?['error']?['message']}
```

**Catch · Responder**
```
status:  error
pdfurl:  (vacío)
message: No hemos podido crear el certificado. Inténtalo de nuevo más tarde.
```

**Catch · Terminar →** Estado: Con errores

**Botón PDF · OnSelect (con IfError incluido)** (pon el nombre real del flujo)
```
Set(
    gblResult,
    IfError(
        'GenerateCertificatePDF'.Run(ThisItem.RequestId),
        {
            status: "error",
            pdfurl: "",
            message: "No se ha podido contactar con el servicio. Inténtalo más tarde."
        }
    )
);
If(
    gblResult.status = "ok",
    Launch(gblResult.pdfurl),
    Notify(gblResult.message, NotificationType.Error)
)
```
