---
tipo: flujo
id: 003
nombre: planificar-trabajo
version: 1.0
---

# Planificar o replanificar trabajo

## Propósito y disparador

Convertir una solicitud lista en acciones concretas, o revisar un plan cuando cambian
sus condiciones. Perfil: [planificador](../004-perfiles/002-planificador.md).
La ejecución queda a cargo de las personas asignadas.

## Entradas y registros

Leer solicitud, contexto, decisiones pertinentes y tareas existentes. Crear o actualizar
una [bitácora](../001-plantillas/XXX-bitacora.md) en `proyecto/004-bitacoras/` y
[tareas](../001-plantillas/XXX-tarea.md) en `proyecto/005-tareas/`.
Mantener una bitácora por solicitud; replanificar en ella conservando revisiones.
Una solicitud `cerrada` o `cancelada` se reabre mediante 006 antes de modificar su plan.

## Estados y controles

Solicitud según [002](002-registrar-solicitud.md), tarea según [004](004-actualizar-trabajo.md).
La bitácora tiene `propuesta`, `aceptada` o `cerrada` como estado del plan:
`propuesta → aceptada` por indicación humana o autorización explícita en el pedido;
`aceptada → propuesta` al cambiar materialmente el plan; cualquiera puede pasar a
`cerrada` al cerrar o cancelar la solicitud; al reabrir vuelve a `propuesta`.
Si el humano descarta una revisión propuesta, conservarla como descartada en el
historial, sin agregar un estado al encabezado. Si había una revisión aceptada,
restablecerla como vigente y dejar el plan `aceptada`; si no, mantener `propuesta`
y señalar que se necesita otra propuesta. Descartar un plan no cancela la solicitud.
Actualizar en la bitácora la referencia a la revisión vigente o propuesta actual;
la revisión con el número más alto no se presume vigente si fue descartada.
Su encabezado usa `flujo: 003`, que identifica su origen, no impide usar otros flujos.

## Pasos

1. Comprobar que hay objetivo y restricciones suficientes. Si falta información esencial,
   dejar la solicitud `por-aclarar`. Si se puede obtener mediante una acción concreta,
   incluirla como tarea y condicionar las tareas posteriores a su resultado.
   Si aún no tiene plan y está `pendiente` o `por-aclarar`, completar la revisión de
   002 y pasar a `lista-para-planificar` antes de crear el plan; no saltar esa transición.
2. Buscar bitácora y tareas existentes antes de crear. En replanificación, conservar IDs,
   avances, historial, criterios y evidencias de revisiones anteriores; registrar motivo
   y nueva revisión del plan. Cada tarea indica la revisión que la define o modifica;
   una tarea sin cambios conserva su revisión aplicable. Antes de modificar la definición
   de una tarea, conservar en su historial los valores anteriores de acción, criterio,
   responsable, dependencias y fechas que cambien, además de la revisión anterior.
3. Desglosar por resultados verificables. Cada tarea especifica `clase` (`accion`, `compra`,
   `externo`, `aprobacion`), responsable, dependencias, criterio de término, insumos,
   fecha objetivo y condición de seguimiento cuando proceda.
   Un plan completo tiene al menos una tarea y cubre todo el resultado solicitado.
   Si solo falta comprobar un trabajo ya realizado, esa comprobación puede ser la tarea;
   no inventar una ejecución previa para llenar el plan.
4. Separar definición de especificaciones, autorización, compra, recepción y verificación
   si son pasos distintos. En encargos externos, incluir preparación del pedido,
   envío por el humano, seguimiento y recepción del entregable cuando corresponda.
5. Enlazar dependencias con tareas concretas. Comprobar que existen, que no hay ciclos
   y que un paso cancelado no se interpreta como requisito cumplido. Marcar como
   `bloqueada` la tarea pendiente de un prerrequisito no cumplido, indicando cuál.
6. Ordenar acciones y paralelismos según dependencias, impacto, capacidad y tiempos
   conocidos. Las estimaciones se etiquetan como tales. Comparar compromisos de otras
   solicitudes con 005 cuando compitan por recursos o fechas.
7. Registrar en la bitácora criterios de aceptación, enlaces a tareas y decisiones del
   plan. Enlazar bitácora y tareas con su solicitud en ambos sentidos. Dejar plan
   `propuesta` y solicitud `planificada` si es la primera planificación o si viene de
   `lista-para-planificar` tras una reapertura. Registrar esa transición antes de
   recalcular el resumen operativo, para respetar la tabla 002. En revisión,
   recalcular la situación real de la solicitud según 004 y señalar que el plan revisado
   está pendiente de aceptación. Si venía de `por-aclarar`, resolver primero las preguntas
   esenciales; no conservar ese estado cuando ya desapareció la causa.
8. Presentar el plan, las acciones ejecutables, compras o encargos previstos y dudas.
   Antes de presentarlo como completo o registrar su aceptación, comprobar cobertura
   del resultado, tareas enlazadas, responsables pendientes explícitos y dependencias
   existentes sin ciclos. Si se interrumpió su construcción, completar esa revisión
   antes de habilitar acciones nuevas.
   Registrar aceptación si el humano ya la dio. Aceptar el plan no ejecuta tareas,
   no aprueba gastos ni confirma compromisos de terceros.
   Después de registrar aceptación, aplicar el resumen operativo de 004 para alinear
   el estado de la solicitud, sin marcar tareas iniciadas.

## Excepciones y retoma

- Si se propone retirar una tarea, documentarlo en la revisión sin marcarla cancelada
  por iniciativa del agente. Cancelarla con motivo al aceptar el humano esa retirada,
  expresamente o al aceptar el plan que la identifica; revisar antes compromisos vigentes
  y dependientes según 006. Una propuesta no elimina una obligación ya adquirida.
- Si cambia un compromiso, pedir la decisión pertinente; no ajustar fechas silenciosamente.
- Si el plan se interrumpe, el punto de retoma indica tareas ya creadas y enlaces faltantes.
  Reconciliar antes de crear nuevos registros.
- Si la revisión se interrumpe o queda sin aceptar, identificar los cambios propuestos
  y las definiciones anteriores conservadas; no presentar las propuestas como hechos.
- Al descartar una revisión, restaurar la definición vigente de las tareas modificadas
  desde su historial. Conservar los avances reales informados entretanto y revisarlos
  contra el criterio vigente. Las tareas nuevas exclusivas de la propuesta descartada
  se cancelan con el motivo indicado por el humano, salvo obligaciones que deban
  mantenerse según 006. Si esas obligaciones impiden volver al plan anterior, mantener
  `propuesta` y replantear; no declarar vigente un plan que ya no cubre el trabajo real.
- Una revisión propuesta no borra una aceptación anterior: conservar qué revisión fue
  aceptada. No recomendar ejecutar tareas nuevas o modificadas hasta aceptar esa revisión;
  las tareas sin cambios de la revisión ya aceptada pueden continuar si siguen habilitadas.
  Los avances reales informados se registran aunque la revisión siga pendiente.

## Salida

Solicitud con plan enlazado y tareas individuales coherentes. El seguimiento usa
[004](004-actualizar-trabajo.md); el orden global usa [005](005-revisar-prioridades.md).
