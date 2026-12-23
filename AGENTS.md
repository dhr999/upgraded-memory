# AGENTS.md — Engagement Invite Webpage

> A single-file, zero-build, responsive wedding invitation with a two-part envelope intro animation.  
> **Stack**: vanilla HTML/CSS/JS + GSAP 3 core & ScrollTrigger (vendored locally), Google Fonts, single-page `index.html` (~60 KB raw / ~19 KB gzipped markup+JS) with the background track external at `assets/background.mp3` (2.53 MB).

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

No build step, no bundler. The local libraries are vendored GSAP core + ScrollTrigger at `assets/vendor/gsap.min.js` / `assets/vendor/ScrollTrigger.min.js` (lazy-loaded after the intro art). Serve over HTTP for the envelope mask to apply (`file://` blocks the SVG mask-image via CORS).

---

## Architecture Overview

```
index.html
├── <head>
│   ├── preload envelope-body.svg + envelope-flap.svg (high priority, first paint)
│   ├── CSS custom properties (colors, fonts, procedural textures)
│   ├── <style> block — all styles inline (~2 KB gz)
│   └── Google Fonts preconnect + async stylesheet (media=print onload swap)
├── <body class="locked">
│   ├── <svg> symbol defs (lemon, satin filter, subtle glow filter)
│   ├── <section class="intro"> — two-part envelope animation
│   │   ├── <div class="bg"> — full-bleed petal field (CSS crop of body webp)
│   │   ├── <div class="env"> (click/tap target, 9:16 stage)
│   │   │   ├── <div class="slide"> → <img class="env-body">  assets/envelope-body.svg
│   │   │   └── <div class="flap">  → <img>                    assets/envelope-flap.svg
│   │   └── <p class="hint">Tap to open</p>
│   └── <main class="invite"> — the invitation page
│       ├── <div class="hero-wrap"> — scroll distance for the sticky hero (100lvh + 700svh)
│       │   └── <header class="hero"> — sticky illustrated 2:3 scene stage + overlays,
│       │       ├── .hero-content — centered intro + names (exits left on scroll)
│       │       ├── .hero-story — 5-line story (types in, then exits left)
│       │       ├── .hero-panels — chapter 2 blush scene + two parallax panels
│       │       ├── .save-the-date — Save the Date block on the blush scene
│       │       └── .page4-content — closing copy on the arched page-4 plate (3 parallax layers + Google Maps link)
│   └── <audio id="bgm" loop preload="auto"> — external assets/background.mp3
└── <script> — all JS inline at end of body
    ├── CONFIG / TXT objects (single source of truth for copy, incl. story + panel 2/3 text + page-4 copy)
    ├── data-bind hydration (declarative text injection)
    ├── intro sequence (starts bgm on tap/key) + lazy loadHero()/loadGsap() (hero art + vendor scripts after intro art)
    ├── hero sway (GSAP: bunting + balloons, reduced-motion via gsap.matchMedia)
    ├── hero story transition (ScrollTrigger progress → timeline time: copy exits → triggered 8s story typing (scroll-floored; snaps fade element to typing end at rest) → triggered 1.5s text fade + blush scene crossfade (scroll-floored; snaps panels to fade end at rest) → triggered panels fade/drift on blue screen (Save the Date → Dhruv → Khushi in one element; scroll-floored; snaps end hold at rest) → triggered panels exit + page-4 background soft-fade (one element; scroll-floored; snaps copy to background end at rest) → triggered page-4 copy entrance (message → date/time → divider/location, 3 parallax layers in one element; scroll-floored; snaps end hold at rest) → end hold, no pin)
    └── IntersectionObserver scroll-reveal (.rv → .rv.in)

dynamically injected after intro art: assets/vendor/gsap.min.js → assets/vendor/ScrollTrigger.min.js
```

---

## Key Design Tokens (`:root`)

| Token | Value | Usage |
|-------|-------|-------|
| `--plum` | `#54283F` | Heritage plum — primary dark, headings, buttons |
| `--rose` | `#A65F68` | Dusty rose — romantic accent, ampersand, dividers |
| `--rose-deep` | `#84464F` | Text-safe dusty rose for small labels and eyebrows |
| `--wine` | `#6E0B2E` | Deep wine — Save the Date title/date, divider line and flower |
| `--crimson` | `#D02231` | Chapter 3 closing copy, date/time and location (divider uses supplied `#FF6C8A`) |
| `--oldrose` | `#E7C8C0` | Old rose — hero sky, icon chips, ghost-button hover |
| `--saffron` | `#D99A42` | Saffron — sun, citrus motif, flowers, decorative accents |
| `--parchment` | `#F3E9D8` | Aged parchment — page base background |
| `--plum-deep` | `#2E1322` | Dark intro backdrop / locked page |
| `--cream` | `#FFF9EE` | Card and panel surfaces |
| `--rose-soft` | `#F0DDD8` | Soft derived rose tint for section gradients |
| `--saffron-soft` | `#F1D5A2` | Soft saffron tint for icon chips |
| `--ink` | `#3A2430` | Body text |
| `--script` | `Great Vibes…` | Display/cursive (names) |
| `--serif` | `Della Respira…` | Headings/body |
| `--paper` | SVG `feTurbulence` | Paper texture bg |
| `--fibre` | SVG `feTurbulence` | Fine fibre texture |
| `--tile` | SVG pattern | Subtle geometric tile |

> **Procedural textures** (`--paper`, `--fibre`, `--tile`) are inline SVG filters encoded as data URLs. They render entirely in CSS — no external image files.

---

## Envelope Intro — How It Works

### Assets
- `assets/envelope-body.svg` — envelope face (rounded rect with concave mouth + white Devanagari mantra). `1774×887` viewBox: a `1568×784` WebP petal field plus 8 white vector paths for the mantra. ~134 KB (embedded petal WebP recompressed at q82; the vector paths are unchanged).
- `assets/envelope-flap.svg` — envelope flap (downward V with Ganesha monogram). `1774×887` viewBox: a `1568×784` WebP petal field plus the supplied Ganesha as one white vector path, scaled/centred on the old emblem midpoint (x≈895.5, y≈380) at 1.5× its footprint (≈402×522, x≈694–1097, y≈119–641) with a `<g transform>` (scale ≈1.04648, translate ≈694.19 118.02). ~142 KB (embedded petal WebP recompressed at q82; the vector path is unchanged).
- `assets/envelope-body.webp` — the original `1568×784` envelope-face bitmap (petals + old raster ink + card alpha), kept **only** as the `.bg` source (the blurred backdrop behind the shut envelope). Recompressed to ~30 KB (q50, alpha q60) because the 8× CSS crop is heavily blurred; it is not the face.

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
path (wrapped in a `<g transform>` to place it in the 1774×887 frame) and the
mantra paths are the source of truth for the ink; the `.bg` still crops the
standalone `envelope-body.webp` (keep the crop clear of its ink).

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
- **Background music**: `assets/background.mp3` (2,529,838 bytes) is loaded by `<audio id="bgm" loop preload="auto" src="assets/background.mp3">` near the end of `<body>`. `preload="auto"` starts the track downloading alongside the intro so tapping the envelope starts playback with no buffering delay. `open()` calls `bgm.play()` synchronously inside the tap/key handler so mobile autoplay policies treat it as user-initiated; play failures are swallowed so they can never block the envelope opening. Playback continues after the intro is dismissed; there is no pause/mute UI yet.
- **Intro-first loading**: `<head>` preloads `envelope-body.svg` + `envelope-flap.svg` at high priority and loads Google Fonts async (`media="print" onload="this.media='all'"`), so the envelope + mantra paint first. Hero art carries `data-src` (no request at parse) with `fetchpriority="low"`; `loadHero()` injects the `src`s and calls `loadGsap()` once the envelope face + flap images have loaded, or immediately when the envelope is tapped. `loadGsap()` appends `gsap.min.js` then `ScrollTrigger.min.js` (`async:false`) and runs `initGsap()` (hero sway + story transition). The intro click handler never waits on GSAP. The HTML itself is ~60 KB raw (~19 KB gz); the 2.53 MB track is a separate request, not inline base64, so it no longer blocks HTML parsing.

