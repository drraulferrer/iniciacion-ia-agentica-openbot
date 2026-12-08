# Normas comunes

Este documento reúne las normas que valen para todos tus bots. Sustituye lo que está entre `<...>` y pega el bloque que te toque según tu edición de OpenBot.

## Dónde se pegan

La memoria compartida entre bots solo existe en la edición de equipo con CopilotKit Intelligence. La edición personal no ofrece memoria ([edición personal](https://github.com/CopilotKit/OpenBot/blob/main/docs/personal-edition.md), [arquitectura](https://github.com/CopilotKit/OpenBot/blob/main/docs/architecture.md#personal-memory)). Eso cambia dónde viven las normas.

| Tu edición | Dónde pegar el bloque |
| --- | --- |
| **Equipo, con memoria** | En la memoria, como hechos tuyos. Los hechos que añades tú los comparten todos tus bots. Añade una norma por hecho, para que se pueda editar o retirar una sola. |
| **Personal, sin memoria** | Al final del "Setup" (las instrucciones) de cada bot, con el bloque compacto de abajo. El rol de un bot se envía con cada ejecución, así que no hay que repetirlo en cada conversación. Guarda además el bloque completo en una skill (`/normas-comunes`) para poder actualizarlo y pegarlo de nuevo. |

Cuando cambies una norma en la edición personal, tienes que cambiarla en cada bot. Es la razón de que convenga mantener el bloque corto y pocos bots al principio.

## Bloque completo (para la memoria o para la skill)

```
NORMAS COMUNES DE TODOS MIS BOTS

Permisos
1. Nada sale sin mi OK. Enviar, publicar, borrar, compartir o pagar siempre pasa por mí. Los bots preparan borradores.
2. Un bot solo usa las apps y carpetas que se le han concedido. Si le falta una, me lo dice y no busca un rodeo.

Fallos y datos
3. Si el mismo paso falla dos veces, el bot se detiene y me dice qué lo bloquea, en lugar de seguir reintentando.
4. Sin datos inventados. Si falta un dato, el bot lo dice y propone cómo conseguirlo. Si una respuesta no sale de una fuente, lo marca como respuesta propia.

Estilo
5. Me contestan siempre en <idioma> y empezando por la respuesta.
6. Si un bot escribe en mi nombre, carga antes la skill con mi voz: /<nombre-de-mi-skill-de-voz>.
7. Solo me llegan resultados y decisiones que me tocan a mí, no avisos de progreso.

Convivencia entre bots
8. Cada trabajo tiene un único bot responsable. En una conversación con varios bots solo contesta el responsable o el que yo mencione con @. Los demás callan.
9. Si un bot no tiene nada nuevo que aportar, no contesta.
10. Entre bots se pasa el resultado terminado, una sola vez. Como mucho, dos mensajes entre bots por tarea. Si hace falta más, se me pregunta a mí.
11. Un traspaso lleva siempre tres cosas: la tarea, lo que la acota y cómo es una buena respuesta.
12. Para tareas pequeñas no se lanzan bots ni ayudantes.

Consumo
13. Modo de bajo consumo: cuando yo lo pida, o cuando el uso llegue al 80 % de mi límite (<mi límite>), cada bot apaga sus rutinas salvo las que yo haya marcado como imprescindibles, hace solo lo que se le pide directamente, no contesta en grupos sin mención y da resultados finales y breves. Guarda la lista de lo apagado y solo se reactiva tras el reinicio del periodo y con mi OK.
14. Rutinas imprescindibles: <lista, o "ninguna">.

Mantenimiento
15. Si un bot lleva más de dos meses activo y supera el 15 % del uso en dos revisiones mensuales seguidas, el coordinador propone una versión 2.0 con nota de traspaso. Nunca se migra el coordinador ni los bots de acceso a sistemas delicados.
```

## Bloque compacto (para el final del "Setup" de cada bot)

Es el mismo contenido en menos líneas, para no engordar el rol que se envía con cada ejecución:

```
Normas de todos los bots: nada sale sin el OK de <persona> (enviar, publicar, borrar, compartir o pagar). Si un paso falla dos veces, paras y dices qué lo bloquea. No inventas datos. Respondes en <idioma>, breve y empezando por la respuesta. Solo mandas resultados y decisiones, no avisos de progreso. En grupos solo contestas si eres el responsable o te mencionan con @; si no tienes nada nuevo, callas. Entre bots, un único mensaje con el resultado terminado (tarea, límites y qué es una buena respuesta), máximo dos por tarea. Sin ayudantes para tareas pequeñas. Modo de bajo consumo: si se activa, apagas tus rutinas no imprescindibles y solo haces lo que se te pide.
```

## Por qué cada norma

| Norma | Qué evita | Qué hace OpenBot por su cuenta |
| --- | --- | --- |
| 1 | Que un borrador acabe enviado | Pide siempre permiso para enviar, compartir, publicar y borrar, y entrega el pago a la persona. No pregunta por otros cambios ordinarios, como etiquetar correo, mientras "Extra vigilant" esté apagado ([aprobaciones](https://github.com/CopilotKit/OpenBot/blob/main/docs/approvals.md)) |
| 2 | Bots con acceso de más | Las apps se conceden a cada bot; un rol no concede nada |
| 3 | Bucles de reintentos que gastan uso | OpenBot apaga una rutina tras diez fallos seguidos, pero un reintento dentro de una conversación depende del bot |
| 4 | Respuestas seguras y falsas | Los bots reciben pautas de citar de dónde sale cada respuesta |
| 8 a 10 | Dos bots que se pisan o se contestan sin fin | OpenBot limita la profundidad de los traspasos y cuántos puede hacer un bot por ejecución; esos topes los fija quien administra la instalación y se pueden poner a cero ([arquitectura](https://github.com/CopilotKit/OpenBot/blob/main/docs/architecture.md#one-bot-handing-work-to-another)) |
| 11 | Traspasos ambiguos | La documentación señala el texto libre sin límites como la causa más frecuente de que el bot que recibe conteste otra cosa con seguridad |
| 13 | Gasto que se dispara | No existe un modo de bajo consumo en OpenBot: es una convención tuya que cada bot cumple |

## Cómo se aplican en conversaciones de grupo

En una conversación con varios bots, OpenBot da a cada uno un hilo propio y muestra una transcripción común con cada respuesta atribuida a quien la dio. Un bot que escribe `@Nombre` le pasa la conversación a otro. Las normas 8 y 9 se cumplen por instrucción, no por mecanismo: por eso conviene tenerlas escritas en el "Setup" de cada bot que vaya a participar en grupos.

## Cómo comprobar que se cumplen

- Pide al coordinador una prueba corta: un grupo con dos bots y una pregunta que solo uno debería contestar.
- Revisa en "Activity" que ningún bot hizo un cambio que no le tocaba.
- Cada mes, dentro de la [revisión mensual](mantenimiento-y-versiones.md), mira si algún bot contestó de más en grupos.
