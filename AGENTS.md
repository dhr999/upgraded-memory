# AGENTS.md — Engagement Invite Webpage

> A single-file, zero-build, responsive wedding invitation with a two-part envelope intro animation.  
> **Stack**: vanilla HTML/CSS/JS + GSAP 3 core (vendored locally), Google Fonts, self-contained in `index.html` (~30 KB gzipped).

---

## Ground Rules

- **Never commit, stage, push, amend or otherwise write to git history unless the user explicitly asks for it in that message.** Make the edits, leave them in the working tree, and report what changed.
- The envelope ink is vector: do not flatten the Ganesha/mantra paths back into the petal bitmap. Cropping/positioning stays in CSS.

---

## Quick Start

```bash
# Serve locally (any static server)
npx serve .          # or: python3 -m http.server 8000
# open http://localhost:8000
```

No build step, no bundler. The only local library is vendored GSAP core at `assets/vendor/gsap.min.js`. Serve over HTTP for the envelope mask to apply (`file://` blocks the SVG mask-image via CORS).

---

## Architecture Overview

```
index.html
├── <head>
│   ├── CSS custom properties (colors, fonts, procedural textures)
│   ├── <style> block — all styles inline (~2 KB gz)
│   └── Google Fonts preconnect (Della Respira + Pinyon Script)
├── <body class="locked">
│   ├── <svg> symbol defs (lemon, satin filter, subtle glow filter)
│   ├── <section class="intro"> — two-part envelope animation
│   │   ├── <div class="bg"> — full-bleed petal field (CSS crop of body webp)
│   │   ├── <div class="env"> (click/tap target, 9:16 stage)
│   │   │   ├── <div class="slide"> → <img class="env-body">  assets/envelope-body.svg
│   │   │   └── <div class="flap">  → <img>                    assets/envelope-flap.svg
│   │   └── <p class="hint">Tap to open</p>
│   └── <main class="invite"> — the invitation page
│       ├── <header class="hero"> — illustrated 2:3 scene stage + overlay pieces, names/date/venue
│       ├── <section class="details"> — date / time / venue cards
│       ├── <section class="dresscode"> — coastal chic note
│       ├── <section class="rsvp"> — WhatsApp / email RSVP form
│       └── <footer> — monogram + note
├── <script src="assets/vendor/gsap.min.js"> — GSAP 3 core (v3.15.1, ~73 KB / ~28 KB gz)
└── <script> — all JS inline at end of body
    ├── CONFIG / TXT objects (single source of truth for copy)
    ├── data-bind hydration (declarative text injection)
    ├── intro sequence (envelope open → hero reveal)
    ├── hero sway (GSAP: bunting + balloons, reduced-motion via gsap.matchMedia)
    ├── IntersectionObserver scroll-reveal (.rv → .rv.in)
    ├── calendar .ics generator
    └── RSVP form → WhatsApp / mailto deep links
```

---

## Key Design Tokens (`:root`)

| Token | Value | Usage |
|-------|-------|-------|
| `--plum` | `#54283F` | Heritage plum — primary dark, headings, buttons |
| `--rose` | `#A65F68` | Dusty rose — romantic accent, ampersand, dividers |
| `--rose-deep` | `#84464F` | Text-safe dusty rose for small labels and eyebrows |
| `--oldrose` | `#E7C8C0` | Old rose — hero sky, icon chips, ghost-button hover |
| `--saffron` | `#D99A42` | Saffron — sun, citrus motif, flowers, decorative accents |
| `--parchment` | `#F3E9D8` | Aged parchment — page base background |
| `--plum-deep` | `#2E1322` | Dark intro backdrop / locked page |
| `--cream` | `#FFF9EE` | Card and panel surfaces |
| `--rose-soft` | `#F0DDD8` | Soft derived rose tint for section gradients |
| `--saffron-soft` | `#F1D5A2` | Soft saffron tint for icon chips |
| `--ink` | `#3A2430` | Body text |
| `--script` | `Pinyon Script…` | Display/cursive (names) |
| `--serif` | `Della Respira…` | Headings/body |
| `--paper` | SVG `feTurbulence` | Paper texture bg |
| `--fibre` | SVG `feTurbulence` | Fine fibre texture |
| `--tile` | SVG pattern | Subtle geometric tile |

