# Asset Selection, Provenance and Licensing

## 1. Choose assets by job

An asset must do at least one of these jobs:

- Explain a process, relationship or mechanism.
- Provide evidence or context.
- Make an abstract subject concrete.
- Establish a human or physical setting.
- Support hierarchy or navigation.
- Reinforce a deliberate art direction.

Do not add an asset solely because the slide feels empty. Whitespace is a valid design element.

## 2. Preferred asset hierarchy

1. Live HTML typography and CSS layout.
2. Original SVG created from explicit shapes, labels and semantic data.
3. Original charts and diagrams generated from verified data.
4. Licensed SVG illustration or icon where it fits the same visual language.
5. High-resolution photography or scanned texture when genuine material detail matters.
6. 3D render when form, depth or lighting adds explanatory value.
7. AI-generated raster illustration only when the brief asks for it or the concept requires visual art that cannot be expressed effectively with vector shapes.

Do not convert live slide text into a low-resolution image. Do not upscale a small export.

## 3. Search and selection sequence

1. Describe the asset in terms of its visual job, style, angle, palette and required format.
2. Search the curated resource library and preferred open sources first.
3. Check source, author, licence, attribution, allowed modifications, embedding and redistribution rules.
4. Compare at least two suitable options if the asset is important to the design.
5. Prefer an editable SVG or original vector construction for diagrams and simple illustration.
6. Download only the selected asset; do not bulk-scrape libraries.
7. Save the exact source URL, title, creator, date checked and licence note with the project.
8. Inspect the downloaded file in the actual renderer.

## 4. Provenance record

Every non-original asset needs a record containing:

- Asset ID and local filename.
- Asset title and author/creator.
- Original source URL.
- Download date and last licence-check date.
- Licence name and link.
- Commercial use: yes / no / unclear.
- Attribution: not required / required / unclear, including exact wording.
- Modification permission.
- Embedding permission.
- Redistribution permission.
- AI/ML training restriction, if stated.
- Notes about model/property/trademark releases where relevant.

If a field is unknown, record unknown. Never silently assume permission.

## 5. Licence decision tree

- **CC0 / public domain:** generally the easiest for finished work and redistribution. Keep provenance anyway.
- **OFL fonts:** usable and redistributable under the OFL conditions; preserve licence and reserved-name rules where applicable.
- **MIT / ISC / Apache code or icon sets:** retain the required notices and distinguish the software licence from any trademark rights.
- **CC BY:** attribution is required; include a visible credit or appropriate source note.
- **CC BY-SA:** attribution and share-alike conditions apply to adaptations.
- **Custom platform licence:** read the actual terms. Free use in a finished design does not imply permission to repackage or redistribute raw files.
- **Personal-use-only / unclear:** do not use in commercial or public brand work until written permission or a suitable licence is confirmed.

This is an operational screening guide, not legal advice.

## 6. Special safeguards

- A font licence must cover the actual use: desktop artwork, embedded webfont, app embedding, client handoff and redistribution are not identical.
- Stock imagery may contain recognizable people, brands, artwork, private property or trademarks. Avoid implying endorsement and avoid sensitive/defamatory contexts.
- Asset marketplaces and aggregators are mixed-license collections. Open the original creator's item page.
- Do not assume a source image is public domain because it appears in search results.
- Do not use an asset in model training, fine-tuning, evaluation or dataset creation unless the actual licence explicitly permits that purpose.
- Do not scrape or compile a provider's assets into a replacement library or competing service.
- If the user provides a reference image, use it to understand mood and composition; do not reproduce copyrighted artwork one-for-one.

## 7. When original SVG is better

Author SVG for:
- arrows, dividers, labels, frames and geometric motifs;
- timelines, funnels, maps, simple charts and diagrams;
- custom symbols and visual metaphors;
- simple characters and line drawings that can be built from a few shapes;
- patterns such as grids, dots, contours and repeated geometry.

Use raster images for genuinely photographic or painterly information, complex texture scans and source material supplied by the user. SVG-first is a quality strategy, not a command to vectorize every photograph or every complex painting.
