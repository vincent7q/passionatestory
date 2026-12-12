# 《合格女婿》 · Project progress / 開發進度

**2026-11-27 · Concept / 概念階段**

**The game.** 陳以曦 thinks he is rescuing 林小雨. Her family is grading him. After six tests and eight family bosses, he earns their approval and the player chooses what he does with it. The fifth draft is the story to build from. [Read the story / 閱讀故事](../design/narrative/story-draft.html)

**目前進度。** 故事第五稿已定。阿曦以為自己在救小雨，林家卻在替他打分。六關八位親屬頭目之後，玩家選擇他的去向。遊戲仍在概念階段，尚無可玩的 Godot 場景。

| When / 時間 | Where we stand / 進度 |
|---|---|
| Last done / 剛完成 | Vincent confirmed the fresh Godot build around 《合格女婿》. Codex removed the previous storyboard and updated the project entry points. 已確認以《合格女婿》從零重建，舊分鏡已移除。 |
| Now / 現況 | Godot 4.7.2 stable was verified in October. This checkout has no `project.godot`, playable scene, or tested game command. 十月已核對編輯器版本；專案及可玩場景尚待建立。 |
| Next / 下一步 | Claude runs `/setup-engine godot`, opens the new 2D project on Windows, and records the working command. Use GDScript, keyboard input actions, and a 640×360 base. Claude 建立專案、實際開啟並記錄啟動指令。 [Setup handoff / 設定交接](plan.md) |

**2026-12-09 · Local art tooling.** On this Windows machine, `C:\Blender\blender.exe` reports Blender 5.2.2 LTS. Codex verified that it can run Blender Python (`bpy`) in background mode.
OpenSCAD 2026.10.29 at `C:\OpenSCAD\openscad.com` exported a test cube to STL from the command line.

## First playable milestone / 第一個可玩目標

**From the depot gate to the first stamp.** Start with one placeholder fighter. 林以亮 lowers his shoulder and charges. Can you step out of his lane and hit back while he recovers? After the fight he mentions 阿曦’s repair work, then stamps「保護能力」. The stamp lets the player see what the family was measuring. [Depot scene / 物流站對決](../design/narrative/story-draft.html#stage-one)

**試玩時留意兩件事。** 看得出以亮何時出招、避開後何時可以反擊嗎？看到蓋章時，你明白阿曦為甚麼打這一仗，以及以亮為甚麼打嗎？

Test one fighter first. The complete depot milestone (Slice A) includes all three fighter variants, dialogue, the stamp, health, lives, anger, and retry. Vincent plays from entry to outcome and decides whether the fight is fun enough to develop further. Claude records a screenshot and the playtest result. [Scope and combat decisions / 操作與驗收](confirmed.md)

先用一個角色測試手感，再試齊三款角色。物流站切片完成時，Vincent 能親自從入場玩到蓋章、試過失敗重來，並判斷是否值得繼續做。

## Milestone handoff / 里程碑交接

| Step / 步驟 | Status and next evidence / 現況及下一項驗證 |
|---|---|
| 0–1 · Story / 故事 | Fifth draft approved. Codex still needs to apply Q-02 to game stage 4 and regenerate the reader. 三姊妹改為同場一打三，修正稱謂；這項修訂可與引擎設定並行。 |
| 2.1–2.4 · Godot setup / 引擎設定 | Editor identified. Claude creates and opens the project, records the version and launch command, and checks the display settings. 編輯器已確認，待建立專案並驗證顯示設定。 |
| 3.1–3.5 · Scope / 試作範圍 | Controls and build order agreed. At 3.3 Claude brings the brief up to date with the decision record, then Vincent reviews it before Claude creates the development tasks. 操作與次序已定，待更新簡報、確認及拆分工作。 |
| 4.1–4.5 · Depot fight / 物流站對決 | Awaiting setup. Build and play Slice A with placeholders. 尚待設定，先以佔位圖試玩。 |
| 5.1–5.5 · Production art / 正式美術 | Four pilot sheets and an action/background study were reported ready for Vincent’s review. The local SP preview is absent from this checkout. After the depot plays, request a small batch (5.3) and inspect it in Godot at game size. 四張試作及動作／背景研究待審；本機缺少預覽。物流站可玩後才申請首批正式素材並在引擎內驗收。 [Art handoff / 美術交接](art/README.md) |
| 6.1–6.3 · Finale prototype / 最終戰試作 | After Vincent reviews Slice A, test reinforcements every 10 seconds, the mother’s return at 60 seconds, and the three-attacker limit. 物流站檢討後，再測援軍時序、母親回場及同時進攻人數。 |
| 7.1–7.3 · Review / 檢討 | Play both encounters, review scope and raise CCGS rigor before expanding production. 試玩兩個切片後檢討範圍，再提升流程嚴謹度。 |
