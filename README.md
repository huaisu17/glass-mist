# Glass Mist Studio

English | [Chinese](README.zh-CN.md)

An appearance-only **animated wallpaper** theme and desktop pet pack for Mira pairing tranquil aurora & misty-valley scenery with translucent liquid-glass aesthetics. Version **1.4.2** keeps **all six animated themes** (two animated WebP scenic wallpaper themes + four GPU `liquid` shader themes), **Lumi** the aurora spirit fox desktop pet, and adds a pure-sandbox **Wallpaper Studio** app for previewing custom local images and exporting Mira v6 theme JSONs.

![Preview of the Glass Mist live wallpapers and Lumi](pro.mira/cover.png)

## What is included

| Theme | Family | Background | Run glow | Surface opacity |
|---|---|---|---|---|
| **Glass Mist · Cyan Mist** | Light | GPU `liquid` shader | `ring` | `0.80` |
| **Glass Mist · Pearl Glaze** | Light | GPU `liquid` shader | `ring` | `0.80` |
| **Glass Mist · Mist Ripple** | Light | **Animated WebP photo** (`wall-ripple-live.webp`, ~930 KB) | `ring` | `0.68` |
| **Glass Mist · Deep Tide** | Dark | GPU `liquid` shader | `beam` | `0.74` |
| **Glass Mist · Aurora Glass** | Dark | GPU `liquid` shader | `beam` | `0.74` |
| **Glass Mist · Aurora Drift** | Dark | **Animated WebP photo** (`wall-aurora-live.webp`, ~540 KB) | `beam` | `0.62` |

Every theme covers surfaces, sidebar, header, chat bubbles, buttons, status dots, syntax highlighting, and a 16-color ANSI terminal palette. All core text pairs meet WCAG AA contrast targets (>= 4.5:1), and navigation backgrounds stay opaque so icon/avatar indicator dots remain crisp.

### Animated WebP wallpapers

- **Aurora Drift (Dark)**: Real starry aurora lake photograph enhanced with breathing cyan-emerald aurora shimmer, twinkling stars, rippling water reflections, and floating light motes.
- **Mist Ripple (Light)**: Real misty mountain valley photograph softly lifted into an airy frosted-morning tone with drifting valley haze, shimmering river reflections, and delicate light motes.
- Both follow Mira's v6 animated-image guidelines: **`960 x 540` at ~`12 fps`** (36-frame seamless infinite loop), matching `1600 x 900` **`still`** fallback for reduced motion/hidden windows/non-GPU, and **`mobile.source`** override so phones automatically stay on static frames.
- Paired with subtle `64 x 64` frosted dot textures (`conversation`), translucent **Lumi** corner watermarks (`welcome`, hidden on phones), `pointer: "light"`, `select: "liquid"`, `message: "rise"`, and `switch: "reveal"`.

### Wallpaper Studio (new in v1.4.0)

Open **Wallpaper Studio** from the Mira sidebar/plugin page (`contributes.apps`, `desktop` and `web`) to build your own custom wallpaper theme without touching code:
- **Local image preview only**: drag or pick any PNG, JPEG, WebP, or animated WebP — rendered client-side via `FileReader`, never uploaded and never sent over the network.
- **Live Mira workbench preview**: switch between **Conversation**, **Welcome**, and **Terminal** (with 16-color ANSI palette), toggle **Desktop / Phone** framing (testing `mobile.hidden`), click sidebar sessions, expand preview full-width, and hover to see live `pointer: light` glow plus animated `beam` / `ring` composer borders.
- **Full Mira v6 controls**: switch between custom image mode and GPU `liquid` mode (3 colors + speed), tune `surfaceOpacity`, `blur`, `opacity`, `brightness`, position `(X, Y)`, overlay tint, corners/depth/bubble style, and native motion toggles (`beam`/`ring`, `pointer: light`, `select: liquid`, `message: rise`, `switch: reveal`).
- **Live WCAG contrast check & presets**: saves up to 12 presets locally via `space.storage`.
- **One-click JSON export**: copy or download `<id>.json`, then drop it into `~/.mirasim/themes/` (and place your original image into `~/.mirasim/themes/assets/`). No disk write or high-risk permissions required.

### Desktop pet: Lumi (new in v1.3.x)

An original aurora spirit fox with a snow-cream body, emerald-cyan/violet tipped ears and curled tail, a glowing forehead star mark, and warm sunrise-peach cheeks — tuned to read crisply against both dark starry aurora skies and bright misty mornings.

- File: `pro.mira/pets/lumi.webp` (`1536 x 2288`, `8 x 11` grid, `sheetVersion: 2`)
- Animations: `idle` (6), `run right` (8), `run left` (8), `wave` (4), `jump` (5), `failed` (8), `waiting` (6), `working` (6), `checking` (6)
- Gaze: 16 cursor directions clockwise starting from straight up (rows 9 and 10)

## Install

1. Open Mira **Settings -> Plugins**, search for **Glass Mist Studio**, and install or update to **1.4.2** (or add the folder locally via **Add manually -> Add from local folder**).
2. Open **Settings -> Appearance** to choose a GPU `liquid` theme or one of the two animated WebP photo themes (**Mist Ripple** / **Aurora Drift**).
3. Toggle **Theme motion** in Appearance settings anytime to switch live wallpapers back to their static frames.
4. Enable **Lumi** in your desktop pet picker.

## Scope and photo credits

- Zero permissions (`permissions: []`), no local services, no network access, and no token overhead. The **Wallpaper Studio** runs entirely inside Mira's sandbox (`srcdoc` iframe) and only stores saved presets via `space.storage`.
- Base photographs used in the two live-wallpaper themes are sourced from Unsplash under the [Unsplash License](https://unsplash.com/license):
  - Misty mountain valley (`still-ripple-live.webp` / `wall-ripple-live.webp`): photo `1506744038136-46273834b3fb` by **Bailey Zindel** on Unsplash.
  - Starry aurora lake (`still-aurora-live.webp` / `wall-aurora-live.webp`): `images.unsplash.com/photo-1513786704796-b35842f0dca6` (Unsplash License).
- Theme JSONs, animations, textures, icon, cover, and the **Lumi** sprite sheet are original and released under the [MIT License](LICENSE).

## License

[MIT](LICENSE)
