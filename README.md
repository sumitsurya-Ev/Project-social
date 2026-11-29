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

The user should not have to know design terminology. Show or describe concrete options (including actual colour values and font specimens when supported), and always offer **Custom** and **You choose**.

## Quick start
Give the skill a topic. The default workflow will ask a few short questions before drafting.

```text
Create a 7-slide Instagram carousel about founder runway.
Audience: first-time founders.
Goal: saves and shares.
```

To skip questions explicitly:

```text
Create a 7-slide Instagram carousel about founder runway.
Use Quick mode. You choose the visual direction.
```

Other examples:
- "Turn my launch story into a founder-story carousel. Use only the facts I provide."
- "Create a breakdown of how a subscription business makes money."
- "Give me 7 business ideas for college students, with realistic constraints."
- "Make a founder finance carousel explaining burn rate versus runway."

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
  color-system.md
quality/
  quality-checklist.md
references/
  source-repository-audit.md
```

## Design philosophy
1. Content determines the composition.
2. Consistency comes from a shared grid and tokens—not identical slide layouts.
3. A strong hook must be specific and honest.
4. Word limits are layout-aware heuristics, not arbitrary laws.
5. Accessibility and phone readability are part of visual quality.
6. Visual novelty must never come at the cost of factual integrity.
7. Never shrink text to force too much copy onto a slide; rewrite or redesign it.

## Research and upstream inspiration
See [the source repository audit](references/source-repository-audit.md) for the projects studied, what we borrow conceptually, licence notes and adoption rules. We do not blindly import third-party code or assets.

Current reference projects include:
- [Primer Primitives](https://github.com/primer/primitives) for semantic design tokens.
- [Adobe Leonardo](https://github.com/adobe/leonardo) for adaptive palette and contrast thinking.
- [Google Fonts](https://github.com/google/fonts) for font discovery; individual font licences must be checked.
- [Vale](https://github.com/errata-ai/vale) for configurable prose linting.
- [textstat](https://github.com/textstat/textstat) for optional readability diagnostics.
- [Penpot](https://github.com/penpot/penpot) for open design-system and design-to-code workflows.
- [Excalidraw](https://github.com/excalidraw/excalidraw) for diagramming concepts and export patterns.

## Important implementation note
This repository currently contains the instruction and design-system layer. The repository map does not include a working slide renderer, font-loading pipeline, export engine or automated image-diff/contrast test harness. Those must be implemented and tested separately before claiming that the generated PNGs are production quality. A checklist can define the gate; it cannot replace a real rendered-export inspection.

## Contributing
Keep guidance modular. Add new content modes, layouts and typography presets as separate reference files. Record upstream sources and licences before importing code or assets. Run the quality checklist whenever the skill or design system changes.
