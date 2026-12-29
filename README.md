# launchcut

**One stage. Three lenses. Zero slop.**

`launchcut` is a master AI agent skill for directing, rendering, and self-auditing short product launch films (15–25s) directly from a codebase — built for cold LinkedIn/X feeds, daily users, and investors/buyers.

It is an **orchestration skill** that combines the best strengths of three upstream open-source skills (without bundling or duplicating their source code or licensed assets):

1. **Commercial Positioning & Share Copy** — inspired by **`/brag`**
2. **True Single-Take HTML Motion & 180° Shutter Rendering** — inspired by **`/onetake`**
3. **Frame-Level Visual & Audio QA** — powered by **`/eyes`**

---

## Why `launchcut`?

Most AI-generated product videos fail in predictable ways:
- They read like **stitched-together slide decks** (`display:none` swaps disguised with a flying dot).
- They pitch **developer specs or bug fixes** instead of user/buyer outcomes.
- Text is **too small to read muted** inside a 500px LinkedIn/X feed card.
- Aggressive camera curves (`ease.expoOut`) cause **visible stutter**, and artificial mid-track audio ducking sounds like **warped tape**.

`launchcut` encodes hard-won production laws into a strict 5-stage pipeline:
1. **Code & Commercial Audit** — extracts the painful cliché your product kills, the 1-glance visual proof, buyer/user outcomes, and an explicit end-card category + CTA (zero secrets or PII).
2. **3 Distinct Concepts** — proposes three genuinely different visual ideas + looks before touching code.
3. **True One-Take Composition** — one persistent physical UI stage under a single silky `ease.cubicInOut` camera (`0` scene swaps, `0` UI shakes, pre-sized containers, `≥ 1.45×` cold-feed zoom on proof copy, `≥ 0.85s` silky iris transitions).
4. **Frame-1 Full-Bandwidth Sound & 180° Shutter Render** — full-bandwidth CC0 music from `0.0s` (no dead intro, no mid-phrase dips) + varied recorded foley, rendered at 1080p30 draft first (4K60 `--final` after approval).
5. **`/eyes` + 3-Lens Self-Audit** — runs `verify_promo.py`, `eyes index`, `eyes dna`, and `eyes burst` on transitions, then critiques the cut as a **Cold Scroller**, **Target User**, and **Investor/Buyer** before delivery.

---

## Prerequisites

Install the three upstream skills/tools that `launchcut` orchestrates:
- **`/brag`** (for the CC0 music & Kenney foley audio pack and product-brag conventions)
- **`/onetake`** (for `lib/motion.js`, OFL looks/fonts, `probe.py`, `stills.py`, `render.py`, and `verify_promo.py`)
- **`/eyes`** (`uv tool install git+https://github.com/moritzkremb/claude-eyes` + `eyes setup --fix`)

## Installation

Copy `SKILL.md` into your agent's skills directory:

```bash
# Example (Antigravity / Claude Code / compatible agents)
mkdir -p ~/.gemini/config/skills/launchcut
curl -fsSL https://raw.githubusercontent.com/CG12358/launchcut/main/SKILL.md \
  -o ~/.gemini/config/skills/launchcut/SKILL.md
```

Then invoke `/launchcut` in any project workspace.

---

## Credits & Inspiration

`launchcut` stands on the shoulders of three remarkable open-source skills. None of their source code, scripts, fonts, or media files are redistributed in this repository — please install and credit them directly:

- **`/brag`** — Launch-video codebase inspection rubric, tone system, share-copy discipline, and CC0 audio workflow (from the Hyperframes / Brag skill ecosystem).
- **`/onetake`** by **Patrick** ([github.com/feitangyuan](https://github.com/feitangyuan)) — Deterministic `window.__seek(t)` HTML composition architecture, `lib/motion.js`, 180° shutter motion-blur renderer, and continuity/framing verification oracle *(licensed under PolyForm Noncommercial 1.0.0)*.
- **`/eyes`** by **Moritz Kremb** ([github.com/moritzkremb/claude-eyes](https://github.com/moritzkremb/claude-eyes)) — Local video indexing, shot/cut detection, editing DNA measurement, and burst frame inspection for AI agents.

---

## License

This repository (`SKILL.md` and `README.md`) is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](LICENSE) — attribution required, non-commercial use only, derivatives must remain under the same license. Upstream tools and skills retain their own respective licenses.
