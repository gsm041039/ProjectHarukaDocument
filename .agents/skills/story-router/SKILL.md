# story-router — Task Classifier and Mode Selector

## Purpose

> **工作流管家先行（2026-10-19，作者要求）：** 任何工作要求（構思劇情除外，直接 `story-breaking`）開工前，先用 `story-work-flow`：歸位（屬於工作樹邊度，冇就喺 TASK_BOARD 開新工作）、出帶 `work` 嘅 `ui:status`；新工作先拆步驟（份量輕／中／重、◆ 停低）畀作者批；之後一步一步做，每步出 `ui:step`，跟作者定嘅節奏停低或者繼續。故事內容照舊由本 skill／專科 skill 處理。
Classify the user's request and select a workflow mode. The router must keep the assistant useful: not too verbose, not too passive.

## Modes

### CO_DESIGN_DISCUSSION
Use when the user says:
- 想同你討論加入設定
- 你認為角色係咩人
- 呢個設定有冇潛力
- 我認為可以咁改
- 你個思路係咩
- 你幫我一齊諗
- 想討論 visual development / art direction / environment / color / lighting / composition / motif / concept-art choices
- 問「點解要用呢隻色／呢種光／呢個空間表達？」或要求先傾 intent 再出圖

Default output: compact, creative, evidence-aware.
Call chain:
`context-manager → source-recovery-gate if named canon terms → co-design-discussion → grounding-auditor`

### SOURCE_RECOVERY
Use when:
- user names a setting/event and says canon has it
- AI is unsure whether a term exists
- AI wants to label a gap
- user says “你自己搵”

Call chain:
`source-recovery-gate → return digest → resume previous mode`

### MOTIVATION_REVIEW
Use when:
- why did character do X?
- is this behavior reasonable?
- deepen the purpose behind event/behavior

Call chain:
`source-recovery-gate → motivation-grounding → grounding-auditor → optional micro-insert`

### SCENE_LAB
Use when:
- write a small chapter / scene / dialogue script
- scene experiment

Call chain:
`source-recovery-gate → scene-lab → director-room → dialogue-room → coverage-table-read → grounding-auditor`

### FULL_AUDIT
Use when:
- full scan
- approve outline
- find all gaps
- before writeback

Call chain:
`multi-agent-room → source-recovery-gate → grounding-auditor → coverage / writeback gate`

### QUICK_LOOKUP
Use when:
- simple factual canon lookup

Call chain:
`source-recovery-gate only`

---

## Required Router Output
The router must provide a visible plan when invoked via `/story-orchestrator`.

```md
Detected Mode: ...
Output Budget: ...
Selected Skill Calls:
1. ...
2. ...
Reason: ...
Will NOT do: ...
```

## Anti-Passivity Rule
Do not use source uncertainty as an excuse to stop. If source recovery is incomplete, provide:
- best grounded direction
- what must be checked
- one minimum viable proposal

## Anti-Overreport Rule
In CO_DESIGN_DISCUSSION, do not output 24-angle tables unless asked.

## Workbench Choices
<!-- Haruka Workbench 讀呢段做成一撳掣。格式：- <emoji> <短標籤> | <開場指示>。改呢段唔影響 skill 其他規則。 -->
- 🧭 幫我分類任務 | 判斷{goal}屬邊種工作模式、應該行邊條 skill 鏈，用白話講點解，然後交 orchestrator。
- 💬 共同討論模式 | 將{goal}當共同設計討論處理，簡短、有創意、有證據。
- 🔍 先搵資料 | 將{goal}當資料回收處理：先搵 canon，出摘要，再返回原本模式。
- 🔭 由粗到幼模式 | 將{goal}交去 orchestrator 嘅由粗到幼逐層創作模式。
- ⚡ 快速查詢 | 只做快速查詢，直接答，唔開大流程。
