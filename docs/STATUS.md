# 專案進度

## 2026-12-07｜新增專案開發流程故事版

- 學員反應純文字的流程速查讀不進去，新增圖解優先的 [專案開發流程故事版](../notes/project-development-flow-story.html)。沿用 Day 4 故事頁的版型與佳穎、阿哲，用一項虛構的小變更（議價階段預設成交機率 75% 改 60%）走完六階段。十張依 Diagram Design 選型的內嵌 SVG：六階段 Steps、代理讀的檔案 Tree、成功標準對規格與測試的 Requirement traceability、四個角色九步交接的 Swimlane、分支九筆提交的 Git graph、四層檢查的 Layer stack、Deploy 的 Flowchart、IMPROVE 四步的 Loop、課程七天演進的 Timeline，以及套用五步的 Steps。七張表整理檔案讀寫、提交訊息、檢查層、審查發現、IMPROVE 步驟與課程演進，三個練習附可展開的答案。範例對照 `backend/schema.py` 與 `frontend/src/domain.ts` 各有一份階段表的現況，頁尾標明人物與變更為教學改編。舊頁保留為檢核表，加入圖解版入口與 `id="improve"`；Week 1 Day 4、Day 5 筆記的速查列與 Day 4 故事頁尾加入連結。
- 以腳本核對五頁共 342 個頁內與跨檔連結、id 不重複及十張 SVG 的 title 與 desc。用 Chrome 經本機靜態伺服器在 320、390、768、1280px 量測：頁面無橫向溢出，十張圖的每段文字都在所屬方框與 viewBox 內且互不重疊；320px 時最小字為 12.8px。逐張截圖目視十張圖與開場。鍵盤可開關展開區塊，舊頁的複製按鈕與新連結在 320px 可見。`UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描及全部 99 項測試，包含 40 項 Vitest、39 項 pytest 及 20 項 Playwright。

## 2026-12-07｜新增 Week 2 Day 4 三個頁內練習

- 依課程投影片和學員回饋，讓學員追一張 NT$1,100 發票在四份報表中的變化，對照代理審查的三項重要發現與本機完整檢查的八項測試失敗，再用條件流程圖練習決定誰能核准兩種 PR。以同一個收入連結功能比較五個採用層級，把團隊估計與職缺樣本放入展開區塊，並保留 checkpoint 選做入口。[Day 4 三個練習](../notes/week2day4-story.html#takeaways-title)
- 依課程紀錄核對五項並行工作、手機示範、損益表測試從兩處改為三處的修正提交及職缺統計口徑。Chrome 停用 JavaScript 後，在 320、390、768、1280px 離線驗證十張圖、五張表、三個練習入口、十個展開區塊及鍵盤操作。`UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描及全部 99 項測試。

## 2026-12-06｜補充 Week 2 Day 4 共用代理與工廠圖解

