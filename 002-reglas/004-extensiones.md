---
tipo: regla
id: 004
nombre: extensiones
version: 1.0
---

# Extensiones del contexto laboral

El marco se modifica en su repositorio propio. Durante su uso en un espacio laboral,
los ajustes particulares van en `proyecto/006-extensiones/`.

- Registrar cada extensión en `000-indice.md` con enlace, motivo y elemento reemplazado.
- Usar ID `EXT-NNN` único en toda la carpeta, archivo `EXT-NNN-tema.md`, con campos
  `tipo`, `id`, `nombre`, `extension: agrega|reemplaza` y `reemplaza` si corresponde.
- Subcarpetas `001-plantillas`, `002-reglas`, `003-flujos`, `004-perfiles`; tipos nuevos
  desde `101-<tipo>`. La plantilla de extensión sirve para documentar el contenido.
- Una extensión declarada prevalece sobre el elemento que reemplaza, dentro del alcance
  autorizado por el humano. Si una contradicción no está declarada, aclararla.
- Si dos extensiones intentan reemplazar el mismo elemento sin una precedencia
  acordada, señalar el conflicto antes de aplicar la parte afectada. No elegir por
  número de archivo ni orden de lectura. Los enlaces al elemento base se interpretan
  conforme al reemplazo registrado en el índice.
- Las funciones y recursos normales son contexto, no extensiones: no necesitan cambiar reglas.
