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

1. Comparar el resultado con el objetivo de la solicitud y criterios del plan, no solo
   con el número de tareas completadas. Registrar evidencia y distinguir confirmación
   humana de comprobación documental.
2. Revisar tareas canceladas: confirmar que no impiden cumplir el alcance. Si falta
   trabajo, registrar la brecha y volver a `en-curso` o `planificada` según corresponda;
   usar 003 para crear o revisar tareas.
3. Con todas las tareas resueltas y resultado verificable, dejar solicitud `por-verificar`
   si todavía no estaba allí. Presentar resultado y evidencias al humano.
4. Si el humano acepta, registrar la aceptación y pasar la solicitud a `cerrada` y
   bitácora a `cerrada`. Un pedido explícito de cierre que acepta el resultado sirve
   como aceptación; no pedirla otra vez. Si faltan evidencias o criterios, explicar
   la brecha antes de declarar cumplimiento.
5. Actualizar el punto de retoma y resumen final. Conservar referencias y registros.

## Cancelar

1. Registrar motivo indicado; si no lo aporta, indicar `No informado` sin inventarlo.
2. Revisar compromisos vigentes, compras, encargos y tareas. Cancelar las pendientes
   propias de esta solicitud con motivo, conservando completadas y sus evidencias.
3. Si hay obligaciones que aún deben gestionarse (por ejemplo una compra ya cursada),
   conservar sus tareas activas y la solicitud abierta hasta resolverlas, o trasladarlas
   con autorización a otra solicitud enlazada, preservando IDs e historial. No dejar
   tareas activas huérfanas bajo una solicitud cancelada.
4. Con obligaciones resueltas o transferidas, marcar solicitud `cancelada` y bitácora
   `cerrada` si existe. La cancelación del registro no anula una orden de compra ni
   comunica cancelación a un tercero; indicar la gestión humana que se requiere.

Una solicitud sin plan también puede cancelarse: basta su historial, sin crear bitácora.

## Reabrir y retomar

Reabrir requiere pedido humano y motivo. Conservar evidencias y resultado previo;
marcar solicitud `lista-para-planificar` y plan `propuesta` si existe, registrar motivo
y pasar a 003. No reiniciar automáticamente las tareas completadas ni canceladas.
Si el objetivo cambió sustancialmente, proponer una nueva solicitud enlazada.

Si se interrumpe la verificación, registrar en la bitácora criterios revisados, brechas
y próximo paso. Sin aceptación, el resultado permanece `por-verificar`.