- 以佳穎的發票修正和阿哲的損益表 issue 串起三張課程投影片。新增本機與雲端審查架構圖、團隊責任圖和五項工作甘特圖，重畫五步泳道。兩張短表整理共用方式與 workflow 觸發事件，新增情境題讓學員判斷人開的 PR 與工廠草稿分別交給誰。[兩種共用代理](../notes/week2day4-story.html#shared-agents) · [工廠交接](../notes/week2day4-story.html#factory)
- 對照 checkpoint 的 workflow 和提交紀錄，核對甘特圖的 15 個時點。Chrome 停用 JavaScript 後，在 320、390、768、1280px 離線驗證九張圖、兩張表、連結與鍵盤操作。`UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描及全部 99 項測試。

## 2026-12-06｜補充 Week 2 Day 3 資料外洩風險圖

- 在故事的外部 issue 情境加入 Venn 圖，標出私有資料、不可信內容與對外傳送三者的交集。圖說交代這次診斷用測試檔與虛構設定，並接到既有權限圖與完整防護筆記。用 Chrome 在 320、390、768、1280px 離線複驗十一張圖的標籤大小、Venn 標籤位置、連結與鍵盤操作。`npm run check` 通過 99 項測試。[外洩風險三個條件](../notes/week2day3-story.html#trifecta)

## 2026-12-06｜新增 Week 2 Day 4 故事版

- 延續 Day 3 的會議室案，以工廠交付後本機發現 8 項端對端測試失敗開場。六張內嵌 SVG 說明帳本先行、五項工作並行、代理交接、檢查範圍與逐項合併，另附情境題及兩個 checkpoint 觀察任務。已對照講義、課程指南、完整筆記與提交紀錄，並從 Day 3 故事和 Day 4 完整筆記加入入口。[Day 4 故事版](../notes/week2day4-story.html)
- 用 Chrome 離線開啟 HTML 並停用 JavaScript，在 320、390、768、1280px 驗證圖文無溢出、圖中標籤可讀、頁內外連結、跳到正文及六個展開區塊的鍵盤操作，並目視手機與桌機的圖解。`UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描和全部 99 項測試，包含 40 項 Vitest、39 項 pytest 及 20 項 Playwright。

## 2026-12-04｜新增 Week 2 Day 3 故事版

- 延續 Day 2 的角色和版型，以儲存後稅率短暫跳回舊值開場，帶出大型程式庫的閱讀方式、並行開發、分支整合、偶發失敗的追查與重構。三張內嵌 SVG 說明測試排隊、合併順序和表單時序。附資安情境題及三個 checkpoint 的觀察練習。案例與數字已對照 Ed 的講義、課程指南和建置紀錄。[Week 2 Day 3 故事版](../notes/week2day3-story.html)
- 用 Chrome 離線開啟本機 HTML 並停用 JavaScript，在 320、390、768、1280px 驗證無橫向溢出，章節跳轉、跳到正文及三個展開區塊可用鍵盤操作。核對頁內和本機跨檔連結，量測三張圖的文字範圍，並目視手機與桌機截圖。
- `UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描與 99 項測試，包含 40 項 Vitest、39 項 pytest 和 20 項 Playwright。
- 用會議室安裝案交代客戶買的服務，以及公司開給客戶的報價單和發票、供應商寄給公司的帳單。已用 Chrome 複驗四種寬度的離線版面和章節跳轉。[一筆生意，三種單據](../notes/week2day3-story.html#three-tasks)
- 補上阿哲核准共用項目、代理在 `prepare` 實作，以及三位開發者從更新後的 `main` 開工的順序。用圖表提示框和文件編號分別說明搬移既有程式與新增共用程式。[準備與排隊](../notes/week2day3-story.html#prepare)
- 依學員回饋，改用三格圖呈現儲存後欄位依序顯示的稅率，縮短原因與修正的敘述，將測試次數和審查做法放進可展開的區塊。[稅率為什麼會跳回去](../notes/week2day3-story.html#flaky)
- 在故事開頭列出大型程式庫的分工、測試證據與代理權限三項學習重點，方便學員把案例對到課程觀念。[Day 3 的三個重點](../notes/week2day3-story.html#takeaways-title)
- 補上新代理如何用同一份規格索引與 intent 接手，以及放寬稅率測試會怎麼掩蓋畫面錯誤。展開區塊說明課堂建議的測試保護與獨立審查。用 Chrome 複驗四種寬度的離線版面、章節跳轉及鍵盤展開。[接手規格與驗收條件](../notes/week2day3-story.html#three-tasks) · [稅率測試的證據與審查](../notes/week2day3-story.html#flaky)
- 補上代理提出分工與相依關係、阿哲核准先後順序，以及代理解衝突、修正並重跑檢查後由阿哲審查 diff 的流程。以現金流圖表和頂欄入口為例，並對照 Ed 的報價合併提交確認兩個入口都在。Chrome 已複驗四種寬度的離線版面和連結。[準備與排隊](../notes/week2day3-story.html#prepare) · [合併三個分支](../notes/week2day3-story.html#merge)
- 依學員回饋改為圖解優先，按 Diagram Design 選型整理成九張內嵌 SVG。每節留一到兩段短文，將指令和驗收結果移進展開區塊。在 320、390、768、1280px 用 Chrome 離線核對圖中文字與連結，確認 Git 圖可局部用鍵盤捲動，並複驗跳到正文、章節導覽和六個展開區塊。完整檢查通過 99 項測試。[Day 3 圖解故事](../notes/week2day3-story.html)
- 在正文前加入五步總覽，交代準備主分支、三人並行、依序整合、五項並行與收尾驗收。第三步連回開場的稅率事件，並標明現金流實作要等 Money 區塊合併。用 Chrome 複驗四種寬度的離線版面、十張圖的標籤及章節導覽。[今天怎麼走](../notes/week2day3-story.html#day-overview)
- 依 Claude Code 官方文件重畫權限圖，區分內建 shell 沙箱與檔案工具、MCP、hooks 的規則，並說明公司啟用代管設定時可統一套用限制。用 Chrome 驗證四種寬度的離線版面、沙箱內外的標籤位置，以及完整筆記的連結。[下一個交接的人是你](../notes/week2day3-story.html#your-turn)

## 2026-12-01｜新增 Week 2 Day 2 故事版

- 以兩項功能各自通過檢查、整合後亮紅燈為開場，為初次接觸團隊開發的學員介紹共用準備、worktree 分工、審查和合併。頁面有三張依 Diagram Design 繪製的內嵌 SVG、可展開的情境題與 checkpoint 觀察練習。依簡報、講義與 checkpoint 紀錄撰寫，頁尾標示教學創作的姓名和對話。[Week 2 Day 2 故事版](../notes/week2day2-story.html)
- 用 Chrome 直接離線開啟本機 HTML，停用 JavaScript，在 320、390、768 和 1280px 驗證章節連結、鍵盤操作、展開區塊與圖表文字。逐張目視手機和桌機的圖表。`UV_NO_CACHE=1 npm run check` 通過 40 項 Vitest、39 項 pytest 與 20 項 Playwright 測試。
- 價格範例改用新台幣整元。頁尾註明課程的商品功能以美元計價，並以整數美分儲存。
- 在相關故事段落標註 Prepare Main、Git Worktrees 和 The Merge，並提供對應的頁首導覽連結。
- 用佳穎負責公司設定、幫小林檢查商品封存與還原的例子說明作者和審查者各對應哪一份改動。可展開的段落比較 Stripe 和 Claude Code 團隊的核准做法，附兩篇工程文章。
- 在故事主線說明整合負責人如何在開工前依風險決定審查深度，以及佳穎如何在功能分支測試通過後、併入 `main` 前做重點審查。
- 補上整合負責人在 `prepare` 分支搬移錯誤處理、更新引用及驗證測試並行，再合回 `main` 的順序。說明兩個 worktree 從合併後的 `main` 取得整份專案。
- 在合併圖上標出三次合併的順序，圖說對照每一步的方向、執行指令時所在的分支，以及哪一條分支接收改動。故事說明商品先合的原因，以及為什麼衝突和測試失敗先在設定分支處理。

## 2026-11-30｜修正看板拖放測試的偶發失敗

- 現象：提交 Day 4 筆記後，Stop hook 的 `npm run check:quick` 有一項失敗，`frontend/test/pipeline.test.tsx` 的「移動遭後端拒絕時保留原位置並顯示原因」等不到錯誤訊息而逾時。那次提交沒有改到 `frontend/` 與 `backend/`。同一個測試檔單獨執行 10 次，10 次都通過。
- 原因：測試的 `DndContext` mock 用 `useEffect` 把 handlers 存到 `dnd.handlers`。`PipelinePage` 在資料載入後才掛載 `DndContext`。`findByRole` 在連結出現在 DOM 時就放行，這時那次 commit 的 passive effect 可能還沒執行，`dnd.handlers` 是 `undefined`，`onDragEnd` 的呼叫成為空操作，沒有送出移動請求，也就沒有錯誤訊息。App 的程式沒有問題。
- 證據：在暫存的診斷副本記錄 effect 的執行次數與 `fetch` 的呼叫次數，每批 10 到 16 個 Vitest 程序同時執行。原本的 mock 在 120 次中失敗 4 次，4 次都是呼叫 `onDragEnd` 時 effect 執行 0 次、`fetch` 只被呼叫 1 次。
- 修正：mock 改用 `useLayoutEffect`，handlers 在掛載看板的同一次 commit 內同步發布。只改測試的 mock，測試的斷言沒有變動。診斷副本改用 `useLayoutEffect` 後 80 次全數通過，修正後的測試檔在同樣的負載下 80 次全數通過。診斷副本已刪除。
- 驗證：`npm run check:quick` 結束碼為 0，Vitest 40 項與 pytest 39 項通過。沒有執行含 Playwright 的 `npm run check`。

## 2026-11-30｜新增 Week 2 Day 4 課程筆記

- 新增 `notes/week2day4.html`（2,203 行，約 149 KB），整理課程 Day 4「雲端代理與軟體工廠」：代理在本機與雲端執行的差別、兩種共用代理、三個共用雲端代理與啟動它們的事件、工廠的一次執行、代理自行決定並寫進 intent 的 Decisions、工廠的五道限制、帳本先做的原因、merging agent 在每次合併後更新其餘的 PR、工廠與 lead 各自檢查的項目，以及人工審查的界線與五個採用層級。內容取自 Day 4 原文講義、Week 2 課程指南的 Day 4、課程簡報 `AI SDLC W2D4.pptx` 的 15 頁與講者備註，以及 `origin/week2day4-books`、`origin/week2day4-end` 的 `.github/`、`docs/changes/`、`docs/STATUS.md` 與提交紀錄。checkpoint 分支只以 `git log` 和 `git show` 唯讀讀取，沒有切換分支。簡報在課程提供的壓縮檔裡，以唯讀方式讀取，沒有解壓，也沒有放進 repo。
- 依 Diagram Design 畫 10 張內嵌 SVG：全天的 Gantt、本機與雲端的 Architecture、三個雲端代理的 Architecture、一次執行的 Swimlane、本機提問與工廠自行決定的成對路徑 Flowchart、五道限制的 Layer stack、四份報表讀 books 的 Tree、merging agent 的 Sequence、五個採用層級的橫向 Bar，以及第 2 步的工廠檔案 Tree。每張最多兩個強調。屬性對照的內容另用 19 張表格。Diagram Design skill 沒有安裝在本機，規則讀自它的公開 repo，圖是手寫的。規劃階段原本另請一個代理獨立檢查圖型選擇，它因用量上限中斷，沒有交回結果，各圖的節點數與上限只由一方核對。
- 練習分兩條路線。checkpoint 路線六步可勾選，預設未完成，本 repo 尚未執行其中任何一步。第 4 步的瀏覽器操作項目取自講義、課程指南與 intent，沒有實際操作過。自己建置的路線列出講義的指令與六份 intent 全文，intent 放在預設收合的區塊並附複製按鈕，這一點和 Day 2、Day 3 只連回講義不同。頁面寫明這條路線沒有在本 repo 執行過。Claude Code 與 GitHub 的 11 項說法對照了 2026-11-30 的現行文件，9 項相符。寫進頁面的補充有四點：Remote Control 在電腦睡眠後會自動重連、`ANTHROPIC_API_KEY` 在非互動模式的優先順序、Claude Code on the web 的方案範圍，以及文件沒有寫明 `stream-json` 必須搭配 `--verbose`。簡報引用的業界數字沒有查證原始來源。
- Day 1 筆記提到 `review.yml` 的圖說加上連到 Day 4 的連結。`docs/changes/main/` 的 intent 與 plan 補上 Day 4。
- 驗證：以腳本比對講義的 14 個程式碼區塊，6 份 intent 共 198 行逐字相符，8 個指令區塊的 19 行都在頁面上。頁面的 12 個指令區塊共 34 行，其中 11 行是筆記加入的指令（第二個 clone 的 5 行、`git status`、兩行 `ls`、一行 `git log --first-parent`，以及回到 `main` 的 `npm install` 與 `uv sync`）。工廠的 Plan 提示詞與 `origin/week2day4-end` 的 `1-plan.md` 逐字相符。69 個 id 無重複，頁內錨點、跨檔連結與 SVG 的 marker 參照都存在。透過本機靜態伺服器，用 Playwright 的 Chrome 在 1280px 與 320px 檢查：頁面無橫向溢出，10 張圖的每段文字都在所屬方框與 viewBox 內且互不重疊。逐張截圖目視後，加寬時序圖的一個方框。320px 時 7 張寬圖與 19 張表格可橫向捲動並顯示提示，3 張直式圖內最小字級約 12.7px。進度勾選、重新載入後保留、取消勾選後恢復下一步、六步完成的訊息、指令複製、目錄高亮與 intent 區塊的展開都正常。載入時的一則 console 錯誤是靜態伺服器沒有 `favicon.ico`。停用 JavaScript 的情境沒有測試。`npm run check` 結束碼為 0，Vitest 40 項、pytest 39 項、Playwright 20 項通過。[Day 4 課程筆記](../notes/week2day4.html)

## 2026-11-30｜新增 Week 2 Day 3 課程筆記

- 新增 `notes/week2day3.html`，整理課程 Day 3「大型程式庫、測試與資安」：每個代理只讀需要的文件、代理會改測試時的三項做法、代理接手分工與合併而人把關的兩個位置、先準備 `main` 與測試輪流、三次合併的衝突、只偶爾失敗的測試、五項並行的工作，以及 coding agent 的三個風險區域。內容取自 Day 3 原文講義、Week 2 課程指南的 Day 3、課程簡報 `AI SDLC W2D3.pptx` 的 24 頁與講者備註，以及 `origin/week2day3-end` 的 `docs/STATUS.md` 與提交紀錄。checkpoint 分支只以 `git log` 和 `git show` 唯讀讀取，沒有切換分支。簡報在課程提供的壓縮檔裡，沒有放進 repo。
- 依 Diagram Design 畫 12 張內嵌 SVG：兩張 Gantt（全天概觀與五項並行的細部）、文件層次的 Tree、測試有無鎖定的成對路徑 Flowchart、代理與 lead 的 Swimlane、兩個測試名額的 fan-in queue、三個分支的 Git graph、表單競態的 Sequence、重構的 Steps、沙箱邊界與 MCP gateway 的兩張 Architecture、lethal trifecta 的 Venn。每張最多兩個強調。屬性對照的內容另用 20 張表格。Diagram Design skill 沒有安裝在本機，規則讀自它的公開 repo，圖是手寫的。與該 skill 的三點差異寫在頁面的「資料來源與限制」。
- 練習分兩條路線。checkpoint 路線七步可勾選，預設未完成，本 repo 尚未執行其中任何一步。第 4、5 步的瀏覽器操作項目取自 intent 的成功標準，沒有實際操作過。自己建置的路線列出講義的指令與 24 段提示詞，由腳本從講義的程式碼區塊取出，筆記寫明這些提示詞沒有在本 repo 執行過。Claude Code 的 managed settings、沙箱與 managed MCP 對照了 2026-11-30 的現行文件，有四點與簡報不同或需要補充，寫在圖表說明。簡報引用的業界數字沒有查證原始來源。
- Day 1 筆記的學員案例加上連到 Day 3 的連結。`docs/changes/main/` 的 intent 與 plan 補上 Day 3。
- 驗證：以腳本比對講義的 68 個程式碼區塊，頁面的 24 段提示詞逐字相符。45 個指令區塊共 101 行，其中 9 行是筆記加入的指令（`git status`、兩行 `git show --stat`、`ls`、兩行 `git log --graph` 與第二個 clone 的三行），其餘 92 行都出自講義。標籤結構、id、頁內與跨檔連結檢查無誤。透過本機靜態伺服器，用 Playwright 的 Chrome 在 1280px 與 320px 檢查：頁面無橫向溢出，12 張圖的每段文字都在所屬方框與 viewBox 內且互不重疊。逐張截圖目視後，修正三處邊距過窄與一處文字對比。320px 時寬圖可橫向捲動並顯示提示，直式圖內最小字級約 12px。進度勾選、重新載入後保留、取消勾選後恢復下一步、七步完成的訊息、指令複製與目錄高亮都正常。停用 JavaScript 的情境只核對了原始 HTML 的預設狀態。`npm run check` 的輸出顯示 pytest 39 項與 Playwright 20 項通過，該次執行沒有保留結束碼與 Vitest 的輸出。另外執行的 `npm run check:quick` 結束碼為 0，Vitest 40 項與 pytest 39 項通過，格式、lint、型別與機密掃描沒有發現。[Day 3 課程筆記](../notes/week2day3.html)

## 2026-11-30｜新增 Week 2 Day 2 課程筆記

- 新增 `notes/week2day2.html`，整理課程 Day 2「以團隊交付」：lead 先準備 `main` 的原因、新 worktree 的內容、一項功能的六個階段與三個工作階段、各層審查的發現，以及合併第二個分支的流程。內容取自 Day 2 原文講義、Week 2 課程指南的 Day 2，以及 `origin/week2day2-end` 的 `docs/STATUS.md`、兩份 `independent-review.md` 和提交紀錄。checkpoint 分支只以 `git log` 和 `git show` 唯讀讀取，沒有切換分支。
- 依 Diagram Design 畫六張內嵌 SVG：建置時間軸的 Gantt、先準備與否的成對路徑 Flowchart、三個工作階段的 Steps、五層檢查的 Layer stack、合併流程的 Flowchart、快轉與 `--no-ff` 的 Git graph。每張最多兩個強調。屬性對照的內容另用 12 張表格。分支與合併順序、PR 交接沿用 Day 1 筆記的圖，以連結帶過。
- 練習分兩條路線。checkpoint 路線六步可勾選，預設未完成，本 repo 尚未執行其中任何一步。第 6 步「回到自己的 main」與資料庫檔名的說明是本 repo 的補充：本 repo 的 `main` 用 `data/accountable.sqlite3`，Ed 的分支用 `data/accountable.db`，兩邊的 lockfile 也不同。自己建置的路線列出講義的指令與 14 段提示詞，筆記寫明這些提示詞沒有在本 repo 執行過，且本 repo 的 `main` 沒有 `crm/`。
- 驗證：14 段提示詞與 61 行指令逐字比對講義相符，另外 5 行是筆記加入的查詢指令（`git status`、`git show --stat`、`ls`、`git log --graph`）。透過本機靜態伺服器，用 Playwright 的 Chrome 在 1280px 與 320px 檢查：頁面無橫向溢出，六張圖的文字都在所屬方框與 viewBox 內且互不重疊，320px 時圖內最小字級是 12px。進度勾選、重新載入後保留、取消勾選後恢復下一步、指令複製與目錄高亮都正常。停用 JavaScript 的情境只核對了原始 HTML 的預設狀態（複製按鈕預設隱藏，進度與下一步寫在 HTML），沒有實際停用 JavaScript 開啟頁面。`npm run check` 通過，前端 40 項、後端 39 項、端對端 20 項，共 99 項測試。[Week 2 Day 2 筆記](../notes/week2day2.html)

## 2026-11-29｜Week 2 Day 1 筆記加入「兩個人怎麼分工」

- 以課程 Day 2 的 `products` 與 `company-settings` 為例，說明六階段不變時兩個人如何分工。內容取自 Week 2 課程指南的 Day 2 與 Day 4、Day 2 原文講義和 Anthropic 指南。筆記標明課程的設定是三個角色在一台電腦本機合併，「A 兼任 lead」和「PR 互審」是套用到兩人團隊的延伸。
- 新增一張階段分工表、一張分支與合併順序的 Git graph、一張 PR 交接的泳道圖、worktree 指令與五步合併順序，以及一台電腦與兩台電腦的對照表。指令、合併順序和數字已與講義及課程指南核對。用 Chrome 驗證桌面與 320px 版面無頁面橫向溢出、兩張圖的文字沒有重疊或超出方框、橫向捲動提示、兩份目錄的入口、指令複製，以及停用 JavaScript 時的閱讀。完整檢查的 99 項測試全數通過。[兩個人怎麼分工](../notes/week2day1.html#two-person)

## 2026-11-29｜Week 2 Day 1 筆記加入學員案例

- 比對 Day 1 筆記與 VerbodhDev 的 `community_contributions/verbodh-pte/copilot-and-hubspot-import.md`。原文是另一位學員經上游合併的 Week 2 Day 5 心得，維持不修改。六則心得中，第 1、2、4、5 則與階段交接有關，第 3、6 則留給 Day 3 與 Day 5 的筆記。
- 在交接循環之後加入案例區塊：一張直向的六階段圖標出四則心得的位置，以一條從 Deploy 回到 Design 的線表示審查對照 `spec.md`，另附四列對照表與原文連結。圖和表的內容已逐列比對原文第 17–21 行。用 Chrome 驗證桌面與 320px 版面無頁面橫向溢出、對照表可橫向捲動、兩份目錄的入口與高亮、停用 JavaScript 時的閱讀，並複驗指令複製與進度勾選。完整檢查的 99 項測試全數通過。[學員案例](../notes/week2day1.html#handoff-case)

## 2026-11-29｜完成 Week 2 Day 1 第 5 步「合併並清理」

- 將 `demo [main]` 從 `74a3e77` 快轉至 `4c2e6e0`，確認 `feature.txt` 已合併後，移除乾淨的 `demo-feature` worktree 和已合併的 `feature` 分支。保留 `demo [main]` 供查看，工作區乾淨，兩筆提交都可從 `main` 查到。
- 加入快轉與清理圖解，將筆記預設進度同步為完成 5／5 步。用 Chrome 驗證桌面與 320px 離線版面、指令複製，以及取消勾選後恢復下一步。完整檢查的 99 項測試全數通過。[合併並清理](../notes/week2day1.html#step-5)

## 2026-11-29｜完成 Week 2 Day 1 第 4 步「在 main 驗證共用歷史」

- 在 `demo [main]` 確認 `ls` 只列出 `README.md`，而 `git log --oneline feature` 可查到 `4c2e6e0 Add the feature`。`git checkout feature` 因分支已在 `demo-feature` 簽出而遭拒絕，兩個 worktree 都保持乾淨。
- 加入圖解對照檔案、共用提交和分支簽出，並將筆記預設進度同步為完成 4／5 步。用 Chrome 驗證桌面及 320px 離線版面、指令複製與進度保存。[在 main 驗證共用歷史](../notes/week2day1.html#step-4)
- 補上「簽出」的白話說明和切換路徑圖，解釋 Git 為什麼會拒絕切到已在另一個 worktree 使用的分支。已複驗桌面與 320px 離線閱讀。[為什麼切不到 feature](../notes/week2day1.html#checkout-blocked)

## 2026-11-29｜完成 Week 2 Day 1 第 3 步「在 feature 提交變更」

- 在 `demo-feature` 新增 `feature.txt`，確認其狀態從未追蹤變成已暫存，再提交為 `4c2e6e0 Add the feature`。`feature` 指向新提交，`main` 仍指向 `74a3e77 First commit`。
- 加入圖解呈現儲存、暫存與提交三個時點，將筆記預設進度同步為完成 3／5 步。已用 Chrome 驗證桌面及 320px 離線版面、指令複製與進度保存。[在 feature 提交變更](../notes/week2day1.html#step-3)

## 2026-11-29｜完成 Week 2 Day 1 第 2 步「新增 worktree」

- 在練習 repo 建立 `demo-feature [feature]`，並確認它和 `demo [main]` 共用同一份 Git repo，兩邊都指向 `74a3e77 First commit`、各有一份 `README.md`，工作目錄皆乾淨。
- 加入圖解說明 `../demo-feature`、`-b feature` 及共用起點，將筆記預設進度同步為完成 2／5 步。以 Chrome 核對桌面與 320px 離線版面、指令複製及進度保存。完整檢查的 99 項測試全數通過。[新增 worktree](../notes/week2day1.html#step-2)

## 2026-11-29｜完成 Week 2 Day 1 第 1 步「建立練習 repo」

- 在 `accountable` 旁建立獨立的 `demo` repo。確認 `main` 的第一筆提交是 `74a3e77 First commit`，內容為 `README.md`，工作區乾淨。[建立練習 repo](../notes/week2day1.html#step-1)
- 筆記預設顯示完成 1／5 步，下一步是「新增 worktree」。用 Chrome 驗證離線、停用 JavaScript、舊版儲存紀錄及手動勾選的保存。[練習進度](../notes/week2day1.html#progress)

## 2026-11-29｜圖解建立練習 repo

- 用 Diagram Design 的 Steps 圖標出 `cd ..` 後的位置、`git init -b main demo` 的各部分、同層的兩個資料夾，以及第一次提交後的 `main → C1`。[建立練習 repo](../notes/week2day1.html#step-1)
- 用講義指令在暫存 repo 驗證資料夾位置、初始分支和第一次提交。以 Chrome 核對桌面與 320px 的離線圖解、指令複製及勾選保存。完整檢查的 99 項測試全數通過。

## 2026-11-29｜新增 worktree 四步互動圖解

- 以四張可切換的 Diagram Design 架構圖對照工作目錄、分支指向和共用的 Git 提交。加入可展開答案的 checkout 小題，連到練習第 4 步。[Worktree 四步圖解](../notes/week2day1.html#worktree)
- 在暫存 Git repo 核對四個狀態、預期的 checkout 失敗，以及快轉合併後仍只有兩筆提交。用隔離的 Chrome 驗證桌面與 320px 離線版面、鍵盤切換、停用 JavaScript 時的切換和小題，以及原有的八組指令複製與進度保存。
- `UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描與 99 項測試，包含 40 項 Vitest、39 項 pytest 及 20 項 Playwright。

## 2026-11-29｜補充 Week 2 Day 1 的 AI SDLC 圖解

- 依課程的《Lifecycles handout》補上五套流程對照表、Anthropic 六階段交接循環圖，以及 AWS 團隊從領取 Unit 到核准合併的泳道圖。附原始指南並連到本課的 Git worktree 練習。[五套流程對照](../notes/week2day1.html#lifecycle-comparison)
- 用隔離的 Chrome 驗證桌面與 320px 離線版面、局部捲動、目錄鍵盤操作、圖表標籤與連線，以及停用 JavaScript 時的閱讀。複驗八組指令的複製內容和重新整理後的進度保存。
- `UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描與 99 項測試，包含 40 項 Vitest、39 項 pytest 及 20 項 Playwright。

## 2026-11-29｜Week 2 Day 1 課程筆記

- 整理團隊 AI SDLC 理論與五步 Git worktree 練習，使用 Diagram Design 的內嵌 SVG 架構圖說明兩個 worktree 如何共用 Git 歷史。筆記可直接離線開啟，提供桌面及手機目錄、指令複製與進度勾選。[Week 2 Day 1 課程筆記](../notes/week2day1.html)
- 用 Chrome 驗證離線版面、鍵盤導覽、圖表捲動、重新整理後的進度保存與停用 JavaScript 時的閱讀。用測試剪貼簿核對八組複製內容，並驗證剪貼簿受限時可手動選取。暫存 Git repo 跑完講義指令，確認共用提交、預期的 checkout 失敗、快轉合併和清理結果。
- `UV_NO_CACHE=1 npm run check` 通過格式、lint、型別、機密掃描與 99 項測試，包含 40 項 Vitest、39 項 pytest 及 20 項 Playwright。

## 2026-11-28｜更新可重用的專案開發模板

- 同步更新可複製的 Markdown 檢核表與流程圖。補上外部服務授權、隔離測試、正式啟動、資料升級與角色存取驗證，以及 Proof 和檢查範圍的核對方式。[專案開發流程速查](../notes/project-development-flow.html#workflow-template)
- 加入每次變更的驗收證據欄位，分開記錄待合併提交的分支 CI、遠端主分支交付提交的 CI 和正式部署驗收。Supabase、SQLite 與 Render 保留為 Accountable 範例。
- 走讀純本機、共用 CI 但不部署、接外部服務並部署三種情境。以隔離的 Chromium 驗證桌機版 Markdown 複製、手機版手動複製備援及頁面連結。格式、lint、型別與機密掃描通過，40 項 Vitest、39 項 pytest 與 20 項 Playwright 測試皆通過。

## 2026-11-28｜Day 5 第 14 步「等 CI 通過、合併並推送 main」完成

- 待合併提交 `0982b1e` 的 `npm run check` 通過 99 項測試，包含 40 項 Vitest、39 項 pytest 和 20 項隔離 Chromium Playwright。
- 推送 `multi-user` 至自己的 fork，確認同一提交的 [分支 CI](https://github.com/StevenChou/accountable/actions/runs/46099640055) 通過，再快轉合併到本機 `main`、刪除本機 `multi-user` 並推送 `fork/main`。[合併後 main 的 CI](https://github.com/StevenChou/accountable/actions/runs/46099746625) 也已通過。快速 CI 執行格式、lint、型別、機密掃描及 79 項單元測試。
- 第 3 步待首次推送的 Actions 驗證已補完。講義已完成 14／16 步，下一步是[設定 Render Blueprint 並驗收上線](../notes/week1day5-claude-code.html#step-15)。

## 2026-11-28｜Day 5 第 13 步「審查分支並依發現改善 harness」完成

- Claude reviewer 審查本分支相對 main 的變更，Codex 分別審查標準與規格。已修正登入後驗證暫時失敗會清除工作階段、Supabase 限流被誤判，以及 Render 缺少區域和時區三項 Important。[審查與修正紀錄](changes/multi-user/review.md)
- Render 設定為 singapore、Asia/Taipei，保留 main、Python 3.12、checksPass 及必要環境變數。補上登入和還原遇到 429、登入後遇到 503 的回歸測試，後端補上 403 和 429 的回應案例。
- 依改善流程將 migrations 納入 Ruff、型別檢查與 pre-commit，並補上登入與部署的審查規則。完整檢查通過 99 項測試，包含 40 項 Vitest、39 項 pytest 和 20 項 Playwright。[harness 改善紀錄](IMPROVE.md)
- 講義已完成 13／16 步。下一步是[等 CI 通過、合併並推送 main](../notes/week1day5-claude-code.html#step-14)。

## 2026-11-28｜Day 5 第 12 步「試跑兩種模式並驗證線上資料庫」完成

- 以 `npm run dev` 啟動暫存 SQLite，確認五個區塊可讀取。以兩組虛構帳號驗證紀錄新增與編輯、操作人、搜尋和登出。與 Supabase Postgres 比對七個搜尋案例，結果一致。
- 正式建置與 `npm run start:production` 通過，已套用 [Alembic 版本表 RLS migration](../migrations/versions/0003_protect_migration_version.py) 並初始化範例資料。未登入或使用無效權杖的受保護 API 請求回傳 401。Supabase Auth 自行註冊已關閉。
- 唯讀 Supabase MCP 確認 `public` 的六張表皆啟用 RLS。匿名 Data API 讀取六張表皆遭拒，Postgres 權限查核也確認 `authenticated` 角色沒有直接讀寫權限。Security Advisor 回報 0 項錯誤、1 項外洩密碼防護警告及 6 項預期內的「RLS 已開啟且無公開政策」提示。外洩密碼防護適用 Pro 以上方案。[Supabase 密碼安全文件](https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection)
- 使用者確認以自己的 Supabase 帳號登入及操作成功。服務紀錄確認登入驗證、五個功能區塊、全站搜尋和紀錄詳情 API 均回傳 200。快速檢查通過 74 項測試，本機試跑服務已關閉。下一步是[審查分支並依發現改善 harness](../notes/week1day5-claude-code.html#step-13)。

## 2026-11-27｜Day 5 第 11 步「跑完整檢查與 ui-check」完成

- 使用隔離的 Chromium Headless Shell 重跑 `npm run check`，共通過 94 項測試。Claude 的 `ui-check` 用虛構帳號走訪五個功能區塊、三種紀錄詳情和找不到頁面。主控台錯誤及警告均為 0。
- 複核兩種主題、鍵盤、全站搜尋、登入後詳情與登出，以及 1024px 頁首。儀表板可捲到第 10 筆活動，成交欄可捲到第 12 張卡片。電話與 Email 欄位沿用原有字型，複核後沒有本次變更新增的 UI 問題。
- 報告和 12 張截圖存於本機 `.playwright-mcp/day5-ui-check/`。隔離瀏覽器與測試服務已關閉，暫存資料庫已清理。下一步是[試跑兩種模式並驗證線上資料庫](../notes/week1day5-claude-code.html#step-12)。

## 2026-11-27｜Day 5 第 10 步「按計畫實作並執行測試」完成

- 已接上登入與 CRM API 驗證、操作人與 SQLite 升級、全站搜尋、使用者選單及三種主題模式。已建立正式啟動入口和 [Render 設定](../render.yaml)。[實作計畫](changes/multi-user/plan.md)
- 無正式設定時，快速檢查及 Playwright 通過。帶虛構正式設定時，`npm run check` 通過。兩種條件各通過 94 項測試，包括 37 項 Vitest、37 項 pytest 和 20 項 Playwright。端對端測試使用 Chromium Headless Shell、暫存 SQLite 與虛構使用者。
- 前端正式建置通過，另以程序內 HTTP 檢查確認其靜態資源、紀錄直連及未登入的 API 回應。下一步是[跑完整檢查與 ui-check](../notes/week1day5-claude-code.html#step-11)，正式 Supabase 與 Render 的線上驗收依課程在後續步驟執行。

## 2026-11-27｜Day 5 第 9 步「寫出三階段的實作計畫」完成

- 實作依序分為登入與資料庫、全站搜尋、使用者選單。記錄各階段的檔案範圍與共用入口的整合責任，並為六項成功標準規劃單元測試、端對端測試與正式驗收。[多人版實作計畫](changes/multi-user/plan.md)
- 核對計畫四個章節、檔案分工與驗收對應。以 jsdom 驗證講義顯示完成 9／16 步且勾選可保存。`UV_NO_CACHE=1 npm run check:quick` 通過 53 項既有測試。下一步是[按計畫實作並執行測試](../notes/week1day5-claude-code.html#step-10)。

## 2026-11-27｜Day 5 第 8 步「讓規格描述變更後的產品」完成

- 依確認的多人共用 intent 更新產品摘要與區域規格，涵蓋頁面與 API 的登入保護、完整 Email 的新增者標示、頂欄搜尋與三種主題模式。[產品規格索引](spec.md) · [登入與存取](specs/auth.md)
- 記錄正式模式的 Supabase 和 Render 啟動條件、本機開發與測試的 SQLite 隔離要求，並將六項成功標準寫成第 11 至 16 項驗收情境。[執行模式與部署](specs/runtime.md) · [驗收條件](specs/acceptance.md)
- 核對規格差異與索引連結。以 jsdom 驗證講義顯示完成 8／16 步且可保存勾選。`UV_NO_CACHE=1 npm run check:quick` 通過 53 項測試。下一步是[寫出三階段的實作計畫](../notes/week1day5-claude-code.html#step-9)。

## 2026-11-27｜Day 5 第 7 步「把現有規格拆成索引與區域文件」完成

- 保留產品摘要與選定設計，把五個功能區塊、共用規則、架構與驗收拆成 11 份文件，由索引連入。[產品摘要與規格索引](spec.md)
- 更新專案指引、審查政策、撰寫標準和介面檢查子代理的閱讀方式，並修正講義與進度紀錄中的規格連結。[專案規則](../AGENTS.md) · [審查政策](REVIEW.md)
- 逐行比對確認原有規格內容及 10 項驗收條件完整保留，並驗證索引與搬移後的連結。用 jsdom 確認講義顯示完成 7／16 步且勾選可保存。`UV_NO_CACHE=1 npm run check:quick` 通過 53 項測試。下一步是[讓規格描述變更後的產品](../notes/week1day5-claude-code.html#step-8)。

## 2026-11-27｜Day 5 第 6 步「確認登入、搜尋與選單的 intent」完成

- 確認 Supabase 帳密登入、團隊共用資料、頂欄搜尋及使用者選單的目標、限制、範圍與六項成功標準。[多人共用變更意圖](changes/multi-user/intent.md)
- 使用者確認公司、聯絡人、商機與活動的新增者顯示完整 Email。首次主題沿用亮色，選單新增跟隨系統選項。
- 用 jsdom 驗證講義顯示完成 6／16 步、勾選保存和意圖文件連結。`UV_NO_CACHE=1 npm run check:quick` 通過 53 項測試。下一步是[把現有規格拆成索引與區域文件](../notes/week1day5-claude-code.html#step-7)。

## 2026-11-27｜Day 5 第 5 步「連接唯讀 Supabase MCP」完成

- Supabase MCP 設在 Claude Code 的本機範圍，限定 `accountable` 專案並啟用 `read_only=true`。使用者完成 OAuth 授權後，`claude mcp get supabase` 顯示已連線。
- 依需求在 [`.mcp.json`](../.mcp.json) 加上共用的 `project` scope，指向同一個唯讀 Supabase 專案。兩份設定名稱同為 `supabase`，Claude Code 會優先使用 `local` 設定。協作者使用 `project` 設定時各自完成 OAuth 授權。
- 用 jsdom 驗證講義顯示完成 5／16 步及勾選保存。`UV_NO_CACHE=1 npm run check:quick` 通過 53 項測試。下一步是[確認登入、搜尋與選單的 intent](../notes/week1day5-claude-code.html#step-6)。

## 2026-11-27｜Day 5 第 4 步「建立 multi-user 與 Supabase 專案」完成

- 從本機 `main` 建立 `multi-user`。在既有的 Supabase `accountable` 專案確認已有一位完成 Email 驗證的使用者。
- 使用者修正本機 `.env` 的變數名稱後，課程驗證腳本確認 Session pooler 可連線、Project URL 與資料庫屬於同一專案、Supabase Auth 接受 publishable key，以及自行註冊已關閉。`.env` 由 Git 忽略。
- 在 Chrome 桌面與手機尺寸驗證講義完成 4／16 步及勾選保存。`UV_NO_CACHE=1 npm run check` 通過 69 項測試。下一步是[連接唯讀 Supabase MCP](../notes/week1day5-claude-code.html#step-5)。

## 2026-11-27｜補充可重用的產品規格管理流程

- 在開發流程速查補上規格入口、區域規格、變更紀錄、程式與測試的用途，說明怎麼查閱、更新、拆分和審查規格。以商機階段的成交機率變更示範如何辨認跨功能影響。[產品規格怎麼組織與維護](../notes/project-development-flow.html#spec-structure)
- 將規格路徑、受影響區域、驗收條件及搬移規格的完成判準納入可複製的 Markdown 檢核表。頁首、Design 節點及 Day 5 第 7 步都連到完整說明。
- 在 Chrome 桌面與手機寬度驗證版面、鍵盤導覽、Markdown 複製與手動備援，以及 Day 5 勾選進度保存。`UV_NO_CACHE=1 npm run check` 通過全部 69 項測試。

## 2026-11-27｜開發文件繁體中文化

- 將 [開發防護機制的改善流程](IMPROVE.md) 與 [技術堆疊](TECH_STACK.md) 翻成繁體中文，保留原有步驟、技術版本與指令。

## 2026-11-27｜Day 5 第 3 步「接上快速 CI 並合併 subagents」完成（本機版）

- 建立 [CI workflow](../.github/workflows/ci.yml)。任何分支推送時先用 Gitleaks 掃描 Git 歷史，再用 Node.js 26、Python 3.12 和鎖定的相依套件執行 `npm run check:quick`。Playwright 由本機完整檢查執行。
- 本機 `actionlint` 與 Gitleaks 歷史掃描皆通過，`UV_NO_CACHE=1 npm run check:quick` 通過 53 項測試。以待合併提交的本機完整檢查作為快轉合併依據。
- `subagents` 合併至本機 `main`，已清理本機分支。fork 的 GitHub Actions 驗證待首次推送。講義標記為「完成（本機版）」。[Day 5 第 3 步](../notes/week1day5-claude-code.html#step-3)

## 2026-11-27｜Day 5 第 2 步「建立並試跑兩個子代理」完成

- 建立 `reviewer` 與 `ui-check` 的專案設定。在新開的 Claude Code session 中以 Haiku 委派，兩個子代理都以 Sonnet 執行。`reviewer` 的 hook 只允許唯讀 Git 查詢，已驗證可讀取提交及拒絕寫入、重導向和串接指令。
- 兩份子代理的描述和提示詞改用繁體中文，沿用原有的模型與工具權限設定。
- `reviewer` 依審查政策檢查 `b5cd061`，回報 0 項 Important 和 3 項文件可讀性建議，涉及 Proof 的出處、標準檢查指令及第 2 點的段落結構。
- `ui-check` 用 Playwright MCP 檢查亮色儀表板與商機看板，兩頁均無主控台錯誤或警告。截圖存於 Git 忽略的 `.playwright-mcp/day5-dashboard.png` 與 `.playwright-mcp/day5-pipeline.png`。補查確認近期活動的 10 筆資料皆可捲動查看。試跑服務已停止，暫存 SQLite 已清理。
- `UV_NO_CACHE=1 npm run check` 通過全部 69 項測試。在 Chrome 桌面與手機尺寸確認講義顯示完成 2／16 步，重新整理後保留手動勾選。下一步是[接上快速 CI 並合併 subagents](../notes/week1day5-claude-code.html#step-3)。

## 2026-11-27｜Day 5 第 1 步「確認 Day 4 起點並開分支」完成

- 確認工作區乾淨，且 `main`（`7c0ef09`）包含 Day 4 的深色模式及合併前修正。確認 `fork` 指向 `StevenChou/accountable`，並從自己的 `main` 建立及切換到 `subagents`。
- Gitleaks `8.30.1` 可用。`UV_NO_CACHE=1 npm run check` 通過 69 項測試，`UV_NO_CACHE=1 npm run check:quick` 通過 53 項測試。
- Chrome 在桌面與手機尺寸驗證講義顯示完成 1／16 步，並在重新整理後保留手動勾選。下一步是[建立並試跑兩個子代理](../notes/week1day5-claude-code.html#step-2)。

## 2026-11-27｜將 Day 5 融入專案開發流程

- 加入可複製的 Markdown 檢核表，以本機完整驗收為預設，並列出介面、外部服務、共用 CI 和正式部署適用時的完成判準。[Workflow 檢核表](../notes/project-development-flow.html#workflow-template)
- 在流程圖加入 Day 5 的規格拆分、分段實作、子代理檢查與正式啟動驗收。區分合併前的分支 CI、合併後的主分支 CI 與線上驗收，並連回 Day 5 操作步驟。
- Chrome 驗證桌面與手機版面、鍵盤操作、Markdown 複製與手動備援、本機連結與三種交付路徑。`UV_NO_CACHE=1 npm run check` 通過全部 69 項測試。

## 2026-11-27｜Week 1 Day 5 課程筆記

- 整理子代理、Supabase 登入、共用資料庫、搜尋、使用者選單及 Render 部署的 16 步操作流程，補上從 Day 4 本機版建立 GitHub Actions 的步驟。[Day 5 課程筆記](../notes/week1day5-claude-code.html)
- 沿用 Day 4 的桌面與手機目錄、提示詞與指令複製功能。Day 5 的完成判準從零開始，勾選進度由瀏覽器保存。
- Chrome 驗證桌面與手機版面、鍵盤操作、複製、頁內定位和重新整理後的進度保留。本機連結有效，`UV_NO_CACHE=1 npm run check` 通過全部 69 項測試。

## 2026-11-26｜專案開發流程速查更新

- 將本機完整檢查與 CI 納入同一個提交驗證節點，兩條路徑通過後都核對待合併提交。補上審查問題的重現條件、原計畫的 Proof 與回歸測試的關係。
- 以深色模式補充既有介面的規格差異、變更前畫面比對和合併後的試用觀察。[專案開發流程速查](../notes/project-development-flow.html)
- Chrome 驗證桌面與手機版面、鍵盤展開清單及文件連結。`UV_NO_CACHE=1 npm run check` 通過全部 69 項測試。

## 2026-11-26｜Day 4 第 16 步「試用兩種主題並記下想法」完成

- 從合併後的 `main`（`b5cd061`）以暫存 SQLite 啟動 App，在 1024 px 的 Chrome 視窗分別用亮色與深色操作。從儀表板進入陳思妤的時間軸，新增當日通話跟進，再到儀表板標記完成。兩筆皆從待辦移除，時間軸仍顯示「已完成」。
- 兩種模式都從看板開啟「採購系統第一期」並返回。工作流程中沒有站外請求，Chrome 主控台錯誤為 0。待辦連結定位與看板返回位置的兩項觀察已記入 [Ideas for later](#ideas-for-later)。
- [Day 4 課程筆記](../notes/week1day4-claude-code.html#progress) 顯示 15／16 步完成、1 步略過。

## 2026-11-26｜Day 4 第 15 步「改善 harness、等待 CI 並合併」完成（本機版）

- 回顧第 14 步的兩個驗收缺口。原有檢查是在主程式載入後確認主題，並在 1024 px 檢查導覽，因此漏掉延遲載入時的亮色閃現與更窄視窗的導覽換列。兩個情境都已納入 Playwright 回歸測試。[改善流程](IMPROVE.md)
- 更新改善流程，要求核對 Important 問題的實際觸發條件、原計畫的 Proof 與標準檢查納入的回歸測試。待合併提交 `b5cd061` 的 `UV_NO_CACHE=1 npm run check` 通過全部 69 項測試，其中 16 項是 Chrome 端對端測試。
- 已把 `dark-mode` 快轉合併到本機 `main`，並刪除已合併的本機分支。GitHub Actions 略過，以本機完整檢查作為合併依據。

## 2026-11-26｜Day 4 第 14 步「用獨立 session 審查分支」完成

- 兩個唯讀 session 依審查政策檢查 `dark-mode` 相對 `main` 的差異（`75a4444...653865a`）。撰寫標準審查確認截圖使用範例資料，並指出窄視窗導覽與儲存受限的規格落差。規格審查重現兩項 Important 問題。
- 已修正深色偏好重載時的亮色閃現。HTML 在主程式載入前套用偏好，並明訂瀏覽器禁止儲存時，切換仍在目前頁面生效。Playwright 驗證延遲主程式、無效偏好及拒絕存取的情境。
- 已修正較窄桌機視窗的導覽換列。以精簡按鈕標示目前模式，在 731、780、850 px 驗證五個導覽連結保持單列。
- 修正後 `UV_NO_CACHE=1 npm run check` 通過 69 項測試（Vitest 29、pytest 24、Chrome Playwright 16）。`npm run build` 通過。正式建置在延遲 JavaScript 時首幀即是深色，重新擷取的四張驗收截圖與第 13 步逐位元相同。
- 課程筆記顯示 13／16 步完成、1 步略過。下一步是[改善 harness、等待 CI 並合併](../notes/week1day4-claude-code.html#step-15)。

## 2026-11-26｜Day 4 第 13 步「跑完整檢查並留下四張截圖」完成

- `UV_NO_CACHE=1 npm run check` 通過 66 項測試。使用暫存 SQLite 與獨立 Chrome 設定檔走訪五個區塊、列表及詳情與「找不到頁面」，確認重新整理和重開保留主題，清除網站資料後回到亮色。
- 量測兩種主題中切換控制、圖表刻度與提示、逾期標示、對話框和錯誤訊息。代表性一般文字均達 4.5:1。1024 px 下可使用共用導覽、看板橫向捲動與鍵盤拖曳。
- 四張 Playwright 截圖以同一組範例資料和 1440 × 1000 視窗擷取。亮色與變更前的差異限於新增按鈕。[亮色儀表板](changes/dark-mode/dashboard-light.png) · [深色儀表板](changes/dark-mode/dashboard-dark.png) · [亮色商機看板](changes/dark-mode/pipeline-light.png) · [深色商機看板](changes/dark-mode/pipeline-dark.png)
- 課程筆記顯示 12／16 步完成、1 步略過。下一步是[用獨立 session 審查分支](../notes/week1day4-claude-code.html#step-14)。

## 2026-11-26｜Day 4 第 12 步「依 plan 實作並驗證各階段」完成

- 亮色為預設，頂端的深色模式按鈕可用滑鼠或鍵盤操作。五個功能區塊及「找不到頁面」共用切換入口。以獨立的 Chrome 測試設定檔驗證重新整理及重開瀏覽器後保留選擇，清除網站資料後回到亮色。
- 導覽、表單、對話框、訊息、圖表和商機看板共用亮色與深色色彩變數。亮色儀表板及看板的 1440 × 1000 畫面經像素比對，差異限於切換按鈕。Chrome 驗證 1024 px 寬度的導覽、看板內捲動及鍵盤拖曳外觀，並量測切換控制、深色對話框、表單和錯誤訊息的文字對比。
- `UV_NO_CACHE=1 npm run check` 通過 66 項測試（Vitest 29 項、pytest 24 項、Chrome Playwright 13 項）。`npm run build` 通過。
- 課程筆記顯示 11／16 步完成、1 步略過。下一步是[跑完整檢查並留下四張截圖](../notes/week1day4-claude-code.html#step-13)。

## 2026-11-26｜Day 4 第 11 步「寫分階段的實作計畫」完成

- 依已確認的 Intent 與產品規格，列出主題切換、共用介面、圖表與商機看板的實作順序。計畫涵蓋現有配色比對、瀏覽器偏好、文字對比與四張驗收截圖，並列出 Vitest 和 Playwright 測試。[深色模式實作計畫](changes/dark-mode/plan.md)
- 已逐項核對計畫與驗收條件。`UV_NO_CACHE=1 npm run check` 通過現有的 59 項測試。
- 課程筆記顯示 10／16 步完成、1 步略過。下一步是[依 plan 實作並驗證各階段](../notes/week1day4-claude-code.html#step-12)。

## 2026-11-26｜Day 4 第 10 步「讓 spec 描述變更後的產品」完成

- 依已確認的 Intent 和品牌規範，定義共用的主題切換、跨頁與瀏覽器偏好保存、深色配色及文字對比。驗收涵蓋「找不到頁面」、圖表、對話框、訊息與四張主題截圖。[產品規格](specs/interface.md#亮色與深色模式)
- 已核對規格差異與 Intent，`UV_NO_CACHE=1 npm run check` 通過現有的 59 項測試。
- 課程筆記顯示 9／16 步完成、1 步略過。下一步是[寫分階段的實作計畫](../notes/week1day4-claude-code.html#step-11)。

## 2026-11-26｜Day 4 第 9 步「開深色模式分支並確認 intent」完成

- 從已合入 harness 的 `main` 建立 `dark-mode`，並以繁體中文確認[深色模式變更意圖](changes/dark-mode/intent.md)。首次開啟預設亮色，同一瀏覽器重新整理或重開會保留選擇，清除網站資料後回到亮色。「找不到頁面」也沿用目前主題並提供切換入口。
- `UV_NO_CACHE=1 npm run check` 通過現有的 59 項測試，作為實作前的基線。
- 課程筆記顯示 8／16 步完成、1 步略過。下一步是[讓 spec 描述變更後的產品](../notes/week1day4-claude-code.html#step-10)。

## 2026-11-25｜Day 4 第 8 步「把改善步驟寫入 harness」完成

- 依講義原文建立 [docs/IMPROVE.md](IMPROVE.md)。[AGENTS.md](../AGENTS.md) 指定在 Deploy 階段修正審查發現後、合併前執行改善流程。
- 本機 `npm run check` 通過全部 59 項測試（Vitest 24 項、pytest 24 項、Chrome Playwright 11 項）。`harness` 已快轉合併回本機 `main`，並刪除已合併的本機分支。
- 課程筆記顯示 7／16 步完成、1 步略過。下一步是[開深色模式分支並確認 intent](../notes/week1day4-claude-code.html#step-9)。

## 2026-11-25｜Day 4 第 7 步「用假金鑰驗證兩層防護」完成（本機版）

- 在隔離的 `make-it-fail` 分支暫存含虛構金鑰的 `frontend/src/main.tsx`。pre-commit 的 Gitleaks 以 `generic-api-key` 規則阻擋提交，`HEAD` 維持原提交。
- 將測試檔移出暫存區後，保留工作區中的虛構金鑰再執行 `npm run check`。Gitleaks 在 `check:secrets` 步驟以同一規則攔截，測試尚未開始便結束。GitHub Actions 驗證已略過。
- 已清除測試註解與隔離的演練分支，`npm run check` 恢復通過 59 項測試。課程筆記顯示 6／16 步完成、1 步略過。下一步是[把改善步驟寫入 harness](../notes/week1day4-claude-code.html#step-8)。

## 2026-11-25｜Day 4 第 6 步「把完整檢查接到 GitHub Actions」已略過

- 本次以本機 `npm run check` 驗收。課程筆記顯示 5／16 步完成、1 步略過，下一步是第 7 步的本機秘密掃描演練。[Day 4 課程筆記](../notes/week1day4-claude-code.html#progress)
- 已在 Chrome 桌面與手機版驗證略過計數、下一步連結和勾選保存。本機 `npm run check` 通過全部 59 項測試。

## 2026-11-25｜Day 4 第 5 步「把檢查接到 Git 與 Claude Code」完成

- 已在本機安裝 Lefthook 的 pre-commit。在隔離的 repo 實際提交，確認 Prettier 與 Ruff 格式化並重新暫存要提交的檔案，未暫存的修改仍保留。另用 lint 錯誤、型別錯誤和虛構金鑰分別驗證提交會被攔下。提交時會略過測試。[Lefthook 設定](../lefthook.yml)
- 用實際的 Claude Code 2.1.325 CLI 搭配本機模擬模型回應，確認 Stop hook 在快速檢查通過時正常結束。失敗會回傳錯誤並攔下第一次停止。Claude 呼叫工具嘗試修正後，第二次停止可正常完成，快速檢查只執行一次。[Claude Code 設定](../.claude/settings.json)
- 在隔離的工作副本驗證，Claude Code 嘗試用 `Write` 或直接指向 `.env` 的 `Bash` 命令修改空白測試檔時都被拒絕，`.env.example` 可以寫入。`npm run check` 通過全部 59 項測試，課程筆記顯示 5／16 步完成。[Day 4 課程筆記](../notes/week1day4-claude-code.html#step-5)

## 2026-11-25｜Day 4 第 4 步「加入完整與快速檢查」完成

- 已建立 `npm run check`、`npm run check:quick` 和 `npm run format`。完整與快速檢查共用格式、lint、型別、機密掃描和單元測試，只有完整檢查會執行 Chrome 端對端測試。ESLint 與 Ruff 的函式循環複雜度上限均為 15。[專案指引](../AGENTS.md#測試)
- Gitleaks 掃描本機可見的 Git 歷史、暫存區，以及工作區裡已追蹤或未被 Git 忽略的檔案。已用隔離的暫存 repo 驗證被忽略的 `.env` 可通過，加入 Git 則會掃描，輸出會遮蔽偵測到的金鑰。
- 新增 17 項前端測試，涵蓋儀表板、看板、表單、刪除確認與活動時間軸。前端語句 89.68%、分支 84.09%、函式 84.35%、行 91.42%，後端語句 97.75%，均達到 80% 門檻。Vitest 與覆蓋率套件升至 5.1.1，安裝後 npm 回報 0 個已知漏洞。
- `npm run check` 通過全部 59 項測試，包括 Vitest 24 項、pytest 24 項和 Playwright 11 項。`npm run check:quick` 通過 48 項單元測試。修正後的看板拖放情境另重跑三次，全數通過。[Day 4 課程筆記](../notes/week1day4-claude-code.html#step-4)

## 2026-11-25｜Day 4 第 3 步「寫下自己的 coding standards」完成

- 依 Accountable 的現行做法整理六條繁體中文標準，涵蓋可讀性與變更範圍、規格與 API、型別、錯誤處理與資料保護、介面及測試。[程式撰寫標準](STANDARDS.md)
- [AGENTS.md](../AGENTS.md) 已連到標準。[審查政策](REVIEW.md) 要求對照標準，指出不符合的規則與程式位置。
- `UV_NO_CACHE=1 npm test` 通過全部 42 項測試。已用 Chrome 確認課程筆記顯示 3／16 步完成，下一步是[加入完整與快速檢查](../notes/week1day4-claude-code.html#step-4)。

## 2026-11-25｜Day 4 第 2 步「把 repo 整理成專案記憶」完成

- MVP 的規劃文件已歸檔至 `docs/changes/mvp/`。[產品意圖](changes/mvp/intent.md) · [實作計畫](changes/mvp/plan.md)
- [產品規格](spec.md) 收錄問題背景、目前五個功能區塊與業務規則，補齊刪除前重新確認、跨分頁編輯、拖放回應遺失，以及大額統計精度等現有行為。[AGENTS.md](../AGENTS.md) 規定先讀產品規格，再讀當前分支的變更文件。[審查政策](REVIEW.md) 要求指出規格未涵蓋的程式行為。
- 已將 [AGENTS.md](../AGENTS.md) 改為繁體中文，保留原有規則，並更新課程筆記與進度紀錄指向「測試」章節的連結。
- 已驗證歸檔文件與課程連結，以及從 Day 4 開始前的提交取出四份 Day 3 分享文件的指令。`UV_NO_CACHE=1 npm test` 通過全部 42 項測試。課程筆記顯示 2／16 步完成，下一步是[寫下自己的 coding standards](../notes/week1day4-claude-code.html#step-3)。

## 2026-11-25｜Day 4 第 1 步「準備環境與分支」完成

- 已從本機 `main`（`6b29445`，與 `fork/main` 同步）建立並切換至 `harness`。Homebrew 已安裝 gitleaks，`gitleaks version` 輸出 `8.30.1`。
- 已確認 Node、Python 3.12、uv、Google Chrome 與專案相依套件就緒。`UV_NO_CACHE=1 npm test` 通過全部 42 項測試，包括 Vitest 7 項、pytest 24 項與 Chrome Playwright 11 項。
- [Day 4 課程筆記](../notes/week1day4-claude-code.html#progress) 已標記第 1 步完成。下一步是[把 repo 整理成專案記憶](../notes/week1day4-claude-code.html#step-2)。

## 2026-11-25｜Day 2–4 專案開發流程速查完成

- [專案開發流程速查](../notes/project-development-flow.html) 整合 Day 2 開工與權限設定、Day 3 的 MVP 與驗收，以及 Day 4 的 harness、審查與 CI。流程圖標出首次 MVP 與既有專案的驗收和合併門檻，並附課後文件分享的 PR 步驟。
- 已用 Chrome 離線驗證桌面與手機版、兩種專案路徑、三條修正回路及 Day 2–4 課程連結。`UV_NO_CACHE=1 npm test` 通過全部 42 項測試。

## 2026-11-25｜Day 4 學習筆記完成

- [Day 4 Claude Code 學習筆記](../notes/week1day4-claude-code.html) 沿用 Day 3 版型，分 16 步帶你建立 Harness，並用六個階段實作深色模式。逐字核對講義的 42 個英文提示詞與指令區塊。
- 已用 Chrome 驗證桌面與手機的目錄跳轉、複製按鈕、進度計數與重新整理後保留勾選。Day 4 的學習進度從 0／16 開始。
- `UV_NO_CACHE=1 npm test` 通過全部 42 項測試，包括 Vitest 7 項、pytest 24 項與 Chrome Playwright 11 項。

## 2026-11-24｜第 14 步「記下之後的想法」完成

- Codex 在 Chrome 用暫存 SQLite 新增 `NT$120,000` 的門市耗材合約，將商機從「新商機」拖到「已確認」，並記錄一筆當天的電話跟進。確認成交機率更新為 25%，跟進出現在儀表板的「今天」待辦。
- 依操作過程記下三項改進想法。下一步是用 PR 分享 Day 3 文件。[Day 3 第 15 步](../notes/week1day3-claude-code.html#step-15)
- 第 15 步的流程圖補上三步各自的指令，從建立並提交 `share-day3`，到檢查後推送至 fork，再用 GitHub 或 `gh` 向 Ed 的 `main` 開 PR。[PR 流程圖](../notes/week1day3-claude-code.html#pr-workflow)
- 第 15 步補上分享資料夾的準備說明，包括為何先從自己的 `main` 複製文件、如何建立學員資料夾，以及 README 要寫什麼。[分享資料夾準備](../notes/week1day3-claude-code.html#pr-share-prep)

## Ideas for later

- 商機看板加入公司名稱與商機名稱搜尋，方便在卡片增多時找到剛移到其他階段的商機。
- 商機卡片加上下一次未完成的跟進日期，並分別標示跟進日與結案日，讓業務在看板上就能判斷哪些商機該先聯絡。
- 在儀表板待辦加上快速記錄結果和安排下次跟進的入口，處理每筆待辦時可省去切換詳情頁的操作。
- 從儀表板點開待跟進事項時，將時間軸捲到該筆活動並標示它。試用時連結只定位到整段時間軸，需靠內容找出「確認首批交付項目」。
- 從商機詳情返回看板時，保留欄位的橫向位置。以 1024 px 視窗捲到右側並開啟成交商機後，返回時兩種主題都從 72 px 跳回 0 px。

## 2026-11-24｜第 13 步「merge 回 main」完成

- 合併前重新執行 `UV_NO_CACHE=1 npm test`，Vitest 7 項、pytest 24 項、Chrome Playwright 11 項，共 42 項全數通過。
- 已將本機 `main` 從 `231292a` 快轉至審查修正提交 `50e4fd9`，並以 `git branch -d mvp` 刪除已合併的本機分支。
- 下一步是實際使用 MVP，記下後續改進想法。[Day 3 第 14 步](../notes/week1day3-claude-code.html#step-14)

## 2026-11-24｜第 12 步「審查分支」完成

- 依繁體中文審查政策檢查 `mvp` 相對於 `main` 的變更，修正四項 Important 問題。[審查政策](REVIEW.md)
- 本機資料保護。前端停用跨來源讀取，將檔案服務限制在前端與相依套件目錄。API 驗證本機主機與瀏覽器來源，SQLite 放在前端檔案服務範圍之外。
- 金額精度。超出 JavaScript 安全整數範圍的合計以十進位整數字串傳遞，儀表板及看板精確顯示到分。
- 介面行為。選填欄位的空值在升冪和降冪都排在最後。編輯商機與活動時只提交改動的欄位，保留另一分頁已儲存的階段、機率與跟進日期。
- `npm run build` 通過。`npm test` 通過 42 項，包括 Vitest 7 項、pytest 24 項、Chrome Playwright 11 項。下一步是將 `mvp` 合併回 `main`。[Day 3 第 13 步](../notes/week1day3-claude-code.html#step-13)

## 2026-11-24｜第 11 步「寫審查政策」完成

- 依課程範本建立繁體中文審查政策。分別審查功能與錯誤處理、安全性，以及是否符合規格和實作計畫。Important 問題必須在合併前修正，每次最多列五個小問題（Nits）。[審查政策](REVIEW.md)
- 下一步是依政策審查 `mvp` 相對於 `main` 的變更。[Day 3 第 12 步](../notes/week1day3-claude-code.html#step-12)

## 2026-11-24｜第 10 步「自己檢查」完成

- Codex 在 Mac 執行 `UV_NO_CACHE=1 npm test`，Vitest 6 項、pytest 21 項、Chrome Playwright 9 項全數通過，共 36 項。
- 用獨立的暫存 SQLite 啟動 MVP，在 Chrome 操作五個功能區塊並檢視截圖。確認刪除提示符合實際的關聯變更、重新整理及重啟後保留看板順序、`npm run seed` 恢復範例資料。畫面顯示繁體中文、新臺幣、折線圖、長條圖及六階段統計，1024 px 視窗可在看板區內水平捲動。
- 驗證跟進在今天、第七天和第八天正確分組，完成後移出待辦並保留於時間軸。`NT$100,000` 的商機從提案的 40% 拖到議價後採用 75%，預期營收增加 `NT$35,000`。標為成交後，本月成交金額增加 `NT$100,000`。
- 驗證時以離線模式執行 npm 和 uv，並在 Chrome 封鎖本機服務以外的請求。瀏覽器外部請求及主控台錯誤皆為 0。[驗收條件](specs/acceptance.md)
- 使用者已看過並確認，第 10 步完成。下一步是建立 `docs/REVIEW.md`。[Day 3 第 11 步](../notes/week1day3-claude-code.html#step-11)

## 2026-11-23｜MVP 與設計稿比對

- 已用 Playwright 在 Chrome 比對「A · 跟進工作台」與 MVP。兩邊都採設計稿的 2026-11-23 和同一組商機、活動及跟進資料，MVP 使用獨立的暫存 SQLite。
- 已對齊儀表板的摘要數字、月份範圍、折線底色及長條標籤。看板已對齊欄距、卡片尺寸與內容排列。1024 px 視窗仍可在看板區內橫向捲動，Chrome 主控台無錯誤。
- 修正後 `npm run build` 通過，`npm test` 仍通過全部 36 項測試。下一步是親自操作 MVP 並對照成功標準。[Day 3 第 10 步](../notes/week1day3-claude-code.html#step-10)

| 視窗尺寸 | 儀表板 | 商機看板 |
| --- | --- | --- |
| 1440 × 900 | [並排截圖](screenshots/day3/dashboard-1440x900.png) | [並排截圖](screenshots/day3/pipeline-1440x900.png) |
| 1280 × 720 | [並排截圖](screenshots/day3/dashboard-1280x720.png) | [並排截圖](screenshots/day3/pipeline-1280x720.png) |

## 2026-11-23｜測試指令驗證

- 已在 [AGENTS.md](../AGENTS.md#測試) 記錄從 repo 根目錄執行 `npm test`、測試順序與暫存資料庫的設定。
- 在 Mac 上重新執行 `npm test`，結果為 Vitest 6 項、pytest 21 項、Chrome Playwright 9 項，共 36 項通過，結束碼為 0。
- 在暫存副本逐一模擬三套測試失敗。每次都確認 `npm test` 傳回非零結束碼，並在失敗的階段停止。
- 第 8 步已完成。[Day 3 第 8 步](../notes/week1day3-claude-code.html#step-8)

## 2026-11-23｜MVP 建置

- 已依「A · 跟進工作台」建置儀表板、公司、聯絡人、商機與商機看板。商機拖放、結案、活動時間軸與待跟進由本機 SQLite 保存。首次啟動自動建立範例資料。
- `npm test` 在 Mac 通過 36 項測試，包括 6 項 Vitest、21 項 pytest 與 9 項 Chrome Playwright 測試。另驗證 `npm run build`、封鎖瀏覽器外部請求後的本機操作，以及 1024 px 視窗的看板橫向捲動。
- 第 7 步「建置 MVP」已完成。接下來是課程的 Test 階段。[Day 3 第 8 步](../notes/week1day3-claude-code.html#step-8)

### 在本機執行

在 repo 根目錄操作。準備 Node.js 24 以上、uv、Python 3.12 與 Google Chrome。首次安裝相依套件需要網路。

```sh
npm ci
uv sync --locked --python 3.12
npm run dev
```

在瀏覽器開啟 `http://127.0.0.1:5173/`。本機開發可用虛構帳號 `alex@example.test` 或 `sam@example.test` 登入，密碼均為 `accountable-demo`。完成安裝後可離線執行 `npm run dev` 及使用應用程式。在同一個終端機按 Ctrl+C 停止前後端。

- 若分開啟動，兩個終端機都在 repo 根目錄。執行 `npm run dev:api` 啟動 `8000` 的後端，執行 `npm run dev:web` 啟動 `5173` 的前端。若網頁能開啟卻顯示 HTTP 500，先確認後端已啟動，並用 `curl -f http://127.0.0.1:5173/api/health` 檢查前端能否連到後端。
- `npm test` 執行三套測試。Playwright 會啟停自己的服務，並用暫存資料庫。
- Playwright 預設使用已安裝的 Google Chrome。若改用 Chromium Headless Shell，先執行 `npx playwright install chromium --only-shell`，再執行 `ACCOUNTABLE_E2E_BROWSER=chromium npm run check`。
- 完整或快速檢查需要先安裝 gitleaks，並確認 `gitleaks version` 可執行。[安裝步驟](../notes/week1day4-claude-code.html#step-1)
- `npm ci` 後可用 `npm run hooks:install` 安裝或確認本機 Git pre-commit hook。
- `npm run seed` 會**清除目前選定的本機 SQLite 資料庫內容**，再填入初始範例。重設完成後重新整理瀏覽器。
- 日常資料預設存於 `data/accountable.sqlite3`。若需要獨立資料庫，可在啟動與重設時皆設定相同的 `ACCOUNTABLE_DB_PATH`。請將資料庫放在 `frontend/` 與 `node_modules/` 之外。

### 在本機啟動正式模式

備妥 Supabase 設定後，從 repo 根目錄執行 `npm run build` 與 `npm run start:production`。此入口讀取 Git 忽略的 `.env`，連到 Supabase 並執行資料庫升級，再於 `http://127.0.0.1:8000/` 提供前端和 API。登入使用管理者已建立的正式帳號。[執行模式與部署規格](specs/runtime.md)

## 2026-11-23｜MVP 實作計畫

- 已依「A · 跟進工作台」撰寫 [MVP 實作計畫](changes/mvp/plan.md)，列出預計變動的檔案、八個建置階段、風險與對應規格的驗收方式。
- 已依審閱結果補齊六項實作與驗收細節，包括測試資料庫隔離、刪除筆數重驗、拖放回應遺失、直接新增已結案商機、讀取重試及跨欄統計。
- 第 6 步的實作計畫已確認並提交至 `b7f8915`。[Day 3 課程筆記](../notes/week1day3-claude-code.html#step-6)

## 2026-11-23｜MVP 設計規格

- 已完成 [MVP 設計規格](spec.md)，涵蓋五個功能區塊、資料關聯、商機與跟進規則，以及八項驗收條件。已確認刪除聯絡人或商機時，會先列出受影響的活動與未完成跟進筆數，再依使用者確認一併刪除。
- 已完成三份儀表板與商機看板設計稿及六張 Playwright 截圖。已選定 [A · 跟進工作台](mockups/1-follow-up.html)，讓使用者從首頁先處理待跟進事項。選擇、理由和版面已記入 [MVP 設計規格](spec.md#選定設計)。
- [Day 3 課程筆記](../notes/week1day3-claude-code.html) 已標記第 5 步完成。Design 文件已提交。

## 2026-11-21｜MVP 規劃

- 已完成使用者訪談並更新 [MVP 產品意圖](changes/mvp/intent.md)。確認第一版給小型企業的老闆兼業務使用，保留五個功能區塊，介面採繁體中文，金額採新臺幣。
- 本機啟動與離線操作將在使用者的 Mac 上驗收，並保留 Mac、Linux 與 Windows 的相容目標。
- [Day 3 課程筆記](../notes/week1day3-claude-code.html) 已標記第 3 步完成，並同步更新驗收清單。
