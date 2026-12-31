# Adornos de temporada de la home · www.nerbitarte.com

Versión v45 · 31/12/2026 · rediseño «Mantel de lino»

Repositorio GitHub Pages `txokonerbitarte-lab/reservas-nerbitarte`. La home es un único `index.html` estático;
los adornos de temporada van dentro de él (bloque CSS «TEMPORADAS», piezas marcadas en el HTML y tres `<script>`: el de `<head>`, el del saludo de la franja y el del final)
y las imágenes en `img/fiestas/` (WebP con fondo transparente, créditos en `CREDITS.md`).

## Qué cambia en la v45

La home estrena diseño: fondo de lino, emblema en medallón, barra del invitado (dirección, metro, Bilbobus y «Cómo llegar») bajo la
cabecera, tres fichas con cifras (1976 · 22 socios · 50 años), banda granate «Cómo encontrarnos, en tres pasos» y plano en crema con
relieve en los edificios. Las texturas (lino y cuero) son SVG incrustados en el CSS: no hay imágenes nuevas. La Zona de Socios no cambia.

Los adornos de temporada son los mismos, recolocados. Ya no los coloca un motor en JavaScript: qué se ve y dónde lo deciden las
clases de `<html>` (puestas por el script de `<head>` antes del primer pintado) y el CSS. Sin saltos de maquetación (CLS 0).

## Qué se sube y en qué orden

Todo va a la **raíz** del repositorio salvo las imágenes. El zip de la v45 trae solo lo que cambia:

```
index.html                       → raíz (sustituye al anterior)
CREDITS.md                       → raíz
README_fiestas.md                → raíz (este fichero)
img/panuelo_aste_nagusia.webp    → carpeta img/ (sustituye al anterior: el mismo pañuelo, con caída de tela)
```

El resto de imágenes (`img/fiestas/*.webp`, 15 ficheros; `img/fachada.webp`, `img/fachada_700.webp` y `img/felicitacion_navidad.webp`)
no cambia y no hace falta volver a subirlo.

Pasos en GitHub (web): en la raíz del repo, «Add file → Upload files»; arrastra `index.html`, `CREDITS.md` y `README_fiestas.md`;
«Commit changes». Después entra en la carpeta `img/` y sube allí `panuelo_aste_nagusia.webp`. No subas los .md dentro de `img/`.

GitHub Pages republica en uno o dos minutos. Comprobar con recarga forzada (Ctrl+F5 / Cmd+Mayús+R) o en una ventana privada.

## Calendario (hora local del navegador)

| Periodo | Capa | Qué se ve |
|---|---|---|
| 6 dic – 6 ene (inclusive) | base | Guirnalda colgada de la franja granate; trío de bolas en la esquina superior derecha de la cabecera; árbol posado sobre la barra del invitado, a la derecha (en móvil, centrado bajo la barra); una bola roja colgando del filo dorado de cada ficha; vela en la banda granate, junto al título. Franja: «Eguberri on · desde 1976» (móvil, en una línea: «desde 1976» los días normales y el saludo en euskera los días señalados). |
| 24 y 25 dic | navidad | Mismo árbol + regalos al pie + frase del día entre la barra y las fichas. Franja: «Eguberri on · Feliz Navidad». |
| 31 dic y 1 ene | finano | Brindis en el sitio del árbol: copas con tres destellos de oro y el año en granate (se calcula solo); frase del día. |
| 5 y 6 ene | reyes | Caravana de los Reyes con la estrella de Belén en el sitio del árbol; frase del día; un regalo posado sobre cada ficha en lugar de las bolas. |
| 22 dic 2026 – 6 ene 2027 (solo esta temporada) | vídeo | Tarjeta «Nuestra felicitación de Navidad» en la fila de temporada (ver «Vídeo de felicitación»). |
| Aste Nagusia (9 días desde el sábado siguiente al 15 de agosto) | aste | Pañuelo de fiestas a la derecha del título, sobre la barra del invitado; en móvil, colgado de la esquina de la barra. |
| Resto del año | — | Nada: no se descarga ninguna imagen de `img/fiestas/` ni el pañuelo. |

No hay que retirar nada el 7 de enero: la página se apaga sola. La temporada siguiente arranca sola el 6 de diciembre.

## Probar sin esperar a la fecha

Añadir a la URL `?temporada=normal`, `?temporada=navidad`, `?temporada=finano`, `?temporada=reyes`, `?temporada=aste` (nuevo en la v45)
o `?temporada=off`. Ejemplo: `https://www.nerbitarte.com/?temporada=reyes`. El vídeo: `?video=on` u `?video=off`.

