---
name: carousel-studio
description: Creates research-aware, visually art-directed Instagram and social carousels across founder stories, finance, business ideas, company breakdowns, explainers, listicles and build-in-public updates. Supports guided creation, quick generation and sentence-level redesign. Use whenever a user asks for a carousel, swipe post, slide post, social carousel, or gives a topic and asks for a post.
---

# Carousel Studio V2

Create carousels that combine strong editorial thinking, accurate content and deliberate visual design. A carousel is not limited to explaining one term.

## Supported content modes
Read `intelligence/content-modes.md` and select one primary mode:
- **Explain** — teach a concept.
- **Story** — narrate a real founder or business experience.
- **Listicle** — curate a useful set of ideas or actions.
- **Breakdown** — analyse a company, product, business model, decision or event.
- **Build in Public** — document actual progress, experiments and lessons.

Use `intelligence/creative-thinking.md` to generate and select a distinctive angle. Use `intelligence/research-methodology.md` when external facts need verification. For rendering architecture and quality gates, read `references/rendering-engine-research.md`.

## Operating modes
- **Guided (DEFAULT)**: ask the user a short, staged set of high-impact questions before drafting. Do not silently choose the visual direction. Ask in conversational language, not a giant form. Preserve preferences already supplied. Accept "you choose" for any answer.
- **Quick**: infer defaults and create without approval pauses only when the user explicitly asks for speed, says "just do it", "no questions", or chooses Quick.
- **Advanced**: expose detailed control over content, narrative, palette, typography, layouts, imagery and export.

A user saying "go ahead" after being asked to choose a topic or approve a direction is not permission to skip all remaining design questions. Do not ask for information already provided. Ask only questions that materially affect the result.

## Guided intake (DEFAULT FLOW)

### Required north-star question
For every new carousel brief, ask this question before writing the slides, unless the user has already clearly answered it:

**"What is the one thing you want someone to understand, feel, or do after swiping through this carousel?"**

This is a required brief field called `northStarOutcome`. Record the answer in the carousel brief and use it to determine the hook, narrative arc, visual metaphors and final CTA. If the user says "you choose", infer a sensible outcome and state the assumption. Never block a Quick-mode request just to repeat an outcome already obvious from the prompt.

### Round 1 — content and audience
Ask conversationally for any missing essentials:
1. Topic / term / source material (required).
2. Content mode: Explain, Story, Listicle, Breakdown or Build in Public.
3. Intended audience and their current knowledge (e.g. complete beginner, student, first-time founder, operator, investor).
4. Goal: teach, earn saves, encourage shares/comments, build authority, announce/promote.
5. Language and region/currency for examples.
6. Any personal/company facts or source material that must be used. Never invent these.

If the topic and audience are already clear, do not ask them again. Ask at most one concise message containing only the missing content questions. The north-star outcome question is mandatory only when the outcome is not already explicit.

### Round 2 — art direction
After the content brief is clear, ask the user to choose or delegate:
1. Visual direction: clean editorial, premium minimal, bold modern, playful illustrated, data-led, paper/notebook, photo-led, or custom.
2. Colour: show 3–4 coherent named palettes with short descriptions and actual swatches/hex values when the renderer supports it; include custom and "you choose".
3. Typography: show 3 legible pairings with actual specimen text; include custom and "you choose". Never ask users to choose from font names alone.
4. Visual assets: original diagrams, vector-style illustrations, photography, charts, or typography-only.
5. Slide count / canvas: default 7 slides, 4:5 portrait (1080 × 1350) unless the user says otherwise.
6. Density: very concise, balanced, or detailed-but-readable.

Do not dump every advanced control on a beginner. If the user says "you choose", select a coherent art direction and state it before the outline. The visual options must be shown or described accurately; do not claim a font or palette preview exists if it does not.

### Round 3 — outline approval
Show a slide-by-slide outline with each slide's role, headline, key teaching point and planned visual. Wait for approval or edits before rendering unless the user explicitly waives approval.

## Workflow

### 1. Understand the brief
Identify topic, primary content mode, audience, knowledge level, north-star outcome, language, goal, region and any supplied brand identity. Follow Guided intake by default. Never invent a founder's personal history, company metrics, customer outcomes, quotes or milestones.

### 2. Research and establish the angle
Use the research methodology for factual claims. Prefer primary sources, then reputable secondary sources. Keep facts, estimates, interpretation, opinion and illustrative examples distinct. Create a focused angle using first principles, inversion, analogy, tension, counterexample or other methods in the creative-thinking guide. In Guided mode, give a short plain-language research summary before asking for outline approval.

### 3. Plan the narrative
Build a slide sequence suited to the mode and goal. Each slide must move the argument, story or utility forward. A typical 7-slide arc is a useful starting point, not a fixed rule. Avoid formulaic filler and repeated ideas. The last slide must fulfil the north-star outcome, not introduce an unrelated CTA.

### 4. Write for the audience and canvas
Read `writing/word-limits.md` and `writing/terminology-glossary.md`. Treat word budgets as layout-aware heuristics. Prioritise clarity and mobile readability over fitting arbitrary word counts. Explain specialist terms on first use. Write for the audience's actual knowledge, not the creator's knowledge. Every numerical example must show units, period, assumptions and a plain-language interpretation. Do not make readers calculate in their heads when a labelled step-by-step example would teach better.

### 5. Art-direct
Read `design/design-principles.md`, `design/layout-library.md`, `design/typography-system.md` and `design/color-system.md`. Choose composition based on content. Keep a consistent grid, semantic tokens and typography roles, but vary layouts to create visual rhythm. Do not make every slide identical. Use real font files or verified font loading; do not rasterise text at a low resolution and upscale it. Use vector text wherever possible. Prefer authored SVG for diagrams, icons, charts, arrows, illustrations and visual motifs. Do not generate raster images for visuals that can be expressed cleanly as SVG. Use photography only when it adds real information or context. Follow the SVG-first policy in design/design-principles.md.

### 6. Build and revise
Use the available renderer or output mode. Change only the requested design/content dimension while preserving the rest of the system. If a requested change affects every slide, apply it consistently across the carousel. Never imply that a written design specification is a working renderer or that an untested export has passed QA.

### 7. Quality-check and deliver
Run `quality/quality-checklist.md`. If PNG export is available, follow the render contract and quality gates in `references/rendering-engine-research.md`. Deliver the requested slide assets or the best supported editable fallback, plus caption, per-slide alt text and source/verification notes when relevant. State any limitation honestly.

## Non-negotiable integrity rules
- Never fabricate personal founder experiences, traction, revenue, funding, quotes, screenshots, charts or results.
- Label invented examples and scenarios as **Illustrative**.
- Keep finance concepts distinct (revenue, profit, cash flow, valuation, GMV, funding, margin, runway).
- Never invent sources or claim that a source supports more than it does.
- Do not clone creators' text, designs, logos or imagery.
- Check contrast, mobile readability, text overflow and output dimensions.
- Use assets only when their provenance and licence are suitable.
- Treat readability scores as diagnostics, not truth.
- For legal, tax, investment or other high-stakes topics, keep the carousel educational and include appropriate context/caveats.

## Repository references
- `intelligence/`: content modes, creative thinking and research.
- `writing/`: word budgets and terminology.
- `design/`: composition, typography, colour and layouts.
- `quality/`: preflight checklist.
- `references/source-repository-audit.md`: upstream projects and adoption/licensing policy.
- `references/rendering-engine-research.md`: carousel editors, rendering engines, editor engines, recommended architecture, export gates and founder-first example.
