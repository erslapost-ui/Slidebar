# Slide Bar

Juego móvil HTML5 de lanzar y fusionar piezas en el mostrador de un chiringuito de playa.

- **Cómo se juega:** arrastra a izquierda o derecha y suelta para deslizar la pieza. Dos piezas iguales que se tocan se fusionan en la siguiente de la serie. La partida termina cuando una pieza se queda detrás de la línea blanca.
- **Series:** Zumos, Batidos, Helados y Cócteles sin alcohol, de 8 piezas cada una, en fases sin fin.
- **Postal:** 6 elementos que se desbloquean con las recetas descubiertas y 3 versiones según las estrellas acumuladas.

## Ejecutar

Es un único archivo, `index.html`, con el arte incrustado. Ábrelo en el navegador o sírvelo con GitHub Pages (Settings → Pages → rama `main`, carpeta raíz). three.js r128 se carga desde cdnjs.

## Rendimiento (iOS)

- Dibuja a ritmo completo solo cuando algo se mueve; en reposo, a 30 fps; con una ventana abierta, no dibuja.
- Sin pase de sombras ni antialiasing por hardware; resolución limitada a 2×.
- Las animaciones decorativas se pausan bajo las ventanas y en segundo plano.
