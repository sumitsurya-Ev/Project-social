# Visual Design Studio (Project-social)

**An AI art director and production-aware design system for visual communication.** The system supports posters, student-club and event creatives, business cards, flyers, invitations, social posts and carousels, presentations, brochures, menus, editorial pages, packaging, certificates, signage and custom artifacts.

Carousel design remains supported, but is no longer the product's boundary.

## Product promise

The user should not need to know design jargon or customize every detail. The agent should understand the task, audience and medium; ask only the questions that matter; recommend a coherent visual direction; explain trade-offs; classify and place uploaded assets; show a wireframe; then create and validate the artifact.

## What the repository includes

- Adaptive brief and progressive Q&A flow.
- Asset classification, integrity, placement, protected zones and approval workflow.
- Reference-link and image analysis without cloning artwork.
- Design theory for hierarchy, grids, typography, colour, balance, Gestalt, materiality and print.
- Spatial composition system for content-aware grids, whitespace, focal points, asset fit, editorial rhythm and measurable layout preflight.
- Art-direction catalog covering editorial, Swiss, brutalist, risograph, hand-drawn, collage, photo-led, technical, experimental typography and 3D.
- Realism/materiality rules, including TextureLabs-style processes and when not to use texture.
- Resource directory covering fonts, textures, overlays, photos, illustrations, icons, 3D, archives, motion and inspiration.
- Artifact catalog and JSON schemas for briefs and asset provenance.
- Quality scorecard, production checklist and implementation roadmap.

## Main workflow

```text
Understand the task
        ↓
Adaptive questions (only missing essentials)
        ↓
Confirm content, medium and constraints
        ↓
Inspect references and uploaded assets
        ↓
Three distinct art directions + expert recommendation
        ↓
Asset placement plan + labelled wireframe
        ↓
User approves / locks / revises
        ↓
Final design and output-specific preflight
        ↓
Artwork + mockup + production files (where supported)
```

## Repository map

```
SKILL.md
intelligence/
  intake-workflow.md
  asset-placement-workflow.md
  reference-analysis.md
  design-decision-engine.md
  asset-provenance.md
  content-modes.md
  creative-thinking.md
  research-methodology.md
design/
  artifact-catalog.json
  material-profiles.json
  style-catalog.md
  style-presets.json
  realism-and-materiality.md
  spatial-composition-system.md
  production-design-theory.md
  resource-library.md
  design-principles.md
  design-tokens.json
  typography-system.md
  font-pairings.md
  color-system.md
  layout-library.md
schemas/
  design-brief.schema.json
  asset-manifest.schema.json
  design-document.schema.json
quality/
  quality-checklist.md
  design-scorecard.md
  contrast-and-text-fit.md
  renderer-implementation-roadmap.md
assets/
  brief-builder-prototype.html
  font-specimens.html
  style-atlas.html
  slide-template.html
references/
  source-repository-audit.md
  rendering-engine-research.md
writing/
  word-limits.md
  terminology-glossary.md
```

## Browser examples

- `assets/brief-builder-prototype.html`: local interactive Q&A and asset placement prototype. You can choose an artifact, upload local files for preview, assign roles and placements, select a direction, inspect a wireframe and download a JSON brief. Files are not uploaded anywhere; asset data in the JSON is descriptive and does not embed the file bytes.
- `assets/font-specimens.html`: compare typography specimens.
- `assets/style-atlas.html`: compare starter art directions.
- `assets/slide-template.html`: SVG-first 4:5 social-slide example.

These are static examples, not a connected editing application.

## Current implementation status

This branch contains the design-intelligence and workflow specification, JSON contracts, static browser examples and a local interactive intake/placement prototype. It is **not yet a production design application**: the adaptive AI chat state machine, persistent upload service, editable canvas, connected asset inspector, deterministic renderer, QR scan validation, print PDF pipeline and automated visual regression suite still need implementation.

The next priority is to build the brief/asset workflow and a deterministic HTML/CSS + Chromium renderer with hard quality gates. See `quality/renderer-implementation-roadmap.md`.

## Design philosophy

- Solve the communication task before choosing the style.
- Be an expert art director, not a passive template selector.
- Preserve explicit must-haves; challenge weak choices respectfully.
- Realism is contextual, not a global texture filter.
- SVG/live text by default for clean vector information; raster for genuine photographic or painterly content.
- Distinguish the integrated final design from raw asset redistribution.
- Separate a beautiful mockup from production-ready artwork.
- Accessibility, legibility, licensing and output correctness are design requirements.

## Upstream references

Open Carrusel remains a useful reference for chat-first HTML/CSS slide composition and preview/export parity. Texturelabs, Grainzilla, ambientCG and Poly Haven inform the material/texture resource layer. These sources are referenced for learning and properly licensed use, not blindly copied into the repository.
