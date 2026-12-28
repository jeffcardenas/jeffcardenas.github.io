# Portafolio de Jeff Cárdenas

Página de edición de video y diseño: https://jeffcardenas.github.io
Este repositorio es la versión buena. Lo que se sube a `main` sale en la página en uno o dos minutos (GitHub Pages, sin compilar).

## Cómo trabajar con Jeff

- Responde en español, corto y sin tecnicismos. Jeff edita video y diseña; no programa.
- Cuando Jeff pida un cambio, hazlo, revísalo y súbelo directo a `main`, sin pull request. Si pide verlo antes, muéstrale una captura y espera su respuesta.
- No quites ni cambies nada que no haya pedido. Si ves otro problema, dilo.
- **Este repositorio es público.** Nunca subas chats, contratos, correos privados, datos de clientes, originales sin publicar ni claves. Tampoco los pongas en los mensajes de los commits.

## Estilo

- Minimalista, cinematográfico, fondo negro, tipografía Montserrat. Poco texto y nada de relleno.
- Todo simétrico: los diseños van de 3 en 3 y todas las tarjetas del mismo tipo miden lo mismo.
- Fotos reales y con textura. No le gusta lo que parece render, PNG pegado o hecho con IA.
- No repetir la misma fórmula en dos diseños.
- Sin precios: se dice "Pide tu cotización".
- Testimonios: solo los que Jeff apruebe, con nombre y sin fecha.
- El inicio es corto: muestra un poco de cada sección y un botón para ver más.

## Cómo está hecha

Todo está en `index.html` (HTML, CSS y JavaScript, sin librerías). Los videos y las imágenes están al lado, en la misma carpeta.

- **Secciones:** `#work` (Edición), `#design` (Diseño), `#about`, `#how`, `#clients`, `#contact`. Cada una es un `.vw`.
- **Dos idiomas:** el texto en inglés va dentro de la etiqueta y el español en `data-es`. Todo texto nuevo lleva los dos. La página se abre en el idioma del navegador y recuerda si alguien toca EN o ES.
- **`const V`:** los videos, en el orden en que salen.
- **`const DS`:** los diseños, en el orden en que salen.
- **`const FACTS`:** cotización, tiempos y rondas de cambios.
- **`const WA`:** número de WhatsApp y saludo en cada idioma. Los enlaces fijos `wa.me/…` del HTML llevan el mismo número: cambia todos. No uses enlaces `wa.me/message/…`, porque no dejan escribir el saludo.
- **Enlaces a otros sitios:** siempre con `target="_blank" rel="noopener"`.
- **Animaciones:** la portada, la aparición al bajar y el antes/después se mueven aunque el equipo tenga apagados los efectos de animación. Jeff lo pidió así; no lo cambies.

## Cambiar el orden

Mueve la línea dentro de `V` o de `DS`.
- En `V`, los cuatro primeros llevan `home:1` y son los que salen en el inicio.
- En `DS`, `home:1` a `home:4` marca el lugar de cada diseño en el inicio, que es independiente del orden de la sección.
- El video horizontal (`wide:1`) va siempre de último, solo y a todo lo ancho.
- Con 8 verticales salen dos filas de cuatro; con 9, tres filas de tres. Se acomoda solo.

## Agregar un video

Hacen falta cuatro archivos. Trabaja con el original fuera del repositorio y no lo subas. Este ejemplo es para uno vertical; `nombre` va en minúsculas y sin espacios.

