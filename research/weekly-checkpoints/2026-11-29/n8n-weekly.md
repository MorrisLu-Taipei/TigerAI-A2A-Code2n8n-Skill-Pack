# n8n 技術週報｜2026-11-29

報導期間：11 月 23–29 日（臺北時間）

![n8n 技術週報圖卡：本週修補版本和升級評估流程](n8n-weekly-card.png)

## Security Patch

**使用 2.49 穩定版的團隊，優先核對目前版本。** 本週四則官方公告中，2.49 線的最低修補版本分別是 expression sandbox **2.49.2**、Chroma Vector Store **2.49.0**、WebSocket 資源耗盡和執行資料遮蔽 **2.49.7**。在這條版本線，**2.49.8** 可作為本週的升級評估目標。 [Expression sandbox](https://github.com/n8n-io/n8n/security/advisories/GHSA-w6f8-8qh4-h3j4) · [Chroma](https://github.com/n8n-io/n8n/security/advisories/GHSA-g45f-rmpv-24vc) · [WebSocket](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3cc-p7wp-f2x7) · [資料遮蔽](https://github.com/n8n-io/n8n/security/advisories/GHSA-rqx8-m8xf-23ff) · [2.49.8](https://github.com/n8n-io/n8n/releases/tag/n8n%402.49.8)

WebSocket 公告也列出 **1.123.102**。WebSocket 與資料遮蔽兩則公告都列出 **2.50.2 Beta** 和 **3.4.1 預發版**。使用 `-pc` 映像時，請核對 expression sandbox 公告列出的對應標籤。 [WebSocket](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3cc-p7wp-f2x7) · [資料遮蔽](https://github.com/n8n-io/n8n/security/advisories/GHSA-rqx8-m8xf-23ff) · [映像修補公告](https://github.com/n8n-io/n8n/security/advisories/GHSA-w6f8-8qh4-h3j4)

## Workflow 設計

- **寄件標籤列印**：PDF 可用 binary 在節點間傳遞。下載重試與列印失敗通知分開處理。採用供應商冪等鍵之前，確認業務上一張訂單是否可能有多張標籤。 [範本 #23628](https://n8n.io/workflows/23628/)
- **GitHub workflow 備份**：先讀取舊檔，內容有變更才提交。把找不到檔案與權限、連線等錯誤分流，只有確認缺檔才建立檔案。 [範本 #23583](https://n8n.io/workflows/23583/)

兩個案例均來自靜態閱讀，尚未匯入實測。

## 版本與 Skill Set

**2.50.0 Beta** 加入 Assistant 與 MCP 的 Skill 來源支援，並預設啟用可持久保存游標的輪詢觸發器。**2.50.3 Beta** 在同一活動紀錄呈現 Agent 思考和工具呼叫。依賴輪詢游標的流程，升級評估應包含重啟續跑及重複投遞測試。 [2.50.0](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.0) · [2.50.3](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.3)

Skill Pack 的版本指引本週補入按版本線、安裝方式與映像標籤判斷修補門檻的方法，以及使用版本比較資料補查發行紀錄時的證據限制。
