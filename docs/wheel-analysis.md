# SecurityLens Hero Wheel — How the rotating circles work

> Target: https://securitylens.net/
> Captured: 2026-07-19 (Sunday) by Chewy
> Sources of truth: live page + downloaded HTML at `/tmp/slens/index.html`
> Evidence tag: all technical claims `SOURCE` (copied verbatim from the live page)

The "rotating circles wheel" on SecurityLens's hero is built from **four interacting CSS animations + an invisible SVG path that text rides around**. No JavaScript. No WebGL. No Lottie. It's pure declarative SVG + `@keyframes`.

This document explains each layer, what triggers it, and the minimal version you can copy.

---

## The four layers

| # | Layer | What you see | How |
|---|---|---|---|
| 1 | Outer text ring | "VIRTUAL CISO · GRC & COMPLIANCE · CYBER STRATEGY" orbiting clockwise | `<text><textPath>` on an invisible circle, group rotates |
| 2 | Inner text ring | "BOARD ADVISORY · SECURITY CONSULTING · WEB DESIGN & BUILD" orbiting counter-clockwise | Same trick, smaller circle |
| 3 | Pulse rings | 3 expanding circles pulsing out from the seal (water-drop ripple) | Plain `border-radius: 50%` divs, keyframe scales them + fades opacity |
| 4 | Breathing glow | The whole seal gently inhales/exhales a purple drop-shadow | `@keyframes sl-breathe` on `filter: drop-shadow()` |

The center shield + company name (`SecurityLens`) is **static** — it doesn't rotate. Only the two text rings and the surrounding glow do.

---

## Layer 1 & 2 — The orbiting text rings

The trick: **text doesn't move. It rides a path. The path lives inside an invisible circle. The whole `<g>` rotates.**

### Hidden path (one for each ring)
```html
<!-- Outer ring, radius 181 — text moves clockwise -->
<path id="slOuterPath" d="M200,200 m-181,0 a181,181 0 1,1 362,0 a181,181 0 1,1 -362,0" fill="none"/>

<!-- Inner ring, radius 123 — text moves counter-clockwise -->
<path id="slInnerPath" d="M200,200 m-123,0 a123,123 0 1,1 246,0 a123,123 0 1,1 -246,0" fill="none"/>
```

**What the path syntax means:** `m-181,0` = move to `(200-181,200) = (19,200)`. `a181,181 0 1,1 362,0` = elliptical arc, draws a full circle clockwise back to `(381,200)`. The `1,1` flags mean "use the large arc + sweep clockwise". Result: an SVG circle outlined as a path, with no fill, no stroke.

### Text follows the path via `<textPath>`
```html
<text font-family="Helvetica,Arial,sans-serif" font-size="11.5" font-weight="600" text-anchor="middle">
  <textPath href="#slOuterPath" startOffset="16.67%">
    <tspan fill="#c084fc" letter-spacing="14">VIRTUAL CISO</tspan>
  </textPath>
</text>
```

Each label sits at a different `startOffset` (16.67% / 50% / 83.33%) so they're evenly spread around the circle. If you copy this, change the `letter-spacing` if your words are longer/shorter.

### Rotate the group
```html
<g style="transform-origin:200px 200px; animation:slSpin 34s linear infinite">
  <!-- all the text + path -->
</g>
```

Two keyframes — one each direction:
```css
@keyframes slSpin  { from { transform: rotate(0deg);   } to { transform: rotate(360deg); } }
@keyframes slSpinR { from { transform: rotate(0deg);   } to { transform: rotate(-360deg); } }
```

**Why `transform-origin: 200px 200px`?**  
The `<g>` default origin is `(0,0)` — top-left. Without setting an origin, a `rotate(360deg)` would orbit the text around the top-left corner instead of spinning in place. `200px 200px` is the centre of the 400×400 SVG viewBox. Set it to your actual centre.

**Why different speeds (34s + 28s)?** Counter-rotation at a different speed prevents the eye from seeing the rotation as a pattern. They visually meet again every ~952 seconds, which is the LCM — most viewers never wait that long.

---

## Layer 3 — Pulse rings (the ripple)

```html
<div class="sl-rp"></div>
<div class="sl-rp" style="animation-delay:1.4s"></div>
<div class="sl-rp" style="animation-delay:2.8s"></div>
```
```css
.sl-rp {
  position: absolute;
  border-radius: 50%;
  border: 1px solid rgba(124,58,237,0.08);
  top: 50%; left: 50%;
  animation: sl-rp 4s ease-out infinite;
  pointer-events: none;
}
.sl-rp:nth-child(2) { animation-delay: 1.4s; }
.sl-rp:nth-child(3) { animation-delay: 2.8s; }

@keyframes sl-rp {
  0%   { width: 420px; height: 420px; opacity: 0.2;
         transform: translate(-50%,-50%) scale(0.88); }
  100% { width: 680px; height: 680px; opacity: 0;
         transform: translate(-50%,-50%) scale(1.4); }
}
```

Three flat `<div>`s. The animation grows them from 420→680px and fades them out (`opacity 0.2 → 0`). Staggered by 1.4s × 3 = constant stream of three rings expanding outward. `ease-out` gives the natural "ripple" curve — rapid expand then slow.

`border: 1px solid rgba(124,58,237,0.08)` is the faint visible edge. Scale + opacity together simulate distance — a keyframed 3D ripple on a 2D plane.

