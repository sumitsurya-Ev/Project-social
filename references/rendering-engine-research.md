# Rendering Engine Research and Adoption Plan

Updated: 2026-11-29

## Executive decision

Use Open Carrusel as the primary architectural reference, not as a wholesale code import. Preserve Carousel Studio's content intelligence and build a first-party HTML/CSS slide renderer with Puppeteer/Chromium as the authoritative export path.

Recommended initial stack:
- App/editor: Next.js + React + TypeScript.
- Content model: validated typed slide document; model-generated content is data, not executable scripts.
- Slide composition: HTML/CSS rendered inside a fixed-size isolated slide document.
- Preview/export parity: one shared slide-document wrapper and identical fonts/assets/styles for preview and export.
- PNG renderer: Puppeteer/Chromium, deterministic viewport, device scale factor 1, exact 1080×1350 CSS pixel canvas for default 4:5 output.
- Image processing/validation: Sharp for PNG metadata, exact dimensions and file integrity.
- Editor: chat-first preview and filmstrip; add drag/reorder and per-slide editing. Do not introduce a canvas editor in V1.
- Optional later: Konva/react-konva if users need object-level drag/resize/rotate editing. Keep Fabric.js as an alternative, not a simultaneous dependency.

Why: our priority is typography, precise layouts, CSS effects, editorial composition and export fidelity—not a generic drag-and-drop canvas.

## Repository comparison

Scores are this project's fit assessment based on inspected README/package/configuration files, not benchmark results or a full security audit.

