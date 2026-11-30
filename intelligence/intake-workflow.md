# Adaptive Design Brief and Question Flow

## Product goal

A person should be able to request a poster, business card, flyer, invitation, carousel, presentation or other design without learning design jargon or filling in a long form. The agent acts as the art director: it asks only questions that materially affect the output, makes sensible defaults explicit and handles detailed design decisions itself.

The intake is **progressive and conditional**, not a fixed questionnaire.

## 1. Conversation state

Maintain a structured brief with these fields:

- `artifactType`
- `purpose`
- `audience`
- `message`
- `requiredContent`
- `medium` (digital, print or both)
- `dimensions`
- `regionAndLanguage`
- `brandRules`
- `tone`
- `references`
- `assets`
- `lockedConstraints`
- `productionSpecs`
- `outputFormats`
- `deadlineOrConstraints`
- `assumptions`
- `approvalState`

Do not ask for a field already established by the prompt, previous turns, uploaded assets or selected artifact preset. Track unknowns separately from inferred defaults.

## 2. Stage 0 — Understand the request

The first question should usually be:

**"What are we making, and what should it help you achieve?"**

When the user has already provided both, proceed. Offer common artifacts as examples, not as a long mandatory menu: poster, event/festival poster, student club creative, business card, flyer, invitation, social post/carousel, presentation, brochure, menu, label, resume or custom.

If the user says "make a poster for our college fest" the agent already knows enough to begin the first brief pass. It should not ask what a poster is or whether it is digital by default. Ask only the most consequential unknown: for example, event name/date/venue or whether print output is required.

## 3. Stage 1 — Purpose, audience and message

Resolve only the missing high-impact items:

1. What is the primary goal? Inform, attract attendance, sell, invite, explain, build trust, recruit, celebrate or announce?
2. Who needs to notice it? Students, customers, founders, families, professionals, local community, event attendees or another group?
3. What is the one thing they should notice, remember or do?
4. What tone is appropriate? Energetic, premium, playful, academic, rebellious, formal, intimate, technical, cultural, minimal or other?

The agent can infer likely answers from context, but should state important assumptions and offer a correction.

## 4. Stage 2 — Medium and deliverable

Ask whether the design is:
- digital;
- print;
- both print and digital;
- presentation/projected;
- motion/video;
- another physical application.

Then resolve dimensions and export only when needed.

Examples of useful defaults:
- Social post: platform-native dimensions, unless the user supplies a different target.
- Poster: ask for print/display dimensions or suggest a common size as provisional.
- Business card: suggest a regional standard only after confirming the country and printer.
- Presentation: 16:9 is a common default; confirm projection/screen constraints if material.
- Print: ask whether the printer has a specification sheet. If not, recommend confirming trim, bleed, profile and PDF preset before production export.

Do not ask print-specific questions for a digital-only graphic.

## 5. Stage 3 — Content and mandatory items

Ask the user to supply or confirm the exact:
- title/headline;
- date, time and venue;
- main body copy;
- contact details, price, registration details or URL;
- legal, sponsor or partner text;
- names, logos and signatures;
- call to action;
- optional short supporting copy.

If the user asks the agent to write copy, draft it and mark any facts requiring confirmation. Never invent event schedules, sponsor names, prices, venue addresses, contact details or claims.

## 6. Stage 4 — Brand and visual preference

Only ask this stage if the user has not delegated art direction or supplied usable references/brand rules.

Ask in plain language:
- Do you have a logo, brand colours, existing design or reference to follow?
- Should this feel more clean, bold, editorial, playful, handmade, premium, cultural, technical or photographic?
- Are there colours, fonts or styles that must be included or avoided?

The agent should recommend rather than ask the user to decide every typeface, grid, texture or colour. Show up to three distinct art directions with:
- a short description;
- palette swatches;
- type specimen;
- surface/material approach;
- image/illustration style;
- composition idea;
- why it suits the audience and task;
- trade-offs.

"Custom" and "you decide" remain available. A user may override recommendations, but the agent should explain any material trade-off respectfully.

## 7. Stage 5 — Upload assets

Invite uploads when the project benefits from them:
- logo and brand guide;
- product, person, venue or event photos;
- illustration or existing artwork;
- sponsor/partner logos;
- QR code or destination URL;
- signatures, seals, certificates or official marks;
- font files or brand kit, subject to licensing;
- reference images and screenshots;
- existing poster, card or flyer.

Do not make upload a prerequisite if the user has no files. The agent can create a design without assets or use properly licensed/original elements.

## 8. Stage 6 — Confirm constraints and assumptions

The brief summary should separate:
- **Must keep:** exact text, logo, photo, colour, placement, dimensions, reserved zones.
- **Can improve:** layout, typography, hierarchy, spacing, crop, decorative treatment, background and optional visuals.
- **Assumed:** values inferred by the agent, clearly labelled.
- **Needs confirmation:** any fact or production setting that could cause a failed design or print job.

The agent should ask for approval only on decisions that materially change intent, brand identity or production output. It can choose routine details itself.

## 9. Fast lanes

### One-message / quick lane
If the user says "just create it", infer low-risk defaults from the task. Ask at most one question if missing information would change the content materially. Do not block progress for preferences like exact grid or font if the agent can decide.

### Guided lane
Use progressive questions and show three art directions before final composition. Best for users with some opinions or a specific use case.

### Professional lane
Expose dimensions, print specs, grid, type, material process, asset placement and export settings for designers and production users.

### Revision lane
Do not restart the interview. Preserve the brief and ask what they want changed, then update only dependent decisions.

## 10. Example of a smooth student-club intake

User: "Make a poster for our robotics club recruitment."

Agent should first collect the club name and recruitment action if absent. It can then infer a student audience and suggest a strong technical/experimental direction. It should ask whether the poster is print, digital or both only when output dimensions/export would change. It should request the club logo, event/meeting details and QR destination if present.

It should not ask the student to choose a grid, exact font pairing, hex palette, paper texture or icon style. It should decide those, explain the direction, and show a wireframe. The student can then correct the few things that matter.

## 11. Output of intake

The intake stage ends with a compact brief object, a summary of assumptions and a list of missing hard facts. Do not produce a final render while required copy or exact assets are ambiguous. Do not keep asking questions once there is enough information to create a responsible first concept.
