# VTS · GitHub Observatory — Aplicación 104

PWA estática de lectura para observar los repositorios de `abermudezvila08-png`.

## Archivos
- `index.html`: panel, inventario base y consulta de README.
- `manifest.webmanifest`: configuración instalable.
- `sw.js`: caché de la carcasa para abrir la interfaz sin conexión.
- `icon-192.png` y `icon-512.png`: icono VTS en dos tamaños.

## Publicación dentro del repositorio VTS
Ruta prevista: `apps/104-github-observatory/`

Repositorio anfitrión: https://github.com/abermudezvila08-png/VerbumTechSolution

Una vez que los archivos estén en esa carpeta y GitHub Pages esté activo en el repositorio, la ruta web será:
`https://abermudezvila08-png.github.io/VerbumTechSolution/apps/104-github-observatory/`
Si el repositorio usa un dominio personalizado, la URL se deriva de ese dominio y de la misma ruta.

## Seguridad y alcance
- La aplicación consulta GitHub REST API desde el navegador.
- No crea, edita, borra, publica ni modifica repositorios.
- El token opcional solo se mantiene en memoria durante la sesión; usa exclusivamente permisos de lectura (`Metadata: read-only`, `Contents: read-only`).
- No introduzcas un token con permisos de escritura.
- La interfaz puede abrirse offline desde la caché; la sincronización GitHub requiere Internet.
- El explicador se limita al README y metadatos recibidos. No inspecciona el código fuente ni genera conclusiones no respaldadas.

## Nota sobre porcentajes
El 100% se reserva para una evidencia de publicación confirmada por GitHub Pages. Los demás porcentajes son indicadores operativos de documentación y actividad, no certificaciones de calidad.
