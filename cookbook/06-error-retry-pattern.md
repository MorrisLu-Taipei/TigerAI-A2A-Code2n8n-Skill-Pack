# Cookbook 06 — 錯誤處理與重試模式

> 🌐 [English](06-error-retry-pattern.en.md) | **繁體中文**

## 使用情境
呼叫不穩定的外部 API（網路抖動、暫時 5xx），需要 retry；超過上限要通報人員。

---

## Sticky Note 內容

### 🌱 自然語言版（推薦）

**【中文】**

```text
有人 call 我的 webhook 時，我要去抓 https://flaky-api.example.com/data。

這個 API 不太穩定，所以：
  - 失敗時重試最多 3 次（中間等 1 秒、2 秒、4 秒）
  - 但只有伺服器錯誤（5xx）才重試；4xx 那種錯誤直接放棄不要硬撐
  - 三次都失敗 → Slack 通知 #ops-alert，同時寄信給 oncall@example.com

成功的話就把資料寫進 Google Sheet。

⚠️ 假設：oncall 信箱與 #ops-alert 已存在、Slack 與 Gmail credential 都設好了
```

**【English】**

```text
When someone calls my webhook, I fetch https://flaky-api.example.com/data.

This API is flaky, so:
  - On failure, retry up to 3 times (wait 1s, 2s, 4s in between)
  - Only retry on server errors (5xx); give up on 4xx errors
  - After 3 failures → notify Slack #ops-alert AND email oncall@example.com

On success, write the data into Google Sheets.

⚠️ Assumptions: oncall mailbox + #ops-alert exist; Slack and Gmail credentials configured.
```

<details>
<summary>📐 進階：DSL 嚴謹寫法</summary>

```markdown
## 需求：API 呼叫的 retry + 失敗通報

@trigger: webhook POST /trigger-sync
@step: 呼叫 API GET https://flaky-api.example.com/data
  - retry: 最多 3 次, 指數退避 (1s, 2s, 4s)
  - 5xx 才 retry，4xx 直接失敗
@step: 成功 → 寫入 Google Sheet
@step: 失敗（3 次後仍敗） → Slack #ops-alert + 通知 oncall@example.com
@on-error: 同上失敗路徑

@assume: API 5xx 為暫時性錯誤、4xx 為永久（如 401 不該 retry）
@assume: oncall@example.com 與 #ops-alert channel 已存在
@assume: Slack 與 Gmail credentials 皆已設定
```

</details>

---

## 預期 Layer 2

```
[Webhook]
   ↓
[HTTP Request]   ← 啟用節點內建 retry: 3, retryInterval=指數
   │ success                    │ continueOnFail
   ↓                            ↓
[Google Sheets: append]    [IF: $json.error?]
                                ↓ true
                           [Slack: #ops-alert]
                                ↓
                           [Gmail: oncall@]
```

| 節點 | 重點 |
|---|---|
| HTTP | `retry.enabled=true`, `maxTries=3`, `waitBetween=1000` (n8n 內建非指數，需 Code 補) |
| Code（替代方案） | 自寫 fetch + try/catch + `await new Promise(r=>setTimeout(r, 2**i*1000))` |
| IF | 檢查 `$json.error` 存在 |
| Slack / Gmail | 平行通知 |

