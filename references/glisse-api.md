# glisse API (React 18+)

`npm install glisse` · MIT · v0.5.0 · https://glisse.kelvinzhang.ca · https://github.com/0kzh/glisse
Styles are injected on import (`import "glisse/styles.css"` is also exported). Peer deps: `react`, `react-dom` >= 18.

```tsx
import { Button, Switch } from "glisse";
<Switch aria-label="Wi-Fi" defaultChecked />
<Button variant="filled">Continue</Button>
```

## Components

| Export | Props (default) | Notes |
|---|---|---|
| `Glass` | `div` attrs | The primitive. Tune via CSS vars below. Mark the content behind it with `data-glisse-backdrop` for refraction in every browser |
| `Button` | `variant: "glass"\|"filled"` (glass), `destructive`, `tint` (any CSS colour), `icon`, `type` ("button") | Icon with no children = 40px circle, **needs `aria-label`**. Docs show Glass / Filled / Tinted / Tinted filled / Destructive / Destructive filled |
| `TabBar` | `items: {value,label,icon?,href?}[]`, `value`/`defaultValue`, `onValueChange`, `link` ("a") | Pass `link={NextLink}` for routing. All items with `href` => `role="navigation"`, `aria-current="page"` |
| `SegmentedControl` | `items: {value,label}[]`, `value`/`defaultValue` (null), `onValueChange` | `role="radiogroup"` |
| `Switch` | `checked`/`defaultChecked` (false), `onCheckedChange` | `role="switch"`, draggable, glass thumb lifts into a lens |
| `Slider` | `value`/`defaultValue` (min), `onValueChange`, `min` 0, `max` 100, `step` 1 | Wraps native `<input type=range>` |
| `Input` | `value`/`defaultValue` (""), `onValueChange`, `icon` | `type="search"` shows a clear button |
| `SearchField` | `Input` preset: `type="search"`, magnifier icon, placeholder "Search" | |
| `Menu` | `items: (MenuItem\|"separator")[]`, `aria-label` (required), `icon` (ellipsis), `align: "start"\|"end"` (end) | `MenuItem`: `label, icon, onSelect, destructive, disabled`. Keys: Arrows, Home/End, Esc, Tab |

All controls take `aria-label` when they have no visible text. Controlled and uncontrolled both work.

## Theming: `--lg-*` tokens

Light = `:root` / `[data-theme="light"]`. Dark = `[data-theme="dark"]` and `@media (prefers-color-scheme: dark)` on `:root:not([data-theme="light"])`. Override on any ancestor.

| Token | Light | Dark |
|---|---|---|
| `--lg-foreground` | `rgb(0 0 0 / .88)` | `#fff` |
| `--lg-muted` | `rgb(60 60 67 / .6)` | `rgb(235 235 245 / .6)` |
| `--lg-glass` | `rgb(255 255 255 / .6)` | `rgb(40 40 40 / .62)` |
| `--lg-glass-active` | `rgb(236 236 240 / .85)` | `rgb(70 70 70 / .62)` |
| `--lg-edge` | `rgb(0 0 0 / .08)` | `rgb(255 255 255 / .08)` |
| `--lg-drop` | `rgb(0 0 0 / .06)` | `transparent` |
| `--lg-selection` | `rgb(0 0 0 / .1)` | `rgb(255 255 255 / .145)` |
| `--lg-lens` / `--lg-lens-drop` | `rgb(0 0 0 / .03)` / `rgb(0 0 0 / .11)` | `rgb(255 255 255 / .055)` / `transparent` |
| `--lg-segment-track` / `-thumb` / `-label` / `-lens` | `rgb(118 118 128 / .12)` / `#fff` / `#000` / `rgb(0 0 0 / .03)` | `transparent` / `rgb(235 235 245 / .3)` / `#fff` / `transparent` |
| `--lg-surface` | `rgb(250 250 252 / .86)` | `rgb(28 28 31 / .86)` |
| `--lg-surface-edge` | `rgb(0 0 0 / .08)` | `rgb(255 255 255 / .13)` |
| `--lg-shadow` | `rgb(25 25 35 / .12)` | `rgb(0 0 0 / .38)` |
| `--lg-highlight` | `rgb(60 60 67 / .09)` | `rgb(235 235 245 / .13)` |
| `--lg-separator` | `rgb(60 60 67 / .15)` | `rgb(235 235 245 / .16)` |
| `--lg-destructive` | `#ff383c` | `#ff4245` |
| `--lg-track` / `--lg-rail` | `rgb(59 59 66 / .3)` / `rgb(0 0 0 / .1)` | `rgb(235 235 245 / .3)` / `rgb(255 255 255 / .1)` |
| `--lg-on` (switch) | `#34c759` | `#30d158` |
| `--lg-fill` (accent) | `#0088ff` | `#0091ff` |
| `--lg-ring` (focus) | `rgb(0 0 0 / .4)` | `rgb(255 255 255 / .5)` |
| `--lg-lens-shine` | `-1.5` | `1` |
| `--lg-rim-shine` | `0.3` | `0.13` |

## Optical tuning (set inline or on an ancestor; read when the glass fits and on each render)

| Variable | Default | Effect |
|---|---|---|
| `--lg-glass-bend` | 0.45 | Refraction strength of `<Glass>` |
| `--lg-glass-dispersion` | 0.4 | Colour split (0.4: red bends 8% more than blue) |
| `--lg-blur` | 3px | Frost. Use `0px` for see-through lenses |
| `--lg-rim-shine` | 0.3 / 0.13 | Rim light strength, 0 to 1 |
| `--lg-switch-bend` | 0.45 | Switch thumb |
| `--lg-slider-bend` | 0.75 | Slider thumb |
| `--lg-tab-bend` / `--lg-tab-dispersion` | 0.2 / 2 | Tab bar lens |
| `--lg-segment-bend` | 0.3 | Segmented control lens |
| `--lg-tint` | `--lg-fill` | Filled Button colour |

Layout knobs (CSS, on `.lg-tab-bar` / `.lg-segmented`): `--lg-tab-width` 84px, `--lg-tab-height` 32px, `--lg-tab-inset`, `--lg-thumb-inset`, `--lg-lens-grow-x` 27px, `--lg-lens-grow-y` 20px. Icon tab bar (`[data-icons]`): 72 x 52, grow 24 / 16.

## Custom glass

```tsx
import { Glass } from "glisse";

<div data-glisse-backdrop><Scene /></div>
<Glass style={{
  width: 210, height: 150, borderRadius: 75, background: "none",
  "--lg-glass-bend": 0.45, "--lg-glass-dispersion": 0.4, "--lg-blur": "0px", "--lg-rim-shine": 0.13,
}} />
```

`background: "none"` removes the white tint so the lens is fully clear. Radius drives the rim shape; use half the shorter side for a pill.

## Known limits (verified in source)

- No `prefers-reduced-transparency`, `prefers-contrast` or `forced-colors` handling. Add the opaque fallback from SKILL.md.
- `prefers-reduced-motion` is honoured in JS springs (they snap) and for the Menu; plain CSS transitions on buttons (200 ms) are not disabled.
- Needs `:has()`, `color-mix()`, `text-box` (`text-box` falls back to line-box centring). Styles are inserted by JS on import, so check SSR output (flash of unstyled glass) in Next.js.
- Only Chromium refracts arbitrary backdrops. Elsewhere only `data-glisse-backdrop` content bends.
