# Marco de asistencia laboral con agentes de IA

Plantilla independiente de `desarrollo/` para recibir solicitudes, convertirlas en
tareas y acompañar su ejecución por personas. Los flujos representan casos de uso:
configurar el contexto, registrar solicitudes, planificar, actualizar trabajo,
revisar prioridades y cerrar solicitudes.

## Estructura

Se conserva la organización de la plantilla de desarrollo: `AGENTS.md`, `README.md`,
`GUIA.md`, `CHANGELOG.md`, `VERSION`, `001-plantillas/`, `002-reglas/`,
`003-flujos/`, `004-perfiles/` y `005-miembro-inicial/`.

Este repositorio contiene el **marco común**. El contexto y los pendientes reales
se guardan en otro repositorio: el **espacio laboral del miembro del equipo**.
`005-miembro-inicial/` contiene únicamente el esqueleto para instalarlo.
Se copia una sola vez a `agents/miembro/`: allí se conservarán sus funciones, solicitudes,
planes, tareas, decisiones y extensiones particulares. La plantilla no incluye datos
personales completados.

El espacio acompaña el trabajo durante todo el año y puede continuar en los siguientes.
No representa un proyecto con fecha de término. Abrir una sesión o cambiar de agente
no crea otro espacio ni reinicia los pendientes.

## Repositorio independiente

Esta carpeta es un repositorio Git propio, independiente del marco de desarrollo.
El repositorio oficial es
[template-agents-asistente-laboral](https://github.com/jcabello92/template-agents-asistente-laboral).
La versión vigente es `0.1.3`, identificada por el tag anotado `v0.1.3`.
La versión inicial fue `0.1.0`.
Las versiones posteriores se publican por indicación del humano siguiendo la regla
de commits y versionado.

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
3. Incorporar este marco como submódulo en `agents/marco/` y fijar una versión publicada.
   Antes, comprobar que esa ruta no existe. Si ya contiene el marco, revisar su estado
   y seguir la actualización en vez de repetir la instalación. Si contiene otros datos,
   aclarar su destino sin borrarlos ni sobrescribirlos. Para una instalación nueva,
   ejecutar desde la raíz del espacio laboral:

   ```bash
   git submodule add https://github.com/jcabello92/template-agents-asistente-laboral.git agents/marco
   git -C agents/marco checkout v0.1.3
   ```

   También se puede usar una copia local del marco para evaluarlo, conservando la
   separación entre marco compartido y datos particulares.
4. Copiar `agents/marco/005-miembro-inicial/` a `agents/miembro/`, solo si esta
   última no existe. Nunca sobrescribir datos propios durante una actualización.
5. Crear `AGENTS.md` en la raíz del espacio con el texto:

   > Lee y sigue `agents/marco/AGENTS.md` antes de trabajar en este espacio laboral.

   Agregar la misma instrucción a los archivos de entrada que use cada herramienta,
   por ejemplo `CLAUDE.md` o `GEMINI.md`. Si ya existen, conservar sus instrucciones
   y resolver contradicciones antes de modificar sus reglas.
6. Abrir la sesión en la raíz del espacio y pedir: «Configura mi contexto laboral».
   El flujo 001 recopila funciones y límites; no inventa los datos faltantes. También
   se puede dejar el contexto `Por definir` y completarlo después. Instalar el marco
   no exige ingresar datos particulares.
7. Revisar y commitear la instalación en el repositorio del espacio como
   `chore(marco): instala el marco v0.1.3`. Incluir `.gitmodules`, el puntero del
   submódulo, el esqueleto copiado y los archivos de entrada que se hayan creado.
   No hacer push salvo que esté autorizado en el pedido.

Para actualizar una instalación, revisar las notas del CHANGELOG, actualizar solo
`agents/marco/` y aplicar las migraciones indicadas. Si se instaló por copia, reemplazar
solo esa copia del marco. Con submódulo, fijar una revisión o tag concreto.
Los cambios posteriores a la versión publicada quedan en `Sin publicar` hasta la
siguiente publicación; VERSION continúa indicando la última versión publicada.

Los enlaces del esqueleto `005-miembro-inicial/` están preparados para su ubicación
en `agents/miembro/`. Sus referencias al marco se resuelven en el espacio instalado.

Si se clona un espacio laboral existente, usar `git clone --recurse-submodules <URL>`
o, dentro del clon, `git submodule update --init --recursive` antes de abrir la sesión
del agente. Esto recupera el marco en la revisión fijada por ese espacio; no copia ni
sobrescribe de nuevo `agents/miembro/`.

## Uso individual y de equipo

Cada persona puede mantener su propio espacio con el mismo marco. Un espacio compartido
requiere responsables identificados y un único registro por solicitud y tarea. Antes de
editar, releer la versión actual; no sobrescribir cambios de otro integrante. Git
permite revisar el historial, pero no resuelve por sí solo las ediciones simultáneas.

Para continuar desde otra máquina o agente, usar el mismo repositorio del miembro y
su estado actualizado. Antes de retomar, comprobar la rama y los cambios locales, y
sincronizar con el remoto cuando haya acceso y corresponda, sin sobrescribir avances
sin commitear. Una copia antigua no se considera automáticamente el estado vigente.
Al terminar cada avance, guardar los registros según las reglas de documentación y
versionado. La sincronización entre máquinas requiere subir los commits autorizados.

## Migración desde 0.1.x

La versión 1.0.0 cambia las rutas públicas del espacio del miembro:

| Antes | Ahora |
|---|---|
| `agents/marco/005-proyecto-inicial/` | `agents/marco/005-miembro-inicial/` |
| `agents/proyecto/` | `agents/miembro/` |

En instalaciones existentes, revisar primero sus cambios locales y conservarlos.
Al adoptar esta versión, renombrar `agents/proyecto/` a `agents/miembro/` en el
repositorio del miembro, solo si existe el origen y no existe el destino. Si existen
ambas carpetas, revisar su contenido antes de decidir cómo reconciliarlas; no fusionar
ni sobrescribir automáticamente. No volver a copiar el esqueleto sobre datos existentes.

Revisar referencias activas a las rutas anteriores en documentos, archivos de entrada,
extensiones y configuraciones propias. Los enlaces relativos entre subcarpetas del
miembro conservan su estructura. Mantener las referencias históricas con su contexto;
no reescribir commits ni tags publicados. Registrar la migración y la actualización del
submódulo con `chore(marco)` en el repositorio del miembro. Los IDs y estados no cambian.

En una instalación nueva, usar directamente `agents/miembro/`. El `.gitignore` de este
repositorio protege datos particulares que se hayan colocado aquí por error; no se
copia como política del repositorio del miembro, donde esos registros se versionan.

## Evolución propuesta

La gestión de agenda y una vista visual o dashboard son posibilidades futuras. No están
implementadas ni se exige configurarlas para usar el marco actual. Una vista futura
debería leer los registros del miembro y conservar una fuente de verdad por dato,
evitando mantener otra lista de estados independiente. Sus funciones e integraciones
se definirán cuando se solicite implementarlas.

El agente necesita acceso a los archivos y actualizaciones del humano para conocer el
avance. Este marco no incorpora alertas automáticas, calendario ni acceso a proveedores.
Puede registrar seguimientos y preparar borradores; las integraciones se añaden después.

Ver [guía de uso](GUIA.md) e [instrucciones para agentes](AGENTS.md).
