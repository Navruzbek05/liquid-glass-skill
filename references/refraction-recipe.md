# Refraction recipe (no React, no dependencies)

Working reference: [`../assets/demo.html`](../assets/demo.html). Copy `profile()`, `maps()`, `glass()` from there; do not re-derive them.
Ported from [glisse](https://github.com/0kzh/glisse) (MIT, Kelvin Zhang), `src/internal/refraction.ts` (`profile`, `selectionMaps`, `selectionLens`). Snell's-law approach: https://kube.io/blog/liquid-glass-css-svg/

## The four layers

| # | Layer | How | Where in `demo.html` |
|---|---|---|---|
| 1 | Frost | `backdrop-filter: blur(3px)` (0px for a lens you want to see through) + `saturate(1.5)` | `.glass` CSS |
| 2 | Refraction | SVG filter used *inside* `backdrop-filter: url(#id)`. A displacement map pushes pixels near the rim outward | `maps()` + `glass()` |
| 3 | Dispersion | Same map applied three times with scale x1.035 (R), x1.0 (G), x0.965 (B), channels recombined | `ray()` in `glass()` |
| 4 | Lit rim | Canvas-drawn white highlight as `background-image`, light from top-left, plus a 0.5px edge line and `0 1px 3px` drop | `--lg-rim`, `.glass` CSS |

## Math (why it looks like glass, not blur)

- Bezel = the band of width `bezel` px just inside the edge. Only this band bends; the middle stays flat.
- Surface height at depth `t` (0 = edge, 1 = inner): `surface = (1 - (1-t)^4)^(1/4)` (squircle, iOS-like, no hard kink).
- Surface angle `incident = atan((1-t)^3 / surface^3)`; `refracted = asin(sin(incident) / 1.5)` (n = 1.5).
- Shift = `tan(incident - refracted) * (thickness + surface * bezel)`, sampled 128x, bilinear.
- Map encoding: `R = 127.5 + nx*shift/max*127.5`, `G` same with `ny`, `B = 128`, `A = 255`. 128 = no displacement. Filter `scale = max * 2`.
- Defaults: `bezel = clamp(0.12 * shortSide, 4, 10)` px, `thickness = clamp(0.2 * shortSide, 8, 24)`. Big lens (210x150) needs `bezel ~ 38` to read as a dome; the demo passes `{bezel: 38}`.

## SVG filter chain (must be exactly this shape)

```
feImage(map) -> field
feDisplacementMap(SourceGraphic, field, scale*1.035, R,G) -> feColorMatrix(keep R) -> r
feDisplacementMap(SourceGraphic, field, scale*1.000, R,G) -> feColorMatrix(keep G) -> g
feDisplacementMap(SourceGraphic, field, scale*0.965, R,G) -> feColorMatrix(keep B) -> b
feComposite arithmetic k2=1 k3=1: r+g -> rg;  rg+b -> out
```

Required attributes: `filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse" color-interpolation-filters="sRGB"`, filter region `x=0 y=0 width=W height=H` in element px, `feImage preserveAspectRatio="none"`. Without `sRGB`, the 128 = neutral encoding drifts and the whole image shifts.

Apply: `backdrop-filter: blur(3px) url(#id) saturate(1.5)`.

## Rules that bite

- One filter **per size and radius**. The map is baked at that size. Cache by `w-h-r`; rebuild on resize (`ResizeObserver`, debounce to idle). Moving the element does not need a refit.
- Cap canvas density at 2 (glisse caps rim at 3). Map generation is O(pixels); never run it per frame.
- Radius from `border-top-left-radius`, clamped to `min(w,h)/2`. Percent radii need converting to px first.
- Theme change: rim highlight is theme-independent here. glisse adds `--lg-rim-shine` (0.3 light / 0.13 dark) to tune rim strength; add a global alpha to the highlight if rims look harsh on light pages.

## Browser matrix (from glisse source; only Chromium tested in the demo)

| Engine | Live backdrop refraction | What you get |
|---|---|---|
| Chromium (Chrome, Edge, Arc, Electron) | Yes, `backdrop-filter: url(#id)` | Full effect. Detect with `/Chrom(?:e|ium)\//.test(navigator.userAgent)` |
| WebKit (Safari, **all iOS browsers**) | No | Blur + saturate + lit rim. Filters on HTML elements need `objectBoundingBox` units and paint nothing outside the element |
| Firefox | No | Blur + saturate + lit rim |

The demo skips the filter off-Chromium (`REFRACTS` guard) and keeps frost + rim: acceptable degradation, still reads as glass.

## Upgrade path (not in the demo)

For refraction in every browser, glisse filters **marked content** instead of the live backdrop: `data-glisse-backdrop` on the element behind the glass, one lens filter placed where the glass stands, updated each frame (`src/internal/lens.ts`, `createLens`, ~880 lines: pull maps per axis, erf falloff, ink mode for text). WebKit caveats from that file: per-pass scales in bounding-box units, needs room around the content, caches filter output until the **id changes** (new id on every move), and costs ~40 ms/frame on 1200x800@2x, so keep lensed content small. In React just use glisse's `<Glass>`; do not port `lens.ts` by hand.

## Gotchas seen in the demo

- `all: unset` on the glass element wipes `position`, `background`, `backdrop-filter`. Use `border:0; font:inherit; color:inherit` instead.
- Refraction needs detail behind the glass (text, stripes, photo). Over a flat gradient it looks like plain blur.
