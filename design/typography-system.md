# Typography System

## Roles
Every carousel uses a controlled set of roles:
- Display: hook, slide title or key phrase.
- Heading: section titles and subheads.
- Body: explanations and bullets.
- Label: eyebrow, category, chart labels and metadata.
- Numeric: large metrics and financial figures.

## Pairing rules
- Prefer two font families maximum; one family with multiple weights is often enough.
- Pair by role contrast: expressive display + neutral body, or editorial serif + clean sans.
- Avoid pairing two highly expressive display faces.
- Check lowercase x-height, numeral clarity, punctuation, bold weight and language glyph coverage.
- Confirm all used weights and styles actually exist in the selected family.
- Do not rely on faux bold or faux italic when a real style is available.

## Type scale
Define a responsive scale in tokens for each output size. The display size must be tested with the longest expected headline. Body size must remain readable on a phone at normal viewing distance. The renderer should measure real text, line wraps and overflow.

## Line setting
- Use comfortable line height; tighter leading may suit a short display headline, not dense body copy.
- Keep line lengths moderate.
- Avoid isolated one-word final lines where a rewrite can improve the rhythm.
- Use tracking sparingly and never as a substitute for fitting copy.
- Align numerals and units consistently.

## Font sourcing and licensing
Use Google Fonts metadata as a discovery catalogue, not as blanket permission. Check the individual family directory and its actual OFL, UFL or Apache licence. Preserve required notices and attribution. Do not bundle font files until the family licence and redistribution conditions are checked.

## QA
Preview every font pairing using actual slide copy, at mobile scale, on light and dark backgrounds. Verify glyph support for the requested language before choosing a font.
