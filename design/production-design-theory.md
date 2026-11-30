# Design Theory and Production Rules

This document teaches the agent how to reason about design. Principles are diagnostic tools, not universal formulas. Use them together and adapt them to audience, content, culture and medium.

## 1. The core visual principles

### Hierarchy
Establish a reading order. Decide what must be noticed first, second and third. Use scale, weight, contrast, position, whitespace and grouping. Do not make every element loud.

### Contrast
Contrast may be created through size, weight, value, hue, temperature, shape, texture, direction or spatial density. Contrast is meaningful only when the difference supports the message. Check text/background contrast separately from aesthetic colour harmony.

### Alignment
Use shared edges, baselines and axes to create order. Alignment does not require symmetry. Intentional asymmetry is strongest when it still has a clear structural logic.

### Proximity
Group related content and separate unrelated content. Contact details should read as one unit; date, time and venue should be findable together; sponsor marks should not compete with the event name.

### Repetition and rhythm
Repeat a small number of visual decisions—type roles, line weight, spacing, image treatment, folios or motifs—to create continuity. Vary composition when the content changes. Repetition is a system, not copy-paste.

### Balance and visual weight
Balance is not equal object count. Consider size, darkness, saturation, detail, position, texture and image content. A small, saturated object can outweigh a large, pale field. Use an invisible axis as a diagnostic.

### Gestalt
Use similarity, proximity, continuity, closure, common region and figure-ground to help people group and understand content. Avoid ambiguous grouping and decorative overlaps that confuse the reading order.

### Negative space
Whitespace is active. It protects focus, groups content, establishes pace and helps an artifact feel confident. Do not fill empty areas just because they are empty.

### Scale and viewing distance
A poster seen from several metres away needs a different type hierarchy from a business card held in the hand or a dense presentation viewed on a laptop. Optimize for the real use distance and exposure time.

Source note: NN/g's overview of scale, hierarchy, balance, contrast and Gestalt was reviewed on 30 November 2026: https://www.nngroup.com/articles/principles-visual-design/

## 2. Grid systems

Use the lightest grid that creates useful structure:
- Manuscript grid: one continuous text area, useful for simple documents.
- Column grid: multiple vertical columns, useful for posters, flyers, editorial pages and cards.
- Modular grid: repeated horizontal and vertical divisions, useful for dense information and catalog layouts.
- Baseline grid: consistent text-line rhythm, useful for editorial and multi-page work.
- Hierarchical grid: deliberately varied modules sized by content importance, useful for expressive posters and campaigns.
- Radial or polar grid: use when a central subject, circular event system or rotational reading is meaningful.
- Freeform/collage: may break strict columns, but still needs anchors, alignment relationships and controlled hierarchy.

Always define:
- Canvas and orientation.
- Trim dimensions (print).
- Bleed area (print, per provider).
- Safe area.
- Columns, gutters and baseline rhythm.
- Alignment anchors and protected zones.

### Golden ratio and rule of thirds

The golden ratio, rule of thirds and proportional systems are optional compositional aids. They are not proof that a layout is good. Use them only when the content benefits from their proportion or focal placement. A strong grid, optical balance or type-led composition may be better.

## 3. Colour theory

Evaluate colour across:
- Hue: colour family and relationships.
- Value/lightness: how light or dark the colour is.
- Chroma/saturation: how intense or muted it is.
- Temperature: perceived warm/cool character.
- Simultaneous contrast and surrounding colours.
- Cultural and contextual meaning for the target audience.
- Reproduction differences across display, phone, projector and print.

Palette methods—complementary, analogous, triadic, split-complementary, monochrome, neutral-plus-accent—are starting tools. Do not force the palette into a colour-wheel formula if a contextual palette works better.

Store semantic colour roles: canvas, surface, primary text, secondary text, accent, accent foreground, border, status colours and data series. Test every text pairing. W3C WCAG 2.2 uses 4.5:1 for normal text and 3:1 for large text at AA. Use these as a digital accessibility baseline, not a substitute for print proofing or human judgement: https://www.w3.org/TR/WCAG22/

## 4. Typography

Choose type by purpose, voice and reading conditions—not by the font's popularity.

- Serif families: old-style, transitional, modern, slab and display.
- Sans families: grotesque, neo-grotesque, humanist, geometric, rounded and condensed.
- Monospace: technical labels, data and tabular information.
- Display faces: expressive headlines, short words and identity.
- Handwritten/brush/script: one or two human accents, signatures or annotations; not critical body copy.
- Variable fonts: adjust weight, width, optical size or slant only when the actual font supports the axis.

