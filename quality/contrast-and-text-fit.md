# Contrast and Text-Fit Preflight

## Contrast checks
For every text layer:
1. Resolve its final foreground and background colours, including alpha and overlays.
2. Calculate contrast ratio using relative luminance.
3. Check normal text against 4.5:1 and large text against 3:1 as the WCAG AA baseline.
4. For image backgrounds, sample the lowest-contrast area under the text, not an average.
5. Re-run checks after palette, opacity, crop or overlay changes.
6. Add labels, icons or patterns when colour encodes status or category.

## Text-fit checks
For every slide:
- Measure rendered text, not just character count.
- Confirm the longest heading fits its intended bounding box.
- Detect overflow, clipping, unintended overlap and orphaned single-word lines.
- Preserve the defined minimum type sizes.
- Keep text within the safe area.
- Check numerals, currency symbols, punctuation and non-English glyphs.
- Preview at realistic phone scale.

## Repair order
1. Rewrite for clarity.
2. Remove redundant words.
3. Split content across slides.
4. Select a better layout.
5. Adjust type within the approved scale.

Never silently clip text or shrink the entire carousel to accommodate one overlong paragraph.

## Tooling note
A future renderer should implement these as automated preflight checks. This document describes acceptance criteria; it does not claim that checks are already automated.
