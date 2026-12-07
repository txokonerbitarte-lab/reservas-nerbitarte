# Adornos de temporada de la home · www.nerbitarte.com

Versión v37 · 06/12/2026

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
| 6 dic – 6 ene (inclusive) | base | Guirnalda bajo la franja granate, trío de bolas y vela de adviento en el margen izquierdo, miniaturas en las columnas, árbol a la derecha del título en escritorio desde 1400 px y centrado bajo la cabecera por debajo de 1400 px y en móvil. Franja: "Eguberri on · desde 1976" (móvil, en una línea: "desde 1976" los días normales y el saludo en euskera los días señalados). |
| 24 y 25 dic | navidad | Mismo árbol + regalos al pie + mensaje. Franja: "Eguberri on · Feliz Navidad". |
| 31 dic y 1 ene | finano | Brindis sobre el fondo crema (sin tarjeta): copas con tres destellos de oro y el año en granate (se calcula solo; 2027 queda escrito en el HTML por si no hay JavaScript); debajo, el mensaje. |
| 5 y 6 ene | reyes | Silueta de los Reyes con la estrella de Belén; tres regalos sustituyen a las miniaturas. |
| Resto del año | — | Nada: la home queda como siempre y no se descarga ninguna imagen de `img/fiestas/`. |

No hay que retirar nada el 7 de enero: la página se apaga sola. La temporada siguiente arranca sola el 6 de diciembre.

## Probar sin esperar a la fecha

Añadir a la URL `?temporada=normal`, `?temporada=navidad`, `?temporada=finano`, `?temporada=reyes` o `?temporada=off`.
Ejemplo: `https://www.nerbitarte.com/?temporada=reyes`.

## Cambiar fechas o textos

El `<head>` decide la capa y una primera clase `movil` antes del primer pintado (añade a `<html>` las clases `fiesta`, `capa-…` y `movil`). La detección de dispositivo móvil está escrita una sola vez, en `window.__fiesta.esMovilUA()`; `esMobil()` de la página se limita a llamarla; al cargar y en cada cambio de tamaño, el motor copia `body.movil` a `<html>` y recoloca los adornos; el motor que coloca las piezas está en el `<script>` final de `index.html` y lee esa decisión de `window.__fiesta`.

En el `<script>` de `<head>`:

- `INICIO={mes:11,dia:6}` y `FIN={mes:0,dia:6}` (meses de 0 a 11) acotan la temporada.
- `capaDelDia()` decide los días especiales (24-25, 31-1, 5-6).

En el `<script>` final:

- `textos={navidad:…, finano:…, reyes:…, ninguna:…}` son los saludos de la franja granate.
- Los mensajes largos están en el HTML, en los bloques `<div class="dedicatoria …">`.
- Las piezas de temporada se marcan con el atributo `data-fiesta` (`base`, `arbol`, `navidad`, `finano`, `reyes`). No confundir con `data-capa`, que usan los botones del plano (metro/bus).

Prueba de fechas: en las herramientas del navegador (pestaña Sensores → "Override date", o `page.clock` en Playwright) fija la fecha y recarga; o usa `?temporada=` para forzar una capa sin tocar la fecha.

Pantallas: en escritorio el motivo va a la derecha del título desde 1400 px de ventana (y si quedan al menos 230 px libres a su derecha).
El umbral de 1400 px está en el CSS (`@media (max-width:1399px)`) y en el JS (`matchMedia`), así que el bloque centrado se pinta desde el primer layout, sin salto de maquetación.
Por debajo (portátiles de 1024-1366 px), el motivo no se encoge: va centrado bajo la cabecera, con el mensaje en su cuerpo normal (23-30 px) y el árbol a 22 % del alto de la ventana (160-300 px), para que quepa en la primera pantalla de 1366×768. Brindis y Reyes se limitan igual por la altura de la ventana (brindis ≤ 28 vh de ancho, mínimo 170 px; Reyes ≤ 58 vh).
Desde 1400 px el motivo siempre va al lado: si faltara sitio (no ocurre con las fuentes reales, sobran ≥ 65 px), el bloque se estrecha en lugar de cambiar de sitio, para no provocar saltos de maquetación. En el lateral, el mensaje mide 19-23 px en todas las fechas.
El trío de bolas solo aparece si el margen izquierdo es generoso (≥170 px) y la vela si hay ≥150 px, siempre con 12 px de aire al borde y al emblema. En móvil (userAgent iPhone/Android) se usa una
versión reducida: guirnalda de 42 px, bolas pequeñas, miniaturas y el bloque festivo centrado bajo la cabecera.

## Comprobaciones tras cada despliegue

1. `?temporada=navidad`: árbol con los regalos al pie y el mensaje; el árbol no cambia de sitio respecto a `?temporada=normal`.
2. `?temporada=finano`: brindis (copas con destellos y el año del año siguiente) y mensaje, al lado del título desde 1400 px y centrado bajo la cabecera por debajo.
3. `?temporada=reyes`: caravana con la estrella y los tres regalos sobre las columnas, en lugar de las bolas rojas.
4. `?temporada=off`: no se descarga nada de `img/fiestas/` (pestaña Red de las herramientas del navegador, filtro "fiestas").
5. Franja granate: el saludo se lee en oro claro (#e6cf95), de un solo tono, en escritorio y en móvil.
6. Con la barra de desplazamiento siempre visible (Windows, o macOS con "Mostrar barras de desplazamiento: siempre"), entre 1024 y 1366 px: el motivo aparece centrado bajo la cabecera, sin texto reducido, y no hay desplazamiento horizontal.
7. Estrechar la ventana por debajo de 820 px y volver a ensancharla: la página pasa a la versión móvil y vuelve a la de escritorio sin quedarse a medias.
8. En un móvil real (iPhone y Android): la franja ocupa una sola línea y el árbol no cambia de sitio entre `normal` y `navidad`.
9. `/CREDITS.md` y `/README_fiestas.md` abren y muestran la versión publicada.

Licencia de las imágenes: Pixabay Content License (https://pixabay.com/service/license-summary/); detalle por pieza en `CREDITS.md`.

## Imágenes y caché

Las imágenes se piden con un sufijo de versión (`velas.webp?v=37`). Si se sustituye una imagen conservando su nombre,
hay que subir también un `index.html` con el número siguiente (de `?v=37` a `?v=38`); si no, Safari y otros navegadores pueden
seguir mostrando la copia antigua durante unos minutos (GitHub Pages envía `max-age=600`).

## Guirnalda (v37)

`guirnalda_tile.webp` (1191×150) es un mosaico de 16 tramos tomados de una sola fotografía (jawadbey, 9253988): 4 trozos
distintos, unos volteados en horizontal, en tres tonos (original, cobre y champán) y con el regalo
solo en una de cada cuatro apariciones (en las otras, sustituido por abeto de la misma foto); las dos mitades del mosaico no se repiten. Las uniones siguen el contorno de las ramas (corte de mínimo error), así que no hay
costuras rectas. El periodo pintado es de unos 570 px a 72 px de alto. Bajo el mosaico, la misma regla CSS pinta una franja granate
de 21 px (15 px en móvil) que prolonga la banda y tapa los huecos entre las puntas de las ramas.
