# Antigravity Themes

A collection of custom UI theme plugins for Google Antigravity, featuring custom color palettes, syntax highlighting, and animated SVG Home and Chat wallpapers.

## Themes Included

### 1. `kumo-desu-ga-pixel` — Kumo Labyrinth Pixel (Dark & Light)
Inspired by *Kumo desu ga, Nani ka? (So I'm a Spider, So What?)*:
- **Dark (`kumo-labyrinth`) & Light (`kumo-shiraori-light`)** paired presets: Great Elroe Labyrinth & Shiraori Snow palettes.
- Animated Shiraori Evil Eye & Goddess Sariel Home wallpapers (with glowing pixel-dissolve effects on Sariel's limbs).
- Bioluminescent cavern Chat backgrounds and an animated Shiraori vs. Güliedistodiez (Gyuuri) Chat column scene.

### 2. `shalltear-pixel` — Shalltear Crimson (Dark)
Inspired by Shalltear Bloodfallen and the Great Tomb of Nazarick (*Overlord*):
- Crimson & Silver gothic dark palette.
- Animated crimson blood-moon & Nazarick magic-circle Home wallpaper.
- Animated 32-bit pixel-art Ainz vs. Shalltear Chat arena.

### 3. `event-horizon-observatory` — Event Horizon Observatory (Dark & Light + Focus variants)
Cosmic observatory UI themes with astrophysically inspired CSS-animated SVG wallpapers:
- **Dark (Singularity)** & **Light (Celestial Star Atlas)** presets, plus Focus variants.
- Einstein-lensed starfields, counter-rotating brass astrolabe rings, and spacetime-curved Chat column instrumentation.

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/Ronandt/antigravity-themes.git
   ```
2. Copy any theme folder you want into your global Antigravity plugins directory (`~/.gemini/config/plugins/`):
   - **Windows (PowerShell):**
     ```powershell
     Copy-Item -Recurse .\kumo-desu-ga-pixel "$env:USERPROFILE\.gemini\config\plugins\"
     ```
   - **macOS / Linux:**
     ```bash
     cp -r ./kumo-desu-ga-pixel ~/.gemini/config/plugins/
     ```
3. In Antigravity, open **Settings > Appearance > Preset** (or the **Plugins** view under **Themes**) and select **Apply** on the theme you want to use.
