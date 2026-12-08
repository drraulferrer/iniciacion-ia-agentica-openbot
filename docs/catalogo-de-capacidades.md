# Catálogo de capacidades

Este documento responde a la pregunta que bloquea a casi todo el que empieza: qué puede hacer un bot y con qué se conecta. Va en dos partes. La primera explica las ocho piezas de un bot de OpenBot. La segunda reúne las integraciones que la documentación menciona y propone usos concretos por área de la vida.

Las fuentes son la documentación oficial de OpenBot (rama principal, consultada en diciembre de 2026). Lo que no pude comprobar está marcado como tal.

## 1. Las ocho piezas de un bot

OpenBot resume todo lo que tiene un bot en ocho piezas, que forman cuatro parejas ([cómo funciona OpenBot](https://github.com/CopilotKit/OpenBot/blob/main/docs/how-openbot-works.md)).

| Pareja | Pieza | Pregunta a la que responde |
| --- | --- | --- |
| Trabaja | **Conversaciones** | ¿Cómo le doy trabajo? |
| | **Rutinas** | ¿Cuándo trabaja sin que se lo pida? |
| Aprende | **Memoria** | ¿Qué sabe de mí y de mi trabajo? |
| | **Skills** | ¿Qué sabe hacer? |
| Usa | **Apps** | ¿A qué servicios míos llega? |
| | **Ordenador** | ¿Dónde navega, ejecuta comandos y guarda archivos? |
| Responde ante ti | **Aprobaciones** | ¿Cuándo se detiene a preguntarme? |
| | **Actividad** | ¿Qué hizo? |

### Conversaciones

Es el lugar donde le das trabajo y donde te lo devuelve. Puedes escribir, hablar o mandar un archivo. Una conversación puede tener varios bots, y cada uno se queda con la parte que es suya. Dos conversaciones con el mismo bot son independientes ([bots](https://github.com/CopilotKit/OpenBot/blob/main/docs/coworkers.md)).

### Rutinas

Una rutina es trabajo que el bot empieza por su cuenta. Siempre tiene cuatro partes: qué (la instrucción en tus palabras), cuándo empieza (a una hora, cuando pasa algo, o ahora, una vez), qué hace (actuar o solo avisarte) y hasta cuándo (hasta que la pares o hasta que se cumpla un resultado que le diste). Una rutina con un resultado que alcanzar es un objetivo y muestra su progreso. Una que solo te avisa es un aviso periódico ("check-in"): vigila algo que cambia y te señala lo que necesita de ti ([rutinas](https://github.com/CopilotKit/OpenBot/blob/main/docs/routines.md)).

Los límites reales:

- Una rutina se repite como mucho cada 15 minutos.
- Puedes tener 20 rutinas activas a la vez. Apagar una libera plaza; no hace falta borrarla.
- Los avisos periódicos admiten estas frecuencias: cada hora, cada 4 horas, dos veces al día o una vez al día.
- Una rutina que falla avisa de la primera caída tras un acierto, y tras diez fallos seguidos se apaga y lo dice.
- Una tarea que arranca desde un aviso periódico pide permiso antes de cualquier cambio ([aprobaciones](https://github.com/CopilotKit/OpenBot/blob/main/docs/approvals.md)).

### Memoria

Lo que el bot sabe de ti: quién está en tu equipo, cuál es "la hoja de ventas", cómo te gustan las cifras. Los hechos que añades tú los comparten todos tus bots; los que un bot aprende mientras trabaja se quedan con él. Un hecho que un bot forma por su cuenta, o que importa de una app, espera tu confirmación y no llega a ningún bot hasta que la das ([arquitectura, sección de memoria personal](https://github.com/CopilotKit/OpenBot/blob/main/docs/architecture.md#personal-memory)).

La edición personal no ofrece memoria. La edición de equipo la tiene gracias a CopilotKit Intelligence, que se instala aparte y tiene su propia licencia ([edición personal](https://github.com/CopilotKit/OpenBot/blob/main/docs/personal-edition.md)). Este paquete resuelve las dos situaciones: ver [normas comunes](normas-comunes.md).

### Skills

Una skill es una forma de hacer una tarea, con nombre, que se llama con `/`. Se crea de tres maneras: la escribes tú, le enseñas la tarea al bot una vez y graba los pasos (se llama "Teach a Bot"), o la propone OpenBot a partir de tus conversaciones. Las propuestas esperan tu revisión, aunque en la edición personal existe una opción ("Approve new skills automatically") que viene activada de serie y las aprueba por ti; puedes apagarla en la página de Skills si prefieres revisar cada una ([aprendizaje automático](https://github.com/CopilotKit/OpenBot/blob/main/docs/automatic-learning.md), [edición personal](https://github.com/CopilotKit/OpenBot/blob/main/docs/personal-edition.md)).

Una skill son instrucciones, no permisos: no da acceso a nada que el bot no tuviera ya concedido.

### Apps

Una app es un servicio que el bot usa como tú: Gmail, Notion, un calendario. La conectas una vez en la página "Apps". El bot nunca ve tu contraseña, y las claves viven en tu bóveda ("vault"). Cada bot recibe solo las apps que le concedes. Detalle en la sección 2.

### Ordenador

Cada bot tiene un ordenador con navegador, línea de comandos y archivos que se conservan entre tareas. Cuando una web no tiene app, el bot puede entrar con un acceso guardado en tu bóveda, sin leerlo. Cuando la página necesita algo tuyo, como una clave de acceso o un código en el móvil, tomas el control, haces ese paso y se lo devuelves. En la aplicación de escritorio, también puedes permitir carpetas de tu equipo ([edición personal](https://github.com/CopilotKit/OpenBot/blob/main/docs/personal-edition.md)).

### Aprobaciones

Eliminar, enviar a otras personas, compartir, publicar, pagar y cambiar contraseñas o ajustes de cuenta piden permiso en todas las ediciones. Pagar lo hace siempre la persona. Todo lo demás sigue tus reglas.

Con "Extra vigilant" apagado, que es el valor de serie, un bot lee y hace cambios ordinarios sin preguntar: redactar un borrador, editar tus documentos, crear un evento en tu calendario, etiquetar correo, guardar una página ([aprobaciones](https://github.com/CopilotKit/OpenBot/blob/main/docs/approvals.md)). Si quieres que pregunte también por eso, actívalo en "Settings → Approvals".

### Actividad

El registro de lo que hizo cada bot: qué leyó, qué cambió, qué envió, qué se le negó y qué aprobaste. Las aprobaciones son el control antes de actuar; la actividad es el control después. El filtro "Nobody watching" reúne lo que se ejecutó sin nadie delante: rutinas, objetivos, traspasos entre bots y lecturas de memoria ([arquitectura](https://github.com/CopilotKit/OpenBot/blob/main/docs/architecture.md)).

## 2. Integraciones documentadas

### Cómo llegan las apps

OpenBot trae algunos conectores propios y usa dos intermediarios, Composio y Arcade, que guardan tus cuentas en otras aplicaciones y publican sus acciones para que un bot las use en tu nombre. Con cualquiera de las dos vías, el bot llega a cada app **como tú**, y por tanto ve solo lo que tu cuenta puede ver.

| Vía | Qué ofrece | Fuente |
| --- | --- | --- |
| Conectores propios | Google Drive (solo lectura; la documentación indica que ya no se lista de serie y se encuentra en el directorio de los intermediarios) y Notion (lectura y escritura) | [Google Drive](https://github.com/CopilotKit/OpenBot/blob/main/docs/plugins/google-drive.md), [Notion](https://github.com/CopilotKit/OpenBot/blob/main/docs/plugins/notion.md) |
| Composio | Un directorio de unas 1.500 apps (1.540 publicadas el 13 de septiembre de 2026, de las cuales 56 no se ofrecen porque exigen registrar tu propia aplicación OAuth). La documentación nombra Slack, Linear, Gmail, HubSpot, Shopify, Stripe y Firecrawl | [Composio](https://github.com/CopilotKit/OpenBot/blob/main/docs/plugins/composio.md) |
| Arcade | Alternativa a Composio. La documentación nombra Gmail, Google Calendar, GitHub y Asana, y exige configurar una aplicación OAuth propia por proveedor | [Arcade](https://github.com/CopilotKit/OpenBot/blob/main/docs/plugins/arcade.md) |
| Servidores MCP por URL | Cualquier servidor MCP remoto que OpenBot no liste (la documentación pone como ejemplos Figma y Fireflies, o uno propio) | [MCP por URL](https://github.com/CopilotKit/OpenBot/blob/main/docs/plugins/mcp-by-url.md) |
| Investigación en la web | Parallel, Exa y Firecrawl: búsqueda y lectura de páginas, con entradas gratuitas activadas de serie | [Investigación web](https://github.com/CopilotKit/OpenBot/blob/main/docs/web-research.md) |
| Navegador y archivos del bot | Cualquier web sin app, con accesos de tu bóveda, y archivos subidos a la conversación | [Cómo funciona OpenBot](https://github.com/CopilotKit/OpenBot/blob/main/docs/how-openbot-works.md) |

En la aplicación de escritorio, tras iniciar sesión en CopilotKit, OpenBot prepara el acceso a Composio por ti. Cada persona consiente después, app por app.

**Qué no sé:** la lista completa de apps disponibles en tu instalación. Depende de la configuración del despliegue y del intermediario activo. La lista real está en "Apps" → directorio. Si una app que necesitas no aparece, prueba un servidor MCP por URL o el navegador del bot.

### Dónde corre cada edición

La edición personal no incluye Slack ni Teams como vías de entrada, ni bots de equipo. Esas funciones son de la edición de equipo ([edición personal](https://github.com/CopilotKit/OpenBot/blob/main/docs/personal-edition.md)).

## 3. Usos concretos por área de la vida

Cada ejemplo indica la pieza que lo hace posible. Las apps entre paréntesis son las que la documentación nombra; sustitúyelas por las que uses.

### Trabajo

- **Preparar la semana.** Cada lunes, el bot lee tu calendario (Google Calendar) y tu correo pendiente (Gmail) y te manda una agenda con las reuniones y lo que pide respuesta. Es una rutina que actúa y avisa.
- **Preparar una reunión.** Antes de una reunión recurrente, reúne los documentos del tema (Drive o Notion) y las decisiones anteriores en un resumen.
- **Triaje del correo.** Clasifica lo que llega en tres montones: responder hoy, responder esta semana y archivar. Solo propone; archivar pide permiso, porque en Gmail "archivar" cuenta como borrar.

### Docencia

- **Materiales de clase.** Parte de un tema y una plantilla tuya y prepara guion, actividades y ejercicios en un documento nuevo. Una skill con tu formato evita explicarlo cada vez.
- **Corrección con rúbrica.** Compara cada entrega con la rúbrica y propone una nota y un comentario breve. Tú decides y tú subes las notas.
- **Calendario del curso.** Un aviso semanal con entregas y exámenes de los próximos 15 días.

### Investigación

- **Vigilancia de un tema.** Un aviso periódico diario con las novedades de una línea de investigación (búsqueda web con Parallel, Exa o Firecrawl).
- **Lectura previa.** Dado un artículo en PDF subido a la conversación, resume métodos, resultados y limitaciones, y señala lo que no se puede comprobar con el texto.
- **Gestión de revisiones.** Un bot por manuscrito que lleva las fechas, los comentarios de los revisores y las versiones.

### Escritura y publicación

- **Borradores en tu voz.** Una skill con tu estilo, que todos los bots que redactan cargan antes de escribir.
- **Calendario editorial.** Una rutina semanal que propone temas según lo que publicaste y lo que se mueve en tu sector.
- **Revisión.** Un bot corrector que solo marca, con una skill de revisión que tú escribas, y nunca reescribe sin que se lo pidas.

### Redes sociales

- **Preparar piezas.** Un bot que prepara textos e ideas de imágenes para cada plataforma y los deja en un documento para tu aprobación.
- **Qué falta:** no encontré en la documentación consultada una app de redes concreta. Mira el directorio de tu instalación, añade un servidor MCP o usa el navegador del bot. Publicar siempre pide tu permiso.

### Finanzas

- **Ordenar facturas.** Una rutina que localiza en el correo las facturas y recibos de cada mes y las anota en una hoja o documento.
- **Resumen mensual.** Resume gastos recurrentes y suscripciones a partir de lo que llega al correo, sin acceder al banco.
- **Límites.** Pagar lo hace siempre la persona. No hay un conector bancario documentado; para entrar en una web del banco, el bot necesitaría tu bóveda y el control tuyo para los pasos de seguridad. Valora si te compensa darle ese acceso.

### Salud

- **Citas y recordatorios.** Un aviso con las próximas citas médicas, las revisiones pendientes y los documentos que llevar.
- **Archivo de informes.** Ordenar en carpetas los informes que subes, con un índice por fecha y especialidad.
- **Límites.** No hay una app de salud documentada. Es un área sensible: concede al bot solo los documentos que decidas.

### Hogar

- **Facturas del hogar.** Seguimiento de suministros, seguros y vencimientos, con avisos antes de cada fecha.
- **Gestiones.** Un bot que lleva una lista de trámites abiertos (una reclamación, un presupuesto) con su estado y la próxima acción.

### Familia

- **Logística semanal.** Un aviso los domingos con actividades, recogidas y comidas de la semana a partir del calendario.
- **Recordatorios compartidos.** Solo avisan; no escriben a nadie sin tu aprobación.

### Aficiones

- **Proyectos y colecciones.** Un bot que mantiene el cuaderno de un proyecto (un juego de rol, un huerto, un instrumento) y te recuerda lo pendiente.
- **Investigación ligera.** Buscar material, reglas, tutoriales o precios con las herramientas de investigación en la web.

### Viajes

- **Itinerarios.** Un bot que reúne reservas del correo, las ordena por fecha en un documento y avisa de los cambios.
- **Comparar opciones.** Investiga horarios, lugares y precios con búsqueda web y navegador. Pagar lo haces tú.

### Negocio propio

- **Pedidos y clientes.** Con Shopify, Stripe o HubSpot conectados, un bot resume ventas y clientes, y prepara respuestas para tu aprobación.
- **Contenidos del negocio.** Un bot aparte para el blog y las redes, para no mezclarlo con la atención al cliente.

## 4. Cómo usar este catálogo

1. Marca las tres o cuatro filas donde ya notas que pierdes tiempo.
2. Conecta solo las apps que esas filas necesitan.
3. Lanza la skill `/iniciacion-ia-agentica` y compara tu intuición con lo que muestre la auditoría pasiva ([auditoría](auditoria-pasiva.md)).
