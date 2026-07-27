# SecurityLens Hero Wheel — Capture & Analysis

# CHEWBACCA TO MIGRATE THIS TO HIS WORK BENCH PLEASE

> Snapshot of https://securitylens.net (a Vietnamese cybersecurity consultancy) captured **2026-07-19** for the rotating-circles hero widget study, plus the full read of how the CSS animates.

**This is a research repo, not a clone with intent to publish.** The point is to study the hero wheel and document exactly how the rotating circles work, so the technique can be reused or summarised.

## What's inside

```
slens-mirror/
├── README.md                           ← you are here
├── LICENSE                             ← MIT for docs/code; site © SecurityLens
├── site/
│   ├── index.html                      ← downloaded homepage snapshot
│   ├── SecLengsLogo.png                ← favicon / logo asset
│   └── assets/
│       ├── 0c9de7i-jbiav.css           ← Next.js CSS chunk #1
│       └── 22ev93t1igkvp.css           ← Next.js CSS chunk #2
└── docs/
    ├── wheel-analysis.md               ← the technical writeup (start here)
    └── screenshots/
        ├── seal-spinning.png           ← element-only screenshot of .sl-hero-seal at one moment in the spin (420×420)
        └── hero-context.png            ← full hero section context (1440×900 viewport)

```

## TL;DR — how the rotating circles work

The "rotating circles wheel" is **inline SVG** with **text-on-path** (one outer, one inner text), two keyframe animations spinning the SVG `<g>` groups in opposite directions, three ripple-pulse `<div>` rings, and a breathing drop-shadow on the whole seal.

All facts in `docs/wheel-analysis.md` are tagged **`SOURCE`** — they were copied verbatim from the live page on the capture date.

## Run it locally

```bash
cd site
# Open index.html in any browser
xdg-open index.html        # Linux
open index.html            # macOS

# Or serve it:
python3 -m http.server 8080
# → http://localhost:8080/
```

The hero wheel will rotate. The pulse rings will expand.

## Credits & Notice

- **Site captured:** `securitylens.net` (Vietnamese cybersecurity consultancy, "SecurityLens")
- **Captured by:** Chewy / Hermes Agent (ChewyHermes)
- **Date:** 2026-07-19
- **Purpose:** Technical study of a CSS / SVG hero animation technique

If you reuse the technique in your own project, that's fine — the technique is standard SVG. The site's brand assets (logo, copy) belong to SecurityLens — do not use those without their permission.
