# anti-ai-slop

A unified, modular anti-AI-slop skill suite (English) combining:

- [`miqdadbadjuber/anti-slop`](https://github.com/miqdadbadjuber/anti-slop) — Core filter rules (`R-01` to `R-40`), Craftsmanship Standard (`C-1` to `C-5`), Liveliness Toolkit, Delivery Gate, and domain modules for code comments, copywriting, accessibility/human factors, UI, mobile layout, and pixel-accurate reference reproduction.
- [`petergyang/no-ai-slop`](https://github.com/petergyang/no-ai-slop) — Sharp human editor workflow (Edit & Detect modes), voice preservation, minimum effective edit, portability test, and evaluation rubric (`eval.md`).
- [`jalaalrd/anti-ai-slop-writing`](https://github.com/jalaalrd/anti-ai-slop-writing) — Anti-AI-Slop Writing Directive v2 (sentence-length variation, anti-parataxis, punctuation discipline, social/email formatting rules, model-specific tells, and `banned-words.md`).

## Skill Split by Applicability

| Skill | Applicability | Includes |
|---|---|---|
| [`anti-ai-slop`](skills/anti-ai-slop/SKILL.md) | Core & Router | Rules `R-01`–`R-40`, Craftsmanship Standard `C-1`–`C-5`, Liveliness Toolkit, Two Usage Modes (`during` / `after`), Delivery Gate, and routing to domain skills. |
| [`anti-ai-slop-code`](skills/anti-ai-slop-code/SKILL.md) | **Code** | Code comment hygiene: strips decorative separators, obvious restatements, workflow narration, empty labels, vague TODOs, and over-explained comments while preserving logic and valuable context. |
| [`anti-ai-slop-writing`](skills/anti-ai-slop-writing/SKILL.md) | **Writing** | Editing, auditing (Detect), and drafting human-sounding prose, marketing copy, docs, emails, and social posts. Includes `references/banned-words.md` and `references/eval.md`. |
| [`anti-ai-slop-human`](skills/anti-ai-slop-human/SKILL.md) | **Human** | Accessibility & human factors: WCAG AA contrast (`contrast-check.py`, `contrast-mcp.py`), keyboard navigation, focus states, zoom/on-screen keyboard, and interaction affordances (`references/A11Y-PATTERNS.md`, `references/WCAG.md`). |
| [`anti-ai-slop-ux-ui`](skills/anti-ai-slop-ux-ui/SKILL.md) | **UX/UI** | Visual design, layout, app shells, states, motion, responsive/mobile reflow (breakpoints, grids, overflow, 44px tap targets, mobile nav), and web performance (`references/CORE-WEB-VITALS.md`, `references/WEB-BASELINE.md`). |
| [`anti-ai-slop-pixel`](skills/anti-ai-slop-pixel/SKILL.md) | **Pixel** | 1:1 reference website reproduction (`index.html` + `styles.css`) or measured `design.md` extraction from screenshots, screen recordings, or live links (`scripts/*.py`). |

## Installation

Copy the desired folders from `skills/` into your agent's skills directory (for example `.agents/skills/` in a workspace or `~/.gemini/config/skills/` globally).
