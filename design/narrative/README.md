# Narrative — 《合格女婿》

Vincent approved the fifth draft of 《合格女婿》. Game stage 4 still needs the
single fight against all three sisters described in Q-02. [Confirmed decisions](../../docs/confirmed.md)

| File | Purpose |
|---|---|
| `story-draft.md` | Active story draft: six family tests and three endings (editable source) |
| `story-draft.html` | Reading copy generated from `story-draft.md`; regenerate after source edits |
| `story-discussion.md` | Open topics, positions and the user's decisions (T-01…T-09) |
| `story-review-claude.md` | Claude's review of the draft, with the user's inline answers (dated record) |

Regenerate the HTML reading copy from the repository root after editing the
Markdown (Python dependencies: `markdown-it-py` and `beautifulsoup4`):

```powershell
python tools/narrative/render_story.py
python tools/narrative/render_story.py --check
```

The renderer uses the existing HTML as the reader shell and replaces story
content from Markdown, retaining its navigation, styling and reading controls.
These are document commands; they do not build or test a game.
