# Mosaic

<!-- TODO: add screenshot -->

A fast photo and video library for Windows. Mosaic turns the folders you already have into one searchable, justified wall of images, without importing or copying your files.

**Download:** [latest Windows installer (GitHub Releases)](https://github.com/danhtran172/Mosaic/releases/latest)

## Features

- **Galleries over real folders.** A Gallery is a view over one or more folders on disk; recursive watchers pick up new files as they arrive. Galleries can be grouped and given a cover, description and password.
- **Search by look.** Filter by colour (palette indexed from each thumbnail, exact to broad), shape (landscape, portrait, square, panorama), minimum size, file format or tag; any filter can be inverted.
- **Tags and properties.** Custom property groups (e.g. Mood, Season), bulk tagging, auto-tagging per Gallery, nested grouping, favourites, notes and manual drag-to-order. A UUID written into each file's XMP (via ExifTool) keeps tags attached through moves and renames; RAW files are never written to.
- **Lightbox and Inspector.** Full-window viewer with keyboard navigation, zoom up to 8x and a colour picker; the Inspector shows size, ratio, palette and tags. Video hover previews.
- **Profiles, trash, light/dark themes** with five accent colours, and every string in English and Vietnamese.
- **Browser extension** (Manifest V3) that saves web images into a chosen profile through a per-user native messaging host, so it works with the app closed. See [extension/README.md](extension/README.md).
- **Licensing:** 30-day trial, then a one-time license for 2 devices, via Lemon Squeezy card checkout or bank transfer, with Ed25519-signed keys verified offline. See [docs/licensing.md](docs/licensing.md).
- **License server** on Cloudflare Workers + D1: activations, device list and remote deactivation, bank-transfer orders (SePay webhook), Lemon Squeezy webhook, signed responses. See [license-server/README.md](license-server/README.md).
- **Auto-updates** from GitHub Releases via an NSIS installer.

### How it stays fast

- Thumbnail queue per profile, prioritised by distance from the viewport, 3-8 workers by CPU count; ffmpeg for video frames, embedded previews for RAW/HEIC.
- Thumbnails at 160 / 320 / 512 px plus 2048 px for the lightbox, in a 2 GB LRU disk cache.
- Virtualised justified rows located by binary search, with a 600 px look-ahead and a bounded decoded-image memory budget.

## Tech stack

| Part | Stack |
|---|---|
| Desktop | Electron 32, electron-builder (NSIS), electron-updater, ffmpeg-static, exiftool-vendored |
| UI | React 19, TypeScript, Vite, TanStack Router/Start, Tailwind CSS 4, Radix UI |
| License server | Cloudflare Workers, D1 (SQLite), TypeScript, Wrangler |
| Extension | Chrome Manifest V3, Native Messaging |
| Landing page | Static HTML/CSS/JS |

## Project structure

```
main.js, preload.js   Electron main process (library, watchers, thumbnails, licensing)
ui/                   React interface (built to ui/dist and loaded by Electron)
extension/            Chrome extension + native messaging host
license-server/       Cloudflare Worker + D1 migrations
landing/              Product landing page with an interactive demo wall
scripts/              License issuing, extension packaging, release organising
docs/                 Licensing design and research notes
```

## Getting started

Requires Node.js and Windows.

```bash
npm install
npm --prefix ui install
npm start          # builds the UI, then launches Electron
```

Build the Windows installer:

```bash
npm run dist:win   # UI build + extension package + NSIS installer in release/
```

UI only, in a browser dev server:

```bash
cd ui
npm run dev
```

License server (from `license-server/`):

```bash
npm install
npm run migrate:local
npm run dev
npm run check      # TypeScript type-check
```

Deployment steps and required secrets are in [license-server/README.md](license-server/README.md).

## Tests

There is no automated test suite. The license server has a TypeScript type-check (`npm run check`) and the UI has ESLint (`npm --prefix ui run lint`).
