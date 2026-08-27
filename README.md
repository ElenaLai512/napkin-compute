# 餐巾紙算力學 Napkin Compute

一個互動式學習網站，把 Stanford CS336（*Language Modeling from Scratch*, Spring 2025）前六講的核心概念，變成可以自己動手調參數的計算機和圖表。

靈感來自 YouTube 影片《[從零開始訓練一個大型語言模型｜Stanford 公開課｜上集](https://www.youtube.com/watch?v=XDy8topNXcc)》（頻道：Jim AI Notebook）。

## 內容涵蓋

- **6ND 公式**：訓練一個模型要跑幾天、花多少錢
- **Tokenization / BPE**：文字怎麼被切成 token（含逐步合併的互動示範）
- **顯存帳單**：混合精度 + Adam 訓練實際要吃多少 GB，以及 H100 的規格陷阱
- **架構趨同**：十個公開模型的正規化 / 位置編碼 / 激活函數選擇比較
- **Compute-bound vs Memory-bound**：Roofline 概念圖與 KV cache 大小計算機
- **Mixture-of-Experts**：總參數與單一 token 啟用算力的關係
- **GPU 剪刀差**：GPU 世代間算力與記憶體頻寬的成長落差
- 隨堂測驗（8 題，附解析）

## 技術

純前端、零依賴的單一 HTML 檔案：HTML + CSS + 原生 JavaScript，沒有建置流程、沒有後端、沒有資料庫。所有計算即時在瀏覽器裡完成。唯一的外部請求是 Google Fonts。

## 本機打開

直接用瀏覽器開啟 [`index.html`](index.html) 即可，不需要啟動任何伺服器。

## 免責聲明

內容是根據上述影片的章節架構與主題所做的延伸學習筆記，計算機與說明文字為根據 Stanford CS336 公開課程一般性知識重新整理、換算而成，並非影片逐字稿或官方教材。數字若與原始來源略有出入，請以官方課程資料為準。