> **Procedural textures** (`--paper`, `--fibre`, `--tile`) are inline SVG filters encoded as data URLs. They render entirely in CSS — no external image files.

---

## Envelope Intro — How It Works

### Assets
- `assets/envelope-body.svg` — envelope face (rounded rect with concave mouth + white Devanagari mantra). `1774×887` viewBox: a `1568×784` WebP petal field plus 8 white vector paths for the mantra. ~180 KB.
- `assets/envelope-flap.svg` — envelope flap (downward V with Ganesha monogram). `1774×887` viewBox: a `1568×784` WebP petal field plus 21 white vector paths for the Ganesha. ~122 KB.
- `assets/envelope-body.webp` — the original `1568×784` envelope-face bitmap (petals + old raster ink + card alpha), kept **only** as the `.bg` source (the blurred backdrop behind the shut envelope). Its 8× CSS crop is clear of the ink and border; it is not the face.

The SVGs are self-contained (the WebP is a data URL), so they work as ordinary `<img>` sources. The ink stays vector at every zoom; all cropping and positioning is done in CSS.

### Markup
```html
<section class="intro" id="intro">
  <div class="bg" aria-hidden="true"></div>
  <div class="env" id="env" role="button" tabindex="0" aria-label="Tap to open your invitation">
    <div class="slide">
      <img class="env-body" src="assets/envelope-body.svg" alt="" draggable="false">
    </div>
    <div class="flap" aria-hidden="true"><img src="assets/envelope-flap.svg" alt="" draggable="false"></div>
  </div>
  <p class="hint" id="hint">Tap to open</p>
</section>
```

### Layout & Cropping (CSS only)
The intro is a portrait stage that covers the viewport:
- `--u: max(100vw, 56.25svh)` — width of a 9:16 stage; its height is `--u * 16/9`, so it always fills the screen height and crops horizontally when needed.
- `--z: 2.31` — **zoom factor**. The whole envelope is scaled up so the flap's flat top edge lands exactly on the top of the screen and the envelope face still reaches the bottom. This is the single knob for the crop level; `2.31` is the value that satisfies both constraints (the layout is height-proportional, so it holds at every aspect ratio).
- `.bg` — full-viewport soft-focus petal field, made by cropping the body webp at 8× (`background-size: 800%`, positioned away from the text and the rounded border). Covers any aspect ratio with no dark gutters. It backs the **closed** envelope only: `.intro.open .bg` fades it out (0.5s, 0.1s delay) so the hero shows through the opening gap — the invitation opens straight onto the illustrated hero scene, no petal interlude.
- `.env-body` — the envelope face at `--bodyw: min(152vw, 1.25 * --u) * --z`, top at `--z * 9.3svh - --bodyw * .01595`, so its image bottom sits at `100svh`. Its **mouth trim** (own alpha shifted down 8 art units) is always on, and the solid copy is `opacity:0` while shut (revealed on `body.opened`); the bottom/side **feather is a second stacked copy (`.feather`) that fades out on open** — see *The mouth rim is trimmed, the feather is not*.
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

### Vector ink (the `#ink` filter is gone)

The old WebP layers carried the white ink as a semi-transparent raster bed
(measured in `envelope-body.webp`: 13% of the text-box pixels were α 1–254).
Over the dark petals that was invisible, but over the bright hero it composited
as a blotchy dark halo. The `#ink` filter pushed the alpha up to hide it.

The face and flap are now SVGs: the petal field is an embedded WebP, and the
Ganesha / mantra are opaque white `<path>`s. There is no soft-alpha ink left, so
the filter was removed. The vector edges stay clean at every intro zoom and
through the `rotateX` fold, and no halo appears once the hero shows through.

Do not re-flatten the paths into the petal bitmap (or bake them back into a
WebP): that reintroduces the soft-alpha bed the vectors were added to remove.
The plain CSS transitions and the `rotateX` fold are unchanged.

### The mouth rim is trimmed, the feather is not (do not feather the paper unconditionally)

The face carries two masks with different jobs:

