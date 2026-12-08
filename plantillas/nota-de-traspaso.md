# Plantilla: nota de traspaso

La escribe el bot que se archiva y la lee el que lo sustituye (la "2.0"). En la edición personal no hay memoria, así que esta nota es lo único que pasa de uno a otro: tiene que bastar para trabajar sin preguntar. Se pide al bot antiguo con este mensaje:

> Escribe tu nota de traspaso con la plantilla que te paso. Solo hechos que puedas respaldar con lo que ha pasado en tus conversaciones. Si no sabes algo, escribe "sin datos". No inventes. No incluyas contraseñas ni claves.

Pásala a la 2.0 en su primera conversación y guárdala como archivo del bot nuevo.

```
NOTA DE TRASPASO · <Nombre> → <Nombre> 2.0
Fecha: <dd/mm/aaaa>      Motivo del traspaso: <historial largo, instrucciones infladas, otro>

1. Trabajo
   Alcance (una frase): <tu ÚNICO trabajo es...>
   Estado actual: <qué está hecho y qué está a medias>
   Dónde está el material: <carpetas, documentos y su nombre>

2. Pendientes (por orden de urgencia)
   - <tarea> | fecha: <dd/mm> | siguiente paso: <acción concreta> | espera a: <persona o dato>
   - ...

3. Decisiones tomadas y su motivo
   - <decisión> | por qué: <motivo> | fecha: <dd/mm/aaaa>

4. Errores que no hay que repetir
   - <error> | cómo se evita: <regla concreta>

5. Normas del proyecto (más allá de las comunes)
   - <norma>

6. Rutinas
   - <qué hace> | cuándo empieza | actúa o solo avisa | hasta cuándo | estado: activa / apagada

7. Apps y permisos que usa
   - <app> | para qué | concedida desde: <fecha>

8. Con quién trabaja
   - Recibe trabajo de: <bots o la persona>
   - Pasa trabajo a: <bots>
   - Grupos en los que participa: <lista>

9. Lo que el bot antiguo sigue sabiendo y la 2.0 podrá consultarle
   - <tema> (consulta puntual, sin pedirle trabajo)

10. Lo que no sé
   - <lagunas honestas de la nota>
```

## Cómo se revisa

Antes de entregarla a la 2.0, léela tú y comprueba tres cosas:

1. Los pendientes tienen una fecha y un siguiente paso, no solo un nombre.
2. Cada error tiene su regla.
3. No hay datos personales que no deban viajar, ni claves ni accesos.
