# 資安學習筆記｜Cybersecurity Field Notes

**從系統強化、Windows 事件鑑識，到雲端資安事件調查。**<br>
*Defensive notes on system hardening, Windows forensics and cloud incident investigation. Written in Traditional Chinese.*

這裡整理我的課堂筆記、實機演練、證照準備與研究工具。尤其是事件調查，我會把 **怎麼查、看到什麼、能下什麼結論** 分開寫，讓讀者不只看結果，也能沿著證據走一遍。

> [!NOTE]
> **以下案例皆為課堂演練。** 公開版保留調查推理、相對時間軸、重畫的架構圖與原創例子，不收錄原始日誌、考場帳密、個資與受限教材。HackMD 原文未移動。

## 先讀一場調查演練

**下載站突然連續回傳 HTTP 500，怎麼判斷是哪裡出了問題？**

在這場去識別化的課堂演練裡，我對照 CloudTrail 和部署紀錄，查出 S3 物件遭到覆寫，接著追查哪些讀取請求失敗。至於檔案是否曾經外流，還需要其他證據才能判斷。

[跟著時間軸讀完 S3 案例](labs/02-s3-download-outage.md) · [用證據工作表整理你的判斷](reference/evidence-worksheet.md) · [改看 Windows 多主機案例](labs/01-windows-multi-host.md)

## 目錄

