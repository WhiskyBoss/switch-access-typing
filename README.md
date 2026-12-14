# 開關輸入打字 Switch Access Typing

單一開關逐列／逐格掃描輸入法示範：bigram 語言模型下一字預測、掃描成本量化（步數／字）、以重排不等式做頻率佈局最佳化並與原始佈局、預測版模擬對照。

- 單一自包含 `index.html`，零外部相依，zh-Hant 介面。
- 核心邏輯經 `window.__app` 暴露（predict / optimizeLayout / expectedCost / simulateTyping）。

## 免責聲明
非營利教育用途。語料、字頻與成本模型為示意／教學模型，不代表輔具產品效能，亦不構成醫療或復健建議。
