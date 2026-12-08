# Iniciación a la IA agéntica para OpenBot

Un paquete para que tu primer bot de [OpenBot](https://github.com/CopilotKit/OpenBot), el que te acompaña desde que lo instalas y que aquí llamamos el coordinador (tu "Jarvis"), te ayude a decidir qué otros bots necesitas y cómo organizarlos.

## Para quién es

Para quien acaba de instalar OpenBot y se encuentra con una página en blanco. Ya tiene un asistente que sirve para casi todo, pero no sabe qué más puede hacer un bot, con qué herramientas se conecta ni en qué parte de su vida compensa tener uno especializado. Ese desconocimiento es el primer obstáculo, y no se resuelve con una plantilla de bots genéricos: se resuelve mirando cómo trabaja de verdad cada persona.

Por eso el paquete empieza por ahí. Antes de proponer ningún bot, el coordinador explica qué puede hacer un bot y qué apps existen, revisa en modo solo lectura y con tu permiso cómo usas tu calendario, tu correo o tus carpetas, completa los huecos con un cuestionario corto y solo entonces propone un equipo inicial de tres a cinco bots, con su organigrama, para que lo apruebes.

## Qué contiene

El corazón es una skill de OpenBot, `iniciacion-ia-agentica`, que se invoca con `/` desde cualquier conversación. Guía al coordinador por nueve fases: acuerdos, qué pueden hacer los bots, auditoría pasiva, cuestionario, propuesta de esquema, creación, convivencia entre bots, control del consumo y mantenimiento. Los documentos de `docs/` desarrollan cada parte para que tú las leas y las ajustes, y `plantillas/` trae los formatos para descripciones, traspasos y revisiones.

## Inicio rápido

1. **Instala OpenBot.** La vía más sencilla es la aplicación de escritorio (Mac o Windows), que trae el backend incluido. Sigue la sección "Getting started" del [README de OpenBot](https://github.com/CopilotKit/OpenBot#getting-started).
2. **Conecta lo que ya usas.** En "Apps", conecta tu correo, tu calendario y tu almacén de documentos (por ejemplo Gmail, Google Calendar y Google Drive o Notion). Cuantas más señales tenga el coordinador, mejor sale la auditoría. No hace falta conectar todo: lo que no conectes no se mira.
3. **Instala la skill.** En "Skills", crea una skill nueva con el slug `iniciacion-ia-agentica` y pega el contenido de [`skills/iniciacion-ia-agentica/SKILL.md`](skills/iniciacion-ia-agentica/SKILL.md). También puedes subir el archivo a una conversación y pedirle al coordinador que la guarde con su skill `skill-creator`, que te pide confirmar con un botón antes de escribir nada. Los detalles y lo que no está verificado están en la sección final de la propia skill.
4. **Escribe `/iniciacion-ia-agentica` en una conversación con tu coordinador.** Te explicará qué va a hacer, te pedirá permiso para la auditoría, te enseñará un resumen y te propondrá un equipo inicial. No se crea nada hasta que digas que sí.

## Estructura del repositorio

```
.
├── README.md
├── LICENSE
├── skills/
│   └── iniciacion-ia-agentica/
│       └── SKILL.md                  la skill principal, completa y autónoma
├── docs/
│   ├── catalogo-de-capacidades.md    qué hace un bot y con qué apps, por áreas de la vida
│   ├── auditoria-pasiva.md           procedimiento, texto de consentimiento y plantilla del resumen
│   ├── cuestionario-inicial.md       preguntas para completar lo que la auditoría no ve
│   ├── normas-comunes.md             bloque listo para pegar en la memoria o en cada bot
│   └── mantenimiento-y-versiones.md  revisión mensual, control del consumo y versión 2.0
└── plantillas/
    ├── descripcion-de-bot.md
    ├── nota-de-traspaso.md
    ├── registro-de-revision-mensual.md
    └── organigrama-ejemplo.md        organigrama en Mermaid de una persona ficticia
```

## Antes de empezar: lo que conviene saber de OpenBot

Todo lo que el paquete afirma sobre OpenBot sale de su documentación oficial, y cada documento enlaza la página concreta. Hay cuatro hechos que cambian cómo se aplica:

- **La edición personal no tiene memoria.** La memoria compartida entre bots existe en la edición de equipo con CopilotKit Intelligence. En la personal, las normas comunes viajan en las instrucciones de cada bot (su "Setup") y en una skill. El paquete cubre las dos vías.
- **Las rutinas tienen un mínimo de 15 minutos y un máximo de 20 activas a la vez.** Por eso las rutinas de este paquete se piensan pocas y con motivo.
- **Enviar, compartir, publicar y borrar piden siempre confirmación, y pagar lo hace siempre la persona.** Pero otros cambios ordinarios, como etiquetar correo o crear un evento en tu calendario, no piden permiso si no activas "Extra vigilant". La auditoría te pide activarlo mientras dure.
- **Que un bot cree otros bots no está documentado.** El coordinador te prepara el nombre, el título y las instrucciones de cada bot, y los creas tú desde "Bots".

## Licencia

MIT. Consulta [LICENSE](LICENSE). Rellena el nombre del titular antes de publicar el repositorio.

## Aviso

Este paquete no pertenece a CopilotKit ni está respaldado por ella. OpenBot cambia con rapidez: si algo de la interfaz no coincide con lo que aquí se describe, manda la documentación de tu versión.
