<p align="center">
  <img src="assets/candy-candy-is-here.png" alt="Candy Candy is here! The local-first whiteboard for technical diagrams. Version 1.6.0 for Windows." width="100%">
</p>

<h1 align="center">Candy Candy</h1>

<p align="center">
  A local-first whiteboard for technical diagrams.<br>
  Draw your architecture, connect everything, keep it on your machine.
</p>

<p align="center">
  <a href="https://github.com/noussommesastra-tech/candy-candy/releases/latest"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="docs/user-manual/">User's manual</a>
  &nbsp;·&nbsp;
  <a href="docs/brand-book/">Brand Book</a>
  &nbsp;·&nbsp;
  <a href="brand/">Logo kit</a>
</p>

---

## What it is

Candy Candy is a desktop app for drawing application architectures, servers, databases, networks,
workflows and folder structures on an infinite canvas. Everything is saved on your computer: there is
no cloud and no account.

- **Infinite canvas** with pan, zoom, minimap, grid and alignment guides.
- **Connectors that stay attached** when you move, resize or group what they join, with labels on the line.
- **Shapes, polygons, freehand drawing, text, images and technical icons.**
- **Folder trees**: import a folder from disk and get its hierarchy as a diagram.
- **Groups, layers, lock and hide**, with full undo and redo.
- **Export** to PNG, SVG and vector PDF, or to a `.candy` project file you can share and reopen.
- **Light and dark themes.**
- **Claude connector (MCP)**: the installer includes a local MCP server so Claude can draw and edit diagrams in the app.
- **Built-in updater**: point it at a folder or an https address and it downloads and verifies new versions.

The interface is in Spanish. The user's manual is available in Spanish, English, Italian, French and Arabic.

<p align="center">
  <img src="assets/screenshot-editor.jpg" alt="The editor: a platform architecture diagram with shapes, connectors and the properties panel" width="49%">
  <img src="assets/screenshot-dark.jpg" alt="The same diagram in the dark theme" width="49%">
</p>
<p align="center">
  <img src="assets/screenshot-gallery.jpg" alt="The project gallery" width="70%">
</p>

## Download

Get the latest version from the [Releases page](https://github.com/noussommesastra-tech/candy-candy/releases/latest). Windows, 64-bit.

| File | What it is |
|---|---|
| `CandyCandy-Setup-1.6.0.exe` | Installer. Installing a newer version over an older one keeps your boards. |
| `CandyCandy-Portable-1.6.0.exe` | Runs without installing. It tells you about updates but does not install them. |

The executables are not code-signed, so Windows SmartScreen may ask for confirmation the first time
you run them. Checksums are listed in the release notes.

### Updates

To get future versions from inside the app, open the update panel in the gallery and set the source to:

```
https://github.com/noussommesastra-tech/candy-candy/releases/latest/download/
```

Candy Candy checks at start-up and every 6 hours, downloads the installer, verifies its size and
SHA-512, and installs only when you press the install button. The checksum detects damaged files; it
does not authenticate the source.

## Documents

### User's manual

| Language | File |
|---|---|
| Español (original) | [Manual-de-Usuario-Candy-Candy.pdf](docs/user-manual/Manual-de-Usuario-Candy-Candy.pdf) |
| English | [Manual-de-Usuario-Candy-Candy-EN.pdf](docs/user-manual/Manual-de-Usuario-Candy-Candy-EN.pdf) |
| Italiano | [Manual-de-Usuario-Candy-Candy-IT.pdf](docs/user-manual/Manual-de-Usuario-Candy-Candy-IT.pdf) |
| Français | [Manual-de-Usuario-Candy-Candy-FR.pdf](docs/user-manual/Manual-de-Usuario-Candy-Candy-FR.pdf) |
| العربية | [Manual-de-Usuario-Candy-Candy-AR.pdf](docs/user-manual/Manual-de-Usuario-Candy-Candy-AR.pdf) |

### Brand Book

| Language | File |
|---|---|
| English (original) | [Brand-Book-Candy-Candy.pdf](docs/brand-book/Brand-Book-Candy-Candy.pdf) |
| Español | [Brand-Book-Candy-Candy-ES.pdf](docs/brand-book/Brand-Book-Candy-Candy-ES.pdf) |
| Italiano | [Brand-Book-Candy-Candy-IT.pdf](docs/brand-book/Brand-Book-Candy-Candy-IT.pdf) |
| Français | [Brand-Book-Candy-Candy-FR.pdf](docs/brand-book/Brand-Book-Candy-Candy-FR.pdf) |
| العربية | [Brand-Book-Candy-Candy-AR.pdf](docs/brand-book/Brand-Book-Candy-Candy-AR.pdf) |

### Logo kit

Symbol, monogram and lockups in SVG, PDF and PNG are in [`brand/`](brand/). The rules for using them
are in the Brand Book.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/lockup/candy-candy-horizontal-colour-on-dark.png">
    <img src="brand/lockup/candy-candy-horizontal-colour.png" alt="Candy Candy logo" width="420">
  </picture>
</p>

## Licence

Copyright © 2026 Candy Candy. All rights reserved. See [LICENSE](LICENSE).

You may download and use the app. The name, the logo, the documents and the artwork in this
repository may not be reused or redistributed without permission. This repository does not include
the source code.
