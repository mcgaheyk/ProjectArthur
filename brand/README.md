# Furbeacon brand assets

Furbeacon is the product name for this project (the repository and the code keep the
working name ProjectArthur). This folder holds the logo Kyle chose on 2026-12-04, in every
form development should need. Why it looks this way: `docs/DECISIONS.md`, D-0037.

## The logo

- **Icon:** a pair of ears drawn as one line, over a signal arc and a dot.
- **Wordmark:** `FURBEACON` in Silkscreen Regular, all caps.
- **Two lockups:** horizontal (icon left, name right) and stacked (icon above the name).

The lettering in every file is outlined, so nothing here needs the font installed.

## Colours

| Name | Hex | Use |
|---|---|---|
| Ink | `#17151F` | Ear line and lettering on light grounds |
| Paper | `#F7F2EA` | Ear line and lettering on dark grounds |
| White | `#FFFFFF` | Light ground |
| Black | `#121114` | Dark ground |
| Orange on light | `#E96C00` | Arc and dot on white |
| Orange on dark | `#FF9438` | Arc and dot on black (apricot) |
| Orange text on light | `#BD5700` | Small orange text on white |

The same values are in `colors.css` (custom properties) and `colors.json`.

### Contrast

Measured with the WCAG 2 formula. Graphics and large text need 3:1, small text 4.5:1.

| Pair | Ratio |
|---|---|
| Ink on white | 18.0:1 |
| Paper on black | 16.9:1 |
| Orange on light `#E96C00` on white | 3.2:1 |
| Orange on dark `#FF9438` on black | 8.6:1 |
| Orange text on light `#BD5700` on white | 4.6:1 |

Apricot `#FF9438` is only 2.2:1 on white, which is why white grounds use the deeper
orange. Do not put `#FF9438` on white, and do not set small text in `#E96C00` on white.

## Files

Names end with the ground they are for: `on-light`, `on-dark`, or the one-colour
`black` and `white`.

| Folder | What is in it |
|---|---|
| `svg/` | The masters: `icon`, `logo-horizontal`, `logo-stacked`, `wordmark`, each in four colourings, and `logo-stacked-two-tone` (BEACON in orange) for light and dark |
| `png/` | The same, transparent. Icons at 16 to 1024 px square; logos at 512, 1024 and (horizontal and wordmark) 2048 px wide |
| `app-icon/` | Square app icons, dark and light, as SVG and as PNG from 16 to 1024 px; rounded-corner versions; `furbeacon.ico` (Windows) and `furbeacon.icns` (macOS) |
| `favicon/` | `favicon.svg` (follows the browser's light or dark theme), `favicon.ico`, 16 and 32 px PNGs, `apple-touch-icon.png` |
| `social/` | A 1200 x 630 sharing card, SVG and PNG |

The square app icons are full-bleed, for platforms that cut their own corners. Use the
rounded ones where nothing does.

### On a web page

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

### In Figma

Drag any file from `svg/` onto the canvas. It arrives as editable vectors: the ear line
and the arc are strokes (4 units wide in a 48-unit box, round caps and joins), the dot and
the letters are filled shapes. To set live text beside the logo, the font is Silkscreen
from Google Fonts.

## Using it

- Keep clear space on every side of at least a quarter of the icon's height.
- Smallest sizes: icon 16 px; horizontal logo 120 px wide; stacked logo 80 px wide.
- The two-tone stacked logo puts BEACON in orange. On white that is 3.2:1, so use it only
  at 24 px lettering and up; below that use the plain stacked logo.
- Do not recolour, stretch, outline or add effects. On a photograph or a coloured ground,
  use the one-colour `black` or `white` files.

## The font

Silkscreen is by Jason Kottke, licensed under the SIL Open Font License 1.1
(<https://fonts.google.com/specimen/Silkscreen>). The font file is not in this repository.
