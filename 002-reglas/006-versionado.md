---
tipo: regla
id: 006
nombre: versionado
version: 1.0
---

# Commits y versionado

## Propósito y alcance

Aplicar el mismo criterio de commits y publicaciones que el marco de desarrollo,
también cuando los archivos son documentación. Estas reglas aplican al repositorio
de la plantilla y a los repositorios de los espacios laborales que la usan.

- El marco y cada espacio laboral tienen repositorios independientes y remotos propios.
- Los cambios del marco se commitean en su repositorio; contexto, solicitudes, tareas,
  bitácoras y extensiones particulares, en el del espacio laboral.
- No cambiar `desarrollo/` ni reutilizar su configuración o remoto desde este marco.
- Antes de commitear, revisar los cambios y preservar los ajenos. No incluir credenciales,
  claves ni archivos con secretos. No resetear ni borrar trabajo de otros.

## Formato de commits

- Usar Conventional Commits: `tipo(alcance): descripción`. El alcance es opcional.
- Escribir en español, en imperativo, sin punto final y con título de hasta 72 caracteres.
- Un cambio lógico por commit. Cuando corresponda, agregar un cuerpo separado por una
  línea en blanco que explique el motivo, con líneas de hasta 72 caracteres.
- Si corresponde a una bitácora, agregar al final `Bitácora: <YYYYMMDD-HHmmss-tema>`,
  usando el nombre real del archivo sin `.md`.
- Marcar incompatibilidades con `!` después del tipo o alcance y explicar en el cuerpo
  `BREAKING CHANGE: <qué cambia y cómo migrar>`.

| Tipo | Uso |
|---|---|
| `feat` | Agregar capacidad al marco: regla, flujo, perfil o plantilla |
| `fix` | Corregir comportamiento o instrucciones incorrectos del marco |
| `docs` | Aclarar documentación sin cambiar el funcionamiento; registrar trabajo laboral |
| `refactor` | Reorganizar sin cambiar el comportamiento |
| `test` | Agregar o corregir verificaciones |
| `perf` | Mejorar rendimiento si se incorpora alguna herramienta |
| `build` | Cambiar dependencias o preparación de herramientas |
| `ci` | Cambiar automatizaciones de integración o publicación |
| `chore` | Mantenimiento, instalación y publicación de versiones |

En el marco, los alcances habituales son `regla`, `flujo`, `perfil`, `plantilla`,
`proyecto-inicial`, `readme`, `guia` y `changelog`. La creación inicial puede usar `marco`.

## Registro del trabajo laboral

Los avances del espacio laboral son documentación, aunque describan una acción física.
Usar `docs(contexto)`, `docs(solicitud)`, `docs(tarea)`, `docs(bitacora)`,
`docs(decision)` o `docs(extension)`. La instalación del marco y los cambios de versión
o URL de su submódulo usan `chore(marco)`.

- Guardar y commitear al menos cada cambio de estado de solicitud, tarea o bitácora.
  Agrupar en un mismo commit los registros relacionados por el mismo evento, para
  conservar su coherencia. El alcance corresponde al documento principal del cambio.
- En otros cambios, commitear cada paso lógico terminado. No hace falta pedir permiso
  adicional para los commits locales necesarios del trabajo autorizado.
- Si no se puede commitear por falta de identidad Git, conflictos o indisponibilidad,
  conservar los archivos y señalar qué queda pendiente. No inventar nombre o correo.
- El estado laboral se registra en la rama principal del espacio para que otra sesión
  encuentre los pendientes. No se exige una rama o PR por cada avance operativo.

Ejemplos: `feat(flujo): agrega revisión de prioridades`,
`fix(flujo): conserva obligaciones al cancelar una solicitud` y
`docs(tarea): registra recepción de materiales`.

## Versiones

Un commit o un push no cambia la versión. La versión cambia cuando el humano decide
publicar. `VERSION` usa `MAYOR.MENOR.PARCHE`; el incremento lo determina el commit de
mayor impacto desde la publicación anterior:

| Cambios incluidos | Incremento |
|---|---|
| Al menos uno con `!` o `BREAKING CHANGE` | MAYOR |
| Al menos un `feat`, sin incompatibilidades | MENOR |
| Solo otros tipos | PARCHE |

Mantener los cambios posteriores a la última publicación en una sección `Sin publicar`
del CHANGELOG. Los cambios incompatibles incluyen instrucciones de migración.
La primera versión del marco es `0.1.0`. Para versiones posteriores, aplicar la tabla
sobre los commits incluidos desde el último tag publicado.

El espacio laboral normalmente no publica versiones. Si lo hace, usa el mismo criterio;
sus avances ordinarios `docs` y mantenimientos `chore` incrementan solo PARCHE.

## Publicar una versión

Cuando el humano decide publicar:

1. Determinar el número por el mayor impacto desde la versión anterior, o confirmar
   la versión inicial si no hay publicaciones previas.
2. Actualizar VERSION y CHANGELOG, convirtiendo `Sin publicar` en la sección de esa
   versión, con notas de actualización. Crear el commit `chore: publica la versión X.Y.Z`.
3. Crear un tag anotado sobre ese commit:

   ```text
   git tag -a vX.Y.Z -m "Versión X.Y.Z: <resumen>"
   ```

4. Con autorización humana, subir el commit y su tag con `git push --follow-tags`,
   comprobando el remoto y la rama de destino. En el primer push, establecer el upstream
   correspondiente. Un push ordinario de avances no equivale a publicar una versión.

No hacer push ni subir tags sin autorización humana. Si el pedido ya autoriza publicar
o subir esos cambios, no pedir la misma autorización otra vez. Configurar un remoto
requiere la URL indicada por el humano; no deducirla del otro marco.
Los tags publicados no se mueven ni se borran: una corrección produce otra versión.

## Excepciones

Si un repositorio existente tiene otra convención, respetarla e informar al humano
para acordar su adopción o migración. Los commits automáticos de herramientas, como
los merges, pueden conservar su mensaje predeterminado.
