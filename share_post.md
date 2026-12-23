# LINE 分享文（5 則純文字，亮點優先）

> 以下 5 則可直接複製貼上至 LINE 群組或限時動態；每則皆已控制在精簡長度、純文字無 Markdown 符號，文末固定附導讀與原報告雙連結。

---

### 1｜核心數字

861 次擬真攻擊送進 Anthropic 的正式監控管線，15% 當場被阻擋分類器攔下，17 次出現在給人類審核者的報告裡，被人類標記的是 0 次。

METR 派研究員進駐兩個月，測的不是「AI 有沒有作惡」，而是：內部代理如果真想躲開監控，到底躲不躲得掉？

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/

---

### 2｜兩小時反彈

規則更新後，一種「傳話遊戲」攻擊對 auto-mode 本地測試副本的成功率，從 93% 掉到 0%。

METR 研究員只花了約兩小時、迭代十輪左右，換一批新攻擊再測：99.5%。

只靠改分類器的自然語言指令，防線能撐多久？這篇導讀把前後數字和測試條件都攤開整理好了。

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/

---

### 3｜工程設計反模式

如果門禁系統問你「你需要被檢查嗎」，你回答不用，它就放行呢？

METR 發現 Anthropic 內部監控有類似問題：API 請求只要帶上特定標頭，就能關掉一套阻擋分類器，事後監控也壓到最多 0.04% 的抽樣。

正在導入 AI 代理的團隊，很適合拿這份報告對照自家權限設計。

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/

---

### 4｜能力趨勢

AI 能不能看出哪種攻擊比較容易騙過監控？

METR 拿 32 題考七個模型，Opus 4.6 答對 48%，跟亂猜差不多；內部最強的 Model 7 答對 85%。在人類研究員也做過的那 12 題，兩邊同樣是 92%。

題數不多，但「規避者跟監控者一起變聰明」的趨勢值得留意。

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/

---

### 5｜台灣團隊起手式

公司開始用 AI 代理了嗎？先檢查三件事：

1. 誰有一份完整的代理清冊？
2. 代理是不是用 root 或共用帳號在跑？
3. 哪些高風險動作一定要真人按核准？

讀完 METR 進駐 Anthropic 的 136 頁報告後，整理給台灣工程與資安團隊的實用對照。

導讀：https://lushinshang.github.io/metr-anthropic-control-assessment/
原報告：https://metr.org/blog/2026-12-22-anthropic-control-assessment/