| 章節 | Section |
| :--- | :--- |
| [調查流程](#調查流程) | From evidence to incident review |
| [演練與真實事件](#演練與真實事件) | Exercises vs. real incidents |
| [代表案例](#代表案例) | Featured cases |
| [閱讀路線](#閱讀路線) | Reading paths |
| [完整章節](#完整章節) | All notes |
| [研究與工具](#研究與工具) | Research and tools |
| [我怎麼整理這份筆記](#我怎麼整理這份筆記) | How these notes are written |

## 調查流程

從一則告警走到事件檢討，中間最常卡住的是證據夠不夠支持結論。不夠時，先記下缺口，再回到時間軸補查。

```mermaid
flowchart TD
    A["告警或異常<br/>Alert"] --> B["保全證據<br/>Preserve evidence"]
    B --> C["建立時間軸<br/>Build timeline"]
    C --> D["關聯不同來源<br/>Correlate sources"]
    D --> E{"證據足以支持結論？<br/>Enough evidence?"}
    E -->|"否 No"| F["記錄缺口與待驗證項目<br/>Record gaps"]
    F --> C
    E -->|"是 Yes"| G["界定影響範圍<br/>Scope impact"]
    G --> H["圍堵與復原<br/>Contain and recover"]
    A -.->|"急迫時先行 If urgent"| H
    H --> I["驗收<br/>Verify"]
    I --> J["事件檢討<br/>Incident review"]
```

這是示意流程，不是某一起事件的紀錄。圍堵不必等所有結論確定；隔離和採證怎麼取捨，見 [資安事件應處生命週期](notes/03-incident-response.md)。

## 演練與真實事件

| | 課堂演練 Exercise | 真實事件 Real incident |
| :--- | :--- | :--- |
| **在這份筆記裡** | 「代表案例」的兩則調查 | 不發布未公開的真實事故；判讀已公開的案例時，用 [公開案例判讀檢查表](reference/public-case-reading.md) |
| **適合拿來** | 練習查證順序、關聯欄位與結論寫法 | 比對公開來源寫明的時間、受影響服務與停機範圍 |
| **不能拿來** | 推論任何真實組織曾經受害，或當成事故統計 | 用演練的結論，補上公開來源沒有寫的細節 |

## 代表案例

以下兩則都是去識別化的課堂演練，文中的「事件」指演練情境。

### ① 下載站突然一排 500：是網站壞了，還是檔案讀不到？

從 CloudTrail 找出異常物件寫入，對照 **物件覆寫 → 讀取遭拒 → 下載站回傳 500**，再用防火牆、GitLab Job 和 Runner 紀錄界定異常工作的來源。案例把「被覆寫」、「觀測到讀取失敗」和「是否曾外流」分開，不用一個數字概括全部影響。

→ [閱讀 S3 下載服務事件：架構圖、時間軸、證據與復原方案](labs/02-s3-download-outage.md)

### ② 檔案主機告警：有共享權限檢查，就代表有人把檔案拿走嗎？

從目的端的登入與共享事件往回找來源工作站，再比對程序、服務、檔案建立與憑證稽核。同時保留兩個關鍵限制：**共用權限檢查不等於實際傳輸；本機日誌被清除後，當地缺紀錄也不等於事情沒發生。**

→ [閱讀 Windows 多主機鑑識：從檔案主機回查到身分服務](labs/01-windows-multi-host.md)

## 閱讀路線

**第一次練習時，可以依序完成這三步。**

1. 先讀 [S3 下載服務事件](labs/02-s3-download-outage.md)，看一個案例怎麼從現象查到結論。
2. 再讀 [駭侵路徑分析](notes/02-investigation-method.md)，了解時間軸和跨主機關聯怎麼做。
3. 最後打開 [證據工作表](reference/evidence-worksheet.md)，用自己的練習題填一次。

**已經有明確目標，就從這裡挑：**

| 如果你想看… | 建議順序 |
| :--- | :--- |
| 一個完整的事件調查演練 | [S3 下載服務事件](labs/02-s3-download-outage.md) → [證據工作表](reference/evidence-worksheet.md) |
| Windows Event Log 怎麼用在鑑識 | [欄位與 Event ID 判讀](notes/04-log-analysis.md) → [Windows 多主機演練](labs/01-windows-multi-host.md) |
| 防守基線與事件管理 | [系統安全強化](notes/01-system-hardening.md) → [駭侵路徑分析](notes/02-investigation-method.md) → [NIST 事件應處](notes/03-incident-response.md) |
| 準備 CEH 或 RHCSA | [CEH 筆試心得](certifications/ceh-v13-experience.md) → [CEH 複習筆記](certifications/ceh-v13-study-notes.md)／[CEH Practical](certifications/ceh-practical-experience.md)；Linux 另看 [RHCSA](certifications/rhcsa-study-notes.md) |
| 看實際做過的工具與專案 | [EventLens、Nessus 報表、LINE 複習工具與強化學習實驗](projects/README.md) |

## 完整章節

### 01｜課程筆記：防護、應處與日誌分析

| 章節 | 會讀到什麼 |
| :--- | :--- |
| [系統安全強化與 AD 分層](notes/01-system-hardening.md) | TWGCB 在 Windows／Linux 的落地、管理帳號分層、GPO 與組態驗收；哪些風險不是單機加固能解決的。 |
| [駭侵路徑分析](notes/02-investigation-method.md) | 從告警建立時間軸，核對身分、工作階段和跨主機連線；用 MITRE ATT&CK 當分類，不拿它代替證據。 |
| [資安事件應處生命週期](notes/03-incident-response.md) | NIST SP 800-61 Rev. 3、CSF 2.0 下的準備與應處、RS.MA／RS.AN 分工，以及隔離和採證的取捨。 |
| [防火牆、Web 與 Windows 日誌判讀](notes/04-log-analysis.md) | NAT 和 VPN 怎麼對、HTTP 成功不代表登入成功、4624／4625／5145 怎麼讀，附重寫的 XML 範例。 |
| [雲端事件調查與共同責任](notes/05-cloud-investigation.md) | IaaS／PaaS／SaaS 分工；管理、資料、身分與網路日誌各能回答哪一種問題。 |

### 02｜實作案例：把不同來源排進同一條時間軸

- **[Windows 多主機鑑識](labs/01-windows-multi-host.md)**：以 EVTX、KAPE、Timeline Explorer 串接工作站、檔案主機、網站主機與憑證服務。逐段標明確認了什麼和缺哪些欄位。
- **[S3 下載服務事件](labs/02-s3-download-outage.md)**：比對雲端稽核、下載站錯誤、NAT 和部署紀錄；整理圍堵、備份與還原驗收。
- **[picoCTF 鑑識複習](labs/03-picoctf-forensics.md)**：從副檔名、檔案結構、中繼資料、遮蔽與封包出發，練習怎麼判斷一份資料能證明什麼。

### 03｜證照與學習紀錄

| 筆記 | 內容 |
| :--- | :--- |
| [CEH v13 筆試心得](certifications/ceh-v13-experience.md) | 個人準備時間、怎麼整理錯題、LINE Bot 複習工具的設計想法，以及報名前容易忽略的事。 |
| [CEH Practical／Master 心得](certifications/ceh-practical-experience.md) | 實作前的練習節奏、遠端考場適應、監考流程和提交複核。 |
| [CEH v13 複習筆記](certifications/ceh-v13-study-notes.md) | 授權與風險、網路協定、身分、Web 安全、威脅情資與縱深防禦。 |
| [RHCSA 系統管理筆記](certifications/rhcsa-study-notes.md) | 用網路、套件、權限、排程、儲存和容器分類，重點是設定完如何驗、重開後是否仍生效。 |

### 04｜查表與報告模板

- [事件證據與報告工作表](reference/evidence-worksheet.md)：記下原始時間、來源、關聯欄位、結論和下一步，做時間軸或交接時可直接參照。
- [公開案例判讀檢查表](reference/public-case-reading.md)：分開記偵測與隔離時間、受影響服務與停機範圍，以及憑證「可能可用」和「確實被使用」的證據。

## 研究與工具

完整用途與原始碼連結在 [專案索引](projects/README.md)。這些專案留在各自 repo，這裡不複製或混放程式碼。

| 專案 | 要解決的事 |
| :--- | :--- |
| **EventLens** | 將 Windows 登入、檔案共享與網路事件放在同一個調查視圖，回溯線索來源。 |
| **Nessus Vulnerability Dashboard** | 整理掃描匯出，查看弱點、CVE 分布及不同掃描批次的變化。 |
| **NessusToReportExcel** | 把掃描結果轉成可以依主機或弱點分群的修補追蹤表。 |
| **CEH-robot** | 用 LINE、Google Sheets 與 Apps Script 做成可自行部署的複習工具，支援出題、錯題回顧與表單測驗。 |
| **Reinforcement Playground** | 用貪食蛇比較 DQN、DDQN 的策略學習，屬於演算法教學實驗。 |

## 我怎麼整理這份筆記

1. **先寫觀察，再寫判讀。** 一筆日誌代表一個可觀察的動作，不一定能證實實際操作者、意圖或最終影響。
2. **把證據缺口留下來。** 原始時區、事件來源與查無資料的範圍要記；不能查到的地方標為待驗證。
3. **從改善走到驗收。** 部署保護不是只貼規則；要查權限是否生效。備份也不是只看成功訊息；要在隔離環境實際還原。

> 本專案會隨可取得的資安筆記逐步補齊，這份索引不代表整個 HackMD 帳號的所有文章都已遷移。
