# Source Repository Audit

This is a research map, not an endorsement of every dependency. We adapt general engineering principles and write our own rules and assets. Re-check repository activity, licence and dependency status before importing code or assets.

## Adopt as design references

| Project | Area | Decision | What to learn | Licence / handling |
|---|---|---|---|---|
| [Primer Primitives](https://github.com/primer/primitives) | Design tokens | Adopt principles | Semantic colour, typography and spacing tokens; base → functional → component layers | Repository states MIT. Preserve notices if copying code. |
| [Adobe Leonardo](https://github.com/adobe/leonardo) | Colour and contrast | Adopt principles; evaluate library if implementation needs it | Generate adaptive palettes from target contrast rather than picking colours then checking | Repository states Apache-2.0. Keep its code separate and comply with notices if used. |
| [Google Fonts](https://github.com/google/fonts) | Font catalogue | Reference only / selective use | Family metadata, categories, weights and per-family licences | Licence varies by family (OFL, UFL, Apache). Verify the exact family before bundling. |
| [Vale](https://github.com/errata-ai/vale) | Writing style lint | Reference / optional tool | Turn a house style into repeatable prose checks | Check current repo licence and version before integration. |
| [textstat](https://github.com/textstat/textstat) | Readability metrics | Optional implementation | Readability statistics as diagnostic signals | Repository states MIT. Do not use score as the only quality measure. |
| [Penpot](https://github.com/penpot/penpot) | Design system / export | Reference only | Open design workflows, tokens, components, SVG/CSS/HTML handoff | Repository states MPL-2.0; not a dependency by default. |
| [Excalidraw](https://github.com/excalidraw/excalidraw) | Diagramming | Reference / optional asset workflow | Hand-drawn diagrams, labelled arrows, open JSON and SVG/PNG export | Repository states MIT. Check embedded assets separately. |

## Standards and documentation

- [WCAG 2.2](https://www.w3.org/TR/WCAG22/): contrast and use-of-colour requirements.
- [W3C contrast understanding](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum): practical interpretation of contrast minimum.
- [Google Fonts metadata guide](https://github.com/googlefonts/googlefonts.github.io/blob/main/gf-guide/metadata.md): font category and licence metadata.

## Repositories from the initial brainstorm not yet approved
Small or less-established font-pairing and lateral-thinking projects should remain discovery leads until their source, maintenance, tests and licence are inspected. Do not add them as dependencies based only on a name or README claim.

## Adoption policy
1. Prefer documented concepts and standards over copying code.
2. Record exact upstream URL, version/commit, licence and reason for use.
3. Keep third-party code and assets clearly attributed.
4. Do not copy proprietary designs, creator content, logos or imagery.
5. If licence is absent or unclear, reference concepts only and do not copy code/assets.
6. Re-audit dependencies before a public release.
