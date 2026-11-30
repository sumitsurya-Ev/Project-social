# Renderer Implementation Roadmap

## Current repository status

The current v2 branch is an instruction, design-system and research specification. It is **not yet a working carousel application**. It does not currently contain an app, an HTML slide template, a renderer, a preview, a font specimen page, automated visual checks or a PNG/ZIP export implementation.

The quality documents state intended acceptance criteria. They are not evidence that the checks already run.

## Implementation phases

### Phase 0 — Lock the contracts
- Define typed schemas for brief, brand, palette, typography, slide, asset provenance and export manifest.
- Make canvas size, safe area, minimum type sizes and semantic tokens single-source configuration.
- Resolve the operating-mode rules so Guided and Quick do not contradict one another.
- Add representative fixtures: editorial, dark, risograph, photo-led, data-led and hand-drawn.

**Acceptance:** schemas validate sample projects; invalid slide and asset records fail with readable errors.

### Phase 1 — Deterministic renderer
- Build one HTML/CSS slide document used for both preview and export.
- Use actual Chromium rendering at exact target pixel dimensions.
- Load local/verified font files and wait for document.fonts.ready, image decode and a renderer-ready flag.
- Keep model output as validated data; never execute model-authored JavaScript.
- Sanitize SVGs and prohibit scripts, event handlers and unsafe external references.

**Acceptance:** identical input produces repeatable slides; exact dimensions; no missing assets; preview/export parity is verified on fixtures.

### Phase 2 — Fail-closed preflight
- Measure all text using the browser's actual layout engine.
- Detect overflow, clipped content, unsafe margins, unintended overlaps and out-of-bounds SVGs.
- Calculate contrast for each semantic text/background pair.
- Check image resolution, broken asset URLs, font fallback and slide order.
- Fail export for hard errors rather than silently producing a broken deck.

**Acceptance:** intentionally broken fixtures fail with useful diagnostic messages; passing fixtures create valid PNGs and a manifest.

### Phase 3 — Useful editing workflow
- Guided content brief and visual preference rounds.
- Slide outline approval before rendering.
- Filmstrip, slide selection, regeneration with deck context and revision history.
- Global design controls for palette, typography, texture and visual style.
- Per-slide controls for composition, content and asset placement.
- Preserve user changes when regenerating a single slide.

**Acceptance:** changing one slide does not reset the deck; global changes propagate to dependent properties and trigger layout remeasurement.

### Phase 4 — Resource and provenance layer
- Resource registry for fonts, textures, illustrations, icons, photos, video, motion and 3D.
- Licence metadata and attribution handling.
- SVG sanitizer and image/font asset loader.
- Local cache with source references and version records.

**Acceptance:** every imported asset has a provenance record; an unlicensed or unknown asset cannot silently enter a commercial export.

### Phase 5 — Visual regression and release
- Golden fixture set and screenshot snapshots.
- Pixel-difference review with a controlled antialiasing threshold.
- Browser/font-version pinning in CI.
- Export manifest with dimensions, theme, slide order, source references and hashes.
- Test across supported fonts, languages and output formats.

**Acceptance:** CI catches layout regressions; output is inspected at native size and phone scale; release notes disclose what has and has not been tested.

## Required tests

- Long headline, long paragraph, dense finance example and large numerals.
- Missing font, slow font, missing photo, broken SVG and blocked remote asset.
- Light-on-dark, dark-on-light, overlay on photo and texture under body copy.
- Non-English glyphs, punctuation, currency symbols and mixed-script content.
- Minimum and maximum slide count, unusual aspect ratios and changed safe areas.
- User global redesign and single-slide regeneration.
- Static export and motion export, including final-frame readability when motion is requested.

## Stop conditions

Do not call the project production-ready while it is still only a skill/document set. Do not ship a renderer that silently clips, shrinks or rasterizes typography at low resolution. Do not add a canvas editor before preview/export parity is stable.
