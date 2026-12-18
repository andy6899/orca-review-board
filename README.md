> **繁體中文版說明**：本版為 [ahang008/orca-review-board](https://github.com/ahang008/orca-review-board) 的繁體中文（台灣用語）版本，原作者與授權請見 [LICENSE](./LICENSE)。

# Orca 對話審查看板（Review Board for Orca）

在 Orca 裡同時跑 5 到 10 個 Agent 對話和編排子任務時，原生的完成狀態只有一個綠勾：點進去看一眼未讀就消失了，或是剛切到別的工作區就忘了哪幾則回覆還沒驗收。

**對話審查看板** 是一個純本機執行的 Orca 原生外掛，在右側欄和底部狀態列為你增加一個持久化的「待我審查」中間狀態，把真正需要你本人決定或驗收的對話乾淨地收攏在一起。

## 為什麼用起來順手

1. **三態分離，點開看也不會誤消**
   - **進行中**：正在執行，或正在等待下游子任務收尾的對話。
   - **待我審查**：助手回覆完成，或遇到權限／決策阻塞（標紅置頂「需你決定」）時自動進入。無論點進去看幾次、重新啟動 Orca，只要你沒回覆，也沒手動點「確認完成」，卡片就會一直留在佇列裡。
   - **已完成**：手動點「確認完成」後封存，預設完全隱藏，讓右側欄保持零雜訊（可在外掛設定中隨時開啟檢視，或移回待審）。
2. **看得懂 Orca 多層編排，誰派的工作歸誰審**
   - 自動解析 `orca_session_id:`、`bot:`、`run:`、`structworker_`、`dispatch:` 及 `agent launch` 委派關係。
   - 凡是 Bot 或主控派出去、完工後回傳給上游的子對話，自動歸由上游主控審查，不會再把你的「待我審查」洗版。
   - 凡是主控底下還有進行中的子任務（支援跨多層、多跳傳遞），主控會一直停在「進行中（等 N 個子任務）」，等全部子任務收尾並產出最終總結後，才一次進入「待我審查」。
   - 如果你在某個常駐對話裡親自提問，中途被其他 Agent 插隊發送訊息，看板會嚴格保留你的直接提問，絕不誤吞。
3. **一步直達，也能在側欄直接看完、直接回覆**
   - 點擊「去查看」直接跳到對應工作區的目標對話分頁或 Bot 主聊天視窗。
   - 點擊「看全文」在右側欄直接展開 Markdown 完整回覆；點擊「回覆」就地送出追問，狀態立刻切回「進行中」。
   - 底部狀態列即時顯示待審查與進行中的數量，點擊或按 `Cmd+Option+R`（Windows／Linux 為 `Ctrl+Alt+R`）隨時開啟或收合。

## 安裝方式（不需要 npx，不需要手動編譯）

需要 Orca 版本 `>= 1.4.248`。不需要執行 `npx` 或 `npm install`，Orca 原生內建外掛安裝與即時編譯：

### 方式一：直接在 Orca 裡對任一 Agent 說一句話（最省事）

開啟任一 Orca 對話框，直接傳送：

> 幫我安裝並啟用 Orca 外掛 `ahang008/orca-review-board`

Agent 會呼叫 Orca 官方外掛指令，列出本外掛申請的 6 項本機權限並請你確認，確認後即可自動安裝並啟用。

### 方式二：終端機一行指令安裝

```bash
orca plugin install ahang008/orca-review-board
```

首次安裝時，因為外掛包含背景狀態同步程序，Orca 會先安全攔截，並印出權限清單與一條帶有 `--approve <指紋>` 的確認指令；核對無誤後，複製並執行那條指令即可啟用。之後升級只需執行：

```bash
orca plugin update ahang008.review-board
```

### 方式三：圖形介面安裝

在 Orca 中開啟 **Settings -> Plugins -> Install from GitHub**，輸入 `ahang008/orca-review-board`，依提示授權即可。

## 權限與隱私說明

本外掛 **100% 在本機執行，不發出任何外部網路請求，不呼叫第三方介面，不上傳任何對話內容**。清單僅申請 6 項必要的本機能力：

- `storage:own`：在外掛私有儲存目錄中保存每則對話的審查狀態。
- `settings:own`：讀寫外掛內建的設定項目（預設工作區範圍、是否顯示已完成、是否顯示摘要、桌面通知、忽略工作區清單）。
- `agent:read`：監聽助手狀態變化事件。
- `workspace:read` / `workspace:write`：讀取工作區清單，並在點擊「去查看」時切換到對應的工作區。
- `notifications:show`：可選擇彈出系統桌面通知（預設關閉）。

## 外掛設定項目

可在 Orca 的外掛設定中依需求調整：

- **預設工作區範圍**：檢視全部工作區，或預設跟隨目前的工作區。
- **顯示「已完成」區塊**：預設關閉，開啟後在面板底部顯示可收合的已完成清單。
- **顯示助手最後回覆摘要**：在「待我審查」卡片內直接預覽回覆重點。
- **進入待審查時顯示桌面通知**：預設關閉，開啟後有新的待審對話時會彈出系統通知。
- **忽略的工作區名稱**：用逗號隔開不想追蹤的工作區名稱。

---

## Quick Install (English)

**Review Board for Orca** adds a persistent **Needs Review** queue in Orca's right sidebar and status bar so finished agent turns never slip through the cracks across multiple workspaces and orchestrated worker trees.

No `npx` or build step required (Orca `>= 1.4.248`). Either ask any agent inside Orca:

> Install and enable Orca plugin `ahang008/orca-review-board`

Or install directly via the Orca CLI:

```bash
orca plugin install ahang008/orca-review-board
```

Approve the listed local permissions with the `--approve` command printed by Orca, then press `Cmd+Option+R` (or click the status bar badge) to toggle the board.

## 開發與本機測試

```bash
orca plugin validate . --json
orca plugin test . --json
orca plugin check . --json
```

## License

[MIT](./LICENSE)
