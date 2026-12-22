<p align="center">
  <img src="part-viewer.svg" width="112" alt="Part View">
</p>

<h1 align="center">Part View</h1>

<p align="center">STL, 3MF, STEP and IGES models in 3D: their parts, sizes, volume, and an STL or 3MF of them</p>

STL, 3MF, STEP and IGES viewer for Linux, Windows and macOS: the parts of a model in 3D (turn, slide, zoom, a
view cube), each part shown or hidden and selected, the sizes, volume and surface, a
wireframe, faces painted, the parts written as one binary STL or a 3MF (a STEP or IGES of a
CAD program converted for a slicer), the view as a PNG. React +
TypeScript in the browser with its own small WebGL (no 3-D library), a small Node.js server
(fastify) on localhost that opens the files given, packaged as a `.deb`, an AppImage and a
Windows installer and zip, each with a bundled Node.js, the same way as FITS View and CAD
View.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/Part-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `part-viewer-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu; "Open with" of `.stl`, `.3mf`, `.step` and `.iges`. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `part-viewer-<version>-win64.zip` | unzip anywhere, run `part-viewer.exe` |
| Debian, Ubuntu | `part-viewer_<version>_amd64.deb` | `sudo apt install ./part-viewer_<version>_amd64.deb`; the menu entry, `part-viewer` on the command line |
| any Linux | `part-viewer-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `part-viewer-<version>-macos-arm64.zip` | Part View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The manual as PDF:
[Part-View-manual.pdf](https://github.com/ArkadiuszRaj/Part-View-release/releases/latest/download/Part-View-manual.pdf),
[Part-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/Part-View-release/releases/latest/download/Part-View-podrecznik.pdf).

## Updates

Part View looks for a newer release by itself and offers it at the bottom right: **Upgrade** fetches it, checks it against the SHA-256 of the release and installs it, **Start the new version** opens the same files in it. **Later** and **Skip this version** keep it as it is. The server fetches it, not the browser (it is not in the browser's downloads). On Windows the installer can replace the files only once the application is closed, so right after the fetch it closes (its other windows too, asked if open), runs `setup.exe /S` and opens the new version; its steps in `%LOCALAPPDATA%\part-viewer\part-viewer-upgrade.log`.

## Running it

```sh
part-viewer model.stl           # opens the browser on the model
part-viewer --app parts/        # a folder: its .stl and .3mf files, in a window of its own
part-viewer                     # opens the browser; files are opened from the page (or dropped on it)
part-viewer model.3mf --no-open # only the server: open the printed address yourself
```

## Using it

The manual, with its pictures, is in the program (**Help › Manual**, F1) and here:
docs/manual.md (Polish: docs/podrecznik.md).

![The window of Part View](img/window.png)

The window follows the interface manifest of the family, version 2.1
([in View-Shell](https://github.com/ArkadiuszRaj/View-Shell/blob/main/docs/manifest-interfejsu.md)):
every command is in the menu, the toolbar, the keys and the panels are short ways to the same
commands, and it works by finger as by mouse.
The shared code of the window (`src/view-shell/shell/`) and of the update
(`src/view-shell/upgrade/`) is the git submodule `src/view-shell` (the View-Shell repository)
and is not changed here: fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`; its `*.test.ts` run with `npm test`);
after a clone `git submodule update --init` (make does it). The interface manifest is there
too, `src/view-shell/docs/manifest-interfejsu.md`.

- **The menu bar**: **File** (Open… Ctrl+O, Opened ▸, Next / Previous file PageDown / PageUp,
  Save 3MF… Ctrl+S, Save STL…, Save PNG…), **Edit** (Undo / Redo painting Ctrl+Z / Ctrl+Y or Ctrl+Shift+Z,
  Paint P, Paint whole objects, Clear the part's colours, Clear all colours, Hide the part H,
  Show every part, Select none Esc), **View** (Fit F, Wireframe W, Grid G, Axes A, Panels ▸,
  Theme ▸, Language ▸, Full screen), **Help** (Manual F1, Keyboard shortcuts, About); the name
  of the model on the right. A greyed item says why. A narrow window folds the menus into ☰.
- **The toolbar** (a model open): open, save 3MF · undo, redo · fit · wireframe, grid, axes;
  what does not fit goes to ».
- **Opening**: STL (binary or ASCII), 3MF (the objects of the build with their colours and the
  colours of their faces; Bambu's and Orca's assemblies too), STEP and IGES (the solids of a
  CAD program, meshed by OpenCascade, loaded with the first such file, fine enough for a
  slicer); several files: File › Opened, the Files panel, the status bar. **Saving**: the parts
  shown as a 3MF (their colours and face colours; a part painted whole in one colour as its
  own colour), as one binary STL, the view as a PNG.
- **The view**: drag (one finger) turns, the right button, Shift + drag or two fingers slide,
  the wheel or a pinch zooms, a double click or a double tap fits; the cube in the corner turns
  the view to a face, an edge or a corner.
- **The rail** (right): **Parts** (shown or hidden, one selected, a filter over a long list,
  Paint in its head), **Info** (the box in mm, volume, surface, triangles), **Files**, **View**
  (wireframe, grid, axes), **Help** (the manual). Below 900 px the panel lies over the model.
- **Painting** (P): a tap or a click on a face gives it the colour of the tool row (the
  built-in set, a JSON file of colours or a HotDeck's spools); Whole objects or Shift+click: a
  whole object; Edit › Undo takes it back.
- **The status bar**: the file of those opened (a choice), the model, its size, the triangles,
  the part selected, painting; an error in red with ✕.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences: its THIRD-PARTY-NOTICES.

STEP and IGES are read by [occt-import-js](https://github.com/kovacsv/occt-import-js),
Open CASCADE Technology compiled to WebAssembly, LGPL-2.1: its source is at that address. It is
a file of its own in a package (`dist/client/assets/occt-import-js-*.js` and `*.wasm`), which
the LGPL lets you replace with a build of your own; the freeware licence does not restrict that.

