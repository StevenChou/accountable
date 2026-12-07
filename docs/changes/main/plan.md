# Week 2 課程筆記實作計畫

## 實作

- 在 [`notes/week2day1.html`](../../../notes/week2day1.html) 整理理論與五步練習，內容以 [Week 2 課程指南](../../../course/for_agents/AGENT_GUIDE_WEEK2.md#day-1-ai-sdlc-in-industry) 和 [Day 1 原文講義](../../../course/instructions/week2day1.md) 為主。
- 用 Diagram Design 的架構圖呈現新增前、新增後、提交後與合併後四個狀態。每張內嵌 SVG 都對照目錄中的檔案、分支指向和共用提交。以原生單選控制項和 CSS 切換，圖在 320px 畫面可完整閱讀，並附圖說與一題可展開的小測驗。
- 在第 1 步用 Diagram Design 的 Steps 圖拆解 `cd ..` 和 `git init -b main demo`，標出同層資料夾、新的 `.git` 與第一次提交的 `main → C1`。
- 沿用 Day 5 的桌面與手機目錄、可複製指令及檢核表。把預期失敗的 checkout 獨立成一組指令。五步進度以本課專屬的瀏覽器儲存鍵保存。
- 在第 2 步用 Diagram Design 架構圖說明 `../demo-feature`、`-b feature`、兩個資料夾與共用的 `C1`。
- 在第 3 步用 Diagram Design 的 Steps 圖呈現 `feature.txt` 從新檔案進到暫存區、再寫入 `C2` 的過程。
- 在第 4 步用 Diagram Design 的架構圖並列 `ls`、`git log` 和 `git checkout` 各自處理的資訊。另畫出兩個 worktree 目前使用的分支與被拒絕的切換路徑，並說明共用分支指標的限制。
- 在第 5 步用 Diagram Design 的 Steps 圖呈現快轉、移除工作目錄與刪除已合併分支。五步全完成時同步顯示完成訊息，並驗證取消勾選後可恢復「下一步」。
- 在 HTML 同步已驗證的練習進度與下一步。瀏覽器明確勾選或取消的步驟個別保存，舊版清單只帶入已勾選的項目。
- 以課程的《Lifecycles handout》補充五套流程對照表。用跨列標明實作、測試或營運的涵蓋範圍，並附 Google、OpenAI 和 Atlassian 的實務摘要與原始指南。
- 加入 Diagram Design 的 Loop 與 Swimlane 內嵌 SVG，為 Anthropic 的交接循環及 AWS 團隊核准合併各提供一張圖、獨立圖說和目錄入口。AWS 圖連到 Git worktree 練習。
- 在交接循環之後加入學員案例區塊。用 Diagram Design 的 Steps 圖直向列出六個階段，標出 VerbodhDev 的第 1、2、4、5 則心得，並以一條回到 Design 的線表示審查對照 `spec.md`。附四列對照表、原文連結和目錄入口。社群貢獻的原文不修改。
- 在學員案例之後加入「兩個人怎麼分工」區塊，內容取自 Week 2 課程指南的 Day 2 與 Day 4、Day 2 原文講義和 Anthropic 指南。以一張表列出開工前與六個階段的分工、交接和成果。用 Diagram Design 的 Git graph 呈現 `main`、`products`、`company-settings` 的分支與合併順序，以 `git merge main` 的合併提交為唯一強調。用 Swimlane 呈現一份 PR 在審查代理、作者與審查者之間的交接，以人工核准為唯一強調。另附 worktree 指令、合併步驟，以及一台電腦與兩台電腦的對照表。
- Day 2：在 [`notes/week2day2.html`](../../../notes/week2day2.html) 沿用 Day 1 的版型、兩份目錄、指令複製與進度保存，瀏覽器儲存鍵另設。內容以 [Day 2 原文講義](../../../course/instructions/week2day2.md)、[Week 2 課程指南](../../../course/for_agents/AGENT_GUIDE_WEEK2.md#day-2-deliver-as-a-team) 與 `origin/week2day2-end` 的建置紀錄為主。checkpoint 分支只用 `git log` 和 `git show` 唯讀讀取，不切換分支。
- Day 2：依 Diagram Design 選型畫六張內嵌 SVG，每張最多兩個強調。Gantt 依提交時間等比例呈現序列、平行、再序列與兩個 checkpoint。成對路徑的 Flowchart 對照沒有先準備與先準備。Steps 呈現三個工作階段與選做的 Codex。Layer stack 呈現五層檢查與各層結果。Flowchart 呈現第二個分支的合併流程，以 `check:quick` 的判斷為唯一強調。Git graph 對照 Day 1 的快轉與今天的 `--no-ff`。搬移的程式、測試並行前後、新 worktree 的內容、階段與提交、審查發現、合併時的問題都用表格。
- Day 2：checkpoint 路線分六步，預設全部未完成，第 6 步「回到自己的 main」是本 repo 的補充。自己建置的路線依講義順序列出指令與提示詞，兩份 intent 全文連回講義。本 repo 與 Ed 版本的差異獨立標示，資料來源與限制另成一節。
- Day 2 故事版：在獨立 HTML 依《AI SDLC W2D2》簡報、講者備註、講義與 checkpoint 紀錄編寫五幕故事，標示教學創作的姓名和對話。用 Diagram Design 的泳道圖畫三個角色的交接，Git graph 畫兩項功能合併的先後，流程圖畫整合檢查通過或失敗的下一步。兩個業界核准案例、情境題與 checkpoint 觀察練習用原生 HTML 展開。
- Day 3：在 [`notes/week2day3.html`](../../../notes/week2day3.html) 沿用 Day 2 的 `<head>`、兩份目錄、指令複製與進度保存，瀏覽器儲存鍵另設。內容以 [Day 3 原文講義](../../../course/instructions/week2day3.md)、[Week 2 課程指南](../../../course/for_agents/AGENT_GUIDE_WEEK2.md#day-3-large-codebases-security-testing)、課程簡報 `AI SDLC W2D3.pptx` 的 24 頁與講者備註，以及 `origin/week2day3-end` 的建置紀錄為主。checkpoint 分支與簡報都只以唯讀方式讀取，不切換分支，簡報不放進 repo。
- Day 3：依 Diagram Design 選型畫 12 張內嵌 SVG，每張最多兩個強調。兩張 Gantt 依提交時間等比例繪製，一張是全天概觀，一張是五項並行的細部並畫出唯一的相依。Tree 呈現文件層次與行數。成對路徑的 Flowchart 對照測試有無鎖定。Swimlane 呈現代理與 lead 的交接，兩個強調是人把關的節點。fan-in queue 呈現兩個測試名額。Git graph 呈現三個分支的合併順序，強調兩次 `git merge main`。Sequence 呈現設定表單短暫回到舊值的競態。Steps 呈現重構前的 characterization tests。資安三個區域各一張：沙箱邊界的 Architecture、MCP gateway 的 Architecture、lethal trifecta 的 Venn。新增的 CSS 只限泳道標題、里程碑、時序圖與 Venn 需要的類別。屬性對照的內容用 20 張表格。
- Day 3：checkpoint 路線分七步，預設全部未完成，第 7 步「回到自己的 main」是本 repo 的補充。自己建置的路線以腳本從講義的程式碼區塊取出指令與提示詞，四份 intent 全文連回講義。Claude Code 的 managed settings、沙箱與 managed MCP 對照現行文件，差異寫在圖表說明。資料來源與限制另成一節，並寫明與 Diagram Design skill 的三點差異。Day 1 筆記的學員案例加上連到 Day 3 的連結。
- Day 3 故事版沿用 Day 2 的雙欄開場、章節導覽與原生展開區塊。依 Diagram Design 以十一張內嵌 SVG 呈現全天工作順序、單據往來、規格索引、分工核准、測試排隊、Git 分支、整合檢查、稅率時序、下午工作相依、外洩風險與代理權限。圖說交代閱讀重點，測試結果與指令放進展開區塊。故事以講義、課程指南與 checkpoint 建置紀錄為準，頁尾標示教學創作的部分並連到完整筆記。
- Day 4：在 [`notes/week2day4.html`](../../../notes/week2day4.html) 沿用 Day 3 的 `<head>`、兩份目錄、指令複製與進度保存，瀏覽器儲存鍵另設。內容以 [Day 4 原文講義](../../../course/instructions/week2day4.md)、[Week 2 課程指南](../../../course/for_agents/AGENT_GUIDE_WEEK2.md#day-4-cloud-agents-software-factory)、課程簡報 `AI SDLC W2D4.pptx` 的 15 頁與講者備註，以及 `origin/week2day4-books`、`origin/week2day4-end` 的 `.github/`、`docs/changes/` 與提交紀錄為主。checkpoint 分支與簡報都只以唯讀方式讀取，不切換分支，簡報不放進 repo。
- Day 4：依 Diagram Design 選型畫 10 張內嵌 SVG，每張最多兩個強調。Gantt 依提交時間等比例呈現 books 單獨先做、五項並行與逐項合併，強調 books。兩張 Architecture：一張是本機與雲端兩個區域，一張是三個雲端代理與啟動它們的事件。Swimlane 呈現一次執行在 lead、建置的代理與審查的代理之間的交接，強調新工作階段的審查與 lead 的合併。成對路徑的 Flowchart 對照本機提問與工廠自行決定。Layer stack 呈現五道限制。兩張 Tree：四份報表都讀 books，以及工廠的檔案。Sequence 呈現合併後 merging agent 對每份 PR 的迴圈。橫向 Bar 呈現五個採用層級的估計比例。新增的 CSS 只限區域底色、迴圈框、圖表格線與收合的 intent 區塊。屬性對照的內容用 19 張表格。
- Day 4：checkpoint 路線分六步，預設全部未完成，第 6 步「回到自己的 main」是本 repo 的補充。自己建置的路線逐字列出講義的 8 個指令區塊，六份 intent 由腳本逐字取自講義，放進預設收合的區塊。Claude Code 的 token、雲端工作階段與 Remote Control，以及 GitHub 的 `GITHUB_TOKEN` 行為對照現行文件。資料來源與限制另成一節。Day 1 筆記提到 `review.yml` 的地方加上連到 Day 4 的連結。
- Day 4 故事版沿用 Day 3 的雙欄開場、章節導覽與原生展開區塊。六張內嵌 SVG 呈現工作順序、發票分錄、帳本相依、單一 issue 的交接、檢查範圍與逐項合併。在 Day 3 故事頁尾和 Day 4 完整筆記頁首加入入口，頁尾註明教學改編與課程紀錄的來源。
- Day 4 故事版補充三張 Diagram Design 圖解。架構圖呈現同一份 reviewer 規則在本機與 GitHub Actions 各自執行，責任圖呈現個人搭檔和阿哲負責的三個雲端流程，甘特圖按提交時間畫出帳本合併後五項工作的重疊區間和合併時點。更新泳道圖為損益表 issue 的五步交接，補上 PR 狀態、由誰啟動及審查情境題。
- Day 4 故事版新增三個頁內練習入口與可展開的答案。用同一張 NT$1,100 發票對照四份報表；對照三項重要審查發現及八項端對端測試失敗，以 `so far` 的修正提交作練習；用條件流程圖練習依書面政策分派 PR。另用同一項功能對照五個採用層級，將大型公司團隊估計與含 AI 的職缺樣本放進展開區塊，並把 checkpoint 標為選做。
- 專案開發流程故事版：在 [`notes/project-development-flow-story.html`](../../../notes/project-development-flow-story.html) 沿用 Day 4 故事版的 `<head>`、雙欄開場、章節導覽、三個練習入口與原生展開區塊。依 Diagram Design 選型畫十張內嵌 SVG，每張最多兩個強調：Steps 呈現六階段與套用五步，Tree 呈現代理讀的檔案，Requirement traceability 呈現四條成功標準對規格與測試並標出缺口，Swimlane 呈現佳穎、代理、子代理與阿哲的九步交接，Git graph 呈現分支九筆提交與快轉，Layer stack 呈現四層檢查，Flowchart 呈現 Deploy 的兩個判斷，Loop 呈現 IMPROVE 四步寫回 harness，Timeline 呈現課程七天的演進。貫穿範例取自 `backend/schema.py` 與 `frontend/src/domain.ts` 各有一份階段表的現況。新增的 CSS 只限 hub、缺口虛線框、`<g>` 層級文字類別的描述子選擇器與表格欄寬。舊頁加入圖解版入口與 `id="improve"`，Week 1 Day 4、Day 5 筆記的速查列與 Day 4 故事頁尾加入連結。

## 驗收

- 在 Chrome 直接開啟本機檔案，離線驗證桌面與手機版面、鍵盤導覽、圖表捲動、複製與進度保存，另測試停用 JavaScript 時的閱讀體驗。
- 在暫存 repo 實際執行講義命令，驗證兩個 worktree 共用提交、同一分支的 checkout 限制、快轉合併及清理結果。
- 核對四個狀態的分支指向、可見檔案和提交數。在桌面與 320px 手機驗證單選控制項、鍵盤切換、圖表尺寸與連結，並在停用 JavaScript 的情境複驗。
- 在暫存 repo 核對初始化後的路徑、初始分支名稱與第一次提交，並驗證第 1 步新增的圖可在 320px 離線閱讀。
- 驗證初次開啟、舊版勾選紀錄、停用 JavaScript，以及手動取消勾選後重載的進度。
- 核對五套流程的名稱、跨列及 AWS 核准順序。在 320px 手機檢查表頭可讀、局部橫向捲動及停用 JavaScript 時的圖說，並複驗原有指令複製與進度保存。
- 逐列比對學員案例的圖和表與原文第 17–21 行，確認只包含原文陳述的事實。在桌面與 320px 手機驗證圖可完整閱讀、對照表可橫向捲動、目錄入口可用。
- 核對「兩個人怎麼分工」的指令、合併順序和數字與 Day 2 講義及課程指南一致。在桌面與 320px 手機檢查兩張圖的文字沒有重疊或超出方框、三處橫向捲動提示、目錄入口、指令複製，以及停用 JavaScript 時的閱讀。
- Day 2：逐條核對指令、提示詞和提交訊息與 Day 2 講義一致，數字與課程指南及 `origin/week2day2-end` 的 `docs/STATUS.md`、提交紀錄一致。用 Chrome 在 1280px 與 320px 檢查頁面無橫向溢出。量測六張圖的每段文字都在所屬方框與 viewBox 內且互不重疊，再逐張目視連線與間距。驗證進度勾選、重新載入後保留、取消勾選後恢復下一步、指令複製與目錄高亮。
- Day 2 故事版：核對審查案例與三項整合問題、合併順序及 checkpoint 入口。用 Chrome 直接離線開啟 HTML，停用 JavaScript，在手機與桌機寬度檢查三張圖、章節連結、鍵盤操作與各個展開區塊，再執行完整 repo 檢查。
- Day 3：以腳本比對講義的 68 個程式碼區塊，確認頁面的提示詞與指令逐字相符，並列出筆記自行加入的指令。檢查標籤結構、重複的 id、頁內與跨檔連結。數字對回簡報頁碼、課程指南、`origin/week2day3-end` 的 `docs/STATUS.md` 與提交紀錄。用 Chrome 在 1280px 與 320px 檢查頁面無橫向溢出，量測 12 張圖的每段文字都在所屬方框與 viewBox 內且互不重疊，再逐張截圖目視連線與間距。驗證進度勾選、重新載入後保留、取消勾選後恢復下一步、七步全完成的訊息、指令複製與目錄高亮。
- 驗收 Day 3 故事版時，核對十一張圖的內容與講義及建置紀錄相符，並確認外洩風險只標在三項條件的交集。用 Chrome 離線開啟 HTML 並停用 JavaScript，在 320、390、768、1280px 查驗標籤可讀、圖文無溢出、Git 圖可局部用鍵盤捲動，以及頁內外連結、跳到正文與展開區塊。
- Day 4：以腳本比對講義的 14 個程式碼區塊，確認頁面的指令與六份 intent 逐字相符，並列出筆記自行加入的指令。工廠的 Plan 提示詞與分支上的檔案比對。檢查標籤結構、重複的 id、頁內與跨檔連結。數字對回簡報頁碼、課程指南、`origin/week2day4-end` 的檔案與提交時間。用 Chrome 在 1280px 與 320px 檢查頁面無橫向溢出，量測 10 張圖的每段文字都在所屬方框與 viewBox 內且互不重疊，再逐張截圖目視連線與間距。驗證進度勾選、重新載入後保留、取消勾選後恢復下一步、六步全完成的訊息、指令複製、目錄高亮與 intent 區塊的展開。
- Day 4 故事版：核對課程投影片、講義、課程指南、完整筆記、checkpoint 工作流程、甘特圖時點與損益表的測試修正。用 Chrome 停用 JavaScript，在 320、390、768、1280px 離線查驗十張圖、對照表、頁面寬度與連結。用鍵盤從三個入口進入練習、展開答案，確認題目和證據可從本頁讀到。
- 專案開發流程故事版：以腳本核對五頁的頁內與跨檔連結、id 不重複與每張 SVG 的 title、desc。用 Chrome 經本機靜態伺服器在 320、390、768、1280px 量測頁面無橫向溢出，十張圖的每段文字都在所屬方框與 viewBox 內且互不重疊，再逐張截圖目視連線與間距。核對範例引用的檔案、測試與提交訊息格式與 repo 相符。
- 從 repo 根目錄執行 `npm run check`。將驗收結果記入 [專案進度](../../STATUS.md)。