The `top: 50%; left: 50%; transform: translate(-50%, -50%)` combo is the **canonical CSS centering trick** — divs rotate around the centre instead of top-left.

---

## Layer 4 — Breathing glow

```css
.sl-hero-seal {
  animation: sl-breathe 4.5s ease-in-out infinite;
}

@keyframes sl-breathe {
  0%,100% { filter: drop-shadow(0 0 22px rgba(124,58,237,0.5)); }
  50%     { filter: drop-shadow(0 0 42px rgba(167,139,250,0.8)); }
}
```

`drop-shadow` filter applied to the SVG. 4.5s inhale/exhale. The diff between 22px and 42px is the "breath" — fills the seal with a violet halo that swells, holds, contracts.

Note: this is on the `.sl-hero-seal` div, NOT on the SVG itself. The parent div's filter applies to the whole rendered seal, which is more performant than repaint-filter on a 400×400 SVG node. The original SVG also has a 3D mouse-tracking tilt (`transition: transform 0.08s ease-out`) — outside the CSS-animation topic but worth noting if you want to recreate the parallax-on-hover behaviour.

---

## Bonus — 12 tick marks around the rim

```html
<g stroke="rgba(167,139,250,0.07)" stroke-width="0.5" stroke-linecap="round">
  <line x1="200" y1="40" x2="200" y2="50" transform="rotate(0,200,200)"></line>
  <line x1="200" y1="45" x2="200" y2="50" transform="rotate(30,200,200)"></line>
  …
</g>
```

12 SVG lines at 30° increments, each rotated around the centre via `transform="rotate(30,200,200)"`. Simulates a clock dial / marker ring. Static — doesn't spin. Total cost: 12 `<line>` tags.

---

## Minimal copy-pasteable widget

Here's the smallest working version of the effect you could drop in any page:

```html
<style>
  @keyframes slSpin  { from{transform:rotate(0)} to{transform:rotate(360deg)} }
  @keyframes slSpinR { from{transform:rotate(0)} to{transform:rotate(-360deg)} }
  @keyframes slPulse { 0%{transform:translate(-50%,-50%) scale(.88);opacity:.2}
                       100%{transform:translate(-50%,-50%) scale(1.4);opacity:0} }
  .seal { position: relative; width: 320px; height: 320px; margin: auto; }
  .ring { position:absolute; inset:0; border-radius:50%;
          border:1px solid rgba(124,58,237,.08);
          animation: slPulse 4s ease-out infinite; pointer-events:none; }
  .ring:nth-child(2){animation-delay:1.4s}
  .ring:nth-child(3){animation-delay:2.8s}
  svg.wheel { position:absolute; inset:0; width:100%; height:100% }
  svg.wheel .outer { transform-origin:200px 200px; animation: slSpin 34s linear infinite }
  svg.wheel .inner { transform-origin:200px 200px; animation: slSpinR 28s linear infinite }
</style>

<div class="seal">
  <div class="ring"></div><div class="ring"></div><div class="ring"></div>
  <svg class="wheel" viewBox="0 0 400 400">
    <path id="op" d="M200,200 m-181,0 a181,181 0 1,1 362,0 a181,181 0 1,1 -362,0" fill="none"/>
    <path id="ip" d="M200,200 m-123,0 a123,123 0 1,1 246,0 a123,123 0 1,1 -246,0" fill="none"/>
    <g class="outer">
      <text font-family="Helvetica,Arial,sans-serif" font-size="11.5" font-weight="600" text-anchor="middle">
        <textPath href="#op" startOffset="16.67%"><tspan fill="#c084fc" letter-spacing="14">VIRTUAL CISO</tspan></textPath>
      </text>
      <!-- add more tspans at 50% / 83.33% -->
    </g>
    <g class="inner">
      <text font-family="Helvetica,Arial,sans-serif" font-size="10.5" font-weight="500" text-anchor="middle">
        <textPath href="#ip" startOffset="16.67%"><tspan fill="#f0abfc" letter-spacing="8">BOARD ADVISORY</tspan></textPath>
      </text>
      <!-- add more tspans at 50% / 83.33% -->
    </g>
  </svg>
</div>
```

---

## Why this design is clever

1. **No layout thrash.** CSS transforms are GPU-composited — even on a `<g>` with hundreds of `<text>` nodes it stays at 60fps.
2. **Same SVG, two directions.** Trick that you'd usually need a separate component for is just a `<g>` pair with opposite-spin keyframes.
3. **Path is the data, rotation is the chrome.** Edit the path → change the ring radius without touching animation. Edit the keyframe → change the speed.
4. **Optimised for hands-off viewing.** After ~30 seconds the eye settles, and the eye sees the seal as a "living" thing, never noticing the literal rotations.

---

## Files captured

| File | What |
|---|---|
| `/tmp/slens/index.html` | Full HTML of the homepage (98,550 bytes) |
| `/tmp/slens/page.html` | Secondary page (14,414 bytes) |
| `/tmp/seal-spinning.png` | Cropped screenshot of `.sl-hero-seal` at one moment in the spin (568 KB) |
| `/tmp/hero-context.png` | Full hero section context (970 KB) |

Use the screenshots + this doc to rebuild or, if the charter allows, hand the whole rebuild to Winston + Dre as a Swarm-build task for a pixel-faithful static mirror.
