---
tipo: flujo
id: 004
nombre: actualizar-trabajo
version: 1.0
---

# Actualizar tareas y avances

## Propósito y disparador

Se usa cuando el humano informa ejecución, esperas, bloqueos, respuestas externas,
correcciones, nuevas fechas, decisiones o cambios de alcance. Perfil:
[coordinador](../004-perfiles/003-coordinador.md). Actualiza registros existentes;
no interpreta el avance informado como autorización de otras acciones.

## Entradas y registros

Leer mensaje, solicitud y, cuando existan, tarea, bitácora, decisiones y dependientes
afectados. Actualizar cada fuente de verdad según la regla 002. Para un cambio de
alcance o tareas nuevas que alteren el plan, registrar el hecho y pasar a
[003](003-planificar-trabajo.md).
Si todavía no hay plan, actualizar solo la solicitud y su siguiente paso; no crear
una tarea o bitácora ficticia para guardar una respuesta o cambiar una prioridad.

## Estados de tarea — fuente de verdad

| Estado | Significado | Transiciones permitidas |
|---|---|---|
| `pendiente` | No iniciada, sin impedimento registrado | `en-curso`, `en-espera`, `bloqueada`, `completada`, `cancelada` |
| `en-curso` | El responsable informó inicio | `pendiente`, `en-espera`, `bloqueada`, `completada`, `cancelada` |
| `en-espera` | Espera conocida con condición de salida y seguimiento | `pendiente`, `en-curso`, `bloqueada`, `completada`, `cancelada` |
| `bloqueada` | Un impedimento o prerrequisito impide actuar | `pendiente`, `en-curso`, `en-espera`, `completada`, `cancelada` |
| `completada` | Hay evidencia o confirmación explícita de cumplimiento | `pendiente` o `en-curso` al reabrir con motivo |
| `cancelada` | Ya no se realizará, con motivo | `pendiente` al reactivar con motivo |

Una corrección de un estado registrado por error se permite conservando el valor anterior,
el nuevo, la fuente y el motivo. No eliminar el historial.

## Pasos

1. Identificar el registro exacto. Si hay varios posibles o una fecha ambigua, aclarar
   antes de actualizar ese dato. Registrar por separado lo que sí es inequívoco.
   Antes de modificar una tarea de una solicitud cerrada o cancelada, usar 006 para
   reabrir la solicitud. Una corrección documental de un error, sin trabajo nuevo,
   puede registrarse conservando el estado final, su evidencia y el motivo de corrección.
2. Anotar hecho, fuente, fecha del evento si se conoce y fecha de registro. No usar la
   fecha del relato como fecha de ejecución si el humano indicó otra.
3. Aplicar la transición válida y actualizar avance, evidencia, fechas o condición de
   salida. `completada` exige evidencia del criterio cumplido o confirmación explícita
   del responsable o de quien tenga atribución para aceptar ese resultado. Si otra
   persona reporta el avance sin evidencia suficiente del criterio, conservarlo como
   reportado y solicitar la confirmación pertinente antes de completar; no atribuirle
   una verificación que no realizó.
   `en-espera` y `bloqueada` exigen motivo y responsable de seguimiento. Si falta fecha
   de seguimiento, dejarla pendiente de definir y señalarlo al humano.
   Cancelar o reactivar una tarea requiere una indicación humana, directa o incluida
   en una revisión aceptada. Antes de cancelarla, aplicar las comprobaciones de
   obligaciones y dependientes de 006 sin cancelar por ello toda la solicitud.
   Si hay obligaciones activas, conservar su gestión abierta y explicar lo pendiente.
4. Al aceptar un plan propuesto, registrar su aceptación. Las tareas conservan su estado:
   la aceptación no inicia una pendiente ni libera un bloqueo. Si se reportó un avance
   real antes de aceptar el plan, registrar el hecho sin inventar una aprobación y
   señalar la revisión pendiente.
   Si se informa una resolución de decisión, verificar quién decide según contexto,
   actualizar su documento y su historial conforme a la plantilla de decisión y revisar
   tareas afectadas. Aceptar una decisión no completa por sí mismo la ejecución asociada.
