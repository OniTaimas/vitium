<p align="center">
  <img src="docs/banner.png" alt="Vitium" width="820">
</p>

<p align="center">
  Programa gratis para hacer glitch, datamosh y efectos visuales en tiempo real, en Windows. Hecho por <b>OniTaimas</b>.<br>
  Free Windows app for real-time glitch, datamosh and visual effects. Made by <b>OniTaimas</b>.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Descargar / Download</b></a> · <a href="#español">Español</a> · <a href="#english">English</a>
</p>

<p align="center">
  <img src="docs/demo.gif" alt="Vitium funcionando / Vitium in action" width="640">
</p>

## Capturas / Screenshots

| | |
|---|---|
| ![Editor](docs/screenshots/01-editor.jpg) | ![Efectos / Effects](docs/screenshots/02-efectos.jpg) |
| El editor con un preset cargado / The editor with a preset loaded | La galería de efectos / The effects gallery |
| ![Datamosh](docs/screenshots/03-datamosh.jpg) | ![Antes y después / Before and after](docs/screenshots/04-antes-despues.jpg) |
| Datamosh | Antes y después (tecla C) / Before and after (C key) |
| ![Ritmo / Rhythm](docs/screenshots/05-ritmo.jpg) | ![Exportar / Export](docs/screenshots/06-exportar.jpg) |
| Audio, BPM y MIDI / Audio, BPM and MIDI | Exportar / Export |

![Ajustes / Settings](docs/screenshots/07-ajustes.jpg)

### Temas / Themes

<p align="center">
  <img src="docs/themes.gif" alt="Temas de Vitium / Vitium themes" width="640">
</p>

![Temas / Themes](docs/screenshots/08-temas.jpg)

![Galería de temas / Theme gallery](docs/screenshots/09-ajustes-temas.jpg)

Fila superior: XP Blue, XP Olive y XP Silver. Fila inferior: Seven Glass, Ten Dark y Ten Light. Se eligen en Ajustes. / Top row: XP Blue, XP Olive and XP Silver. Bottom row: Seven Glass, Ten Dark and Ten Light. Pick them in Settings.

<p align="center"><sub>Las capturas muestran la interfaz en español; también se puede usar en inglés. / Screenshots show the Spanish interface; English is also available.</sub></p>

---

<a id="español"></a>
## Español

### Qué es

Vitium es un mezclador de efectos visuales que corre en la tarjeta de video. Abres una imagen, un video, un GIF o la webcam, vas apilando efectos y ves el resultado al instante. Funciona sin internet: nada de lo que cargas sale de tu PC.

El nombre viene del latín *vitium*, que significa defecto o falla.

### Qué trae

- 90 efectos: glitch, datamosh, VHS, CRT, pixel sort, dithering, caleidoscopio, generadores y filtros que imitan la salida de video de consolas antiguas
- Datamosh que reacciona al movimiento del video, mosh por canal, optical flow y slit-scan
- Timeline con keyframes, LFO, efectos que siguen la música (detecta el BPM) y control por MIDI
- Máscaras por forma, color, pintadas a mano, por rostro o por persona, y quitar el fondo (todo se calcula en tu equipo)
- Comparar antes y después, deshacer sin límite, presets y favoritos
- Exportar a MP4, WebM, GIF o imagen hasta 4K, con audio
- Cámara virtual para usarlo en OBS, Discord, Zoom o Meet (necesita OBS instalado)
- Varios temas para la interfaz, incluidos XP (azul, oliva y plata), Seven Glass y Ten (oscuro y claro), ajustes de carpetas de salida y de GPU, y menús en español o inglés
- Panel lateral, visor, inspector, timeline y ventanas que puedes agrandar o achicar arrastrando sus bordes

### Instalar

En [Releases](../../releases/latest) hay dos opciones:

- `Vitium-x.y.z-Setup.exe` es el instalador. No pide permisos de administrador y se desinstala desde Configuración > Aplicaciones.
- `Vitium-x.y.z-Portable.zip` no se instala: lo descomprimes y abres `Vitium.exe`. Tus presets y ajustes quedan en la carpeta `data` al lado del programa, así que sirve para llevarlo en un pendrive.

Necesitas Windows 10 u 11 de 64 bits y una tarjeta de video que soporte WebGL2 (casi cualquiera de los últimos diez años).

