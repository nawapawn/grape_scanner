# Grape Scanner AI — Vineyard Intelligence

## Product surface

An agricultural computer vision tool for grape growers and vineyard caretakers to scan grape leaves, review seven model classes, compare visual examples, and save field notes. The primary screen is an operational scanner. AI confidence and guidance must remain clear and must not be presented as a professional confirmation of disease.

## Visual direction

- Modern Vineyard Intelligence: spacious, precise, photographic, and grounded in the vineyard.
- Use real grape-leaf and vineyard photography as the primary visual material.
- Purple is the brand action color; green signals plant health and system readiness.
- Desktop keeps preview and diagnosis together. Mobile is composed for touch, with stacked results, horizontally scrollable samples, and fixed bottom navigation.
- Use a compact fixed-width desktop sidebar; collapse it to a horizontal strip on tablet and a bottom bar on mobile.
- Keep the interface sparse. Avoid decorative gradients, invented metrics, and unsupported product features.

## Tokens

| Role | Value |
| --- | --- |
| Canvas | `#F8F6FC` |
| Surface | `#FFFFFF` |
| Primary | `#655AB5` |
| Secondary | `#A07BE6` |
| Accent | `#B8F226` |
| Success | `#5EC4A5` |
| Text | `#1C1930` |
| Muted text | `#625D70` |
| Border | `#EAE6F1` |

Typography uses Google Sans where installed, Noto Sans Thai for Thai glyphs, and Inter as a Latin fallback. Use 8px, 12px, and 20px radii for small, medium, and large surfaces. Interactive controls must retain visible keyboard focus and readable contrast.

## Responsive behavior

- Desktop (1024px and above): fixed left navigation, compact top bar, photographic hero, two-column scan and diagnosis workspace, and seven-item gallery.
- Tablet (768–1023px): horizontal navigation and a naturally stacked workspace as width narrows.
- Mobile (360–767px): fixed bottom navigation, single-column scanner and diagnosis, horizontally scrollable disease samples, touch-friendly controls, and safe-area padding.
- Prevent horizontal page overflow; only the disease sample strip and data table may scroll horizontally.

## Asset notes

`assets/grape-leaf-camera.jpg` and `assets/vineyard-header.jpg` are generated photo-style images compressed as JPEG. `assets/diseases/` contains local disease sample photography. `assets/grape-leaf-mark.svg` is the scalable vector brand mark and favicon. The TensorFlow.js / Teachable Machine model remains an external dependency.
