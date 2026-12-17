# 研究、教學與實作專案

[回筆記總目錄](../README.md)

這頁連回原始專案，讓**課堂筆記**、**防禦工具**、**教學工具**與**演算法實驗**分開。每個專案只列目前能在原 repo 核對到的用途。

## 數位鑑識與事件應處

### [EventLens](https://github.com/and910805/eventlens)
本機 Windows 事件記錄檢視與關聯工具。把登入、網路、檔案共用等訊號放在同一條時間軸，讓調查者能從事件回頭追查來源，並保留紀錄出處。原始碼與下載版的整合能力可能不同，使用時看各版本說明。

## 弱點管理與資料視覺化

### [Nessus Vulnerability Dashboard](https://github.com/and910805/Nessus-Vulnerability-Dashboard)
把 Nessus 匯出資料整理成一致欄位，觀察弱點分布、CVE 和掃描趨勢。適合從「掃到哪些弱點」往「修補後是否下降」做週期比較。這裡介紹離線報表用途，不當作正式環境部署建議。

### [NessusToReportExcel](https://github.com/and910805/NessusToReportExcel)
把 Nessus CSV 轉成可追蹤的 Excel 格式：可以從弱點找受影響主機，也可以從主機看要修的項目。與 Dashboard 分工：前者做日常派工與追蹤，後者看整體分布與變化。

## 教學與複習工具

### [CEH-robot](https://github.com/and910805/CEH-robot)
用 LINE、Google Sheets 與 Apps Script 串起出題、作答、錯題回顧，也可產生 Google Forms 小測驗。原始專案示範如何自行部署，不提供代管服務或官方考題；練習素材請使用自編或有權使用的內容。設計背景可見 [CEH v13 筆試心得](../certifications/ceh-v13-experience.md)。

## 演算法與學習實驗

### [Reinforcement Playground](https://github.com/and910805/reinforcement-playground)
以貪食蛇做教學實驗，觀察 DQN 和 DDQN 在訓練中的策略與表現；適合用來理解強化學習的狀態、動作與獎勵。它是可重作的學習專案，並非資安偵測成效或正式論文。
