# Carousel Studio V2

**An AI art director and editorial engine for high-quality social carousels.** Carousel Studio supports founder stories, founder updates, founder finance, business ideas, company breakdowns, explainers, listicles and build-in-public updates.

## What it does
- Selects the right content mode and narrative structure.
- Develops a strong angle using structured creative-thinking methods.
- Researches factual claims and distinguishes facts, estimates, interpretation and opinion.
- Writes for mobile-first 4:5 slides with layout-aware word budgets.
- Uses a reusable design system for typography, colour, spacing and layout.
- Varies slide compositions while keeping a coherent visual identity.
- Checks factual integrity, readability, contrast, overflow and export quality.
- Produces captions, per-slide alt text and source notes where relevant.

## Content modes
| Mode | Best for |
|---|---|
| Explain | Concepts, business and finance terminology |
| Story | Founder journeys and lessons from real experience |
| Listicle | Curated ideas, tools, mistakes and practical steps |
| Breakdown | Companies, products, business models and decisions |
| Build in Public | Experiments, progress, metrics and honest updates |

## Operating modes
- **Guided (default)** — ask about audience, goal and visual direction; offer real design choices; approve a short slide outline before rendering.
- **Quick** — infer sensible defaults only when the user explicitly asks for speed or no questions.
- **Advanced** — expose detailed creative and design controls.

### Required brief question
Before drafting a new carousel, ask:

> What is the one thing you want someone to understand, feel, or do after swiping through this carousel?

This is the required north-star outcome. It drives the hook, narrative, visual choices and final CTA. If the user already stated it, do not ask again; if they choose "you decide", infer and disclose the assumption.

The user should not have to know design terminology. Show or describe concrete options (including actual colour values and font specimens when supported), and always offer **Custom** and **You choose**.

## Quick start
Create a 7-slide Instagram carousel about founder runway.
Audience: first-time founders.
Goal: saves and shares.
North-star outcome: understand how runway changes founder decisions.

To skip questions explicitly, request Quick mode and state that the assistant should choose the creative direction.

## Repository map
```
SKILL.md
intelligence/
  content-modes.md
  creative-thinking.md
  research-methodology.md
writing/
  word-limits.md
  terminology-glossary.md
design/
  design-principles.md
  layout-library.md
  typography-system.md
  font-pairings.md
  color-system.md
  design-tokens.json
quality/
  quality-checklist.md
  contrast-and-text-fit.md
references/
  source-repository-audit.md
  rendering-engine-research.md
```

## Rendering strategy
See [Rendering Engine Research](references/rendering-engine-research.md) for the full repository comparison and architecture recommendation.

**Decision:** use Open Carrusel as the primary architectural reference; build a shared HTML/CSS preview/export contract; use Puppeteer/Chromium as the authoritative 1080×1350 PNG renderer; use Sharp to validate output. Treat html-to-image as an optional quick export, Satori as a constrained alternative, and Konva as a later optional editor engine. Do not add both Konva and Fabric.js to the first version. Do not use a commercial editor SDK as the foundation.

The current repository still contains the instruction and design-system layer, not a finished renderer. The research document specifies the implementation plan and quality gates; it does not claim that PNG rendering or visual regression tests have already been implemented.

## Research and upstream inspiration
See [Source Repository Audit](references/source-repository-audit.md) and [Rendering Engine Research](references/rendering-engine-research.md) for projects studied, what we borrow conceptually, licence notes and adoption rules. We do not blindly import third-party code or assets.

## Design philosophy
1. Content determines the composition.
2. Consistency comes from a shared grid and tokens—not identical slide layouts.
3. A strong hook must be specific and honest.
4. Word limits are layout-aware heuristics, not arbitrary laws.
5. Accessibility and phone readability are part of visual quality.
6. Visual novelty must never come at the cost of factual integrity.
7. Never shrink text to force too much copy onto a slide; rewrite or redesign it.
8. SVG-first visuals: use editable vector graphics for diagrams, icons, charts and illustrations; reserve raster imagery for photography or cases that genuinely need pixels.

## Contributing
Keep guidance modular. Add new content modes, layouts and typography presets as separate reference files. Record upstream sources and licences before importing code or assets. Run the quality checklist whenever the skill or design system changes.
