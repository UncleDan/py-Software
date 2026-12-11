# py-Software

<p align="center"><b>Programmi portatili per Windows 10/11 a 64 bit</b><br>
<i>Portable programs for 64-bit Windows 10/11</i></p>

<table align="center">
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-PortaPack"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/azzurro_py-PortaPack.svg" width="80" alt="py-PortaPack"><br><b>py-PortaPack</b></a><br>la suite portabile e il suo menu, clone Python del menu di winPenPack<br><i>the portable suite and its menu, a Python clone of the winPenPack menu</i></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-Launch"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/verde_O.svg" width="80" alt="py-Launch"><br><b>py-Launch</b></a><br>il launcher che rende portatile un programma<br><i>the launcher that makes a program portable</i></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-Software"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/arancio_B.svg" width="80" alt="py-Software"><br><b>py-Software</b></a><br>i progetti dei launcher, uno per programma<br><i>launcher projects, one per program</i></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-MultiPack"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/blu_S.svg" width="80" alt="py-MultiPack"><br><b>py-MultiPack</b></a><br>avvia insieme più suite, con o senza unità virtuali<br><i>starts several suites together, with or without virtual drives</i></td>
    <td align="center" valign="top" width="20%"><a href="https://sourceforge.net/projects/py-portapack/files/"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/rosso_D.svg" width="80" alt="Download"><br><b>Download</b></a><br>i pacchetti pronti su SourceForge<br><i>ready-made packages on SourceForge</i></td>
  </tr>
</table>

Ogni programma si avvia da una sua cartella, anche su una chiavetta USB, e tiene
lì impostazioni, profilo e dati, senza installazione. I launcher `py-<Nome>.exe`
sono compilati con py-Launch, clone Python di X-Launcher 1.5.4;
py-PortaPack Menu, clone Python del menu di winPenPack, li raccoglie e li avvia;
py-MultiPack avvia insieme più suite tenute una accanto all'altra.

*Each program starts from its own folder, even on a USB stick, and keeps its
settings, profile and data there, without installation. The `py-<Name>.exe`
launchers are built with py-Launch, a Python clone of X-Launcher 1.5.4;
py-PortaPack Menu, a Python clone of the winPenPack menu, gathers and starts
them; py-MultiPack starts several side-by-side suites together.*

> py-Launch e py-PortaPack sono cloni Python indipendenti di X-Launcher e del
> menu di winPenPack (winPenPack Net Menu), basati sul lavoro del progetto
> [winPenPack](http://www.winpenpack.com/) (Danilo Leggieri, Gabriele
> Tittonel, Roberto Bragaglia e winPenPack Development Team). Non sono prodotti
> ufficiali di winPenPack. Codice scritto con l'assistenza di un'IA (Claude) e
> verificato con test automatici.
>
> *py-Launch and py-PortaPack are independent Python clones of X-Launcher and
> of the winPenPack menu (winPenPack Net Menu), based on the work of the
> winPenPack project. They are not official winPenPack products. Code written
> with the help of an AI (Claude) and checked with automated tests.*

---

**py-Software** — *Modular portable application packages.*
I progetti dei launcher di py-PortaPack, uno per programma.
*py-PortaPack launcher projects, one per program.*

[Italiano](#italiano) · [English](#english)

---

## Italiano

### Contenuto

Una cartella `py-<Nome>\` per programma (per esempio `py-Firefox\`,
`py-VideoLAN\`):

| File | Contenuto |
|---|---|
| `py-<Nome>.ini` | INI del launcher: come rendere portatile il programma (di solito partendo dall'INI winPenPack `X-<Nome>`) |
| `build.ini` | impostazioni di build, non distribuite: programma incluso o no nello zip (`WithBin`), icona libera (`FreeGraphics`), programma scaricato al primo avvio (`Download` e la ricetta `[Download]`) |
| `graphics\` | icona (`x-icon.ico`) ed eventuale splash (`x-splash.jpg`) |
| `files\`, `ReadMe\` | facoltativi: file copiato all'avvio (`x-default`) e note aggiunte al pacchetto |

Il programma **non** è mai nel repository: `Bin\` resta fuori.

### Compilare un launcher

Con py-Launch clonato accanto a questo repository (Windows 10/11 e Python
3.14 a 64 bit):

```bat
cd py-Launch
build_custom.bat ..\py-Software\py-<Nome>\ --out dist\py-Software\py-<Nome>
```

Crea nella cartella indicata il launcher, lo zip di distribuzione e lo zip dei
sorgenti, con la stessa struttura dei file su SourceForge. Per creare un
progetto nuovo, preparare il programma e scegliere cosa includere vedi
[CUSTOM_BUILD.md](https://github.com/pyportapack/py-Launch/blob/main/CUSTOM_BUILD.md).

### Pacchetti

I pacchetti pronti sono su
[SourceForge](https://sourceforge.net/projects/py-portapack/files/), in
`py-Software/py-<Nome>/`. A seconda della licenza contengono il programma
oppure solo il launcher; alcuni programmi (per esempio Firefox, Thunderbird e
Lazarus) vengono scaricati dal sito ufficiale al primo avvio.

### Contribuire

Ogni programma ha il proprio branch, creato da `main` (per esempio `firefox`,
`winscp`), che entra in `main` con una pull request.

### Licenze

py-Launch è distribuito con licenza GNU GPL v2. Ogni programma mantiene la
propria licenza, indicata in `[Group] License` nell'INI e in
`ReadMe\release.txt` del pacchetto.

---

## English

### Contents

One `py-<Name>\` folder per program (for example `py-Firefox\`,
`py-VideoLAN\`):

| File | Content |
|---|---|
| `py-<Name>.ini` | launcher INI: how to make the program portable (usually starting from the winPenPack `X-<Name>` INI) |
| `build.ini` | build settings, not distributed: program included in the zip or not (`WithBin`), free icon (`FreeGraphics`), program downloaded on first start (`Download` and the `[Download]` recipe) |
| `graphics\` | icon (`x-icon.ico`) and optional splash (`x-splash.jpg`) |
| `files\`, `ReadMe\` | optional: file copied on start (`x-default`) and notes added to the package |

The program is **never** in the repository: `Bin\` stays out.

### Building a launcher

With py-Launch cloned next to this repository (64-bit Windows 10/11 and
Python 3.14):

```bat
cd py-Launch
build_custom.bat ..\py-Software\py-<Name>\ --out dist\py-Software\py-<Name>
```

It creates the launcher, the distribution zip and the source zip in the given
folder, with the same layout as the files on SourceForge. To create a new
project, prepare the program and choose what to include, see
[CUSTOM_BUILD.en.md](https://github.com/pyportapack/py-Launch/blob/main/CUSTOM_BUILD.en.md).

### Packages

Ready-made packages are on
[SourceForge](https://sourceforge.net/projects/py-portapack/files/), in
`py-Software/py-<Name>/`. Depending on the licence they contain the program or
the launcher only; some programs (for example Firefox, Thunderbird and Lazarus)
are downloaded from the official site on first start.

### Contributing

Each program has its own branch, created from `main` (for example `firefox`,
`winscp`), merged into `main` with a pull request.

### Licences

py-Launch is released under the GNU GPL v2. Each program keeps its own
licence, stated in `[Group] License` in the INI and in the package's
`ReadMe\release.txt`.
