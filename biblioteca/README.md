# PIXEL Library

Biblioteca web interactiva para explorar los Custom Commands de PIXELITO BLOX.

## Contenido
- `index.html`: web estática, adaptable a móviles, con búsqueda, filtros, fichas, guía de instalación y copia de ejemplos.
- Los estados distinguen comandos en desarrollo de ideas sin código. No se presenta ningún CC como probado si todavía no se ha validado en YAGPDB.

## Publicar con GitHub Pages
1. Abre **Settings → Pages** en el repositorio `contactopixelblox-ctrl/Pixel`.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)` como origen, si esa configuración no interfiere con la publicación actual.
4. Guarda y espera a que GitHub Pages publique el sitio.
5. La ruta prevista será `https://contactopixelblox-ctrl.github.io/Pixel/biblioteca/` si Pages está configurado para publicar desde la raíz de `main`.

Si el repositorio ya publica otro sitio desde una carpeta diferente, no cambies la configuración sin revisar primero ese despliegue. En ese caso, copia `biblioteca/` al origen de publicación configurado o ajusta el flujo de despliegue deliberadamente.

## Límites actuales
- Sitio estático: no instala CCs directamente en YAGPDB ni accede a tu servidor.
- Los ejemplos de las fichas de ideas son ilustrativos; no son código instalable.
- PIXEL Tags v1 sigue en desarrollo y no debe marcarse como listo hasta completar pruebas reales.
- Las fichas iniciales están definidas en el arreglo `commands` de `index.html`.
