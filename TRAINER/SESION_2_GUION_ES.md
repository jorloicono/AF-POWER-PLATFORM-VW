# Sesión 2 · Flujos de nube de Power Automate · Guion del formador

Solo para el formador. Viernes 18 de diciembre, 09:00–14:00, presencial en VW Group Services Valencia. Deck: `SESSION_2/Sesion_2_Flujos_de_nube_Power_Automate_ES.pptx` (y la versión en inglés `Session_2_Power_Automate_Cloud_Flows.pptx`). Labs: `SESSION_2/LABS/` (inglés) y `SESSION_2/LABS/ES/` (español), cada uno en Markdown y PDF. Demos: D2.1, D2.2 y D2.3 en `DEMO_GUIDES_ES.md`, con todo el código en el apéndice.

## Qué ha cambiado y por qué

El curso tenía Power Apps en las dos sesiones de diciembre y Power Automate en febrero. Como el martes el grupo fue rápido y ya se adelantaron galerías y formularios a fondo, el viernes se dedica entero a Power Automate: una introducción completa a los flujos de nube con lo que antes era la sesión 3. Lo que queda de Power Apps (orígenes de datos, Power Fx a fondo, variables, colecciones y diseño adaptable) pasa a la sesión 3 del lunes 1 de febrero. Las sesiones 4 y 5 no cambian, y el orden nuevo encaja mejor con ellas: en la sesión 4 la app llama a un flujo, y para entonces el grupo ya habrá visto los dos productos.

En el repositorio eso se traduce en que `SESSION_2` es ahora Power Automate (labs L2.1, L2.2 y L2.3, demos D2.1 y D2.2) y `SESSION_3` es Power Apps (labs L3.1 y L3.2, demos D3.1 y D3.2). Las capturas, los decks, las guías de demo y las referencias cruzadas de los labs de la sesión 1 y del deck de la sesión 4 están renumerados.

## Cambio del mismo día: tarjetas adaptables y aprobaciones

La segunda mitad de la mañana se reorganiza para cerrar el día con lo que más aplicación directa tiene en la empresa. Después de la D2.2 entran el Bloque C (tarjetas adaptables) y, justo detrás, la demo D2.3, en la que una persona del público contesta en directo una tarjeta enviada desde un flujo. Luego el Bloque D (aprobaciones) y, como último lab del día, el L2.4: aprobación de gastos en Teams, por parejas. El L2.3 (flujo programado con bucles) deja de hacerse en clase y queda como lab opcional para casa; la D2.2 se mantiene porque las expresiones las necesitan en el L2.4.

Ten en cuenta que la sesión 4 también trabaja aprobaciones (D4.1 y L4.1, aprobación de documentos). No se pisan: el L2.4 es un botón sobre una fila de Excel y el L4.1 es una biblioteca de documentos con mover archivos y registro, así que en febrero puedes presentar el L4.1 como el segundo nivel y acortar la D4.1.

## Antes del viernes

1. Ejecuta de principio a fin el L2.1 y el L2.2 con una cuenta de alumno en el entorno del curso. Son los dos labs que no se han probado todavía (el L2.3 sí está probado en lo esencial). Fíjate sobre todo en el nombre interno de *Obtener metadatos de archivo* en las expresiones del L2.1 y en el nombre que da `triggerBody()` a cada entrada del L2.2.
2. Comprueba que los alumnos tienen licencia para Outlook, Teams, OneDrive y Excel Online (Business) en ese entorno, y que pueden instalar la app móvil de Power Automate o, si no, que al menos pueden ejecutar el botón desde el navegador.
3. Para la D2.1: carpeta `Demo/Receipts` en tu OneDrive, un PDF en el escritorio y Teams abierto. Para la D2.2: `Expenses_demo.xlsx` y `ExpenseCategories_demo.xlsx` en OneDrive y un flujo programado ya creado con la Periodicidad.
4. Para la D2.3: abre `https://adaptivecards.io/designer` con el host **Microsoft Teams**, ten el JSON del apéndice copiado y pide el correo de un voluntario del público.
5. Para el L2.4: que cada alumno sepa el correo de su compañero de al lado, y comprueba que en Teams aparece la app **Aprobaciones**. Ten tú un flujo del L2.4 terminado por si alguien se atasca.

## Agenda

