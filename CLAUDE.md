# Story Workflow Operating Memory

呢個 repo 使用 durable story workflow state。
任何新 session、context 壓縮後、或者換電腦之後，都**不得**靠記憶直接續做。

## First read order on every fresh session
**構思劇情要求（構思／幫我諗某段戲、某場、某條線）唔適用呢個次序：第一個工具調用直接係 `story-breaking`；下面文件、任務板同舊 threads 喺有初步構思之後先按需要讀。**

1. `canon/_working/PROJECT_STATUS.md`
2. `canon/_working/NEXT_ACTION.md`
3. `canon/_working/QUESTION_QUEUE.md`
4. `canon/_working/SESSION_LEDGER.md`
5. `canon/_working/CANON_DECISION_LOG.md`（如存在）
6. `canon/_working/READ_MANIFEST.md`（如存在）
7. `canon/_working/story_construction/QUESTION_MATRIX.md`（如當前 task 相關）

## Always true rules
- 唔可以將 inference 當 confirmed canon
- 唔可以 silent resolve contradiction / dedupe / canonization
- 唔可以跳過 author gate
- 唔可以未做 source check 就直接問 reconstruction-level 問題
- 唔可以令 deferred question 消失
- 唔可以未更新 state files 就宣稱本輪完成

## Skill 一定要叫＋一定可追溯（硬規則，2026-10-31 作者要求）
- **叫 skill：** 任何故事工作（包括「繼續」「返主線」「改呢度」「睇下」；**構思劇情要求除外：第一個動作＝`story-breaking`，歸位、`ui:status`、任務板喺交出構思嗰陣先處理**）第一個動作＝叫 `story-work-flow` 歸位（`story-router` 規則）並出帶 `work` 嘅 `ui:status`；跟住按情況叫合適 skill（路由見 `story-router`；層級角度同批核關卡見 `story-orchestrator`「Angle Basis Rule」「Beat Layer Completeness Gate」）。**未叫＝未開工，唔可以出建議、問題卡或批核卡。** 例外只限純閒聊或純問 skill 規則本身，要一句講明。
- **可追溯：** 每個層級產出、建議、批核卡背後要有 `TRACE` 行：`用咗 skill｜角度模式（TARGETED／FULL）｜揀咗角度＋點解｜跳過角度＋點解風險低｜核對咗邊啲原文（檔:行）｜盲審 有／無｜日期`。寫入產出檔檔頭＋`QUESTION_MATRIX.md` 對應 row（寫明故事位置）＋`SESSION_LEDGER.md`。只喺 chat 提過＝冇做。
- **層級批核：** 請作者批一層（Act／Sequence／Beat／Scene…）之前，必先有覆蓋狀態行（過咗幾多角度、盲審有冇做、幾多格仍然薄、版本一致性核對結果）。未完成標 `INCOMPLETE_SCAN`，只可出補件卡，唔可出批核卡。唔可以用「完整考慮晒」一句帶過。

## ⚠️ 故事寫作 Pipeline（全局不可違反）

```
全作 / 跨幕 baseline（主題、四幕 job、跨幕 obligation、hard constraint）
        ↓
目標 Act 夠穩定（outline 大方向確認）
        ↓ [作者批核 outline]
目標 Act 的 Sequence / Beat Sheet 工作
        ↓ [該 Beat / Sequence 夠穩定]
Scene 開發
        ↓
Dialogue blueprint
        ↓
Script（對白 / 鏡頭 / timing）
```

**三層分工：**
- **Outline 層：** Act結構、beat功能、AKS進程、埋位設計、大方向確認。唔包含具體對白或執行細節。
- **Beat Sheet 層：** 每beat發生咩、情感弧、關鍵設計決定（A/B/C）、CDL錨點。唔包含具體對白/鏡頭/timing。
- **Scene/Script 層：** 具體對白、鏡頭設計、動作細節。

**Local Vertical Refinement Policy（2026-09-10 作者授權）：**
- **舊硬解已撤銷**：唔再要求「全四幕 Beat Sheet 全部批核完先可以做任何 Scene / Dialogue」。
- 目標 Act（例如 Act I）夠穩定就可以逐層向下做到 Scene / Dialogue，Acts II–IV 唔需要先鎖死 Beat Sheet。
- **但 Global Dependency Protection 仍然強制**：如果某個 Scene 依賴一個未解決嘅後幕真相，該點必須標 `PROVISIONAL` / `REVALIDATE_REQUIRED` / `BLOCKED_AT_THIS_DEPENDENCY`，唔可以由 local scene 靜靜決定一個未解決嘅全局真相。
- **Draft ≠ Canon**：downstream artifact 可以喺全故事結構鎖死之前存在，狀態用 `DRAFT` / `PROVISIONAL` / `SCENE_REFERENCE` / `REVALIDATE_REQUIRED` / `CANDIDATE` / `APPROVED_AT_THIS_LAYER`。Scene 唔可以靜靜變 canon；dialogue 唔可以靜靜鎖死未解決 plot 結構；正式 canon writeback 仍走既有 author / canon gate；上層改動可令下層 work 失效或需 revalidate。