1. **The mouth trim** — the card's own alpha shifted down 8 art units
   (`mask-position:0 calc(var(--bodyw)*.00451)`), on `.env-body` permanently.
   The mask source is `envelope-body.svg` itself: its embedded petal alpha is
   clean (252–254 across the mantra), whereas the standalone
   `envelope-body.webp` alpha carries the old raster mantra bed (11% of
   mantra-box pixels <250) and would mottle the vector ink. Do not point this
   mask at the WebP.
   The raster card edge has a bright rim baked into it. The flap's V is steeper
   than the face's mouth, so the gap between them widens toward the screen
   edges and the rim draws a second, brighter arc inside the V. The shift drops
   the visible edge onto the dark petals just inside the rim, so the gap reads
   as the envelope's shadow instead of a second envelope. 8 units ≈ 6.2 CSS px
   at 390×844, and stays 8 art units at every viewport. It stays on through the
   open (removing it would pop the rim back at the tap); it only cuts the mouth
   edge and leaves the card interior at full alpha, so it does not make the
   paper clear.

2. **The bottom/side feather** — gradient layers fading from 62% down and 18%
   in from the sides, on a second stacked copy of the face (`.env-body.feather`,
   same trim mask plus the gradients). Over the dark petal `.bg` the feather is
   invisible (same blurred image, ~2.5/255 luma), but once `.bg` fades out a
   feather on the sliding face would lie over the bright hero and the bottom
   third of the card would read as **see-through**: the hero scene shows through
   the paper. So on open the feather copy simply fades to
   `opacity:0` (.5s, 0.1s delay — synced with the `.bg` fade).

   **The solid base copy is hidden while shut** (`opacity:0`), because it sits
   directly under the feathered copy and would cancel the feather: the SVG card
   has a bright bottom rim/edge baked in (art y≈856–864, then transparent
   padding to 887), and with the base visible that rim drew a hard horizontal
   line over `.bg` just above the viewport bottom on load. With the base hidden,
   the shut face is only the feathered copy and its bottom blends into the petal
   field. At the tap `body.opened` snaps the base to `opacity:1` while the
   feather fades out, so the paper stays solid over the hero through the slide:

```css
.env-body{ /* solid base: trim only, opacity 0 shut -> 1 on body.opened */ }
.env-body.feather{ /* top copy: trim + feather, opacity 1 shut -> 0 on body.opened */ }
body.opened .env-body{opacity:1}
body.opened .env-body.feather{opacity:0}
```

Why a duplicate copy: anything that changes a mask (list swap, or even a
`mask-size` transition) on the sliding layer forces a re-raster of that
~4000px-wide layer in the same frame the slide starts — the face stalls, then
jumps (the reported snap-then-move). Opacity and transform transitions are
compositor-only, so the whole open (`will-change` on `.slide`, `.flap img`,
`.bg`, `.env-body`, `.feather`) animates already-rasterised layers. The base
snap is instant (no transition) so it covers the fading feather pixel-for-pixel
from the first frame. For the same reason `.invite` is painted from load
(`opacity:0` + `inert`, removed in `open()`) instead of flipping `visibility`
at the tap.

Verify "solid" by rendering each open frame twice — once normally, once with the
page painted flat magenta and its children hidden — then diffing. Restrict the
diff to the **interior** of the paper: the browser antialiases the card's rounded
rim, so the outermost pixels legitimately blend with whatever is behind them and
will always differ against a contrasting backdrop. Erode the artwork-alpha mask
by ~4 device px before counting.

Measured that way: 0 differing interior pixels at 390×844 DPR 2 and 3
(t = 0/150/300/600/1000 ms) and at 1440×900 (t = 600 ms, 578k paper pixels,
max channel diff 0). At 844×390 the raw (uneroded) mask flagged 14 pixels, all
on the two rounded corners — i.e. rim only, no paper interior. The mouth trim
does not enter this test: it only cuts the mouth edge (which the eroded mask
excludes) and leaves the card interior at full alpha.

### Asset contract (swapping the artwork)

The intro is pure CSS keyed to a handful of percentages. The two face files are
self-contained SVGs with a `0 0 1774 887` viewBox (2:1), matching the old
1568×784 composition. The petal field is an embedded `1568×784` WebP (q≈0.85);
the ink is vector. Nothing in JS reads a pixel. These numbers are measured *off
the current art* and must be re-derived if the composition moves:

