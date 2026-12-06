# Adornos de temporada de la home · www.nerbitarte.com

Versión v35 · 06/12/2026

Repositorio GitHub Pages `txokonerbitarte-lab/reservas-nerbitarte`. La home es un único `index.html` estático;
los adornos navideños van dentro de él (bloque CSS "TEMPORADAS", HTML de las capas y un `<script>` al final)
y las imágenes en `img/fiestas/` (WebP con fondo transparente, créditos en `CREDITS.md`).

## Qué se sube y en qué orden

Todo va a la **raíz** del repositorio salvo las imágenes. El zip de entrega trae exactamente esta estructura:

```
index.html            → raíz (sustituye al anterior)
CREDITS.md            → raíz
README_fiestas.md     → raíz (este fichero)
img/fiestas/*.webp    → carpeta img/fiestas/ (15 ficheros)
```

Pasos en GitHub (web): en la raíz del repo, "Add file → Upload files"; arrastra de una vez `index.html`, `CREDITS.md`,
`README_fiestas.md` y la carpeta `img` completa; "Commit changes". No subas los .md dentro de `img/`.
Si alguna imagen deja de usarse, bórrala a mano (menú `···` → Delete file): los uploads no borran nada.

GitHub Pages republica en uno o dos minutos. Comprobar con recarga forzada (Ctrl+F5 / Cmd+Mayús+R).

## Calendario (hora local del navegador)

| Periodo | Capa | Qué se ve |
|---|---|---|
| 6 dic – 6 ene (inclusive) | base | Guirnalda bajo la franja granate, trío de bolas y vela de adviento en el margen izquierdo, miniaturas en las columnas, árbol a la derecha del título en escritorio y centrado bajo la cabecera en móvil. Franja: "Eguberri on · desde 1976" (móvil, en una línea: "desde 1976" los días normales y el saludo en euskera los días señalados). |
| 24 y 25 dic | navidad | Mismo árbol + regalos al pie + mensaje. Franja: "Eguberri on · Feliz Navidad". |
| 31 dic y 1 ene | finano | Brindis sobre el fondo crema (sin tarjeta): copas con tres destellos de oro y el año en granate (se calcula solo; 2027 queda escrito en el HTML por si no hay JavaScript); debajo, el mensaje. |
| 5 y 6 ene | reyes | Silueta de los Reyes con la estrella de Belén; tres regalos sustituyen a las miniaturas. |
| Resto del año | — | Nada: la home queda como siempre y no se descarga ninguna imagen de `img/fiestas/`. |

No hay que retirar nada el 7 de enero: la página se apaga sola. La temporada siguiente arranca sola el 6 de diciembre.

## Probar sin esperar a la fecha

Añadir a la URL `?temporada=normal`, `?temporada=navidad`, `?temporada=finano`, `?temporada=reyes` o `?temporada=off`.
Ejemplo: `https://www.nerbitarte.com/?temporada=reyes`.

## Cambiar fechas o textos

El `<head>` decide la capa y una primera clase `movil` antes del primer pintado (añade a `<html>` las clases `fiesta`, `capa-…` y `movil`). La detección de dispositivo móvil es una sola función, `window.__fiesta.esMovilUA()`, que usa también `esMobil()` de la página; al cargar y en cada cambio de tamaño, el motor copia `body.movil` a `<html>` y recoloca los adornos; el motor que coloca las piezas está en el `<script>` final de `index.html` y lee esa decisión de `window.__fiesta`.

En el `<script>` de `<head>`:

- `INICIO={mes:11,dia:6}` y `FIN={mes:0,dia:6}` (meses de 0 a 11) acotan la temporada.
- `capaDelDia()` decide los días especiales (24-25, 31-1, 5-6).

En el `<script>` final:

- `textos={navidad:…, finano:…, reyes:…, ninguna:…}` son los saludos de la franja granate.
- Los mensajes largos están en el HTML, en los bloques `<div class="dedicatoria …">`.
- Las piezas de temporada se marcan con el atributo `data-fiesta` (`base`, `arbol`, `navidad`, `finano`, `reyes`). No confundir con `data-capa`, que usan los botones del plano (metro/bus).

Prueba de fechas: en las herramientas del navegador (pestaña Sensores → "Override date", o `page.clock` en Playwright) fija la fecha y recarga; o usa `?temporada=` para forzar una capa sin tocar la fecha.

Pantallas: en escritorio el motivo va a la derecha del título si hay sitio a su derecha (en la práctica desde unos 1024 px; la decisión es por espacio, no por anchura); el trío de bolas y la vela
solo aparecen si el margen izquierdo es generoso (≥170 px), siempre con 12 px de aire al borde y al emblema. En móvil (userAgent iPhone/Android) se usa una
versión reducida: guirnalda de 42 px, bolas pequeñas, miniaturas y el bloque festivo centrado bajo la cabecera.

## Comprobaciones tras cada despliegue

1. `?temporada=navidad`: árbol con los regalos al pie y el mensaje; el árbol no cambia de sitio respecto a `?temporada=normal`.
2. `?temporada=finano`: brindis (copas con destellos y el año del año siguiente) y mensaje, al lado del título en escritorio.
3. `?temporada=reyes`: caravana con la estrella y los tres regalos sobre las columnas, en lugar de las bolas rojas.
4. `?temporada=off`: no se descarga nada de `img/fiestas/` (pestaña Red de las herramientas del navegador, filtro "fiestas").
5. Franja granate: el saludo se lee en oro claro (#e6cf95), de un solo tono, en escritorio y en móvil.
6. Con la barra de desplazamiento siempre visible (Windows, o macOS con "Mostrar barras de desplazamiento: siempre"), entre 1024 y 1366 px: el adorno de la derecha no toca la barra y no aparece desplazamiento horizontal.
7. Estrechar la ventana por debajo de 820 px y volver a ensancharla: la página pasa a la versión móvil y vuelve a la de escritorio sin quedarse a medias.
8. En un móvil real (iPhone y Android): la franja ocupa una sola línea y el árbol no cambia de sitio entre `normal` y `navidad`.
9. `/CREDITS.md` y `/README_fiestas.md` abren y muestran la versión publicada.

Licencia de las imágenes: Pixabay Content License (https://pixabay.com/service/license-summary/); detalle por pieza en `CREDITS.md`.

## Imágenes y caché

Las imágenes se piden con un sufijo de versión (`velas.webp?v=35`). Si se sustituye una imagen conservando su nombre,
hay que subir también un `index.html` con el número incrementado (`?v=36`); si no, Safari y otros navegadores pueden
seguir mostrando la copia antigua durante unos minutos (GitHub Pages envía `max-age=600`).
