# Historial de cambios

## Sin publicar

Sin cambios pendientes.

## 1.0.0

- Renombrado el esqueleto `005-proyecto-inicial/` a `005-miembro-inicial/` y la ruta
  instalada `agents/proyecto/` a `agents/miembro/` en las instrucciones activas.
- Aclarada la continuidad del trabajo del miembro entre sesiones, agentes y años.
- Agenda y dashboard registrados como propuestas futuras, sin implementación.

BREAKING CHANGE: las instalaciones que adopten esta versión deben migrar sus datos
de `agents/proyecto/` a `agents/miembro/` y actualizar las referencias activas. Seguir
la sección «Migración desde 0.1.x» del README; conservar datos, IDs, estados e historial.
No copiar el esqueleto sobre un espacio existente ni modificar tags anteriores.

## 0.1.3

- Aclarado el descarte de revisiones propuestas y la recuperación del plan vigente,
  preservando ejecución informada y obligaciones adquiridas.
- Corregidas las guardas de cancelación de tareas y de aceptación de planes incompletos.
- Corregido el estado de retoma tras detectar brechas durante la verificación.
- Aclarada la resolución de reemplazos contradictorios entre extensiones.

Al actualizar: no se modifican campos personales ni estados válidos. Conservar las
revisiones y definiciones anteriores para poder recuperar un plan aceptado cuando
se descarte su revisión. No se requiere renombrar ni recrear registros.

## 0.1.2

- Corregida la secuencia de estados al replanificar solicitudes reabiertas y la
  verificación de planes vacíos o incompletos.
- Aclarada la diferencia entre proponer retirar una tarea y cancelar trabajo autorizado,
  conservando definiciones anteriores y obligaciones vigentes.
- Alineadas las fuentes de confirmación de cumplimiento y aceptación del cierre.
- Aclarada la revisión de dependencias entre solicitudes y la fuente de las decisiones.
- Instalación repetida y recuperación de submódulos documentadas sin sobrescribir datos.

Al actualizar: no se modifican campos personales ni se renombra ningún registro.
Al replanificar, conservar en el historial la definición anterior de las tareas que
cambien; revisar dependientes de otras solicitudes si se cancela o reabre un requisito.

## 0.1.1

- Corregidas las excepciones de nombres para plantillas y extensiones y la interpretación
  de rutas entre el repositorio del marco y un espacio instalado.
- Alineados estados de solicitudes, tareas y aceptación de revisiones del plan;
  las actualizaciones previas al plan no requieren crear registros ficticios.
- Aclaradas la conservación de revisiones y evidencias, la gestión de decisiones,
  y la cancelación o transferencia de tareas con obligaciones vigentes.
- Aclarado el uso de zona horaria y seguimiento pendiente, sin asumir datos personales.
- Contexto particular opcional durante la instalación y conservado `Por definir`.

Al actualizar: conservar los datos de `proyecto/`. En tareas existentes, indicar la
revisión aplicable cuando se revise su plan; conservar aceptaciones y evidencias previas.
Las columnas de condición del contexto se pueden completar al revisar cada documento.
No cambian los nombres, IDs ni estados válidos de los registros; se aclaran transiciones.

## 0.1.0

- Marco de asistencia laboral independiente del marco de desarrollo.
- Flujos por caso de uso y contexto laboral configurable.
- Tareas con responsables, dependencias, compras, terceros y seguimiento.
- Registro de avances y verificación basada en evidencia.
- Commits y publicaciones con el mismo criterio del marco de desarrollo:
  Conventional Commits, incrementos por impacto, CHANGELOG y tags anotados.

Al instalar: configurar el contexto mediante el flujo 001. Primera versión del marco;
no requiere migración desde una versión anterior.