| Hora | Bloque | Tipo | Min |
|---|---|---|---|
| 09:00 | Repaso y dos preguntas de la sesión 1 | | 15 |
| 09:15 | Bloque A · Conceptos de flujos de nube | Teoría | 25 |
| 09:40 | D2.1 · Anatomía de un flujo y su historial | Demo | 15 |
| 09:55 | L2.1 · Flujo automatizado: bandeja de tickets | Lab guiado | 50 |
| 10:45 | Descanso | | 30 |
| 11:15 | Bloque B · Lógica: condiciones, Switch, bucles, expresiones | Teoría | 25 |
| 11:40 | L2.2 · Flujo instantáneo: entradas, Switch, móvil | Lab guiado | 40 |
| 12:20 | D2.2 · Expresiones sin miedo | Demo | 15 |
| 12:35 | Bloque C · Tarjetas adaptables | Teoría | 15 |
| 12:50 | D2.3 · Tarjetas adaptables en Teams | Demo | 15 |
| 13:05 | Bloque D · Aprobaciones | Teoría | 10 |
| 13:15 | L2.4 · Aprobación de gastos en Teams | Lab guiado (parejas) | 35 |
| 13:50 | Cuestionario y cierre | | 10 |
| | L2.3 · Flujo programado con bucles | Lab opcional, para casa | |

La lógica de la secuencia es que cada lab construye un tipo de flujo distinto y sube un escalón: el automatizado presenta desencadenador, acciones, contenido dinámico y la primera condición; el instantáneo añade entradas, Switch y el móvil; el último sale de los flujos que solo avisan y entra en los que preguntan y esperan: primero una tarjeta adaptable hecha a mano y después una aprobación, que es una tarjeta ya montada con historial. La D2.3 va justo después de explicar las tarjetas, para que las vean funcionar en el momento, y el L2.4 cierra el día con un caso que pueden llevarse tal cual a su trabajo. El programado (L2.3) queda como lab para casa. El L2.2 no lleva demo porque llega justo después de explicar Condición y Switch en el Bloque B y reutiliza lo que ya se vio en la D2.1.

## 09:00 · Repaso y dos preguntas (diapositivas 1–4)

En la portada cuenta el cambio en dos frases: hoy toca Power Automate y lo que queda de Power Apps vuelve en febrero. En la agenda (diapositiva 2) remarca que hay tres labs y que son independientes: quien se atasque en uno puede empezar el siguiente desde cero.

En el repaso (diapositiva 3) pide que te expliquen cada tarjeta antes de enseñarla: Power Platform, apps de lienzo, Excel en OneDrive y datos en la app. Termina enlazando: "El martes la protagonista era la app; hoy el protagonista es el proceso".

Las dos preguntas (diapositiva 4): la compañera que guardó y no publicó (le faltó **Publicar**: guardar crea una versión, pero los usuarios siguen viendo la publicada) y la propiedad que une formulario y galería (**Item** del formulario con `galList.Selected`).

## 09:15 · Bloque A · Conceptos de flujos de nube (diapositivas 5–8)

**Anatomía (diapositiva 6).** Tres ideas: desencadenador, acciones y conexiones. La que más sorpresas da en las empresas es la tercera: el flujo se ejecuta con las conexiones de su propietario, no con las del usuario que lo provoca. Pon un ejemplo: si tu flujo escribe en un Excel al que solo tú tienes acceso, funcionará aunque lo dispare otra persona, y si te vas de la empresa, el flujo deja de funcionar. Por eso en producción los flujos suelen ser de cuentas de servicio o estar en soluciones con varios propietarios.

**Tipos de flujo (diapositiva 7).** Automatizado, instantáneo, programado y de escritorio. Di que hoy van a construir los tres primeros, uno por lab, y que el de escritorio (RPA) queda fuera del curso.

**Conectores (diapositiva 8).** Los cuatro que van a usar en el curso. Hoy usan OneDrive, Excel, Teams y Outlook, y Aprobaciones al final del día. Merece la pena mencionar que hay conectores estándar y premium, y que todo lo del curso es estándar.

## 09:40 · Demo D2.1 · Anatomía de un flujo y su historial (diapositiva 9)

Guion completo y código en `DEMO_GUIDES_ES.md`, sección D2.1. Lo esencial: crear el flujo automatizado sobre `Demo/Receipts`, enseñar el panel de contenido dinámico, escribir la primera expresión (la extensión del archivo), probar a mano subiendo un PDF y abrir el historial de ejecuciones paso por paso. El mensaje que tiene que quedar es que el historial es la pantalla más útil de Power Automate.

## 09:55 · Lab L2.1 · Flujo automatizado: una bandeja de tickets (diapositiva 10)

