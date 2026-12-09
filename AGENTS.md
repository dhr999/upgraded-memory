# AGENTS.md — Engagement Invite Webpage

> A single-file, zero-build, responsive wedding invitation with a two-part envelope intro animation.  
> **Stack**: vanilla HTML/CSS/JS, Google Fonts, self-contained in `index.html` (~30 KB gzipped).

---

## Ground Rules

- **Never commit, stage, push, amend or otherwise write to git history unless the user explicitly asks for it in that message.** Make the edits, leave them in the working tree, and report what changed.
- Do not rewrite or re-encode the envelope art; it is used at full resolution and cropped/positioned with CSS only.

---

## Quick Start

```bash
# Serve locally (any static server)
npx serve .          # or: python3 -m http.server 8000
# open http://localhost:8000
```

No build step, no dependencies, no bundler. Just open `index.html` in a browser.

---

## Architecture Overview

```
index.html
├── <head>
│   ├── CSS custom properties (colors, fonts, procedural textures)
│   ├── <style> block — all styles inline (~2 KB gz)
│   └── Google Fonts preconnect (Gentium Book Plus + Pinyon Script)
├── <body class="locked">
│   ├── <svg> symbol defs (lemon, satin filter, subtle glow filter)
│   ├── <section class="intro"> — two-part envelope animation
│   │   ├── <div class="bg"> — full-bleed petal field (CSS crop of body webp)
│   │   ├── <div class="env"> (click/tap target, 9:16 stage)
│   │   │   ├── <div class="slide"> → <img class="env-body">  assets/envelope-body.webp
│   │   │   └── <div class="flap">  → <img>                    assets/envelope-flap.webp
│   │   └── <p class="hint">Tap to open</p>
│   └── <main class="invite"> — the invitation page
│       ├── <header class="hero"> — names, date, venue, animated coast/sea
│       ├── <section class="details"> — date / time / venue cards
│       ├── <section class="dresscode"> — coastal chic note
│       ├── <section class="rsvp"> — WhatsApp / email RSVP form
│       └── <footer> — monogram + note
└── <script> — all JS inline at end of body
    ├── CONFIG / TXT objects (single source of truth for copy)
    ├── data-bind hydration (declarative text injection)
    ├── intro sequence (envelope open → hero reveal)
    ├── IntersectionObserver scroll-reveal (.rv → .rv.in)
    ├── calendar .ics generator
    └── RSVP form → WhatsApp / mailto deep links
```

---

## Key Design Tokens (`:root`)

| Token | Value | Usage |
|-------|-------|-------|
| `--navy` | `#164b73` | Primary dark, headings |
| `--blue` | `#2c7db3` | Links, accents |
| `--sea` | `#5fa8d3` | Mid blues |
| `--sky` | `#a9d4ec` | Light blues |
| `--mist` | `#dcedf7` | Backgrounds |
| `--foam` | `#f6fbfe` | Page base bg |
| `--lemon` | `#f7e8a4` | Warm accent (lemon SVG) |
| `--apricot` | `#f9dcc6` | Warm accent |
| `--blush` | `#f4d3d8` | Warm accent |
| `--sage` | `#cfe0cc` | Warm accent |
| `--cream` | `#fffaf1` | Card surfaces |
| `--ink` | `#1d3a52` | Body text |
| `--script` | `Pinyon Script…` | Display/cursive |
| `--serif` | `Gentium Book Plus…` | Headings/body |
| `--paper` | SVG `feTurbulence` | Paper texture bg |
| `--fibre` | SVG `feTurbulence` | Fine fibre texture |
| `--tile` | SVG pattern | Subtle geometric tile |

> **Procedural textures** (`--paper`, `--fibre`, `--tile`) are inline SVG filters encoded as data URLs. They render entirely in CSS — no external image files.

---

## Envelope Intro — How It Works

### Assets
- `assets/envelope-body.webp` — envelope face (rounded rect with concave mouth + Bengali text), 1568×784, alpha
- `assets/envelope-flap.webp` — envelope flap (downward V with Ganesha monogram), 1568×784, alpha

