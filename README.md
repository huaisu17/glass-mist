# Glass Mist

English | [Chinese](README.zh-CN.md)

An appearance-only theme and desktop pet pack for Mira inspired by translucent liquid glass and calm cyan-mist palettes. Version **1.1.0** enables Mira's native **v6 theme motion and image capabilities**: live GPU `liquid` backgrounds, translucent surfaces, composer run glows (`ring` / `beam`), pointer edge lighting, fluid selection animations, subtle frosted conversation textures, a corner **Lulu** welcome watermark, and **Lulu** the desktop pet.

![Preview of the four Glass Mist palettes and Lulu](pro.mira/cover.png)

## What is included

| Theme | Family | Run glow | Surface opacity | Liquid background |
|---|---|---|---|---|
| **Glass Mist · Cyan Mist** | Light | `ring` | `0.80` | Frosted ice-white & crystalline teal |
| **Glass Mist · Pearl Glaze** | Light | `ring` | `0.80` | Pearl-lavender & sky-indigo |
| **Glass Mist · Deep Tide** | Dark | `beam` | `0.74` | Midnight slate-teal & luminous aqua |
| **Glass Mist · Aurora Glass** | Dark | `beam` | `0.74` | Twilight indigo & cyan-violet aurora |

Every theme covers surfaces, sidebar, header, chat bubbles, buttons, status dots, syntax highlighting, and a 16-color ANSI terminal palette. All core text pairs meet WCAG AA contrast targets (>= 4.5:1), and navigation backgrounds stay opaque so icon/avatar indicator dots remain crisp.

### Native v6 motion & image layers

- **`motion.scene`**: Built-in GPU `liquid` satin shader reacting to pointer lighting and speeding up gently while an agent is working, with a matching `1600 x 900` WebP `still` fallback for reduced motion, phones, and non-GPU windows.
- **`motion` effects**: `run` (`ring` on light themes, `beam` on dark themes), `pointer: "light"`, `select: "liquid"`, `message: "rise"`, and `switch: "reveal"`.
- **`images`**:
  - `window`: matching static satin image fallback for older Mira versions that ignore `motion.scene`.
  - `conversation`: ultra-subtle seamless `64 x 64` frosted dot-grid texture.
  - `welcome`: translucent **Lulu** watermark tucked into the bottom-right corner of empty new chats (`mobile.hidden: true` so portrait phone layouts stay clean).

### Desktop pet: Lulu

- File: `pro.mira/pets/lulu.webp` (`1536 x 2288`, `8 x 11` grid, `sheetVersion: 2`)
- Animations: `idle` (6), `run right` (8), `run left` (8), `wave` (4), `jump` (5), `failed` (8), `waiting` (6), `working` (6), `checking` (6)
- Gaze: 16 cursor directions clockwise starting from straight up (rows 9 and 10)

## Install

1. Open Mira **Settings -> Plugins**, search for **Glass Mist**, and install or update to **1.1.0** (or add the folder locally via **Add manually -> Add from local folder**).
2. Open **Settings -> Appearance** to select a Glass Mist theme (with **Follow system** enabled, you can pair one light and one dark theme).
3. Toggle **Theme motion** in Appearance settings anytime if you prefer static satin backgrounds.
4. Enable **Lulu** in your desktop pet picker.

## Scope and limitations

- Pure appearance data (`themes`, `pets`, and static images) with **zero permissions**, no scripts, no network access, and no token overhead.
- Uses Mira's built-in theme engine only; does not ship custom shaders, MP4 video backgrounds, or Steam Wallpaper Engine `scene.pkg` loaders.
- All palettes, artwork, textures, and sprite sheets in this repository are original and unaffiliated with upstream Wallpaper Engine projects or Mira.

## License

[MIT](LICENSE)