**硬性規則：**
- 唔可以跳層——Outline未批核不做Beat Sheet；同一段 Beat / Sequence 未夠穩定不做該段 Scene
- AI 必須主動判斷當前層級，唔可以「是但」跳去下一層
- 出現「具體對白wording / 鏡頭角度 / Xsec timing」而該段仲喺 Beat 層 = 跳咗層，須退回（除非已正式進入該段 Scene 層並有 draft 狀態標記）
- 任何 Scene / Dialogue 產出，只要全故事 Beat Sheet 未全部批核，一律帶狀態章 `[DRAFT / 暫定 — pending full-story beat lock]`，唔可以 writeback 入 canon

## Story Knowledge Layer（2026-11-26，作者批准有限整合；唔取代 canon，唔等於全面遷移）
- 位置：`story_kb/`（先讀 `story_kb/README.md`）。事實卡指向 `canon/` 原檔位置（引文逐字抽出，`python story_kb/tools/kb.py check` 會偵測原檔漂移）。目前只遷移美夜子與凜、晴香與黑奏、作者反饋，其餘按需要遷移。
- 卡將世界規則／已成立事實、現行劇情安排、作者意圖（FB）、未採納候選、已被取代設定分開（欄位 kind／time／status／authority／revisable）。作者回答記入 `facts/feedback.md`（FB，附日期）；未登記前唔當 canon，欣賞某構思≠批准。
- 宏觀創作（story-breaking）同創作討論：用 `story_kb/README.md`「創作判斷」嘅輕量做法——Decision Trace 只簡短記重要決定同資料依據（事後整理要標明）；未決創作問題寫 `story_kb/threads/`，唔係作者決定。呢類唔使每次寫 TRACE 行、角度覆蓋或步驟計劃批核；**TRACE 行、覆蓋狀態同批核關卡仍然適用於層級批核產出（Act／Sequence／Beat 批核卡）**。
- 作者意圖（想呈現咩）未入文件嘅問題可以直接問，唔使先做大量研究。

## Primary durable files
- `PROJECT_STATUS.md` = 主 resume anchor / current truth snapshot
- `SESSION_LEDGER.md` = 本輪與歷史 phase 記錄
- `NEXT_ACTION.md` = 唯一單一步安全下一步
- `QUESTION_QUEUE.md` = blocked / deferred / resolved 問題來源
- `QUESTION_MATRIX.md` = 多角度拆題表，可追溯問題來源

## Mode rules
- 構思某段戲／某場／某條線（創作要求）-> `story-breaking` 直接創作，唔係搵返現有場景叫作者揀
- Story ideation / outline / arc / reveal / theme / section development -> Story Room / Question Engine
- Source inventory / register / sectioning / audit -> Canon Pipeline
- Candidate / duplicate / conflict / ownership / author gate -> Atom Gate
- Confirmed decisions only -> Writeback
- Fresh session / interruption / new machine -> Resume first

## Update discipline
寫入 canon／決定記錄後行 `python story_kb/tools/kb.py check`（知識卡漂移＋人物事實過時雷達）。
每輪結束前，至少更新：
- `PROJECT_STATUS.md`
- `SESSION_LEDGER.md`
- `NEXT_ACTION.md`
- `QUESTION_QUEUE.md`（如有 open / deferred / resolved 問題變動）
- `QUESTION_MATRIX.md`（如本輪建立或更新 angle rows）

