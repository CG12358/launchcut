---
name: launchcut
license: CC-BY-NC-SA-4.0 (attribution required, noncommercial use only, share-alike; see LICENSE)
description: >-
  Master launch-film director combining /brag (product inspection, commercial positioning, share copy),
  /onetake (true single-take HTML motion composition with 180° shutter blur and recorded CC0 audio),
  and /eyes (frame-level QA and 3-lens audience audit). Use when asked to "/launchcut", "make a launch video",
  "brag about this", "make a product promo", "create a one-take demo", or showcase a product's USP for LinkedIn, X, or investors.
---

# /launchcut

One stage. Three lenses. Zero slop.

`/launchcut` is an orchestrator skill that fuses three open-source agent skills into one end-to-end launch-film workflow without duplicating their scripts or assets:

- **Positioning & Copy (`/brag`)** — reads the real codebase, extracts commercial/user outcomes (never dev-spec filler), writes `share-copy.txt`, and supplies CC0 music & Kenney foley (`<brag-skill-dir>/assets/`).
- **Motion Engine (`/onetake`)** — builds a deterministic single-HTML `window.__seek(t)` composition using `<onetake-skill-dir>/lib/motion.js` + OFL fonts, renders with real `180°` shutter motion blur (`scripts/render.py`), and checks continuity/curves/framing (`scripts/probe.py`, `scripts/stills.py`, `scripts/verify_promo.py`).
- **Visual & Audio QA (`/eyes`)** — indexes the rendered MP4 (`eyes index`, `eyes dna`, `eyes burst`) to catch stutters, hard-cut snaps, clipped text, and audio warps before the user ever sees a flawed draft.

---

## Mode Selection (pick what fits the product)

| Product Type | Best Mode | Visual Spine |
|---|---|---|
| Chrome extension, SaaS, web app | **Single-Stage UI Take** *(default)* | One persistent product UI on a continuous canvas; macro zoom-in → live interaction → wide reveal → silky iris lockup (`0` scene swaps). |
| CLI tool, API, dev library, infra | **Scale / Signal Dive** | One continuous Z-axis zoom through real terminal/output evidence into the product's core claim. |
| Product replacing a broken habit | **In-Place Before/After** | Start macro inside the old cliché/workflow, strike or delete it *in place*, and reveal the product solving it inside the exact same container. |

---

## The 5-Stage Pipeline (strict order)

### Stage 1 · Code & Commercial Audit
Inspect the project code (skip secrets, `.env`, keys, and personal data — substitute fictional stand-ins for any real user data). Answer these 5 questions before designing:
1. **What painful cliché or friction does this kill?** *(Your 0–2s hook)*
2. **What is the 1-glance visual proof?** *(Actual UI/output, never abstract filler)*
3. **What user/buyer outcome does it deliver?** *(Lead with commercial/user value — never headline bug fixes or raw stack specs like "local key" or "fast API" as the primary moat)*
4. **What makes an investor or buyer care?** *(Distribution, workflow wedge, or defensible positioning)*
5. **What is the end-card category + CTA?** *(Always name what it is and how to try it — e.g. `Chrome Extension · LinkedIn · Free BYOK`)*

Write `<output-dir>/launch-plan.md` with these answers.

### Stage 2 · Three Concepts (Hard Gate)
Propose **3 genuinely distinct visual concepts** (different central picture ideas, not 3 slide decks). For each, state:
- One-sentence picture idea & hook frame (`0.0s`)
- What physically carries across the film
- Named look from `<onetake-skill-dir>/looks/looks.json` (`ember`, `paper`, `dusk`, `tabletop`, `riso`, `ultramarine`, `thermal`) or native product palette

**Stop and let the user pick the concept + aspect ratio** (`16:9` 1920×1080 default, `9:16` vertical, or `1:1` square).