| Knob | Where | Tied to |
|------|-------|---------|
| `--z: 2.31` | `.intro` | crop zoom: flap's flat edge → screen top, face bottom → `100svh` |
| `transform-origin: 50% 3.44%`, `top: … * -.01722 - 1px` | `.flap`, `.flap img` | how far down the flap file its straight top edge sits |
| `top: … - var(--bodyw) * .01595` | `.env-body` | the face's bottom edge / rounded border inset |
| `mask-position: 0 … * .00451` | `.env-body` | 8 art units down: trim the bright mouth rim so it cannot draw a second arc under the flap V |
| `background-size: 800% auto; background-position: 20% 45%` | `.bg` | a petal-only window of `envelope-body.webp`, clear of ink and border |
| `viewBox="0 0 1774 887"`, petal `<image>` at `1774×887` | both SVGs | 2:1 frame; the vector ink is placed in 1774×887 units |

If the new art keeps the same composition (flap = the V with its flat edge in the
same place, body = the face with the mouth curve and blessing in the same place),
usually only the `.bg` crop and the vector path placement need a look.

To rebuild a face SVG: keep the `1774×887` viewBox, embed the petal field as a
`1568×784` WebP data URL, and add the ink as white paths. The flap's Ganesha
paths and the mantra paths are the source of truth for the ink; the `.bg` still
crops the standalone `envelope-body.webp` (keep the crop clear of its ink).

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
The hero is an illustrated **2:3 poster stage** (`assets/hero/scene.svg`,
1024×1536 — pink Mughal arch, bunting, balloons, canal houses and bridge) with
overlay pieces placed in CSS, with the bunting and three balloons gently
swaying via GSAP at independent rhythms.
All copy lives inside `.hero-stage` over a clear sky pocket; nothing in JS
draws or measures the art.

**Markup**
```html
<header class="hero" id="top">
  <div class="hero-backdrop" aria-hidden="true"></div>
  <div class="hero-stage">
    <div class="hero-art" aria-hidden="true">
      <img class="scene" src="assets/hero/scene.svg" alt="" draggable="false">
      <img class="bunting" src="assets/hero/bunting.svg" alt="" draggable="false">
      <img class="scene scene-front" src="assets/hero/scene.svg" alt="" draggable="false">
      <img class="balloon balloon-pink" src="assets/hero/balloon-pink.svg" alt="" draggable="false">
      <img class="balloon balloon-green" src="assets/hero/balloon-sage.svg" alt="" draggable="false">
      <img class="balloon balloon-blue" src="assets/hero/balloon-blue.svg" alt="" draggable="false">
    </div>
    <div class="hero-content">…eyebrow / names / engaged / divider / when / where…</div>
  </div>
  <a class="cue" href="#details">Scroll…</a>
</header>
```

**Layout & responsive**
- `.hero` — `min-height:100svh`, flex-centered, `overflow:hidden`, `isolation:isolate`, pink fallback `#e7a5bb`. `--sw` / `--sh` define the stage size:
  - narrower than 2:3 (phones): `--sw:100vw; --sh:100svh` — the stage is the full viewport and `.scene` `object-fit: cover` fills it edge to edge, cropping the art's side margins only (no letterbox bands, no mask fade).
  - 2:3 and wider (`@media (min-aspect-ratio:2/3)`): `--sh:max(100svh,640px); --sw:calc(var(--sh)*2/3); min-height:var(--sh)`.
