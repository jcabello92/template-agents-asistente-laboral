---
tipo: flujo
id: 006
nombre: cerrar-solicitud
version: 1.0
---

# Verificar, cerrar, cancelar o reabrir una solicitud

## Propósito y disparador

Se usa cuando se pide verificar resultados o cerrar, cancelar o reabrir una solicitud.
Perfil: [verificador](../004-perfiles/004-verificador.md). El humano acepta el resultado
o decide cancelar; el agente revisa y conserva trazabilidad.

## Entradas y registros

Leer solicitud, bitácora si existe, tareas y evidencias. Usar los estados de
[002](002-registrar-solicitud.md), [003](003-planificar-trabajo.md) y
[004](004-actualizar-trabajo.md). Actualizar esos registros; registrar decisiones
relevantes en `proyecto/002-decisiones/` con su [plantilla](../001-plantillas/XXX-decision.md).

## Verificar y cerrar

Si la solicitud todavía no tiene plan, organizar primero un plan mínimo mediante 003.
Si el trabajo ya ocurrió, registrar sus hechos y evidencias con 004, sin inventar
aprobaciones ni fechas anteriores. Así puede llegar a `por-verificar` respetando 002.
Una solicitud ya cerrada no requiere otro cierre: informar el resultado registrado.
Una solicitud cancelada requiere reapertura antes de verificar un resultado nuevo.

1. Comparar el resultado con el objetivo de la solicitud y criterios del plan, no solo
   con el número de tareas completadas. Registrar evidencia y distinguir confirmación
   humana de comprobación documental.
2. Revisar tareas canceladas: confirmar que no impiden cumplir el alcance. Si falta
   trabajo, registrar la brecha; usar 003 para crear o revisar tareas y recalcular
   la situación real con 004. No dejar la solicitud `por-verificar` si ya se confirmó
   trabajo pendiente.
3. Con todas las tareas resueltas y resultado verificable, dejar solicitud `por-verificar`
   si todavía no estaba allí. Presentar resultado y evidencias al humano.
4. Si quien tiene atribución para aceptar el resultado según el contexto lo acepta,
   registrar persona, fuente y fecha y pasar la solicitud a `cerrada` y
   bitácora a `cerrada`. Un pedido explícito de cierre que acepta el resultado sirve
   como aceptación; no pedirla otra vez. Si faltan evidencias o criterios, explicar
   la brecha antes de declarar cumplimiento.
5. Actualizar el punto de retoma y resumen final. Conservar referencias y registros.

## Cancelar

Si ya está cancelada, informar el registro existente sin duplicar la cancelación.
Si está cerrada, conservar ese resultado; para cambiar su ciclo, reabrir primero por
indicación humana. No pasar directamente de `cerrada` a `cancelada` fuera de la tabla 002.

1. Registrar motivo indicado; si no lo aporta, indicar `No informado` sin inventarlo.
2. Revisar compromisos vigentes, compras, encargos y tareas antes de cancelar ninguna.
   Distinguir lo que se abandona de las obligaciones que deben seguir gestionándose.
   Conservar las tareas completadas y sus evidencias.
3. Cancelar con motivo solo las tareas que ya no se realizarán. Si hay obligaciones
   que aún deben gestionarse (por ejemplo una compra ya cursada),
   conservar sus tareas activas y la solicitud abierta hasta resolverlas, o trasladarlas
   con autorización a otra solicitud enlazada, preservando IDs e historial. No dejar
   tareas activas huérfanas bajo una solicitud cancelada.
   Una transferencia de tareas se realiza dentro del mismo espacio: actualizar sus
   enlaces a solicitud y plan, los listados de ambos destinos y las dependencias
   afectadas. Mantener en el origen referencias históricas y registrar la transferencia
   en ambos historiales. La solicitud receptora debe tener un plan que las incluya.
   Entre espacios independientes, conservar registros propios y referencias de la
   coordinación; no asumir que los IDs son únicos entre repositorios.
4. Con obligaciones resueltas o transferidas, marcar solicitud `cancelada` y bitácora
   `cerrada` si existe. La cancelación del registro no anula una orden de compra ni
   comunica cancelación a un tercero; indicar la gestión humana que se requiere.
5. Revisar dependientes de las tareas canceladas o transferidas en todo el espacio
   mediante 004. Una transferencia conserva el ID, pero se comprueba que la dependencia
   sigue siendo válida; una cancelación no la satisface. Registrar los efectos en las
   demás solicitudes sin cancelar su trabajo automáticamente.

Una solicitud sin plan también puede cancelarse: basta su historial, sin crear bitácora.
Si la cancelación no puede completarse por obligaciones activas, registrar la intención
y el siguiente paso, recalcular el estado con 004 y explicar por qué sigue abierta.

## Reabrir y retomar

Reabrir requiere pedido humano y motivo. Conservar evidencias y resultado previo;
marcar solicitud `lista-para-planificar` y plan `propuesta` si existe, registrar motivo
y pasar a 003. No reiniciar automáticamente las tareas completadas ni canceladas.
Si el objetivo cambió sustancialmente, proponer una nueva solicitud enlazada.

Si se interrumpe la verificación, registrar en la bitácora criterios revisados, brechas
y próximo paso. Solo un resultado ya comprobado y pendiente de aceptación permanece
`por-verificar`. Si se detectaron brechas o trabajo pendiente, conservar el estado
recalculado mediante 004; una interrupción no debe devolverlo a `por-verificar`.