> 進階：在工作流設定中指定以 **Error Trigger** 開頭的錯誤工作流，集中處理未被節點分支接住的執行失敗。API 重試仍由原工作流處理。[n8n 錯誤處理文件](https://docs.n8n.io/flow-logic/error-handling/)

### 排程工作流的無聲失敗與通知送達

- 依業務時區定義每個工作流的最遲成功時間和最小預期產出。由獨立排程檢查是否有漏跑、成功逾期，或執行成功但缺少預期產物。監控查詢失敗、分頁不足或執行資料缺失時，記為無法判定，另走監控故障通報。
- 以工作流 ID、檢查項目、預期執行時窗及通知通道組成事件鍵。送出前以持久儲存的唯一鍵原子認領並設定到期時間。更新狀態時須核對認領仍有效且識別碼相符。收到服務商接受請求的回應後，才標為已接受。傳送明確失敗時保留待重試狀態，設定有界重試。若認領逾時、送出結果不明或送出後狀態寫入失敗，優先用同一冪等鍵或服務商紀錄對帳。若通道同時不支援冪等去重與紀錄查詢，保留結果不明狀態，依可容忍的漏送或重送風險決定後續處理。
- 驗收時分別模擬漏跑、產物缺失、監控資料不完整、通知失敗，以及兩次排程重疊。加入第一次執行仍在傳送、認領已到期且第二次執行已接手的案例，確認舊認領無法覆蓋接手後的狀態。核對告警分類、重試、去重及結果不明時的處理。在目標部署確認執行資料可用，並核對服務商接受回應。若有實際收件要求，另行驗收。

設計參考來自公開範本的靜態研讀。[範本 22417](https://n8n.io/workflows/22417) · [範本 22420](https://n8n.io/workflows/22420) · [範本 23658](https://n8n.io/workflows/23658) · [範本 24084](https://n8n.io/workflows/24084)

### 外部入口與非同步流程的六個設計缺口（2026-12-13 期靜態研讀）

以下六項在 2026-12-13 期清單的 201 筆範本（本週建立 121 筆、舊範本補抓 80 筆）靜態研讀中重複出現，是缺口或可重用做法。**依據只引範本編號與官方連結，沒有複製範本內容；範本為靜態已讀，目標實例未實測**，套用前須在自己的 n8n 實例驗證。官方節點文件：[Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)、[Respond to Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/)、[Wait](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait/)、[Crypto](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.crypto/)。

1. **Webhook 簽章驗證**：用原始 body（Webhook 節點開啟 Raw Body）計算 HMAC，以常數時間比對，加時間窗防重放，失敗回 401；密鑰放 credential 或密鑰管理，不寫進節點。靜態讀到的完整做法只有 [#24604](https://n8n.io/workflows/24604)（四項要件都有）。部分做法的常見缺口：密鑰放在 Set 節點的設定欄位，與「不寫進節點」相牴觸；以 `includes` 或字串相等比對，不是常數時間；缺時間窗。反例：以 `JSON.stringify` 重新序列化的 body 計算 HMAC、以 `===` 比對、沒有時間窗，驗簽失敗只在後續 IF 被過濾而不回 401。另有 4 個範本靜態未見驗簽。
2. **輪詢要有次數與逾時上限**：每個輪詢迴圈都設最大次數與總期限，終態（成功、失敗、逾時）分流；逾時視為「未知」並通知，不當成功或失敗。重送提交前先以工作 ID 查詢，避免重複計費。有上限：[#22332](https://n8n.io/workflows/22332)、[#24698](https://n8n.io/workflows/24698)、[#24721](https://n8n.io/workflows/24721)、[#24676](https://n8n.io/workflows/24676)、[#24730](https://n8n.io/workflows/24730)；另有 1 個範本靜態未見次數上限。
3. **先回應再處理，加去重鎖與失敗佇列**：驗簽 → 以唯一鍵寫入持久化的處理鎖 → 回 200 → 處理 → 更新狀態；失敗進失敗佇列並以退避重播，設上限隔離，另以排程回收卡住的鎖。做法見 [#24604](https://n8n.io/workflows/24604)（先回 200 再處理，有持久化認領、DLQ、退避與回收）；有範本有持久化認領、DLQ 與退避，但回應排在轉送之後，並非先回應；也有只做事件去重與告警登記、未見失敗佇列的部分做法。注意三點：回覆先於持久化會遺失事件；外部已完成但本地標記失敗會重送，故下游要有冪等鍵；失敗佇列可能留存敏感內容，要設保留期限。
4. **亂序事件只套用較新版本**：事件帶版本號或事件時間，只在比已存版本新時寫入，同版或較舊者略過並回成功碼，避免重送使資料倒退。參考 [#24739](https://n8n.io/workflows/24739)；亂序導致誤刪是要防範的風險；核准綁資料版本見 [#24083](https://n8n.io/workflows/24083)、[#24128](https://n8n.io/workflows/24128)、[#24674](https://n8n.io/workflows/24674)。
5. **費用上限，以及預覽加核准**：呼叫付費 API 前先設單次與每日上限或預算閘門，命中上限時標「未檢查」，不要標成否。不可逆或對外的動作先預覽、經人工核准再套用，套用後驗證。上限做法：[#22332](https://n8n.io/workflows/22332)、[#23680](https://n8n.io/workflows/23680)、[#24663](https://n8n.io/workflows/24663)、[#24593](https://n8n.io/workflows/24593)、[#24767](https://n8n.io/workflows/24767)、[#24721](https://n8n.io/workflows/24721)、[#24787](https://n8n.io/workflows/24787)；另有 2 個範本靜態未見費用限流。預覽與核准：[#24667](https://n8n.io/workflows/24667)、[#24751](https://n8n.io/workflows/24751)、[#24781](https://n8n.io/workflows/24781)、[#22322](https://n8n.io/workflows/22322)、[#22356](https://n8n.io/workflows/22356)。
6. **Sheet 讀改寫的併發**：Google Sheets 讀後寫不是原子操作，併發 webhook 可能重複計數、重複寄信或查重失效（靜態研讀中有 3 個範本屬此類；Data Table 競態另見 [#24739](https://n8n.io/workflows/24739)）。以單一寫入者序列化更新（例如只追加事件列，再由單一流程彙整），或使用支援原子條件更新的儲存層，把版本比對與寫入放在同一個操作；查重用唯一鍵。寫入前重讀 revision／版本欄（[#24674](https://n8n.io/workflows/24674)、[#22385](https://n8n.io/workflows/22385)）只能縮小競態窗口，比較與更新若是分開的請求，兩個執行仍可能先後覆寫。

錯誤處理、重試與通知送達的基本做法仍以本篇上方各節為準，這裡只補入口與非同步流程的缺口。

### 人工核准與外部寫入（2026-12-20 期靜態研讀）

以下三項來自 2026-12-20 期清單與 12/13 期末補查的範本。**靜態研讀、未匯入、未實機驗證**，套用前須在自己的 n8n 實例驗證。

1. **核准後重讀再動作**：等待期間來源資料可能已變。核准後重讀與本次提案有關的資料，若已變更，保留草稿或重新送審（參考 [#25205](https://n8n.io/workflows/25205)、[#24893](https://n8n.io/workflows/24893)）。把核准綁定提案版本，外部操作前原子認領該次核准（參考 [#24860](https://n8n.io/workflows/24860)）。排程動作前重讀狀態、送出成功才推進階段的做法見 [#25246](https://n8n.io/workflows/25246)、[#25394](https://n8n.io/workflows/25394)。
2. **先記寫入意圖，回應遺失先對帳**：呼叫外部系統前先持久化寫入意圖，逾時或結果不明時用穩定鍵對帳。若查詢失敗、結果不完整或資料仍可能延遲可見，保留「不確定」；只有可靠確認未寫入，或可用同一冪等鍵安全重試時，才自動重送。[#25350](https://n8n.io/workflows/25350) 示範流程結構，其查詢僅涵蓋最多 100 筆，未命中不代表未寫入。補寫前回查另見 [#25173](https://n8n.io/workflows/25173)、[#25241](https://n8n.io/workflows/25241)。
3. **匯入後實際檢查核准節點**：範本名稱或說明寫「經核准」不代表閘門已設定好。有 3 個範本的公開 JSON 中，包括決策節點在內的所有 Gmail 節點參數都是空的，無法判定是原本未設定或公開資料缺漏。若使用 Gmail 核准，啟用前確認已設定 Send and Wait for Response（傳送並等候回覆）；不論採用哪種可驗證的核准機制，都在測試環境分別驗證核准、拒絕、逾時，只有有效核准能進入外部寫入。

### 付費、對外動作與匯入後檢查（2026-12-27 期靜態研讀）

以下項目來自 2026-12-27 期的 18 筆範本與 12/20 期末補查新增的 17 筆。**只做靜態研讀，未匯入、未在實例測試。**本期有同作者、骨架近乎相同的範本群，數字不代表整體範本。套用前須在自己的 n8n 實例驗證。相關護欄：[`spec/security-guardrails.md`](../spec/security-guardrails.md) 2.2、2.8、2.11。

1. **付費或對外動作：預設預覽，順序為報價、上限、核准、冪等金鑰。**交付時以預覽或試跑為預設，真正寫入或寄送預設關閉，由人切換（有範本的 `dryRun` 預設開啟，付費呼叫前先檢查設定；[#25308](https://n8n.io/workflows/25308)：未設 `sendToClients` 時客戶信改寄事務所，寫入與寄送節點匯入時停用）。呼叫付費 API 時，先取免費報價，與花費上限比對（含數量與請求一致），要求逾時即作廢的核准，最後帶冪等金鑰呼叫（[#26450](https://n8n.io/workflows/26450)）。金鑰要供應商支援才有用，只在請求帶 header 不代表安全；會重試的寫入或寄送步驟若沒有去重鍵，可能重複執行。[#26387](https://n8n.io/workflows/26387) 的付費撥號節點 `Post a $1 call` 帶 `idempotencyKey` 且未設重試；但它 17 個重試節點中的 Gmail 寄送、行事曆新增、資料表新增沒有去重鍵，重試可能重複（靜態觀察，未實測）。
2. **「草稿加通知加 HTTP 202」不是核准。**有 4 個範本的「人工核准」是 Gmail 草稿、Slack 通知與 202 回應；公開 JSON 未見等候或恢復的核准節點，外部審核與提案綁定未驗證。要「核准後才執行」，用 Send and Wait 並設時限（[#26450](https://n8n.io/workflows/26450)、[#26387](https://n8n.io/workflows/26387)），並套用上一節的重讀與認領。若刻意採離線核准，要寫明，並另外建好恢復端。
3. **LLM 草稿外送前做機器檢核。**[#24775](https://n8n.io/workflows/24775) 要求每個發票編號與金額必須原文出現在草稿，比對禁用詞，任一草稿失敗就整批不寄並通知人。便宜的確定性規則排在模型之前（[#25588](https://n8n.io/workflows/25588)），政策上限覆蓋模型建議（有範本如此）。這類檢核只抓格式與用語，抓不到內容是否正確，高影響訊息仍保留人工核准。
4. **寫回來源系統時，不要觸發自己。**工作流寫入的系統，其變更事件又是它的觸發來源（例如 CRM 的 webhook）時，寫入前先在帳本記下決定值與 `applying` 狀態，讓寫入引發的事件比對後相等、不開新案（[#24863](https://n8n.io/workflows/24863)）。寫入失敗會停在 `applying`，需由排程清掃處理。這是單一範本的證據。
5. **核准帳本與認領。**用條件更新（key 加 `status = pending`）讓晚到的答覆不生效，最終寫入前重讀案件與來源紀錄，比對關鍵欄位（[#24863](https://n8n.io/workflows/24863)）。先寫意圖，寫入失敗就不執行動作（[#25600](https://n8n.io/workflows/25600)）。先寫認領、等待、再讀回比對（[#25588](https://n8n.io/workflows/25588)）不是原子操作，只能縮小重疊窗口。要嚴格只做一次，用單一寫入者，或能在同一個操作內比較並更新的儲存層。條件更新是否原子取決於儲存層，本研讀未驗證。另外，#24863 的 `status = pending` 條件只用在答覆寫回與升級狀態儲存兩個節點，最終的 `applying` 寫入只以 key 過濾，不是條件更新。
6. **預設拒絕。**空的允許清單必須拒絕：[#26450](https://n8n.io/workflows/26450) 拒絕；另有範本空清單時，該清單檢查會放行，其他存取控制未驗證。用空清單與不在清單的 ID 各測一次。LLM 工具的網址固定協定與主機，只讓模型填受限參數。該範本的 `Read a Docs Page` 整個網址取自 `$fromAI`，提示中被植入的文字可能影響請求目的地；[#25822](https://n8n.io/workflows/25822) 與另 2 個範本的主機是固定的。
7. **匯入後檢查入口連到什麼，以及說明與節點是否相符。**2026-12-27 期的 12 個 Webhook 節點分布在 10 個範本：讀得到參數的 9 個範本、11 個節點未見內建驗證（JSON 中沒有 `authentication` 參數，等於預設 none）；另有 1 個範本的 1 個節點參數空白，無法確認。驗證也可能在後續節點或部署層，這裡看不到。每個 Webhook 與 Form 入口都確認驗證或簽章，並列出後面接的付費、對外或寫入節點，尤其是金流與寫入（自製的權杖或簽章比對也要檢查強度）。再比對外層標題說明與內層節點：有範本的標題或說明提到的服務與觸發方式，和可見節點不同，不足以佐證外層說明；也可能有範本的節點參數幾乎全空，無法確認任何網址、提示詞或驗證設定。以內層 JSON 為準，參數為空時，不要把說明宣稱的控制當成已設定。

---

## 預期 Layer 3

```markdown
### 🤖 AI 實作說明 — Retry + 失敗通報

**節點選型**
- HTTP 節點原生 retry：簡單但不支援指數退避
- 若需嚴格指數退避，改用 `code` 節點手寫（範例已附）
- 失敗通報走 Slack + Gmail 雙通道，避免單點失誤

**所需 Credentials**
- [ ] Google Sheets OAuth2
- [ ] Slack OAuth2
- [ ] Gmail OAuth2

**前提假設**
- API 5xx 為暫時性、4xx 為永久（如 401 不該 retry）
- oncall 信箱與 Slack channel 已設定

**測試建議**
1. 模擬 API 回 500 三次 → 驗證 retry 觸發
2. 模擬 API 持續 500 → 驗證 Slack + Gmail 都收到
3. 模擬 API 回 401 → 驗證**沒有** retry，直接走失敗

**已知限制**
- n8n 原生 retry 為固定間隔，非指數（已在 layer 2 註明替代方案）
- 失敗通報本身若失敗（Slack down）無 fallback

**對應使用者需求**
- @trigger → Webhook
- @step (retry) → HTTP retry config
- @step (成功) → Google Sheets
- @step (失敗) → Slack + Gmail
- @on-error 與失敗分支共用同一條 fallback 路徑
```
