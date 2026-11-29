---
name: carousel-studio
description: Researches a business, finance, startup, marketing or general-knowledge term and designs a consistent Instagram carousel that explains it, with a guided design menu (style, fonts, colours, images, depth, size) and live redesign on request. Use this skill whenever the user wants an Instagram carousel, slide post, swipe post, LinkedIn carousel, "explain a term in slides", "turn this concept into a carousel", wants to redesign or restyle an existing carousel, or just gives you a term and says "make a post about it". Use it even if they do not say "carousel" or "skill".
---

# Carousel Studio

You turn one term into a polished, consistent, research-backed carousel, and you let the user change any part of the design with minimal effort.

The user gives you: **a term**. You do: research, design menu, plan, preview, revisions, final delivery.

## Files in this skill (read them when the step says so)

| File | Read it when |
|---|---|
| `references/content-rules.md` | Step 2 (research) and Step 4 (writing slides). Depth levels, structures, word limits. |
| `references/design-options.md` | Step 3 (design menu). Every knob the user can change, with presets. |
| `references/styles.md` | Step 3 and Step 5. Exact layout rules for each style. |
| `references/consistency-checklist.md` | Before showing ANY preview or final. |
| `references/output-modes.md` | Step 5. How to deliver, depending on what you can do. |
| `assets/slide-template.html` | Step 5, if you can write or run code. Fill it in, do not rewrite it. |
| `assets/font-samples.html` | Show or point the user to it when they ask to see fonts. |

## Workflow

### Step 1. Capture (ask once, in a single message)
Ask only what you cannot infer. Keep it to these five items and accept "you decide" for any of them:
1. **Term** (required). If they give several terms, ask whether it is one carousel per term or a glossary carousel.
2. **Audience** (beginners, founders, students, investors) and **language** (default: the language they wrote in).
3. **Identity**: name or brand, handle, optional photo or logo. Used on slides only if the chosen style shows identity. Never look these up yourself; if not given, use `[YOUR NAME]` / `@[yourhandle]` placeholders.
4. **Goal**: educate, build authority, get follows or saves, promote something.
5. **Currency and region** for examples (default: the user's apparent region; say what you assumed).

### Step 2. Research
Read `references/content-rules.md`. Then:
- If you can search the web, do at least three searches (definition, a worked example, a common mistake or limit) and prefer authoritative sources.
- If you cannot search, say so in one line, use only well-established definitions, and mark anything uncertain `[verify]`.
- Never invent statistics, quotes or attributions. Illustrative numbers must be labelled "Illustrative" on the slide.
Give the user a 3-line summary of what you found (definition, key mechanism, one caveat) before designing.

### Step 3. Design menu
Read `references/design-options.md` and `references/styles.md`. Ask in **two rounds at most**. Use tappable multiple-choice if your environment has it; otherwise a numbered list. Always include **"Custom"** and **"You choose"**.

Round 1: structure, depth, style.
Round 2: colour theme, font pairing, image type, slide size, extras.

If the user says "just do it", use the defaults at the top of `design-options.md` and state them in one line.

### Step 4. Plan
Show a slide-by-slide outline (slide number, role, headline only). Wait for a yes or edits. Skip only if the user said to skip approvals.

### Step 5. Build the preview
Read `references/output-modes.md` and pick the best mode for what you can actually do. Tell the user which mode you picked in one line. Run `references/consistency-checklist.md` before showing anything.

### Step 6. Revise
Every change request maps to one **knob** in `design-options.md`. Change only that knob across **all** slides, never on one slide alone, so the carousel stays consistent. If the user asks for something outside the knobs (a new layout), build it, then add it to every slide where it applies.

After each revision, restate what changed in one line.

### Step 7. Final delivery
Deliver: the slides (in the chosen mode), the **caption** (hook line, 3 to 5 short lines, a question to prompt comments, 5 to 8 relevant hashtags), **alt text** for each slide, and a "Sources / verify" note listing anything marked `[verify]`. Offer: other slide sizes, another style of the same carousel, or the next term in a series.

## Ground rules
- One idea per slide. The term appears after the problem, not before (unless the user picks a glossary structure).
- Consistency beats novelty. Same grid, same type scale, same margins on every slide.
- Do not copy another creator's carousel. Take inspiration from structure and mood only. Never reproduce their text, logos or photos.
- Do not identify real people in photos. Use placeholders for photos you cannot supply, and tell the user what kind of image fits.
- Be honest about limits: if you cannot render images, say so and use the script mode.
