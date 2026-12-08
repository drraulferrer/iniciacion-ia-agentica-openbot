# Mantenimiento y versiones

Un equipo de bots que no se revisa se degrada: se acumulan rutinas que ya no sirven, bots que gastan más de lo que aportan y conversaciones con un historial tan largo que cuesta más y responden peor. Este documento describe la revisión mensual, el control del consumo y el paso a una versión 2.0.

## Revisión mensual

Dedícale entre 15 y 30 minutos el primer día de cada mes. Rellena la [plantilla de registro](../plantillas/registro-de-revision-mensual.md).

1. **Uso por bot.** Mira cuáles gastan más. "Settings → Usage" cuenta tokens donde el servidor lo hace, y la documentación describe un informe de modelos usados por bot y de cómo fueron los avisos periódicos, accesible por API ([edición personal](https://github.com/CopilotKit/OpenBot/blob/main/docs/personal-edition.md)). No he verificado si tu instalación muestra el porcentaje por bot en pantalla; si no lo muestra, apunta una estimación y compárala mes a mes.
2. **Rutinas.** Abre "Routines" y revisa, por bot: ¿cuáles se ejecutaron?, ¿cuáles fallan?, ¿cuáles ya no sirven? Apaga las que no aportan y borra las que no volverán. Recuerda los topes: 20 activas y una repetición mínima de 15 minutos.
3. **Ejecuciones sin nadie delante.** En "Settings → Activity", el filtro "Nobody watching" reúne rutinas, objetivos, traspasos entre bots y lecturas de memoria. Es la mejor forma de ver lo que ocurrió mientras no mirabas ([arquitectura](https://github.com/CopilotKit/OpenBot/blob/main/docs/architecture.md)).
4. **Rechazos.** En la misma página, mira qué se le negó a cada bot. Un bot al que se le rechaza lo mismo una y otra vez necesita otro permiso o una instrucción mejor.
5. **Convivencia.** ¿Algún bot contestó en un grupo sin ser el responsable? ¿Hubo más de dos mensajes entre bots en una tarea? Si ocurre, refuerza la norma en su "Setup".
6. **Aprendizaje.** Revisa las skills propuestas y los hechos que los bots formaron: deja solo los que son ciertos. En la edición personal, la opción "Approve new skills automatically" viene activa de serie; apágala si prefieres revisar cada skill antes de que llegue a tus bots ([aprendizaje automático](https://github.com/CopilotKit/OpenBot/blob/main/docs/automatic-learning.md)).
7. **Organigrama.** Actualízalo si cambió algo y apunta qué y por qué.

### Cuándo conviene crear un bot nuevo

- Un tema se repite en tres conversaciones distintas del coordinador.
- Un área de la auditoría que dejaste para más adelante ya pesa en tu calendario o tu correo.
- Un proyecto va a durar meses y tiene sus propias fuentes, su propio calendario o sus propias reglas.

### Cuándo cerrar un bot

- Termina el proyecto o el curso al que servía.
- No ha hecho nada en dos revisiones seguidas.
- Duplica lo que hace otro.

Cerrar es apagar sus rutinas, retirarle las apps concedidas y dejar una nota de una línea en el registro. En OpenBot, borrar un bot es un borrado suave: deja de ejecutarse y sus conversaciones siguen siendo legibles ([bots](https://github.com/CopilotKit/OpenBot/blob/main/docs/coworkers.md)).

## Control del consumo

### Principios

- **Rutinas solo para lo que es periódico.** Cuando una app permita que algo empiece por un evento (llega un correo, se abre una incidencia), usa el evento y evita revisar cada pocas horas. La documentación de OpenBot indica que una rutina puede empezar "cuando pasa algo"; qué eventos admite cada app no lo he verificado.
- **Limita el horario de vigilancia.** Por ejemplo, días laborables en horas de trabajo.
- **Pocas apps por bot.** Cada bot que tiene muchas herramientas recibe, en cada ejecución, solo las de las skills que encajan con el mensaje, y una app grande aporta muchas acciones: Slack, por ejemplo, publica 167 ([Composio](https://github.com/CopilotKit/OpenBot/blob/main/docs/plugins/composio.md)).
- **Traspasos con cabeza.** Cada traspaso entre bots es una ejecución completa del otro bot, y varios traspasos en un turno cuestan varias ejecuciones ([arquitectura](https://github.com/CopilotKit/OpenBot/blob/main/docs/architecture.md#one-bot-handing-work-to-another)). Prefiere preguntarte a ti antes que pasar una duda a otro bot que tampoco puede resolverla.

### Modo de bajo consumo

OpenBot no trae un modo de bajo consumo ni un límite semanal propio: es una convención que fijas tú y que cada bot cumple por instrucción. El umbral es el del límite que tengas de verdad: el de tu plan de modelo, un tope de gasto en tu proveedor o la cifra que decidas.

**Cuándo se activa.** Cuando lo pidas o cuando el uso llegue al 80 % de tu límite.

**Qué hace cada bot mientras dura:**

1. Apaga sus rutinas, salvo las que hayas marcado como imprescindibles. Apagar libera plaza de las 20 y conserva la rutina, así que reactivar es un clic.
2. Hace solo lo que se le pide directamente.
3. No contesta en grupos sin mención.
4. Da resultados finales y breves.

**Cómo se reactiva.** El coordinador guarda la lista de lo apagado (nombre del bot, rutina y frecuencia) y se la enseña tras el reinicio de tu periodo de uso. Solo se reactiva con tu OK.

**Cómo se prepara de antemano.** Marca desde el principio qué rutinas son imprescindibles (norma 14 de las [normas comunes](normas-comunes.md)). Si no marcas ninguna, el modo apaga todas.

## Versión 2.0

### Qué problema resuelve

Un bot que lleva meses en marcha acumula instrucciones, correcciones y un historial largo. Cuando eso pesa en el uso, la solución es pasar a un bot limpio con una nota de traspaso, y dejar el antiguo como archivo.

En OpenBot conviene probar antes algo más barato. Dos conversaciones con el mismo bot son independientes ([bots](https://github.com/CopilotKit/OpenBot/blob/main/docs/coworkers.md)), y lo que un bot aprende (skills, hechos) pertenece al bot, no a la conversación. Si el problema es solo un historial largo, abre una conversación nueva, pégale la nota de traspaso y sigue. Si el problema son instrucciones infladas o contradictorias en su "Setup", entonces sí compensa una 2.0.

### Cuándo se propone

El coordinador propone una 2.0 cuando se dan las dos condiciones:

- El bot lleva más de dos meses activo.
- Ha superado el 15 % del uso en dos revisiones mensuales seguidas.

Si no puedes medir el porcentaje de uso por bot, usa un sustituto razonable: el bot con más conversaciones abiertas y más ejecuciones sin nadie delante en el filtro "Nobody watching".

### Cuándo no se migra

- **El coordinador.** Perdería el contexto general del equipo.
- **Los bots de acceso a sistemas delicados.** Cambiar su configuración exige repetir las concesiones de acceso y revisar los riesgos.
- **Los bots temporales que ya terminan.** Es más barato cerrarlos.

### Procedimiento

1. **Pide la nota de traspaso** al bot antiguo, con la [plantilla](../plantillas/nota-de-traspaso.md): estado, pendientes, decisiones con su motivo, errores que no hay que repetir, rutinas y referencias.
2. **Revisa la nota.** Es la única memoria que pasa a la 2.0 (en la edición personal, el bot nuevo no hereda hechos). Corrige lo que sobre o falte.
3. **Crea "<Nombre> 2.0"** con la [plantilla de descripción](../plantillas/descripcion-de-bot.md), pega la nota y concédele las mismas apps que el antiguo. Recrea sus rutinas a mano.
4. **Pasa al antiguo a archivo.** Cambia su nombre a "<Nombre> (archivo)". En su "Setup" escribe que está en pausa, que deriva todo a la 2.0 y que solo responde consultas puntuales de contexto. Apaga todas sus rutinas.
5. **Permite la consulta puntual.** En el "Setup" de la 2.0, añade que puede preguntar al antiguo cuando le falte contexto, de forma puntual. Para eso, concede a la 2.0 el traspaso al antiguo en su configuración de a quién pasa trabajo.
6. **Actualiza las referencias.** Revisa los "Setup" de los demás bots que pasaban trabajo al antiguo, los grupos donde participaba y cualquier skill o norma que lo nombre. Cambia el destino a la 2.0.
7. **Anota el cambio** en el registro mensual: fecha, motivo, qué se migró y qué se dejó.

### Texto para el "Setup" del bot de archivo

```
Estás en pausa y archivado. No inicias trabajo ni ejecutas rutinas. Si alguien te manda una tarea o un mensaje, respondes una sola vez que ese trabajo lo lleva ahora <Nombre> 2.0 y se lo pasas. Solo contestas consultas puntuales de contexto de <Nombre> 2.0, con lo que sepas, sin inventar.
```

## Bots temporales

Los bots de un proyecto con fecha de fin se crean con la fecha escrita en su descripción ("Estás activo hasta <fecha>"). Al llegar, el coordinador te propone cerrarlo y recoge en una nota lo que merezca guardarse.

## Repetir la auditoría

Cada seis meses, o cuando cambie algo importante en tu vida (nuevo empleo, nuevo proyecto, mudanza), repite la [auditoría pasiva](auditoria-pasiva.md). Compara con la anterior: lo que ha dejado de pesar sale del equipo, y lo que ha empezado a pesar entra.
