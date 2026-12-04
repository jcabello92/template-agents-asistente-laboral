---
tipo: tarea
id: <NNN>
nombre: <tema>
estado: pendiente
clase: <accion|compra|externo|aprobacion>
---

# Tarea <NNN>: <Acción concreta>

<!-- Copiar a proyecto/005-tareas/NNN-tema.md. Estados y transiciones:
marco/003-flujos/004-actualizar-trabajo.md. El campo clase tiene un solo valor.
Este archivo es la fuente única del estado de la tarea. -->

## Origen y responsabilidad

- Solicitud: <enlace relativo obligatorio>
- Plan: <enlace relativo obligatorio>
- Revisión del plan aplicable: <número; conservar la anterior en historial si cambia>
- Responsable de ejecutar: <persona o Por definir>
- Responsable de seguimiento: <persona o Por definir>
- Participación de terceros: <proveedor, área o No aplica>

## Acción y criterio de término

- Acción: <qué debe hacer el responsable>
- Criterio de término: <resultado verificable>
- Dependencias: <enlaces a tareas concretas o Ninguna>
- Recursos o información necesarios: <detalle>
- Autorización requerida: <quién y enlace a la tarea de aprobación o No aplica>

## Compras o encargos externos

- Especificaciones y cantidades: <datos confirmados o Por definir>
- Disponibilidad confirmada: <fuente y fecha o Sin confirmar>
- Costo y fuente: <valor, moneda, fecha; estimado o cotizado; o Por definir>
- Entregable esperado: <qué debe recibirse o No aplica>
- Estado de autorización o compromiso: <referencia al hecho confirmado, Por definir o No aplica>

## Fechas y seguimiento

- Fecha objetivo: <YYYY-MM-DD o Por definir>
- Plazo comprometido: <YYYY-MM-DD o Sin compromiso>
- Zona horaria: <zona del contexto>
- Duración estimada y fuente: <estimación identificada o Por definir>
- Inicio y término reportados: <fechas reales si se conocen o Sin informar>
- Próximo seguimiento: <fecha o Por definir>
- Espera o bloqueo: <motivo, condición de salida y quién debe resolver o Ninguno>

## Avance y evidencia

- Último avance: <hecho confirmado o Sin avances>
- Evidencia: <enlace o confirmación del responsable o aceptante autorizado con fecha; o Pendiente>
- Tipo de evidencia: <reportado|comprobado|pendiente>
- Siguiente acción: <acción concreta>

## Historial

| Registro (ISO 8601) | Fecha del evento si se conoce | Cambio anterior → nuevo | Motivo, fuente y evidencia |
|---|---|---|---|
| <fecha real> | <fecha o Sin informar> | <cambio> | <fuente> |

<!-- Al replanificar, conservar los valores anteriores de la definición que cambien,
su revisión y el motivo. Marcar qué cambios son propuestas pendientes de aceptación.
Los hechos de ejecución y evidencias se conservan aunque cambie la definición. -->
