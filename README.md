# slides

Create a beautiful, animated HTML slide deck from a rough outline. One self-contained file that opens in any browser. No PowerPoint, no build step, no framework.

A Claude Code skill. Invoke it with `/slides`, or just ask for a presentation, pitch deck, talk, or board deck.

## Features

- 16 slide formats and 9 built-in themes, plus theming from any design.md
- Animations, charts, and a presenter mode
- PDF export
- .pptx import: turn an existing deck into an editable HTML one
- A self-running visual-QA loop that screenshots the deck and fixes layout issues

## Install

```bash
git clone https://github.com/kjmagnan1s/slides.git ~/.claude/skills/slides
```

Then ask Claude to "make a deck about X," or run `/slides`.

## What is inside

```
SKILL.md                            The workflow
references/slide-formats.md         The 16 formats
references/templates.md             Themes and scaffolds
references/animations.md            Motion patterns
references/design-md-ingestion.md   Theming from a design.md
scripts/render_slides.py            Render helper
scripts/pptx_to_outline.py          .pptx import
assets/deck-scaffold.html           The base deck scaffold
```

## Credit

Adapted from Peter Yang's `/slides` skill ([@petergyang](https://x.com/petergyang/status/2059801947503530365)), extended with 16 formats, a 9-theme plus design.md theming system, presenter mode, PDF export, .pptx import, and a self-running visual-QA loop.

## License

MIT for the extensions. See the credit above for the original lineage.
