# ChisgueteTech · enlaces

Página de enlaces del canal [ChisgueteTech](https://www.youtube.com/@ChisgueteTech): vídeos, descargas y prompts.

Web: https://chisguetetech.github.io/

## Cómo añadir un vídeo o un recurso

Todo el contenido está en [`data.json`](data.json). `index.html` solo lo muestra.

- **Vídeo nuevo:** añade un bloque al principio de `"videos"` con `id`, `titulo`, `url`, `serie`, `fecha`, `miniatura` y `resumen`. Sube su miniatura a `img/<id>.jpg` (800 px de ancho). El primero de la lista sale destacado como «Nuevo vídeo».
- **Clásico:** añade `"clasico": true` y `"vistas"`.
- **Recurso:** añádelo en `"recursos"` con `"video": "<id del vídeo>"`. Puede ser:
  - `"tipo": "enlace"`: `url`, `boton` y, si hace falta, `url2`, `boton2` y `pasos`.
  - `"tipo": "prompt"`: `texto`. Lo que va [entre corchetes] sale resaltado.
  - `"tipo": "codigo"`: `texto` y `botonCopiar`.

Los cambios se publican solos en un minuto o dos.