```bash
O=/ruta/original.mp4; N=ed-nombre
C="-colorspace bt709 -color_primaries bt709 -color_trc bt709 -movflags +faststart"
# 1. Copia normal: 720x1280, H.264, con sonido
ffmpeg -y -i "$O" -vf "scale=720:1280:flags=lanczos,setsar=1" -c:v libx264 -preset slow -crf 23 -maxrate 3M -bufsize 6M -pix_fmt yuv420p $C -c:a aac -ac 2 -b:a 128k $N.mp4
# 2. Copia Full HD: 1080x1920, AV1. La usan los equipos que la reproducen con fluidez
ffmpeg -y -i "$O" -vf "scale=1080:1920:flags=lanczos,setsar=1" -c:v libsvtav1 -preset 8 -crf 34 -g 240 -pix_fmt yuv420p10le $C -c:a aac -ac 2 -b:a 128k $N-hd.mp4
# 3. Resumen sin sonido de unos 12 segundos, para la tarjeta. Elige 6 a 9 momentos buenos (inicio y duración)
ffmpeg -y -i "$O" -an -vf "select='between(t,0.3,1.9)+between(t,8.2,9.5)+between(t,13.2,14.6)',setpts=N/FRAME_RATE/TB,scale=540:960:flags=lanczos,setsar=1" -c:v libx264 -crf 27 -maxrate 1400k -bufsize 2800k -pix_fmt yuv420p $C $N-ligero.mp4
# 4. Portada: un cuadro llamativo, sin texto a medias
ffmpeg -y -ss 1.6 -i "$O" -frames:v 1 -vf "scale=720:1280:flags=lanczos" -c:v libwebp -quality 78 $N-ligero.webp
```

Para uno horizontal: 1280x720 la normal, 1920x1080 la Full HD, 1280x720 el resumen y 1600x900 la portada.

Luego agrega su línea en `V`, después del último vertical y antes del horizontal:

```js
 {t:'Título',en:'Animated documentary',es:'Documental animado',src:'ed-nombre.mp4',hd:'ed-nombre-hd.mp4',lite:'ed-nombre-ligero',snd:1},
```

`snd:1` es que tiene sonido. Para uno horizontal agrega `wide:1`.

## Agregar un diseño

Imágenes en WebP y proporción 4:5:
- `nombre.webp` (1280x1600) y `nombre-m.webp` (900x1125): el diseño terminado.
- `nombre-antes.webp` (1080x1350) y `nombre-antes-m.webp` (900x1125): la foto del producto sin editar.
- `nombre-armado.mp4` (720x900, H.264) y `nombre-previa.webp` (540x675): el video de cómo se armó y su portada.

```js
 {t:'Marca',en:'Style',es:'Estilo',img:'nombre',before:'nombre-antes',mk:'nombre-armado.mp4',pv:'nombre-previa'},
```

- `at:44` cambia dónde empieza el deslizador, en %. `sr:1` lo manda a la fila de la serie, que es de tres.
- En `const LQ` cada imagen tiene una miniatura borrosa que se ve mientras carga: `convert nombre.webp -resize 20x -strip -quality 30 webp:- | base64 -w0`, con `data:image/webp;base64,` delante.
- Si la foto pide nombrar a su autor (CC BY), el crédito va en el pie de página, no debajo del diseño.

## Antes de subir

Abre `index.html` en Chromium con Playwright y comprueba:
1. En 390, 820 y 1440 px de ancho, en español y en inglés: sin errores y sin que la página se salga a los lados.
2. Que abren todas las secciones y que lo que cambiaste se ve bien en una captura de computadora y otra de teléfono.
3. Si tocaste un video: que se reproduce al abrirlo y que su resumen corre al pasar el ratón.

Después de subir, abre la página real y confirma que el cambio salió. Si Jeff ve la versión vieja, que recargue con Ctrl + F5.

## Límites

- GitHub no acepta archivos de más de 100 MB y la página completa debe pesar menos de 1 GB. Hoy pesa unos 280 MB.
- Cada versión de un video queda guardada en el historial, así que sube los pesados una sola vez, ya listos.

## Archivos de trabajo

Los diseños en alta calidad, sus capas, la música y las versiones anteriores están en `respaldo-portafolio`, un repositorio **privado** de la misma cuenta. Su `README.md` dice qué hay en cada carpeta.

- Hace falta solo para rehacer un diseño. Para textos, orden, enlaces o videos nuevos basta con este repositorio.
- Si no está en la sesión, agrégalo o pídele a Jeff que lo elija al abrir el chat.
- Pesa alrededor de 1 GB. Baja solo la carpeta que necesites:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/jeffcardenas/respaldo-portafolio /home/user/respaldo-portafolio
cd /home/user/respaldo-portafolio && git sparse-checkout set --no-cone "/README.md" "/2 Archivos de trabajo/nescafe/"
```

- De allí a aquí solo pasa la pieza terminada. Nunca copies originales ni capas a este repositorio, porque es público.
- Si haces un diseño nuevo, guarda sus archivos de trabajo allá.
