---
tipo: regla
id: 002
nombre: identificadores-y-fuentes
version: 1.0
---

# Identificadores y fuentes de verdad

- Carpetas numeradas y archivos `<NNN>-<tema>.md`, minúsculas, sin tildes ni espacios.
  El ID coincide con el prefijo y `nombre` con el tema. Excepciones: archivos de entrada,
  VERSION, archivos de configuración e índices `000-indice.md`. Las plantillas usan
  `XXX-<tipo>.md`; las extensiones usan `EXT-NNN-<tema>.md`, según la regla 004.
- El correlativo es independiente por carpeta. Usar el mayor ID más uno; no reutilizar
  ni renombrar registros existentes. En trabajo compartido, releer antes de crear y
  resolver una colisión de ID antes de guardar.
- Una migración de estructura expresamente autorizada puede cambiar carpetas, con
  referencias actualizadas y notas de migración en una versión incompatible. Debe
  conservar los IDs de los registros y su historial; no renombrar por una preferencia
  de una sesión ni alterar el contenido de versiones ya publicadas.
- Bitácoras: `<YYYYMMDD-HHmmss>-<tema>.md`, timestamp UTC real y único; si ya existe,
  obtener otro timestamp. Comprobar el prefijo en todas las bitácoras, aunque el tema
  sea distinto, para no repetir IDs. Su ID coincide con ese timestamp.
- Solicitud: fuente de objetivo, alcance, prioridad acordada y plazo comprometido.
- Tarea: fuente única de estado, responsable, dependencias, fechas y avance de esa tarea.
  Su plazo corresponde a esa acción; no reemplaza el compromiso global de la solicitud.
- Bitácora: fuente del plan, sus revisiones, decisiones de planificación y punto de retoma.
  Enlaza tareas; no mantiene otra lista de estados que pueda quedar desactualizada.
- Las decisiones con documento propio tienen allí su resolución e historial; la bitácora
  las enlaza, sin mantener otra resolución editable que pueda contradecirlas.
- Un ID de tarea se referencia como `tarea-003` y el de solicitud como `solicitud-001`,
  acompañado de un enlace al documento cuando se guarda en otro archivo.
- Al cambiar registros relacionados, releerlos primero y actualizar sus enlaces y
  resúmenes afectados. Si se interrumpe una actualización, dejar anotada la reconciliación
  pendiente y completarla al retomar; no asumir que los archivos cambian atómicamente.
- En documentos internos las rutas textuales parten de `agents/`; los links son relativos
  al archivo. Las rutas del AGENTS, README y GUIA parten de la raíz del espacio instalado.
- El esqueleto `005-miembro-inicial/` se redacta para su ubicación instalada en
  `miembro/`. Sus enlaces a `marco/` se validan con esa estructura, aunque no resuelvan
  directamente dentro del repositorio de la plantilla.