Both are used **as-is at full resolution**. All cropping and positioning is done in CSS — do not re-export or re-encode them (that loses resolution).

### Markup
```html
<section class="intro" id="intro">
  <div class="bg" aria-hidden="true"></div>
  <div class="env" id="env" role="button" tabindex="0" aria-label="Tap to open your invitation">
    <div class="slide">
      <img class="env-body" src="assets/envelope-body.webp" alt="" draggable="false">
    </div>
    <div class="flap" aria-hidden="true"><img src="assets/envelope-flap.webp" alt="" draggable="false"></div>
  </div>
  <p class="hint" id="hint">Tap to open</p>
</section>
```

### Layout & Cropping (CSS only)
The intro is a portrait stage that covers the viewport:
- `--u: max(100vw, 56.25svh)` — width of a 9:16 stage; its height is `--u * 16/9`, so it always fills the screen height and crops horizontally when needed.
- `--z: 2.31` — **zoom factor**. The whole envelope is scaled up so the flap's flat top edge lands exactly on the top of the screen and the envelope face still reaches the bottom. This is the single knob for the crop level; `2.31` is the value that satisfies both constraints (the layout is height-proportional, so it holds at every aspect ratio).
- `.bg` — full-viewport soft-focus petal field, made by cropping the body webp at 8× (`background-size: 800%`, positioned away from the text and the rounded border). Covers any aspect ratio with no dark gutters. It backs the **closed** envelope only: `.intro.open .bg` fades it out (0.5s, 0.1s delay) so the hero shows through the opening gap — the invitation opens straight onto the Amalfi hero, no petal interlude.
- `.env-body` — the envelope face at `--bodyw: min(152vw, 1.25 * --u) * --z`, top at `--z * 9.3svh - --bodyw * .01595`, so its image bottom sits at `100svh`. Carries `filter:url(#ink)` (see *Keeping the ink clean*). Its bottom/side **feather is scoped to `body:not(.opened)`** — see *The paper is solid once it opens*.
- `.flap` — the V at `--flapw: min(104vw, .855 * --u) * --z`, top at `--flapw * -.01722 - 1px`, which puts its flat top edge (3.44% down the image) 1px above the screen top so it is clipped, never faded. `transform-origin: 50% 3.44%` is that same line, so the flap **folds on the top edge of the screen**.
- `.hint` — "Tap to open", **transparent** background, pulse animation.

### Animation
| Selector | Purpose |
|----------|---------|
| `.intro` | Fixed full-screen overlay, `overflow:hidden`, petal field |
| `.env` | Centered 9:16 stage, `perspective:1500px` (the flap folds in 3D) |
| `.slide` | Wraps the face; `.intro.open .slide { transform: translateY(100%) }` — face slides **down** (2.8s) |
| `.flap img` | `.intro.open .flap img { transform: rotateX(180deg) }` — flap **folds forward** on the screen's top edge (2.2s, 0.2s delay). The angle is **positive** so the flap tips toward the viewer: it grows under `perspective` as it lifts, thins to an edge at 90°, then vanishes (`backface-visibility:hidden`). Negative would tip it away and shrink it instead. |
| `.intro.leave` | Retires the overlay (1.6s) once the envelope has gone — the hero is already showing by then |
| `.intro.open .bg` | Fades the petal field out (0.5s, 0.1s delay) so the hero shows through the opening gap |

Easing uses custom cubic-beziers for a physical "heavy paper" feel:
- Face: `cubic-bezier(.5,.02,.2,1)` — slow start, long glide
- Flap: `cubic-bezier(.5,.05,.3,1)`, 0.2s delay — delayed, snappy fold

### Keeping the ink clean (do not remove `#ink`)

