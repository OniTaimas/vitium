<p align="center">
  <img src="docs/banner.jpg" alt="Vitium" width="820">
</p>

<p align="center">
  Programa gratis para hacer glitch, datamosh y efectos visuales en tiempo real, en Windows.<br>
  Hecho por <b>OniTaimas</b>.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Descargar</b></a> · <a href="#english">English</a>
</p>

<p align="center">
  <img src="docs/demo.gif" alt="Vitium funcionando" width="640">
</p>

## Qué es

Vitium es un mezclador de efectos visuales que corre en la tarjeta de video. Abres una imagen, un video, un GIF o la webcam, vas apilando efectos y ves el resultado al instante. Funciona sin internet: nada de lo que cargas sale de tu PC.

El nombre viene del latín *vitium*, que significa defecto o falla.

## Qué trae

- 90 efectos: glitch, datamosh, VHS, CRT, pixel sort, dithering, caleidoscopio, generadores y filtros que imitan la salida de video de consolas antiguas
- Datamosh que reacciona al movimiento del video, mosh por canal, optical flow y slit-scan
- Timeline con keyframes, LFO, efectos que siguen la música (detecta el BPM) y control por MIDI
- Máscaras por forma, color, pintadas a mano, por rostro o por persona, y quitar el fondo (todo se calcula en tu equipo)
- Comparar antes y después, deshacer sin límite, presets y favoritos
- Exportar a MP4, WebM, GIF o imagen hasta 4K, con audio
- Cámara virtual para usarlo en OBS, Discord, Zoom o Meet (necesita OBS instalado)
- Varios temas para la interfaz, ajustes de carpetas de salida y de GPU, y menús en español o inglés

## Capturas

| | |
|---|---|
| ![Editor](docs/screenshots/01-editor.jpg) | ![Efectos](docs/screenshots/02-efectos.jpg) |
| El editor con un preset cargado | La galería de efectos |
| ![Datamosh](docs/screenshots/03-datamosh.jpg) | ![Antes y después](docs/screenshots/04-antes-despues.jpg) |
| Datamosh | Antes y después (tecla C) |
| ![Ritmo](docs/screenshots/05-ritmo.jpg) | ![Exportar](docs/screenshots/06-exportar.jpg) |
| Audio, BPM y MIDI | Exportar |

![Ajustes](docs/screenshots/07-ajustes.jpg)

## Instalar

En [Releases](../../releases/latest) hay dos opciones:

- `Vitium-x.y.z-Setup.exe` es el instalador. No pide permisos de administrador y se desinstala desde Configuración > Aplicaciones.
- `Vitium-x.y.z-Portable.zip` no se instala: lo descomprimes y abres `Vitium.exe`. Tus presets y ajustes quedan en la carpeta `data` al lado del programa, así que sirve para llevarlo en un pendrive.

Necesitas Windows 10 u 11 de 64 bits y una tarjeta de video que soporte WebGL2 (casi cualquiera de los últimos diez años).

Como el ejecutable no está firmado, Windows puede mostrar un aviso de "editor desconocido". Si te pasa, entra en "Más información" y luego "Ejecutar de todas formas". En cada release dejo el archivo `SHA256SUMS.txt` por si quieres comprobar que la descarga está intacta.

## Atajos

`Espacio` reproducir o pausar, `C` antes y después, `Ctrl+Z` y `Ctrl+Y` deshacer y rehacer, `Ctrl+E` exportar, `Ctrl+,` ajustes, `H` ocultar el efecto seleccionado, `F1` tutorial.

## Propinas

Vitium es gratis y va a seguir siéndolo. Más adelante voy a poner un link por si alguien quiere apoyar.

## Licencia

Vitium es de OniTaimas (c) 2026. Es freeware: lo puedes usar gratis, también para trabajos comerciales, y lo que hagas con él es tuyo. Lo puedes compartir sin modificarlo, gratis y con los créditos. Lo que no se puede es venderlo ni hacerlo pasar por propio. El detalle está en [LICENSE.txt](LICENSE.txt).

Usa algunos componentes de código abierto (Electron, React, Mediabunny, MediaPipe, gifenc, koffi y fuentes con licencia OFL). La lista está en [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

<a id="english"></a>
## English

Vitium is a free Windows app for real-time glitch, datamosh and visual effects, made by OniTaimas. Load an image, a video, a GIF or your webcam, stack effects and see the result live. It runs offline on your GPU.

It has 90 effects, keyframes, LFOs, audio-reactive modulation with BPM detection, MIDI, masks with local face and person detection, export to MP4, WebM, GIF and images up to 4K, and a virtual camera for OBS, Discord, Zoom or Meet. The interface is available in English and Spanish.

Get the installer or the portable zip from [Releases](../../releases/latest). You need Windows 10 or 11 (64-bit) and a GPU with WebGL2 support. Since the executable isn't code-signed, Windows may warn about an unknown publisher; click "More info" and then "Run anyway". Each release includes `SHA256SUMS.txt` if you want to verify the download.

Vitium is freeware, (c) 2026 OniTaimas. Free for personal and commercial use. See [LICENSE.txt](LICENSE.txt) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
