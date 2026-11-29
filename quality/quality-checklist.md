# Carousel Quality Checklist

Run before every preview and final export. A checklist item is not a pass merely because the author intended it; inspect the rendered output.

## Content and audience
- [ ] One clear promise and one primary content mode.
- [ ] Audience knowledge level is explicit; explanations do not assume expertise the audience does not have.
- [ ] Each slide advances the narrative and adds a new piece of value.
- [ ] No invented user experiences, numbers, quotes or results.
- [ ] Factual claims have traceable sources.
- [ ] Estimates and illustrative examples are labelled.
- [ ] Terminology is accurate and explained on first use.
- [ ] Finance and business metrics are not conflated.
- [ ] Every worked example shows inputs, units, time period and assumptions.
- [ ] The reader is told what the result means in plain language; no unexplained arithmetic jumps.
- [ ] CTA resolves the promise and is not misleading.

## Writing
- [ ] Hook is specific and relevant to the intended audience.
- [ ] One primary idea per slide.
- [ ] Word budget suits the actual layout; do not force a fixed word count.
- [ ] No unexplained acronyms or avoidable jargon.
- [ ] Grammar, spelling, punctuation and numerals checked.
- [ ] Long or difficult ideas are split into steps rather than shrunk into tiny text.
- [ ] Readability score, if used, is treated as a warning signal—not a pass/fail truth.

## Typography and rendering
- [ ] Text remains crisp at native export size; text is rendered as vector/type where possible, not a low-resolution bitmap enlarged later.
- [ ] Fonts actually load and the chosen weights exist; no silent fallback or faux bold.
- [ ] Font supports all glyphs, punctuation and numerals used in the requested language.
- [ ] Display, heading, body, label and numeric roles are visually distinct.
- [ ] Body copy is comfortably readable on a phone at normal viewing distance.
- [ ] Longest headline and densest slide have been tested, not just the easiest slide.
- [ ] No awkward orphan words, cramped leading, clipped glyphs or line collisions.
- [ ] Type size is never reduced to rescue an overloaded slide; edit or redesign the content instead.

## Colour and contrast
- [ ] Palette has a deliberate mood and semantic roles, not a collection of unrelated bright colours.
- [ ] Foreground/background contrast is calculated for every text pairing after overlays and opacity.
- [ ] Normal text meets at least WCAG 2.2 AA 4.5:1; large text meets 3:1. Prefer higher contrast for small mobile text.
- [ ] Accent colours are used sparingly and consistently.
- [ ] Status and chart meanings do not rely on colour alone.
- [ ] Text over imagery has a tested overlay or solid backing panel.

## Layout and composition
- [ ] Correct canvas ratio and export dimensions.
- [ ] Consistent safe area, grid, alignment, spacing scale and footer placement.
- [ ] Layout variation supports the story; slides are not seven copies of one template.
- [ ] Each slide has one clear focal point.
- [ ] Whitespace is intentional; important content is neither cramped nor stranded in excessive empty space.
- [ ] Diagrams and charts explain a relationship that would be harder to understand in prose.
- [ ] Labels, legends, units, axes, periods and sources are legible and present where needed.
- [ ] No text overflow, clipping, unintended overlap or footer collisions.
- [ ] Images and diagrams are relevant, licensed and not misleading.

## Small-screen visual preflight
- [ ] Inspect every slide at full size and at a realistic phone-feed scale (approximately 25–33% of 1080 px width).
- [ ] At phone scale, the hook, key point, figures and labels can be read without zooming.
- [ ] Review the whole carousel as a sequence for rhythm, repetition and abrupt visual changes.
- [ ] Check the exported PNG/JPEG files—not only the source canvas or browser preview.
- [ ] Reopen the exported files and verify sharpness, colours, order and dimensions.

## Guided workflow
- [ ] Guided mode is the default unless the user explicitly chooses Quick or asks for no questions.
- [ ] User has been asked about audience, goal and visual direction when those details are not already known.
- [ ] User has seen meaningful visual choices (not just a list of font names or vague colour labels).
- [ ] Slide outline and planned visuals have been approved unless approval was explicitly waived.
- [ ] User choices are preserved consistently across all slides.

## Delivery
- [ ] Slides numbered correctly where numbering is used.
- [ ] Exported files open and are in the requested order.
- [ ] Caption and per-slide alt text are included when requested.
- [ ] Sources / verification note included where claims need support.
- [ ] User identity placeholders are clearly marked for replacement.
- [ ] Report exactly what was and was not tested; never claim a visual QA pass without inspecting the exports.

## SVG and asset checks
- [ ] Vector graphics are SVG/HTML where appropriate, not low-resolution raster substitutes.
- [ ] SVG has a viewBox and scales cleanly at target dimensions.
- [ ] SVG is sanitized: no script, event handlers, unsafe external links or embedded active content.
- [ ] Essential labels remain live text or accessible SVG text.
- [ ] Decorative SVGs are marked as decorative; meaningful graphics have suitable accessible descriptions.
- [ ] SVG strokes, fills and colours use the deck's design tokens.
- [ ] Raster photos are genuinely needed, high-resolution and sourced/licensed appropriately.
- [ ] Every SVG is inspected in the same Chromium renderer used for export.