The white Bengali blessing and the Ganesha monogram are *not* opaque in the WebP
assets: the ink sits on a semi-transparent bed. Measured inside the text box of
`envelope-body.webp`, 13% of the pixels are α 1–254 (mean α 183, down to α 12).
Over the dark petals that bed is invisible; the moment the Amalfi page shows
behind the envelope it composites as a blotchy dark halo around every letter.

`<filter id="ink">` in the shared `<svg>` defs pushes the alpha up
(`feFuncA type="linear" slope="6"` → everything above α≈0.17 becomes solid), and
`.env-body` / `.flap img` apply it. The inks become opaque, the genuine
silhouette antialiasing (α≈0) keeps its ramp, and the ink is unchanged
(measured: 19,673 vs 19,671 "core white" pixels, filter on vs off, DPR 3).

Rules of thumb:
- Anything that makes the backdrop brighter behind the envelope needs this filter.
- An earlier "cure" was moving the layers from a CSS transition to a
  `requestAnimationFrame` loop that snapped `translateY` to device pixels. That
  was a red herring: resampling only softens edges, it never adds the dark
  speckle. Keep the plain CSS transitions (and the `rotateX` fold).
- If the assets are ever replaced with **true vector ink** (paths from the design
  source, curves + counters), the filter becomes redundant.

### The paper is solid once it opens (do not mask `.env-body` unconditionally)

The face used to carry a permanent `mask-image` that faded its bottom (from 62%
down) and its sides into the petal field. That is invisible while the envelope
sits on the dark petals — the backdrop is a blurred crop of the *same* image, so
measured difference is only ~2.5/255 luma — but the moment `.bg` fades out the
feather is laid over the bright hero and the bottom third of the card reads as
**see-through**: the sea, boats and village show through the paper.

So the feather is scoped to the shut state:

```css
.env-body{ /* solid paper, filter:url(#ink), geometry */ }
body:not(.opened) .env-body{ /* the bottom + side mask */ }
```

`open()` adds `body.opened` one line before `intro.open` (and the reduced-motion
path adds it in `reveal()`), so the mask is gone on the tap, not 2s later. The
closed state is pixel-identical; the only change is a ~2.5 luma step in the
bottom band for one frame while the petals are still behind it.

Verify "solid" by rendering each open frame twice — once normally, once with the
page painted flat magenta and its children hidden — then diffing. Restrict the
diff to the **interior** of the paper: the browser antialiases the card's rounded
rim, so the outermost pixels legitimately blend with whatever is behind them and
will always differ against a contrasting backdrop. Erode the artwork-alpha mask
by ~4 device px before counting.

Measured that way: 0 differing interior pixels at 390×844 DPR 2 and 3
(t = 0/150/300/600/1000 ms) and at 1440×900 (t = 600 ms, 578k paper pixels,
max channel diff 0). At 844×390 the raw (uneroded) mask flagged 14 pixels, all
on the two rounded corners — i.e. rim only, no paper interior.

### Asset contract (swapping the artwork)

The intro is pure CSS keyed to a handful of percentages, so new artwork is a
straight file swap — `assets/envelope-body.webp` and `assets/envelope-flap.webp`,
both **1568×784 (2:1) with alpha**. Nothing in JS reads a pixel. But these
numbers are measured *off the current art* and must be re-derived if the
composition moves:

| Knob | Where | Tied to |
|------|-------|---------|
| `--z: 2.31` | `.intro` | crop zoom: flap's flat edge → screen top, face bottom → `100svh` |
| `transform-origin: 50% 3.44%`, `top: … * -.01722 - 1px` | `.flap`, `.flap img` | how far down the flap file its straight top edge sits |
| `top: … - var(--bodyw) * .01595` | `.env-body` | the face's bottom edge / rounded border inset |
| `background-size: 800% auto; background-position: 20% 45%` | `.bg` | a petal-only window of the body file, clear of ink and border |
| `#ink` filter | `.env-body`, `.flap img` | needed only if the new ink is soft-alpha; opaque ink → drop it |

If the new art keeps the same composition (flap = the V with its flat edge in the
same place, body = the face with the mouth curve and blessing in the same place),
usually only the `.bg` crop needs a look.

