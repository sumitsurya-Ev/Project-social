# Visual Design Studio — Implementation Roadmap

## Current status

The feature branch is a design-system/skill specification plus browser examples. It is not yet a full application or production renderer. There is no persistent user project store, upload manager, adaptive intake state machine, layout editor, print preflight engine, QR validation service, or production export pipeline.

## Phase 0 — Contract and scope

- Use artifact-neutral concepts: brief, artifact, page/artboard, asset, placement, art direction, render, proof and export.
- Keep Instagram carousel as one artifact type, not the product's identity.
- Validate brief, asset manifest, design document, output specification and approval state with schemas.
- Maintain explicit distinction between must-keep constraints, user preferences, agent assumptions and agent recommendations.
- Create fixture projects for poster, student event, business card, carousel, deck, editorial page, menu and packaging label.

Acceptance: all fixture briefs validate; missing critical facts are identified; inferred defaults are marked.

## Phase 1 — Conversational intake and upload workflow

- Implement progressive Q&A using conditional questions and quick/guided/professional modes.
- Asset ingest: classify uploads, preserve originals, generate previews, identify dimensions/colour profile/transparency and create provenance records.
- Asset placement plan: hierarchy, size, crop, location, layer and protected zones.
- Show one labelled wireframe before detailed rendering.
- Lock user-approved assets and placements.

Acceptance: no repeated questions; user can delegate; uploaded assets can be assigned, placed, locked and replaced without losing unrelated choices.

## Phase 2 — Design decision engine

- Resolve audience, message, artifact and use environment.
- Generate three distinct creative directions, not palette-only variations.
- Score against relevance, hierarchy, audience fit, coherence, distinctiveness, authenticity and production feasibility.
- Enforce hard constraints before scoring.
- Explain recommendations in plain language.
- Add material/texture selection only after the visual concept is stable.

Acceptance: every recommended treatment has a reason; texture can legitimately be "none"; user can select or override with trade-off guidance.

## Phase 3 — Deterministic rendering and preview

- Build a typed design document and one HTML/CSS rendering contract for all preview/export.
- Use local/verified fonts and image assets; wait for document.fonts.ready and image decode.
- Use SVG/HTML for live typography, marks, shapes, diagrams and layout.
- Build a safe asset renderer for photo, logo, QR, illustration and texture layers.
- Add accurate crop, contain/cover, clipping, masks, placement and stacking.
- Keep editable flat artwork separate from photorealistic mockup output.

Acceptance: exact dimensions and repeatable output; same document in preview/export; no model-authored executable JavaScript.

## Phase 4 — Quality and print production

- Detect overflow, clipping, collisions, missing fonts, broken assets and unsafe margins.
- Calculate digital text contrast; inspect actual text over image/texture regions.
- Verify QR payload, four-module quiet zone and final output scan.
- Add print specs supplied by printer: trim, bleed, colour profile, PDF/X preset, stock and finish.
- Generate PDF and raster outputs; use provider-specified colour conversion/output intent.
- Mark mockup, screen preview and production-ready export as separate deliverables.

Acceptance: deliberate failure fixtures are rejected; print exports pass a technical preflight; QR code is tested.

## Phase 5 — Editing experience

- Project brief summary, asset rail, art-direction comparison and labelled wireframe.
- Artboard/canvas preview with safe area and bleed overlays.
- Per-asset placement inspector and lock controls.
- Global controls for palette, typography, material, texture intensity and image treatment.
- Per-page edits and deck-aware regeneration with history/undo.
- Quick revisions in natural language while preserving approved constraints.

Acceptance: changing one dimension updates dependent components without resetting locked elements or causing silent layout damage.

## Phase 6 — Resource/provenance and regression system

- Resource registry organised by effect/use rather than raw file type.
- License records with permission to use in end product, redistribute raw file, embed, modify and use for AI training kept separate.
- Do not bundle restricted source assets in the repo.
- Create screenshot fixtures for light, dark, textured, photo-led, editorial, poster, card and multi-page layouts.
- Pin browser/font versions in CI and compare visual snapshots with controlled antialiasing tolerance.

Acceptance: source/licence metadata is always attached to imported assets; visual regressions are caught; no output is labelled production-ready without required checks.

## Suggested technical stack

- UI: Next.js + React + TypeScript.
- State/data: Zod schemas and versioned JSON design documents.
- Preview/export: one HTML/CSS document rendered in Chromium; keep Puppeteer or Playwright as one chosen browser automation dependency, not both by default.
- SVG: generated/controlled vector primitives, sanitize imported SVG, reject scripts, event handlers and unsafe external references.
- Raster operations: Sharp for crop, resize, format conversion, pixel inspection and final raster validation.
- PDF: use a print pipeline that can preserve vector/text and assign the printer's specified output intent. Do not assume a browser-generated PDF alone guarantees CMYK/PDF-X compliance.
- QR: generate from exact confirmed payload; decode and scan-test final output.
- Visual regression: stable fixtures plus browser screenshots.
- Storage: original upload + derived copies, source metadata, hash and revision history.

## Priority order

P0: adaptive brief + asset/placement contract + deterministic renderer + fail-closed preflight.

P1: art-direction alternatives + wireframe approval + global/per-asset editing.

P2: texture/material resource integration + multi-artifact templates + mockup renderer.

P3: motion and interactive exports, additional print workflows, collaborative editing.

Do not start with a huge effect library or a canvas editor. A predictable design document, clear intake and reliable rendering have higher leverage.
