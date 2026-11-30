# Carousel Studio V2

**Carousel Studio is an AI art director, editorial planner and visual-design system for high-quality social carousels.** It supports founder stories, founder updates, finance, business ideas, company breakdowns, explainers, listicles and build-in-public updates.

The design knowledge is intended to be broader than carousel templates: typography, colour, material surfaces, textures, illustration, photography, icons, motion, 3D and visual storytelling are treated as reusable disciplines. Instagram 4:5 is the current default output target, not the limit of the design system.

## What the specification covers

- Content modes, evidence handling, logical angle generation and narrative planning.
- Guided creative brief and art-direction selection.
- A style catalog spanning editorial, Swiss, brutalist, risograph, paper craft, hand-drawn, hand-painted, photo-led, technical, data-led, experimental typography and 3D.
- Semantic design tokens, typography roles, palette roles and layout patterns.
- A curated resource library for fonts, colour tools, textures, backgrounds, illustrations, icons, photos, animation, 3D and design references.
- SVG-first asset logic and asset licensing/provenance rules.
- A quality scorecard, preflight checklist and renderer implementation roadmap.

## Repository map

```
SKILL.md
intelligence/
  content-modes.md
  creative-thinking.md
  design-decision-engine.md
  research-methodology.md
  asset-provenance.md
writing/
  word-limits.md
  terminology-glossary.md
design/
  design-principles.md
  design-tokens.json
  style-presets.json
  style-catalog.md
  resource-library.md
  layout-library.md
  typography-system.md
  font-pairings.md
  color-system.md
quality/
  quality-checklist.md
  contrast-and-text-fit.md
  design-scorecard.md
  renderer-implementation-roadmap.md
assets/
  font-specimens.html
  style-atlas.html
  slide-template.html
references/
  source-repository-audit.md
  rendering-engine-research.md
```

## Browser previews

Open `assets/font-specimens.html` to compare real type specimens, `assets/style-atlas.html` to inspect the eight starter art directions, and `assets/slide-template.html` to study the SVG-first 4:5 slide structure. The specimen pages load Google Fonts and need an internet connection. They are static design previews and a starter template—not a live editor or production export engine.

## Rendering status — read this before using the repo

The current v2 branch is a **skill and design-system specification**, not a completed application. It does not yet include a working HTML slide renderer, a live editor/preview, the font specimen page, automated visual checks or PNG/ZIP export. The documents define the intended behaviour and acceptance criteria; they do not claim these features have already been implemented or tested.

The recommended next engineering step is a shared HTML/CSS slide document for preview and Chromium export, with validated data, real font loading, SVG sanitization, overflow/contrast checks and Sharp image validation. See [Rendering Engine Research](references/rendering-engine-research.md) and [Renderer Implementation Roadmap](quality/renderer-implementation-roadmap.md).

## How to use the skill

Give the assistant a topic, a story, a company, a business concept or source material. In Guided mode it should establish the reader outcome, audience and content mode, then show a small number of concrete art-direction choices before writing and rendering. The user can delegate individual choices by saying "you choose"; this should not silently erase preferences already supplied.

For a new carousel, the assistant should:
1. Understand the brief and the reader's desired outcome.
2. Research factual claims and separate fact, estimate, interpretation and opinion.
3. Generate and score distinct creative angles.
4. Select one coherent art direction using the design-decision engine.
5. Plan the narrative and slide composition.
6. Build with live typography, semantic tokens and SVG-first visual assets.
7. Run the quality gates and report honestly what was inspected and what was not.

## Design philosophy

1. Content determines the composition.
2. Design is a system: type, colour, surface, imagery, marks and layout must reinforce one another.
3. Consistency comes from tokens, grid and visual language—not identical slides.
4. Original SVG is preferred for diagrams, icons, charts, shapes and simple illustrations; raster is reserved for real photographic or painterly information.
5. A resource being free to download does not make every use or redistribution lawful. Check each asset's terms.
6. Mobile readability, factual integrity and accessible contrast are hard requirements.
7. Never shrink text, soften fonts or upscale a low-resolution export to conceal a layout problem.

## Upstream inspiration

Open Carrusel remains the primary architecture reference for a chat-first HTML/CSS slide workflow. Other repositories and tools are documented as references, not dependencies to copy wholesale. See the repository audits for trade-offs and licensing notes.