---

## Invitation Page — Sections

### Hero (`header.hero`)
The hero is an illustrated **2:3 poster stage** (`assets/hero/scene.webp`,
1024×1536, ~261 KB — pink Mughal arch, bunting, balloons, canal houses and
bridge; lossy WebP re-encode of the supplied plate) with
overlay pieces placed in CSS, with the bunting and three balloons gently
swaying via GSAP at independent rhythms.
All copy lives inside `.hero-stage` over a clear sky pocket; nothing in JS
draws or measures the art.
The hero is **CSS-sticky inside `.hero-wrap`** and doubles as a scroll-driven
multi-chapter transition: the invitation copy exits left (scrubbed), a five-line
story types itself in over ~8s once triggered, the story fades out as the
scene crossfades to the blush arch plate (one triggered element, floored by
scroll and snapped to the typing end at rest), Save the Date and two text
panels enter, Save the Date first then left then right, each fading in with
its parallax depth layers (one triggered element, floored by scroll and
snapped to the end hold at rest), the panels exit left as the tall arched
page-4 plate soft-fades in (one triggered element), and the closing copy
enters on the arch in three parallax layers — message, then date/time, then
divider/location (one triggered element) — all while the hero stays pinned.

**Markup**
```html
<div class="hero-wrap">
  <header class="hero" id="top">
    <img class="hero-backdrop" data-src="assets/hero/scene-blur.webp" alt="" aria-hidden="true" draggable="false" decoding="async" fetchpriority="low">
    <img class="hero-backdrop hero-backdrop-next" data-src="assets/hero/scene-blush-blur.webp" alt="" aria-hidden="true" draggable="false" decoding="async" fetchpriority="low">
    <div class="hero-stage">
      <div class="hero-art" aria-hidden="true">
        <img class="scene" data-src="assets/hero/scene.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <img class="bunting" data-src="assets/hero/bunting.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <img class="scene scene-front" data-src="assets/hero/scene.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <img class="balloon balloon-pink" data-src="assets/hero/balloon-pink.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <img class="balloon balloon-green" data-src="assets/hero/balloon-sage.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <img class="balloon balloon-blue" data-src="assets/hero/balloon-blue.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <img class="scene scene-blush" data-src="assets/hero/scene-blush.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <img class="scene scene-page4" data-src="assets/page-4.webp" alt="" draggable="false" decoding="async" fetchpriority="low">
        <div class="chapter2-veil"></div>
      </div>
      <div class="hero-content">…hero-intro (eyebrow / occasion) + names…</div>
      <div class="hero-story" aria-hidden="true">
        <p class="story-text" data-bind="story" aria-hidden="true"></p>
        <p class="sr-only" data-bind="story"></p>
      </div>
      <div class="hero-panels" aria-hidden="true">
        <div class="panel" aria-hidden="true">…kicker (plx-back) / title (plx-mid) / text (plx-front)…</div>
        <div class="panel" aria-hidden="true">…</div>
        <div class="sr-only">…plain-text copies of both panels…</div>
      </div>
      <div class="save-the-date" aria-hidden="true">…title / divider (rules + inline SVG flower) / date…</div>
      <div class="page4-content" aria-hidden="true">…message (plx-back) / date + time (plx-mid) / divider + waiting + place + Google Maps link (plx-front)…</div>
    </div>
  </header>
</div>
```

**Layout & responsive**
- `.hero-wrap` — `height:calc(100vh + 700vh); height:calc(100lvh + 700svh)`. It supplies the scroll distance (700svh) for the sticky hero; across the 5.38-unit timeline that gives a calmer ~130svh per unit pace so a single swipe/fling does not rush through multiple chapters. There is **no JS pin** and no ScrollTrigger pin-spacer.
- `.hero` — `position:sticky; top:0; height:var(--sh)` with `--sh:100lvh`; flex-centered, `overflow:hidden`, `isolation:isolate`, pink fallback `#e7a5bb`. Sizing to `100lvh` (large viewport, toolbars hidden) means when mobile browser bars slide away mid-scroll the already-tall hero covers the taller viewport — no white gap at the bottom and no layout jump. `--sw` / `--sh` define the stage size:
  - narrower than 2:3 (phones): `--sw:100vw; --sh:100lvh` — the stage is the full viewport and `.scene` `object-fit: cover` fills it edge to edge, cropping the art's side margins only (no letterbox bands, no mask fade).
  - 2:3 and wider (`@media (min-aspect-ratio:2/3)`): `--sh:max(100lvh,640px); --sw:calc(var(--sh)*2/3)`.
