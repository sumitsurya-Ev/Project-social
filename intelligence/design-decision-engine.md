# Design Decision Engine

The system must reason about design rather than randomly decorate a slide. It should produce a defensible art direction from the brief, content structure, audience and rendering constraints.

## 1. Resolve the brief before selecting visuals

Build a compact brief with:

- Subject and source material.
- Audience and audience knowledge.
- Desired reader outcome.
- Primary content mode: Explain, Story, Listicle, Breakdown or Build in Public.
- Emotional tone: e.g. calm, urgent, curious, skeptical, optimistic, reflective, playful or analytical.
- Existing brand rules and supplied references.
- Output format, dimensions, static/animated status and language.
- Content density and any non-negotiable constraints.

Reuse details already supplied. Do not ask the user to repeat known preferences. Ask only for information that changes the content or the visual result.

## 2. Understand the subject's visual logic

Before choosing an aesthetic, extract:

1. **Core proposition:** what should the reader understand?
2. **Relationship:** is this a sequence, comparison, hierarchy, mechanism, transformation, timeline, decision or emotional story?
3. **Concrete anchors:** which real objects, actions, numbers or scenes can make it understandable?
4. **Tension:** what is surprising, unresolved, counterintuitive or consequential?
5. **Evidence type:** source-backed fact, user-provided fact, estimate, interpretation, illustration or opinion.
6. **Visual metaphor:** what familiar object or system can show the mechanism without distorting it?

A metaphor is useful only when its mapping is accurate. State where the analogy stops being valid.

## 3. Generate multiple art directions

Generate at least five materially different candidates internally. Vary the design logic, not merely the colour:

- Editorial / typographic.
- Diagrammatic / data-led.
- Metaphor-led illustration.
- Photo-led / documentary.
- Tactile / print / hand-made.
- Minimal / geometric.
- Experimental / expressive.

For each candidate, specify composition, font roles, palette, surface, visual assets, image treatment and motion (if applicable). Do not show five vague names; show concrete specimens or concise descriptions when the user is choosing.

## 4. Score candidates

Score each candidate from 1–5:

| Criterion | Weight | Test |
|---|---:|---|
| Meaning fit | 25% | Does the style make this subject easier to understand? |
| Audience fit | 20% | Does it feel appropriate and understandable to this audience? |
| Hierarchy and readability | 20% | Will the main point read immediately at phone size? |
| Coherence | 15% | Do typography, palette, surface, imagery and layout belong together? |
| Originality | 10% | Is the result distinct without becoming a gimmick? |
| Feasibility | 10% | Can the chosen assets and effects render cleanly and legally? |

Reject any candidate that fails truthfulness, readability, contrast, asset licensing or export feasibility regardless of its total score. Select one primary direction and explain the decision briefly.

## 5. Lock a visual system before making slides

Create an art-direction specification with:

- Style family and one-sentence rationale.
- Canvas and safe area.
- Background type and texture intensity (0–3).
- Palette with semantic colour roles and tested contrast pairs.
- Display, heading, body, label and numeric type roles.
- Grid, margins, column logic, spacing and alignment.
- Spatial hierarchy: first/second/third read, focal point, visual zones, counterweight and intentional negative-space shape.
- Layout density target and planned rhythm across a multi-page artifact.
- Stroke, corner, shadow and border language.
- Illustration/photo/diagram rules.
- Repeating motif and page furniture (folio, section label, progress marker).
- Prohibited treatments that would break the look.

Treat user-provided constraints as hard constraints. Never add an unapproved colour, a new font family, a decoration or an element inside an explicitly reserved area.

## 6. Translate content into slide composition

Before choosing a named layout, follow `design/spatial-composition-system.md` to identify the content relationship, choose a grid, allocate space and locate the focal point. Choose layout by the relationship being explained:

| Content relationship | Preferred composition |
|---|---|
| One central statement | Hero typography with one anchor |
| Definition | Term + plain-language explanation + one example |
| Sequence or process | Numbered steps or directional flow |
| Comparison | Balanced panels with explicit criteria |
| Hierarchy | Pyramid, stack or nested levels with labels |
| Timeline | Chronological line with dates or phases |
| Mechanism | Inputs → process → outputs |
| Evidence | One chart or metric with units, period and source |
| Story | Scene, decision, consequence and reflection |
| List | Numbered items with one consistent information pattern |
| Question/reveal | Curiosity hook → clue → evidence → payoff |
| Synthesis | One strong takeaway and useful next action |

Do not force a diagram when a sentence is simpler. Do not force a chart for tiny or incomparable datasets.

After selecting each slide's layout, run the content-aware layout sequence in `design/spatial-composition-system.md`: measure text with the actual typeface, plan macro zones, place the visual anchor, apply relational spacing, then inspect the shape of both filled and empty space. Compare at least two materially different wireframes when the direction is open-ended.

## 7. Build a rhythm map

For the deck, define a composition sequence before rendering. Vary layout, scale, image position and density while retaining the same grid, typography roles, palette and motifs.

- Use a spacious slide to reset the eye after a dense slide.
- Alternate large and small visual moments.
- Do not repeat the same composition more than twice consecutively without a content reason.
- Each slide must introduce, develop, prove, qualify or resolve something.
- Avoid repeating the same illustration or background just to create consistency.

## 8. Apply controlled novelty

A slide may include one dominant visual idea and up to two supporting devices. Examples: oversized type + a hand-drawn arrow; a chart + one annotation; a cut-paper object + a small caption.

Do not stack unrelated trends such as glassmorphism, grain, neon glow, doodles, 3D chrome, gradients and brutalist type merely because each looks fashionable. Novelty must serve the subject.

## 9. Revise with dependency awareness

A requested change must update every dependent element:

- Font change → remeasure wraps, headings, line lengths, fallback and weights.
- Palette change → recompute contrast and update all semantic roles.
- Background/texture change → recheck text contrast and focal hierarchy.
- Canvas change → recompute layout, margins, image crop and font scale.
- Asset replacement → recheck licence, crop, resolution and alignment.
- Content edit → reflow text and re-evaluate the slide's layout.
- Motion change → recheck duration, transition overlap, reduced motion and final still frame.

Do not simply swap a colour or font while leaving the old layout measurements in place.

## 10. Final design decision record

Before rendering, save:

- Brief version.
- Chosen direction and score.
- Palette and font IDs.
- Per-slide layout and asset plan.
- Asset source/licence records.
- Known limitations and unverified assumptions.

This makes the design reproducible and allows a user to change one dimension without destabilising the whole deck.
