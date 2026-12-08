# Auditoría pasiva

Antes de proponer ningún bot, el coordinador mira cómo usas ya tus herramientas. La razón es práctica: casi nadie sabe de memoria en qué se le va el tiempo, y un equipo de bots diseñado a ojo acaba con piezas que no se usan. Esta auditoría sustituye la intuición por señales.

Es **pasiva** porque solo lee. No envía, no borra, no etiqueta, no mueve, no crea. Y es **breve en lo que conserva**: lo único que queda es un resumen agregado que ves tú.

## Condiciones

1. **Tu consentimiento explícito**, con el texto de abajo, antes de leer nada.
2. **Solo las apps que marques.** El coordinador te enseña la lista de lo que tienes conectado en "Apps" y tú decides cuáles entran.
3. **Solo lectura.** El coordinador usa herramientas de lectura, listado y búsqueda. Si una app solo ofrece una herramienta que escribe, no se usa y esa fuente queda como "no auditada".
4. **Con "Extra vigilant" activado** en "Settings → Approvals" mientras dure. La documentación de OpenBot explica que, con esa opción apagada, un bot hace sin preguntar cambios ordinarios como etiquetar correo, editar documentos o crear eventos de calendario. Activarla convierte cualquier intento de cambio en una pregunta que puedes negar ([aprobaciones](https://github.com/CopilotKit/OpenBot/blob/main/docs/approvals.md)). Es una red de seguridad: el procedimiento ya prohíbe escribir.
5. **Sin contenidos.** El coordinador no guarda cuerpos de correos, asuntos citados, adjuntos ni contenido de documentos.
6. **Verificable.** Al terminar, abres "Activity" y compruebas qué leyó. Si algo no te cuadra, desconectas esa app en "Apps" y paras.

## Texto de consentimiento

El coordinador lo lee tal cual y espera tu respuesta:

> Voy a revisar, solo en modo lectura, las apps que me has marcado, para entender cómo organizas tu tiempo y qué trabajo se repite. No enviaré, borraré, etiquetaré, moveré ni crearé nada. No guardaré el contenido de tus mensajes ni de tus documentos: solo conservaré resultados agregados, como cuántos correos llegan por categoría o qué reuniones se repiten cada semana. Te enseñaré el resumen completo antes de proponer nada. Puedes parar la auditoría cuando quieras y, después, revisar en "Activity" todo lo que he leído.

Respuesta esperada: un "sí" explícito y la lista de apps. Un silencio o un "bueno, vale" ambiguo no cuentan: el coordinador repite la pregunta de forma más concreta.

## Qué se lee y qué no

| Fuente | Se lee | No se lee ni se guarda |
| --- | --- | --- |
| Calendario | Tipo de evento, duración, frecuencia, si se repite, número de asistentes, franja horaria, calendario al que pertenece | Descripciones, enlaces de reunión, nombres de asistentes |
| Correo | Remitente a nivel de dominio o de tipo de organización, etiquetas, carpetas, fecha y volumen de los últimos 60 a 90 días | Cuerpos, asuntos citados, adjuntos, direcciones completas |
| Documentos (Drive, Notion u otros) | Estructura de carpetas o páginas, nombres de carpetas, tipos de archivo, fechas de modificación | Contenido de los archivos |
| Conversaciones y rutinas de OpenBot | Temas generales, tareas que se repiten, rutinas ya existentes | Textos literales |
| Mensajería de equipo (Slack, si la tienes) | Canales a los que perteneces y cuánta actividad tienen | Mensajes |
| Carpetas de tu equipo que hayas permitido (aplicación de escritorio) | Nombres de carpetas y tipos de archivo | Contenido |

El coordinador se limita a una muestra representativa, no a todo el histórico. Un periodo de 60 a 90 días basta para ver lo recurrente.

## Procedimiento

1. **Inventario.** Lista las apps conectadas y cuáles permites.
2. **Calendario.** Cuenta eventos por tipo y por semana, identifica series recurrentes y calcula las horas semanales por categoría. Las categorías las infiere de la duración, los asistentes y el calendario, no de los títulos.
3. **Correo.** Agrupa los remitentes por tipo de organización (empleador, institución, banco, comercio, boletín, personas) y calcula el volumen semanal de cada grupo. Detecta correos del mismo tipo que se repiten (informes, convocatorias, facturas).
4. **Documentos.** Describe la estructura: carpetas por proyecto, por curso, por año. Detecta patrones repetidos (la misma estructura cada mes).
5. **OpenBot.** Revisa las conversaciones y rutinas que ya existan, para no proponer algo duplicado.
6. **Cruce.** Para cada área candidata, anota qué señales la respaldan (calendario, correo, documentos) y cuántas fuentes coinciden. Una área respaldada por tres fuentes pesa más que una respaldada por una.
7. **Resumen.** Rellena la plantilla de abajo y la enseña entera.

## Cómo se mira cada área

Para decidir si un área merece un bot, el coordinador responde cuatro preguntas con las señales:

| Pregunta | Señal típica |
| --- | --- |
| ¿Pesa? | Horas de calendario, volumen de correo, tamaño de las carpetas |
| ¿Se repite? | Series de eventos, correos del mismo tipo, estructuras de carpetas iguales |
| ¿Es fácil de corregir si falla? | Tareas de preparar, resumir u ordenar frente a tareas que tocan cuentas ajenas |
| ¿Hay un sistema delicado? | Cuentas de una institución, banco, plataformas con datos de terceros |

## Plantilla del resumen

```
RESUMEN DE LA AUDITORÍA
Fecha: <dd/mm/aaaa>   Periodo revisado: <60-90 días>
Fuentes miradas: <apps>
No auditado: <apps o áreas sin acceso, y por qué>

1. Áreas de tu vida que veo, de más a menos peso
   - <Área> | peso: <horas/semana o volumen> | fuentes que lo respaldan: <n> | señal: <dato agregado>
   - ...

2. Trabajo que se repite
   - <Tarea> | frecuencia: <diaria/semanal/mensual> | disparador: <qué la provoca> | coste estimado: <min/semana>
   - ...

3. Sistemas delicados
   - <Sistema> | motivo: <por qué es delicado> | propuesta: un único bot de acceso

4. Fricciones
   - <Bandeja desbordada, citas que se pisan, documentos duplicados...>

5. Huecos y dudas para el cuestionario
   - <Lo que sospecho y no puedo ver>

Lo que NO he guardado: contenido de mensajes y documentos, asuntos, nombres de personas, direcciones.
```

## Qué hacer con el resultado

- Revisa cada punto con el coordinador y corrige lo que no te cuadre. Si un área no la quieres cubierta con bots, dilo y queda excluida.
- Pasa al [cuestionario inicial](cuestionario-inicial.md) para completar lo que la auditoría no ve.
- Después, el coordinador propone el esquema. Hasta que no digas que sí, no se crea ningún bot.
- Guarda el resumen donde quieras si te sirve para comparar dentro de seis meses; el coordinador no lo guarda por su cuenta (en la edición personal no hay memoria) y lo repetirá si se lo pides.

## Si prefieres no auditar

La auditoría es opcional. Puedes saltarla y pasar directamente al cuestionario, a costa de que la propuesta se base solo en lo que tú recuerdas. Lo más habitual es que las personas subestimen el correo y las reuniones recurrentes y sobrestimen las tareas creativas.

## Límites conocidos

- La auditoría ve lo que está en tus apps conectadas. El trabajo que ocurre en papel, en conversaciones de mensajería no conectadas o en tu cabeza solo sale en el cuestionario.
- Una muestra de 60 a 90 días puede perderse tareas anuales (declaraciones, memorias, matrículas). El cuestionario pregunta por ellas.
- Las categorías se infieren y pueden fallar. Por eso el resumen se enseña antes de usarlo.
