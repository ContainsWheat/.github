# ContainsWheat Brand Assets

Shared identity assets for [ContainsWheat](https://github.com/ContainsWheat) repositories, derived from the `bread.build` editorial drafting-plate system. Every exported PNG is verified under GitHub's 1 MB upload limit.

<p align="center">
  <img src="./containswheat-banner-1280x640.png" alt="ContainsWheat 2:1 Banner" width="100%" />
</p>

## Files

| Asset | Dimensions | Format | Use |
| --- | --- | --- | --- |
| Org Avatar | `1024×1024` / `512×512` | [SVG](./containswheat-avatar.svg) · [1024 PNG](./containswheat-avatar-1024.png) · [512 PNG](./containswheat-avatar-512.png) | GitHub org profile picture, square social avatars |
| Social Preview / Hero Banner | `1280×640` / `2560×1280` | [SVG](./containswheat-banner.svg) · [1280 PNG](./containswheat-banner-1280x640.png) · [2560 PNG](./containswheat-banner-2560x1280.png) | Org README hero, default per-repo GitHub Social Preview |
| Cream Plate Sticker | `1024×1024` (transparent) | [SVG](./containswheat-plate.svg) · [PNG](./containswheat-plate-1024.png) | Docs favicons, stickers, light or dark headers |
| Wheat Mark (Light Surface) | `512×512` (transparent) | [SVG](./containswheat-mark-light.svg) · [PNG](./containswheat-mark-light-512.png) | Light-mode READMEs, inline badges, CLI docs |
| Wheat Mark (Dark Surface) | `512×512` (transparent) | [SVG](./containswheat-mark-dark.svg) · [PNG](./containswheat-mark-dark-512.png) | Dark-mode READMEs, `<picture>` theme-switched headers |

## Theme-Switched Mark Snippet

Drop this into any `ContainsWheat` repository README when using the standalone wheat mark:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ContainsWheat/.github/main/assets/brand/containswheat-mark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ContainsWheat/.github/main/assets/brand/containswheat-mark-light.svg">
  <img alt="ContainsWheat" src="https://raw.githubusercontent.com/ContainsWheat/.github/main/assets/brand/containswheat-mark-light.svg" width="64">
</picture>
```

## Palette Tokens

| Role | Hex |
| --- | --- |
| Terracotta Halo (Center / Mid / Edge) | `#E7A083` / `#D47E68` / `#B5564B` |
| Warm Cream Sheet | `#FCFBF5` |
| Ink Border & Primary Text | `#181311` / `#161110` |
| Muted Ink | `#5E4C47` |
| Terracotta Accent | `#B75A4F` (`#D9653B` warm kernel highlight) |
| Cobalt Registration Accent | `#2563EB` |