**Qué construyen.** Un flujo que se dispara cuando aparece un archivo en `Power Platform Course/Receipts`, lee sus metadatos, calcula la extensión y el tamaño en KB, y con una condición (extensión pdf, jpg o png **y** menos de 5 MB) lo acepta o lo rechaza. En los dos casos escribe una fila en `FlowLog_<iniciales>.xlsx` y avisa por Teams con el bot de flujo; si lo rechaza, además lo mueve a `Receipts/Rejected`.

**Qué se aprende.** Desencadenador de OneDrive, contenido dinámico, expresiones (`split`, `last`, `toLower`, `div`, `concat`, `formatDateTime`, `utcNow`), una condición con un grupo **O** dentro de un **Y**, escribir en Excel, publicar en Teams y leer el historial.

**Resultado esperado.** Con un PDF: fila *Accepted* y mensaje "Receipt received". Con un `.docx`: fila *Rejected*, archivo movido a `Rejected` y mensaje "Receipt rejected".

**Dónde se atascan y cómo lo resuelves.**

- *La expresión da error al guardar.* Casi siempre es el nombre interno de la acción: con la interfaz en español puede ser `Obtener_metadatos_de_archivo` en lugar de `Get_file_metadata`. Que lo elijan desde la pestaña de contenido dinámico del editor de expresiones y copien el nombre.
- *El editor fx dice que hay un problema aunque la expresión está bien.* Borrar el último paréntesis y volver a escribirlo.
- *Subo el archivo y no pasa nada.* El desencadenador de OneDrive comprueba cada cierto tiempo; hasta un minuto es normal. Si pasan cinco, comprobar que la carpeta del desencadenador es exactamente `Receipts` y que el flujo está en modo de prueba.
- *El grupo O de la condición.* En el diseñador nuevo se crea con **Nuevo elemento > Agregar grupo** y después se cambia el operador del grupo a O.
- *Mover el archivo falla.* La ruta de destino tiene que empezar por `/` y la subcarpeta `Rejected` tiene que existir.

**Repaso de dos minutos.** Pregunta: "¿Por qué el archivo movido a `Rejected` no vuelve a disparar el flujo?" (el desencadenador no mira subcarpetas). Y: "Si un compañero sube un ticket, ¿con qué cuenta se escribe en el Excel?" (con la del propietario del flujo).

## 10:45 · Descanso (diapositiva 11)

## 11:15 · Bloque B · Lógica y operaciones de datos (diapositivas 12–15)

**Controlar (diapositiva 13).** Condición (sí/no, con grupos Y/O), Switch (una rama por valor de un mismo campo, más *Predeterminado*), Aplicar a cada uno (repite para cada elemento, en secuencia por defecto) y Hacer hasta (repite hasta que se cumple algo, siempre con un límite). Anuncia que el Switch lo van a usar en el siguiente lab, en diez minutos.

**Expresiones (diapositiva 14).** Cuatro reglas: no son Power Fx; se escriben en la pestaña Expresión o con `@{ }` dentro de un texto; hay que poner nombre a las acciones porque el nombre forma parte de la expresión; y las fechas están en UTC, así que hay que convertirlas antes de darles formato. Escribe dos o tres de las diez en directo en lugar de leerlas.

**Operaciones de datos (diapositiva 15).** Redactar, Filtrar matriz, Seleccionar y Crear tabla HTML. Redactar lo usan en el L2.2; las otras tres, en el L2.3.

## 11:40 · Lab L2.2 · Flujo instantáneo: entradas, Switch y el botón del móvil (diapositiva 16)

**Qué construyen.** Un botón "Report a lost receipt" con cinco entradas: descripción, importe, fecha, categoría (desplegable con Travel, Meals, Accommodation y Other) y si se ha perdido el ticket. El flujo formatea la fecha con un Redactar, decide el equipo con un Switch (Travel y Accommodation al *Travel desk*, Meals a *Finance · meals and representation*, el resto a *Finance*), avisa por Teams solo si el ticket se ha perdido y el importe pasa de 100 €, manda un correo con el equipo y la fecha en el asunto y deja una fila en el registro. Al final lo ejecutan desde el móvil.

**Qué se aprende.** Entradas del desencadenador manual, el usuario que pulsa el botón gratis en el contenido dinámico, Redactar, Inicializar y Establecer variable, Switch, una condición con un booleano de verdad, Outlook y la app móvil.

**Resultado esperado.** Con *Taxi to the airport*, 135, Travel y ticket perdido: aviso en Teams, correo con asunto *Lost receipt · Travel desk · dd/MM/yyyy* y fila en el registro con *Travel desk* en Result. Con Meals, 25 y ticket no perdido: sin aviso y con *Finance · meals and representation* en el asunto.

