---
name: liquid-glass
description: Build Apple iOS 26 "Liquid Glass" UI for the web, with real refraction, chromatic dispersion and a lit rim, not just blur. Use when the user asks for liquid glass, glassmorphism, frosted or translucent UI, glass tab bar / switch / slider / button / menu / navbar, iOS 26 or macOS Tahoe style, backdrop-filter, or SVG displacement/refraction. Covers the React library glisse, a dependency-free CSS+SVG recipe for any framework, theming, accessibility fallbacks, spring motion and a review checklist. Also triggers on Russian requests - "стеклянный интерфейс", "жидкое стекло", "эффект стекла iOS 26".
---

# Liquid Glass

Real Liquid Glass bends what is behind it. `backdrop-filter: blur()` alone is 2020-style glassmorphism, not this. Source of truth: [glisse](https://github.com/0kzh/glisse) (MIT, Kelvin Zhang) - "a faithful implementation of Apple's Liquid Glass for the web" - demo at https://glisse.kelvinzhang.ca.

## 1. Should this be glass at all?

Glass is the **functional layer floating above content**: tab bars, toolbars, floating buttons, switch/slider thumbs, segmented controls, menus, search fields, small overlays on media.
Not glass: body text, tables, big cards, full sidebars, form bodies, glass-on-glass. Content stays on solid `--lg-surface`. Needs detail behind it (photo, text, pattern) - over a flat colour refraction is invisible.

If the request puts glass on large reading surfaces, say so in one line and use glass for controls only.

## 2. Pick the path

```
React 18+ project?
  yes -> npm i glisse, use its components      -> references/glisse-api.md
  no  -> (Vue / Svelte / vanilla / Tailwind / Astro) CSS + SVG recipe
         copy glass() from assets/demo.html    -> references/refraction-recipe.md
```

Hybrid on purpose: do not hand-port glisse's `lens.ts` (880 lines) into a non-React app. The recipe covers panels, pills, thumbs and tab bars; if the user needs every-browser refraction in non-React, say that is the ceiling and offer to reconsider.

## 3. Anatomy (all four, or it is not Liquid Glass)

1. **Frost**: `blur(3px) saturate(1.5)` (`--lg-blur: 0px` for a see-through lens).
2. **Refraction**: displacement map by Snell's law (n = 1.5) through a squircle bezel, via SVG filter in `backdrop-filter: url(#id)`. Only the rim band bends.
3. **Dispersion**: R/G/B displaced at x1.035 / x1 / x0.965.
4. **Lit rim**: white highlight from top-left, 0.5px `--lg-edge` line, soft drop `0 1px 3px var(--lg-drop)`.

Tuning defaults: bend 0.45, dispersion 0.4, rim shine 0.3 light / 0.13 dark, slider bend 0.75, tab bar bend 0.2 dispersion 2.

## 4. Theming

Use `--lg-*` tokens (full table in `references/glisse-api.md`). Light on `:root`, dark on `[data-theme="dark"]` and `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`. Never hard-code glass colours; accent is `--lg-fill`, switch-on `--lg-on`, focus `--lg-ring`.

## 5. Browser reality

| Engine | Result |
|---|---|
| Chromium | Full live-backdrop refraction |
| Safari / all iOS browsers, Firefox | Frost + lit rim only. In React, `data-glisse-backdrop` content behind a `<Glass>` still bends everywhere |

Always keep the fallback looking good (blur + saturate + rim). Feature-detect with `/Chrom(?:e|ium)\//.test(navigator.userAgent)`; there is no reliable `@supports` for SVG backdrop filters.

## 6. Accessibility (non-negotiable; glisse itself omits the first two)

```css
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  .glass { background-color: var(--lg-surface); background-image: none;
           -webkit-backdrop-filter: none; backdrop-filter: none; }
}
@media (prefers-reduced-motion: reduce) { /* springs snap, transitions off */ }
```

- `prefers-reduced-transparency` support is still partial; the rule is harmless where unsupported.
- Contrast 4.5:1 for text, checked on the **worst** part of the backdrop; if it fails, use a surface or bolder type.
- `:focus-visible { outline: 2px solid var(--lg-ring); outline-offset: 2px }`.
- Icon-only controls: `aria-label`. Roles: `switch`, `radiogroup`/`radio`, `tablist`/`tab`, `menu`/`menuitem`. Decorative lenses `aria-hidden`.
- Draggable controls: `touch-action: pan-y` so the page still scrolls; hit area >= 44px.

## 7. Motion

Use springs, not eases: press grows 6px (mouse) / 15px (touch, overshoots on release), thumb lifts into a lens while held, 150 ms hold before a touch belongs to the control. Exact `(stiffness, damping)` pairs and a 12-line spring: `references/motion.md`.

## 8. Doing the work

1. Decide scope (section 1), then path (section 2). In React, import from `glisse`; do not rebuild Button/Switch/TabBar.
2. Non-React: copy `profile`, `maps`, `glass` from `assets/demo.html`, add the `.glass` CSS block, call `glass(el)` per element after layout, rebuild on `ResizeObserver` (cache by `w-h-r`).
3. Wire tokens, a11y media queries and focus styles in the same pass, not later.
4. Verify in Chromium **and** state what Safari/Firefox will show. Open `assets/demo.html` to compare against the reference look.
5. Reviewing existing UI: use `references/review-checklist.md` (Before/After table).

## Files

| File | Read when |
|---|---|
| `references/glisse-api.md` | Using the React library, tokens, props, tuning vars |
| `references/refraction-recipe.md` | Any non-React build, or explaining how it works |
| `references/motion.md` | Springs, press/lift/drag feel |
| `references/review-checklist.md` | Reviewing or finishing glass UI |
| `assets/demo.html` | Reference implementation, runs by double-click, no build |

Attribution: algorithm and constants from glisse (MIT) and kube.io's Snell's-law article; keep the credit in copied code.
