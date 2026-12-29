<p align="center">
  <img src="docs/project-mark.svg" width="72" height="72" alt="Cybersecurity Field Notes 標誌">
</p>

<!-- header:start -->
<h1 align="center">資安學習筆記<br><sup>Cybersecurity Field Notes</sup></h1>
<!-- header:end -->

<p align="center">
  這裡整理了系統強化、Windows 鑑識和雲端事件調查的學習筆記。<br>
  兩個調查案例都寫明證據支持到哪裡、哪些結論還不能下。
</p>

<p align="center">
  <a href="#閱讀路線"><strong>閱讀路線</strong></a> ·
  <a href="#目錄">目錄</a> ·
  <a href="#演練">演練</a> ·
  <a href="#查表與範本">查表與範本</a>
</p>

*Study notes in Traditional Chinese on system hardening, Windows forensics and cloud incident investigation, plus CEH and RHCSA preparation. The two investigation cases are anonymized classroom exercises, not real incidents. Each one separates what the logs show, what that supports, and what is still unproven.*

## 例子：下載站大量回傳 500，是網站壞了，還是檔案讀不到？

這是去識別化的課堂演練，不是真實事故。檔案放在 Amazon S3，查完之後，報告可以寫到哪裡？

| 看到什麼 | 能下什麼結論 | 還不能下結論 |
| :--- | :--- | :--- |
| 檔案先被加密覆寫；之後讀取同一個檔案遭拒，下載站回傳 500 | 500 可以用儲存端拒絕讀取來解釋，不能只當成網站當機 | 是誰覆寫的、權限怎麼拿到的 |
| 396 個檔案被覆寫，其中 313 個有讀取失敗的紀錄 | 下載服務受影響，也就是可用性受損 | 其餘 83 個檔案是否正常、資料有沒有外流 |
| Windows 端點在同一時段出現新服務和規律的對外連線 | 端點有可疑活動，兩者的關聯待驗證 | 連線是不是新服務發出的、有沒有傳出憑證 |

**第一次來，從這篇開始：[從下載站 500 追到雲端物件覆寫](labs/02-s3-download-outage.md)**。裡面有架構圖、時間軸、證據表和復原步驟。

Windows 案例也這樣寫：共用資料夾出現權限檢查，不等於檔案被拿走；本機日誌被清除後查不到紀錄，也不等於沒發生過。見 [Windows 多主機事件時間軸](labs/01-windows-multi-host.md)。

## 閱讀路線

- **想學怎麼查一起事件**：[S3 案例](labs/02-s3-download-outage.md) → [駭侵路徑分析](notes/02-investigation-method.md) → 拿自己的練習題填一次 [調查工作表](reference/evidence-worksheet.md)
- **工作上要顧 Windows 主機**：[日誌判讀](notes/04-log-analysis.md) → [Windows 案例](labs/01-windows-multi-host.md) → [系統安全強化](notes/01-system-hardening.md) → [事件應處](notes/03-incident-response.md)
- **準備 CEH 或 RHCSA**：[CEH 筆試心得](certifications/ceh-v13-experience.md) → [CEH 複習筆記](certifications/ceh-v13-study-notes.md) → [CEH Practical 心得](certifications/ceh-practical-experience.md)；Linux 讀 [RHCSA 筆記](certifications/rhcsa-study-notes.md)

## 目錄

### 課程筆記

1. [系統安全強化與 AD 分層](notes/01-system-hardening.md)：Windows 與 Linux 的安全基準（包括 TWGCB）怎麼套用、怎麼確認真的生效，高權限帳號為什麼不能到處登入。
2. [駭侵路徑分析](notes/02-investigation-method.md)：把一則告警查成可驗證事件的五個步驟，以及各攻擊階段容易誤判的地方。用 MITRE ATT&CK 分類行為，不拿它代替證據。
3. [資安事件應處生命週期](notes/03-incident-response.md)：依 NIST SP 800-61 Rev. 3 與 CSF 2.0 整理值班時要問的問題，比較隔離、停權和關機的代價。
4. [防火牆、Web 與 Windows 日誌判讀](notes/04-log-analysis.md)：4624、5145、1102 這類紀錄要看哪些欄位、不能證明什麼，附重寫的事件 XML。
5. [雲端安全：從共同責任到事件證據](notes/05-cloud-investigation.md)：IaaS、PaaS、SaaS 各由誰管什麼，懷疑金鑰遭人使用時先問哪三件事，每一層日誌答不了什麼問題。

