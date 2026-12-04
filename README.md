# Marco de asistencia laboral con agentes de IA

Plantilla independiente de `desarrollo/` para recibir solicitudes, convertirlas en
tareas y acompañar su ejecución por personas. Los flujos representan casos de uso:
configurar el contexto, registrar solicitudes, planificar, actualizar trabajo,
revisar prioridades y cerrar solicitudes.

## Estructura

Se conserva la organización de la plantilla de desarrollo: `AGENTS.md`, `README.md`,
`GUIA.md`, `CHANGELOG.md`, `VERSION`, `001-plantillas/`, `002-reglas/`,
`003-flujos/`, `004-perfiles/` y `005-proyecto-inicial/`.

Este repositorio contiene el **marco común**. El contexto y los pendientes reales
se guardan en otro repositorio: el **espacio laboral** de una persona o equipo.
`005-proyecto-inicial/` contiene únicamente el esqueleto para instalarlo.

## Repositorio independiente

Esta carpeta es un repositorio Git propio. El remoto está pendiente de definición;
no se reutiliza el remoto de desarrollo. Una vez definida su URL, se puede asociar
con `git remote add origin <URL>` desde la raíz de este marco. Publicar requiere
que el humano lo solicite. No hay una URL oficial ni una versión publicada todavía.

## Commits y publicaciones

Se aplica el mismo criterio que en el marco de desarrollo, detallado en la
[regla de commits y versionado](002-reglas/006-versionado.md): Conventional Commits
en español, historial por cambio lógico, versionado `MAYOR.MENOR.PARCHE`, CHANGELOG
y tags anotados `vX.Y.Z`. La documentación también se versiona: una capacidad nueva
del marco usa `feat`; un avance particular del espacio laboral usa `docs`.

Los commits locales forman parte del trabajo autorizado. Un push no incrementa la
versión: las versiones se preparan cuando el humano decide publicarlas. Subir commits
o tags requiere su autorización, que puede estar incluida en el pedido original.

## Instalación en un espacio laboral

1. Crear o elegir una carpeta independiente para los datos de la persona o equipo.
2. Si no tiene repositorio Git, inicializarlo cuando el humano pida la instalación.
3. Incorporar este marco en `agents/marco/`: mediante un submódulo cuando tenga
   remoto, o mediante una copia local mientras se valida la primera versión.
4. Copiar `agents/marco/005-proyecto-inicial/` a `agents/proyecto/`, solo si esta
   última no existe. Nunca sobrescribir datos propios durante una actualización.
5. Crear `AGENTS.md` en la raíz del espacio con el texto:

   > Lee y sigue `agents/marco/AGENTS.md` antes de trabajar en este espacio laboral.

   Agregar la misma instrucción a los archivos de entrada que use cada herramienta,
   por ejemplo `CLAUDE.md` o `GEMINI.md`. Si ya existen, conservar sus instrucciones
   y resolver contradicciones antes de modificar sus reglas.
6. Abrir la sesión en la raíz del espacio y pedir: «Configura mi contexto laboral».
   El flujo 001 recopila funciones y límites; no inventa los datos faltantes.

Para actualizar una instalación, revisar las notas del CHANGELOG, actualizar solo
`agents/marco/` y aplicar las migraciones indicadas. Si se instaló por copia, reemplazar
solo esa copia del marco. Con submódulo, fijar una revisión o tag concreto.

## Uso individual y de equipo

Cada persona puede mantener su propio espacio con el mismo marco. Un espacio compartido
requiere responsables identificados y un único registro por solicitud y tarea. Antes de
editar, releer la versión actual; no sobrescribir cambios de otro integrante. Git
permite revisar el historial, pero no resuelve por sí solo las ediciones simultáneas.

El agente necesita acceso a los archivos y actualizaciones del humano para conocer el
avance. Este marco no incorpora alertas automáticas, calendario ni acceso a proveedores.
Puede registrar seguimientos y preparar borradores; las integraciones se añaden después.

Ver [guía de uso](GUIA.md) e [instrucciones para agentes](AGENTS.md).
