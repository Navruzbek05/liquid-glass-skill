# Motion: springs that make glass feel physical

Source: glisse `src/internal/{spring,press,segments,hold}.ts`, `switch.tsx`, `slider.tsx`, `menu.tsx`. Values are `(stiffness, damping)` for a damped harmonic oscillator, mass 1, closed-form solution (critical, over- and under-damped), dt clamped at 0.1 s.

| Interaction | Spring(s) | Detail |
|---|---|---|
| Press, mouse | press `(417.6, 29.2)`, release `(230, 23.7)` | Longer side grows **6 px** |
| Press, touch | press `(515, 27.3)`, release `(250, 11.8)` | Grows **15 px**, bounces back **past** rest size on release (underdamped on purpose) |
| Switch thumb position / colour | `(1000, 80)` | Overshoot divided by 22 when dragged past either end |
| Switch / slider lift (thumb becomes a lens) | `(2000, 80)` | Thumb scale `0.65 + 0.25*lift` (switch), `0.6 + 0.4*amount` (slider) |
| Tab bar / segmented, resting slide + lift | `(1024, 58.9)` + `(676, 47.8)` | Lens grows `--lg-lens-grow-x/y` (27 x 20 px bar, 24 x 16 px icons) |
| Tab bar / segmented, while dragging | `(2500, 94)` + `(576, 44.2)` | Stiffer slide so the lens tracks the finger |
| Menu morph open / close | `(600, 46)` / `(900, 57)` | Button morphs into the card; closing is faster |
| Menu scale / drag offset x, y | `(650, 36)` / `(600, 30)` | |

## Rules

- **Hold threshold 150 ms** (`HOLD`): a touch belongs to the control, not the page, only after it rests 150 ms or moves. Keeps scrolling usable (`touch-action: pan-y` on draggable controls, `manipulation` on buttons).
- **Lift**: while held, a thumb/tab becomes a clear lens. Bend grows with lift and fades as it settles, so what's behind never jumps.
- `lift` springs also scale the *refraction strength*, not just size.
- **Reduced motion / hidden tab**: `set(target)` jumps straight to the target (value = target, velocity 0) when `prefers-reduced-motion: reduce` or `document.hidden`. Do the same in any custom spring.
- Hover effects only under `@media (hover: hover) and (pointer: fine)`.
- Without a JS spring, approximate overshoot with `cubic-bezier(.3, 1.5, .5, 1)` at 350 ms (what `demo.html` does for the switch). Fine for toggles; use real springs for drag.

## Minimal spring (copy if you need one outside glisse)

```js
// Semi-implicit Euler is enough for UI at 60 fps. glisse uses the closed form for exactness at any dt.
function spring(value, k, c, paint) {
  let target = value, v = 0, raf = 0, last = 0;
  const tick = t => {
    const dt = Math.min((t - last) / 1000, 0.1); last = t;
    v += (-k * (value - target) - c * v) * dt; value += v * dt;
    paint(value);
    raf = Math.abs(v) + Math.abs(value - target) > 0.001 ? requestAnimationFrame(tick) : 0;
  };
  return to => {
    target = to;
    if (matchMedia('(prefers-reduced-motion: reduce)').matches || document.hidden) { value = to; v = 0; paint(to); return; }
    if (!raf) { last = performance.now(); raf = requestAnimationFrame(tick); }
  };
}
```
