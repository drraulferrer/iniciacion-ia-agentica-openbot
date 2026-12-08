# Plantilla: registro de revisión mensual

Una entrada por mes. Se guarda donde tú quieras (un documento, una nota). La revisión sigue el procedimiento de [mantenimiento y versiones](../docs/mantenimiento-y-versiones.md).

```
REVISIÓN DE <mes y año>
Fecha: <dd/mm/aaaa>      Duración: <min>

1. Uso
   Límite de referencia: <el de tu plan o proveedor>      Uso del periodo: <cifra o estimación>      % del límite: <n>
   | Bot | Uso estimado | % del total | Meses activo | ¿Candidato a 2.0? |
   | --- | --- | --- | --- | --- |
   | <bot> | <n> | <n %> | <n> | sí / no |

2. Rutinas
   Activas: <n> de 20.
   | Bot | Rutina | Ejecuciones | Fallos | Decisión |
   | --- | --- | --- | --- | --- |
   | <bot> | <rutina> | <n> | <n> | mantener / apagar / borrar / cambiar frecuencia |

3. Ejecuciones sin nadie delante (Activity → Nobody watching)
   Resumen: <qué ocurrió, algo inesperado, sí / no>

4. Rechazos de permiso
   - <bot> | <acción rechazada> | <qué se hace: conceder, cambiar instrucción, dejar así>

5. Convivencia
   - Respuestas de más en grupos: <n> | bot: <...>
   - Tareas con más de dos mensajes entre bots: <n> | tarea: <...>
   - Acción: <reforzar norma en el Setup de ...>

6. Aprendizaje
   - Skills propuestas revisadas: <n> (aprobadas <n>, rechazadas <n>)
   - Hechos de bots revisados: <n>

7. Cambios en el equipo
   - Bots nuevos: <nombre y motivo>
   - Bots cerrados: <nombre y motivo>
   - Migraciones a 2.0: <nombre, fecha, nota de traspaso guardada en ...>
   - Organigrama actualizado: sí / no

8. Decisiones y próxima revisión
   - <decisión>
   Próxima revisión: <dd/mm/aaaa>
   ¿Modo de bajo consumo activado este mes? sí / no | Rutinas apagadas por ello: <lista>
```

## Registro de cambios (acumulado)

Una línea por cambio, con fecha y motivo, para que dentro de seis meses se entienda por qué el equipo es como es.

| Fecha | Cambio | Motivo |
| --- | --- | --- |
| <dd/mm/aaaa> | <qué cambió> | <por qué> |
