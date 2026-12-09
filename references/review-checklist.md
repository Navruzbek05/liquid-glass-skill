# Review checklist: is this really Liquid Glass?

When reviewing UI code, output a markdown **table** with Before / After columns (not a list). One row per finding.

| Before | After | Why |
|---|---|---|
| `backdrop-filter: blur(20px)` on a card | Frost 3px + refraction filter + lit rim, or drop glass | Blur alone is "frosted glass" (2020 glassmorphism), not Liquid Glass. The bend at the rim is the signature |
| Glass on a whole page section / modal body | Solid `--lg-surface` for content, glass only for controls | Glass is the functional layer above content, not the content |
| Glass inside glass | One glass layer; nested controls use `--lg-selection` fills | Stacked backdrops go muddy and cost a second filter pass |
| Glass over a flat colour | Add detail behind it, or use a plain surface | No detail = no refraction visible |
| `border: 1px solid rgba(255,255,255,.3)` | `inset 0 0 0 .5px var(--lg-edge)` + canvas rim | A uniform border looks like a sticker; real rim is lit from one corner |
| `transition: transform .2s ease` on press | Spring from `motion.md` (touch grows 15 px, overshoots) | Linear/ease feels like CSS, not material |
| Text 13px on glass over a photo | Check contrast on the worst backdrop region, 4.5:1; bold or larger if it fails | Translucent surfaces fail contrast first |
| Icon button without label | `aria-label` | Required, glisse does not add one |
| Same filter reused for different sizes | One filter per `w-h-r`, rebuilt on resize | Map is baked at size; reuse stretches the rim |
| Map generated on every frame/scroll | Generate once, cache by size, idle-callback on resize | Canvas pixel loop is O(w*h) |

## Pass/fail gates

1. **Optical**: at 4x zoom, content at the rim visibly bends outward, with a faint red/blue fringe. Centre is undistorted.
2. **Rim**: bright at the top-left edge, faint bottom-right, 0.5px edge line everywhere, no uniform white border.
3. **Fallback**: with the filter off (Firefox/Safari, or comment it out) it still reads as glass: blur + saturate + rim.
4. **A11y**: `prefers-reduced-transparency` / `prefers-contrast: more` -> opaque `--lg-surface`, no backdrop-filter. `prefers-reduced-motion` -> no springs. Visible `:focus-visible` ring (`2px solid var(--lg-ring)`, offset 2px). Roles: `switch`, `radiogroup`, `tablist`, `menu`.
5. **Both themes**: toggle `data-theme` and the OS scheme; tokens, not hard-coded colours.
6. **Perf**: no more than a handful of filtered elements on screen; moving lensed content in Safari stays small (~40 ms/frame at 1200x800@2x).
7. **Touch**: vertical scroll still works over draggable controls (`touch-action: pan-y`), 44 px minimum hit area.

## Where glass belongs

Yes: tab bars, toolbars, floating action buttons, switches/sliders thumbs, segmented controls, menus/popovers, search fields, sheet grabbers, small overlays over media.
No: article text, tables, forms body, sidebars full of content, large cards, anything the user must read for long.
