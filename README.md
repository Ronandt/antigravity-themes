# Antigravity Themes

A collection of custom UI theme plugins for Google Antigravity, featuring custom color palettes, syntax highlighting, and animated SVG Home and Chat wallpapers.

## Themes Included

### 1. `kumo-desu-ga-pixel` — Kumo Labyrinth Pixel (Dark, Light & Puppeteer)
Inspired by *Kumo desu ga, Nani ka? (So I'm a Spider, So What?)*:
- **Dark (`kumo-labyrinth`), Puppeteer (`kumo-puppeteer`), & Light (`kumo-shiraori-light`)** presets: Great Elroe Labyrinth & Shiraori Snow palettes.
- Animated Shiraori Evil Eye & Goddess Sariel Home wallpapers (with glowing pixel-dissolve effects on Sariel's limbs, plus the **Puppeteer** variant featuring Shiraori's porcelain hands spinning animated manipulation webs onto Sariel with breathing wings and rising M.A. embers).
- Bioluminescent cavern Chat backgrounds (with smooth crystal-glow breathing) and an animated Shiraori vs. Güliedistodiez (Gyuuri) Chat column scene.

### 2. `shalltear-pixel` — Shalltear Crimson (Dark)
Inspired by Shalltear Bloodfallen and the Great Tomb of Nazarick (*Overlord*):
- Crimson & Silver gothic dark palette.
- Animated crimson blood-moon & Nazarick magic-circle Home wallpaper.
- Animated 32-bit pixel-art Ainz vs. Shalltear Chat arena with smoothly flickering side torches and candelabra.

### 3. `event-horizon-observatory` — Event Horizon Observatory (Dark & Light + Focus variants)
Cosmic observatory UI themes with astrophysically inspired CSS-animated SVG wallpapers:
- **Dark (Singularity)** & **Light (Celestial Star Atlas)** presets, plus Focus variants.
- Einstein-lensed starfields, counter-rotating brass astrolabe rings, and spacetime-curved Chat column instrumentation.

### 4. `overstimulation-tv` — Overstimulation TV (Dark, Max Chaos & Hypercolor B&W)
Hyper-distracting multi-screen live broadcast dark theme plugin:
- **Overstimulation TV**, **Max Chaos**, and **Hypercolor B&W** (full-screen 1.5s black-and-white flip) dark presets.
- Animated Subway Coder endless runner, scrolling live stream chat, bouncing DVD/VHS logos, ball-escape & space-invaders mini-games, pumping `$VIBE` chart, breaking news tickers, and a fake 4K/8K video scrub bar.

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
