# Gothic Vespers

A dark theme for [Omarchy](https://omarchy.org/). Copper accents and warm ivory text echo the candlelight in Vigil. Citadel trades the cathedral interior for cold blue light and towering stone walls.

| Background | Text | Accent |
| --- | --- | --- |
| `#110f16` | `#eaded2` | `#d49785` |

## Wallpapers

Each wallpaper opens with a six-second animation, then settles on the still image. Select a preview to open its video.

### Citadel

[![Citadel](backgrounds/1-citadel.jpg)](backgrounds/intros/1-citadel.mp4)

[Wallpaper source on Wallhaven](https://wallhaven.cc/w/e7p8zr)

### Vigil

[![Vigil](backgrounds/2-vigil.jpg)](backgrounds/intros/2-vigil.mp4)

[Wallpaper source on Wallhaven](https://wallhaven.cc/w/j8wkjq)

## Installation

Back up any local edits first. The installer replaces the existing theme directory and applies the new copy. Git needs read access to the repository.

```bash
omarchy theme install https://github.com/alihancaliskanx/omarchy-gothic-vespers-theme.git
```

## Usage

Apply Gothic Vespers from the installed themes.

```bash
omarchy theme set "Gothic Vespers"
```

Switch to the next wallpaper.

```bash
omarchy theme bg next
```

If the wallpaper appears without its intro, check that Hyprland animations are on and enable background intros for all themes.

```bash
omarchy theme bg intro enable
```
