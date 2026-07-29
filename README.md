# ani_m8 — Text Animation Studio

A Flutter desktop application for Windows that lets users type in text, animate it with a variety of visual effects, and pair the animation with sound effects. Built with Flutter for the UI and designed to eventually support exporting animations as video files.

## Overview

ani_m8 provides a simple, focused workflow:

1. Enter text in the input box.
2. Choose an animation style from the side panel.
3. Press **Generate** to preview the animated text on the canvas, accompanied by a sound effect.
4. (Planned) Export the result as an MP4 video.

## Features

- **Animated mesh gradient background** — a smooth, moving gradient using the `mesh_gradient` package.
- **Text animation engine** — powered by `animated_text_effects`, supporting multiple styles:
  - Slide
  - Typewriter
  - Staggered Appear
  - Random Reveal
  - Pop In
  - Wiggle
  - Liquid
  - Neon Flicker
  - Matrix Rain
  - Pixelate
- **Sound effects** — triggered on button press via `audioplayers`.
- **Custom animated buttons** — styled with `flutter_animated_button` for polished interactions.
- **Rounded, bordered canvas** — a dedicated preview area where the animation is rendered.

## Tech Stack

| Component        | Technology              |
|-------------------|--------------------------|
| UI Framework       | Flutter (Windows Desktop) |
| Language           | Dart                     |
| Audio Playback     | `audioplayers`            |
| Text Animation     | `animated_text_effects`   |
| Background Effect  | `mesh_gradient`           |
| Custom Buttons     | `flutter_animated_button` |

## Project Structure

```
ani_m8/
├── lib/
│   └── main.dart          # App entry point and UI logic
├── media/
│   └── sound-9.mp3         # SFX asset
├── windows/                # Windows platform runner
└── pubspec.yaml            # Dependencies and asset declarations
```

## Getting Started

### Prerequisites

- Flutter SDK installed and configured for Windows desktop development
- Windows Developer Mode enabled (required for plugin symlinks)
- Project located on an **NTFS**-formatted drive (FAT32/exFAT do not support the symlinks Flutter needs)

### Setup

```bash
flutter pub get
flutter run -d windows
```

## Roadmap

- [x] Text input and animation preview
- [x] Sound effect playback on generate
- [x] Selectable animation styles
- [ ] MP4 video export (frame capture + FFmpeg encoding)
- [ ] Audio-video sync for exported files
- [ ] Additional SFX library / sound picker

## License

Not yet defined.
