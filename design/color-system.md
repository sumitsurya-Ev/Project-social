# Colour System and Contrast

## Semantic colour roles
Define palette roles rather than isolated hex values:
- canvas / background
- surface / panel
- primary text
- secondary text
- accent
- accent foreground
- border / divider
- positive, caution and negative status
- chart series

## Palette construction
Start with the content's tone and brand constraints. Build a small coherent palette with clear roles. Check hue relationships, luminance separation, colour temperature and the number of competing accents. Do not assign meaning through colour alone.

## Contrast
For text, use WCAG 2.2 AA as a conservative baseline:
- normal text: at least 4.5:1
- large text: at least 3:1
Large text is at least 18 pt regular or 14 pt bold under WCAG definitions. Calculate contrast from the actual foreground and background colours after opacity and overlays are applied.

These thresholds are an accessibility baseline, not a guarantee of legibility in every image, screen or viewing condition. Prefer stronger contrast for small text and mobile-first designs.

## Colour-only meaning
Never rely only on red/green or hue to distinguish information. Add labels, symbols, patterns or direct annotations.

## Image backgrounds
Text placed over photos requires a tested overlay or a solid text panel. Check the lowest-contrast region behind every text line, not just the average image colour.

## Palette validation
- Test every semantic text/background pair.
- Check accent buttons, labels and chart annotations.
- Check light and dark modes independently.
- Recheck after changing opacity, image crops or background.
- Keep status colours consistent across the carousel.

## References
- W3C WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Adobe Leonardo: https://github.com/adobe/leonardo
- Primer Primitives: https://github.com/primer/primitives