- `.hero-backdrop` — blurred `cover` copy of `scene.svg` (`blur(46px) brightness(1.01) saturate(1.04) scale(1.24)`) filling the side bars in poster mode (2:3+); hidden behind the full-bleed stage on phones.
- `.hero-stage` — `position:relative; container-type:size`; typography scales with `cqw` via `clamp()`. On phones `cqw` tracks viewport width.
- `.hero-art .scene` — `inset:0; width/height:100%; object-fit:cover` (full-bleed cover in both modes; poster mode's 2:3 stage matches the art exactly).
- `.hero-art .scene-front` — a second copy of `scene.svg` layered between the bunting and the balloons, masked to the top arch wall (the cream/yellow scalloped band and corner florals) with an inline SVG mask sized `cover` / centered so it follows the scene's `object-fit:cover` crop on every aspect ratio. The bunting ends (pins, upper string, top of the chains) sit behind this wall, so the garland appears hung behind the arch instead of drawn over the wall. The mask only covers wall pixels (plus a few px into the pink, where the duplicate scene pixels are identical and invisible), so no seam shows and no bunting over open sky is clipped. If `scene.svg` is replaced or its arch moves, regenerate the mask path from the new wall contour.
- `.hero-content` — `left:50%; top:34.2%; transform:translateX(-50%); width:90%`, centered column.
- `.cue` — absolute sibling of `.hero-stage` inside `.hero`; translucent cream pill (`rgba(255,247,240,.74)` + backdrop blur) with `nudge` animation.

**Overlay placement (locked in % of the 2:3 stage)**

| Selector | Knob | Value |
|----------|------|-------|
| `.bunting` | `left/top/width` | `9% / 5.5% / 82%` |
| `.balloon-pink` | `left/top/width` | `2.8% / 23.6% / 14.4%` |
| `.balloon-green` | `left/top/width` | `18.6% / 31.4% / 6.4%` |
| `.balloon-blue` | `left/top/width` | `85.4% / 25.3% / 9.7%` |

These were matched against the target arrangement image's bounding boxes.
On phones the stage is the full viewport (not 2:3), so these % values place
overlays relative to the visible screen: overlays stay inside the frame while
the scene behind them crops its side margins.
The **supplied art differs** from that reference (target has navy banners,
red/teal balloons and six parrots; the supplied pieces are the cream lotus
bunting, pink/green/blue balloons and two parrots), so the target is a
placement guide only. The bunting was raised from `8.1%` to `6.4%` and then to `5.5%` so its ends
tuck cleanly behind the arch wall and the panels clear the hero copy.

**Hero sway (GSAP: bunting + balloons)**
- GSAP 3.15.1 core is vendored at `assets/vendor/gsap.min.js` and loaded via
  `<script src="assets/vendor/gsap.min.js"></script>` immediately before the
  inline script. No CDN, no build step.
- The three balloon `<img>`s carry a shared `.balloon` class; `.hero-art
  .balloon{transform-origin:50% 10%}` pivots each near its crown so the basket
  swings below. The bunting's `transform-origin: 50% 5%` pivots it at its top
  string line. All overlay placement rules only set `left/top/width` — GSAP
  owns every `transform` (the bunting is centered by `left: 9%` since it is
  82% wide, not by `translateX(-50%)`).
- Each piece runs two infinite `sine.inOut` yoyo tweens (rotation sway and a
  `yPercent` float). Every amplitude, duration and delay is different, with
  non-matching periods, so the bunting and balloons never fall into a shared
  rhythm:

  | Selector | rotation | duration | delay | yPercent | duration | delay |
  |----------|----------|----------|-------|----------|----------|-------|
  | `.bunting` | ±1.1° | 5.2s | .95s | ±0.7% | 4.3s | .55s |
  | `.balloon-pink` | ±3.2° | 3.4s | 0s | ±1.6% | 2.3s | .3s |
  | `.balloon-green` | ±3.8° | 2.8s | .6s | ±2.0% | 2.0s | .1s |
  | `.balloon-blue` | ±3.0° | 3.8s | .2s | ±1.8% | 2.6s | .8s |

- The tweens start on load (the hero is painted behind the intro) and are
  wrapped in `if (!window.gsap) return;` plus
  `gsap.matchMedia().add('(prefers-reduced-motion: no-preference)', …)`: with
  reduced motion no tweens are created and everything stays at its static CSS
  position; if the preference changes, matchMedia reverts the inline transforms
  automatically.

**Hero palette & legibility**: eyebrow/when `#143f63`, names `--navy` with
subtle cream text-shadow, `&` `#23608f`, divider `#c07c50`, engaged/where
`--ink`. `@container (max-width:520px)` tightens type on narrow stages
(eyebrow `.6rem`/`.14em`, names min `2.8rem`, tighter divider margins,
`.when` tracking `.16em`, `.where` margin-top 0) so the text clears the green
balloon and bottom edge.

**Asset provenance / keying**: the chat-supplied JPEGs had black backgrounds
(no alpha). `assets/hero/*.webp` cutouts were recovered by luminance keying
(lo 10, hi 32, unpremultiply capped at .35), keeping the largest connected
component and trimming to bbox + 2px. Swap them for authored alpha WebPs if
available — the placement CSS does not depend on pixel dimensions, only on
aspect ratio.

**Flower / petal assets (reserved)**: `assets/hero/flower-{bud,single,spray}.svg`
and `petal-{1,2,3}.svg` are processed and trimmed but **not placed** in the
hero yet — the scene plate already carries corner florals, and these are for
the later component-animation step.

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
  host: "Please join us in celebrating the",
  date: "2027-02-20T18:30:00",        // ISO local
  timeNote: "Doors open at golden hour",
  venue: "Villa Rosa",
  address: "Via Marina 12, Positano, Italy",
  place: "Amalfi Coast, Italy",
  rsvpBy: "31 January 2027",
  rsvpEmail: "you@example.com",
  whatsapp: "",                        // e.g. "447700900123" (no +)
  dressTitle: "Coastal chic",
  dressText: "Think linen, silk and sea breezes — heritage plum, dusty rose and a touch of saffron…"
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
2. **Fonts** → swap Google Fonts URL in `<head>` + update `--script` / `--serif` / `--sans` (now Della Respira for serif/sans, Pinyon Script for names only).
3. **Colors** → edit `:root` custom properties.
4. **Envelope artwork** → replace `assets/envelope-body.svg` / `assets/envelope-flap.svg` (keep the 2:1 `1774×887` viewBox and the flat flap edge at 3.44%). The `.bg` still crops `assets/envelope-body.webp`; re-check it if the petals move.
5. **Hero scene** → replace `assets/hero/scene.svg` (keep 2:3, 1024×1536) and adjust the `.hero-art .*` percentage rules if the composition moves. Overlay art and flower assets live in `assets/hero/`.

---

## Accessibility & Motion

- `prefers-reduced-motion: reduce` → intro skips animation, instant reveal; all transitions/animations disabled via the media query near the end of the style block.
- Semantic HTML: `<section aria-label>`, `<button role="button" tabindex="0">`, `aria-label` on interactive elements.
- Focus styles preserved (`outline:none` only with custom `:focus-visible` equivalent via `-webkit-tap-highlight-color`).
- Color contrast: all text on backgrounds meets WCAG AA (plum on parchment/cream, cream on plum).

---

## Performance Notes

- **Single HTML file** (~30 KB gz) — no JS/CSS bundles, no framework.
- **Fonts**: `preconnect` + `display=swap`; only two families.
- **Images**: two self-contained SVGs (`envelope-flap.svg` ~122 KB, `envelope-body.svg` ~180 KB; gzip to ~89/~131 KB) plus `envelope-body.webp` (~88 KB) used only for `.bg`. Loaded once, cached. The petal field is embedded at `1568×784` — the same on-screen resolution as the old WebPs. Hero: `assets/hero/scene.svg` (~6 MB) plus five placed overlays (`bunting.svg` ~679 KB, `balloon-pink.svg` ~744 KB, `balloon-sage.svg` ~653 KB, `balloon-blue.svg` ~589 KB); flower/petal SVGs (~47–201 KB each) are not requested until placed.
- **Procedural textures**: Inline SVG data URLs — zero requests, GPU-friendly filters.
- **No CDN / no analytics**: GSAP 3 core is vendored locally at `assets/vendor/gsap.min.js` (~73 KB raw, ~28 KB gz); no analytics, no tracking, no runtime third-party requests beyond Google Fonts.
- **First paint**: Hero scene image + blurred CSS backdrop + text; no canvas or JS-generated art. On load only `.rv` scroll-reveal, the intro sequence, and eight transform-only GSAP hero tweens (bunting + three balloons × rotation + yPercent) run.

---

## Browser Support

| Feature | Minimum |
|---------|---------|
| CSS custom properties | Chrome 49 / FF 31 / Safari 9.1 / Edge 16 |
| `aspect-ratio` | Chrome 88 / FF 89 / Safari 15 / Edge 88 |
| `100svh` / `dvh` | Chrome 108 / FF 101 / Safari 15.4 / Edge 108 |
| `prefers-reduced-motion` | Chrome 74 / FF 63 / Safari 10.1 / Edge 79 |
| WebP (alpha) | All modern (2018+) |
| SVG in `<img>` + embedded WebP | All modern (2018+) |
| `IntersectionObserver` | Chrome 51 / FF 55 / Safari 12.1 / Edge 16 |

Graceful degradation: on older browsers the envelope still works (fallback to `100vh`), animations run, content is readable.

---

## File Layout

```
upgraded-memory/
├── index.html          # everything (HTML + CSS + JS)
├── assets/
│   ├── envelope-body.svg   # face: petal field + vector mantra
│   ├── envelope-body.webp  # original face bitmap, cropped for .bg
│   ├── envelope-flap.svg   # flap: petal field + vector Ganesha
│   ├── hero/
│   │   ├── scene.svg       # 1024×1536 illustrated 2:3 plate
│   │   ├── bunting.svg     # overlay (positioned in CSS)
│   │   ├── balloon-pink.svg / balloon-sage.svg / balloon-blue.svg
│   │   ├── flower-bud.svg / flower-single.svg / flower-spray.svg  # reserved for animation
│   │   └── petal-1.svg / petal-2.svg / petal-3.svg                # reserved for animation
│   └── vendor/
│       └── gsap.min.js      # GSAP 3.15.1 core (balloon sway)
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
| Swap envelope art | Replace `assets/envelope-*.svg` (keep 2:1, the flap's flat edge at 3.44%, and the vector ink), then re-check the knobs in *Asset contract* |
| Swap hero art | Replace `assets/hero/*.svg`, then re-check the `.hero-art .*` percentages in *Hero* above; if the scene plate's arch moves, regenerate the `.scene-front` mask path from its new inner wall contour |
| Adjust hero sway | Edit the `sway` array in `index.html` (`[selector, angle°, duration, delay, bob %, bobDuration, bobDelay]`; first row is the bunting) |
| Adjust animation speed | Tweak the transition durations in `.slide` / `.flap img`, and the `.intro.leave` fade |
| Add a section | Duplicate `.details` block, add `data-bind` keys to `TXT` |

---

## Gotchas

1. **Don't minify the HTML** — the inline SVG data URLs in `:root` are fragile to whitespace changes. If you must minify, use a tool that preserves data URLs intact.
2. **Hero overlays are stage-relative** — `.hero-art .*` rules use `%` of `.hero-stage`, so they stay inside the frame in both modes (poster stage 2:3; phone stage = full viewport). The scene itself uses `object-fit:cover`, so on tall phones its side margins crop further; if the composition moves, re-check both overlay % and the `cover` crop. `.hero-backdrop` is a blurred copy of the same file (now `scene.svg`): loading it once is enough (browser cache), do not add a second asset.
3. **`body.locked`** prevents scroll during intro; removed in `reveal()`. Don't add global `overflow:hidden` elsewhere.
4. **Envelope size** controlled by `--u`, `--flapw`, `--bodyw` and the `--z` zoom in the `.intro` rule — `--z` sets how far the envelope is scaled up (it must stay in sync with the face's bottom edge reaching `100svh`).
5. **No build pipeline** — edits to `index.html` are live immediately. Commit the file directly.
6. **Hero cutouts are keyed from JPEGs** — their edges have no authored alpha; keep transformations/animations that reveal them over dark/colored backgrounds in mind, and swap in true-alpha source files when available.
7. **GSAP owns overlay transforms** — don't add a CSS `transform` to `.balloon*` or `.bunting` placement rules (use `left/top/width`); the bunting is centered by `left: 9%` with `width: 82%`. Pivot the sway via `transform-origin` in CSS. If you animate another element that has its own CSS transform, either move the offset into layout (preferred) or let GSAP account for it via `xPercent`/`yPercent` — never mix GSAP tweens with a CSS transform on the same element.
8. **Bunting ends hide behind `.scene-front`** — the foreground scene copy and its mask are the layering mechanism; keep it *after* `.bunting` and *before* the balloons in DOM order. Don't remove the `scene` class from `.scene-front` (it supplies positioning and `object-fit:cover`), and keep the mask's 1024×1536 frame matched to `scene.svg` so `mask-size:cover` tracks the scene crop.

---

## License / Credits

- Fonts: [Della Respira](https://fonts.google.com/specimen/Della+Respira) (SIL OFL), [Pinyon Script](https://fonts.google.com/specimen/Pinyon+Script) (SIL OFL)
- Procedural textures: custom SVG `feTurbulence` filters
- Envelope artwork: derived from user-provided reference images
- Hero scene artwork: user-provided illustrated plate and overlay pieces (bunting, balloons, flowers/petals)
- Animation library: [GSAP 3](https://gsap.com) core, vendored locally (standard license)
- Code: vanilla JS, no framework

---

*Generated for the upgraded-memory repo. Keep this file in sync with `index.html` changes.*