<div align="center">

# 🎂 Birthday Wish Portrait

**An interactive, single-file web portrait crafted from “happy birthday” in 54 languages — complete with a guided camera tour, synced code animation, and music.**

<br />

[Live Demo](https://bday-present-repo.netlify.app) · [Preview](#preview) · [Features](#features) · [Getting Started](#getting-started) · [Customization](#customization) · [License](#license)

</div>

---

## Preview

**Try it live:** [bday-present-repo.netlify.app](https://bday-present-repo.netlify.app)

> GitHub READMEs don't support embedded interactive iframes, so add a screenshot or screen recording GIF at the paths below to show a clickable preview that opens the live site.

| Start & Tour Reveal | Interactive Spotlight Mode |
| :---: | :---: |
|  |  |

---

## Features

* **Generative Word-Mosaic Portrait** — Converts a cropped photo into a grayscale and color portrait rendered from repeated birthday wishes on a `1440 × 1914` logical HTML5 Canvas grid.
* **54 Languages with RTL Support** — Cycles through phrases across 54 languages (including Urdu, Arabic, Persian, and Hebrew right-to-left scripts), using `Intl.Segmenter` for proper grapheme-cluster splitting with a regex fallback.
* **Guided Camera Tour** — Opens zoomed into glowing neon typography, pulls back to reveal the full portrait, and steps a colored spotlight across key focal stops (`EYES`, `SMILE`, `HAIR`, `SCARF`) before unlocking free exploration.
* **Interactive Free Mode** — Hover or touch anywhere on the canvas to paint color through the grayscale mosaic and display a tooltip with the language and wish beneath your cursor. Supports **pinch-to-zoom**, **mouse wheel zoom**, **double-tap/double-click zoom**, and **pan/drag**.
* **Synced Code-Editor Panel** — A macOS-style panel (`birthday_wish.js`) beneath the portrait types out pseudo-code synchronized with the animation stages and live progress bar.
* **Music & Replay Controls** — Includes looped background audio (`music/hbd.mp3`) with mute/unmute toggle and a replay button after the tour completes.
* **Zero-Build & Mobile-First** — Entirely contained in a single `index.html` file (max-width `560px`) with a dark theme and Google Fonts (`Cormorant Garamond` and `JetBrains Mono`).
* **Reduced Motion Friendly** — Automatically skips the animated tour and lands directly in interactive free mode when `prefers-reduced-motion: reduce` is enabled.

---

## Project Structure

```text
bday-present-repo/
├── img/
│   └── preksha-close.jpg   # Source portrait image
├── music/
│   └── hbd.mp3             # Looped background audio track
├── index.html              # Complete app (HTML, inline CSS, vanilla JS)
├── LICENSE                 # MIT License (code only)
└── README.md               # Project documentation
```

---

## Getting Started

No package manager, bundler, or build step is required.

1. **Clone the repository**

   ```bash
   git clone https://github.com/pxmohanty/bday-present-repo.git
   cd bday-present-repo
   ```

2. **Run locally** Because browsers may restrict audio or canvas image sampling on `file://` URLs, serve the folder with any lightweight static server:

   ```bash
   # Using Python 3
   python3 -m http.server 8000
   ```

   Then open `http://localhost:8000` in your browser and tap **“Tap to begin ✨”**.

---

## Customization

Everything you need to personalize this gift for someone else lives inside the `CONFIG` object at the top of the `<script>` tag in `index.html` (under `/* ===== EDIT ME ===== */`):

| Key | Description |
| :--- | :--- |
| `name` | Recipient’s name displayed in the canvas HUD. |
| `from` | Sender’s name shown in the footer (`from your friend, ...`). |
| `photo` | Path to the source portrait image (default: `img/preksha-close.jpg`). |
| `crop` | Pixel crop rectangle `{ x, y, w, h }` applied to the source image. |
| `face` | Normalized `{ x, y }` focal coordinates for the face within the crop. |
| `stops` | Array of normalized spotlight stops visited during the tour (`EYES`, `SMILE`, `HAIR`, `SCARF`). |
| `music` | Path to the background MP3 file (default: `music/hbd.mp3`). |
| `phrases` | Array of `[language, text, rightToLeft?]` entries powering the mosaic. |

> **Tip:** The canvas separates the subject from yellow-green foliage in the background using color heuristics and a radial face mask. If you swap in a different photo, you may want to adjust `crop`, `face`, and the background mask thresholds inside `buildMosaic`.

---

## Deployment

This is a static site with no build command, currently hosted on **[Netlify](https://bday-present-repo.netlify.app)**:

1. Connect the repository to **Netlify**, **Vercel**, or **GitHub Pages**.
2. Set the **publish directory** to the repository root (`.`) and leave the **build command** empty.
3. Deploy — your `index.html` will be served directly.

---

## License

The source code (`index.html`) is licensed under the **[MIT License](https://www.google.com/search?q=LICENSE)** — feel free to use, adapt, and customize it with your own photo and music.

> **Note:** The MIT License applies to the code only. Personal media assets in `img/` (`preksha-close.jpg`) and `music/` (`hbd.mp3`) are **not** included under this license and may not be reused or redistributed.

---

## Credits

* **Made by:** [Pratyush](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fpxmohanty)
* **Fonts:** [Cormorant Garamond](https://www.google.com/search?q=https%3A%2F%2Ffonts.google.com%2Fspecimen%2FCormorant%2BGaramond) & [JetBrains Mono](https://www.google.com/search?q=https%3A%2F%2Ffonts.google.com%2Fspecimen%2FJetBrains%2BMono) via Google Fonts