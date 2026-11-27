# Passionate Story V2

A 2D Godot beat-'em-up based on **《合格女婿》**. 陳以曦 thinks he is rescuing
林小雨. Her family sees each fight as a test of his worth. After he passes,
the player chooses what he does with their approval.

## Current State

The fifth story draft is approved. Godot setup is next. The first playable
milestone takes the player from the depot gate to 林以亮’s assessment stamp.

## Start Here

- [Project progress / 開發進度](docs/progress.md) — current state and where to resume.
- [Game brief](design/game-brief.md): the story idea and proposed first slice.
- [Development plan](docs/plan.md): the immediate handoff.
- [Read 《合格女婿》](design/narrative/story-draft.html)
- [Art guide](docs/art/README.md): specifications, ownership, and handoffs.
- [Asset manifest](docs/art/asset-manifest.json): shared asset status.
- [Repository guidelines](AGENTS.md): instructions for both assistants.
- [Cleanup record](docs/cleanup-v2.md): recovery and changes made.

## Responsibilities

Claude develops and validates the game in Godot using Claude Code Game Studios
(CCGS) in `minimal` mode. Codex produces and prepares artwork using selected art
skills and image generation. The user approves creative direction and scope.

Start Claude Code from this directory with `claude`, read the brief and plan,
then run `/setup-engine godot`. Do not run game build or test commands until a
project exists and those commands have been documented and verified.

## Tooling & Attribution

`.claude/` and `CCGS Skill Testing Framework/` contain the retained CCGS toolkit;
they are not game content. `.agents/skills/create-game-assets/` contains the
selected asset-production skill. Its own technical examples are not project
requirements. See [tooling provenance](docs/tooling.md).

The existing root [MIT license](LICENSE) preserves the CCGS upstream notice.
The selected art skill carries its Apache-2.0 license and NOTICE. These notices
do not establish licensing or publication rights for future game art; record
asset provenance in the manifest.
