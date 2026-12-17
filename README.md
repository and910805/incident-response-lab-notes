# 資安學習筆記｜Cybersecurity Field Notes

從系統強化、Windows 鑑識到雲端事件調查。每篇筆記都回答三個問題：**先查什麼、證據支持什麼、還不能下什麼結論。**

> [!NOTE]
> 這裡收錄課堂筆記的公開去識別版本。舊版 HackMD 保留原狀。此 repo 不同步原始日誌、投影片、帳號、金鑰、真實位址或受限附件。

## 從這裡開始

| 分類 | 內容 | 適合什麼時候看 |
| :--- | :--- | :--- |
| 🧱 系統防禦 | [系統安全強化與 AD 分層](notes/01-system-hardening.md) | 要做組態稽核、設計管理隔離 |
| 🧭 調查方法 | [駭侵路徑分析](notes/02-investigation-method.md) · [事件應處生命週期](notes/03-incident-response.md) | 收到告警，還不知道該先做什麼 |
| 🪟 Windows 鑑識 | [防火牆、Web 與 Windows 日誌判讀](notes/04-log-analysis.md) · [Windows 多主機演練](labs/01-windows-multi-host.md) | 要把登入、程序、共用檔案與票證對在一起 |
| ☁️ 雲端鑑識 | [雲端事件調查與共同責任](notes/05-cloud-investigation.md) · [S3 下載站 500 演練](labs/02-s3-download-outage.md) | 要從應用錯誤回查雲端與部署紀錄 |
| 🎓 證照與準備 | [CEH v13 筆試心得](certifications/ceh-v13-experience.md) · [CEH Practical／Master 心得](certifications/ceh-practical-experience.md) · [CEH v13 複習筆記](certifications/ceh-v13-study-notes.md) · [RHCSA 系統管理筆記](certifications/rhcsa-study-notes.md) | 證照經驗、準備方法，以及 Linux 管理核心能力 |
| 🔬 研究與工具 | [專案摘要與原始碼](projects/README.md) | 想看日誌鑑識、弱點報表和強化學習實作 |
| 🧩 練習筆記 | [picoCTF 鑑識與文件檢查](labs/03-picoctf-forensics.md) | 練習檔案辨識、資料遮蔽與封包證據 |
| 🧰 實用工具 | [事件證據欄位與報告模板](reference/evidence-worksheet.md) · [公開案例判讀檢查表](reference/public-case-reading.md) | 要做時間軸、交接或寫報告 |

## 依原課程瀏覽

1. 早期課程：組態強化 → 路徑分析 → Windows 事件鑑識演練。
2. 12/16 課程：應處概論 → 日誌分析 → 雲端安全 → S3 實機調查。

下一篇可依內容放到 **notes**（概念）、**labs**（演練）、**certifications**（證照與複習）、**projects**（研究與工具）或 **reference**（查表與模板）；不用把所有內容都塞在首頁。
