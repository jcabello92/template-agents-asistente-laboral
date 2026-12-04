---
tipo: flujo
id: 002
nombre: registrar-solicitud
version: 1.0
---

# Registrar y aclarar una solicitud

## Propósito y disparador

Se usa cuando el humano pide ingresar una necesidad o requerimiento nuevo.
Perfil: [analista](../004-perfiles/001-analista.md). Una actualización de un pedido
existente usa [004](004-actualizar-trabajo.md).

## Entradas y registros

Leer el pedido, el contexto pertinente y solicitudes similares. Crear en
`proyecto/003-solicitudes/` con la [plantilla de solicitud](../001-plantillas/XXX-solicitud.md).
Un registro reúne la necesidad y su resultado esperado, no una solución inventada.

## Estados de solicitud — fuente de verdad

| Estado | Significado | Transiciones permitidas |
|---|---|---|
| `pendiente` | Registrada, falta revisar o aclarar | `por-aclarar`, `lista-para-planificar`, `cancelada` |
| `por-aclarar` | Faltan datos esenciales | `pendiente`, `lista-para-planificar`, `planificada`, `en-curso`, `en-espera`, `bloqueada`, `por-verificar`, `cancelada` |
| `lista-para-planificar` | Objetivo y restricciones suficientes | `por-aclarar`, `planificada`, `cancelada` |
| `planificada` | Tiene plan y tareas, sin ejecución ni acciones habilitadas de plan aceptado | `por-aclarar`, `en-curso`, `en-espera`, `bloqueada`, `por-verificar`, `cancelada` |
| `en-curso` | Hay ejecución iniciada o acciones ejecutables de un plan aceptado | `por-aclarar`, `planificada`, `en-espera`, `bloqueada`, `por-verificar`, `cancelada` |
| `en-espera` | Solo restan esperas con condición y seguimiento | `por-aclarar`, `en-curso`, `planificada`, `bloqueada`, `por-verificar`, `cancelada` |
| `bloqueada` | No se puede avanzar sin resolver un impedimento | `por-aclarar`, `en-curso`, `planificada`, `en-espera`, `por-verificar`, `cancelada` |
| `por-verificar` | Tareas resueltas, falta verificar o aceptar el resultado | `por-aclarar`, `en-curso`, `planificada`, `en-espera`, `bloqueada`, `cerrada`, `cancelada` |
| `cerrada` | Resultado verificado y aceptado | `lista-para-planificar` al reabrir con motivo |
| `cancelada` | Se abandona con motivo registrado | `lista-para-planificar` al reabrir con motivo |

Los flujos 003, 004 y 006 usan esta tabla; no definen estados alternativos.
Desde `por-aclarar`, una solicitud sin plan vuelve a revisión o queda lista para
planificar. Si ya tiene plan, al resolver la duda se recupera su situación real según
004, conservando tareas e historial. Una solicitud no pierde su plan por quedar
temporalmente `por-aclarar`.

## Pasos

1. Identificar si ya existe el pedido. Ante una coincidencia incierta, preguntar si es
   la misma solicitud antes de duplicarla.
2. Registrar objetivo, solicitante, responsable, alcance, resultado verificable, plazo,
   prioridad y restricciones conocidos. Lo desconocido queda `Por definir`.
3. Revisar contra funciones y procedimientos. Si falta un dato indispensable para
   planificar, guardar `por-aclarar` con preguntas concretas; si no, `lista-para-planificar`.
4. Registrar fuente, fecha y cambios de estado en el historial.
5. Presentar el ID, resumen y siguiente paso. Continuar con 003 si el pedido ya incluye
   planificar; de lo contrario, terminar aquí.

## Excepciones y retoma

No asumir que «urgente» tiene una fecha ni inventar el presupuesto. Si un campo no
impide avanzar, puede resolverse como primera tarea del plan. El documento conserva las
preguntas y el siguiente paso para retomar. Cambios de alcance de trabajo ya planificado
se registran con 004 y se replantean con 003.