- `.hero-backdrop` — an `<img>` (not a CSS background) showing a pre-blurred low-res `cover` backdrop (`assets/hero/scene-blur.webp`, 192×288) filling the side bars in poster mode (2:3+); the old live `filter:blur(46px)`/`scale(1.24)` is baked into the bitmap. `@media (max-aspect-ratio:2/3)` sets `display:none` because on phones the full-bleed stage covers the hero edge to edge and the layers would never be visible. Being an `<img data-src>` lets it load lazily with the rest of the hero art. `.hero-backdrop-next` is a second pre-blurred 192×288 backdrop (`assets/hero/scene-blush-blur.webp`), stacked after it (opacity 0) and faded in sync with the crossfade.
- `.hero-stage` — `position:relative; container-type:size`; typography scales with `cqw` via `clamp()`. On phones `cqw` tracks viewport width.
- `.hero-art .scene` — `inset:0; width/height:100%; object-fit:cover` (full-bleed cover in both modes; poster mode's 2:3 stage matches the art exactly).
- `.hero-art .scene-blush` — chapter 2 plate (`assets/hero/scene-blush.webp`, 841×1870, ~171 KB — lossy WebP converted from the supplied `scene-blush.png`), placed **after the balloons** so it covers the old scene/overlays as it fades in. Starts at `opacity:0` and fades to `opacity:1` during the crossfade (opacity only; no live transform/filter/scale). `.chapter2-veil` is a sibling cream overlay (`#FFF8EC`) that blooms to `opacity:.2` at the midpoint and back to 0 to soften the hand-off; it sits under the text layers, inside `.hero-art`.
- `.hero-art .scene-page4` — the tall arched page-4 plate (`assets/page-4.webp`, 1079×2400, ~132 KB, hanging lamps + ribbons), placed **after `.scene-blush`** (and after the balloons) so its fade covers the first two scenes and all overlays. It uses the shared `.scene` `object-fit:cover` rule: on phones the full-bleed stage crops the tall plate slightly top/bottom, on poster mode the 2:3 stage crops it vertically and the side bars show the blurred blush backdrop. Starts at `opacity:0` and soft-fades `0 → 1` inside the page-4 background element (opacity only; no live transform/filter/scale).
- `.hero-panels` — chapter 2 copy layer, absolute in `.hero-stage` at `top:42%` (`43%` under `@container (max-width:520px)`), two-column grid (`minmax(0,1fr)` ×2) with `padding:0 7cqw` (`5.5cqw` under `@container (max-width:520px)`) and `column-gap:5cqw`; each `.panel` is left-aligned and starts at `opacity:0` (both faded in in sequence — left first, then right — by the shared panels triggered element). Kicker/title/body use `clamp(..., cqw, ...)` Della Respira, plum/ink with a subtle cream text-shadow for the blue-sky pocket (`panel-text` carries a `-.3em` top margin so it sits close under the name); there is no divider rule under the names. Each panel's text is split into `.plx-back` (kicker), `.plx-mid` (title) and `.plx-front` (body) so GSAP can drift `y` to `−80 / −40 / −20` for parallax inside the panels' triggered element. `@container (max-width:520px)` tightens padding/gap/type on narrow stages. Visible panel text is `aria-hidden="true"` inside `.panel`; `.sr-only` holds plain-text copies for assistive tech.
- `.save-the-date` — centered chapter-2 date block (`top:20%` at every size) with `.std-text` (`.plx-back`), `.std-divider` (`.plx-mid`) and `.std-date` (`.plx-front`), all in `--wine`. It is revealed and parallax-drifts inside the **panels element** (`PANEL_AT = FADE_END`), sequenced first (`0 → 1.5s`) before the left/right name panels, with `.std-text`/`.std-divider`/`.std-date` drifting `y:0 → −22 / −18 / −10` (kept small so the title stays close to the divider while still giving subtle depth). `.std-divider` is a flex row: two 1px fading rules (`clamp(120px,32cqw,300px)` total width) around an inline 8-petal SVG flower (`clamp(13px,3.4cqw,21px)`, 8 rotated `<use>` copies of `#std-petal` + centre circle, `fill:currentColor` — redrawn from the supplied rosette: fat teardrop petals, r14 centre), with `gap:clamp(6px,1.3cqw,10px)` and `margin:clamp(5px,1.6cqw,10px) auto` — a wide line with tight spacing around the ornament. Centered with `left:0; right:0; margin:0 auto` (no CSS transform) so GSAP can slide the whole block out with `xPercent:-170` in the page-4 background element. Starts hidden in CSS and `gsap.set` pins its start state.
- `.page4-content` — chapter 3 closing copy, absolute in `.hero-stage` at `top:calc(40% + 1cm)` (a 1cm downward offset of the whole block), `width:min(82%,560px)` centered, `pointer-events:none`. All blocks start `opacity:0` and `gsap.set` pins their start offsets; the single page-4 copy element rises them to `y:0` in sequence. Three parallax layers:
  - `.p4-message` (`.plx-back`, `clamp(1.08rem,6cqw,2.4rem)/1.35`, `y +54 → 0`): binds `CONFIG.page4Message`.
  - `.p4-date` + `.p4-time` (`.plx-mid`, date `clamp(1.05rem,5.4cqw,2.2rem)/1.15` letter-spacing `.12em`, time `clamp(.6rem,2.6cqw,.95rem)/1.6` letter-spacing `.2em`, both uppercase; `y +34 → 0`): date binds `saveDate` (shared with the Save the Date block), time binds `CONFIG.page4Time`.
  - `.p4-divider` + `.p4-waiting` + `.p4-place` + `.p4-map` (`.plx-front`, `y +16 → 0`): the divider is the supplied vector path in `viewBox="11 0 84.25 5"` (cropped to the line + rosette), `fill:currentColor`, colour `#FF6C8A`, width `clamp(150px,50cqw,300px)`; `.p4-waiting` binds `CONFIG.page4Waiting`; `.p4-place` is a centered flex row with the supplied `place_icon.svg` pin (`clamp(9px,2.1cqw,13px)`, `#706D68`) + `CONFIG.page4Venue`. Both below-divider lines are larger than `.p4-time` (`clamp(.78rem,3.4cqw,1.15rem)`). Below `.p4-place`, `.p4-map` is a centered clickable Google Maps link (supplied pin logo inline `<svg>`, `clamp(38px,10cqw,56px)`, `margin:clamp(10px,3.6cqw,14px) auto 0`, hover/focus scale on the inner SVG only so GSAP keeps owning the wrapper's transform) that opens `https://www.google.com/maps/dir/?api=1&destination=<encoded page4Venue>` in a new tab (`target="_blank" rel="noopener noreferrer"`, `aria-label`); `.page4-content` is `pointer-events:none`, so `.p4-map` sets `pointer-events:auto` and is disabled while the wrapper is `aria-hidden="true"`. Copy uses `var(--crimson)` (`#D02231`, sampled from the reference) and Della Respira. The wrapper's `aria-hidden` is toggled from `PAGE4_TEXT_AT`; its text is normal accessible text (no character split, no `.sr-only` duplicate needed).
- `.hero-art .scene-front` — a second copy of `scene.webp` layered between the bunting and the balloons, masked to the top arch wall (the cream/yellow scalloped band and corner florals) with an inline SVG mask sized `cover` / centered so it follows the scene's `object-fit:cover` crop on every aspect ratio. The bunting ends (pins, upper string, top of the chains) sit behind this wall, so the garland appears hung behind the arch instead of drawn over the wall. The mask only covers wall pixels (plus a few px into the pink, where the duplicate scene pixels are identical and invisible), so no seam shows and no bunting over open sky is clipped. If `scene.webp` is replaced or its arch moves, regenerate the mask path from the new wall contour.
- `.hero-content` — `inset:0`, full-stage 3-row grid (`1fr auto 1fr`) with centered items; `.hero-intro` (eyebrow `Please join us…` + occasion `Engagement of`) sits in row 1 bottom-aligned above the names, and `.names` sits in row 2 so it is exactly centered both horizontally and vertically. There is no divider/date/venue in the hero. GSAP owns the exit transform (no CSS transform on the element): `xPercent:0 → -170` (fully past the left edge).
- `.hero-story` — `left:50%; top:34.2%; transform:translateX(-50%); width:90%; max-width:680px; text-align:center`, `opacity:0` in CSS until GSAP initialises it. `.story-text` uses Della Respira `clamp(.968rem,1.936cqw,1.32rem)/1.7` (110% of the original size); `.story-line` blocks preserve the hard line breaks, `.story-word` (`inline-block; white-space:nowrap`) keeps words unbroken while lines still wrap naturally, `.ch` is the per-character span. `.sr-only` holds a plain-text copy for assistive tech.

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
- GSAP 3.15.1 core + ScrollTrigger are vendored at `assets/vendor/gsap.min.js` (~73 KB) and `assets/vendor/ScrollTrigger.min.js` (~45 KB). No CDN, no build step. Neither is in the initial HTML: `loadHero()` calls `loadGsap()`, which injects both `<script>`s (`async:false`, gsap first) after the intro art loads (or when the envelope is tapped) and then runs `initGsap()`.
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

- The tweens start when GSAP loads (the hero is painted behind the intro) and
  are wrapped in `if (!window.gsap) return;` plus
  `gsap.matchMedia().add('(prefers-reduced-motion: no-preference)', …)`: with
  reduced motion no tweens are created and everything stays at its static CSS
  position; if the preference changes, matchMedia reverts the inline transforms
  automatically.

**Hero story scroll transition (GSAP: ScrollTrigger)**
- Five story lines live in `CONFIG.story` (newline-separated) and are bound to
  `.story-text` (and its `.sr-only` twin) via `data-bind="story"`.
- Chapter 2 panel copy lives in `CONFIG.panel2Kicker/panel2Title/panel2Text`
  and `panel3Kicker/panel3Title/panel3Text` (placeholders — edit freely) and
  binds via `data-bind` to the `.plx-*` elements and their `.sr-only` copies.
- Chapter 3 closing copy lives in `CONFIG.page4Message`, `page4Time`,
  `page4Waiting`, `page4Venue` and `mapUrl` (edit freely); the date reuses
  `CONFIG.saveDate`. Each binds via `data-bind` to its `.p4-*` element. The
  page-4 map icon's link is the editable `CONFIG.mapUrl` variable near the top
  of the script (`href` is assigned from it on load); when `mapUrl` is blank it
  falls back to the Google Maps directions URL built from
  `encodeURIComponent(CONFIG.page4Venue)`.
- `heroStoryTransition()` (inside `initGsap()`, under
  `gsap.matchMedia('(prefers-reduced-motion: no-preference)')`) splits the
  text into `.story-line` → `.story-word` → `.ch` spans (210 chars currently).
  Do not split raw characters directly: newlines/words must stay grouped so
  the five lines and natural word wrapping survive.
- Initial state: `gsap.set(heroStory, {opacity:1})` reveals the pre-built
  story container (its characters are separately hidden), then
  `gsap.set(chars, {opacity:0, y:9})`. Use `gsap.set` + `tl.to(chars, …)` —
  a staggered `fromTo` only renders the first target's start state
  immediately and leaves the rest visible.
- The master timeline `tl` is driven by ScrollTrigger on `.hero-wrap`
  (`start:'top top'`, `end:'bottom bottom'`) with **no `animation`/`scrub`**
  and **no `pin`** — `syncState` maps scroll progress to effective timeline
  time (applying the snap mapping) and sets `tl.time()` directly on every
  `onUpdate`/`onRefresh` (1:1 with scroll, no catch-up easing). `.hero` is
  CSS-sticky, so browser toolbars changing viewport height can never expose
  a gap. The timeline is built paused first, `total = tl.duration()` is
  taken, then the trigger is created. It owns only the copy exit and the end
  hold; the story typing, the text fade + blue-scene crossfade, the panels
  element (Save the Date, Dhruv, Khushi), the page-4 background element (panels
  text exit + plate soft-fade), and the page-4 copy element (message →
  date/time → divider/location) are five separate triggered timelines:
  - `0 → 0.4`: `.hero-content` exits left (`xPercent:-170`, `opacity:0`,
    `ease:'power1.in'`).
  - `0.35 → 0.75`: the typing element trigger/span (`TYPE_AT → TYPE_END`);
    the typing is floored by scroll progress across this span, so scrolling
    ahead rushes the text instead of stalling, and there is no dead band
    after the copy exits.
  - `0.75 → 1.55`: the fade element trigger/span (`TYPE_END → FADE_END`);
    the fade timeline (`FADE_SECONDS = 1.5` at rest) slides the story out
    (`xPercent:-170`, `opacity:0`, `ease:'power1.in'`) while the soft
    crossfade to the blush scene runs — `.scene-blush` fades `opacity:0 → 1`
    (ease `none`); `.hero-backdrop-next` fades `opacity:0 → 1` in sync;
    `.chapter2-veil` rises to `opacity:.2` over the first `FADE_SECONDS/2`
    and back to `0` over the second half. The text fade and crossfade share
    the full `FADE_SECONDS` as one element, so the story never lingers
    half-faded on the still-pink scene.
  - `1.55 → 2.28`: panels element trigger/span (`PANEL_AT = FADE_END` →
    `PANEL_END`). At rest the single timeline runs 4.5s (`PANEL_SECONDS = 1.5`
    per block), in order:
    - `0 → 1.5s`: `.save-the-date` fades `opacity:0 → 1` (`ease:'power1.out'`,
      `FADE_SECONDS * 0.6` at rest) while its layers drift `y:0 → −22 / −18 /
      −10` over `1.5s`.
    - `1.5 → 3s`: the left `.panel` (Dhruv) fades `opacity:0 → 1`
      (`ease:'power1.out'`) while its parallax layers drift `y:0 → −80`
      (`.plx-back`), `−40` (`.plx-mid`), `−20` (`.plx-front`).
    - `3 → 4.5s`: the right `.panel` (Khushi) does the same.
  - `2.28 → 4.38`: page-4 background element trigger/span (`PAGE4_BG_AT =
    PANEL_END` → `PAGE4_BG_END`, `PAGE4_BG_SECONDS = 2.1` =
    `TEXT_EXIT_SECONDS 0.6` + `PAGE4_SECONDS 1.5`). At rest the single timeline
    plays:
    - `0 → 0.6s`: both `.panel`s and `.save-the-date` slide left and fade out
      together (`xPercent:-170`, `opacity:0`, `ease:'power1.in'`) so page-4
      lands on a clean scene instead of fading over visible copy.
    - `0.6 → 2.1s`: `.scene-page4` (`assets/page-4.webp`) soft-fades
      `opacity:0 → 1` (`ease:'none'`, `PAGE4_SECONDS = 1.5`) over the finished
      panels as the tall arched chapter.
    One trigger/floor/snap means the text exit flows straight into the
    page-4 background fade as one element; a scroll floor maps linearly
    across the whole 2.1s timeline.
  - `4.38 → 5.28`: page-4 copy element trigger/span (`PAGE4_TEXT_AT =
    PAGE4_BG_END` → `PAGE4_TEXT_END`, `PAGE4_TEXT_SECONDS = 2.2` at rest,
    `P4_LAYER_SECONDS = 1.1` per layer; the span is 0.9 timeline units). At
    rest the single timeline plays in order:
    - `0 → 1.1s`: `.p4-message` fades `opacity:0 → 1` while rising `y:+54 → 0`
      (`ease:'power1.out'`).
    - `0.55 → 1.65s`: `.p4-date` and `.p4-time` fade in while rising
      `y:+34 → 0`.
    - `1.1 → 2.2s`: `.p4-divider`, `.p4-waiting`, `.p4-place` and `.p4-map`
      fade in while rising `y:+16 → 0`.
    The different rise distances give the three layers their parallax; one
    floor/one snap animates the whole closing block, and at rest it still
    arrives message → date/time → divider/location.
  - `5.28 → 5.38`: hold on the finished page-4 copy before the wrapper releases.
- The five triggered elements are built by a shared
  `addElement(at, end, build, onDone)` helper into `elements`, each with a
  paused GSAP timeline driven from `syncState`
  (`r = scrollProgress * tl.duration()`, mapped to effective time `t`):
  - Typing (`at = 0.35`, `end = 0.75`, `TYPE_SECONDS = 8`, `duration:.05`,
    `stagger:{amount: TYPE_SECONDS - .05}` — 210 chars over ~8s) starts once
    when `t >= 0.35` (`TYPE_AT`) and self-plays at rest. Scroll floor:
    `floor = clamp((t - at) / (end - at), 0, 1)`; if it is ahead of the
    timeline's progress the element is moved forward to `floor` (never
    rewound). Rushing through the typing span therefore rushes the text,
    guaranteed complete by `0.75` (`TYPE_END`) with no lock/gating.
  - Fade + crossfade (`at = 0.75`, `end = 1.55`, `FADE_SECONDS = 1.5`)
    starts once when `t >= 0.75` (`TYPE_END`) and plays the story exit +
    blush crossfade on its own at rest, floored across `0.75 → 1.55`.
    When it auto-completes, `onDone` hides `.hero-story` from assistive
    tech.
  - Panels (`at = 1.55`, `end = 2.28`, `PANEL_SECONDS = 1.5`): one timeline
    owns Save the Date, both `.panel`s and all their `.plx-*` layers; it
    starts once when `t` reaches `PANEL_AT` and plays Save the Date first
    (`0 → 1.5s`), then left panel Dhruv (`1.5 → 3s`), then right panel Khushi
    (`3 → 4.5s`) on its own at rest, floored across `1.55 → 2.28` (floor maps
    linearly onto the full 4.5s timeline, so at one-third span Save the Date
    is complete and Dhruv is starting, at two-thirds Dhruv is complete and
    Khushi is starting, and all are guaranteed complete by `2.28`).
  - Page-4 background (`at = 2.28`, `end = 4.38`, `PAGE4_BG_SECONDS = 2.1`):
    one timeline owns both the panels text exit and the page-4 plate fade. Both
    `.panel`s and `.save-the-date` slide left and fade out together
    (`xPercent:-170`, `opacity:0`, `ease:'power1.in'`, duration `0.6s`) at
    `0 → 0.6s`; then `.scene-page4` soft-fades `opacity:0 → 1` (`ease:'none'`,
    duration `PAGE4_SECONDS = 1.5`) at `0.6 → 2.1s`. Starts once at
    `PAGE4_BG_AT` and plays on its own at rest, floored across `2.28 → 4.38`
    (floor maps linearly onto the full 2.1s timeline).
  - Page-4 copy (`at = 4.38`, `end = 5.28`, `PAGE4_TEXT_SECONDS = 2.2`): one
    timeline owns the message, date/time and divider/location layers; starts
    once at `PAGE4_TEXT_AT` and plays on its own at rest, floored across
    `4.38 → 5.28` (floor maps linearly onto the full 2.2s timeline, so at the
    span's midpoint the message is complete and the divider/location layer is
    entering, and all layers are guaranteed complete by `5.28`).
  - Snap mapping (no post-element dead band): each element records
    `el.snap = {r: currentR, c: el.end}` when its timeline auto-completes at
    rest while `currentT` is in `[el.at, el.end)`. For a raw scroll `r`,
    `mapTime(r)` applies each active snap with `r > snap.r` (later anchors
    override earlier ones) and skips the unused span by mapping `r`
    linearly onto the remaining timeline:
    `t = snap.c + (r - snap.r) / (total - snap.r) * (total - snap.c)`. The
    next scroll after typing therefore starts the fade element immediately
    (the jump from `t = r_p` to `0.75` is visually identical: full story on
    pink, fade progress 0); after the fade it starts the panels element
    immediately (blue screen, Save the Date/Dhruv/Khushi hidden → `1.55`+);
    after the panels it starts the page-4 background element (text exit +
    plate fade from `2.28`+); after the background it starts the page-4 copy
    element (from `4.38`+); after the copy it reaches the end hold. Rushing
    ahead to a span's end completes that element by scroll floor, so no snap
    is recorded and the timeline stays linear both ways.
  - Resets: scrolling back so effective `t < el.at` resets that element
    (pause(0) and clear its snap) while earlier elements stay complete as
    long as effective time is still past their own triggers. E.g. below
    `1.55` (`FADE_END`) resets the panels element (Save the Date, Dhruv,
    Khushi) while the fade/crossfade stays complete; below `2.28` (`PANEL_END`)
    resets the page-4 background (text exit + plate fade) and the page-4 copy
    while the panels stay complete; below `4.38` (`PAGE4_TEXT_AT`) resets the
    page-4 copy while the page-4 background stays complete; below `0.75`
    (`TYPE_END`) resets the fade element, panels, page-4 background and page-4
    copy while typing stays complete (typed chars never rewind); below `0.35`
    (`TYPE_AT`) resets typing as well so re-entering the chapter replays the
    whole sequence.
- `scrollTrigger.onUpdate` / `onRefresh` call `syncState`, which maps scroll
  progress to effective timeline time (applying the snaps), sets
  `tl.time()`, toggles `aria-hidden`, and starts/floors/resets all five
  elements. `.hero-story` is exposed from the typing trigger until the fade
  element completes (hidden by its `onDone` / when its progress reaches 1);
  `.hero-panels` and `.save-the-date` are exposed once `t >= PANEL_AT` (1.55)
  and hidden again once the page-4 background's text exit completes
  (background timeline time `>= TEXT_EXIT_SECONDS`, i.e. 0.6s into that
  span), so screen readers get the `.sr-only` copies only while each chapter
  is on screen. `.page4-content` is exposed once `t >= PAGE4_TEXT_AT` (4.38)
  and hidden below, so the closing copy is announced only when it is on
  screen; its `.p4-map` link is the only interactive element there and gets
  `pointer-events:auto` only while the wrapper is not `aria-hidden`.
- Reversing scroll reverses the scrubbed master phases (the copy exit);
  the typing, fade + crossfade, panels, page-4 background and page-4 copy
  elements stay complete when scrolling back inside their spans and reset
  below their triggers, so re-entering replays them. All five chapter
  elements are time-based one-shots at rest with scroll floors and snaps; the
  copy exit remains scroll-driven.
- `prefers-reduced-motion: reduce`: CSS sets `.hero-wrap{height:auto}` and
  `.hero{position:relative}` (no dead sticky scroll), matchMedia creates no
  timeline, `.hero-story`, `.scene-blush`, `.hero-backdrop-next`,
  `.hero-panels`, `.scene-page4` and `.page4-content` all stay hidden and the
  normal hero invitation remains.

**Hero palette & legibility**: eyebrow `#143f63`, names `--navy` with subtle
cream text-shadow, `&` `#23608f`, occasion `--ink`. `@container (max-width:
520px)` tightens type on narrow stages (eyebrow `.75rem`/`.14em`, names min
`2.8rem`, `.hero-intro` margin-bottom `10px`); the names row is centered on
the stage in both axes.

**Asset provenance**: the placed hero overlays (`bunting.webp`, `balloon-pink.webp`,
`balloon-sage.webp`, `balloon-blue.webp`) are full-resolution alpha WebPs
converted from the supplied SVGs' embedded PNGs (alpha quality 100), so they
keep the original cutout edges. Swap them for other authored-alpha WebPs if
desired — the placement CSS does not depend on pixel dimensions, only on
aspect ratio. The legacy low-res luminance-keyed `balloon-green.webp` and the
unreferenced `assets/hero/*.svg` / `balloons.svg` originals remain in the
folder but are not requested by `index.html`.

**Flower / petal assets (reserved)**: `assets/hero/flower-{bud,single,spray}.svg`
and `petal-{1,2,3}.svg` are processed and trimmed but **not placed** in the
hero yet — the scene plate already carries corner florals, and these are for
the later component-animation step.

### Hero story, panels & page 4 (content)
The hero is the whole page: after the blue-scene panels, the view continues to
the tall arched page-4 chapter (plate soft-fade, then the closing copy), where
the scroll ends. There is no lower page — no Details, Dress Code, RSVP or
footer section. `CONFIG` holds all copy: the couple's names, the host line, the
5-line story, the two chapter-2 panel captions, the Save the Date title/date,
and the chapter-3 closing message / time / waiting line / venue (placeholders —
edit freely).

## Adding / Changing Content

1. **Names / date / venue** → edit `CONFIG` (script block) — everything else derives.
2. **Fonts** → swap Google Fonts URL in `<head>` + update `--script` / `--serif` / `--sans` (now Della Respira for serif/sans, Great Vibes for names only).
3. **Colors** → edit `:root` custom properties.
4. **Envelope artwork** → replace `assets/envelope-body.svg` / `assets/envelope-flap.svg` (keep the 2:1 `1774×887` viewBox, the flat flap edge at 3.44%, and the vector ink untouched; the embedded `1568×784` petal WebP is lossy q82). The `.bg` still crops `assets/envelope-body.webp` (recompressed q50); re-check it if the petals move.
5. **Hero scene** → replace `assets/hero/scene.webp` (keep 2:3, 1024×1536; lossy WebP q88) and adjust the `.hero-art .*` percentage rules if the composition moves. Overlay art and flower assets live in `assets/hero/`; the placed bunting/balloon images are full-resolution alpha WebPs (q86, alphaQuality 100) converted from the supplied SVGs' embedded PNGs. Chapter 2's plate is `assets/hero/scene-blush.webp` (841×1870, ~171 KB — lossy q88 WebP converted from `scene-blush.png`); `.scene-blush` reads that URL while `.hero-backdrop-next` reads `assets/hero/scene-blush-blur.webp`. Keep the new plate tall (~0.45 aspect) and in the same composition (clear sky pocket in the upper half) if the panel placement should stay unchanged. The current `scene-blush-blur.webp` is a legacy pre-blurred backdrop left untouched to preserve the rendered poster-mode side bars; regenerate it (192×288, blur/brightness/saturation baked in; no live CSS filter) only if you intend to change those bars. Chapter 3's plate is `assets/page-4.webp` (1079×2400, ~132 KB — lossy q88, tall arch with hanging lamps and ribbons); keep it tall (~0.45 aspect) with a clear arch interior for `.page4-content`, and re-check the text placement if the arch or ribbons move.
6. **Hero story, chapter 2 panels & chapter 3 copy** → edit `CONFIG.story` (one line per hard line break; keep `TXT.story = CONFIG.story`). `.story-text` and `.sr-only` both use `data-bind="story"` and are re-split into lines/words/chars on load. No markup changes needed. Edit `CONFIG.panel2*/panel3*` for the two panel captions/body, and `CONFIG.page4Message/page4Time/page4Waiting/page4Venue` for the closing copy (the date reuses `CONFIG.saveDate`); check wrapping on narrow stages (panel body has a 2-column layout down to ~320px, page-4 copy is one centered column).
7. **Chapter 3 divider / pin icon / map link** → `.p4-divider` embeds the supplied divider as one inline vector `<path>` (`viewBox="11 0 84.25 5"` cropped to the line + rosette, `fill:currentColor`, colour `#FF6C8A`); `.p4-pin` embeds the supplied `place_icon.svg` path (`#706D68`); `.p4-map` embeds the supplied Google Maps pin SVG (`viewBox="-55.5 0 367 367"`). The divider and pin are decorative (`aria-hidden="true"`), size via CSS (`clamp(150px,50cqw,300px)` / `clamp(9px,2.1cqw,13px)`); the map link's accessible name is its `aria-label` and its `href` comes from `CONFIG.mapUrl` or `CONFIG.page4Venue`.

---

## Full-screen / installable launch

- `manifest.json` (served from the site root) declares `"display": "fullscreen"` with `"display_override": ["fullscreen", "standalone", "minimal-ui"]`, `start_url`/`scope` `./`, `background_color` `#2E1322` (intro backdrop) and `theme_color` `#F3E9D8`.
- Icons live in `assets/icons/`: `icon-192.png`, `icon-512.png` (both `any` and `maskable` in the manifest) and `icon-180.png` for the iOS home screen. They are square crops of the chapter-2 blush scene (`assets/hero/scene-blush.webp`, `object-position: 50% 63%`).
- `<head>` also carries `mobile-web-app-capable`, `apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style="black-translucent"`, `apple-mobile-web-app-title`, `application-name`, `<link rel="manifest">`, `<link rel="icon">` and `<link rel="apple-touch-icon">`.
- Full-screen safe areas: `.hint` and `.cue` add `env(safe-area-inset-bottom, 0px)` to their bottom offsets so they clear the home indicator; `@media (display-mode:fullscreen),(display-mode:standalone)` sets `overscroll-behavior:none` on `html,body` to suppress pull-to-refresh/rubber-band.
- A normal browser tab is not made fullscreen by the manifest (browsers only honor `display:fullscreen` when launched as an installed app). The intro's `open()` therefore calls `enterFullscreen()` — `document.documentElement.requestFullscreen({navigationUI:'hide'})` (plus the `webkit` prefix) inside the envelope tap/key gesture, swallowing rejections so audio/intro never block. The manifest covers home-screen installs; the Fullscreen API covers direct browser visits (iOS Safari has no element Fullscreen API, so iOS relies on Add to Home Screen).

---

## Accessibility & Motion

- `prefers-reduced-motion: reduce` → intro skips animation, instant reveal; all transitions/animations disabled via the media query near the end of the style block; `.hero-wrap{height:auto}` / `.hero{position:relative}` remove the sticky scroll distance and the story/chapter timeline is not created (normal hero copy stays visible; story, blush scene, panels, page-4 plate and closing copy stay hidden).
- Hero story, panels & page 4: `.hero-story` is `aria-hidden="true"` before the typing trigger and after the fade element completes (exposed while the story is visible, including while typing or fading is rushed ahead by scroll), and `.hero-panels` / `.save-the-date` are `aria-hidden="true"` until the panels element's trigger (`t >= 1.55`) and again once the page-4 background's text exit completes (0.6s into that span); visible animated panel text is `aria-hidden="true"` and `.sr-only` plain-text copies carry each chapter for screen readers. `.page4-content` is `aria-hidden="true"` until the page-4 copy trigger (`t >= 4.38`), then exposes its normal text; the divider and pin SVGs stay `aria-hidden="true"`.
- Semantic HTML: `<button role="button" tabindex="0">`, `aria-label` on interactive elements.
- Focus styles preserved (`outline:none` only with custom `:focus-visible` equivalent via `-webkit-tap-highlight-color`).
- Color contrast: all text on backgrounds meets WCAG AA (plum on parchment/cream, cream on plum).

---

## Performance Notes

- **Single HTML file (plus external audio)** — ~60 KB raw / ~19 KB gz markup+CSS+JS; no bundles, no framework. The 2.53 MB background track is the only large asset and lives at `assets/background.mp3`.
- **External audio**: `assets/background.mp3` (2,529,838 bytes, ~156 s, 128 kbps stereo, bytes unchanged) is referenced by `<audio id="bgm" loop preload="auto" src="assets/background.mp3">`. It is no longer base64-inlined (which added ~3.37 MB to `index.html` and blocked HTML parsing); `preload="auto"` starts the download alongside intro loading so tapping the envelope starts playback with no buffering delay once buffered.
- **Fonts**: `preconnect` + async stylesheet (`media="print" onload="this.media='all'"`, `<noscript>` fallback) + `display=swap`; only two families. The external CSS no longer blocks first paint / CSS image discovery.
- **Intro-first network priority**: `<link rel="preload" as="image" fetchpriority="high">` for `envelope-body.svg` + `envelope-flap.svg`; the `.bg` `envelope-body.webp` is a normal CSS background. Hero art is in `data-src` (no request at parse) with `fetchpriority="low"`, and `loadHero()` only injects `src`s once the envelope face + flap have loaded (or on tap). `gsap.min.js` + `ScrollTrigger.min.js` are injected by `loadGsap()` at the same point (not in initial HTML). Result: the envelope's ~306 KB (body 134 KB + flap 142 KB + webp 30 KB) no longer competes with ~1.1 MB of hero art + 118 KB of scripts. Measured cold-cache load (Playwright headless Chromium, 1.6 Mbps / 150 ms throttle): DCL 0.9 s (was 19.6 s), intro art ready 3.5 s (was 19.7 s), full hero ready 11.0 s (was 65.6 s), total transfer 4.10 MB (was 13.41 MB). On unthrottled localhost: intro art 0.23 s (was 0.42 s), hero ready 0.33 s (was 0.44 s).
- **Images**: two self-contained intro SVGs (`envelope-body.svg` ~134 KB, `envelope-flap.svg` ~142 KB; gzip ~97/~85 KB) plus `envelope-body.webp` (~30 KB) used only for `.bg`. Loaded once, cached. The petal field is embedded at `1568×784`. Hero: `assets/hero/scene.webp` (~261 KB, 1024×1536; shared by `.scene` and `.scene-front`), chapter 2 `scene-blush.webp` (~171 KB, 841×1870), chapter 3 `assets/page-4.webp` (~132 KB, 1079×2400), two pre-blurred sidebar backdrops `scene-blur.webp` (~1.8 KB) and `scene-blush-blur.webp` (~2.3 KB; both 192×288, blur/brightness/saturation baked in), plus four placed overlay WebPs (`bunting.webp` ~190 KB, `balloon-pink.webp` ~124 KB, `balloon-sage.webp` ~109 KB, `balloon-blue.webp` ~100 KB) — ~1.09 MB total hero art (was ~9.4 MB). `.scene-blush` reads `scene-blush.webp`; `.scene-page4` reads `assets/page-4.webp`; each backdrop reads its own pre-blurred WebP. Flower/petal assets are not requested until placed. `.hero-backdrop*` are `display:none` at `max-aspect-ratio:2/3` (full-bleed phone stage hides them). The heavy unreferenced originals (`scene.svg`, `scene-blush.png`, `bunting.svg`, `balloon-*.svg`, `balloons.svg`) are kept in `assets/` as legacy sources but are never requested by the page.
- **Procedural textures**: Inline SVG data URLs — zero requests, GPU-friendly filters.
- **No CDN / no analytics**: GSAP 3 core (~73 KB raw, ~28 KB gz) and ScrollTrigger (~45 KB raw) are vendored locally at `assets/vendor/`; no analytics, no tracking, no runtime third-party requests beyond Google Fonts.
- **First paint**: Intro envelope (preloaded) + `.bg` + hint; no canvas or JS-generated art. Hero scene/backdrop/text load after the envelope assets and are painted behind the intro so opening is a composite. On the page: `.rv` scroll-reveal, eight transform-only GSAP hero tweens (bunting + three balloons × rotation + yPercent), and the ScrollTrigger-driven master timeline (direct `tl.time()` from scroll progress) for the copy exit and end hold, plus five triggered story elements (8s typing, 1.5s text fade/blue-scene crossfade, 4.5s panels fade/parallax drift — Save the Date 1.5s, then left text 1.5s, then right text 1.5s, the 2.1s page-4 background element — 0.6s panels text exit left followed by 1.5s plate soft-fade, and the 2.2s page-4 copy entrance — message 1.1s, date/time overlapping by 0.55s, divider/location finishing at 2.2s) with scroll floors + snaps (opacity/transforms only; no pin, compositor-friendly sticky hero).
- **Hero crossfade smoothness**: the blush crossfade animates opacity only (no live CSS `filter:blur` or scale on `.hero-backdrop-next`/`.scene-blush`), the side-bar backdrops are pre-blurred 192×288 WebPs and are hidden on full-bleed narrow stages, and `syncState` sets timeline time directly from scroll progress on every update (no scrub tween / catch-up easing). The fade/crossfade element only touches opacity/transform; result is 60 fps scroll-linked crossfade on desktop and phone with no lag behind wheel/touch scroll.

---

## Browser Support

| Feature | Minimum |
|---------|---------|
| CSS custom properties | Chrome 49 / FF 31 / Safari 9.1 / Edge 16 |
| `aspect-ratio` | Chrome 88 / FF 89 / Safari 15 / Edge 88 |
| `100svh` / `lvh` / `dvh` | Chrome 108 / FF 101 / Safari 15.4 / Edge 108 |
| `position: sticky` | Chrome 56 / FF 32 / Safari 13.1 / Edge 16 |
| `overflow-x: clip` | Chrome 90 / FF 81 / Safari 16 / Edge 90 (falls back to root `overflow-x:hidden` clip) |
| `loading`/priority hints (`fetchpriority`) | Progressive enhancement (Chrome 101+ / FF 132+ / Safari 17.2+); ignored elsewhere |
| `prefers-reduced-motion` | Chrome 74 / FF 63 / Safari 10.1 / Edge 79 |
| WebP (alpha) | All modern (2018+) |
| SVG in `<img>` + embedded WebP | All modern (2018+) |
| `IntersectionObserver` | Chrome 51 / FF 55 / Safari 12.1 / Edge 16 |

Graceful degradation: on older browsers the envelope still works (viewport-unit fallbacks), animations run, content is readable. Without JS the intro (`body.locked`) cannot be opened — unchanged from before.

---

## File Layout

```
upgraded-memory/
├── index.html          # HTML + CSS + JS (~60 KB raw; references external audio)
├── manifest.json       # PWA manifest: fullscreen display, icons, theme colors
├── assets/
│   ├── background.mp3      # background track requested by <audio id="bgm" preload="auto"> (2.53 MB)
│   ├── envelope-body.svg   # face: embedded petal WebP + vector mantra (~134 KB)
│   ├── envelope-body.webp  # face bitmap, recompressed crop source for .bg (~30 KB)
│   ├── envelope-flap.svg   # flap: embedded petal WebP + vector Ganesha (~142 KB)
│   ├── page-4.webp         # 1079×2400 lossy q88 tall arched chapter 3 plate (~132 KB)
│   ├── icons/
│   │   ├── icon-180.png    # apple-touch-icon (blush scene square crop)
│   │   ├── icon-192.png    # manifest icon (any)
│   │   └── icon-512.png    # manifest icon (any + maskable)
│   ├── hero/
│   │   ├── scene.webp      # 1024×1536 illustrated 2:3 plate (~261 KB, q88)
│   │   ├── scene-blush.webp # 841×1870 chapter 2 tall arch plate (~171 KB, q88)
│   │   ├── scene-blur.webp       # 192×288 pre-blurred sidebar backdrop for scene.webp
│   │   ├── scene-blush-blur.webp # 192×288 legacy pre-blurred sidebar backdrop (unchanged)
│   │   ├── bunting.webp    # 1699×735 overlay (~190 KB, alphaQuality 100)
│   │   ├── balloon-pink.webp / balloon-sage.webp / balloon-blue.webp  # full-res alpha overlays
│   │   ├── flower-bud.svg / flower-single.svg / flower-spray.svg  # reserved for animation (+ .webp variants)
│   │   ├── petal-1.svg / petal-2.svg / petal-3.svg                # reserved for animation (+ .webp variants)
│   │   ├── water-ripples.svg  # unused support asset
│   │   └── scene.svg / scene-blush.png / bunting.svg / balloon-*.svg / balloons.svg / balloon-green.webp  # legacy unreferenced originals
│   └── vendor/
│       ├── gsap.min.js           # GSAP 3.15.1 core (sway + story)
│       └── ScrollTrigger.min.js  # GSAP ScrollTrigger 3.15.1 (no pin; story timeline)
└── AGENTS.md           # this file
```

---

## Common Tasks

| Task | How |
|------|-----|
| Change couple names | Edit `CONFIG.nameA` / `CONFIG.nameB` |
| Swap app icon / full-screen settings | Replace PNGs in `assets/icons/` (keep square 180/192/512) and edit `manifest.json` (`display`, colors, `start_url`); keep the `<head>` manifest + Apple meta links |
| Swap envelope art | Replace `assets/envelope-*.svg` (keep 2:1, the flap's flat edge at 3.44%, and the vector ink), keeping the embedded `1568×784` petal WebP (q82) plus vector paths; then re-check the knobs in *Asset contract* (the `.bg` crop uses `assets/envelope-body.webp`) |
| Swap hero art | Replace `assets/hero/scene.webp` (keep 2:3, 1024×1536) and the overlay WebPs (`bunting.webp`, `balloon-pink.webp`, `balloon-sage.webp`, `balloon-blue.webp`; keep alpha and aspect ratios), then re-check the `.hero-art .*` percentages in *Hero* above; if the scene plate's arch moves, regenerate the `.scene-front` mask path from its new inner wall contour and regenerate `assets/hero/scene-blur.webp` (192×288, cover, blur/brightness/saturation baked in) |
| Swap chapter 2 art | Replace `assets/hero/scene-blush.webp` (keep it tall, ~0.45 aspect, with a clear sky pocket in the upper half); regenerate `assets/hero/scene-blush-blur.webp` (192×288, cover, blur/brightness/saturation baked in) from it if you also want the poster side bars to change |
| Swap chapter 3 art / copy | Replace `assets/page-4.webp` (keep it tall, ~0.45 aspect, with a clear arch interior), then re-check `.page4-content` placement at phone and poster sizes; edit `CONFIG.page4Message/page4Time/page4Waiting/page4Venue` for copy (date reuses `CONFIG.saveDate`); set `CONFIG.mapUrl` (the Google Maps link variable near the top of the script) to the desired URL |
| Adjust hero sway | Edit the `sway` array in `index.html` (`[selector, angle°, duration, delay, bob %, bobDuration, bobDelay]`; first row is the bunting) |
| Adjust hero story, panel & page-4 copy | Edit `CONFIG.story` (newlines = hard lines), `CONFIG.panel2*/panel3*`, `CONFIG.page4Message/page4Time/page4Waiting/page4Venue/mapUrl`; re-check line wrapping on narrow stages |
| Adjust story/chapter pacing | Edit the `heroStoryTransition()` constants: `TYPE_AT` (0.35 typing trigger), `TYPE_SECONDS` (8s typing at rest), `TYPE_END` (0.75 end of typing span; fade + blue-scene trigger), `FADE_SECONDS` (1.5s text fade + crossfade at rest), `FADE_END` (1.55 end of fade span; panels element triggers), `PANEL_AT` (`FADE_END`; panels element triggers — Save the Date first, then Dhruv, then Khushi), `PANEL_END` (2.28 end of panels span; page-4 background trigger), `PANEL_SECONDS` (1.5s per block — 4.5s total for the panels timeline at rest: Save the Date 0→1.5s, left panel 1.5→3s, right panel 3→4.5s), `TEXT_EXIT_SECONDS` (0.6s panels text exit at rest), `PAGE4_SECONDS` (1.5s page-4 plate soft-fade at rest), `PAGE4_BG_AT` (`PANEL_END`; text exit + plate fade trigger as one element), `PAGE4_BG_END`/`PAGE4_TEXT_AT` (4.38 end of background span and page-4 copy trigger), `PAGE4_TEXT_SECONDS` (2.2s page-4 copy entrance at rest), `P4_LAYER_SECONDS` (1.1s per parallax layer), `PAGE4_TEXT_END` (5.28 end of copy span), copy exit `0–0.4`, end hold `5.28–5.38`. Keep `.hero-wrap` `700svh` / pace near ~130svh per timeline unit. `syncState` sets `tl.time()` directly from scroll progress and `mapTime()` applies each element's snap after it auto-completes at rest, so the next scroll starts the next element with no dead band; all five story/chapter elements are time-based at rest but floored by scroll progress across their spans (`TYPE_AT → TYPE_END`, `TYPE_END → FADE_END`, `PANEL_AT → PANEL_END`, `PAGE4_BG_AT → PAGE4_BG_END`, `PAGE4_TEXT_AT → PAGE4_TEXT_END`) so rushing ahead rushes them. Keep element spans within `total` (master duration is the hold tween at `PAGE4_TEXT_END` + 0.1) |
| Adjust animation speed | Tweak the transition durations in `.slide` / `.flap img`, `.intro.leave`, `TYPE_SECONDS`, `FADE_SECONDS`, `PANEL_SECONDS`, `PAGE4_SECONDS`, `PAGE4_TEXT_SECONDS` and the scrubbed timeline positions/durations in `heroStoryTransition()` |
| Swap background track | Replace `assets/background.mp3`; `<audio id="bgm" loop preload="auto" src="assets/background.mp3">` in `index.html` references it directly (no re-encoding into the HTML). Keep the tag before the inline `<script>` and preserve `loop`/`preload`; the optional title/artist metadata in the source MP3 is present in the current file |

---

## Gotchas

1. **Don't minify the HTML** — the inline SVG data URLs in `:root` are fragile to whitespace changes. If you must minify, use a tool that preserves data URLs intact.
2. **Hero overlays are stage-relative** — `.hero-art .*` rules use `%` of `.hero-stage`, so they stay inside the frame in both modes (poster stage 2:3; phone stage = full viewport). The scene itself uses `object-fit:cover`, so on tall phones its side margins crop further; if the composition moves, re-check both overlay % and the `cover` crop. `.hero-backdrop` / `.hero-backdrop-next` are pre-blurred 192×288 WebP copies (`scene-blur.webp` / `scene-blush-blur.webp`) with no live CSS filter/transform: regenerate them if the scene plates change, and keep them `display:none` at `max-aspect-ratio:2/3` where the full-bleed stage covers the hero. `.scene-blush` must stay **after the balloons** in `.hero-art` so its fade covers the first scene's overlays cleanly; the text/panels live higher in `.hero-stage` (z-index 2).
3. **`body.locked`** prevents scroll during intro; removed in `reveal()`. Don't add global `overflow:hidden` elsewhere. `html` carries `overflow-x:hidden` and `body` uses `overflow-x:clip` (not `hidden`) — a `hidden` body would become a scroll container and break the hero's `position:sticky`.
4. **Envelope size** controlled by `--u`, `--flapw`, `--bodyw` and the `--z` zoom in the `.intro` rule — `--z` sets how far the envelope is scaled up (it must stay in sync with the face's bottom edge reaching `100svh`).
5. **No build pipeline** — edits to `index.html` are live immediately (no git writes unless asked).
6. **Hero overlays are full-res alpha WebPs** — `bunting.webp` and the three `balloon-*.webp` files were converted from the supplied SVGs' embedded PNGs at their native pixel dimensions with `alphaQuality:100`; keep alpha and aspect ratio if you replace them. (`balloon-green.webp` is a legacy low-res keyed cutout, no longer referenced.)
7. **GSAP owns overlay transforms** — don't add a CSS `transform` to `.balloon*` or `.bunting` placement rules (use `left/top/width`); the bunting is centered by `left: 9%` with `width: 82%`. Pivot the sway via `transform-origin` in CSS. If you animate another element that has its own CSS transform, either move the offset into layout (preferred) or let GSAP account for it via `xPercent`/`yPercent` — never mix GSAP tweens with a CSS transform on the same element.
8. **Bunting ends hide behind `.scene-front`** — the foreground scene copy and its mask are the layering mechanism; keep it *after* `.bunting` and *before* the balloons in DOM order. Don't remove the `scene` class from `.scene-front` (it supplies positioning and `object-fit:cover`), and keep the mask's 1024×1536 frame matched to `scene.webp` so `mask-size:cover` tracks the scene crop.
9. **Never add `pin:true` to the story ScrollTrigger** — JS pinning writes an inline `position:fixed` height measured from the initial toolbar-visible viewport; when mobile browser bars hide the viewport grows and exposes a white gap under the hero. The sticky `.hero-wrap` + `100lvh` solution is deliberate. If you edit `.hero-wrap` height, keep it `calc(100lvh + <scroll distance>)` so the hero always covers the expanded viewport.
10. **Hero art uses `data-src`, not `src`** — `loadHero()` in the intro IIFE swaps in the `src`s and calls `loadGsap()` once the envelope face + flap load (or on tap). If you add a new hero image, give it `data-src` + `fetchpriority="low"` (otherwise it reloads the initial-load contention that delayed the mantra). Vendor GSAP/ScrollTrigger scripts are injected by `loadGsap()` with `async:false`; keep gsap first.
11. **Staggered from/fromTo in a timeline** only renders the first target's starting values immediately — set hidden character states with `gsap.set(chars, …)` before `tl.to(chars, …)` or every character after the first stays visible at scroll 0.
12. **Chapter 2/3 layers default hidden** — `.scene-blush`, `.hero-backdrop-next`, `.chapter2-veil`, `.hero-panels .panel`, `.scene-page4` and `.page4-content .plx-*` start at `opacity:0` in CSS; the fade/panels/page-4 elements reveal them, so reduced-motion / missing-GSAP naturally leaves them hidden. Don't flip them visible in CSS, and keep panel text `aria-hidden` with `.sr-only` copies toggled by the wrapper's `aria-hidden` at the panels element's trigger (`t >= 1.55`). Keep the story text fade-out and the blue-scene soft-fade together in the fade element sharing the full `FADE_SECONDS` (never split them or make the story fade-out a separate short tween): the element must stay coherent whether playing at rest or being rushed by scroll. Save the Date, both panels and their parallax layers stay in one timeline/element, entering in order: Save the Date first (`0 → 1.5s`), left panel Dhruv (`1.5 → 3s`), right panel Khushi (`3 → 4.5s`), one floor/one snap; the panels text exit (`0 → 0.6s`) followed by the page-4 plate soft-fade (`0.6 → 2.1s`) stay in one page-4 background timeline/element with one floor/one snap; the closing copy's message, date/time and divider/location layers stay in one page-4 copy timeline/element with one floor/one snap; all five story/chapter elements are time-based at rest with scroll floors across their spans, so rushing ahead rushes each to completion before the next phase begins — never reintroduce a lock/gate that freezes a chapter while an element catches up.
13. **Crossfade stays cheap and 1:1 with scroll** — `heroStoryTransition()` sets `tl.time()` directly from scroll progress in `syncState` (no scrub tween or numeric `scrub:1` catch-up ease, which reads as stop-start on linear opacity ramps in bursty scrolls), `.scene-blush` animates opacity only (no scale/filter), and the backdrop blur is baked into the low-res WebP assets instead of animating a full-screen CSS `filter:blur(46px)`. Don't reintroduce a live blur/transform on `.hero-backdrop-next` or a numeric scrub without re-checking frame pacing on desktop and phone. If any of the five triggered elements auto-completes before its span ends, its `{r, c: end}` snap anchor lets `mapTime` skip the unused span so the next scroll starts the next phase immediately (no dead band); scrolling back below an element's trigger in effective time resets it and clears its snap so re-entering replays it.

---

## License / Credits

- Fonts: [Della Respira](https://fonts.google.com/specimen/Della+Respira) (SIL OFL), [Great Vibes](https://fonts.google.com/specimen/Great+Vibes) (SIL OFL)
- Procedural textures: custom SVG `feTurbulence` filters
- Envelope artwork: derived from user-provided reference images
- Hero scene artwork: user-provided illustrated plate and overlay pieces (bunting, balloons, flowers/petals)
- Animation library: [GSAP 3](https://gsap.com) core, vendored locally (standard license)
- Code: vanilla JS, no framework

---

*Generated for the upgraded-memory repo. Keep this file in sync with `index.html` changes.*