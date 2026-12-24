# Adornos de temporada de la home · www.nerbitarte.com

Versión v44 · 24/12/2026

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
img/*.webp            → carpeta img/ (4 ficheros: pañuelo de Aste Nagusia, fachada en 1086 y 700 px y, desde la v41, felicitacion_navidad.webp)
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
| 22 dic 2026 – 6 ene 2027 (solo esta temporada) | vídeo | Tarjeta «Nuestra felicitación de Navidad» bajo «Reservas, turnos…»: abre el vídeo de YouTube en una ventana (ver «Vídeo de felicitación (v41)»). |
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

Las imágenes se piden con un sufijo de versión (`velas.webp?v=44`). Si se sustituye una imagen conservando su nombre,
hay que subir también un `index.html` con el número siguiente (de `?v=44` a `?v=45`); si no, Safari y otros navegadores pueden
seguir mostrando la copia antigua durante unos minutos (GitHub Pages envía `max-age=600`).

## Guirnalda (v38)

`guirnalda_tile.webp` (1742×150) es un mosaico de 24 tramos tomados de una sola fotografía (jawadbey, 9253988): 4 trozos
distintos, unos volteados en horizontal, en tres tonos (original, cobre y champán) y con el regalo
solo en una de las seis apariciones del trozo que lo lleva (en las otras, sustituido por abeto de la misma foto); las dos mitades del mosaico no se repiten. Las uniones siguen el contorno de las ramas (corte de mínimo error), así que no hay
costuras rectas. El periodo pintado es de unos 836 px a 72 px de alto (a 1920 px se ve algo más de dos veces). Bajo el mosaico, la misma regla CSS pinta una franja granate
de 21 px (15 px en móvil) que prolonga la banda y tapa los huecos entre las puntas de las ramas.

## Carga y estabilidad (v38)

- El emblema del 50 aniversario es el elemento más grande de la primera pantalla y sigue incrustado en el HTML a propósito: llega
  con la propia página (medido en red lenta, sacarlo a un fichero lo retrasa unos 170 ms). Ahora lleva `width`/`height`, así que
  reserva su sitio antes de decodificarse y el texto de la cabecera ya no se mueve.
- Dos imágenes de la home que iban en base64 pasan a ficheros en `img/`: `panuelo_aste_nagusia.webp` (iba antes del emblema en el
  HTML y lo retrasaba; con `loading="lazy"`, el resto del año no se descarga) y `fachada.webp` / `fachada_700.webp` (la foto de la ficha del mapa:
  imagen normal en el HTML con `srcset`, `width`/`height`, `loading="lazy"` y `decoding="async"`; se ve también sin JavaScript). El HTML baja de unos 510 KB a unos 370 KB y el emblema se pinta unos 200 ms antes en red lenta (4G lento simulado).
- La guirnalda no se precarga: en red lenta competía con el HTML y retrasaba el emblema (medido en la auditoría de la v38).
- El saludo de la franja granate lo escribe un script en línea justo después de la franja, con la misma función
  (`__fiesta.textoBanda()`) que usa el motor. Mientras tanto, en temporada el texto base está oculto (`visibility:hidden`), así que
  aunque el navegador pinte antes de tiempo no se ve ningún salto.
- Entre el final del título y el motivo lateral (desde 1400 px) quedan al menos 64 px de aire, y al menos 44 px entre el motivo y
  el borde derecho de la ventana (también en Reyes, el motivo más ancho).
- Estabilidad con la barra de desplazamiento clásica (Windows) — v39: `html{scrollbar-gutter:stable}` reserva su hueco desde el
  principio. Antes la página se corría 7-15 px al aparecer la barra (CLS ≈ 0,009, en todas las capas y también fuera de temporada).
- La cabecera no se muestra hasta que ha llegado entera (`.hero-text:not(:has(> .ayuda)){visibility:hidden}`): en red lenta el
  navegador podía pintarla a medias y el bloque centrado daba un pequeño salto al completarse. Navegadores sin `:has` ignoran la regla.
  ¡Ojo! Si algún día se quita o se renombra la línea de ayuda de la cabecera (`<span class="ayuda">`), hay que cambiar también
  esta regla; si no, la cabecera quedaría oculta. Esta regla y `scrollbar-gutter` se aplican todo el año (bloque «Reglas generales»).
- La foto de la fachada declara `sizes="(max-width:820px) 92vw, 340px"`, su ancho real pintado: en escritorio, también en pantallas
  retina, basta la versión de 700 px.

## Fuentes y estabilidad (v40)

Las fuentes de Google (Playfair Display y Jost) llegan después del primer pintado. Para que ese cambio no mueva nada:

- **Respaldo con las mismas medidas.** Un bloque `<style>` en la cabecera define `"Playfair Fallback"` (Times New Roman) y
  `"Jost Fallback"` (Arial) con `size-adjust`, `ascent-override` y `descent-override` calculados con las fuentes reales, por peso
  y estilo (anchos medidos en el navegador: diferencia < 0,1 %). Van en las pilas `--serif` y `--sans` justo detrás de la fuente
  de Google. Si algún día se cambian las fuentes de Google, hay que recalcular esos valores.
- **Anchos en `em`, no en `ch`.** `ch` es el ancho del «0» de la fuente activa y cambia al llegar la fuente: los mensajes del
  motivo usan `16.95em` (centrado) y `14.7em` (lateral), y los párrafos de las columnas `20.9em` (los mismos anchos de antes).
- **Esperar solo a las fuentes que cuentan.** El script pide con `document.fonts.load()` las cuatro variantes que deciden dónde va el
  motivo (Playfair 600 e itálica, Jost 400 y 500); cuando están (o a los 4 s como máximo) añade la clase `fuentes` a `<html>`.
  Hasta entonces, el motivo lateral (desde 1400 px) y el mensaje de la festividad están con `visibility:hidden`: el mensaje usa
  `text-wrap:balance`, que con la letra provisional podría repartir las líneas de otra forma. Ocultos, no pueden dar saltos.
- **Una vez visible, el motivo lateral no se vuelve a mover** mientras no cambie el tamaño de la ventana, aunque las fuentes lleguen
  después del tope de 4 s. Además, la guirnalda se activa antes de colocarlo, para que su techo sea el bueno desde la primera vez.
- **Medido** con las fuentes reales y la barra de desplazamiento clásica, 41 casos por retraso (1024-1920 px y móvil, cinco capas):
  CLS 0 sin retraso y con 0,8 s por fuente. Con un retraso extremo (2 s por fuente, 6 s en total) queda un único caso de 0,0005
  (Reyes a 1440 px): el mensaje ya visible se reparte de nuevo al llegar la fuente pasado el tope de 4 s.

## Excepción documentada: pantallas de 768 px de alto

En portátiles de 1024 y 1366 × 768, en Fin de año y Reyes el motivo empieza en la primera pantalla, pero su mensaje queda justo
por debajo (el árbol, en cambio, cabe entero). La cabecera original (logo del 50 aniversario y título) ocupa ya unos 570 px y no se
toca; encoger más el motivo lo dejaría por debajo de un tamaño digno. Se acepta: el mensaje aparece con el primer gesto de
desplazamiento y en el resto de tamaños se ve completo.

## Excepción documentada: vela de adviento

`velas.webp` mide 400 px y se pinta a 280 px como máximo (1920 px de ventana); en pantallas retina se ve ampliada ×1,4. No hay
una fuente de más resolución reproducible del mismo recorte. Se sustituirá si aparece una de al menos 560 px.

## Vídeo de felicitación (v42)

- **Qué es:** tarjeta crema con borde oro debajo de «Reservas, turnos de bodeguero y tu cuenta» (en el móvil, antes del motivo del día). Al pulsarla se abre el vídeo de felicitación de Navidad 2026, versión en 3D v16 (YouTube `T9St4DSJw0c`, 16:9, 0:48; desde la v44) en una ventana sobre la página.
- **Cuándo:** solo del 22/12/2026 al 06/01/2027, ambos incluidos, hora local del navegador (`VIDEO_DESDE` y `VIDEO_HASTA`, en el script del `<head>`). **Caduca solo** (v42): otro año, si no se pone un vídeo nuevo, la tarjeta no aparece; así nunca sale la felicitación de un año pasado. Lo decide el script del `<head>` (clase `html.vid`), antes del primer pintado: CLS 0. En red lenta la cabecera no se muestra hasta que llega su última pieza, la tarjeta (`.hero-text:not(:has(> #vfAbrir))`; el botón está en el HTML todo el año). Fuera de esas fechas la tarjeta no se ve y su miniatura no se descarga.
- **Probar:** `?temporada=navidad|finano|reyes` lo muestran; `normal|off` no. `?video=on|off` manda sobre todo lo demás (p. ej. `?temporada=normal&video=on`).
- **Rendimiento:** la página no carga nada de YouTube hasta que se pulsa. La miniatura (`img/felicitacion_navidad.webp`, 31 KB) es la miniatura propia del vídeo en YouTube (`20261223_Nerbitarte_Felicitacion_Navidad_3D_Miniatura_YouTube_v16.jpg`).
- **Reproductor:** iframe de `youtube-nocookie.com` con `referrerpolicy="strict-origin-when-cross-origin"` (sin él YouTube da el «Error 153»), autoplay, `playsinline`. Se cierra con ✕ (44 px), clic fuera o Esc (Esc no funciona si el foco está dentro del reproductor, porque YouTube se queda la tecla; la ✕ siempre está accesible con el teclado). Al cerrar se destruye el iframe y el foco vuelve a la tarjeta. Mientras está abierto, la página de detrás queda inerte (`inert`) y un doble clic en la tarjeta no cierra el vídeo recién abierto.
- **Cambiar de vídeo otro año:** (1) poner las fechas nuevas en `VIDEO_DESDE` y `VIDEO_HASTA` (script del `<head>`); (2) sustituir el identificador en `var ID='T9St4DSJw0c'` (script del final de `index.html`); (3) sustituir la miniatura `img/felicitacion_navidad.webp` (mismo nombre); (4) cambiar la duración «0:48» del texto y del `aria-label`; (5) subir `?v=`. Para retirarlo, `?video=off` en pruebas o quitar la clase `vid` del script del `<head>`.
- **Requisitos en YouTube Studio:** visibilidad pública u oculta (nunca privada), «Permitir inserción» activado y sin reclamaciones de derechos de la música (pestaña «Derechos de autor»). Vídeos anteriores: `PVM7KQfiPCQ` (v41) y `3kAxBiZMx8k` (v43). El actual (`T9St4DSJw0c`, v44) responde a la consulta de inserción de YouTube (24/12/2026); reproducción dentro de www.nerbitarte.com y reclamaciones de música **sin verificar**.
