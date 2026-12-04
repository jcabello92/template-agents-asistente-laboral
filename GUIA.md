# Guía de uso

Abre el agente en la raíz de tu espacio laboral instalado. Los registros permanecen
en `agents/miembro/`, por lo que otra sesión puede retomar el trabajo.
Este espacio corresponde a tu trabajo continuo: úsalo durante el año y conserva sus
pendientes al cambiar de sesión o de agente. Para retomar desde otra herramienta,
abre la misma copia actualizada del repositorio y pide «Revisa mis pendientes y el
punto de retoma». No necesitas reconstruir el contexto desde conversaciones anteriores.

## Configurar tu trabajo

> Ayúdame a definir mi contexto laboral: funciones, responsabilidades, recursos,
> autorizaciones y personas con quienes coordino.

Puedes hacerlo por partes. Lo desconocido queda como pendiente de confirmar.
Puedes dejar esta configuración para más adelante: el marco compartido no contiene tus
funciones. Se completan en `agents/miembro/001-contexto/` y el agente pregunta solo por
los datos que necesite para el pedido concreto.

## Ingresar una solicitud

> Registra esta solicitud: necesitamos resolver [...], antes de [...].

El agente busca duplicados, registra lo conocido y pregunta lo necesario. Puedes añadir
«y planifícala» para continuar al desglose sin otro pedido.

## Desglosar y ordenar

> Planifica la solicitud 001. Distingue mis acciones, las compras, las aprobaciones
> y lo que debemos solicitar a un externo.

Recibirás tareas con responsable, dependencias y resultado comprobable. Las compras
con especificaciones o cantidades desconocidas tendrán una tarea previa para definirlas.
Un plan propuesto no equivale a autorización de gasto ni a una compra realizada.
Puedes aceptar el plan para habilitar sus acciones. Esto no marca ninguna tarea como
iniciada. Al replanificar se conservan las revisiones y aceptaciones anteriores.
Si descartas una propuesta de revisión, el agente conserva su historial y recupera
el plan aceptado anterior cuando siga siendo viable. Los avances reales y obligaciones
adquiridas se mantienen registrados; descartar el plan no cancela la solicitud.

## Actualizar tareas

> En la tarea 003, el proveedor confirmó entrega para el martes 15. Registra que
> seguimos esperando el material y anota el próximo seguimiento para el lunes 14.

El agente aclarará mes, año o zona horaria si son ambiguos. El seguimiento queda anotado;
no habrá una notificación automática sin una integración configurada.

> Completé la tarea 002. Aquí está la evidencia [...].

> La tarea 004 está bloqueada por falta de autorización. Puedo avanzar en la 005.

Se actualizan las tareas afectadas, el historial y el punto de retoma. Una espera en una
tarea no bloquea automáticamente todo el trabajo.
Si la solicitud aún no tiene plan, la actualización se guarda en ella, sin crear tareas
ficticias. Puedes informar también una autorización o decisión, indicando quién resolvió.

## Organizar el día

> Revisa todos mis pendientes y propón qué hacer hoy. Tengo tres horas disponibles.

El agente compara solicitudes, fechas comprometidas, impacto y dependencias. Separará
acciones ejecutables, seguimientos y decisiones que necesitas resolver.

## Cerrar o cambiar el plan

> Verifica si podemos cerrar la solicitud 001 con estas evidencias [...].

> Cambió el alcance de la solicitud 001. Replanifica conservando el historial.

> Cancela la solicitud 001 por [...].

Una cancelación conserva el registro y señala compras o compromisos que aún requieren
gestión humana. La solicitud seguirá abierta si quedan obligaciones activas sin resolver
o transferir a otra solicitud del mismo espacio. La reapertura deja constancia del motivo.
