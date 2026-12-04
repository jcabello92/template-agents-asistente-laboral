---
tipo: regla
id: 002
nombre: identificadores-y-fuentes
version: 1.0
---

# Identificadores y fuentes de verdad

- Carpetas numeradas y archivos `<NNN>-<tema>.md`, minúsculas, sin tildes ni espacios.
  El ID coincide con el prefijo y `nombre` con el tema. Excepciones: archivos de entrada,
  VERSION, archivos de configuración e índices `000-indice.md`.
- El correlativo es independiente por carpeta. Usar el mayor ID más uno; no reutilizar
  ni renombrar registros existentes. En trabajo compartido, releer antes de crear y
  resolver una colisión de ID antes de guardar.
- Bitácoras: `<YYYYMMDD-HHmmss>-<tema>.md`, timestamp UTC real y único; si ya existe,
  obtener otro timestamp. Su ID coincide con ese timestamp.
- Solicitud: fuente de objetivo, alcance, prioridad acordada y plazo comprometido.
- Tarea: fuente única de estado, responsable, dependencias, fechas y avance de esa tarea.
- Bitácora: fuente del plan, sus revisiones, decisiones de planificación y punto de retoma.
  Enlaza tareas; no mantiene otra lista de estados que pueda quedar desactualizada.
- Un ID de tarea se referencia como `tarea-003` y el de solicitud como `solicitud-001`,
  acompañado de un enlace al documento cuando se guarda en otro archivo.
- Al cambiar registros relacionados, releerlos primero y actualizar sus enlaces y
  resúmenes afectados. Si se interrumpe una actualización, dejar anotada la reconciliación
  pendiente y completarla al retomar; no asumir que los archivos cambian atómicamente.
- En documentos internos las rutas textuales parten de `agents/`; los links son relativos
  al archivo. Las rutas del AGENTS, README y GUIA parten de la raíz del espacio instalado.