### 演練

- [Windows 多主機事件時間軸](labs/01-windows-multi-host.md)：用 EVTX、KAPE 和 Timeline Explorer 比對檔案主機、管理工作站、網站主機和憑證服務，標出接得上和接不上的地方。
- [從下載站 500 追到雲端物件覆寫](labs/02-s3-download-outage.md)：上面 S3 案例的全文。從 CloudTrail 找出異常寫入，再用防火牆 NAT、GitLab Job 與 Runner 紀錄追到部署環境，最後寫到備份還原怎麼驗收。
- [picoCTF 鑑識與通用技巧複習](labs/03-picoctf-forensics.md)：怎麼認出檔案的真實格式、確認遮蔽的內容真的移除、說清楚封包紀錄的限制。沒有逐題解答。

### 證照準備

- [CEH v13 筆試心得](certifications/ceh-v13-experience.md)（2025/07 通過）：一到一個半月怎麼準備、錯題怎麼分類，以及報名姓名順序填錯的經驗。
- [CEH v13 複習筆記](certifications/ceh-v13-study-notes.md)：授權範圍、網路協定、身分、Web 安全和縱深防禦的重點，附自我測驗的問題。
- [CEH Practical／Master 心得](certifications/ceh-practical-experience.md)（2026/03 通過）：考前一週練什麼、遠端考場怎麼適應、提交前要複核什麼。
- [RHCSA 系統管理筆記](certifications/rhcsa-study-notes.md)：六類 Linux 管理工作各要練什麼、怎麼驗收、重開機後怎麼複核。

### 查表與範本

- [調查工作表](reference/evidence-worksheet.md)：一筆事件要記的六個欄位、事件摘要範本，以及交付前的檢查清單。
- [公開案例怎麼讀](reference/public-case-reading.md)：讀別人的事故報告時，分清偵測與隔離的時間、被入侵與被關停的系統、「能存取」與「已存取」。

### 相關專案

- [研究、教學與實作專案](projects/README.md)：EventLens、兩個 Nessus 報表工具、CEH 複習用的 LINE Bot，以及貪食蛇強化學習實驗。程式碼都在各自的 repo。

## 演練與真實事件

Windows 和 S3 兩篇是去識別化的課堂演練，文中的「事件」指演練情境，不是真實事故公告。主機以用途命名，架構圖重新畫過，時間只寫先後順序。這兩篇適合練習查證順序和結論寫法，不能用來推論哪個組織曾經受害，也不能當成事故統計。

這裡不發布未公開的真實事故，也不收錄原始日誌、考場帳密、個資和受限教材。讀已公開的事故報告時，請搭配 [公開案例怎麼讀](reference/public-case-reading.md)；報告沒寫的細節，不要拿演練的結論去補。

## 我怎麼整理這份筆記

收到告警後，先保全證據、排出時間軸、比對不同來源，再判斷證據夠不夠支持結論。整份筆記照四個原則寫：

1. **先寫看到什麼，再寫判讀。** 一筆日誌代表一個可觀察的動作，不一定能證明是誰做的、為什麼做、最後影響到什麼。
2. **缺的證據要寫出來。** 記下原始時區、紀錄來源和查無資料的範圍；還沒查到的標成「待驗證」，再回到時間軸補查。
3. **急迫時先止損。** 圍堵不必等所有結論確定。隔離和採證怎麼取捨，見 [資安事件應處生命週期](notes/03-incident-response.md)。
4. **改善要驗收才算完成。** 套了規則，要查權限是否真的生效；備份顯示成功，還要在隔離環境實際還原一次。

## 回報問題與授權

內容有錯、連結失效，或發現沒有遮乾淨的資訊，請開 [Issue](https://github.com/and910805/incident-response-lab-notes/issues) 指出檔案和段落；敏感內容本身不要貼進 Issue。這個 repo 目前沒有附授權條款，轉載或改作前請先詢問。
