# ✂ Audio Trimmer

> Fast, client-side audio cutter — nothing leaves your device

[![Live Demo](https://img.shields.io/badge/Live%20Demo-tools.losthusky.qzz.io-4da6ff?style=flat-square)](https://tools.losthusky.qzz.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

## Features

- **Format support** — mp3, wav, ogg, m4a, aac, flac, opus, m4r, 3gpp
- **Batch processing** — drag & drop multiple files, process them all
- **Visual waveform** — interactive canvas waveform with draggable trim handles
- **Fade in/out** — adjustable fade duration (0–7s), visually rendered on the waveform
- **Keep / Remove modes** — extract a selection, or delete it from the middle
- **Snap markers** — click the waveform to place markers, click a marker to snap the nearest handle to it
- **Undo/Redo** — full history for destructive Remove operations
- **Loop playback** — loop the selected region while editing
- **File size display** — shows original size and trimmed size side by side
- **Bulk download** — download all trimmed files as a ZIP (via JSZip)
- **3-decimal precision** — millisecond-level start/end time control
- **Keyboard shortcuts** — `Space` play/pause · `Ctrl+Z` undo · `Ctrl+Y` redo
- **Zero server dependency** — 100% Web Audio API + OfflineAudioContext
- **Single HTML file** — ~42 KB, no install, no build step

## Screenshot

<!-- Add screenshot here -->

## How to use

**Option 1 — Live (hosted):**
Visit [https://tools.losthusky.qzz.io](https://tools.losthusky.qzz.io)

**Option 2 — Local:**
Download `index.html` and open it in any modern browser. No server needed.

1. Drag & drop audio files onto the drop zone (or click to browse)
2. The file loads and the waveform renders automatically
3. Drag the green handles to set your trim region
4. Click **✂ Crop** to process
5. Click the download button (⬇) next to the file, or **Download All** for a ZIP

## License

MIT © 2025 [DhakadG](https://github.com/DhakadG)
