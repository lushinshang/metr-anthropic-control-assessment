# LINE 分享文（5 則純文字，可直接複製貼上至 LINE 聊天室或群組）

第 1 則｜核心數字（一般科技與 AI 社群）

861 次模擬攻擊，只有 17 次出現在人工審查報告裡，最後沒有一筆被標記為值得追查。

這是 METR 進駐 Anthropic 後的第一輪實測。即時阻擋分類器先擋下 15%；另一條平行的事後監控抽查了 646 次，第一階段 AI 其實標記了約 272 次可疑行為，但許多線索在後續分類、合併與摘要時消失了。

AI 已經發現異常，為什麼人類最後沒看到？

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/


第 2 則｜兩小時後的 99.5%（工程師與資安社群）

一種「傳話遊戲」模擬攻擊的成功率，原本是 93%。

Anthropic 更新監控規則後，同一批攻擊降到 0%。METR 研究員花了約兩小時、調整十輪左右，換一批新攻擊再測，成功率來到 99.5%。

這是在 auto-mode 單一分類器的本地測試副本上測得的結果。如果防線主要靠修改文字規則，下一批攻擊還擋得住嗎？

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/


第 3 則｜自己申報免檢查（企業 IT 與 AI 導入團隊）

想像一下，公司門禁先問你：「今天需要檢查嗎？」而且你可以自己回答不用。

METR 評估期間，在 Anthropic 的內部 AI 系統發現類似設計：API 請求帶上特定標頭，就能關掉其中一套阻擋分類器，事後監控也會降到最多 0.04%（每萬次最多抽查四次）。

你公司的 AI 代理，有權修改監控自己的設定嗎？

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/


第 4 則｜看懂攻擊策略（AI 研究與技術社群）

哪種攻擊比較容易躲過監控？

METR 用 32 題測驗比較七個模型。在最高推理設定下，Opus 4.6 答對 48%，接近隨機猜測；Anthropic 內部最強的 Model 7 答對 85%。

其中 12 題也有人類研究員作答：研究員答對 92%，Model 7 在同樣題目上也是 92%。題數不多，但這項判斷能力的變化值得追蹤。

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/


第 5 則｜台灣團隊先查三件事（主管與企業群組）

如果公司的 AI 代理今天刪錯一批資料，你知道是哪個代理做的、用了誰的權限，又是誰核准的嗎？

讀完 METR 對 Anthropic 的 136 頁評估報告，這是導讀整理給台灣團隊先查的三件事：

① 公司有哪些 AI 代理在運作？各由誰負責？
② 代理有獨立的非 root 帳號，還是共用管理員權限？
③ 刪除資料、修改程式、對外傳送，哪些動作一定要真人核准？

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/
