# Week 2 Day 1 課程筆記實作計畫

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

## 驗收

- 在 Chrome 直接開啟本機檔案，離線驗證桌面與手機版面、鍵盤導覽、圖表捲動、複製與進度保存，另測試停用 JavaScript 時的閱讀體驗。
- 在暫存 repo 實際執行講義命令，驗證兩個 worktree 共用提交、同一分支的 checkout 限制、快轉合併及清理結果。
- 核對四個狀態的分支指向、可見檔案和提交數。在桌面與 320px 手機驗證單選控制項、鍵盤切換、圖表尺寸與連結，並在停用 JavaScript 的情境複驗。
- 在暫存 repo 核對初始化後的路徑、初始分支名稱與第一次提交，並驗證第 1 步新增的圖可在 320px 離線閱讀。
- 驗證初次開啟、舊版勾選紀錄、停用 JavaScript，以及手動取消勾選後重載的進度。
- 核對五套流程的名稱、跨列及 AWS 核准順序。在 320px 手機檢查表頭可讀、局部橫向捲動及停用 JavaScript 時的圖說，並複驗原有指令複製與進度保存。
- 逐列比對學員案例的圖和表與原文第 17–21 行，確認只包含原文陳述的事實。在桌面與 320px 手機驗證圖可完整閱讀、對照表可橫向捲動、目錄入口可用。
- 核對「兩個人怎麼分工」的指令、合併順序和數字與 Day 2 講義及課程指南一致。在桌面與 320px 手機檢查兩張圖的文字沒有重疊或超出方框、三處橫向捲動提示、目錄入口、指令複製，以及停用 JavaScript 時的閱讀。
- 從 repo 根目錄執行 `npm run check`。將驗收結果記入 [專案進度](../../STATUS.md)。