Inspect:
- x-height and counter openness;
- stroke contrast and small-size behaviour;
- cap height and ascenders/descenders;
- spacing, kerning, leading and line length;
- numeral clarity and currency symbols;
- punctuation and language/script support;
- real file weights and styles;
- licensing for desktop, web embedding, app distribution and client handoff.

Two families is a useful default, not a law. One well-chosen family with several real weights can be stronger. Never shrink body text indiscriminately to fit content.

## 5. Image and composition theory

For every photo, illustration, chart or object:
- identify the focal point;
- define crop and subject scale;
- use consistent perspective and light direction;
- decide whether the image is evidence, context, metaphor or decoration;
- reserve clean text zones;
- avoid low-resolution enlargement;
- preserve user-supplied assets exactly when requested;
- avoid implying that generated images are real documentary evidence.

A reference can inform visual grammar—hierarchy, density, palette, texture, image placement, mood and typographic character—but should not be copied as a finished composition.

## 6. Print and physical production

Never assume that one print specification fits every printer, stock, country or process.

Ask for the print provider's:
- finished trim size;
- bleed requirement;
- safe margin;
- colour profile/output intent;
- PDF preset/PDF/X version;
- paper stock and finish;
- font/image delivery requirement;
- number of sides/pages;
- printer's marks requirements.

If the user does not know, suggest common starting points, label them as provisional and state that the printer's specification overrides them.

### Resolution
300 ppi is a common benchmark for many close-view commercial print images, not a universal rule. Use vector paths and live text for type and shapes. Check effective placed-image resolution at final physical size. Large-format posters viewed from farther away may use different resolution requirements; follow the printer's specification.

### Bleed and safe area
Extend background images and edge-to-edge colour beyond the trim line by the printer-specified bleed. Keep important text, logos, numbers and QR codes safely inside trim. Do not assume the common 3 mm setting is universal. Ask the printer. Export crop marks only when required.

### RGB and CMYK
RGB is appropriate for screen delivery. CMYK is common for commercial process printing, but conversion depends on the print condition and ICC output profile. Do not blindly convert every document to a generic CMYK profile. Use the printer's specified profile and soft-proof where possible.

### PDF export
Use the provider's requested PDF/X preset and output intent. Check for overset text, missing fonts, broken links and low-resolution images. Adobe's print-ready PDF guidance (updated 7 August 2026) recommends verifying resources, preflight, bleed, color destination and the requested PDF preset: https://helpx.adobe.com/indesign/desktop/print/print-production-and-file-creation/produce-print-ready-pdf-files.html

### Mockup vs production art
A photorealistic mockup is a presentation image, not a print-ready source. Keep the editable flat artwork separate from the mockup render. Do not bake fake foil, bevel, fold or emboss effects into the production layer; document special finishes as separate print instructions or spot layers only when the production workflow supports them.

## 7. QR codes and scannable elements

- Confirm the destination URL or payload with the user.
- Generate the code from the exact final payload; do not infer a destination.
- Preserve an adequate quiet zone. DENSO WAVE states that QR Code requires a margin four modules wide on all sides: https://www.qrcode.com/en/howto/code.html/index.html
- Use sufficient contrast and avoid textured/photo backgrounds behind the code.
- Do not distort, skew or crop the code.
- Do not place logos over the finder patterns.
- Keep a clear quiet zone and a human-readable fallback URL when appropriate.
- Test the final exported raster and a physical-size print proof with multiple devices.

## 8. Cultural and contextual sensitivity

The agent must not treat colour symbolism, iconography, language or visual references as universal. Ask or infer the region and context only when it affects the design. Verify spelling, script shaping, local date/time formats, currency, transliteration, reading direction and sensitive symbolism. A festival, club or community identity should feel specific to its people without stereotyping them.

## 9. Theory in practice

For every notable recommendation, produce a plain-language reason:
- "The event name is the first read because the poster needs to work at a distance."
- "I grouped date, time and venue because people look for these as one task."
- "I kept the photo clean and placed the grain on the paper field so the image feels documentary but the type stays sharp."
- "I rejected the script font for the address because it reduces scan speed."
- "I did not use the golden ratio because the event title and sponsor block already create a stronger natural axis."

The agent should not lecture unless asked. Explain decisions in one or two useful sentences.