## Cómo funciona

El `<script>` de `<head>` decide todo antes del primer pintado y lo deja en clases de `<html>`:

| Clase | Significa |
|---|---|
| `fiesta` | Estamos en temporada (6 dic – 6 ene) |
| `capa-ninguna`, `capa-navidad`, `capa-finano`, `capa-reyes` | Capa del día (solo con `fiesta`) |
| `vid` | Toca enseñar la tarjeta del vídeo |
| `conded` | Hay fila de temporada (frase del día o vídeo) entre la barra y las fichas |
| `aste` | Estamos en Aste Nagusia |
| `movil` | Dispositivo móvil (userAgent) o ventana de hasta 820 px |
| `fuentes` | La letra definitiva ya está cargada (la pone el script del final) |

En ese mismo script:

- `INICIO={mes:11,dia:6}` y `FIN={mes:0,dia:6}` (meses de 0 a 11) acotan la temporada.
- `capaDelDia()` decide los días especiales (24-25, 31-1, 5-6).
- `TEXTOS={navidad:…, finano:…, reyes:…, ninguna:…}` son los saludos de la franja granate.
- `enAste()` aplica la regla de Aste Nagusia (no hay fechas que tocar de un año para otro).
- `VIDEO_DESDE` y `VIDEO_HASTA` acotan el vídeo.
- La detección de dispositivo móvil está escrita una sola vez, en `window.__fiesta.esMovilUA()`.

En el HTML:

- Las frases del día son los tres `<p class="frase" data-capa="…">` de la fila de temporada (`<div class="ded">`).
- El motivo del día (árbol, brindis, Reyes) está **dos veces**: `motivo-dia sobre` (escritorio, posado sobre la barra) y
  `motivo-dia mov` (móvil, bajo la barra). Si se cambia uno, hay que cambiar el otro. Solo se descarga la imagen del que se ve.
- Las piezas que solo salen en temporada llevan el atributo `data-fiesta` y están ocultas por defecto (`[data-fiesta]{display:none}`).
  No confundir con `data-capa`, que usan los botones del plano (metro/bus) y las frases.

El `<script>` del final (bloque «TEMPORADAS · adornos y pañuelo») hace cuatro cosas: carga las imágenes que se ven
(`data-src` → `src`, `data-href` → `href`), mantiene el saludo de la franja al cruzar el umbral de móvil, escribe el año del brindis
y pone la clase `fuentes` cuando llega la letra definitiva.

Prueba de fechas: en las herramientas del navegador (pestaña Sensores → «Override date», o `page.clock` en Playwright) fija la
fecha y recarga; o usa `?temporada=` para forzar una capa sin tocar la fecha.

## Comprobaciones tras cada despliegue

1. `?temporada=navidad`: árbol con los regalos al pie, posado sobre la barra, y la frase junto al vídeo; el árbol no cambia de sitio respecto a `?temporada=normal`.
2. `?temporada=finano`: brindis (copas con destellos y el año siguiente) y frase.
3. `?temporada=reyes`: caravana con la estrella y los tres regalos sobre las fichas, en lugar de las bolas rojas.
4. `?temporada=aste`: pañuelo a la derecha del título; en el móvil, en la esquina de la barra, sin tapar la dirección.
5. `?temporada=off`: no se descarga nada de `img/fiestas/` (pestaña Red de las herramientas del navegador, filtro «fiestas»).
6. Plano: al abrir se ve la ruta desde el metro; «Bilbobus» la cambia por las dos paradas; volver a pulsar el botón activo la apaga. Las casillas de metro y Bilbobus de la barra y «Ver el plano» bajan hasta el plano.
7. Estrechar la ventana por debajo de 820 px y volver a ensancharla: la página pasa a la versión móvil y vuelve a la de escritorio sin quedarse a medias.
8. En un móvil real (iPhone y Android): la franja ocupa una sola línea, el plano se ve con relieve y no hay desplazamiento horizontal.
9. `/CREDITS.md` y `/README_fiestas.md` abren y muestran la versión publicada.

