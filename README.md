# Golf Swing Coach — desde cero

## Publicar en GitHub Pages
1. Crea un repositorio público llamado `golf-swing-coach`.
2. Sube el CONTENIDO de esta carpeta a la raíz del repositorio (no la carpeta contenedora).
3. En Settings > Pages, selecciona Deploy from a branch, rama `main`, carpeta `/ (root)`.
4. Abre `https://TU-USUARIO.github.io/golf-swing-coach/`.
5. En Chrome Android, menú ⋮ > Instalar aplicación.

## Funciones de esta versión
- PWA instalable, con iconos.
- Carga de uno o varios vídeos.
- Selección manual del palo y ángulo de cámara.
- Detección corporal 2D mediante MediaPipe.
- Informe por vídeo.

## Limitaciones
No identifica automáticamente el palo, la bola, el impacto ni la trayectoria. No calcula biomecánica 3D fiable ni prescribe ángulos ideales personalizados. Los resultados son experimentales y orientativos. Los vídeos se procesan en el navegador; el modelo MediaPipe se descarga desde servicios externos. No incluyas claves secretas en GitHub Pages.
