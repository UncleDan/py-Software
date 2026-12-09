# py-Software

**Progetti dei launcher portatili di py-PenPack, uno per programma.**
*py-PenPack portable launcher projects, one per program.*

[Italiano](#italiano) · [English](#english)

---

## Italiano

py-Software contiene i progetti dei launcher di
[py-PenPack](https://sourceforge.net/projects/py-penpack/files/): launcher
portatili nello stile di winPenPack, che avviano un programma tenendo
impostazioni, profilo e dati nella propria cartella (`User\`, `Documents\`,
`Downloads\`), senza installazione. I launcher si compilano con
[py-Launcher](https://github.com/UncleDan/py-Launcher), clone Python di
X-Launcher 1.5.4.

### Contenuto

Una cartella `py-<Nome>\` per programma (per esempio `py-Firefox\`,
`py-VideoLAN\`):

| File | Contenuto |
|---|---|
| `py-<Nome>.ini` | INI del launcher: come rendere portatile il programma (di solito partendo dall'INI winPenPack `X-<Nome>`) |
| `build.ini` | impostazioni di build, non distribuite: programma incluso o no nello zip (`WithBin`), icona libera (`FreeGraphics`), programma scaricato al primo avvio (`BuildMozilla`, `BuildLazarus`) |
| `graphics\` | icona (`x-icon.ico`) ed eventuale splash (`x-splash.jpg`) |
| `files\`, `ReadMe\` | facoltativi: file copiato all'avvio (`x-default`) e note aggiunte al pacchetto |

Il programma **non** è mai nel repository: `Bin\` resta fuori.

### Compilare un launcher

Con py-Launcher clonato accanto a questo repository (Windows 10/11 e Python
3.14 a 64 bit):

```bat
cd py-Launcher
build_custom.bat ..\py-Software\py-<Nome>\
```

Crea in `dist\custom\` il launcher, lo zip di distribuzione e lo zip dei
sorgenti. Per creare un progetto nuovo, preparare il programma e scegliere cosa
includere vedi
[CUSTOM_BUILD.md](https://github.com/UncleDan/py-Launcher/blob/main/CUSTOM_BUILD.md).

### Pacchetti

I pacchetti pronti sono su
[SourceForge](https://sourceforge.net/projects/py-penpack/files/), in
`py-Software/py-<Nome>/`. A seconda della licenza contengono il programma
oppure solo il launcher; alcuni programmi (per esempio Firefox, Thunderbird e
Lazarus) vengono scaricati dal sito ufficiale al primo avvio.

### Contribuire

Ogni programma ha il proprio branch, creato da `main` (per esempio `firefox`,
`winscp`), che entra in `main` con una pull request.

### Licenze

- py-Launcher è distribuito con licenza GNU GPL v2. Ogni programma mantiene la
  propria licenza, indicata in `[Group] License` nell'INI e in
  `ReadMe\release.txt` del pacchetto.
- Basato sul lavoro del progetto [winPenPack](http://www.winpenpack.com/)
  (Danilo Leggieri, Gabriele Tittonel e winPenPack Development Team). Non è un
  prodotto ufficiale di winPenPack.

---

## English

py-Software holds the launcher projects of
[py-PenPack](https://sourceforge.net/projects/py-penpack/files/):
winPenPack-style portable launchers that start a program keeping settings,
profile and data in their own folder (`User\`, `Documents\`, `Downloads\`),
without installing anything. The launchers are built with
[py-Launcher](https://github.com/UncleDan/py-Launcher), a Python clone of
X-Launcher 1.5.4.

### Contents

One `py-<Name>\` folder per program (for example `py-Firefox\`,
`py-VideoLAN\`):

| File | Content |
|---|---|
| `py-<Name>.ini` | launcher INI: how to make the program portable (usually starting from the winPenPack `X-<Name>` INI) |
| `build.ini` | build settings, not distributed: program included in the zip or not (`WithBin`), free icon (`FreeGraphics`), program downloaded on first start (`BuildMozilla`, `BuildLazarus`) |
| `graphics\` | icon (`x-icon.ico`) and optional splash (`x-splash.jpg`) |
| `files\`, `ReadMe\` | optional: file copied on start (`x-default`) and notes added to the package |

The program is **never** in the repository: `Bin\` stays out.

### Building a launcher

With py-Launcher cloned next to this repository (64-bit Windows 10/11 and
Python 3.14):

```bat
cd py-Launcher
build_custom.bat ..\py-Software\py-<Name>\
```

It creates the launcher, the distribution zip and the source zip in
`dist\custom\`. To create a new project, prepare the program and choose what to
include, see
[CUSTOM_BUILD.en.md](https://github.com/UncleDan/py-Launcher/blob/main/CUSTOM_BUILD.en.md).

### Packages

Ready-made packages are on
[SourceForge](https://sourceforge.net/projects/py-penpack/files/), in
`py-Software/py-<Name>/`. Depending on the licence they contain the program or
the launcher only; some programs (for example Firefox, Thunderbird and Lazarus)
are downloaded from the official site on first start.

### Contributing

Each program has its own branch, created from `main` (for example `firefox`,
`winscp`), merged into `main` with a pull request.

### Licences

- py-Launcher is released under the GNU GPL v2. Each program keeps its own
  licence, stated in `[Group] License` in the INI and in the package's
  `ReadMe\release.txt`.
- Based on the work of the [winPenPack](http://www.winpenpack.com/) project
  (Danilo Leggieri, Gabriele Tittonel and winPenPack Development Team). Not an
  official winPenPack product.