**Dónde se atascan y cómo lo resuelves.**

- *La condición del booleano nunca se cumple.* Han escrito `true` como texto. Tiene que ir con el editor de expresiones.
- *La expresión de la fecha falla.* El nombre de la entrada dentro de `triggerBody()` depende del orden en que se crearon; que la elijan desde el contenido dinámico dentro del editor.
- *No encuentran el Switch.* Está en el conector Control; en español puede aparecer como **Cambiar**.
- *El Switch no entra en ningún caso.* El valor del caso tiene que coincidir exactamente con la opción del desplegable, mayúsculas incluidas.
- *No pueden instalar la app en el móvil.* No pasa nada: que lo ejecuten desde **Mis flujos > Ejecutar** en el navegador, que es lo mismo.

**Repaso de dos minutos.** Pregunta: "¿Cuándo usaríais un Switch en lugar de una Condición?" (cuando comparáis el mismo campo con varios valores). Y: "¿De dónde sale el nombre de quien ha pulsado el botón?" (del desencadenador, gratis).

## 12:20 · Demo D2.2 · Expresiones sin miedo (diapositiva 17)

Guion y código en `DEMO_GUIDES_ES.md`, sección D2.2. Lo esencial: periodicidad con zona horaria de Madrid y días laborables, consulta de filtro en *Enumerar filas*, variables antes del bucle, Filtrar matriz dentro del bucle y leer cada iteración en la ejecución con las flechas. Prepara las expresiones que usan en el L2.4 (`outputs()`, `if`, `first`) y es la base del L2.3, que se queda para casa.

## 12:35 · Bloque C · Tarjetas adaptables (diapositivas 18–20)

**Qué son (diapositiva 19).** Empieza preguntando: "¿Dónde habéis visto ya una tarjeta con botones dentro de Teams?" Saldrán las aprobaciones, las encuestas o algún aviso de Viva. Explica que todas son lo mismo: una tarjeta adaptable, un JSON que describe qué hay en la tarjeta, y es Teams, Outlook o el móvil quien la pinta con su estilo. Tres familias de piezas: elementos que se ven (textos, imágenes, tablas de datos), entradas que se rellenan (texto, fecha, opciones), cada una con su `id`, y acciones, que son los botones. Nadie escribe el JSON a mano: se diseña en adaptivecards.io/designer y se copia.

**Desde un flujo (diapositiva 20).** Dos acciones de Teams: **Publicar tarjeta en un chat o canal**, que la envía y sigue, y **Publicar tarjeta adaptable y esperar una respuesta**, que para el flujo hasta que alguien pulsa el botón. La respuesta llega en `body/data/<id>` y en `responder` sabes quién ha contestado. Usos típicos: encuestas rápidas, confirmaciones, pedir un dato que falta. Pregunta al público: "¿Qué pregunta repetís cada semana por correo y podría ser una tarjeta?"

## 12:50 · Demo D2.3 · Tarjetas adaptables en Teams (diapositiva 21)

Guion completo y JSON en `DEMO_GUIDES_ES.md`, sección D2.3. Lo esencial: pegar el JSON en el diseñador y señalar cada pieza, crear un flujo instantáneo con **Publicar tarjeta adaptable y esperar una respuesta** dirigida al voluntario, que el voluntario intente enviarla vacía (sale el error de obligatorio) y luego conteste, y abrir la ejecución para enseñar `data` y `responder`. Termina con la frase puente: una aprobación es una tarjeta adaptable que Microsoft ya ha montado por nosotros.

**Si falla.** Si el voluntario no ve el mensaje, que busque el chat de **Workflows** (antes *Power Automate*) en Teams. Si la acción da error de formato, casi siempre falta una llave al pegar el JSON: vuelve a copiarlo del diseñador.

## 13:05 · Bloque D · Aprobaciones (diapositivas 22–23)

Diez minutos, porque lo van a tocar enseguida. Cuatro ideas de la diapositiva 23: dónde llega (app **Aprobaciones** de Teams, correo con botones y móvil, y queda historial), tipos (primero en responder, todos deben aprobar, respuestas personalizadas), qué devuelve (`outcome`, que sale en inglés, `Approve` o `Reject`, aunque la interfaz esté en español, y `responses`, que es una lista y por eso se usa `first()`) y la espera (hasta 30 días; con tiempo de espera y *Ejecutar después* decides qué pasa si nadie contesta). Pregunta: "¿Cuándo usaríais una tarjeta propia y cuándo una aprobación?" (aprobación cuando es sí o no y hace falta historial; tarjeta cuando la pregunta es libre).

