---
tipo: flujo
id: 004
nombre: actualizar-trabajo
version: 1.0
---

# Actualizar tareas y avances

## Propósito y disparador

Se usa cuando el humano informa ejecución, esperas, bloqueos, respuestas externas,
correcciones, nuevas fechas o cambios de alcance. Perfil:
[coordinador](../004-perfiles/003-coordinador.md). Actualiza registros existentes;
no interpreta el avance informado como autorización de otras acciones.

## Entradas y registros

Leer mensaje, tarea, solicitud, bitácora y dependientes afectados. Actualizar cada
fuente de verdad según la regla 002. Para un cambio de alcance o tareas nuevas que
alteren el plan, registrar el hecho y pasar a [003](003-planificar-trabajo.md).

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
2. Anotar hecho, fuente, fecha del evento si se conoce y fecha de registro. No usar la
   fecha del relato como fecha de ejecución si el humano indicó otra.
3. Aplicar la transición válida y actualizar avance, evidencia, fechas o condición de
   salida. `completada` exige criterio cumplido o confirmación humana explícita;
   `en-espera` y `bloqueada` exigen motivo y responsable de seguimiento. Si falta fecha
   de seguimiento, dejarla pendiente de definir y señalarlo al humano.
4. Al aceptar un plan propuesto, registrar su aceptación. Las tareas siguen pendientes
   hasta informar ejecución. Si se reportó un avance real antes de aceptar el plan,
   registrar el hecho sin inventar una aprobación y señalar la revisión pendiente.
5. Revisar dependencias: liberar una tarea bloqueada solo si todos sus prerrequisitos
   están completos y no hay otro impedimento. Dejarla `pendiente`, sin afirmar inicio.
   Si se reabre un prerrequisito, revisar impacto en dependientes, incluso completados;
   no invalidar evidencia anterior automáticamente.
6. Actualizar la solicitud según su situación real: con trabajo iniciado o acciones
   ejecutables de plan aceptado, `en-curso`; si solo restan esperas, `en-espera`; si no
   puede avanzar por impedimentos, `bloqueada`; con todas las tareas resueltas y sin
   dudas sobre las canceladas, `por-verificar`. Un plan aún no aceptado y sin ejecución
   conserva `planificada`. Usar los estados y transiciones de 002; en caso de cambio de
   alcance pendiente de aclaración, `por-aclarar`. No cambiar una solicitud cerrada
   o cancelada mediante este flujo: usar 006 para reabrirla.
7. Registrar resumen del avance y actualizar punto de retoma de la bitácora con el
   siguiente paso concreto y sus impedimentos. Registrar reconciliaciones pendientes
   si no se logró actualizar todos los archivos.
8. Informar cambios guardados, tareas liberadas y siguiente acción. No cerrar la
   solicitud automáticamente: proponer [006](006-cerrar-solicitud.md).

## Excepciones y retoma

Una tarea con resultado informado que contradice su criterio queda con la discrepancia
documentada; preguntar antes de completarla. Una entrega parcial no completa el total.
Repetir el mismo aviso no crea otra tarea ni otro avance idéntico: verificar registros.
Al retomar, leer punto de retoma y cambios recientes, completar enlaces pendientes y
continuar desde el estado guardado.
