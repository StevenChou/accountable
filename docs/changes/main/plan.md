# Week 2 Day 1 課程筆記實作計畫

## 實作

- 在 [`notes/week2day1.html`](../../../notes/week2day1.html) 整理理論與五步練習，內容以 [Week 2 課程指南](../../../course/for_agents/AGENT_GUIDE_WEEK2.md#day-1-ai-sdlc-in-industry) 和 [Day 1 原文講義](../../../course/instructions/week2day1.md) 為主。
- 用 Diagram Design 的 `doc-inline` 架構圖呈現兩個工作目錄與共用的 Git 歷史。頁面內嵌圖、樣式與腳本，以系統字型顯示。窄螢幕可在圖內捲動，圖說也可獨立閱讀。
- 沿用 Day 5 的桌面與手機目錄、可複製指令及檢核表。把預期失敗的 checkout 獨立成一組指令。五步進度以本課專屬的瀏覽器儲存鍵保存。
- 以課程的《Lifecycles handout》補充五套流程對照表。用跨列標明實作、測試或營運的涵蓋範圍，並附 Google、OpenAI 和 Atlassian 的實務摘要與原始指南。
- 加入 Diagram Design 的 Loop 與 Swimlane 內嵌 SVG，為 Anthropic 的交接循環及 AWS 團隊核准合併各提供一張圖、獨立圖說和目錄入口。AWS 圖連到 Git worktree 練習。

## 驗收

- 在 Chrome 直接開啟本機檔案，離線驗證桌面與手機版面、鍵盤導覽、圖表捲動、複製與進度保存，另測試停用 JavaScript 時的閱讀體驗。
- 在暫存 repo 實際執行講義命令，驗證兩個 worktree 共用提交、同一分支的 checkout 限制、快轉合併及清理結果。
- 核對五套流程的名稱、跨列及 AWS 核准順序。在 320px 手機檢查表頭可讀、局部橫向捲動及停用 JavaScript 時的圖說，並複驗原有指令複製與進度保存。
- 從 repo 根目錄執行 `npm run check`。將驗收結果記入 [專案進度](../../STATUS.md)。
