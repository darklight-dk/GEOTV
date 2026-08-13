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
