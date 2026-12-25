# Braun 1.4.0

An independent Multica theme inspired by Braun radios and calculators. Warm panels, fine dividers, and small status marks keep busy task boards easy to scan.

[简体中文](README.zh-CN.md) · [Download latest release](https://github.com/gooyoung/multica-theme-braun/releases/latest/download/theme.zip)

| Light · Warm grey and porcelain | Dark · Graphite and charcoal |
| --- | --- |
| ![Braun light mode](.github/previews/light.webp) | ![Braun dark mode](.github/previews/dark.webp) |

## Design

The frame, control panel and work surface step from warm grey to porcelain in light mode. Dark mode pairs graphite with soft off-white type. The classic rail reverses the current key’s ink and fill. Both sidebars use olive for the current view, with an indicator in the padding to leave room for long names and counts.

Board cards keep Multica’s status names and glyphs. A fine line marks work in progress, in review, done or blocked. Members have round avatars and agents have squared outlines. Tabular figures align issue numbers and counts.

| Light board | Dark board |
| --- | --- |
| ![Light board](.github/previews/board-light.webp) | ![Dark board](.github/previews/board-dark.webp) |

Inbox and run badges follow Multica’s four tones. Amber calls for a decision or other human action, red marks failure, blue-grey marks running or queued work, and grey marks idle time. The segmented controls take their shallow bevel from Braun ET 66 calculator keys.

| Light controls | Dark controls |
| --- | --- |
| ![Light badges and command palette](.github/previews/controls-light.webp) | ![Dark badges and command palette](.github/previews/controls-dark.webp) |

The issue lists use Multica’s static preview template. The Chinese boards and control samples use static examples based on the component styles, with illustrative data.

## Palette

Brick red identifies primary actions. Olive marks the current view and selected rows. The control accent applies to active tabs, navigation indicators, and enabled switches.

| Role | Light | Dark | Where it appears |
| --- | --- | --- | --- |
| Chassis | Warm grey `#D8D8D1` | Graphite `#282927` | Outer frame and navigation rail |
| Control panel | Warm grey `#E8E9E3` | Carbon grey `#292A28` | Secondary navigation and headers |
| Work surface | Porcelain `#F6F6F2` | Charcoal `#1C1D1C` | Main canvas |
| Board columns | Warm grey `#E8E9E3` | Dark grey `#222321` | Surface under task cards |
| Primary action | Brick red `#AE3924` | Brick red `#B13D27` | Create and submit buttons |
| Navigation selection | Pale olive `#D8DECD` | Deep olive `#404B39` | Current sidebar view |
| Oxide red accent | `#C43E2C` | `#FF8D76` | Default control accent |
| Olive green accent | `#5E7143` | `#AEC596` | Optional control accent |
| In progress | Orange `#A24A28` | Orange `#EFA876` | Status glyphs and card edges |
| In review | Amber `#75500B` | Amber `#E4BD68` | Status glyphs and card edges |
| Done | Green `#426539` | Green `#A9C197` | Status glyphs and card edges |
| Blocked | Red `#A52722` | Red `#EE9689` | Status glyphs and card edges |

Choose oxide red or olive green under **Settings → Appearance → Theme options → Control accent**. Turn **Keycap bevels** off for flat buttons and shortcut keys. **Chassis details** controls the grain, navigation indicator and three-slot grille. The grille appears only in windows at least 901 px wide and 640 px tall.

## Install

In Multica, open **Settings → Appearance → Make your own theme → Import theme** and select `theme.zip`. For this source version, build the ZIP as shown below. [Download latest release](https://github.com/gooyoung/multica-theme-braun/releases/latest/download/theme.zip)

Multica stores imported themes and options per browser profile. Import the ZIP in each profile where you use Braun. The theme ID is `braun`, and the ZIP includes the CSS and its textures.

### Previews in the theme manager

A ZIP import shows a schematic preview in the current appearance mode. The theme store shows screenshots of both modes. Find Braun in **Settings → Appearance → Manage**. Remove any imported copy with the same theme ID before installing from the store. [Multica theme store guide](https://github.com/multica-ai/multica-themes/blob/main/CONTRIBUTING.md)

## Source

Build the importable ZIP from the repository root.

```sh
zip -X theme.zip manifest.json theme.css images/*.png
```

Run `pnpm theme:check /path/to/theme.zip` from a Multica checkout to validate the package. [Theme authoring guide](https://github.com/multica-ai/multica/blob/main/docs/theming.md)
