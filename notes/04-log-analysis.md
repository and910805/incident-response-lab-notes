# 04｜防火牆、Web 與 Windows 日誌判讀

[回目錄](../README.md) · [Windows 實作](../labs/01-windows-multi-host.md)

## 先看哪一層？

- **防火牆／VPN：** 找來源、目的、動作、NAT 前後欄位和時間。允許一條連線不代表應用登入成功；VPN 位址要對上配發工作階段。
- **Web Server：** 先看方法、路徑、狀態碼、來源與請求時間。200 也可能只是錯誤頁被成功送出；登入是否成功要查應用身分及會話紀錄。
- **Windows：** 查是哪台主機、哪個通道與事件提供者。Event ID 是事件類型；Event Record ID 是該通道的序號，不能在不同主機直接拿同序號相接。
- **主機與服務時鐘：** 留原值與時區，再正規化到同一基準。事件接收時間和來源發生時間可能不同。

| 記錄 | 看什麼 | 不等於 |
| :--- | :--- | :--- |
| Security 4624 / 4625 | 成功工作階段或登入失敗；查看登入類型、來源、帳號 | 真實操作者身分；Type 3 網路登入也不是 RDP 互動登入 |
| Security 5145 | 網路共用物件的存取權限檢查 | 檔案已建立或完整下載 |
| Security 4688／Sysmon 1 | 程序建立、父程序、時間與關聯欄位 | 程序內所有操作均已完成 |
| System 7045／Security 4697 | 安裝服務及其設定 | 服務已執行，或確定由它發出網路連線 |
| Sysmon 3／11 | 連線事件／檔案建立 | 對端已收到完整內容，或能確定檔案內容 |
| Security 1102 | 安全性稽核日誌遭清除 | 其他通道也被清除，或清除前沒有登入 |
| RasClient 20225 | 與 VPN 工作階段相關；看提供者和原始欄位並對伺服器紀錄 | 可單憑一筆端點紀錄確定登入人 |

## Windows 事件 XML 示意

下面是重新寫的精簡結構，沒有真實帳號、位址或時間。用它看欄位，不把它當原始證據。

~~~xml
<Event>
  <System>
    <Provider Name="Microsoft-Windows-Security-Auditing" />
    <EventID>4624</EventID>
    <Channel>Security</Channel>
    <Computer>LAB-HOST</Computer>
  </System>
  <EventData>
    <Data Name="LogonType">10</Data>
    <Data Name="TargetLogonId">[LAB-SESSION]</Data>
    <Data Name="IpAddress">[REDACTED]</Data>
  </EventData>
</Event>
~~~

用事件檢視器先篩 4624 和 4625，再去 XML 詳細資料看欄位。不要只保留命中的截圖；回頭對照鄰近事件、缺值與設定未啟用的通道。匯出時保留原始 EVTX 與分析副本。

參考：[Microsoft：事件 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) · [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