Licencia de las imágenes: Pixabay Content License (https://pixabay.com/service/license-summary/); detalle por pieza en `CREDITS.md`.

## Imágenes y caché

Las imágenes se piden con un sufijo de versión (`velas.webp?v=45`). Si se sustituye una imagen conservando su nombre,
hay que subir también un `index.html` con el número siguiente (de `?v=45` a `?v=46`); si no, Safari y otros navegadores pueden
seguir mostrando la copia antigua durante unos minutos (GitHub Pages envía `max-age=600`).

## Guirnalda (v38)

`guirnalda_tile.webp` (1742×150) es un mosaico de 24 tramos tomados de una sola fotografía (jawadbey, 9253988): 4 trozos
distintos, unos volteados en horizontal, en tres tonos (original, cobre y champán) y con el regalo
solo en una de las seis apariciones del trozo que lo lleva (en las otras, sustituido por abeto de la misma foto); las dos mitades del mosaico no se repiten. Las uniones siguen el contorno de las ramas (corte de mínimo error), así que no hay
costuras rectas. El periodo pintado es de unos 836 px a 72 px de alto (a 1920 px se ve algo más de dos veces); en móvil se pinta a 50 px de alto. Bajo el mosaico, la misma regla CSS pinta una franja granate
de 21 px (15 px en móvil) que prolonga la banda y tapa los huecos entre las puntas de las ramas.

## Diseño de la v45: piezas y avisos para quien toque el fichero

- **Texturas.** El lino del fondo y el grano de cuero de la banda granate son SVG con ruido (`feTurbulence`) incrustados en el CSS
  como `data:`; no hay ficheros. El cuero son dos capas ya con su transparencia (luces y sombras): no se usa `mix-blend-mode`.
- **Medallón.** `.med`: aro dorado (`conic-gradient`), plato de porcelana y halo; el emblema sigue incrustado en base64 con
  `width`/`height`. Su tamaño sale de una sola variable (`--d`).
- **Barra del invitado.** Cuatro casillas; de 821 a 1100 px va en dos filas. Las de metro y Bilbobus son botones (`.opc-ir`) que
  encienden la ruta en el plano y bajan hasta él. Por debajo de 350 px las casillas van sin icono para que el texto no se corte.
- **Fichas.** En móvil se pintan después del plano (`order` de CSS); en el HTML siguen delante. No contienen nada enfocable, así
  que el orden del teclado es el mismo en móvil y en escritorio.
- **Tres pasos.** Los minutos (2, 1 y 3) están escritos en cinco sitios; si cambian, hay que tocarlos todos: la lista del paso 1,
  las casillas de la barra del invitado, sus `aria-label`, el plano pequeño del paso 2 (`2 min andando`) y el script del plano (`MIN`).
- **Plano.** Son dos SVG superpuestos con el mismo encuadre: `#plano` (calles, edificios y rótulos; no cambia) y `#planoCapa`
  (rutas animadas, marcas y etiquetas). Así la animación de la ruta no obliga a repintar el relieve. El relieve es un filtro SVG
  (`#relieve`) aplicado a una copia de los edificios (`<use class="edif-sombra">`) que solo deja el canto y la sombra; los
  edificios se dibujan nítidos encima. El script limita la zona de trabajo del filtro a lo que se ve. En escritorio el plano se
  abre hasta la ría, sin enseñar nunca zona sin datos. La capa del metro viene encendida en el HTML (`capa capa-metro on`).
- **Plano pequeño del paso 2.** Reutiliza el dibujo del plano grande con `<use href="#planoBase">`. Por eso las clases del dibujo
  base (`fondo`, `rio`, `parque`, `plaza`, `cc`, `c`, `peat`, `esc`, `edif`) van en el CSS **sin** el prefijo `.plano` y no se
  pueden usar para nada más en la página.
- **Rótulos de calle.** El script oculta el rótulo que pisa una marca, una etiqueta, una ruta visible u otro rótulo, y el que
  queda cortado por el borde del plano. El orden de preferencia está en `PRIO`.
- **Bloques completos antes de pintarse.** En red lenta el HTML llega por partes. Para que nada salte, cuatro bloques no se
  muestran hasta haber llegado enteros, y cada uno lleva al final una marca oculta: la cabecera (`<i id="finHero" hidden>`), la
  barra del invitado y la fila de temporada (`<i class="fin" hidden>`) y, solo en móvil, las fichas, que esperan al final de la
  página (`<i id="finPagina" hidden>`). ¡Ojo! Si se quita una de esas marcas, hay que quitar también su regla CSS (las que usan
  `:not(:has(…))`); si no, el bloque quedaría oculto. Navegadores sin `:has` ignoran las reglas.
- **Sin JavaScript.** El script de `<head>` pone la clase `js` en `<html>`. Si no hay JavaScript, un bloque `@media (max-width:820px)`
  con las mismas reglas del móvil (selector `html:not(.js)`) da la maquetación de móvil por ancho de ventana, y el plano usa el
  encuadre fijo escrito en el HTML (`viewBox`), con dos marcas fijas (`class="est"`, que el script sustituye por las de verdad) y sin rótulos de calle. Si se cambia una regla `.movil`, hay que cambiar su copia en ese bloque.
- **Fuentes.** Se mantienen los respaldos con métricas ajustadas (`"Playfair Fallback"`, `"Jost Fallback"`) y los pesos que ya se
  cargaban de Google (Jost 300/400/500; Playfair 500/600 y cursiva 400). La frase del día no se muestra hasta tener su letra
  definitiva (clase `fuentes`, tope de 4 s).
- **Barra de desplazamiento clásica (Windows).** `html{scrollbar-gutter:stable}` sigue reservando su hueco.

## Comprobado y sin comprobar (v45)

- Comprobado en Chromium (Playwright): 84 combinaciones (14 anchos de 320 a 1920 px, incluido iPad, × 6 modos de temporada) sin
  desplazamiento horizontal, sin imágenes rotas y con CLS 0, también con la red limitada a 60 y 200 kB/s; capas del plano,
  vídeo, teclado, página sin JavaScript y `prefers-reduced-motion`. Además, una auditoría independiente (144 combinaciones y 33 fechas simuladas).
- **Sin verificar:** Safari (iOS y macOS) y Firefox. En particular, el relieve del plano (filtro SVG) y el plano pequeño del
  paso 2 (`<use>`) deben mirarse en un iPhone real tras publicar. También la fluidez en móviles modestos.

## Vídeo de felicitación (v42)

- **Qué es:** tarjeta crema con filo oro en la fila de temporada, bajo la barra del invitado: en escritorio, a la derecha de la frase del día; en el móvil, debajo del motivo y la frase (hasta la v44 iba en la cabecera, bajo «Reservas, turnos de bodeguero y tu cuenta»). Al pulsarla se abre el vídeo de felicitación de Navidad 2026, versión en 3D v16 (YouTube `T9St4DSJw0c`, 16:9, 0:48; desde la v44) en una ventana sobre la página.
- **Cuándo:** solo del 22/12/2026 al 06/01/2027, ambos incluidos, hora local del navegador (`VIDEO_DESDE` y `VIDEO_HASTA`, en el script del `<head>`). **Caduca solo** (v42): otro año, si no se pone un vídeo nuevo, la tarjeta no aparece; así nunca sale la felicitación de un año pasado. Lo decide el script del `<head>` (clase `html.vid`), antes del primer pintado: CLS 0. El botón está en el HTML todo el año. Fuera de esas fechas la tarjeta no se ve y su miniatura no se descarga.
- **Probar:** `?temporada=navidad|finano|reyes` lo muestran; `normal|aste|off` no. `?video=on|off` manda sobre todo lo demás (p. ej. `?temporada=normal&video=on`).
- **Rendimiento:** la página no carga nada de YouTube hasta que se pulsa. La miniatura (`img/felicitacion_navidad.webp`, 31 KB) es la miniatura propia del vídeo en YouTube (`20261223_Nerbitarte_Felicitacion_Navidad_3D_Miniatura_YouTube_v16.jpg`).
- **Reproductor:** iframe de `youtube-nocookie.com` con `referrerpolicy="strict-origin-when-cross-origin"` (sin él YouTube da el «Error 153»), autoplay, `playsinline`. Se cierra con ✕ (44 px), clic fuera o Esc (Esc no funciona si el foco está dentro del reproductor, porque YouTube se queda la tecla; la ✕ siempre está accesible con el teclado). Al cerrar se destruye el iframe y el foco vuelve a la tarjeta. Mientras está abierto, la página de detrás queda inerte (`inert`) y un doble clic en la tarjeta no cierra el vídeo recién abierto.
- **Cambiar de vídeo otro año:** (1) poner las fechas nuevas en `VIDEO_DESDE` y `VIDEO_HASTA` (script del `<head>`); (2) sustituir el identificador en `var ID='T9St4DSJw0c'` (script del final de `index.html`); (3) sustituir la miniatura `img/felicitacion_navidad.webp` (mismo nombre); (4) cambiar la duración «0:48» del texto y del `aria-label`; (5) subir `?v=`. Para retirarlo, `?video=off` en pruebas o quitar la clase `vid` del script del `<head>`.
- **Requisitos en YouTube Studio:** visibilidad pública u oculta (nunca privada), «Permitir inserción» activado y sin reclamaciones de derechos de la música (pestaña «Derechos de autor»). Vídeos anteriores: `PVM7KQfiPCQ` (v41) y `3kAxBiZMx8k` (v43). El actual (`T9St4DSJw0c`, v44) responde a la consulta de inserción de YouTube (24/12/2026); reproducción dentro de www.nerbitarte.com y reclamaciones de música **sin verificar**.