### JS Sequence (`intro` IIFE)
```js
function open(){
  hint.classList.add('gone');           // fade out "Tap to open"
  startPage();                          // hero text staggers in behind the opening gap
  if (reducedMotion) { reveal(); return; }
  body.classList.add('opened');         // hero sits behind while the envelope opens
  intro.classList.add('open');          // face drops, flap folds, .bg fades away
  setTimeout(reveal, 2000);             // then retire the overlay
}
function reveal(){
  intro.classList.add('leave');         // 1.6s fade
  body.classList.remove('locked');      // re-enable scroll
  body.classList.add('opened');         // reveal .invite
  setTimeout(() => intro.style.display='none', 2000);
}
```
- Respects `prefers-reduced-motion` → instant reveal
- Keyboard accessible (`Enter` / `Space` on `#env`)

---

## Invitation Page — Sections

### Hero (`header.hero`)
- Full-screen (`min-height: 100svh`), layered gradient sky→sea→sand
- Animated elements (CSS only):
  - `.sun` — radial gradient glow
  - `.cloud` — `drift2` infinite linear animation
  - `.gull` — simple SVG path, positioned absolutely
  - `.coast` / waves — inline SVG generated at load (`buildCoast()`), three drifting wave layers

### Details (`.details`)
Three side-by-side cards (date / time / venue) with `data-bind` hydration.

### Dress Code (`.dresscode`)
Single column, script + serif mix.

### RSVP (`.rsvp`)
- Form with name + guest count
- Two buttons (`data-a="yes"`, `data-a="no"`)
- On submit → constructs WhatsApp deep link (if `CONFIG.whatsapp`) or `mailto:` with prefilled message
- No backend — entirely client-side deep link

---

## Content Configuration

All copy lives in two objects at the top of the script block:

```js
const CONFIG = {
  nameA: "Sofia",
  nameB: "Luca",
  host: "Together with their families",
  date: "2027-02-20T18:30:00",        // ISO local
  timeNote: "Doors open at golden hour",
  venue: "Villa Rosa",
  address: "Via Marina 12, Positano, Italy",
  place: "Amalfi Coast, Italy",
  rsvpBy: "31 January 2027",
  rsvpEmail: "you@example.com",
  whatsapp: "",                        // e.g. "447700900123" (no +)
  dressTitle: "Coastal chic",
  dressText: "Think linen, silk and sea breezes…"
};

const TXT = {
  host: CONFIG.host,
  nameA: CONFIG.nameA,
  nameB: CONFIG.nameB,
  weekday: "Saturday",
  dateShort: "20 Feb 2027",
  dateRest: "20th February 2027",
  time: "18:30",
  timeNote: CONFIG.timeNote,
  venue: CONFIG.venue,
  address: CONFIG.address,
  place: CONFIG.place,
  rsvpBy: CONFIG.rsvpBy,
  dressTitle: CONFIG.dressTitle,
  dressText: CONFIG.dressText
};
```

Elements with `data-bind="key"` are hydrated once on load:
```js
document.querySelectorAll('[data-bind]').forEach(el => {
  el.textContent = TXT[el.dataset.bind] ?? '';
});
```

---

## Adding / Changing Content

1. **Names / date / venue** → edit `CONFIG` (script block) — everything else derives.
2. **Fonts** → swap Google Fonts URL in `<head>` + update `--script` / `--serif` / `--sans`.
3. **Colors** → edit `:root` custom properties.
4. **Envelope artwork** → replace `assets/envelope-body.webp` and `assets/envelope-flap.webp` (keep 1568×784, 2:1, alpha). The CSS crops assume that frame; no re-encoding is needed.
5. **Hero coast/waves** → modify `buildCoast()` in script (procedural SVG paths).

---

## Accessibility & Motion

