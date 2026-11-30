# Visual Quality Scorecard

This scorecard supplements the checklist. It is a review instrument, not a claim that quality can be fully automated.

Score each dimension from 0 to 5 after inspecting the rendered slide at 100% and at realistic phone-feed scale.

| Dimension | Weight | A 5-point result looks like |
|---|---:|---|
| Message clarity | 20% | One primary idea is immediately clear and the slide advances the narrative. |
| Hierarchy and typography | 20% | Reading order is obvious; fonts are crisp, loaded, correctly weighted and readable on a phone. |
| Composition and spacing | 15% | Grid, alignment, margins, rhythm and negative space feel deliberate. |
| Colour and contrast | 15% | Semantic palette is coherent; all text pairings pass the chosen contrast target. |
| Visual relevance | 10% | Illustrations, charts, photos or metaphors explain or evidence the message rather than decorate it. |
| Style coherence | 10% | Type, background, texture, imagery and details belong to one art direction. |
| Craft and output quality | 10% | No blur, pixelation, broken SVG, awkward crop, clipping, overflow or export mismatch. |

Weighted score = sum of (dimension score ÷ 5 × dimension weight).

## Release thresholds

- **90–100:** excellent; eligible for final after editorial review.
- **80–89:** strong; fix the weakest visible issues before final.
- **70–79:** revision required.
- **Below 70:** redesign the direction or composition; do not polish a weak foundation.

## Hard failures (score cannot override these)

- Any factual error, fabricated metric, quote, source or user experience.
- Missing font or silent font fallback that changes layout.
- Text clipped, overlapping or outside the safe area.
- Text below the selected minimum size without explicit user approval.
- Contrast failure for essential text.
- Unlicensed, untraceable or misleading imagery.
- Wrong canvas dimensions, corrupt export or incorrect slide order.
- A slide that does not fulfil the deck's central promise.

## Diagnostic questions

### Typography
- Is the display font expressive without harming legibility?
- Does body text have enough x-height and open counters?
- Are line breaks intentional rather than accidental?
- Do numerals, punctuation, currency symbols and requested language glyphs work?
- Is there a visible difference between display, heading, body, label and numeric roles?

### Background and texture
- Is the surface doing a job, or merely making noise?
- Does texture disappear or become distracting at phone scale?
- Is any text sitting on top of a noisy area?
- Are gradients and overlays consistent across the deck?

### Visuals
- Does the illustration map correctly to the idea?
- Is perspective, stroke weight and detail level consistent?
- Does the crop have a focal point?
- Could one clear diagram replace several decorative objects?

### Deck-level craft
- Does each slide feel like part of the same work?
- Are composition and density varied intentionally?
- Does the first slide create a real question or promise?
- Does the ending resolve it?
- Is there a visual rhythm rather than seven near-identical pages?

## Review protocol

1. Inspect every exported slide, not just the best-looking slide.
2. View the full deck as a sequence.
3. Review at native 1080×1350 (or selected target size).
4. Review a phone-scale preview.
5. Compare preview and export.
6. Record each failed gate and its repair.
7. Do not claim that a visual review or automated test passed if it was not run.
