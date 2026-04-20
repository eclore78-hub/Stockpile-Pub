<img width="1919" height="1008" alt="2026-03-24_22-12" src="https://github.com/user-attachments/assets/cd160994-4265-4003-8f11-a1314b457120" />
# Stockpile

Stockpile is a local-first desktop asset library manager built with Electron, React, Vite, Express, and SQLite. It manages self-contained libraries, supports `.nx` container bundles, and runs fully on the local machine.

## What it does
- Creates and opens local asset libraries.
- Imports files by reference or ingest mode.
- Organizes assets into nested folders.
- Browses thumbnails and inline previews for supported media.
- Stores notes, tags, ratings, favorites, and prompt-setting metadata.
- Packages the desktop app as AppImage or Flatpak.

## Development

Install dependencies:

```bash
./scripts/bootstrap.sh
```

Start the full dev stack from the workspace root:

```bash
./dev-up.sh
```

This starts:
- the local backend on `http://127.0.0.1:8765`
- the Vite renderer on `http://127.0.0.1:5173`
- the Electron shell after the renderer is ready

If you want to run only the UI package commands:

```bash
cd ui
npm run dev
```

## Build

Build the renderer:

```bash
cd ui
npm run build
```

Launch Electron against the built files:

```bash
cd ui
npm start
```

## Package

AppImage:

```bash
cd ui
npm run dist:appimage
```

Flatpak:

```bash
cd ui
npm run dist:flatpak
```

## Linux troubleshooting

Open AppImage with DevTools:

```bash
STOCKPILE_DEVTOOLS=1 "./release/Stockpile-0.2.0.AppImage" --devtools
```

Disable GPU acceleration if the window disappears:

```bash
STOCKPILE_DISABLE_GPU=1 "./release/Stockpile-0.2.0.AppImage" --no-gpu
```

Run without AppImage FUSE mounting:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 "./release/Stockpile-0.2.0.AppImage" --devtools
```

Diagnostic log location:

```bash
tail -n 120 "$HOME/.config/stockpile/stockpile.log"
```
