<div align="center">

# Foxor Editor

### 🦊 A tool by [FoxPhantom203](https://github.com/FoxPhantom203)

**Black & Orange** · Browser-native · All-in-one

[![Live](https://img.shields.io/badge/Live-foxor--editor-ff6b00?style=for-the-badge)](https://universal-editor-203.github.io/)
[![Version](https://img.shields.io/badge/v2.0.0-black?style=for-the-badge)](https://github.com/universal-editor-203/universal-editor-203.github.io)
[![License](https://img.shields.io/badge/MIT-222?style=for-the-badge)](./LICENSE)

</div>

## Features

| Module | Description |
|--------|-------------|
| 🎬 **Video** | Filmora 16-style desktop UI · Texts for Videos (Google Fonts) · Pitch Changer · .amber projects · MP4 export · FFmpeg.wasm |
| 🎮 **ROM** | Organize game ROMs |
| 📄 **File** | Text edit + download |
| 🎵 **Music** | Audio preview |
| 🦀 **Rust** | Template + download `.rs` |

Also:

- **Foxor favicon** (geometric fox mark)
- **TypeScript / React** under `src/` (`types.ts`, `ModuleCard.tsx`, `FlavorList.tsx`)
- **Flavors (slow release)**
  - 01 [Blitz.js](https://github.com/universal-editor-203/universal-editor-blitz)
  - 02 [Next.js](https://github.com/universal-editor-203/universal-editor-next)
- `robots.txt` + `sitemap.xml` for crawlers / Wayback

## Live

- Home: https://universal-editor-203.github.io/
- Editor: https://universal-editor-203.github.io/editor.html
- Changelog: https://universal-editor-203.github.io/changelog.html

## ⚠️ Disclaimer

> Tool by **FoxPhantom203**. **Not affiliated with Adobe** .

## Version

**2.0.0** — The Filmora 16 Overhaul · Texts for Videos · Pitch Changer · .amber Projects · 8-bit Startup Chime

### What's New in v2.0.0 — The Filmora 16 Overhaul

#### New Features
- Filmora 16-style desktop UI overhaul: vertical module rail, dark glass chrome, glowing amber accents
- **Texts for Videos**: text overlays with 10 Google Fonts (Inter, Anton, Bebas Neue, Montserrat, Oswald, Pacifico, Press Start 2P, Roboto Mono, Lobster, Quicksand), size/color/position/timing, live preview and a T1 timeline track
- **Pitch Changer**: -12 to +12 semitones, live preview, burned into MP4 exports
- **.amber projects**: save/open project files (texts, pitch, speed, trim) and export universal .mp4
- **Universal MP4 Export**: one-click MP4 with texts + pitch burned in (libx264 + AAC)
- **8-bit startup chime**: Bsus4 chord (B · E · F# · B), square wave, each note at +0.25s delays

#### Bug Fixes
- Fixed broken editor JavaScript (invalid string literals) that stopped the entire editor from working
- Cleaned up corrupted multilingual translation strings

### What's New in v1.2.0

#### New Features
- Advanced video export presets with FFmpeg.wasm optimization
- ROM metadata auto-detection and validation
- Syntax highlighting for Rust module with downloadable templates
- Real-time audio waveform visualization in Music module
- Dark/light theme toggle with system preference detection

#### Bug Fixes
- Fixed video timeline drag-and-drop positioning issues
- Resolved file download encoding issues for non-ASCII characters
- Fixed ROM module crash when loading corrupted files
- Corrected audio playback synchronization in Music module
- Fixed mobile responsiveness issues in editor workspace

#### Performance & Enhancements
- Optimized FFmpeg.wasm loading with lazy initialization
- Reduced memory usage in large file handling
- Improved error messages with actionable feedback
- Added keyboard shortcuts for common actions
- Updated documentation and help tooltips

## License

MIT