Como el ejecutable no está firmado, al abrirlo Windows puede mostrar la pantalla azul "Windows protegió su PC" (SmartScreen) con editor desconocido. Es normal en programas gratuitos sin certificado de pago: entra en "Más información" y luego en "Ejecutar de todas formas". En cada release dejo el archivo `SHA256SUMS.txt` por si quieres comprobar que la descarga está intacta.

### Atajos

`Espacio` reproducir o pausar, `C` antes y después, `Ctrl+Z` y `Ctrl+Y` deshacer y rehacer, `Ctrl+E` exportar, `Ctrl+,` ajustes, `H` ocultar el efecto seleccionado, `F1` tutorial.

### Propinas

Vitium es gratis y va a seguir siéndolo. Más adelante voy a poner un link por si alguien quiere apoyar.

### Licencia

Vitium es de OniTaimas (c) 2026. Es freeware: lo puedes usar gratis, también para trabajos comerciales, y lo que hagas con él es tuyo. Lo puedes compartir sin modificarlo, gratis y con los créditos. Lo que no se puede es venderlo ni hacerlo pasar por propio. El detalle está en [LICENSE.txt](LICENSE.txt).

Usa algunos componentes de código abierto (Electron, React, Mediabunny, MediaPipe, gifenc, koffi y fuentes con licencia OFL). La lista está en [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Desarrollo: OniTaimas. Desarrollo asistido y corregido por IA.

---

<a id="english"></a>
## English

### What it is

Vitium is a visual effects mixer that runs on your graphics card. Open an image, a video, a GIF or your webcam, stack effects and see the result instantly. It works offline: nothing you load ever leaves your PC.

The name comes from the Latin word *vitium*, meaning defect or flaw.

### Features

- 90 effects: glitch, datamosh, VHS, CRT, pixel sort, dithering, kaleidoscope, generators and filters that imitate the video output of old consoles
- Datamosh that reacts to the motion in your video, per-channel mosh, optical flow and slit-scan
- Timeline with keyframes, LFOs, effects that follow the music (with BPM detection) and MIDI control
- Masks by shape, by color, hand-painted, by face or by person, plus background removal (all computed on your machine)
- Before and after comparison, unlimited undo, presets and favorites
- Export to MP4, WebM, GIF or images up to 4K, with audio
- Virtual camera for OBS, Discord, Zoom or Meet (requires OBS to be installed)
- Several interface themes, including XP (blue, olive and silver), Seven Glass and Ten (dark and light), settings for output folders and GPU, and menus in English or Spanish
- Side panel, viewer, inspector, timeline and dialogs you can resize by dragging their edges

### Install

[Releases](../../releases/latest) has two options:

- `Vitium-x.y.z-Setup.exe` is the installer. It doesn't need administrator rights and can be removed from Settings > Apps.
- `Vitium-x.y.z-Portable.zip` doesn't need installing: unzip it and open `Vitium.exe`. Your presets and settings stay in the `data` folder next to the program, so you can carry it on a USB drive.

You need Windows 10 or 11 (64-bit) and a graphics card with WebGL2 support (almost any from the last ten years).

Since the executable isn't code-signed, Windows may show the blue "Windows protected your PC" screen (SmartScreen) with an unknown publisher. This is normal for free programs without a paid certificate: click "More info" and then "Run anyway". Every release includes `SHA256SUMS.txt` in case you want to check that your download is intact.

### Shortcuts

`Space` play or pause, `C` before and after, `Ctrl+Z` and `Ctrl+Y` undo and redo, `Ctrl+E` export, `Ctrl+,` settings, `H` hide the selected effect, `F1` tutorial.

### Tips

Vitium is free and will stay free. I'll add a link later for anyone who wants to support it.

### License

Vitium belongs to OniTaimas (c) 2026. It's freeware: you can use it for free, including for commercial work, and whatever you make with it is yours. You can share it unmodified, for free and with the credits. You can't sell it or pass it off as your own. Details in [LICENSE.txt](LICENSE.txt).

It uses some open source components (Electron, React, Mediabunny, MediaPipe, gifenc, koffi and OFL-licensed fonts). The list is in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Development: OniTaimas. AI-assisted and AI-reviewed development.
