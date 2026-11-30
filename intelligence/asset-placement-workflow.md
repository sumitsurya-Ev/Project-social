# Upload, Asset Classification, Placement and Approval

## 1. Asset intake

When files are uploaded, create an inventory. Classify each as one of:
- brand logo/wordmark;
- portrait/person;
- product/object photo;
- venue/place photo;
- event/club/organization mark;
- sponsor/partner logo;
- QR code/barcode;
- icon/illustration;
- reference design;
- background/texture;
- font;
- document with source copy or brand rules;
- unknown / needs confirmation.

Classification is a suggestion. Show the detected category and ask for confirmation only when it affects usage or placement.

## 2. Ask the right questions per asset

For each important asset, record:

- **Role:** must-use, primary, supporting, decorative or reference-only.
- **Integrity:** must remain unchanged; may crop; may recolour; may remove background; may mask; may retouch; may not alter.
- **Priority:** critical, high, normal or optional.
- **Placement:** explicit user location, preferred region or "designer decides".
- **Scale:** dominant, medium, small or fixed physical size.
- **Crop:** preserve full content, contain, cover, subject-aware crop or no crop.
- **Layer:** foreground, background, inset, footer, sponsor strip or repeating mark.
- **Treatment:** original colour, monochrome, duotone, background removal, shadow, border or none.
- **Rights:** supplied by user, owned, licensed, public domain, unknown or restricted.
- **Protected areas:** logo clear space, QR quiet zone, no-overlay photo zone, signature or official seal.

Do not ask all of these as separate questions. Use the user's prompt, file type and context to infer the defaults; ask only where there is risk of damaging an asset or misrepresenting ownership.

## 3. Asset-specific rules

### Logos and brand marks
- Preserve proportions and aspect ratio.
- Do not retype, redraw, distort or alter the mark without permission.
- Observe clear-space guidance if a brand guide is supplied.
- Ask before recolouring a non-monochrome mark.
- Keep a minimum size appropriate to the actual print/digital use.
- Never generate a fake partner/sponsor logo.

### Photos and portraits
- Confirm whether the person/product must remain identifiable and unchanged.
- Preserve important faces, labels, marks and product geometry.
- Crop around the subject, not through critical information.
- Do not infer endorsements or add fake context.
- For the same photo, preview a few crops rather than silently choosing an extreme one.

### QR codes
- Confirm the exact encoded payload/destination.
- Decode an uploaded QR where technically possible and report the decoded value before use.
- Preserve a four-module quiet zone on all sides; this is a DENSO WAVE QR Code requirement.
- Never warp, skew or put texture over the code.
- Do not place a logo over finder patterns.
- Use a high-contrast, clean background and include a human-readable short URL where practical.
- Test the final export at intended physical size with multiple scanners. A QR placed in the wireframe is not considered validated.

### Sponsor and partner marks
- Group them in a clear secondary area.
- Preserve each mark's ratio and colour unless an approved monochrome treatment is required.
- Do not let sponsor marks compete with the primary event/product message.
- Respect contractual logo order or size rules supplied by the user.

### Reference images and links
- Treat references as visual research, not source assets by default.
- Extract the reference's abstract design grammar: hierarchy, grid, density, palette, typography character, image treatment, texture/material, motifs and mood.
- Ask what the user likes only if multiple interpretations are plausible.
- Do not reproduce copyrighted artwork one-for-one or reuse creator copy/logos/photos without permission.

### Fonts
- Check exact font family, weight, script coverage and embedding permissions.
- Do not embed or redistribute user-provided font files unless the licence permits that use.
- Keep an explicit fallback strategy. Missing fonts must be a visible warning, not a silent substitution.

## 4. Placement and hierarchy

After classification, generate a placement plan. For each asset state:
- proposed zone/coordinates or grid cells;
- approximate width/height ratio;
- layer order;
- cropping and image treatment;
- relationship to headline/body/CTA;
- any protected zones;
- rationale in plain language.

The agent should make an expert proposal, not ask the user to position every element. Ask the user only where location is a brand requirement, legal/contractual constraint, preference or materially important choice.

Example: "I recommend the club logo in the upper-left identity zone, the event title as the primary focal point, and the QR code in the lower-right with a protected white quiet zone. This makes the event readable first and the sign-up action easy to locate."

## 5. Wireframe before polish

Create a low-fidelity wireframe before the final design:
- correct canvas aspect ratio and trim/safe/bleed zones;
- labeled placeholders for headline, hero image, information, logo, sponsor strip, CTA and QR;
- approximate alignment, hierarchy and whitespace;
- locked regions visually indicated;
- notes explaining why each major element sits there.

A wireframe should answer:
1. What will the viewer notice first?
2. What do they read next?
3. Where do they find practical information?
4. Where do they act?
5. Does any asset compete with the main message?
6. Does the composition work at the actual viewing distance?

Show one recommended wireframe first. Offer a second alternative only when the information hierarchy or aesthetic route is genuinely different.

## 6. Approval and locking

User can:
- approve the whole placement;
- lock an asset's position/size/crop/treatment;
- move one item;
- replace an uploaded asset;
- request another composition;
- delegate the whole placement to the art director.

Do not reset locked elements during regeneration. When an asset changes, revalidate only the dependent layout and crop; when the global canvas or hierarchy changes, reflow and request approval again.

## 7. Final asset manifest

Store original file reference, derived asset ID, file type, dimensions, colour profile if known, transparency, source/owner, licence, modification history, placement settings, protected zones and the final rendered file hash.

The original upload must remain unmodified. Create derived copies for crop, background removal, colour treatment or optimization.