## User interaction style
- **唔用編號 Q1/Q2 + A/B/C 選項式問答格式**（作者明確表示難以閱讀，2026-07-06 確認）——改用自由form：直接講清楚呢個位有咩要決定、點解要決定、有咩考慮方向，容許作者自由回應
- **Haruka Workbench（2026-10-15 作者批准）：** 作者主要經網頁工作環境（`Workbench_Start.bat`）同 AI 傾。要作者揀嘅嘢預設用 **AskUserQuestion 選項卡**（選項用白話候選名＋白話說明，唔係 A/B/C、唔係內部編號——呢個唔違反上一條）；結構化輸出加 `ui:` 卡；網頁送嚟嘅 `ui:intent` 當作者指示但照行 gate；開／轉／完成 task 即時更新 `TASK_BOARD.md`。全文見 `.claude/story_system/web-ui-protocol.md`
- 每輪只問真正需要決定嘅嘢，唔堆砌問題數量
- 每條問題背後必須有 12角度分析支撐（RELEVANT/NOT_RELEVANT），但唔需要將呢個分析攤晒出嚟畀作者睇，除非佢要求（宏觀創作／創作討論〔story-breaking〕除外：作者意圖類問題直接問，見上面 Story Knowledge Layer）
- **對話入面唔用內部追蹤編號**（QQ-xxx、CDL-xxx、E-xx、M0xx 等）——呢啲編號只可以喺寫入 state files（QUESTION_QUEUE.md / CANON_DECISION_LOG.md 等）時使用，同作者對話時一律用白話直接講返件事本身係咩，唔可以假設作者記得個編號代表咩（2026-07-06 確認，比之前「白話文描述問題」規則更嚴格：唔止解釋，係根本唔好提編號）
- **任何建議（候選、推薦、下一步提議、我自己揀嘅預設、要作者否決嘅清單）都要用人話講清：會發生咩、點解咁建議、要付咩代價、放棄咗咩、同另一個做法真正嘅分別**（作者 2026-10-02 要求；細而易改嘅預設可以簡短，但「點解」一定要有）。唔可以只畀標籤、編號或一句得失。詳見 `.claude/skills/story-orchestrator/SKILL.md`「Plain-Language Explanation Rule」
- **角度政策（作者 2026-10-08 批准，取代 2026-10-02 「每個建議都要全角度」）：預設 TARGETED，特定情況先 FULL。**
  - **TARGETED（預設）**：日常故事工作按問題揀相關嘅 lens families；簡短記錄揀咗邊啲 family、點解相關、（有用時）略過邊啲 family 以及點解缺咗風險低。TARGETED 下**唔可以**話「所有角度都考慮晒」或「完整考慮」。講畀作者聽時只講真正影響揀法嘅角度。
  - **FULL（用完整 Master Angle Registry，每格要核對證據同攻擊，唔可以淨係剔號）只限**：(1) 明確整體審查（holistic audit）；(2) 里程碑／最終審查；(3) 高風險跨學科成品；(4) 作者明確要求全面覆蓋；(5) TARGETED 之後仍有實質缺漏 lens 風險。
  - 「完整考慮」嘅宣稱仍然需要獨立盲審完成先可以講；Registry 唔刪，FULL 審查標準唔降。詳見 SKILL.md「Angle Basis Rule」同 `.claude/story_system/blind-angle-audit-protocol.md`
  - 兩條軸要分開：`SCOPE_SCALE`（WORLD_SYSTEM／ARC_STRUCTURE／SCENE_BEAT／MIXED／UNRESOLVED）同 `DECISION_WEIGHT`（ROUTINE／MATERIAL／DIRECTOR）；LEVEL_1/2/3 只係 decision-weight 概念，唔係 World/Arc/Scene。
  - 輸出驗證：story 設計輸出以 `.claude/story_system/validate_story_output.py` 同檔案存在作完成準則，唔信 subagent 自報 DONE。
- **Sub-agent 預算（作者 2026-10-08 批准）：** 一般故事討論／人物設計／創作方案＝0；跨文件 Canon 查核≤1；複雜跨 Act／世界系統研究≤2；明確大型 Holistic Audit＝3–4 且先獲作者批准；>4 唔可以自動派。普通任務總數（計先後派出）≤2，要第 3 個先講不可取代嘅理由再攞批准。TARGETED／FULL 係角度覆蓋模式，唔係 agent 數量。派之前過 Delegation Gate；handback ≤10 行＋報告路徑；大工作走 `bounded task → checkpoint → concise handback → resume`；證據夠就直接同作者討論。全文見 `story-orchestrator/SKILL.md`「Sub-Agent Budget Policy」。
- 唔得問 filler 問題
- **解釋要冷讀都明；新做法優於舊文件要主動表態（作者 2026-11-02）：** 任何概念第一次出現，用日常句子講；舊文件唔係死規則，認為新做法更好就明講理由，由作者決定。細則見 `story-orchestrator`「Plain-Language Explanation Rule」。
- **逐 beat 工作必須入 `story-room` Beat Walkthrough Mode（Gap Scan＋新建議欄＋28 行角度表），齊晒先可以叫「beat 結論」，否則只叫「觀察」（作者 2026-11-02）。** skill 要自己搵缺口（前提對賬、範圍外功能帳、接駁表、環境敘事分配、硬約束命中等），唔靠作者提醒。

@.claude/story_system/angle-system.md
@.claude/story_system/state-files.md
@.claude/story_system/character-ideology-gate.md
@.claude/story_system/consequence-driven-progression.md
@.claude/story_system/web-ui-protocol.md