- `prefers-reduced-motion: reduce` → intro skips animation, instant reveal; all transitions/animations disabled via the media query near the end of the style block.
- Semantic HTML: `<section aria-label>`, `<button role="button" tabindex="0">`, `aria-label` on interactive elements.
- Focus styles preserved (`outline:none` only with custom `:focus-visible` equivalent via `-webkit-tap-highlight-color`).
- Color contrast: all text on backgrounds meets WCAG AA (navy on foam/cream, white on navy).

---

## Performance Notes

- **Single HTML file** (~30 KB gz) — no JS/CSS bundles, no framework.
- **Fonts**: `preconnect` + `display=swap`; only two families.
- **Images**: Two WebP assets (~95 KB + ~88 KB) with alpha; loaded once, cached.
- **Procedural textures**: Inline SVG data URLs — zero requests, GPU-friendly filters.
- **No third-party JS** — no analytics, no tracking, no CDN JS.
- **First paint**: Hero gradient + text only; coast SVG built once on `DOMContentLoaded`.

---

## Browser Support

| Feature | Minimum |
|---------|---------|
| CSS custom properties | Chrome 49 / FF 31 / Safari 9.1 / Edge 16 |
| `aspect-ratio` | Chrome 88 / FF 89 / Safari 15 / Edge 88 |
| `100svh` / `dvh` | Chrome 108 / FF 101 / Safari 15.4 / Edge 108 |
| `prefers-reduced-motion` | Chrome 74 / FF 63 / Safari 10.1 / Edge 79 |
| WebP (alpha) | All modern (2018+) |
| `IntersectionObserver` | Chrome 51 / FF 55 / Safari 12.1 / Edge 16 |

Graceful degradation: on older browsers the envelope still works (fallback to `100vh`), animations run, content is readable.

---

## File Layout

```
upgraded-memory/
├── index.html          # everything (HTML + CSS + JS)
├── assets/
│   ├── envelope-body.webp
│   └── envelope-flap.webp
└── AGENTS.md           # this file
```

---

## Common Tasks

| Task | How |
|------|-----|
| Change couple names | Edit `CONFIG.nameA` / `CONFIG.nameB` |
| Change date | Edit `CONFIG.date` (ISO) + `TXT.dateShort` / `TXT.weekday` |
| Change venue | Edit `CONFIG.venue` / `CONFIG.address` / `CONFIG.place` |
| Enable WhatsApp RSVP | Set `CONFIG.whatsapp = "447700900123"` (country code, no +) |
| Swap envelope art | Replace `assets/envelope-*.webp` (keep 2:1, alpha), then re-check the knobs in *Asset contract* |
| Adjust animation speed | Tweak the transition durations in `.slide` / `.flap img`, and the `.intro.leave` fade |
| Add a section | Duplicate `.details` block, add `data-bind` keys to `TXT` |

---

## Gotchas

1. **Don't minify the HTML** — the inline SVG data URLs in `:root` are fragile to whitespace changes. If you must minify, use a tool that preserves data URLs intact.
2. **`buildCoast()` runs once** on load — it writes procedural SVG paths into `<svg id="coast">`. If you hot-reload CSS only, the coast won't update (full reload needed).
3. **`body.locked`** prevents scroll during intro; removed in `reveal()`. Don't add global `overflow:hidden` elsewhere.
4. **Envelope size** controlled by `--u`, `--flapw`, `--bodyw` and the `--z` zoom in the `.intro` rule — `--z` sets how far the envelope is scaled up (it must stay in sync with the face's bottom edge reaching `100svh`).
5. **No build pipeline** — edits to `index.html` are live immediately. Commit the file directly.

---

## License / Credits

- Fonts: [Gentium Book Plus](https://fonts.google.com/specimen/Gentium+Book+Plus) (SIL OFL), [Pinyon Script](https://fonts.google.com/specimen/Pinyon+Script) (SIL OFL)
- Procedural textures: custom SVG `feTurbulence` filters
- Envelope artwork: derived from user-provided reference images
- Code: vanilla, no external libraries

---

*Generated for the upgraded-memory repo. Keep this file in sync with `index.html` changes.*