5. Revisar dependencias: liberar una tarea bloqueada solo si todos sus prerrequisitos
   están completos y no hay otro impedimento. Si nunca se inició, dejarla `pendiente`;
   si hay ejecución o una espera ya informadas que continúan, reflejar ese hecho sin
   inventar un reinicio. Conservar el historial y la evidencia de inicio anteriores.
   Si se reabre un prerrequisito, revisar impacto en dependientes, incluso completados;
   no invalidar evidencia anterior automáticamente. Si una tarea aún abierta no puede
   continuar por ese requisito, registrar el bloqueo y conservar su avance previo.
   Buscar dependientes en todo `proyecto/005-tareas/`, no solo en la misma solicitud.
   Actualizar también el resumen y el punto de retoma de las solicitudes afectadas.
6. Recalcular el estado de la solicitud con los criterios del apartado siguiente y las
   transiciones de 002. No confundir la aceptación del plan con el avance de una tarea.
7. Registrar resumen del avance y actualizar el siguiente paso de la solicitud y,
   si existe, el punto de retoma de la bitácora con el siguiente paso concreto y sus
   impedimentos. Registrar reconciliaciones pendientes si no se logró actualizar
   todos los archivos.
8. Informar cambios guardados, tareas liberadas y siguiente acción. No cerrar la
   solicitud automáticamente: proponer [006](006-cerrar-solicitud.md).

## Resumen operativo de la solicitud

Aplicar estos criterios en orden para solicitudes abiertas:

1. Si falta una aclaración esencial de alcance o resultado, `por-aclarar`, conservando
   el plan y los avances existentes. Una duda no esencial no detiene las demás tareas.
2. Sin plan, mantener el estado de revisión de 002; no usar estados de ejecución.
   Si se informa trabajo ya realizado, registrar el hecho y pasar a 003 y 004 para
   organizarlo y documentar las tareas, sin simular ejecución o aceptación previa.
3. Con un plan y al menos una tarea, y todas completadas o canceladas sin brechas de
   alcance, `por-verificar`. Un plan vacío o incompleto no cumple esta condición:
   completar la planificación con 003. No promoverla a `por-verificar` por una lista
   vacía; si ya estaba allí y se descubre una brecha, volver a `planificada` o
   `por-aclarar` según falte desglose o una definición esencial, con motivo registrado.
   Si todas se cancelaron y se abandonó el objetivo, corresponde cancelar con 006.
   Si quedan brechas pese a que todas figuran resueltas, usar 003 para registrar el
   trabajo faltante antes de recalcular; no dar el objetivo por logrado.
4. Con una tarea `en-curso` o alguna acción ejecutable de una revisión aceptada, `en-curso`.
   Las tareas nuevas o modificadas de una revisión propuesta no están habilitadas aún.
5. Si solo restan esperas conocidas y tareas impedidas por esas esperas, `en-espera`.
   Si además existe un impedimento independiente sin resolver y ninguna acción
   habilitada, `bloqueada`; explicar también las esperas que siguen vigentes.
6. Con tareas pendientes de aceptar la primera revisión y sin ejecución, esperas reales
   ni impedimentos externos distintos de esa aceptación y sus dependencias, `planificada`.
   Una propuesta pendiente no se trata por sí sola como un bloqueo.
7. Si no hay acciones habilitadas y existe un impedimento no resuelto, `bloqueada`.
   Si la revisión pendiente es la única condición para habilitar lo restante, `planificada`.

Una dependencia cancelada no se considera cumplida: revisar o reemplazar ese requisito
mediante 003. En solicitudes cerradas o canceladas, aplicar la guarda del paso 1.
Si una dependencia reabierta o cancelada afecta un resultado ya cerrado, registrar la
discrepancia sin invalidar el cierre ni reabrirlo por iniciativa del agente; informar
al humano para que decida. Los cambios de alcance o plan quedan sujetos a 003.

## Excepciones y retoma

Una tarea con resultado informado que contradice su criterio queda con la discrepancia
documentada; preguntar antes de completarla. Una entrega parcial no completa el total.
Repetir el mismo aviso no crea otra tarea ni otro avance idéntico: verificar registros.
Al retomar, leer punto de retoma y cambios recientes, completar enlaces pendientes y
continuar desde el estado guardado.