| Rank | Repository | Best contribution | Decision |
|---:|---|---|---|
| 1 | [Hainrixz/open-carrusel](https://github.com/Hainrixz/open-carrusel) | Chat-first editor, HTML slides, brand config, templates, references, safe-zone overlay, slide history, Puppeteer + Sharp export | Primary architecture reference |
| 2 | [InnaPosokhova/carousel-generator](https://github.com/InnaPosokhova/carousel-generator) | Theme customization, inline editing, slide regeneration with deck context, image scrims, ZIP export, font/image readiness handling | Borrow UX and reliability patterns; inspect implementation before porting |
| 3 | [FranciscoMoretti/carousel-generator](https://github.com/FranciscoMoretti/carousel-generator) | React Hook Form + Zod validation, slide types, title balancing, editing and reorder patterns | Borrow interaction patterns selectively; update dependencies if code is reused |
| 4 | [kakil/instagram-carousel-api](https://github.com/kakil/instagram-carousel-api) | FastAPI service boundaries, image service abstraction, request validation, n8n integration | Optional automation adapter later; not the primary renderer |
| 5 | [tenfoldmarc/carousel-lite](https://github.com/tenfoldmarc/carousel-lite) | Minimal theme.json + slides.json + Puppeteer rendering workflow | Reference for simple batch mode; not enough as product foundation |
| 6 | [Schlomoh/insta_carousel_generator](https://github.com/Schlomoh/insta_carousel_generator) | Interactive prompts, preview/edit loop, Vite/React, tests | Legacy reference only; dependency snapshot is older (React 18, Vite 4, TypeScript 4.9) |
| Bonus QA reference | [yunttopia/html-carousel-renderer](https://github.com/yunttopia/html-carousel-renderer) | Playwright/Chromium renderer with 1080×1350 4:5 output, overflow/overlap/line-break/network checks, stop-on-failure, manifest and tests | Strongest reference for the renderer's preflight and fail-closed QA behavior; compare Playwright vs Puppeteer before selecting one browser automation package |
| Bonus workflow reference | [tenfoldmarc/carousel-suite-skill](https://github.com/tenfoldmarc/carousel-suite-skill) | Separates idea, copy, design and delivery into four skills; approves copy before rendering | Borrow staged workflow and reusable brand templates; README describes 1080×1440, so correct dimensions to 1080×1350 for 4:5 |

### Findings and caveats

#### 1. Open Carrusel — primary reference
Its README describes a local-first Next.js/React/TypeScript app, Claude CLI chat, full HTML/CSS slide documents, a shared wrapSlideHtml contract for iframe preview and Puppeteer export, brand settings, templates, reference images, safe zones, per-slide undo/versioning and ZIP delivery. Its package configuration lists Puppeteer and Sharp and declares MIT. The first setup downloads Chromium (README estimates about 300 MB). Manual mode supports static slide editing/export; AI chat depends on Claude CLI.

Inspected source detail: src/lib/slide-html.ts wraps slide HTML with fixed dimensions and font loading. This shared contract is an important pattern. The source file contains original copyright/SPDX comments; if code is copied, preserve required notices. Our preferred path is to independently implement the architecture, not copy the file.

Risk to address: external Google Font CDN loading is convenient for preview, but production export should use locally available or embedded licensed font files and wait for document.fonts.ready. Do not assume a screenshot is correct merely because the call returned.

#### 2. Inna Posokhova — strong design UX reference
The README describes Gemini slide generation, three customizable themes, 4:5/1:1/9:16 ratios, Unsplash and Cloudflare FLUX backgrounds, editable scrims, inline slide/caption editing, single-slide regeneration with deck context, and PNG/ZIP export through html-to-image. It documents same-origin image proxying, image embedding and fallbacks so remote assets do not randomly break exports. Its package currently declares Next.js 16, React 19 and html-to-image 1.11.13.

Adopt theme resolution, slide-scoped editing, deck-aware regeneration, readable image scrims, and explicit asset-loading/fallback states. Do not assume the README's preview/export parity claim has been independently benchmarked by us. Test export against our own visual fixtures. Keep API keys server-side and providers replaceable.

#### 3. FranciscoMoretti — useful form/editor patterns
The README documents AI generation, react-hook-form, Zod validation, intro/content/outro slide types, reorder/add/remove, settings/content import-export, font controls, persistence and title balancing. Its LICENSE is MIT. Its package manifest includes Next.js 14.0.4 and React 18.2.0 plus a broad dependency set. Useful editor reference, but a new implementation should use current compatible dependencies and validate build/lint before adopting source.

Adopt typed form validation, title balancing, explicit slide roles, import/export of structured content and slide reordering. Do not inherit old dependency versions.

#### 4. kakil/instagram-carousel-api — automation adapter
The README describes FastAPI, Pydantic request models, image-service implementations/factory, consistent styling, local/Docker execution and n8n workflows. It exposes a generate-carousel API and service layer. Useful if we later need Google Sheets → n8n → renderer → publishing. It is not a reason to split our initial local app into a separate Python service.

Adopt service boundaries, validation, explicit renderer interfaces and a future API contract. Verify the repository's current licence file before copying implementation code; this inspection confirmed the README's MIT badge/claim but did not retrieve a root LICENSE file.

#### 5. tenfoldmarc/carousel-lite — batch-rendering reference
The inspected package declares Puppeteer and a private package. Its build script uses theme.json + slides.json and screenshots 1080×1440 PNGs. Useful compact data-driven batch renderer, but 1080×1440 is not our selected 4:5 target (1080×1350). The repository's licence was not available in the inspected paths; do not copy its code unless licence is verified.

Adopt content/theme separation and sample theme preview. Set dimensions from one canonical output config.

#### 6. Schlomoh/insta_carousel_generator — legacy reference
The README describes Vite/React, OpenAI integration, prompts, previews, editing and export. The current package snapshot uses React 18.2, Vite 4.3, TypeScript 4.9, styled-components 5 and related older versions. GitHub's indexed README shows a tests directory and MIT claim. Treat it as an interaction/test reference, not a codebase to fork without a dependency and maintenance audit.

### Additional repository findings

The user named tenfoldmarc/carousel-lite. A separate current project by the same maintainer, tenfoldmarc/carousel-suite-skill, is a more developed staged workflow: it separates idea, copy, design and delivery, builds reusable brand templates, and asks for copy approval before rendering. Its README still states 1080×1440 as 4:5, which is mathematically incorrect; our canonical 4:5 target remains 1080×1350.

The strongest additional quality-control reference found during this audit is yunttopia/html-carousel-renderer. It uses Playwright/Chromium, outputs 1080×1350, refuses to write output when text overflows or boxes overlap, checks line breaking and blocked network requests, and writes a manifest with dimensions and hashes. Its README documents 23 tests. It explicitly warns that its layout checks do not assess contrast, spelling or meaning, so Carousel Studio must keep separate editorial and accessibility QA. This project's architecture should strongly influence our renderer preflight design.

## Rendering engines: decision

| Rank | Tool | Role | Strength | Limitation / decision |
|---:|---|---|---|---|
| 1 | [Puppeteer](https://github.com/puppeteer/puppeteer) | Authoritative renderer | Real Chromium CSS/layout/font rendering; deterministic screenshot control | Larger install, browser lifecycle and OS dependencies. Accept the cost for fidelity. |
| 2 | [html-to-image](https://github.com/bubkoo/html-to-image) | Optional quick browser preview/download | Client-side DOM-to-image, easy integration | Resource/CORS/font/canvas edge cases and browser differences. Never the final quality authority. |
| 3 | [Satori](https://github.com/vercel/satori) | Optional constrained social-card renderer | React-like element tree to SVG; useful for fixed predictable layouts | Limited supported HTML/CSS and its own layout engine; not guaranteed to match browser rendering. Not for expressive HTML/CSS editorial slides. |

### Rendering contract
Every slide must be rendered from the same canonical slide document in preview and export:
1. Resolve a validated slide model, brand tokens, fonts and local assets.
2. Generate a fixed-size HTML document; no arbitrary model-authored JavaScript.
3. Render it in a sandboxed iframe for preview.
4. For export, load the exact same document in a pinned Puppeteer/Chromium environment.
5. Set viewport and device scale factor explicitly; use exact target dimensions.
6. Wait for network idle where appropriate, then wait for document.fonts.ready, image decode and a renderer-ready marker.
7. Check scrollWidth, scrollHeight, bounding boxes and safe-zone boundaries; fail or warn on overflow.
8. Capture PNGs and run Sharp validation for file readability and exact dimensions.
9. Package slide PNGs in numbered order and include a manifest with canvas dimensions, theme, font assets and source notes.

Do not upscale a small raster export to 1080×1350 and call it high quality. Render at target pixel dimensions directly. Prefer SVG/vector shapes and text in the browser document; use high-resolution source assets for photos.

## Editor engines

| Tool | Best role | Decision |
|---|---|---|
| [Konva](https://github.com/konvajs/konva) | Interactive canvas editor, selection, drag/resize/rotate, scene graph and serialization | Best optional editor engine if object-level manipulation becomes a real requirement. MIT. |
| [Fabric.js](https://github.com/fabricjs/fabric.js) | Object-based canvas editor with transforms, grouping, filters, SVG/JSON/PNG IO | Strong alternative; do not add alongside Konva in the first release. MIT. |
| [Polotno](https://polotno.com/) | Commercial design-editor SDK / hosted studio | Do not use as foundation: not an open-source drop-in replacement. Evaluate only if a paid SDK is acceptable; check current terms/pricing. |

Why no canvas editor yet: the user experience is chat → preview → refine → export. Adding a canvas engine now creates a second rendering model and threatens preview/export parity. First ship the high-fidelity HTML renderer. Add Konva only if users need direct manipulation of individual objects.

## Proposed architecture for Carousel Studio

Brief + required question → content intelligence → typed carousel document (JSON schema) → art direction + design tokens + layout selection → HTML/CSS slide compiler → shared preview/export document contract → sandboxed live preview and Puppeteer/Chromium screenshot → Sharp validation → PNGs + ZIP + manifest.

### Suggested modules
- app/ — dashboard, chat/editor, preview, filmstrip and export.
- core/content/ — modes, research, slide outline and content model.
- core/design/ — tokens, typography, palette and layout selection.
- renderer/document.ts — canonical HTML wrapper and dimensions.
- renderer/puppeteer.ts — browser lifecycle, waits, screenshots and errors.
- renderer/validate.ts — safe zone, overflow, dimensions and asset checks.
- renderer/sharp.ts — PNG verification and image processing.
- schemas/ — Zod schemas for brief, brand, carousel, slide and export request.
- storage/ — local project, brand, templates, references and history.
- tests/visual/ — fixture carousels, screenshots and regression comparisons.

### Puppeteer vs Playwright

Both drive a real Chromium browser, so neither is inherently sharper just because of its name. Screenshot quality comes from exact CSS-pixel dimensions, loaded fonts/assets, stable layout, no transforms/upscaling and validation. Keep Puppeteer as the first implementation choice because it matches the primary Open Carrusel reference and the user's initial direction. Before locking the dependency, build the same three fixture slides with Playwright and compare output determinism, install footprint, test ergonomics and CI behavior. Do not install both in production. The yunttopia renderer is a particularly useful source of fail-closed preflight patterns, not a dependency to copy wholesale.

## Quality gates — prevent broken or soft PNG exports
A successful file write is not a successful export. Every export must pass:
- exact width/height (default 1080×1350 for 4:5);
- PNG opens and decodes;
- no missing font or image;
- no text outside slide bounds;
- no content inside configured unsafe edge zones;
- no unintended overlap or clipping;
- critical type sizes meet the selected preset's minimum;
- contrast checks for text/background combinations;
- preview/export screenshot parity;
- slide order and filenames correct;
- visual regression snapshots reviewed after renderer changes.

Visual regression should use stable fixtures and allow small anti-aliasing differences. Pixel-diff is a signal for review, not a substitute for design review.

## Mandatory user question

Before drafting a new carousel, the assistant must ask:

> What is the one thing you want someone to understand, feel, or do after swiping through this carousel?

Treat the answer as the carousel's north-star outcome. Use it to select the hook, narrative arc, visual metaphors and final CTA. If the user has already stated the outcome clearly, do not ask again; confirm it briefly. The question is mandatory for new briefs where the outcome is unknown, but it should not block a user who says you decide—in that case infer a sensible outcome and disclose the assumption.

Other details may be inferred unless they materially change the output: audience, brand, language, slide count, preferred style and CTA.

## Founder-first carousel — improved version

Revised from the user's original seven-slide introduction. It keeps the honest learning-in-public positioning while making the promise more specific and useful.

Direction: Founder journal / editorial manifesto. 4:5 portrait, 1080×1350. Dark ink background, warm off-white type, one restrained amber accent. Strong typographic layouts, no generic startup stock photos. One visual motif: a thin progress line that develops across the slides.

| Slide | Role | Final copy |
|---:|---|---|
| 1 | Hook | **I'm not here to sell you the startup dream.** |
| 2 | Tension | **Because building a business is less glamorous than it looks.** Behind every launch are hard choices, uncertain numbers, failed experiments and problems nobody posts about. |
| 3 | Purpose | **I want to understand what actually makes businesses work.** Not just the big wins—the decisions, trade-offs and systems behind them. |
| 4 | Coverage | **So we're going deep on five things:** Startups. Founder finance. Business models. Ideas worth testing. Lessons from real companies. |
| 5 | Method | **No overnight-success stories. Just the work.** The experiments, mistakes, numbers, decisions and small steps that move a business forward. |
| 6 | Invitation | **If you're building something—or want to someday—** follow along. We'll question assumptions, break down businesses and learn by doing. |
| 7 | Signature / CTA | **Let's build with our eyes open.** Follow for honest founder lessons, practical business thinking and progress in public. |

### Caption

I'm interested in the part of entrepreneurship that doesn't fit into a highlight reel.

The decisions behind the product. The numbers behind the growth. The mistakes behind the lessons. The experiments that may or may not work.

This page is where I'll explore startups, founder finance, business models, ideas and the reality of building.

No pretending to have all the answers. Just curiosity, research and honest progress.

**What are you trying to build—or understand—right now?**

#Entrepreneurship #StartupJourney #FounderLessons #FounderFinance #BuildInPublic #BusinessThinking

### Art direction by slide
1. Oversized type with startup dream crossed/offset; minimal accent.
2. Two-column contrast: public highlight vs behind-the-scenes work.
3. Large statement with a simple systems/decision map.
4. Five editorial index labels; no icon clutter.
5. A vertical experiment log / progress line.
6. Open whitespace, invitation as a direct note.
7. Strong typographic sign-off and one CTA.

Accuracy note: this is a positioning statement, not a claim that the user has already founded a company, achieved milestones or run the described experiments. Keep first-person statements aspirational or present-tense only where the user confirms they are true.

## Licence and reuse policy
- Prefer independently implementing architectural patterns over copying source.
- Before copying any file, verify the repository's root LICENSE, notices, asset licences and dependency licences.
- Preserve copyright/SPDX headers and include third-party notices where required.
- Do not import fonts or images without checking their individual licence and redistribution terms.
- Keep third-party projects as optional adapters or references unless the user explicitly approves a dependency.
- Record repository URL, inspected commit, licence, adopted idea and local modifications when refreshing this audit.

## Source notes
Primary sources inspected: Open Carrusel README, CLAUDE.md, package.json, LICENSE and src/lib/slide-html.ts; Inna Posokhova README and package.json; FranciscoMoretti README, package.json and LICENSE; kakil README and image service module; tenfoldmarc package.json and build.js; Schlomoh README and package.json; Puppeteer screenshot documentation; Satori package metadata and README; html-to-image README and package metadata; Konva and Fabric.js READMEs; Polotno pricing page.

This is a repository/documentation review, not a full dependency security audit, benchmark or visual export test. Re-check upstream state before production integration.