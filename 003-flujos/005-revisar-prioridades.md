---
tipo: flujo
id: 005
nombre: revisar-prioridades
version: 1.0
---

# Revisar pendientes y prioridades

## Propósito y disparador

Se usa al pedir pendientes, organizar una jornada o comparar trabajos. Perfil:
[coordinador](../004-perfiles/003-coordinador.md). Por defecto es una consulta:
no cambia estados, fechas ni prioridades acordadas.

## Entradas

Leer contexto de capacidad y horarios, solicitudes abiertas y sus tareas, planes y
puntos de retoma. Incluir solicitudes pendientes o por aclarar aunque no tengan tareas.
Los estados válidos se definen en 002 y 004.

## Pasos

1. Obtener fecha actual y consultar la zona horaria del contexto. Si sigue `Por definir`,
   se pueden listar pendientes, pero preguntar antes de clasificarlos como «hoy» o
   vencidos según fecha local. Confirmar disponibilidad solo si hace falta para
   armar un plan horario; sin ella, proponer un orden sin inventar capacidad.
2. Identificar vencidos, próximos compromisos, acciones ejecutables, esperas, bloqueos,
   seguimientos vencidos o sin fecha, planes pendientes de aceptar y solicitudes sin plan.
3. Revisar dependencias y condiciones del contexto antes de recomendar ejecución.
   En planes propuestos, recomendar revisar las tareas nuevas o modificadas antes de
   ejecutarlas; las tareas sin cambios de una revisión aceptada pueden continuar.
4. Comparar impacto y urgencia entre todas las solicitudes, incluyendo compras y encargos
   que convenga iniciar temprano por sus tiempos conocidos. Explicar conflictos y
   proponer al humano la decisión cuando dos compromisos no se puedan cumplir.
5. Presentar una lista breve ordenada con ID, acción, motivo y condición necesaria.
   Separar acciones de hoy, seguimientos y decisiones pendientes. Indicar cuándo la
   información está desactualizada o falta confirmación de un tercero.
6. Si el humano pide guardar cambios concretos, aplicar 004 para estados, fechas o
   prioridad acordada, o 003 para revisión del plan; dejar historial de la decisión.

## Salida, excepciones y retoma

Entregar recomendaciones trazables a los registros. Si no hay pendientes, decirlo.
No crear bitácoras de consultas ni afirmar que se programaron notificaciones.
Una próxima consulta vuelve a leer los registros; un orden previo no reemplaza el
estado actual. Si falta contexto, declarar la condición que limita la recomendación.