### Stage 3 · True One-Take Composition
Copy `<onetake-skill-dir>/lib/motion.js` and the chosen OFL `.ttf` fonts from `<onetake-skill-dir>/looks/fonts/` into `<output-dir>/composition/` and author one deterministic `comp.html` (`window.__seek(t)`, `window.__meta`, `window.__track`, `window.__motion`).

**Non-negotiable craft laws:**
- **One persistent stage, zero fake-carry slides:** Never hide/swap separate `display:none` cards behind a flying dot. Keep the real product stage on screen under one continuous camera.
- **Silky camera curves, zero UI shakes:** Use `OM.ease.cubicInOut` or `OM.ease.quintInOut` on all camera pans (`~80–130 px/frame` peak). Never use `ease.expoOut` on camera pans (its frame-1 velocity spike trips `render.py`'s hard-cut detector and stutters). Put tactile spring physics on clicked elements (`OM.press`), not the camera.
- **Cold-feed mobile readability:** Assume 70% watch muted in a ~500px feed card. Zoom `≥ 1.45×` onto live UI proof and hold key copy transformations for `≥ 1.8–2.0s`.
- **Zero single-frame DOM jumps:** Pre-size dynamic boxes before inserting multi-line text and reveal new copy with `OM.maskRise`. Parent strike/highlight overlays inside the element they annotate so they move and tilt in lockstep.
- **Zero half-cropped headlines:** Verify zoomed-in stills so titles are either fully inside the frame or cleanly off-screen.
- **Silky iris transitions:** Any full-screen `OM.iris` curtain must be `≥ 0.85s` on `ease.cubicInOut` (never a 3-frame `expoInOut` snap).
- **No 3D CSS transforms or `<canvas>` behind DOM replicas** (prevents raster-scale text blur).

**Gate:** Run `<onetake-skill-dir>/scripts/probe.py` (`continuity = 1.00`, `0` off-frame samples) and `<onetake-skill-dir>/scripts/stills.py`, then visually inspect the contact sheet before rendering.

### Stage 4 · Frame-1 Editorial Sound & 180° Shutter Render
Build `<output-dir>/composition/score.py` using **recorded CC0 audio only** (music from `<brag-skill-dir>/assets/music/`, foley from `<brag-skill-dir>/assets/sfx/` — never synthesized tones):
- **Sound starts at `0.0s`:** Never mute the opening `1–1.5s` (reads as broken audio).
- **No mid-phrase volume dips or heavy low-passing:** Let full-bandwidth music play steadily and naturally across the action; hit `verify_promo.py`'s quiet-audio requirement via a clean, natural fade-out (`~1.1s`) into the final lockup hold.
- **Tactile recorded foley:** Layer varied mechanical keyboard taps (`keyboard/keypress-001..020.wav`) on typing beats and subtle interface/card clicks (`interface/click_002.ogg`, `casino/card-place-*.ogg`) on real interactions. Peak ceiling `-4 dBFS` so AAC stays under `-3 dBFS`.

Render 1080p30 draft with `<onetake-skill-dir>/scripts/render.py` (`--sfx mix.wav`). Only render 4K60 (`--final`) after the user accepts the cut.

### Stage 5 · `/eyes` QA, 3-Lens Audit & Delivery
1. Run `<onetake-skill-dir>/scripts/verify_promo.py` (`--comp`, `--shots`) — must hit **`VERDICT: PASS`**.
2. Run `eyes index --force <output-dir>/launch.mp4`, `eyes dna`, and `eyes burst` around the 2 fastest transitions. Fix any false cut, DOM jump, clipped text, or audio issue (`--remux` for audio-only tweaks takes `< 1s`).
3. Audit the final cut across **3 lenses**:
   - **Cold Feed Scroller** (muted, ~500px card): Is the hook instant and the proof legible?
   - **Target User**: Does the before→after contrast land and is the CTA clear?
   - **Investor / Buyer**: Does this feel like a real product wedge rather than a wrapper?
4. Extract the strongest hero frame to `<output-dir>/poster.jpg` and write `<output-dir>/share-copy.txt` (zero generic SaaS fluff).
