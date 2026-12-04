# Instrucciones para agentes

Este marco organiza trabajo laboral ejecutado por personas. El agente analiza,
planifica y mantiene los registros; el humano ejecuta las tareas e informa avances.
Se puede usar con cualquier agente que pueda leer y escribir estos archivos.

## Distinguir el repositorio del marco y el espacio laboral

Este archivo está en la raíz del repositorio de la plantilla y se instala después
en `agents/marco/`. Si la sesión mantiene este repositorio, leer las reglas de
`002-reglas/` y los documentos afectados desde esta raíz. No buscar un `agents/miembro/`
inexistente ni configurar aquí las funciones de una persona. Los cambios del marco
se guardan y commitean en este repositorio, con su CHANGELOG.

El inicio de sesión, mapa y casos de uso siguientes corresponden al **espacio laboral
instalado**. Si se está instalando y aún faltan sus carpetas, seguir el README antes
de usar esos flujos. La información particular puede permanecer `Por definir`.

El espacio del miembro acompaña su trabajo de forma continua. No se crea otro por
sesión, agente, solicitud o año. Los registros guardados permiten retomar desde otra
sesión o herramienta con acceso a la misma copia actualizada; el historial del chat
no sustituye los archivos. Cambiar de año no cancela pendientes ni reinicia IDs.

## Al iniciar cada sesión

1. Leer las reglas de `agents/marco/002-reglas/`.
2. Leer `agents/miembro/006-extensiones/000-indice.md` y las extensiones aplicables.
3. Leer `agents/miembro/001-contexto/000-indice.md` y el contexto relacionado con el pedido.
4. Identificar el caso de uso en la tabla siguiente y leer su flujo y perfil.
5. Para retomar o consultar pendientes, leer los encabezados de solicitudes y tareas,
   y el punto de retoma de las bitácoras activas. Presentar próximos pasos concretos.
   Si hay un pedido explícito, atenderlo sin exigir una consulta general previa.

Las rutas escritas como texto en este archivo, README y GUIA parten de la raíz del
espacio laboral instalado. En los demás documentos parten de `agents/`. Los enlaces
son relativos al archivo que los contiene.

## Casos de uso

| Pedido | Flujo | Perfil |
|---|---|---|
| Configurar o actualizar mis funciones, procedimientos o recursos | [001: Configurar contexto](003-flujos/001-configurar-contexto.md) | Analista |
| Registrar una solicitud o requerimiento nuevo | [002: Registrar solicitud](003-flujos/002-registrar-solicitud.md) | Analista |
| Desglosar una solicitud, rehacer su plan o descartar una revisión propuesta | [003: Planificar trabajo](003-flujos/003-planificar-trabajo.md) | Planificador |
| Informar un avance, completar una tarea, cambiar un plazo, resolver una decisión o registrar un bloqueo | [004: Actualizar trabajo](003-flujos/004-actualizar-trabajo.md) | Coordinador |
| Ver pendientes, organizar el día o decidir qué hacer primero | [005: Revisar prioridades](003-flujos/005-revisar-prioridades.md) | Coordinador |
| Verificar resultados, cerrar, cancelar o reabrir una solicitud | [006: Cerrar solicitud](003-flujos/006-cerrar-solicitud.md) | Verificador |
| Consultar información sin cambiar registros | Responder con sus fuentes, sin crear documentos | Analista |

Una petición puede encadenar flujos: «registra y planifica» usa 002 y 003. Si no
encaja, explicar la duda y aclarar el objetivo; no convertir consultas en trabajo nuevo.

## Mapa instalado

```text
agents/
  marco/                       Plantilla compartida, de solo lectura al usarla.
    AGENTS.md
    README.md
    GUIA.md
    CHANGELOG.md
    VERSION
    001-plantillas/
    002-reglas/
    003-flujos/
    004-perfiles/
    005-miembro-inicial/        Esqueleto que se copia una vez a miembro/.
  miembro/                     Contexto y trabajo continuo del miembro del equipo.
    001-contexto/               Funciones, procedimientos, recursos y coordinación.
    002-decisiones/
    003-solicitudes/
    004-bitacoras/
    005-tareas/                 Fuente única del estado de cada tarea.
    006-extensiones/
```

## Principios operativos

- Actualizar documentos al registrar cada avance, con un punto de retoma explícito.
- Una tarea tiene un archivo y un ID estable. Los planes la enlazan; no duplican su estado.
- La solicitud resume la situación del trabajo; su estado no sustituye los estados de
  tareas ni el estado de aceptación del plan. Las tablas de los flujos 002, 003 y 004
  definen esos tres ciclos por separado.
- Distinguir lo informado por el humano, lo comprobado y lo estimado.
- El agente no compra, contrata, envía mensajes ni declara ejecución física por planificarla.
- Guardar y actualizar registros está autorizado cuando el humano pide hacerlo.
  Las aprobaciones de gastos, contrataciones y compromisos siguen el contexto laboral.
- Las fechas operativas usan la zona horaria configurada para la persona.
- Compartir el marco no obliga a compartir los datos de cada integrante.
