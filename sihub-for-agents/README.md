# SiHub for Agents: case study page

Single file: `index.html`. No build step. Preview with
`python3 -m http.server` from the repo root, then open `/sihub-for-agents/`.

Styling comes from the shared portfolio system: `../styles/type.css` (Switzer)
and `../styles/casestudy-bone.css` (bone theme, hot red-orange accent). The
inline `<style>` block defines components only; the bone sheet is linked after
it and re-themes everything. Same layering as `recurring-payments-hub/`.

## Figures

Every slot is filled. Nothing on the page is a placeholder.

| Figure | Source |
|---|---|
| `assets/demo/*` | frames and the film from `_planning/claude-mcp-demo/` |
| `assets/constraints/constraint-map.jpg` | `_planning/casestudy-figures/figures.py` |
| `assets/whitelabel/approval-three-brands.jpg` | same |
| `assets/future/tier-2b-concept.jpg` | same |

The three diagrams are generated, not drawn by hand: run

```
python3 _planning/casestudy-figures/figures.py
```

and they rewrite themselves into `assets/`. They borrow the text metrics from
the demo's `ui.py` so wrapping is real, and they use the bone case-study
palette rather than the demo's dark one.

## Still to do

- OG image points at `assets/og/recurring-payments-hub.png` as a stand-in.
  Swap for a real `sihub-for-agents.png` at 1200×630.
- Not yet linked from `work/index.html`, and the contact block still says
  "All nine projects". Both need updating once the page is public.
- The OG image still points at `recurring-payments-hub.png`. A frame from the
  film would be a better card.

## Source

Written from `_planning/sihub-for-agents/00-concept.md` and
`01-open-questions.md`. Every regulatory claim on the page traces to a clause
cited in those docs. Check there before editing any of the numbers or
references in section 05.