## 13:15 · Lab L2.4 · Aprobación de gastos en Teams (diapositiva 24)

**Qué construyen.** Un flujo instantáneo con una entrada, `ExpenseId`, que lee esa fila de `Expenses_L24_<iniciales>.xlsx`, lanza **Iniciar y esperar una aprobación** al compañero con el importe, la categoría y el empleado en los detalles, y cuando hay respuesta escribe `Approved` o `Rejected` en `Status`, deja en `Notes` quién lo decidió y su comentario, y avisa por Teams a quien pulsó el botón con un mensaje distinto según la decisión.

**Qué se aprende.** Obtener y actualizar una fila por columna de clave, la acción de aprobación y sus tipos, detalles en Markdown, `outcome` y `responses`, `first()` y `coalesce()`, y el historial de **Aprobaciones > Enviadas** en Teams.

**Cómo organizarlo.** Por parejas, sentados juntos: cada uno construye su flujo y aprueba el del otro. Es la parte del día que más participación da: cuando el primero lanza la aprobación, que el compañero la lea en voz alta antes de responder. Quien vaya solo se asigna la aprobación a sí mismo.

**Resultado esperado.** `EXP-0001` aprobado con comentario: fila con `Approved` y `Approved by <nombre> · <comentario>`, y mensaje ✅. `EXP-0002` rechazado: `Rejected` y mensaje ❌.

**Dónde se atascan y cómo lo resuelves.**

- *La ejecución se queda en "En ejecución".* Es lo esperado: está esperando la aprobación. Que el compañero mire en Teams > **Aprobaciones** o en el correo.
- *No llega la aprobación.* El correo de **Asignado a** está mal escrito o es el del propio alumno; o la app Aprobaciones tarda la primera vez que se usa en el entorno (hasta un par de minutos).
- *Aparece un Aplicar a cada uno solo.* Han metido `responses` desde el contenido dinámico. Que lo borren y usen la expresión con `first()`.
- *`outputs('Approve_expense')` da error.* No han renombrado la acción o la han llamado distinto; el nombre interno lleva guiones bajos.
- *La condición siempre va por Falso.* Han comparado `outcome` con `Aprobar`; el valor es `Approve`, en inglés.
- *Actualizar una fila no encuentra la fila.* La columna de clave tiene que ser `ExpenseId` y el valor exactamente `EXP-0001`, sin espacios.

**Repaso de dos minutos.** Pregunta: "¿Por qué el botón solo pide el identificador y no el importe?" (para que nadie apruebe un importe distinto del registrado). Y: "¿Qué pasa si el responsable no contesta nunca?" (espera hasta 30 días; con tiempo de espera se controla, es el reto 3).

## Lab L2.3 · Flujo programado (opcional, para casa, diapositiva 25)

Ya no se hace en clase. Preséntalo en una frase al final del L2.4: es el tercer tipo de flujo, el programado, y junta bucles, variables y expresiones; la D2.2 que han visto es justo su preparación. Si alguien lo hace en casa, que traiga dudas al 1 de febrero.

## 13:50 · Cuestionario y cierre (diapositivas 26–28)

Pregunta 1: el flujo que tarda un minuto en arrancar. Respuesta **B**: muchos desencadenadores comprueban cada cierto tiempo. Pregunta 2: dónde miras primero cuando "el flujo no ha funcionado". Respuesta **C**: el historial de ejecuciones de ese flujo. Que voten con los dedos (1–4) antes de desvelar. Si vas justo, haz solo una pregunta.

En el cierre, pide a cada persona un proceso suyo que automatizaría antes de febrero y recuérdales que la sesión 3 (1 de febrero) vuelve a Power Apps: Power Fx a fondo, variables, colecciones y apps adaptables. En la sesión 4 se juntan los dos productos.

## Si vas mal de tiempo

Por orden, recorta así: el Bloque B a 15 minutos (deja Expresiones para la D2.2, que ya las enseña en directo); la parte 7 del L2.2 (el móvil) se hace en casa; la D2.2 se puede quedar en los pasos 1 a 3; el Bloque D a 5 minutos, porque el lab lo explica; y en el L2.4 se puede parar al final de la parte 4 con una sola prueba aprobada. No recortes la D2.3 ni el historial de ejecuciones del L2.1.

## Si vas sobrado

Los retos opcionales de cada lab, y en especial: la condición de desencadenador del L2.1, el archivo adjunto y el responsable en CC del L2.2, y en el L2.4 las respuestas personalizadas (reto 2) y el tiempo de espera (reto 3).
