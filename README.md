# Glass Mist

English | [Chinese](README.zh-CN.md)

An appearance-only theme and desktop pet pack for Mira inspired by translucent liquid glass and calm cyan-mist palettes. It ships four high-contrast color themes plus **Lulu**, an original water-droplet desktop pet in the Codex v2 sprite layout.

![Preview of the four Glass Mist palettes and Lulu](pro.mira/cover.png)

## What is included

| Theme | Family | Palette |
|---|---|---|
| **Glass Mist · Cyan Mist** | Light | Frosted ice-white canvas with crystalline teal accent |
| **Glass Mist · Pearl Glaze** | Light | Airy pearl-lavender canvas with sky-indigo accent |
| **Glass Mist · Deep Tide** | Dark | Deep slate-teal midnight canvas with luminous aqua accent |
| **Glass Mist · Aurora Glass** | Dark | Twilight indigo canvas with soft cyan-aurora accent |

Every theme covers surfaces, sidebar, header, chat bubbles, buttons, status dots, syntax highlighting, and a 16-color ANSI terminal palette. All text pairs meet WCAG AA contrast targets (>= 4.5:1).

### Desktop pet: Lulu

- File: `pro.mira/pets/lulu.webp` (`1536 x 2288`, `8 x 11` grid, `sheetVersion: 2`)
- Animations: `idle` (6), `run right` (8), `run left` (8), `wave` (4), `jump` (5), `failed` (8), `waiting` (6), `working` (6), `checking` (6)
- Gaze: 16 cursor directions clockwise starting from straight up (rows 9 and 10)

## Install

1. Open Mira **Settings -> Plugins** and select **Add manually -> Add from local folder**.
2. Choose the `glass-mist` directory containing `plugin.json`.
3. Open **Settings -> Appearance** to select a Glass Mist theme (with **Follow system** enabled, you can pair one light and one dark theme).
4. Enable **Lulu** in your desktop pet picker.

## Scope and limitations

- Pure appearance data (`themes` and `pets`) with **zero permissions**, no scripts, no network access, and no token overhead.
- Mira official appearance plugins adjust color tokens and pet sprite sheets only; they do not inject global live-wallpaper video or host-wide `backdrop-filter` glass layers behind native chat panes.
- All palettes, artwork, and sprite sheets in this repository are original and unaffiliated with upstream Wallpaper Engine projects or Mira.

## License

[MIT](LICENSE)
