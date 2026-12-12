# Grape Scanner AI — Vineyard Intelligence

## Product surface

An agricultural computer vision tool for growers to scan grape leaves, review seven model classes, compare visual examples, and save field notes. The primary screen is for operating the scanner; clarity, trustworthy status, and camera usability take priority over decorative effects.

## Visual direction

- Modern agricultural dashboard with real leaf and vineyard photography.
- Soft lavender work surface with grape-purple controls, green health states, and deep plum text.
- Keep the scan preview and diagnosis visible together on desktop. Present controls directly below the preview.
- On mobile, stack preview and diagnosis, then use a fixed bottom navigation sized for touch.
- Use photography for the vineyard banner, standby preview, and disease samples. Use SVG for the grape-leaf mark and interface icons.
- Avoid dense decoration, invented diagnostic metrics, and icon glyphs that do not match the SVG set.

## Tokens

| Role | Value |
| --- | --- |
| Canvas | `#FAF9FF` |
| Surface | `#FFFFFF` |
| Primary | `#6336A5` |
| Primary dark | `#4B2787` |
| Lavender | `#EFE7F8` |
| Lavender accent | `#DFCFF1` |
| Success | `#147A52` |
| Success surface | `#EDF7EF` |
| Text | `#211A3B` |
| Muted text | `#665D76` |
| Border | `#E8E0F1` |

Typography uses Prompt for Thai UI and Inter as its Latin companion. Cards use an 18px radius with light neutral elevation. Interactive controls must retain visible keyboard focus and readable contrast.

## Responsive behavior

- Wide screens: fixed left navigation, compact top bar, two-column scanner and diagnosis area, seven-item image gallery below.
- Tablet: navigation becomes a horizontal strip; camera preview and controls adapt to available width.
- Mobile: bottom navigation, single-column scanner and diagnosis, horizontally scrollable disease samples, safe-area padding.

## Asset notes

`assets/grape-leaf-camera.jpg` and `assets/vineyard-header.jpg` are generated photo-style images compressed as JPEG for delivery size. `assets/diseases/` contains local disease sample photography, and `assets/grape-leaf-mark.svg` is the scalable vector brand mark. The model loads from Teachable Machine.
