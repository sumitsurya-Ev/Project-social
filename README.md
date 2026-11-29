# Carousel Studio

Give an AI model one term. It researches it, asks you a few design questions, and builds a consistent Instagram carousel you can restyle with a sentence.

## What you get
- A guided design menu: structure, depth, style, colours, fonts, images, size, extras
- Six styles: Monochrome, Profile post, Editorial photo, Paper, Mind-map, Custom
- 9 colour themes, 10 font pairings (with a visual sample page), custom hex codes and any Google font
- Live redesign: "make the background cream", "use a bolder font", "add my photo"
- Research-backed content with word limits, a consistency checklist, caption and alt text
- Works at any ability level: finished slides if the model can build them, a Canva or Figma script if it can't

## Repo layout
```
carousel-studio/
├── SKILL.md                      main instructions (the model reads this first)
├── README.md                     this file
├── references/
│   ├── content-rules.md          research, structures, depth levels, word limits
│   ├── design-options.md         every design knob, themes, fonts, images, sizes
│   ├── styles.md                 exact layout of each style
│   ├── consistency-checklist.md  quality check before any preview
│   └── output-modes.md           how to deliver, by model ability
└── assets/
    ├── slide-template.html       working template, design knobs as CSS variables
    └── font-samples.html         opens in a browser to preview every font pairing
```

## How to use it

### Claude (claude.ai)
Zip the `carousel-studio` folder and upload it in Settings, under Capabilities / Skills. Then type: `Make a carousel on "Moat"`.

### Claude Code
Copy the folder to `~/.claude/skills/carousel-studio/` (or `.claude/skills/` in a project). Then ask for a carousel.

### Any other model that can read links
Paste this, with your repo link:

```
Read SKILL.md in this repo: [REPO LINK]. Follow it exactly. Read the files in references/ and assets/ when SKILL.md tells you to. My term is: [TERM]
```

If the model cannot open the link, open the raw `SKILL.md` and paste it in, then upload or paste the other files when it asks for them.

### Models with no file access
Paste `SKILL.md`, then paste `references/content-rules.md`, `design-options.md` and `output-modes.md` into the chat. You will get the slide script (Mode C), which you can build in Canva or Figma.

## Tips
- Say "you choose" to any question to get a sensible default.
- To see fonts, open `assets/font-samples.html` in your browser, then tell the model the number.
- Change one thing at a time, and the model applies it to every slide.

## Notes
- Not copying: this skill takes inspiration from layout and mood only. Do not reuse other creators' text, logos or photos.
- Fonts load from Google Fonts, so previews need an internet connection.
- Tested only by the author's own preview build, not yet across many models. If a model skips a step, tell it: "Follow SKILL.md step by step."
