# GeoTV

Reproductor IPTV para TV/desktop, hecho en HTML/JS puro con [hls.js](https://github.com/video-dev/hls.js).

## Estructura

```
index.html            -> la app completa (una sola página, sin build step)
server/
  audio-transcode-proxy.js  -> proxy Node.js opcional para arreglar audio mudo
  package.json
```

## Problema que resuelve el proxy: audio mudo en series/canales multi-idioma

Algunas señales IPTV traen el audio en **AC-3 / E-AC-3 (Dolby Digital)**. La
mayoría de navegadores desktop (Chrome, Firefox) **no pueden decodificar ese
códec vía MediaSource (MSE)**: el video se reproduce, pero el audio se queda
mudo sin ningún error visible. Xbox y Safari sí lo soportan de forma nativa
(tienen decodificador de hardware/sistema para Dolby Digital), por eso el
mismo stream puede sonar en un dispositivo y estar mudo en otro.

`index.html` ya intenta lo siguiente, en este orden, cuando detecta el
problema:

1. Si el stream ofrece **otra pista de audio** (otro idioma) en un códec sí
   compatible, cambia a esa automáticamente.
2. Si no hay otra pista y el usuario configuró un **proxy de audio** (ver
   abajo) en Ajustes > Reproducción, reintenta la misma señal a través del
   proxy, que transcodifica el audio AC-3/E-AC-3 a AAC al vuelo (el video se
   copia tal cual, sin recodificar, así que no hay pérdida de calidad ni
   costo extra de CPU en video).
3. Si nada de eso funciona, muestra un mensaje explícito en pantalla en vez
   de dejar la señal muda sin avisar.

## Levantar el proxy de audio

Requiere Node.js 18+ y `ffmpeg` instalado en el servidor (`ffmpeg -version`
debe funcionar).

```bash
cd server
npm install
npm start
# Proxy escuchando en http://localhost:8088
```

Luego, en la app (`index.html`), Ajustes > Reproducción > **Proxy de audio**,
pon la URL del proxy (ej. `http://tu-servidor:8088`, sin `/hls` ni barra
final).

> El proxy transcodifica **todo** lo que pasa por él, siempre — es la versión
> simple. Si se quiere optimizar CPU del servidor, se puede añadir detección
> de códec con `ffprobe` para solo tocar streams que realmente traigan
> AC-3/E-AC-3.

## Desarrollo

`index.html` no tiene build step: es HTML/CSS/JS plano, se abre directo o se
sirve con cualquier servidor estático (nginx, GitHub Pages, etc). El proxy sí
necesita correr en un servidor con Node.js + ffmpeg (GitHub Pages no sirve
para esto, solo para el `index.html` estático).

## Desplegar en GitHub Pages

`index.html` se puede publicar directo en GitHub Pages (gratis):

1. Settings > Pages > Source: "Deploy from a branch" > rama `main`, carpeta `/ (root)`.
2. GitHub te da una URL tipo `https://tu-usuario.github.io/geotv/`.

El proxy de audio **no** va en Pages — hay que correrlo aparte (VPS, Render,
Railway, Fly.io, etc.) con dos requisitos:

- **HTTPS**: Pages sirve todo por `https://`, así que si el proxy responde
  por `http://` el navegador bloquea la petición por contenido mixto. Casi
  todos los servicios anteriores dan HTTPS automático con su propio dominio.
- **CORS**: el proxy ya manda los headers necesarios (`app.use(cors())`) para
  aceptar peticiones desde el dominio de Pages, que es distinto al del proxy.

Una vez arriba, en la app: Ajustes > Reproducción > Proxy de audio, pon la
URL `https://` de donde quedó el proxy.

## Alternativa sin servidor: reparar audio con WASM (recomendado para uso personal)

Para series/películas (VOD, archivos directos .mp4/.mkv/.avi) hay una
segunda vía que **no necesita ningún servidor**: `index.html` incluye un
"reparador de audio" que corre `ffmpeg` compilado a WebAssembly, directo en
el navegador del usuario. Es exactamente lo mismo que hace VLC internamente
(mismo motor, ffmpeg/libav), pero sin instalar nada.

Cómo funciona:

1. Unos segundos después de iniciar cualquier reproducción directa (no TV en
   vivo), la app "escucha" con Web Audio API si realmente hay sonido.
2. Si detecta silencio total, muestra un banner con el botón **Reparar
   audio** (nunca se dispara solo, siempre pide confirmación).
3. Al aceptar, descarga el episodio completo, lo transcodifica en el propio
   navegador (video intacto con `-c:v copy`, audio a AAC con `-c:a aac`), y
   reemplaza la reproducción por la versión ya reparada.

Limitaciones a tener en cuenta:

- **Solo VOD, no en vivo**: no se puede transcodificar una señal de TV en
  vivo que no tiene fin. Para canales en vivo con audio no compatible, la
  única opción es el proxy de servidor de la sección anterior.
- **No es progresivo**: hay que esperar a que se descargue y procese el
  episodio completo antes de que arranque reparado. El tiempo depende del
  tamaño del archivo y la CPU del dispositivo.
- Usa el core de un solo hilo de `ffmpeg.wasm` (no el `-mt` multi-hilo) a
  propósito, porque el multi-hilo requiere headers `Cross-Origin-Opener-Policy`
  / `Cross-Origin-Embedder-Policy` que GitHub Pages no permite configurar.
  Es más lento, pero funciona sin configuración extra en cualquier hosting
  estático.


