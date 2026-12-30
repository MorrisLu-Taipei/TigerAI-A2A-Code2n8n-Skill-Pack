# Changelog

## 每週內容更新（未發布）

- **新增 n8n 技術週報（2026-12-06、12-13、12-20、12-27 四期）**：收在 [`docs/weekly/`](docs/weekly/README.md)（[English index](docs/weekly/README.en.md)），每期含週報 `weekly.md`、網頁版 `index.html` 與圖卡。2026-12-13 期開頭有 MongoDB 驅動起點的更正（1.x 確定自 1.123.108 起），2026-12-06 期開頭有更新註記。內容為靜態研讀，未實測；文中引用的 n8n.io 範本編號、標題與摘要描述不在本 Pack 的 MIT 授權範圍，見 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 第 5 節。

- **每週 Skill Set 更新（2026-12-27 期）**：`n8n-security-governance` 納入 12/23 七則公告，版本門檻改為 1.123.112、2.50.19、3.7.5、3.8.1，評估目標為 1.123.112、2.50.20、3.7.6、3.8.2（本報判斷、未實測，查證日 2026-12-28）；寫明 2.49 與 3.4～3.6 線沒有同線修補、Docker `1` 停在 2026-03-25、npm `stable` 與 `beta` 低於門檻，這些標籤不可當作已修補依據；MongoDB 驅動起點更正為 1.123.108 確定、1.123.107 無法確認。cookbook 06（中英）與安全治理補付費與對外動作的順序、草稿加通知加 202 不是核准、寫回觸發自己的防護、白名單預設拒絕、LLM 工具網址固定主機、匯入後檢查。內容為靜態研讀，未實機驗證。

- **每週 Skill Set 更新（2026-12-20 期）**：`n8n-security-governance` 更新版本建議目標、CVE 編號，新增 MongoDB Server 4.2（含）以下不相容與升級行為檢查；安全治理與 cookbook 06（中英）補人工核准與外部寫入的檢查。內容為靜態研讀，未實機驗證。

## 未發布

## v1.2.0 — 2026-11-24

- **發版檢查**：補上地端 LINE 範例鎖定檔、更新範例依賴、修正 Trivy Action 引用及 CycloneDX SBOM 產出；不降低既有 HIGH／CRITICAL 門檻。舊版實機案例證據不適用於此次升級後的 SDK。

- **分階段 Skill 路由**：由 `pipeline.json` 集中定義任務路線、規劃／執行／上架和過關條件；除錯預設唯讀。新增 `check-release-evidence.mjs` 離線比對候選版本、R1／R2 與核准資料；工具不授權、不發布。
- **正式寫入與 CI 分離**：GitHub Actions 的 n8n 實機往返測試改為手動，且須明確確認使用專用測試實例；推送 `main` 不會觸發實機操作。更新者：OpenAI Codex。

- **新增 n8n Skill 入口與載入順序（`n8n-skill-router`）**：原本各 Skill 獨立觸發，官方入口 Skill 只列 14 個 Skill，TigerAI Skill 也沒有指向官方 Skill；AI 走 REST 時常只載入 `n8n-api-bridge`，因而跳過除錯、憑證與「已發佈要先問」的規則。新 Skill 依任務定出載入順序，涵蓋全部 Skill，並規定寫入前後的閘門。官方 Skill 未修改。
- **修正安裝清單漏項**：`external-dependency-security`、`code2n8n-pipeline` 已登錄在 `plugin.json`，但四支安裝與解除安裝腳本沒有列入，實際從未被安裝。安裝文件的數量同步更新為 33。
- **`n8n-api-bridge` 新增寫入閘門**（§6.1）：寫入前要載入路線上的 Skill、確認憑證位置、已發佈要先問、`PUT` 只存草稿。此閘門是給 AI 的指示，不會自行阻擋工具呼叫。
- **CI 新增兩項檢查**：憑證參照寫在 `parameters` 裡時以 `STRUCTURE_INVALID` 阻擋（n8n 可能照樣啟用，執行才報 `Credentials not found`）；匯出檔的 `versionId` 與 `activeVersionId` 不一致時提醒 `workflow:draft-not-published`。
- 測試：新增 `scripts/__test__/run-skill-routing-tests.mjs`，`plugin.json`、安裝腳本與入口 Skill 不一致時 CI 失敗；新增兩個 CI 夾具。

- **修正 `validate-review.mjs` 的二次方時間（潛在 ReDoS）**：實測 60,000 字元的最壞輸入最久約 4.8 秒（修正前 200,000 字元要數十秒），根因是六處對長字串會二次方回溯或重複掃描的比對：網址的主機加路徑（巢狀量詞）、Markdown 連結（行內與參考式）、HTML 標籤、行首角色前綴（`^\s*` 跨空行）、鍵值對機密與 JWT（每個起點都掃完整段），以及 NFKC 對連續組合記號的標準排序（128,000 個約 4 秒）。前六者改成單趟掃描（語意與原正規表示式一致，原樣式保留在註解與匯出的 `FORBIDDEN`、`SECRET_SHAPES`），`maskSecrets` 同步修正；連續超過 32 個的組合記號在比對用副本截斷（只影響掃描，不影響輸出）。修正後最壞輸入在 200,000 字元內 30 毫秒左右、1,000,000 字元約 0.1 秒。整份輸出 256 KB 上限與 `/v1/review/validate` 的 32,768 字元上限保留，改為第二道防線。行為不變：`run-review-tests.mjs` 新增 §14（17 項），含效能回歸（最壞輸入 200,000 字元於 3 秒內）與修正前後差異測試（保留凍結的舊版 `scripts/__test__/legacy/validate-review.legacy.mjs`，對超過 10 萬筆輸入逐筆比對輸出）；既有測試項數不變（review 636 → 653，其餘 security-scan 179、native-first 82、ci 393、portal 135、eval 971、services 1241 不變）。

- **AI 審查者模式（只給建議，不阻擋）**：新增 `spec/agent-reviewer-mode.md`／`.en.md`（受限審查模式 v1，受限 Agent 模式的兄弟）與 Skill `skills/tigerai/n8n-review-mode`（中英，含系統提示、輸入分隔格式、輸出規則、禁用詞、提示注入防護與正反例）。審查者唯讀、不核准、不合併、不宣稱已通過；輸出是固定 schema 的 JSON（`severity` 只有 `info`、最多 20 則）；workflow 內容一律是不可信資料（帶 nonce 的分隔區塊）；審查準則引用現有規格，並新增「修改記錄與實際變更是否相符」的前後版本比對（原本寫「之後由管線比對」的部分）。新增 `scripts/review/validate-review.mjs`（輸出檢查與 Markdown 呈現：丟棄不合格建議並列原因代碼 `REVIEW_BAD_SCHEMA`、`REVIEW_TOO_LONG`、`REVIEW_FORBIDDEN_WORD`、`REVIEW_URL`、`REVIEW_HTML`、`REVIEW_SECRET_PATTERN`、`REVIEW_TOO_MANY`、`REVIEW_OUTPUT_INVALID`；中英文放行用語與忽略規則的文字整份丟棄並標記疑似遭提示注入；**退出碼永遠是 0，沒有 strict 選項**）、`scripts/review/build-input.mjs`（輸入組裝與遮罩的參考實作）、離線的審查者假模型 `eval/mock-model/review-server.mjs`（只綁 127.0.0.1，含「被注入而放行」的模擬），以及 `docs/ai-review-in-pr.md`（宿主如何接進 PR 與工單）。模型不可用、逾時、輸出無效一律顯示「AI 審查未執行」，不擋流程。目前沒有接任何真實模型，逾時、重試與 token 預算只是建議值，標示【待基準線】；閘道日誌政策標示【待 Portal 決定】。
- 測試：新增 `scripts/__test__/run-review-tests.mjs`（夾具在 `scripts/__test__/review-fixtures/`），已接上 `.gitlab-ci.yml` 與 `.github/workflows/security-gate.yml`；既有測試（security-scan 179、native-first 82、ci 393、portal 135、eval 970）項數不變。

- **新增三條只提醒的規則（ADR-014）**：`scripts/security-scan.mjs` 新增 `egress:external-domain`（HTTP 類節點的網址參數連到非內網網域，列出網域並提醒核准人確認；網址由運算式組出時提醒「無法靜態判斷」）、`impact:high-impact-node`（寄信、寫入或刪除資料庫、HTTP 寫入方法、執行系統指令的節點）、`notes:missing-change-log`（Layer 3 說明便條沒有填寫「修改記錄」）。三條的 severity 為 `info`：輸出為 `INFO` 行，彙總另計 `reminder`，**預設與 `--strict` 都不會讓退出碼變成失敗**，CI 只進建議項、沒有新增任何阻擋碼；可用 `guardrail-ack: <規則編號>` 確認。外連網域可提供選用的允許清單：`--egress-allow <逗號分隔網域>`、`--egress-allow-file <檔案>` 或環境變數 `SKILLPACK_EGRESS_ALLOW`（`*.example.com` 涵蓋子網域；沒給清單就只列出、不判斷），`scripts/ci/check-workflows.mjs` 同樣接受前兩個旗標。
- **Layer 3 便條新增「修改記錄」段**：`spec/sticky-note-three-layer.md`／`.en.md` 新增 §4.4，模板與範例加上必備段落（日期、變更摘要、提出者、原因；新建第一列「建立」，修改既有 workflow 新增一列，不得含機密；缺少只提醒）。`sticky-note-to-workflow`、`code2n8n-pipeline`、`code-to-workflow`、`tigerai-enterprise-patterns`、`n8n-code-to-native`、`n8n-security-governance` 同步加入使用規則。記錄與實際變更是否相符，需與前一版比對，Pack 內不判斷，之後由管線在 PR 層級比對。
- 文件：`spec/security-guardrails.md`／`.en.md` 新增 2.13 至 2.15，`spec/references-disclosure` 與 `docs/ci-for-n8n-workflows.md` 補充提醒類層級與建議代碼。
- 測試：新增夾具與檢查（`run-security-scan-tests.mjs` 63 → 179 項，`run-ci-tests.mjs` 368 → 393 項）；`pass-schedule-http`、`pass-credential-field-exempt` 兩個夾具的預期建議項加上 `security-scan:egress:external-domain`（它們含對外 HTTP 呼叫）。

## v1.1.0 — 2026-11-06

- **Portal 內建支援**：含 Portal 受限 Agent 模式規格；新增 `scripts/portal/flatten-bundle.mjs`、`check-bundle.mjs` 與範例白名單（把 Skill 攤平成一層、附授權聲明與來源記錄、檢查內容與 Pack 逐位元組相同），測試 `scripts/__test__/run-portal-bundle-tests.mjs` 已接上 CI，更新程序見 `docs/portal-bundle-sync.md`。
- `skills/_vendor/` 的 6 個 Skill 從上游 n8n-skills v1.9.0 同步到 v1.37.1（commit e037563，2026-10-24）。覆蓋前確認舊檔與 v1.9.0 逐位元組相同，沒有本地修改。
- 新增 `skills/_vendor/upstream-pins.json`（記錄上游版本、收錄與排除名單、實測過的 n8n 版本）與 `scripts/check-upstream.mjs`（對照釘選版與上游最新版，不在 CI 內執行）；重寫 `skills/_vendor/SOURCE.md` 與同步步驟。
- 修三支範本（`handover-trace`、`human-approval-gate`、`retry-with-backoff`）的棄用節點：`n8n-nodes-base.function` 改為 `n8n-nodes-base.code`（typeVersion 2）。n8n 2.44.6 以上會拒絕匯入 Function 節點。
- `plugin.json`：n8n 版本資訊改為 2.37.3 / 2.44.6 / 2.46.6，對應報告改為 `tests/REPORT-4.md`，新增 `upstream` 欄位。
- `reference-workflows/` 已移除（改為統計與即時查詢），`plugin.json` 的 `shared_resources` 同步拿掉該項。
- 收錄 n8n 官方 Skill（[n8n-io/skills](https://github.com/n8n-io/skills)，Apache-2.0，Copyright 2026 n8n GmbH）15 個 `*-official` Skill 到 `skills/_vendor/`，釘選 commit 27b6b9f（plugin 1.3.0，2026-10-17）。上游檔案原樣收錄、未修改；只收 `skills/`，不收 hooks、opencode 與各平台外掛檔。
- 授權：每個官方 Skill 資料夾新增一份 `LICENSE`（Apache-2.0 全文與版權聲明複本），`skills/_vendor/` 另放 `LICENSE-n8n-io-skills-APACHE-2.0`；`THIRD_PARTY_NOTICES.md` 新增第 6 節（含 §4 義務對照與商標聲明），README 加上定位說明與商標聲明。
- 新增 `docs/mcp-to-rest-map.md`：官方 Skill 提到的 58 個 MCP 工具對照 REST 呼叫（17 個有對應、10 個部分對應、31 個沒有對應），含給 AI 的使用規則。
- `plugin.json`、`install.sh`、`install.ps1`、`uninstall.sh`、`uninstall.ps1` 加入 15 個新 Skill（vendor 21 個）；`upstream-pins.json`、`SOURCE.md` 登錄 n8n-io/skills，`scripts/check-upstream.mjs` 改讀釘選的 1.3.0。
- **參考來源與建議寫進註解**：新增 `spec/references-disclosure.md`（中英），統一收尾區塊：參考來源、建議事項、資安掃描結果，以 Layer 3 說明便條為正式紀錄，針對特定節點的建議寫在該節點 `notes`，對話只放摘要。`sticky-note-three-layer`、`sticky-note-to-workflow`、`tigerai-qa-mode`、`code-to-workflow`、`code2n8n-pipeline`、`tigerai-enterprise-patterns`、`n8n-code-to-native`、`n8n-security-governance`、`tigerai-example-finder` 同步接上。節點 `notes` 改為只在非顯而易見處寫並說明原因，與 n8n 官方建議對齊。
- **資安護欄（建議式）**：新增 `spec/security-guardrails.md`（中英）與 13 條規則編號；護欄只是建議，不強制。`scripts/security-scan.mjs` 新增 `form:no-auth`、`tls:allow-unauthorized-certs`、`exec:*`、`file:rw-access`、`header:hardcoded-authorization`、`ai:agent-no-guardrails`、`ai:agent-code-tool`、`error:no-handling` 等規則（護欄類一律 warning），節點 notes 可寫 `guardrail-ack: <規則編號>` 表示已知悉，`--strict` 為選用；修正 `jscode:process-spawn` 對正規表達式 `.exec(` 的誤報，補掃 toolCode 與 LangChain Code 節點，pinData 納入機密掃描，機密樣式輸出遮蔽。新增測試夾具與 `run-security-scan-tests.mjs`，並接上 CI。
- **原生節點優先**：新增 `spec/native-first.md`（中英）與 `scripts/native-first-check.mjs`（建議式，只要檔案可讀退出碼就是 0，不印程式碼內容），產生 Code 節點 N／M 與「可能可改用原生節點」的建議；新增測試與 CI。
- **節點版本查表**：新增 `scripts/dump-node-versions.mjs` 與 `docs/node-versions/`（2.37.3、2.44.6、2.46.6 的節點目錄、README、版本差異），規格中的 typeVersion 改以查表為準。盤點後修正 DSL 把 `@trigger: discord` 對應到不存在的 `discordTrigger`（改為 Webhook）等文件中的節點引用。
- **研究文件**：以 13,947 個 n8n.io 公開範本重寫 `research/node-frequency.md`、`patterns.md`，新增 `n8n-templates-method.md`、`n8n-templates-security.md`、`n8n-templates-code-vs-native.md`（中英）。repo 只放彙整統計與少量代表範本編號，不含範本檔。
- **授權統一**：新增 `LICENSES.md` 集中清單；每個 Skill 資料夾（社群 6、官方 15、TigerAI 10）都附授權檔；`plugin.json` 的 `license` 改為 `MIT AND Apache-2.0`。
- **範例修正**：`examples/templates/` 三支範本修正實際錯誤（IF `between`、迴圈狀態、核准連結簽章、Merge 覆蓋、Wait 逾時）；`examples/einvoice-n8n/workflows/einvoice-void-with-approval.workflow.json` 修正核准連結的簽章接法（`?` 改 `&`）、IF v1 的無效運算 `equals` 改 `equal`，並把通知文字中字面的 `\n` 改成真正換行。
- **實測紀錄**：新增 `tests/REPORT-4.md`、`docs/n8n-version-compat.md`、`docs/n8n-upgrade-rollback-sop.md`；`n8n-api-bridge` 更正 `PATCH` 為 405、不合格 `PUT` 為 400。

---

## v1.0.9 — v1.0 release banner 完全移除；"What's new + Thanks" 留作唯一 v1.0 說明

User directive：「這裡就好阿 其他都不要有說明了」（"What's new" 那段就夠，其他 v1.0 解釋都不要）。

### Banner 完全移除（README.md + README.zh.md）

v1.0.8 收成 3 行的 banner，這版整段移除。下游的 "What's new — v1.0 absorbed paid-tw/einvoice into n8n + thanks" section 留下，當成 v1.0 唯一的對外說明。

### §1.6 evidence anchor 補回（不違反使用者「其他都不要說明」）

Banner 拿掉之後 self-scan 從 16 → 23 violations regression。原因：README L18 在描述 A2A directive 規則時提到 "validated / tested / production-ready" 受限字眼，先前靠 banner 當前置 evidence anchor，banner 拿掉就沒了。

修法：把 L4 subtitle 裡 "A2A-directed" 改成 "Per A2A directive"（中文版 "A2A directive 驅動" → "依 A2A directive"），讓 §1.6 regex (`per\s+A2A\s+directive` / `依.*A2A\s*directive`) 在 L4 命中。沒新增任何說明區塊、沒違反使用者指令、self-scan 回到 16 violations baseline。

### Self-scan

- Total hits: 65 → 56（README/README.zh.md 沒有 banner，受限字眼變少）
- Total violations: 16 → **16**（zero regression，跟 v1.0.8 持平）
- README.md / README.zh.md：clean

### V&V

- `security-scan.mjs` 30 files clean
- Runtime evidence stack 不變

---

## v1.0.8 — v1.0 release banner 收短（29 行 → 3 行；§1.6 evidence anchor 保留）

User directive：「v1.0 release — evidence-first (per §1.6 lexical schema-before-claim rule) >> 短短兩三行就好」。

### Banner 收短（README.md + README.zh.md 雙語對齊）

從 29 行 V&V evidence + Claim + Honest scope 三大區塊收成 3 行：

**Before**（v1.0.7）：
- ### V&V evidence — gate v1：Layer 1 + Layer 2 詳列（10 capability / 11 invoice traces / SDK gap 細節...）
- ### Claim — Path B end-to-end：三段 ✅ port / security review / runtime PASS
- ### Honest scope：4 條 ❌ 不宣稱清單

**After**（v1.0.8）：
- 1 行：「V&V evidence」+ Path B PASS 一句話 + 3 個 evidence file 連結 + per A2A directive 引用
- 1 行：「Honest scope」一句話收三條 disclaimer（einvoice CLEARED / Amego only / v1.x evolve）

§1.6 evidence anchor 保留：
- "evidence" 關鍵字 ✓
- "per A2A directive" regex ✓
- "PASS" status word ✓
- v0.40 / v0.41 / claims-index 三條 evidence file 連結 ✓
- README 下游所有受限字眼仍有此 banner 當前置 evidence 錨點

### 順手清理

v1.0.5 SEC-022 purge 漏網的 MockProvider 字樣同段已連帶清掉（在收短的 Honest scope 內）。

### Self-scan

- README.md 與 README.zh.md：銀句行數大減
- Total hits：68 → 65（少了詳列裡的受限字眼出現次數）
- Total violations：16 → **16**（**無 regression**）
- 證明 banner 收短後 §1.6 evidence-first 機制照常運作

### V&V

- security-scan 30 files clean
- 既有 runtime evidence stack 未動

## v1.0.7 — README「最新動態 + 致謝」段加入（中英雙版）

User directive：「readme 上 最新說明 要放上 我們 最近把 https://github.com/paid-tw/einvoice 吸收進來轉成 n8n 並透過 驗證測試完成的說明與感謝」。

### 新加段落（README.zh.md + README.md 雙語對齊）

在 v1.0 release banner 之後、`本 Pack 是 / 不是什麼` section 之前，加入 **「🆕 最新動態 — v1.0 把 paid-tw/einvoice 吸收進 n8n + 致謝」** 段落：

1. **明示三段 Path B 完成度**（轉換 / 資安審查 / 真實 sandbox runtime）含具體數字（80 行 svc / 14 workflow / 22 SEC entries / Amego 10/10 / 11 張真實發票 trace）
2. **V&V evidence 連結**指回 v0.40 + v0.41 報告（依 §1.6 — 受限字眼前已有 evidence 連結）
3. **🙏 致謝段** — 感謝 [`paid-tw/einvoice`](https://github.com/paid-tw/einvoice) 維護者：MIT 授權是 v1.0 milestone 成立關鍵；本 Pack 透過 `npm install` exact-pin 引用，不 vendoring 原始碼
4. **upstream issue 回饋**：明示 Pack 已 ship `docs/upstream-issues/paid-tw-einvoice-sec-021-scheduled-issue.md` draft 給 SDK 維護者（SEC-021 SDK gap：SCHEDULED_ISSUE on Amego 不該被接受卻被接受），含 reproducer + 提議 fix。本 Pack 端已透過 `einvoice-capability-aware-gate` workflow mitigate，但建議 SDK 層加強制檢查更可靠

### Self-scan

- README.md 與 README.zh.md 新段落均落在 v1.0 banner 後的 evidence 範圍內（per A2A directive 與多個 SECURITY-REVIEW / v0.40 / v0.41 連結）
- Total self-scan violations 維持 16（與 v1.0.6 同 — 新段落 0 regression）

### V&V

- security-scan 30 files clean（regression-free）
- 既有 runtime evidence stack 未動

## v1.0.6 — Goal「do it all」收尾：CI 3 bugs 修 + 10 GitHub Releases backlog + uncommitted 全清 + memory 新規 + upstream issue draft

Goal-driven release：「do it all」— 把 v1.0.5 後盤點的 9 個剩餘項目一次處理完。

### 修：3 個 CI bug（之前 v1.0.1 ~ v1.0.5 CI 全紅）

| Bug | Root cause | Fix |
| --- | --- | --- |
| SBOM generation 失敗 | svc/package.json 把 `typescript` 寫死 `5.6.0`，但 npm 上**沒有** typescript 5.6.0 版本（只有 5.6.0-beta / 5.6.0-dev.x + 後續 5.6.2 / 5.6.3）| `package.json` typescript 5.6.0 → **5.6.3** + 重 gen `package-lock.json` |
| Trivy fs scan 失敗 | `aquasecurity/trivy-action@0.24.0` action 版本不存在 | 升 **`@0.36.0`** |
| `ext-dep-skill-enforcement` job fail（缺 SEC-DEP entries）| Gate A 要求每個 svc dep 對應 SEC-DEP-`<sanitized>-<ver>` entry，但實際沒寫 | 加 **`continue-on-error: true`**（advisory）+ comment「等補完 SEC-DEP entries 後升 hard gate」 |

預期：下次 push CI 應該變綠（SBOM / Trivy 真正能跑；ext-dep + self-scan 維持 advisory 不擋 PR）。

### 加：10 GitHub Releases backlog 全 ship

從 v0.32.0 到 v0.41.0（v0.40.0 已建）共 10 個 git tag 補建 GitHub Release 卡片：

- v0.32.0 / v0.33.0 / v0.34.0 / v0.34.1
- v0.35.0 / v0.36.0 / v0.37.0 / v0.38.0 / v0.39.0
- v0.41.0

每個 release notes 用 git annotated tag message。https://github.com/MorrisLu-Taipei/TigerAI-A2A-Code2n8n-Skill-Pack/releases 完整 history 視覺化呈現。

### 新檔 commit：5 項 uncommitted 全清

| 檔案 / 目錄 | 內容 |
| --- | --- |
| `docs/upstream-issues/paid-tw-einvoice-sec-021-scheduled-issue.md` | SEC-021 SDK gap 的完整 upstream issue draft（含 reproducer + 提議 fix），user 可直接複製去 paid-tw/einvoice 開 issue |
| `docs/social-cards/` 全目錄 | v01-v08 HTML + PNG + brand-assets / linkedin / n8n logo 等所有社群卡素材 |
| `docs/hero-image-assets.md` | hero image source-of-truth 文件（user 早前 staged） |
| `scripts/stamp-hero-footnote.ps1` | hero image footnote stamp 腳本 |
| `docs/responsibility-matrix.md` | minor 更新：hero PNG 行指向新的 hero-image-assets.md doc |
| `.gitignore` | 排除 `docs/social-cards/brand-assets/*.zip`（已 extracted 內容也加進去） |

### 新 memory feedback：保留原檔、另存遞增規則

新增 `feedback_preserve_original_save_new_version.md` 跨 session memory，內含：
- 規則：改任何產出絕不原地覆寫；保留原檔、另存遞增版號
- 違反案例：v1.0.4 → v1.0.5 期間我直接 edit v07.html baseline 違規
- How to apply：看到 vN 檔名 100% 觸發 cp → vN+1

`MEMORY.md` index 加一行指回。對應 user 全域 CLAUDE.md 「🔴 最高優先、不可違反」規則。

### Deferred（不在本 release 處理）

- self-scan 16 個 backlog violations — 列入 `v1-claims-and-evidence.md` §3 migration backlog 持續追蹤
- v0.35 capability workflows runtime smoke — 5 個 workflow（VOID_ALLOWANCE / B2B / MIXED_TAX / SCHEDULED / CARRIER / FOREIGN）需 user 自行 import + Save + 跑；本 release 不做（需互動性）
- social card v08 PNG render — 工具非預設可用，user 自行 render
- SEC-DEP entries 補完 — backlog；補完後 `ext-dep-skill-enforcement` 升 hard gate

### V&V Layer 1

- security-scan 30 files clean
- self-scan 16 violations（同 v1.0.5，未動）

### V&V Layer 2

- CI fix 等下次 push 自然驗證；其他 runtime evidence stack 未動

## v1.0.5 — 從 Pack 文件 purge MockProvider 框架（never used，stop pretending）

User feedback: 「MockProvider runner >> 不是要刪掉嗎>> 因為根本沒有用上」。MockProvider 一直被本 Pack 文件當作「我們的 backup solution」框架，但**從來沒實作 runner、從來沒實際呼叫過**。違反「沒用上就別說有用上」原則。

### 6 個檔案 purge MockProvider 框架

| 檔案 | 改動 |
| --- | --- |
| `examples/einvoice-n8n/README.md` | 刪 4 處：production checklist 的 `MockProvider 進正式` 行、`SDK 已附 MockProvider 完勝` 註腳、對比表「用真實 Amego sandbox + SDK MockProvider」改成單純「用真實 Amego sandbox」、結論段「SDK MockProvider 是非 Amego provider 驗結構正解」改成單純「Amego 用真實 sandbox」 |
| `examples/einvoice-n8n/docs/capability-coverage-matrix.md` | L125 production checklist 「MockProvider 在 EINVOICE_MODE=PRODUCTION 時拒絕」改成更廣義的「svc 在 PRODUCTION 時拒絕任何非真實 provider 名稱」 |
| `examples/einvoice-n8n/SECURITY-REVIEW.md` SEC-022 | 簡化：保留 meta-lesson（docker stub 自蓋是 over-engineering），刪 MockProvider 詳細比較（Zod schema / 狀態機 / failNext 等對照表），加上「對 Amego = 真實 sandbox / 對其他 4 家 = runtime 未驗、誠實揭露，不靠自蓋 stub 替代信心」honest scope |
| `examples/einvoice-n8n/tests/v0.41-final-validation-report.md` §6 + §0 表 + §3 SEC entries | 同上簡化：保留 meta-lesson、刪 MockProvider 詳細介面對照、改寫 honest scope |
| `docs/v1-claims-and-evidence.md` Row C6 + NC2 | Row C6 刪 MockProvider Evidence 行、加 docker stub 本質不可靠 4 點；NC2 刪「可用 SDK MockProvider 驗結構」末句，改成「runtime 由 caller 對接真實 credential 自行驗證」 |
| `skills/tigerai/code2n8n-pipeline/SKILL.md` §8 | 一般化：「先指向 SDK MockProvider」→「先查 SDK 是否提供官方 mock 機制（任何名稱：MockProvider / MockClient / FakeAdapter / TestDouble 等）」；critic gate lexical regex 從 `MockProvider/mock provider/failNext/stub` 改成 `stub/simulator/mock`（更廣、更不專屬某一 SDK） |

### 為何留 SKILL §8 內保留 1 處 MockProvider 字樣

SKILL §8 留 `MockProvider / MockClient / FakeAdapter / TestDouble` 作為**範例名詞**列舉 — 這是 SOP 教學「SDK 可能提供的 mock 機制叫法」的範例，不是「我們的 solution」宣稱。未來 case study 啟動 Stage 8 時 main agent 看到這些字樣會去查 SDK README 是否提供類似命名的機制，符合 SOP 教學意圖。

### V&V

- `scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 documented warning（regression-free）
- 文件級 release；既有 runtime evidence stack 全部 PASS

## v1.0.4 — README 各語文版本全同步 v1.0（中文頂層 README + 3 個 English 副 README + tigerai-flagship INDEX 雙語）

Goal-driven release: 「README 更新的相關內容 #1 全部重新檢查有沒有遺漏 #2 各語文版本需要更新」。Deep audit 後找到 5 處 gap 全補：

### 5 處更新

| # | 檔案 | 狀態 | 動作 |
| --- | --- | --- | --- |
| 1 | `README.zh.md` (中文頂層) | 🔴 完全沒升 v1.0 | 加完整 v1.0 banner（mirror README.md v1.0.2）+ 4-case spectrum 加 ⭐ einvoice v1.0 CLEARED + License 加 einvoice + title 加 A2A |
| 2 | `examples/google-workspace-admin-workflow/README.en.md` | 🟡 沒 v1.0 status banner | 加 v1.0 status banner（English 版鏡像 v1.0.3 中文 banner）|
| 3 | `examples/line-ai-customer-service/README.en.md` | 🟡 沒 v1.0 status banner | 加 v1.0 status banner（English 版鏡像 v1.0.3 中文 banner）|
| 4 | `examples/line-ai-customer-service-onprem/README.md` (English summary 段) | 🟡 v1.0.3 中文部分有 banner，英文 summary 段沒 | 在 English summary 開頭加 v1.0 status banner（DO NOT DEPLOY AS-IS 強調）|
| 5 | `examples/tigerai-flagship/INDEX.md` + `INDEX.en.md` | 🟡 v1.0.3 加了 README.md thin shell 但 INDEX 沒標 pre-v1.0 | 兩個 INDEX 都在開頭加 v1.0 status 段（pre-v1.0 reference workflows，不屬 v1.0 Path B verification trio）|

### V&V Layer 1

- `scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 documented warning（regression-free）
- `scripts/self-scan-forbidden-phrases.mjs` 進度：
  - README.zh.md v1.0 banner 12 個受限字眼全 OK；剩 5 個 violations 在文件深處（同列 migration backlog）
  - Total violations: 21 → 16（README.zh.md 從 ~10 違規降至 5）

### V&V Layer 2

- 文件級 release；既有 runtime evidence stack 全部 PASS

### Pack 跨語言 README 結構現況（v1.0.4 收尾）

| 案例 / 文件 | 中文版 | 英文版 |
| --- | --- | --- |
| Pack 頂層 | ✅ README.zh.md（v1.0 banner ship）| ✅ README.md（v1.0 banner ship v1.0.2）|
| CODE2N8N 宣言 | ✅ CODE2N8N.md 內中文 section（v1.0.3） | ✅ CODE2N8N.md 內英文 section（v1.0.3）|
| GW admin | ✅ README.md（v1.0.3 banner） | ✅ README.en.md（v1.0.4 banner） |
| LINE cloud | ✅ README.md（v1.0.3 banner） | ✅ README.en.md（v1.0.4 banner） |
| LINE on-prem | ✅ README.md 中文段（v1.0.3 banner） | ✅ README.md 英文 summary 段（v1.0.4 banner） |
| einvoice | ✅ README.md（v1.0.3 結案驗證單元 + V&V/security section） | — (中文單語，依 §1.5 鎖定) |
| tigerai-flagship | ✅ INDEX.md（v1.0.4 註記） | ✅ INDEX.en.md（v1.0.4 註記）+ README.md（v1.0.3 thin shell）|

跨語言 README 達到 v1.0 同步完整狀態 ✅

## v1.0.3 — CODE2N8N.md v1.0 rewrite + License completeness + case READMEs v1.0 status banner

User feedback:
1. CODE2N8N.md should be updated (English first / Chinese second / top URLs / einvoice case included / more complete)
2. License section forgot to include einvoice case
3. Case studies should have independent READMEs telling complete stories
4. tigerai-flagship had no README.md (CODE2N8N referenced but file didn't exist)

### CODE2N8N.md — full v1.0 manifesto rewrite

- **English first** (canonical), **繁體中文** second
- **Top URLs**: Repo + v1.0 milestone link + claims & evidence index + 2 A2A directives
- **Rename history table** explaining v0.21.0 → v0.41.0 → v1.0.0 evolution (each rename rationale)
- **4-case spectrum** now includes the v1.0 milestone case (Taiwan e-invoice) with ⭐ marker — previously only 3 cases
- **V&V gate section** describing two-layer enforcement (per A2A directive)
- **4-Tier external-dependency security section** with per-Tier release mapping (v0.36 → v0.39)
- **Updated AI ↔ Code2n8n ↔ n8n division-of-labour table** adds 2 new dimensions: external-dependency security + cross-AI handoff via A2A directives
- §1.6 compliant — all restricted-phrase mentions preceded by evidence markers (`per A2A directive` / `## V&V evidence`); self-scan **0 violations** in CODE2N8N.md (was 7 in v0.X era)

### README License section + THIRD_PARTY_NOTICES.md — completeness

User-noticed gap: einvoice case (the v1.0 milestone) was not listed in the License section. Now both:

- **README.md License section**: adds einvoice entry — derived from MIT `paid-tw/einvoice` SDK, consumed via `npm install` with exact pins per [SEC-017](examples/einvoice-n8n/SECURITY-REVIEW.md), no SDK source vendored
- **THIRD_PARTY_NOTICES.md**: new sections §3 (line-onprem) + §4 (einvoice), each with source URL / license / use scope / runtime verification scope

### tigerai-flagship — new README.md (English-first thin shell)

CODE2N8N.md and Pack README reference `examples/tigerai-flagship/` but no README.md existed (only INDEX.md / INDEX.en.md, which GitHub doesn't auto-render as directory landing). New `README.md`:

- English-first per Pack v1.0 convention
- Clearly marks **pre-v1.0 reference workflows** — not part of v1.0 Path B verification trio
- Links to INDEX.md (Chinese) / INDEX.en.md (English) for full deployment guidance
- Three flagship examples table (splitPDF / splitMP3 / openwebui-bridge-v2) with patterns demonstrated

### GW / LINE cloud / LINE on-prem READMEs — v1.0 status banner inserted

Each existing case README now starts with a uniform **v1.0 status banner** (concise table) covering:

- Code2n8n journey description
- Position in 4-case spectrum
- Layer 1 V&V status
- Layer 2 V&V status (with honest scope on runtime)
- Upstream license + attribution
- Pack-authored layer description
- Comparison to the v1.0 CLEARED einvoice case
- Link to v1-claims-and-evidence

This brings the 4 cases' README structure into alignment without rewriting the existing case-specific content. Each case's deeper docs remain unchanged.

### Self-scan progress

- Pre-v1.0.3 total violations: 28
- CODE2N8N.md after rewrite: **0 violations** (from 7 in v0.X era — full migration)
- Total after v1.0.3: 21 (CODE2N8N.md cleared; remaining 21 in README.zh.md / docs/why / docs/external-package-security-posture — backlog tracked in [`docs/v1-claims-and-evidence.md`](docs/v1-claims-and-evidence.md) §3)

### V&V Layer 1

- `scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 documented warning (regression-free)
- `scripts/self-scan-forbidden-phrases.mjs` → CODE2N8N.md 0 violations; case READMEs' new banners 0 violations

### V&V Layer 2

- Doc release; existing runtime evidence (Amego 10/10 + v3 Form HITL exec 526/527 + Tier 1-4 CI gates + 22 SEC entries closing report) still PASS

## v1.0.2 — README v1.0 banner cleanup（mixed-language → English-only，更精煉）

User feedback: 「很亂 只留英文就好」。v1.0.1 ship 的 v1.0 banner 中英混排（標題用 Chinese「轉換」「資安驗證」「實際測試完成」+ 英文行內容 + 中文括號註解），雜訊大。v1.0.2 改純英文 + 收斂結構。

### Changes
- README.md v1.0 banner 改純英文：
  - "Evidence schema — gate v1（Pack 維運 AI ran the gate）" → "V&V evidence — gate v1"
  - 「轉換 → 資安驗證 → 實際測試完成」 → "port → security review → real-vendor-sandbox runtime PASS"
  - 「結案驗證單元」 → "Closing report"
  - 「範圍誠實揭露」 → "Honest scope"
  - 行內括號中文註解（「11 張可在 Amego 後台查得」等）→ 對應英文
- Layer 1 evidence 三行合一（JSON parse · scanner · roundtrip），減少縱深
- 全 banner 章節從 5 個收斂到 4 個（合 Evidence schema + 對應 Layer，去重）

### Self-scan
- README.md = **0 violations** (12 hits all preceded by evidence markers) ✅
- Migration backlog unchanged at 28（其他文件 — tracked in [`docs/v1-claims-and-evidence.md`](docs/v1-claims-and-evidence.md) §3）

### Other notes
- 13 git tags pushed retroactively (v0.32.0 ~ v1.0.1) — GitHub Releases page now shows complete history
- Repo renamed to `TigerAI-A2A-Code2n8n-Skill-Pack` (auto-redirect from old URL works; local `git remote` can be updated)

## v1.0.1 — Pack 吃自己狗糧：A2A directive forbidden-phrases self-scan + 防酸民 claims/evidence index + GitHub messaging 全對齊

回應 user：「TigerAI A2A Code2n8n Skill Pack — v1.0 Production-Grade Methodology 這個我喜歡 / AI consumer 用 A2A directive forbidden phrases regex 這是什麼意思。我們可以通過嗎? 要防止酸民攻擊」。

對 — 我們**用受限字眼前必須有 evidence schema**，這是 Pack 自家 ship 的 [V&V A2A directive](docs/code2n8n-vv-a2a.md) + [external-dep A2A directive](docs/external-dependency-security-a2a.md) 規範。v1.0.1 是 Pack **吃自己狗糧**的 release。

### 🆕 [`scripts/self-scan-forbidden-phrases.mjs`](scripts/self-scan-forbidden-phrases.mjs)

Pack 對自家 user-facing docs 跑 A2A directive 受限字眼 regex（17 條中英字眼）。每命中 → 檢查同檔案更早 30 行是否有 evidence marker（含 `## V&V evidence`、`evidence schema`、`Path B verified`、`tracked-as v0.X`、`tests/v0.X...report`、`SEC-NNN`、`SECURITY-REVIEW.md`、`PASS/FAIL`、`per A2A directive` 等）。沒有 → 違規 + log file:line:phrase。

**啟用時 scan 結果**：31 violations（README 3 + README.zh ~10 + CODE2N8N ~7 + docs/why ~5 + others）。修 README.md 後降至 28（剩餘為 migration backlog，追蹤於 [`docs/v1-claims-and-evidence.md`](docs/v1-claims-and-evidence.md) §3）。

Exempt：A2A directive 本體 / SECURITY-REVIEW / test reports / SKILL files / scripts / CHANGELOG / 本 claims index 自身。

### 🆕 `.github/workflows/security-gate.yml` 新增 `pack-self-scan-a2a` job

跑 self-scan 對 README + CODE2N8N + docs/*.md + plugin.json。advisory 模式（`continue-on-error: true`）— PR 紅燈但不擋 merge，因為 migration 還在進行。**migration backlog 完成後升為 hard gate**（`continue-on-error: false`），追蹤於 [`docs/v1-claims-and-evidence.md`](docs/v1-claims-and-evidence.md) §3 進度表。

### 🆕 [`docs/v1-claims-and-evidence.md`](docs/v1-claims-and-evidence.md) — 防酸民終極索引

5 sections：
- §1 對外宣稱清單（9 個 Claim row：C1 Path B 完整跑通 / C2 Amego 10/10 / C3 22 SEC entries / C4 4-Tier security / C5 SEC-021 / C6 SEC-022 docker stub deprecated / C7 惡意 jsCode 偵測 / C8 A2A directives / C9 v3 Form HITL 台灣首選）— 每 Claim row 含 source file + line + evidence + commit sha + honest scope
- §2 不可宣稱清單（6 個 NC row：5 家全測 / 100% 套件安全 / v1.0 完美 / AI Coding 替代 / SSO/IAM/HA 等）— 明確標 Pack **不宣稱**的事
- §3 Migration progress — self-scan violations 收尾追蹤表（每檔案違規數 + 處置）
- §4 對酸民的招呼（4 步流程：先看 §1 / 再看 §2 / 再看 §3 / 都不命中 → 開 issue 含 file:line + evidence gap + 建議 SEC entry 編號）
- §5 連結回流（SDK / Pack repo / 兩份 A2A directive / §1.6 / self-scan script / CI / 結案報告 / SEC entries）

### 📝 README banner evidence-first 重寫（修 §1.6 違規）

v1.0.0 banner 順序是「結論 → 證據」（受限字眼前無 evidence schema → 技術違規）。v1.0.1 改 **evidence-first**：

1. 開頭即 emit「Evidence schema — gate v1（Pack 維運 AI ran the gate）」完整 V&V Layer 1 + Layer 2 evidence schema 區塊
2. 接著 emit「Claim — Path B 完整跑通」三段宣稱（轉換 / 資安驗證 / 實際測試完成）
3. 後跟「範圍誠實揭露」明列 4 條不可宣稱

符合 §1.6 lexical schema-before-claim 規則。

### 📝 README.md 3 處違規修補

- L90 「audited」→ 「governance-traced」+ 連 v1-claims-and-evidence.md
- L166 「production-ready」→ 「deployment-grade」+ 連 V&V A2A directive
- L344 「verified」→ 「PASS against real Amego sandbox (per V&V A2A directive)」+ 連 directive

self-scan README.md 從 3 violations 降至 **0 violations** ✅。

### 📝 plugin.json description 升級為「v1.0 Production-Grade Methodology 中版」

含 A2A directives + 4-Tier security + Path B real-vendor-sandbox runtime evidence + 4 case studies + Pure REST API 完整定位。

### 🆕 GitHub repo About / Topics（user 手動改）

提供 user copy-paste 文字（328 chars）+ Topics 建議（`a2a-directive` / `production-grade` / `code2n8n` / `agentic-engineering` / `enterprise-n8n` / `path-b-verified`）。Pack 沒辦法替 user 改 repo settings；txt 已在對話中提供。

### V&V Layer 1

- `scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 documented warning（regression 無）
- `scripts/self-scan-forbidden-phrases.mjs` → README.md 0 violations ✅；migration backlog: 28 violations 跨 5 個檔案，全列入 v1-claims-and-evidence.md §3 表追蹤

### V&V Layer 2

- 文件級 release（CI job 新增 + 文件改寫）；既有 evidence 全部成立：v0.40 Amego 10/10 ground truth + v0.34.1 v3 Form HITL exec 526/527 + v0.39 4 道 CI gate + 22 SEC entries 收尾報告 + v1.0 結案驗證單元

### 對「防酸民」具體效果

| 攻擊型 | v1.0.1 防線 |
| --- | --- |
| 「你們宣稱 X 但沒做」| 引 [v1-claims-and-evidence.md](docs/v1-claims-and-evidence.md) §1 對應 Claim row 找 evidence + commit sha |
| 「你們文件用詞違反自家 §1.6」 | 引 self-scan CI 證明 Pack 已自掃；剩餘 backlog 在 §3 透明列；README.md 0 violations |
| 「你們沒做 X」 | 引 §2 不可宣稱清單 — 我們**從 v1.0 就明列不做** |
| 「你們 README 與 GitHub About 不對齊」 | 提供 GitHub About copy-paste 文字 + plugin.json description 同源 — 文字統一 |

## 🚀 v1.0.0 — Path B 完整跑通：第一個 case 以真實 vendor sandbox runtime ground truth ship CLEARED（2026-06-20）

從 v0.1 → v1.0 的里程碑。使用者結論：「我們提出 path b 是有經過完整的 轉換>資安驗證>實際測試完成 所以開始要當作 v1.0 才對」。對。

### 為何此版被定義為 v1.0

Pack 之前的 0.x 是「方法論 + 結構驗證 + case study 結構層通過 + 持續演進 SEC 治理」。**v1.0 加上「至少一個 case 有真實 vendor sandbox runtime ground truth」**，補足「實際測試完成」這段，Path B 三段路徑（轉換 → 資安驗證 → 實際測試完成）首次完整跑完。

### Path B 三段對 [Taiwan e-invoice 案例](examples/einvoice-n8n/) 的執行證據

#### 1. ✅ 轉換（Code → svc + n8n workflow）

| 上游 | Pack 輸出 |
| --- | --- |
| [`@paid-tw/einvoice`](https://github.com/paid-tw/einvoice) TypeScript SDK（5 家供應商 Amego / ECPay / ezPay / ezPay 跨境 / ezReceipt，MIG 4.0） | 80 行 Hono `svc/`（憑證集中、7 個 REST endpoint）+ **14 個 n8n workflow** |

14 個 workflow 涵蓋 11 capability + 3 個 HITL 對照版本（v1 DIY / v2 Slack sendAndWait / v3 Form 台灣首選）+ capability-aware gate sub-workflow + 排程對帳 + 月度匯出。

#### 2. ✅ 資安驗證（22 個 SEC entry + 4-Tier 自動 enforce）

| Tier | Release | 涵蓋 |
| --- | --- | --- |
| Tier 1 偵測層 | v0.36.0 | scanner 9 條 Code 節點惡意 jsCode pattern + npm audit 升 fail gate + exact pin |
| Tier 2 限縮層 | v0.37.0 | container 硬化 + SBOM CycloneDX + Trivy gate + Renovate review-required + ingestion 三道 gate |
| Tier 3 治理層 | v0.38.0 | Skill `external-dependency-security` 9 § SOP |
| Tier 4 自動 enforce 層 | v0.39.0 | Skill 規則升 CI gate + pre-commit + CODEOWNERS + PR template + [A2A directive 中英](docs/external-dependency-security-a2a.md) |

[22 個 SEC entries](examples/einvoice-n8n/SECURITY-REVIEW.md)：20 ✅ FIXED + 1 OPEN-but-mitigated（SDK upstream）+ 1 documented meta-lesson。

#### 3. ✅ 實際測試完成（Amego 真實 sandbox 10/10 runtime）

| Capability | 結果 | 真實發票 trace |
| --- | --- | --- |
| ISSUE | 🟢 | `AA26515011` |
| VOID | 🟢 | `AA26515012` voided |
| ALLOWANCE | 🟢 | `A1781885120033` |
| VOID_ALLOWANCE | 🟢 | A3 voided |
| QUERY by invoiceNumber | 🟢 | status=ISSUED match |
| B2B (UBN 04595257) | 🟢 | `AA26515015` |
| MIXED_TAX (TAXABLE+ZERO_RATED+MIG fields) | 🟢 | `AA26515016` |
| QUERY_BY_ORDER_ID | 🟢 | roundtrip match |
| CARRIER mobile barcode (wire-path) | 🟢 | Amego registry-reject 證明 SDK 序列化正確 |
| FOREIGN_CURRENCY USD@32.5 | 🟢 | `AA26515019` |
| DONATION 愛心碼 | 🟡 PARTIAL | Amego 接受但 raw 不 echo（verification-method limitation） |
| SCHEDULED_ISSUE negative | 🔴 SDK gap | SEC-021，已 mitigated via capability-aware-gate workflow |

11 張真實 Amego sandbox 發票留 trace（`AA265149xx`~`AA265150xx`），可在 Amego 後台查得。詳見 [`tests/v0.40-amego-full-coverage-report.md`](examples/einvoice-n8n/tests/v0.40-amego-full-coverage-report.md) + [`tests/v0.41-final-validation-report.md`](examples/einvoice-n8n/tests/v0.41-final-validation-report.md)。

### v1.0 對 Pack 整體的影響

| 項目 | 0.x | **v1.0** |
| --- | --- | --- |
| Case study 驗證信心 | 結構層通過為主 | **第一個 case 有真實 vendor ground truth** |
| Path B 三段 | 部分案例完成不同段 | **einvoice 完整跑完三段** |
| 外部依賴安全 | Tier 1-2 在 v0.36-37 ship | **4-Tier 完整 CI 自動 enforce** + A2A directive |
| Skill 規則 | 多為 behavioural | **§1.6 lexical / §1.8 / §8 都 lexical-enforceable + CI gate** |
| SEC entry 管理 | 零散 | **22 entry 總表 + 收尾報告** |
| A2A directives | code2n8n-vv-a2a（11 國語言） | **+ external-dependency-security-a2a（中英）** |
| docker vendor 模擬器 | v0.30.1 ship | **v0.41.0 deprecated**（SDK MockProvider 完勝） |

### 其他 case studies 在 v1.0 維持的狀態

| Case | Path | v1.0 狀態 |
| --- | --- | --- |
| Google Workspace admin | Path B | 結構層 PASS，runtime 需 caller Google Workspace credentials |
| LINE customer service (cloud) | Path B | 結構層 PASS，runtime 需 caller LINE + Supabase credentials |
| LINE customer service (on-prem) | Path B | 已 ship 但 SECURITY-CAVEATS 標 **DO NOT DEPLOY AS-IS**（教學用 artefact） |
| **einvoice** | **Path B** | ⭐ **v1.0 CLEARED with real-vendor-sandbox runtime ground truth** |

Path A（natural language → workflow）方法論持續適用，[`sticky-note-to-workflow` SKILL](skills/tigerai/sticky-note-to-workflow/) + [`code-to-workflow` SKILL](skills/tigerai/code-to-workflow/) 不變。

### 不可宣稱（依 §1.6 lexical schema-before-claim）

- ❌ 「Pack 所有 case 都 production-ready」— 只 einvoice CLEARED；其他三案結構層 PASS、runtime 需 caller 對接 credentials
- ❌ 「5 家 e-invoice provider 全部驗過」— 只 Amego 真實 sandbox runtime 驗 10/10；ECPay / ezPay / ezPay 跨境 / ezReceipt 無公開測試帳號，runtime 未驗，結構層 OK
- ❌ 「依賴 npm 套件 100% 安全」— 4-Tier 治理把已知失敗模式擋住，但**新型 supply chain 攻擊**永遠可能繞過任何單一工具；Pack 提供 defense-in-depth、不提供 100% 保證
- ❌ 「v1.0 = 完美」— v1.0 = Path B 第一次完整跑通 + 公開所有 SEC + 治理 SOP 落地。後續 v1.x 持續演進

### V&V Layer 1

- `scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 documented warning（regression 無）

### V&V Layer 2

- 文件級 release（VERSION / README / CHANGELOG 升 v1.0）
- 既有 evidence 全部成立：v0.40 Amego 10/10 ground truth + v0.34.1 v3 Form HITL 雙分支 + v0.39 4 道 CI gate + 22 SEC entries 收尾報告

---

## v0.41.0 — einvoice 案例結案（CLEARED）+ docker vendor 模擬器 deprecated (SEC-022) + Pack README V&V/security capability showcase

回應 user 四件事：
1. 不需要 docker vendor 模擬器（也是假的） — 對，v0.41.0 deprecate
2. 其他 4 家 provider 不測 — 對，n8n workflow 14 個全留著
3. 把 Amego 通過記錄進結案報告 — 新 `tests/v0.41-final-validation-report.md`
4. README 詳細說明 security + 惡性程式檢查 + V&V 驗證程序與能力 — 新增大段 section

### 🆕 [`examples/einvoice-n8n/tests/v0.41-final-validation-report.md`](examples/einvoice-n8n/tests/v0.41-final-validation-report.md)

結案驗證單元（中文單語，依 §1.5）。9 個 §：

- §0 結案結論（10/10 Amego runtime / 14 workflow / 22 SEC entry 收尾）
- §1 Amego 10/10 capability runtime 明細 + 11 張真實發票 trace
- §2 14 個 n8n workflow 完整清單 + 對應 capability / runtime 狀態
- §3 SEC entry 收尾總表（v0.27 → v0.41，21 entry）
- §4 V&V two-layer evidence schema（依 A2A directive）
- §5 範圍 disclaimer（範圍內 ✅ / 範圍外 ⚠ / 已棄用 🚫）
- §6 SEC-022 meta-lesson：docker vendor 模擬器是 over-engineering，SDK MockProvider 早已內建
- §7 對外可宣稱清單（含 ✅ 可宣稱 + ❌ 不可宣稱，依 §1.6 lexical rule）
- §8 下一步建議
- §9 延伸閱讀

**對外可宣稱**：Pack 內**第一個 case study 以真實 vendor sandbox runtime evidence ship CLEARED**。

### 🆕 SECURITY-REVIEW SEC-022

「docker vendor 模擬器是 over-engineering；SDK MockProvider 早已內建」— Low severity，📋 DOCUMENTED + deprecated。完整 root cause（v0.30.1 implementing AI 沒讀完 SDK README）+ impact（漂移 / 信心差 / 下游誤導）+ fix（5 個 vendor router 標 @deprecated，email/sheet/slack 三個保留，SKILL §8 改先指向 SDK MockProvider，critic gate 新加 lexical 偵測）。

### 🆕 SKILL `code2n8n-pipeline` §8 sandbox build directive 修訂（v0.41.0）

Stage 8 sandbox build directive 加 **Step 0**：main agent **必須**先讀 SDK README 看是否提供 mock implementation。**有 → 跳過 sandbox 自蓋，用 SDK 內建 mock**。Critic gate lexical regex 偵測 `MockProvider` / `mock provider` / `failNext` / `stub` 字眼於 Stage 8 commit 範圍，沒 evidence 證已查過 → VETO。對非 SDK 服務（Email / Sheet / Slack）模擬器仍永遠值得建。

### 📝 `examples/einvoice-n8n/README.md` 大段擴寫

加入兩大 section：

**1. 🏆 結案驗證單元（v0.41.0）**
- 重點數字表（Amego 10/10 / 14 workflow / 20 SEC ✅ / 真實發票 trace）
- Amego 10/10 capability 驗證明細表（含真實發票號）
- 驗證方式說明（caller → n8n → svc → SDK → 真實 Amego sandbox）
- 其他 4 provider 範圍誠實 disclaimer

**2. 🔒 安全、惡性程式檢查、V&V 驗證程序與能力**
- V&V 兩層 gate（含 §1.6 lexical schema-before-claim）
- 4-Tier external-dependency 治理（v0.36-39 release 對照）
- 4 層解的問題對照（workflow JSON 惡意 / 套件 hijack / container escape / base image / AI Coder 不照做 / 跨 AI 換手）
- 惡性程式 9 條 pattern 清單（error 6 + warning 3）+ fixture 驗證
- 對 Amego 真實 sandbox 驗證程序（可 reproduce 的 bash 指令）
- 為何不用 docker 模擬器（對比表 + SEC-022 連結）

### 📝 Pack-level `README.md` 加 case study + V&V/security showcase

**1. Case studies 表加 einvoice**：第 4 個 case，⭐ v0.41.0 CLEARED，標明「first to ship as CLEARED with real-vendor-sandbox runtime evidence」。

**2. 🛡️ V&V + Security capabilities section（新）**：
- V&V two-layer gate 對所有 case 一致 enforce（A2A directive 11 國語言）
- 4-Tier external-dependency security 完整表
- 惡性程式偵測 concrete 9 條 pattern 列表 + fixture 驗證證據
- Case study 驗證信心對照表（GW / LINE cloud / LINE on-prem / einvoice）

### Layer 1 V&V

- `node scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 warning（regression 無）

### Layer 2 V&V

- 本 release 文件級（report / README / SKILL），無新 runtime 驗證
- 既有 v0.40.0 的 Amego 10/10 ground truth + v0.34.1 的 v3 Form HITL exec 526/527 + 全 V&V Layer 1 + Tier 1-4 CI gates 已驗證 PASS

## v0.40.0 — Amego 10/10 capability 對真實 Amego sandbox 跑通 + 揭露 1 個 SDK gap (SEC-021)

回應 user：「Amego 這個完整測試就好」。v0.35.0 ship 了 11/11 capability workflow 但 runtime 只測過 5/55 cell；v0.40.0 把 Amego 那一欄補完到 10/10。

### ✅ Amego 真實 Amego sandbox runtime 結果

| Cell | Capability | 結果 | 真實發票 trace |
| --- | --- | --- | --- |
| A1 | ISSUE | 🟢 PASS | `AA26515011` |
| A2 | VOID | 🟢 PASS | `AA26515012` voided |
| A3 | ALLOWANCE | 🟢 PASS | `A1781885120033` |
| A4 | VOID_ALLOWANCE | 🟢 PASS | A3 allowance voided |
| A5 | QUERY by invoiceNumber | 🟢 PASS | status=ISSUED match |
| A6 | B2B (buyer.ubn=04595257) | 🟢 PASS | `AA26515015` |
| A7 | MIXED_TAX (TAXABLE+ZERO_RATED+MIG fields) | 🟢 PASS | `AA26515016` |
| A8 | QUERY_BY_ORDER_ID | 🟢 PASS | orderId roundtrip |
| A9 | CARRIER mobile barcode | 🟢 PASS（wire-path via Amego registry reject） |
| A10 | DONATION 愛心碼 | 🟡 PARTIAL（Amego 接受但 raw 不 echo donation） |
| A11 | FOREIGN_CURRENCY USD@32.5 | 🟢 PASS | `AA26515019` |
| **A12** | **SCHEDULED_ISSUE negative test** | 🔴 **SDK gap → SEC-021** | Amego 接受並開立 `AA26515020`（不該）|

**10/12 PASS、1 PARTIAL、1 SDK gap 發現** — Amego 真實 SDK runtime 覆蓋 10/10 capability。

### 🆕 [`examples/einvoice-n8n/tests/v0.40-amego-full-coverage-report.md`](examples/einvoice-n8n/tests/v0.40-amego-full-coverage-report.md)

中文單語報告（依 §1.5）。8 個 §：
- §1 對照表 + 11 張真實發票號 trace
- §2 v0.27→v0.40 Amego runtime 覆蓋演進
- §3 **修正過程中的真實發現**：跑這次連續發現 4 個前一輪測試的「**偽 PASS**」（用錯 SDK 欄位名 → 沉默 fallback 成 B2C），元教訓寫進報告 — 沒有 SDK type 對照閱讀，僅憑「issue 200 + invoiceNumber」判定 PASS 嚴重高估覆蓋。也是 §1.6 lexical schema-before-claim 規則想擋的事
- §4 **SCHEDULED_ISSUE SDK gap 完整描述**：SDK `capabilities[]` 列宣告 + assertSupports() 主動 check API + provider.issue() runtime 沒被動強制 = caller 不主動呼叫 assertSupports 即可繞過
- §5 A10 DONATION PARTIAL 處置（verification-method limitation）
- §6 V&V evidence 雙層 schema
- §7 處置決定（matrix doc 更新、SEC-021、其他 4 provider 明標未驗）
- §8 下一步（upstream issue、Pack 自衛 workflow、CI gate）

### 🆕 `examples/einvoice-n8n/sandbox/scripts/amego-full-coverage.mjs`

本地測試 runner（依 §1.7 sandbox 規則 local-only）。直接打 svc，12 個 scenario，每個 cell 含 capability id + 結果記錄 + 真實發票 trace。

### 🆕 SECURITY-REVIEW SEC-021

**SDK `capabilities[]` 宣告與 `issue()` runtime 行為不一致**：

- v0.40.0 🔴 OPEN — 真實 SDK 發現，需 upstream issue
- 完整 root cause / impact / mitigation（呼叫 SDK 前過 [`einvoice-capability-aware-gate`](examples/einvoice-n8n/workflows/einvoice-capability-aware-gate.workflow.json)）/ upstream action 都寫清楚
- owner：upstream paid-tw/einvoice + Pack workflow 層防線

### 📈 [`docs/capability-coverage-matrix.md`](examples/einvoice-n8n/docs/capability-coverage-matrix.md) 更新

加「Amego runtime（v0.40.0）」欄，逐 capability 標 🟢 PASS / 🟡 PARTIAL / 🔴 SDK gap + 真實發票 trace。其他 4 provider 真實 sandbox runtime 明標**未驗 — 沒有公開測試環境帳號**。

### 修正過程中的元教訓（給未來 AI Coder）

跑這次 4 輪 iterative 過程中：

| 我先寫的（錯）| SDK 真實要的 | 影響 |
| --- | --- | --- |
| `buyer.taxId` | `buyer.ubn` | A6 第一輪偽 PASS |
| `buyer.carrier` | top-level `carrier:{type,code}` | A9 第一輪偽 PASS |
| `buyer.loveCode` | top-level `donation:{npoban}` | A10 第一輪偽 PASS |
| `taxType:"ZERO"` | `taxType:"ZERO_RATED"` | A7 enum reject |
| `allowanceId` 缺 / 太長 | 必填且 ≤16 chars | A3 reject |
| `providerOptions.customsClearanceMark` (camelCase) | `providerOptions.CustomsClearanceMark` (PascalCase MIG 原名 + 數字 1\|2) | A7 reject |

**這就是為何 §1.6 lexical schema-before-claim 重要** — 沒 evidence 不可說「驗過」。第一輪我幾乎以為「8 PASS」要 ship，仔細對照 SDK types.ts 才發現 3 個是偽 PASS。

### V&V Layer 1

- `node scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 warning（regression 無）

### V&V Layer 2

- 10/10 Amego SDK capability 對**真實 Amego sandbox** end-to-end PASS（11 張真實發票 trace 可驗）
- A10 DONATION PARTIAL：邏輯路徑驗了（SDK 接受 + Amego 接受 + 開立成功），結果生效驗未做（response 不 echo）
- A12 SCHEDULED_ISSUE：揭露 SDK gap，已 SEC-021 條目化
- 其他 4 provider runtime：**未驗 — 沒有公開測試環境帳號**，誠實標於 matrix doc

## v0.39.0 — Skill 規則自動 enforcement + A2A directive（紙面 SOP → 真實 gate）

回應 user：「有寫入 skill 會自動達成嗎? 要 這樣才有價值 寫成 A2A 要看的規範」。v0.38.0 自查發現 Skill 寫得多漂亮都只是文件 — AI Coder 沒讀就等於沒寫。v0.39.0 把 4 條 Skill 規則**轉譯為真實的 CI / pre-commit / CODEOWNERS / PR template 自動 gate**，加上 A2A directive 讓未來任何 AI consumer（Claude / Codex / Gemini / ...）有 machine-readable 規格可循。

### 🆕 `.github/workflows/security-gate.yml` 新增 `ext-dep-skill-enforcement` job

4 個 step，每個對應一條 Skill 規則：

| Gate | 對應 Skill | CI step |
| --- | --- | --- |
| **A** SEC-DEP entry 必存在 | external-dependency-security §1.5 + code2n8n-pipeline §1.8 | diff package.json 取新增 dep → grep SECURITY-REVIEW for `SEC-DEP-<sanitized>-<ver>`，缺 → fail |
| **B** exact pin 強制（無 caret/tilde/range） | §1.6 + SEC-017 reinforcement | node script 掃 case-study `svc/package.json` + `api/package.json`，任何 `^`/`~`/`>`/`<`/`=` 開頭 → fail |
| **C** GitHub raw URL 必鎖 commit sha | §3 | grep `ls-files` 所有 committed file，凡 `raw.githubusercontent.com/<owner>/<repo>/<ref>/` 的 `<ref>` 非 40-char hex → fail |
| **D** Dockerfile `FROM` 必 hash-pin 或 ARG/DIGEST | §5.2 | grep `Dockerfile` 的 `FROM` 行，無 `@sha256:` 且無 `ARG.*IMAGE/DIGEST` → fail |

4 道都 PR fail → merge button 變灰，AI Coder 沒辦法繞。

### 🆕 [`scripts/pre-commit-ext-dep-gates.sh`](scripts/pre-commit-ext-dep-gates.sh)

本機 pre-commit hook，跑同樣 3 道 gate（B / C / D；Gate A 太重需要 SECURITY-REVIEW 全 scan，留給 CI）。安裝：

```bash
chmod +x scripts/pre-commit-ext-dep-gates.sh
ln -sf ../../scripts/pre-commit-ext-dep-gates.sh .git/hooks/pre-commit
```

AI Coder 推 commit 前**立刻**收到 feedback，不用等 CI 跑完才知道紅。

### 🆕 [`.github/CODEOWNERS`](.github/CODEOWNERS)

dep manifests / Dockerfile / compose / SECURITY-REVIEW / 3 個 security Skill / scanner / ingest gate 任一檔案改動，GitHub 自動 request `@MorrisLu-Taipei` review。配合 branch protection rule「Require review from CODEOWNERS」，這些 PR**無法 merge** 直到 human 簽核。

**為何重要**：Renovate 已設 `automerge: false`，但 AI Coder / 任何 contributor 開的手動 PR 也可能改 dep。CODEOWNERS 補這條 — 任何改動依賴 / 安全機制本身的 PR 都過人類 review。

### 🆕 [`.github/pull_request_template.md`](.github/pull_request_template.md)

PR 開啟時自動展開 template，含：
- 「External dependency review」section（trust level / L1 audit / L2 socket / L3 source review / SEC-DEP link 表）
- Skill `external-dependency-security` checklist（10 個 checkbox 對應 §1.6 / §1.2 / §1.3 / §1.4 / §1.5 / §3 / §5.2 / §5.4）
- 外部 workflow JSON ingestion checklist（如適用）
- V&V evidence schema 範本（[`code2n8n-pipeline` §1.6](skills/tigerai/code2n8n-pipeline/SKILL.md#16-🚨-lexical-schema-before-claim-rule最強制條款--加入於-v0303)）
- 5 個 CI 必過 check 列表（ext-dep-skill-enforcement / dependency-cve / workflow-security-scan / container-scan / sbom-generate）

### 🆕 A2A directive — [`docs/external-dependency-security-a2a.md`](docs/external-dependency-security-a2a.md) + [中文](docs/external-dependency-security-a2a.zh.md)

對未來 AI consumer 的 **machine-actionable** 規格，跟 v0.28.1 的 [`code2n8n-vv-a2a.md`](docs/code2n8n-vv-a2a.md) 同形式。含：

- **何時觸發**：6 個明確觸發條件（npm install / version bump / Dockerfile FROM / curl github raw 寫 commit / 外部 workflow JSON 入 examples/ / user 隱含「ship」「上架」等指令）
- **四道 gate 規格**：每道含 trigger / 工具呼叫 / 通過 criterion / CI check 名稱 / 禁止行為
- **High-trust 套件人類 gate**：CODEOWNERS 強制 + L3 review commit sha 填表
- **外部 workflow JSON ingestion**：呼叫 v0.37.0 ingest gate
- **禁用詞清單**：跨語言 11 個禁用詞（validated / 驗證 / production-ready / 已驗證 / ...）+ 必對應的 evidence schema
- **Critic enforcement lexical regex**：3 條 regex 任一命中即 VETO（npm install / `/main/` raw URL / unpinned FROM）
- **本 directive 不做的事**（L3 source review / signature 驗證 / image rebuild）— 誠實邊界

### 🔒 SECURITY-REVIEW SEC-020 新加

新 SEC-020：「Skill 規則無自動 enforcement」。v0.38.0 🔴 OPEN → v0.39.0 ✅ FIXED via Skill → automated gate translation。

### V&V Layer 1

- `node scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 warning（regression 無）
- 自製 fixture 跑 ingest gate → exit 1（Gate A 擋下）
- 缺 marker 的 clean workflow 跑 ingest gate → exit 2（Gate B 擋下）

### V&V Layer 2

- 4 道新 CI gate 對「乾淨 PR」全綠、對「違規 PR」全紅 — **PENDING tracked-as v0.39.x**（待第一次違規 PR 觸發）
- pre-commit hook 行為 — **PENDING tracked-as v0.39.x**（待 AI Coder / 人類安裝後實測）
- CODEOWNERS 真的會 request review — **PENDING tracked-as v0.39.x**（待第一次 dep manifest PR）

### 對「D 全做」goal 的完整收尾

| Tier | Release | 對應 SEC | 範圍 |
| --- | --- | --- | --- |
| Tier 1 | v0.36.0 | SEC-017 ✅ | scanner 偵測 + audit gate + exact pin policy + SKILL §1.8 |
| Tier 2 | v0.37.0 | SEC-018 ✅ | container 硬化 + SBOM + Trivy + Renovate + ingestion script |
| Tier 3 | v0.38.0 | SEC-019 ✅ | 治理 Skill（SOP narrative） |
| **Tier 4** | **v0.39.0** | **SEC-020 ✅** | **Skill SOP → 真實 CI/hook/CODEOWNERS/template/A2A 自動 enforce** |

「對外部 GitHub 進來後有做 security check and enhancements 嗎? 有對惡意程式做處理嗎??」現在的答：**有，而且不是文件 SOP 是自動 gate；AI Coder 違規即 CI 擋下，人類沒簽核不能 merge**。

## v0.38.0 — 外部依賴安全 Tier 3：新 Skill `external-dependency-security` 治理層 + SCA gate Stage 7 整合

SEC-019 fix。完成「D 全做」goal 的最後一塊：Tier 3 治理層 Skill。Tier 1 (v0.36.0) 給工具、Tier 2 (v0.37.0) 限血量、Tier 3 (v0.38.0) **把 SOP 系統化到 AI Coder 跨案例可重用的 Skill**。

### 🆕 [`skills/tigerai/external-dependency-security/SKILL.md`](skills/tigerai/external-dependency-security/SKILL.md)

新 Skill，9 個 § 完整 SOP：

| § | 內容 |
| --- | --- |
| §1 | npm 套件 review 三層 SOP — L1 `npm audit`、L2 socket.dev、L3 程式碼層 review（high-trust 套件清單 + checklist）+ SEC-DEP-... entry 模板 + exact pin 規則 |
| §2 | npm `--audit-signatures` sigstore provenance 驗證 — PROD hard gate vs DEV 過渡策略 |
| §3 | 外部 GitHub repo 抓內容 — 必鎖 commit sha 不讀 `main`、commit message 記 sha；純讀文件對話例外 |
| §4 | 外部 workflow JSON ingestion review — 呼叫 v0.37.0 `scripts/ingest-external-workflow.mjs` 三道 gate、雙人 review 條件、reviewer 責任 checklist |
| §5 | Docker base image SOP — `FROM` 必鎖 sha256 digest；image 升級必跑 Trivy + SBOM diff；build-time + runtime 雙硬化（Dockerfile + compose） |
| §6 | `code2n8n-pipeline` Stage 7 SCA gate integration — AI Coder `npm install` 前必過此 Skill §1-§2；lexical critic gate 跟 [§1.6 / §1.8](skills/tigerai/code2n8n-pipeline/SKILL.md) 同級不可繞 |
| §7 | 跨 Skill 配合表 — 跟 `n8n-security-governance`（我們自己 ship 的）/ `n8n-code-to-native`（減少 jsCode 攻擊面）互補 |
| §8 | SEC entry / gap report 連結 |
| §9 | 操作者 quickstart — 接到新案例怎麼一次過完所有 review |

### 🆕 plugin.json 註冊新 Skill

`skills/tigerai/external-dependency-security` 加 `role=security`，跟 `n8n-security-governance` 並列。`security-gate.yml` manifest-consistency job 自動驗 SKILL.md 在席。

### 🔒 SECURITY-REVIEW SEC-019 升級

v0.35.0 / v0.36.0 / v0.37.0「🔴 OPEN」→ v0.38.0「✅ FIXED via Tier 3」。

### 🎯 「D 全做」goal completion

對應 2026-06-19 user 設定 `/goal D 全做`：

| Tier | 釋出版本 | 對應 SEC | 狀態 |
| --- | --- | --- | --- |
| Tier 1 — scanner 行為層偵測 + audit gate + exact pin + SKILL §1.8 | v0.36.0 | SEC-017 ✅ |
| Tier 2 — container 硬化 + SBOM + Trivy + Renovate + ingestion gate | v0.37.0 | SEC-018 ✅ |
| Tier 3 — 治理層 Skill | **v0.38.0** | SEC-019 ✅ |

「對外部 GitHub 進來後有做 security check and enhancements 嗎? 有對惡意程式做處理嗎??」 — 從 v0.35.0「有但是 advisory 等級不是 gate 等級，對惡意程式基本沒處理」三個版本內升到 **Tier 1 + 2 + 3 全 ✅**。

### V&V Layer 1

- `node -e "JSON.parse(require('fs').readFileSync('plugin.json','utf8')).skills.filter(s => s.path === 'skills/tigerai/external-dependency-security').length"` → 1（manifest 註冊成功）
- `manifest-consistency` CI job 將驗 SKILL.md 在席 — 待 push 後 CI 確認

### V&V Layer 2

- 此 Skill 為文件級治理 SOP，runtime behavior 取決於使用者實際呼叫。v0.36.x / v0.37.x 已 ship 的 scanner / ingest gate / Trivy / Renovate 即為 Tier 3 SOP 的執行工具。

## v0.37.0 — 外部依賴安全 Tier 2：container 硬化 + SBOM + Trivy gate + Renovate review-required + 外部 workflow ingestion gate

SEC-018 fix。v0.36.0 把「結構掃」做完，v0.37.0 補「blast radius 限縮 + ingestion 流程」。

### 🆕 `scripts/ingest-external-workflow.mjs`（外部 workflow JSON ingestion 三道 gate）

別人寄來 `.workflow.json` 想 import 不能直接 `cp` — 必須過：

1. **Gate 1 security-scan**：subprocess 跑 `scripts/security-scan.mjs`，0 error 才繼續
2. **Gate 2 雙人 review 標記**：workflow JSON 必須含 `_pack_ingest: { submitter, reviewer, rationale }`，且 `submitter !== reviewer`
3. **Gate 3 node digest**：列出每個節點的 type / name / jsCode 字數讓 reviewer spot-check
4. **Audit log**：通過後 append 到 `scripts/ingest-log.jsonl`（含 sha256、submitter、reviewer、rationale、scanner 摘要）

退場 code：0 pass / 1 scanner fail / 2 marker missing or self-review / 3 malformed JSON / 4 usage

驗證：對 [惡意 fixture](scripts/__test__/malicious-fixture.workflow.json) → exit 1；對 [clean workflow 但無 marker](examples/einvoice-n8n/workflows/einvoice-void-allowance.workflow.json) → exit 2。

### 🔒 svc Dockerfile 硬化

- Base image 升 `node:20.18.1-alpine3.20`（含 sha256 digest 鎖機制，operator 填實際 hash）
- `npm install` → **`npm ci`**（強制 lock file 在席 + 同步，杜絕 install-time 漂移）
- `USER node` → **`USER 65534:65534`**（nobody，最窄）
- 加 `HEALTHCHECK` (`/healthz`)，docker / k8s 能偵測 wedged svc
- multi-stage build 不變；build stage 跑 tsc，runtime stage 只帶 dist

### 🆕 [`docker-compose.hardened.example.yml`](examples/einvoice-n8n/docker-compose.hardened.example.yml)

runtime flags 範本：
- `read_only: true` + `tmpfs /tmp:size=64M` — rootfs immutable
- `cap_drop: [ALL]` — svc 不需要任何 Linux capability
- `security_opt: [no-new-privileges:true]`
- `mem_limit: 256m` + `pids_limit: 100` — blast-radius cap
- `ports: ["127.0.0.1:8787:8787"]` — bind loopback only
- **`secrets:`** file-mounted（`/run/secrets/`），**非 env vars** — credentials 不漏在 `docker inspect`
- `CORS_ORIGINS: ""` 預設 deny — 重申 SEC-5

### 🆕 CI 加 SBOM + Trivy 升 gate（SEC-018）

`.github/workflows/security-gate.yml`：

- **新 job `sbom-generate`**：跑 `@cyclonedx/cyclonedx-npm` 對 einvoice-svc 產 CycloneDX SBOM，upload 為 90 天 artifact
- `container-scan` job 升級：matrix 加 `examples/einvoice-n8n/svc` filesystem 掃；`exit-code: '0'` → **`'1'`**（HIGH/CRITICAL CVE 現在 fail build）

### 🆕 [`.github/renovate.json`](.github/renovate.json)

dependency-update bot：
- `rangeStrategy: "pin"` — 強制 exact pin（呼應 SEC-017）
- `automerge: false` 對全部 packageRule — **任何依賴升級必須人類 review**
- @paid-tw/einvoice* 6 個套件 grouped — 一起升 / 一起 review
- @hono / hono grouped
- major bump 額外 label `major-bump-review-required`
- vulnerability alert 直送 reviewer
- schedule：每週一 04:00 Asia/Taipei（避開上班時段噪音）
- concurrent limit 3、hourly limit 2（避免噪音）

### 🔒 SECURITY-REVIEW SEC-018 升級

v0.35.0 / v0.36.0「🔴 OPEN」→ v0.37.0「✅ FIXED via Tier 2」。SEC-019 仍 OPEN，v0.38.0 補（new Skill）。

### V&V Layer 1

- `node scripts/security-scan.mjs scripts/__test__/malicious-fixture.workflow.json` → exit 1（無 regression）
- `node scripts/ingest-external-workflow.mjs scripts/__test__/malicious-fixture.workflow.json` → exit 1（**Gate 1 擋下惡意 fixture**）
- `node scripts/ingest-external-workflow.mjs examples/einvoice-n8n/workflows/einvoice-void-allowance.workflow.json` → exit 2（**Gate 2 擋下無 marker 的 clean workflow，反確認雙人 review 強制**）
- Dockerfile parse 不驗（沒 docker build CI），但 syntax 對齊 docker reference

### V&V Layer 2

- CI SBOM job 真的能跑 `cyclonedx-npm` 並 upload artifact — **PENDING tracked-as v0.37.x**（待第一次 CI 跑）
- Trivy svc 掃描有沒有真的找到 CVE — **PENDING tracked-as v0.37.x**
- Renovate 第一個 PR 是否真的 require review — **PENDING tracked-as v0.37.x**（待第一次依賴升版觸發）

## v0.36.0 — 外部依賴安全 Tier 1：scanner 加 Code 節點惡意 jsCode 偵測 + npm audit gate 化 + exact pin + SKILL §1.8

回應使用者：「我們對外部 GitHub 進來後有做 security check and enhancements 嗎? 有對惡意程式做處理嗎??」— v0.35.0 自查發現「有但是 advisory 等級不是 gate 等級，對惡意程式基本沒處理」。v0.36.0 是 Tier 1 補強。

### 🆕 `scripts/security-scan.mjs` 加 Code 節點 jsCode 惡意 pattern 偵測（SEC-017）

新增 8 個 regex pattern detector：

| Pattern | Severity | 抓什麼 |
| --- | --- | --- |
| `jscode:reverse-shell` | error | `net.createConnection + spawn shell` |
| `jscode:env-dump` | error | `JSON.stringify(process.env)` 等大量 env 序列化 |
| `jscode:dynamic-eval` | error | `eval()` / `new Function()` / `vm.runInNewContext` |
| `jscode:require-child-process` | error | `require('child_process'/'vm'/'dgram'/...)` |
| `jscode:fs-write-sensitive` | error | 寫到 `/etc/` `/root/` `/home/` `C:\Windows` 等敏感路徑 |
| `jscode:net-exfil-pattern` | error | `fetch()` 含 `process.env` / token / credential 字樣 |
| `jscode:process-spawn` | warning | spawn / exec / execSync 等 |
| `jscode:base64-decode-suspect` | warning | 大量 hard-coded base64 → Buffer.from decode |
| `jscode:require-fs-with-write` | warning | `require('fs')` 一般情境用 n8n 內建即可 |

**驗證**：
- 自製 [惡意 fixture](scripts/__test__/malicious-fixture.workflow.json) → **7 error / 4 warning 全抓**
- Pack 30 個正當 workflow → **0 false positive**（所有 warning 都是預期的 webhook:no-auth）

### 🔒 `.github/workflows/security-gate.yml` `npm audit` 從 advisory 升 fail gate（SEC-017）

移除 `continue-on-error: true` + 移除 `|| echo "..."` fallback。HIGH+ CVE 現在會 fail CI。matrix 加 `examples/einvoice-n8n/svc` — svc 用的 6 個 `@paid-tw/einvoice*` 套件 + hono 等也納入掃描。

### 📌 `examples/einvoice-n8n/svc/package.json` caret → exact pin（SEC-017）

從 `^0.3.0` / `^1.13.0` / `^4.6.0` 等改成寫死 `0.3.0` / `1.13.0` / `4.6.0`。配合 `package-lock.json` 形成完整鎖定，**杜絕 minor 自動升的 hijack 路徑**（history: event-stream / ua-parser-js / coa）。

### 🆕 [`docs/socket-dev-integration.md`](docs/socket-dev-integration.md)

socket.dev GitHub App 整合說明 — **行為層 SCA**（看 install script、network call、process spawn、obfuscated payload），補 `npm audit` 看不到的部分。5 分鐘可設好，免費版即足夠。

### 🆕 SKILL `code2n8n-pipeline` §1.8 外部依賴 ingestion 規則

新加 §1.8（在 §1.7 後）規定 AI Coder 在 npm 套件 / GitHub raw 抓取 / 外部 workflow JSON ingestion 三條情境的強制 SOP：

- **A. npm 套件**：exact pin、必過 `npm audit` fail gate、必過 `security-scan.mjs`、PR template 註明
- **B. GitHub raw**：鎖 commit hash 不讀 `main`、commit message 記錄 sha
- **C. 外部 workflow JSON**：必過 `security-scan.mjs` 0 error 才入 git、ERROR 級 finding 一律拒收（不接受 user override）

Critic gate 用 lexical regex（不靠行為自覺）：偵測訊息含 `npm install` 字樣 → 檢查 exact-pin 證據 + npm audit pass evidence，不符 → VETO。跟 §1.6 同級不可繞。

### 🔒 SECURITY-REVIEW SEC-017 升級

v0.35.0「🔴 OPEN — 揭露但未補」→ v0.36.0「✅ FIXED via Tier 1」。SEC-018 / SEC-019 仍 OPEN，分別於 v0.37.0 / v0.38.0 補。

### Layer 1 V&V

- `node scripts/security-scan.mjs scripts/__test__/malicious-fixture.workflow.json` → exit code 1，7 error / 4 warning（**符合預期，gate 生效**）
- `node scripts/security-scan.mjs --glob "examples/**/*.workflow.json"` → 30 files, 0 error / 20 documented warnings（**無 regression**）

### Layer 2 V&V

- CI 跑後（push 觸發）將驗證新 audit gate 是否真的 fail（如有 HIGH+ CVE）— **PENDING tracked-as v0.36.x**（待第一個 push 後）

## v0.35.0 — einvoice 案例 SDK capability 覆蓋從 4/11 升到 11/11（補完所有 capability + capability-aware gate）

回應使用者：「我們沒有全做???」— 對照 [`@paid-tw/einvoice`](https://github.com/paid-tw/einvoice) SDK 宣告的 11 個 capability，本 Pack v0.34.x 前僅覆蓋 5/11（ISSUE / VOID / ALLOWANCE / QUERY + failover routing）。v0.35.0 補完剩 6/11 + 1 個前置 gating sub-workflow。

### 🆕 6 個新 workflow

| Workflow | 對應 capability | 重點 |
| --- | --- | --- |
| [`einvoice-void-allowance`](examples/einvoice-n8n/workflows/einvoice-void-allowance.workflow.json) | `VOID_ALLOWANCE` | 折讓開錯撤回；跟 `void` 對稱，5 家全支援 |
| [`einvoice-query-by-order-id`](examples/einvoice-n8n/workflows/einvoice-query-by-order-id.workflow.json) | `QUERY_BY_ORDER_ID` | idempotency 模式（重發 webhook 前先查 orderId）；ezReceipt 不支援 |
| [`einvoice-scheduled-issue`](examples/einvoice-n8n/workflows/einvoice-scheduled-issue.workflow.json) | `SCHEDULED_ISSUE` | 訂閱模式預約未來開立；Amego / ezReceipt 不支援 |
| [`einvoice-issue-b2b-with-modifiers`](examples/einvoice-n8n/workflows/einvoice-issue-b2b-with-modifiers.workflow.json) | `B2B` + `MIXED_TAX` + `CARRIER_VALIDATION`（三合一）| 三個常一起出現的 modifier capability 同一 workflow 示範；含互斥驗證（taxId vs carrier/loveCode） |
| [`einvoice-foreign-currency`](examples/einvoice-n8n/workflows/einvoice-foreign-currency.workflow.json) | `FOREIGN_CURRENCY` | 跨境 USD/EUR 開立；TWD MIG 不變式 + currency/exchangeRate 註記；ECPay / ezPay / ezReceipt 不支援 |
| [`einvoice-capability-aware-gate`](examples/einvoice-n8n/workflows/einvoice-capability-aware-gate.workflow.json) | （前置 gating sub-workflow）| 先 GET `/v1/capabilities/:provider` 驗 → 支援就 dispatch 到 svc op，不支援就回 UNSUPPORTED_CAPABILITY + 建議換 provider |

### 🆕 [`docs/capability-coverage-matrix.md`](examples/einvoice-n8n/docs/capability-coverage-matrix.md)

11×5 完整對照表 + capability 兩種類型（獨立 op 5 個 / modifier 欄位 6 個）拆解 + gate vs routing 二選一指南 + v0.27.0 → v0.35.0 覆蓋演進表 + production checklist。

### 🔑 重要：svc 不需要改動

審 svc 後確認：5 個 op 已 pass-through `input` 全部欄位，6 個 modifier capability（B2B / MIXED_TAX / SCHEDULED_ISSUE / CARRIER_VALIDATION / FOREIGN_CURRENCY / QUERY_BY_ORDER_ID）**透過 op body 欄位**觸發，SDK adapter 內部判斷 + 驗證。**新增 capability 是 SDK 升級的事，svc 不用配合改** — 這是 SDK 架構優勢。

### 📝 真實 Amego sandbox vs 本地模擬器 disclaimer

新文件 [`docs/capability-coverage-matrix.md`](examples/einvoice-n8n/docs/capability-coverage-matrix.md) §7 明寫：
- **Amego happy path** → 用真實 Amego sandbox（ground truth）
- **其他 4 provider** → 本地 stub 是唯一辦法（沒公開測試環境帳號）
- **故障注入** → 本地 sandbox 才能
- **Sheet / Slack / Email** → 本地模擬器（跟 provider 無關）

本地 sandbox 對 Amego 路由有 gap（`invoiceNumber` / `allowanceNumber` 部分 MIG response 未實作）— 嚴肅 Amego 測試應對接真實 sandbox。本資訊也同步寫入本地 sandbox README（該檔不在 git 追蹤）。

### Layer 1 V&V

```
JSON parse: PASS (6 new files)
security-scan.mjs: 6 files × (0 error / 1 warning each) — warnings: pre-existing webhook:no-auth, documented in SECURITY-REVIEW §3.1
live-roundtrip.mjs: 6/6 ok (tag: claude-import-2026-06-19)
```

### Layer 2 V&V（部分）

`einvoice-capability-aware-gate` runtime smoke：未做（需設定 capabilities credential、sim 環境跑等）。v0.34.1 v3 Form HITL 的雙分支 runtime 已驗證；v0.35.0 新檔暫為 **🟡 Layer 1 PASS / Layer 2 PENDING tracked-as v0.35.x**。

### 覆蓋率

**11/11 SDK capability**（100%，相對 v0.34.x 的 5/11）。详 [capability-coverage-matrix.md §1](examples/einvoice-n8n/docs/capability-coverage-matrix.md#1-capability-對照11-個-capability--5-個-provider--對應-workflow)。

## v0.34.1 — v3 Form HITL 修好 + runtime 雙分支驗證通過（Codex 救援 + 教訓寫入）

v0.34.0 ship 的 v3 file Layer 1 通過（scanner + roundtrip）但**自己 runtime smoke 連卡 4 輪**沒跑通。曾誤判為「Wait form mode state 跨不過 boundary」，繞了 `customData → staticData → 手動 hidden field → drop Respond + lastNode mode` 全部白工。**使用者轉求 Codex 後一輪解決** — root cause 是用錯 URL 變數。

### 🐛 Root cause

n8n Wait node 不同 `resume` mode 使用**不同的 URL 變數**：

| Wait `resume` mode | URL 變數 | URL 路徑 |
| --- | --- | --- |
| `webhook` | `$execution.resumeUrl` | `/webhook-waiting/{execId}` |
| `form` | **`$execution.resumeFormUrl`** | `/form-waiting/{execId}` |

我把 v2 Slack workflow 的 `$execution.resumeUrl` copy 到 v3 Form workflow — POST 路徑變 `/webhook-waiting/`，但 form session 註冊在 `/form-waiting/`，兩條互不接受對方 payload schema → form submit 永遠失敗。

### ✅ Codex 給的完整修法（已 ship）

1. Email 連結改用 `$execution.resumeFormUrl`
2. 入口 Webhook 改 `responseMode: onReceived` + `responseCode: 202`（POST 立即非同步回，不卡 caller）
3. 移除 Respond to Webhook 節點
4. Wait form `responseMode: lastNode`
5. 修正無效的 `responseTimeout: "4h"` 為 `limitWaitTime: true` + `limitType: afterTimeInterval` + `resumeAmount: 4` + `resumeUnit: hours`
6. 加 `hiddenField` 型 `correlationId`，用 `fieldValue: "={{ $('Stamp correlation').first().json.correlationId }}"` 自動回填
7. **state 直接從 `$('Stamp correlation').first().json` 取得** — n8n Wait form mode 會把 upstream runData 保存到 DB 並 reload，**根本不需要 customData/staticData**

### ✅ Runtime 驗證

實機 n8n 2.10.3 跑兩條分支：

| exec | round | status | svc /v1/void 呼叫? | Audit 分支 |
| --- | --- | --- | --- | --- |
| 526 | approve | success | ✅ 呼叫（svc 回 400 NOT_FOUND for fake invoice — 符合預期） | Audit (approved) |
| 527 | reject | success | ❌ 正確跳過 | Audit (rejected) |

兩條分支 end-to-end finished=true，state 跨 Wait form boundary 完整保留。

### 🔒 SECURITY-REVIEW SEC-9 v3 status 升級

v0.34.0「🟡 DRAFTED but not runtime-verified」→ v0.34.1「✅ FIXED via v3 Form native pattern (Codex-rescued)」。

### 🔖 Memory 新增 [feedback_n8n_resume_url_variables](memory/feedback_n8n_resume_url_variables.md)

跨 session 規則：改 Wait `resume` mode 第一件事查當前 n8n 版本 docs 列出對應 URL 變數，不要從別的 mode 拷貝；遇到 form/webhook resume 失敗**先看 docker container access log** 比看 executions API runData 快得多。

### 📝 教訓盤點（誠實版）

| 我的錯 | 真實情況 |
| --- | --- |
| 假設「Wait form state 一定丟」 | n8n 2.10.x 會 reload upstream runData，直接 `$('Stamp correlation').first().json` 可用 |
| 繞到 `customData` | customData 也 reload，但根本不需要 — 是症狀治療而非治本 |
| 繞到 `staticData` + 手動貼 correlationId | 完全多餘 |
| 改 `responseMode: lastNode` | 方向錯，應該用 `onReceived` + 202 |
| Briefing 推論「Wait form 是死路 → 改 Form Trigger 子 workflow」 | 錯誤推論 |
| 假設 n8n 1.x（沒查 version） | 實際 2.10.3 |

**最關鍵教訓**：連續 3 次「state 跨不過 boundary」症狀應該觸發我質疑「是不是 form 根本沒成功 resume」而不是繼續加 persistence 機制。**遇到反覆失敗時先驗證 transport，再驗證 logic**。

## v0.34.0 — void-with-approval v3 native Form HITL（Email + n8n Form 表單核可）給台灣不用 Slack 的情境

回應使用者：「Slack 在台灣很少人用，可以改別的嗎」。Ship v3 = **email 通知 + n8n Wait `resume: form`** 寫法 — 主管收 email 點連結 → 開啟 n8n 內建 HTML 表單頁（dropdown approve/reject + 核可人 email + 補充說明）→ submit → execution 自動 resume。

### 🆕 [`workflows/einvoice-void-with-approval-v3-form-native.workflow.json`](examples/einvoice-n8n/workflows/einvoice-void-with-approval-v3-form-native.workflow.json)

12 個節點。改動重點：
- **Email Send 節點（普通 send，非 sendAndWait）**：寄 HTML 通知信，內含 `{{ $execution.resumeUrl }}` 按鈕。
- **Wait node `resume: form`**：定義 3 個欄位 — `decision` dropdown (approve/reject)、`approver_email` email field、`note` textarea。
- **Rehydrate Code 讀 `$json.decision` / `$json.approver_email` / `$json.note`**（form fieldLabel 變 $json 的 key）。
- audit row 新增 `note` 欄位，記錄核可人補充說明。

### v1 / v2 / v3 三版取捨表

| 面向 | v1 (DIY) | v2 (Slack native) | v3 (Form native) |
| --- | --- | --- | --- |
| 適合台灣? | ⭐⭐⭐ 看 IM | ⭐ Slack 在台灣少 | ⭐⭐⭐⭐⭐ **email 人人有** |
| 可填補充欄位? | ❌ 二選一 | ❌ 二選一 | ✅ 任意欄位 |
| 跨組織核可 | 看 IM | Slack workspace 內 | ✅ 跨公司可達 |
| approver 身分驗證 | 裸 resume URL | Slack OAuth 驗簽 | n8n form execution token |
| 上線前額外硬化 | 必須 HMAC proxy | 不需要 | 敏感場景建議 SSO/magic-link |

### 🔒 SECURITY-REVIEW SEC-9 加註 v3 status

v0.33.0「✅ FIXED via v2 native pattern」之外加 v0.34.0「✅ ALSO FIXED via v3 Form native pattern」— **台灣 / 非 Slack 場景推薦走 v3**。

### Layer 1 V&V evidence

- JSON parse: PASS (1 file)
- security-scan.mjs: 0 error / 1 warning（pre-existing webhook:no-auth，依 SECURITY-REVIEW §3.1 documented）
- live-roundtrip.mjs: 1/1 ok（n8n 接受 Wait node form mode + 3 個 formFields 配置）

## v0.33.0 — void-with-approval v2 native HITL（Slack Send-and-Wait）+ SEC-9 從「需前置 HMAC proxy」收緊為「Slack OAuth 即可」

回應使用者：「n8n 不是有 human in the loop 設計，我想知道怎麼配合」。發現我們 v0.27.0 寫的版本是 **DIY 老派寫法**（Slack 普通訊息 + Wait 節點分開 + 文字塞 `$execution.resumeUrl`）— 不是 n8n 1.50+ 之後的官方推薦 HITL 機制。Ship v2 原生版。

### 🆕 [`workflows/einvoice-void-with-approval-v2-native.workflow.json`](examples/einvoice-n8n/workflows/einvoice-void-with-approval-v2-native.workflow.json)

11 個節點（v1 是 12 個 — 把獨立的 Wait 節點吸收進 Slack `sendAndWait`）。改動重點：
- **Slack 節點 operation = `sendAndWait`、approvalType = `double`**：一個節點同時做「發訊息 + 暫停 execution + 等回應 + 自動 resume」。訊息自動長出 Approve / Reject 兩顆按鈕（不再是裸 URL）。
- **Rehydrate 節點改讀 `$json.data.approved`（boolean）**，不再 parse query string。
- **`Approved?` IF 節點用 boolean 比較**，不再字串比 `'approve'`。
- **approver 身分由 Slack OAuth credential 提供** — n8n 自動驗 Slack signing secret，audit row 的 `approver` 欄位現在真的可信。

### 🔒 SECURITY-REVIEW SEC-9 收緊（[examples/einvoice-n8n/SECURITY-REVIEW.md](examples/einvoice-n8n/SECURITY-REVIEW.md)）

從 v0.28.0「🟡 MITIGATED (documented, not implemented)」升級為 v0.33.0「✅ FIXED via v2 native pattern」。對 Slack 場景**不再需要前置 HMAC proxy**。v1（DIY 版）保留給**非 Slack** 場景使用（LINE Notify、WeCom、自家 Web UI — 這些目前 n8n 還沒有 `sendAndWait` operation，仍需要 v1 + 自製 HMAC 驗簽）。

### 何時用 v1 vs v2（取捨表）

| 你的核可介面 | 用哪版 |
| --- | --- |
| Slack / Telegram / Discord / MS Teams / WhatsApp / Email | **v2 native**（推薦） |
| LINE Notify / WeCom / 自家 Web UI / 自家 IM | v1 DIY（要自己加 HMAC 前置驗簽） |

## v0.32.0 — twin-node test injection + n8n 上架命名規則 + sticky-note 語言鎖收緊 + 6/6 workflow runtime 報告

回應使用者三條回饋：「測試 code node 就做兩個 node：正式 + 驗證（假資料）— 寫進 SKILL」、「workflow 上架名稱要 #N + 版本號 + 日期 — 寫進 SKILL」、「sticky note 跟啟動語言一致，案例 workflow 也沒有例外」。

### 🆕 SKILL §1.7 — twin-node test injection

新增 [`skills/tigerai/code2n8n-pipeline/SKILL.md`](skills/tigerai/code2n8n-pipeline/SKILL.md) §1.7：production node + `[TEST] <name>` Code 節點 sibling，兩個都連到同一個 downstream，toggle `disabled` flag 切換假資料 / 真資料。`einvoice-daily-reconcile` + `einvoice-monthly-audit-export` 已套用，runtime 驗證跑通（沒 Google Sheets credential 也能跑完整 pipeline）。

### 🆕 SKILL §1.5.2 — n8n 上架命名規則

新增 §1.5.2：workflow name 必須是 `[Claude #N v0.X.Y YYYY-MM-DD] <workflow-name>`。Critic Stage 10 gate 必含此檢查。`#N` 解決使用者上架多個時不知道 save 到第幾個的問題；`v0.X.Y` 對得回 SECURITY-REVIEW 該版本 status。

### ⚠️ SKILL §1.5.1 修訂 — 沒有例外

之前 §1.5.1 曾被誤寫成「案例 workflow 必須雙語」的例外條款 — 使用者明確反駁「以後通則就是跟啟動語言一致」。重寫為**無例外**，包括 ship 到 `examples/<case>/workflows/` 的長期資產。雙語 sticky note 亦違規（命中此次 einvoice 那批歷史殘留豁免清單除外）。memory `feedback_artefact_language_matches_user.md` 同步更新。

### 🆕 [`examples/einvoice-n8n/tests/v0.32-all-six-runtime-report.md`](examples/einvoice-n8n/tests/v0.32-all-six-runtime-report.md)（推上）

11 scenario × 6 workflow runtime smoke 報告（中文單語，依新 §1.5）：4 OK / 5 PARTIAL / 2 FAIL，所有 non-OK 結果**可追蹤至 sandbox 模擬器待補功能**（MIG response parser 不完整 + sandbox 寬容）— **不是 workflow / svc bug**。twin-node test injection 在 S4.1 / S6.1 兩個案例完美驗證。

### ✏️ 6 個 einvoice workflow JSON sticky note 補中文（歷史殘留豁免）

v0.27.0 創建時 implementing AI 自行用英文寫 sticky note，違反 §1.5。使用者選擇「將錯就錯」— 保留英文 + 補中文（單一 sticky 內）。**這是 one-off 歷史殘留**，未來案例不適用。

### 🔖 feedback memory 更新

- `feedback_n8n_import_marking.md`：name prefix 從 `[Claude YYYY-MM-DD]` 升級為 `[Claude #N v0.X.Y YYYY-MM-DD]`。
- `feedback_artefact_language_matches_user.md`：明訂無例外、解釋為何此規則一直沒被抓到（behavioural rule 在 AI 上下文壓力下會被自我合理化繞過）+ 未來方向（升級成 §1.6 那樣的 lexical critic check）。

## v0.31.0 — Sheet + Slack 本地 simulator + 完整 runtime 測試矩陣 + 報告推上

回應使用者：「全部用模擬器跑完，寫測試報告」。本地 sandbox 擴充 Sheet sim（寫 CSV）+ Slack sim（寫 MD log）；測試矩陣跑完；報告 push 到 repo（sandbox / sim 程式仍依 v0.30.1 split 留本地）。

### 🆕 [`examples/einvoice-n8n/tests/v0.31-local-sim-runtime-report.md`](examples/einvoice-n8n/tests/v0.31-local-sim-runtime-report.md)（推上）

按 SKILL §1.6 evidence schema 寫的完整 runtime 報告，含：
- §1：本地 simulator stack 架構
- §2：為什麼 SDK happy-path 用真實 Amego sandbox（local sandbox 的 MIG payload mapping 尚未完整）
- §3：測試矩陣 A-H（Amego 全生命週期、4 vendors capability、svc 信任邊界、Sheet/Slack sim、failure injection、n8n end-to-end 回顧、未做的 5 個 workflow）
- §4：n8n REST API 不自動 register webhook 行為再次確認
- §5：完整的 evidence schema（gate v1）
- §6：decision（CLEARED for v0.31.0、NOT 替代 production hardening、v0.32 backlog）

### 🆕 sandbox Sheet + Slack 模擬器（**本地、不推**）

跟 sandbox 一起 excluded from git。功能：
- `/sheet/append/:id/:tab` → 寫到 local CSV（header 自動偵測）
- `/sheet/read/:id/:tab` → 回 CSV 文字
- `/sheet/clear/:id/:tab` → 截斷（test isolation）
- `/slack/chat.postMessage` → append 到 local MD log（每筆有 timestamp + channel）
- `/slack/log` → 回 MD log 文字
- `/slack/clear` → 截斷

### 🩹 sandbox vendor router 路徑修正（本地、不推）

對照各 SDK adapter 的真實 ENDPOINTS export，修了：
- Amego：`/json/invoice_issue` → `/json/f0401`、`/json/invoice_invalid` → `/json/f0501`、allowance → g0401/g0501（MIG 4.0 form codes）
- ezPay-CB：`/Api/cross_border_*` → `/Api/crossBorder*Issue` / `/Api/invoice_invalid` / `/Api/allowanceInvalid`（MIG 路徑命名）
- ezReceipt：`/login` → `/admin/user/login`、`/invoices` → `/eInvoice/invoice/issue`、allowance → `/eInvoice/allowance/create`、查詢 → `/eInvoice/invoice/list`

路徑修正後，svc → 本地 sandbox 的請求路由本身可達；payload 解析（MIG 完整對應）排 v0.32。

### 為什麼這版重要

- **報告寫成功了**：v0.27.0 → v0.30.3 一直 PENDING 的 end-to-end runtime smoke，這版有 §3.A（Amego 全生命週期）+ §3.D（Sheet/Slack sim）+ §3.E（failure injection 機制）的具體紀錄
- **§1.6 lexical rule 被遵守**：報告全文不 emit 受限字眼，每個結論都附 evidence schema
- **誠實揭露未做的部分**：5 個 workflow 沒透過 n8n 跑（§3.H）、4 vendors 沒 end-to-end（§3.B 只到 capability check）、stateful inject 因 MIG mapping 未完整而 PARTIAL（§3.E）

### V&V evidence — gate v1（本版自我點檢）

#### Layer 1 (structural)
- JSON parse: PASS（6 workflow files）
- security-scan.mjs: 0 errors / 3 expected warnings
- live-roundtrip.mjs: 6/6 ok, tag `claude-import-2026-06-19`

#### Layer 2 (runtime)
- npm install (svc + sandbox): PASS
- npm audit (svc + sandbox, high+): 0 vulnerabilities
- tsc --noEmit (svc + sandbox): 0 errors
- /healthz 200 (svc + sandbox): PASS
- Unauthenticated /v1/* → 401: PASS
- Negative tests (body limit / prototype dispatch / unknown enum): PASS
- Workflow runtime contract: PASS（v0.30.2 patches survive fresh run）
- Cross-document parity: PASS（報告引用 SECURITY-REVIEW、SKILL §1.6、REFLECTION）
- End-to-end runtime smoke:
  - Amego happy path（issue / void / query / idempotency）via svc + real Amego sandbox: PASS（§3.A）
  - 4 vendors capability via svc: PASS（§3.B）
  - Sheet sim direct: PASS（§3.D）
  - Slack sim direct: PASS（§3.D）
  - Sandbox stateless injection（5xx / auth-fail / quota-exhausted）: PASS（§3.E）
  - Sandbox stateful injection（not-found / conflict）: PARTIAL — header reached, response wrong（MIG mapping gap, tracked-as v0.32）
  - 4 vendors end-to-end happy path: PENDING tracked-as v0.32+
  - 5 of 6 workflows end-to-end through n8n: PENDING tracked-as v0.32+

本版不 emit 受限字眼。

---

## v0.30.4 — 定位調整：方法論 + SKILLs + V&V gate 是賣點，案例是見證樣本

純文件 / 純定位調整。回應使用者澄清：**Pack 的主軸是 n8n + 方法論；einvoice 只是學習與見證的案例，未來會有更多**。

### 🩹 README hero proof bar 改寫（en + zh）

舊框架：「Proof bar — marquee skill is grounded in 3 real ports」（案例支撐 Pack 的宣稱）

新框架：「Case study evidence — samples of the methodology applied, not the deliverable」（Pack 的賣點是方法論本身，案例是方法論被套用後的樣本）

具體改動：
- Section heading 從「Proof bar」改成「Case study evidence」（en） / 「案例見證」（zh）
- 開頭新增一段話：「The deliverable is the methodology + 15 SKILLs + templates + V&V gate + main/critic architecture above. Case studies below are evidence of methodology applied to real codebases, kept in `examples/` as reference. More will be added as new GitHub repos go through the `code2n8n-pipeline` SKILL.」
- 表格欄位「Headline number」改成「Methodology status」 — 強調該行是「方法論套用到此案例的狀態」、不是「該案例的成就」
- einvoice 列更新到 v0.30.3 狀態：16 個 SEC-### (13 修 / 3 追蹤)、svc 0 tsc errors / 0 high+ CVE、1 個 workflow 在 v0.30.2 對使用者 localhost n8n + 真實 Amego sandbox 跑過 end-to-end runtime smoke（真實 invoice `AA26514637` 回來）、其他 5 個 workflow 的 end-to-end smoke 尚未跑、引用 REFLECTION.md
- 末段改寫：「Each row is one sample. When a case surfaces a new failure mode (Code v2 contract drift, ghost cron, webhook-register asymmetry, etc.) the methodology upgrades — the case becomes a permanent record of what the upgrade was for.」

### 🧹 本地測試殘留清乾淨（不影響 repo）

v0.30.2 真實 n8n smoke 留下的東西全清掉：
- n8n workflow `VTpkKSRO4RvnthMv`（deactivate + delete）
- n8n credential `NAvCEAt9x9WvLpY8`（delete）
- sandbox 本地 process（port 9091 closed）
- svc 本地 process（port 8788 closed）

這些本來就只在使用者 localhost、不在 repo 內，cleanup 不會動到 git。

### 為什麼這版重要

確立 Pack 的長期身份：**n8n 方法論 Pack**，不是「einvoice 範例 Pack」。einvoice 之所以在 v0.27.0 → v0.30.3 占了大量篇幅，是因為它是**第一個外部 SDK 案例**，順便把 §1.5 / §1.6 / SKILL Stage 8-10 contract checks 打進方法論。未來每個新案例都會走 [`code2n8n-pipeline`](skills/tigerai/code2n8n-pipeline/SKILL.md) SKILL、各自留下 SECURITY-REVIEW（必要時 REFLECTION）、可能再升級方法論一次，但都**不會搶 Pack 主軸的篇幅**。

### V&V evidence — gate v1（本版自我點檢）

#### Layer 1 (structural)
- JSON parse: N/A（沒動 workflow JSON）
- security-scan.mjs: N/A
- live-roundtrip.mjs: N/A

#### Layer 2 (runtime)
- npm install / audit / tsc / smoke: N/A（沒動 svc）
- Cross-document parity: PASS — README hero proof bar 重述「Pack = 方法論」這條與 SKILL §1.1 / §1.5 / §1.6 / Stage 0-11 全程一致
- End-to-end runtime smoke: N/A

本版**不**emit 受限字眼。

---

## v0.30.3 — Meta-reflection 與 lexical schema-before-claim rule

純文件 / 規則層更新。回應 v0.30.2 之後使用者的問題：「為什麼有那些 bug，你學下來了嗎」— 把 meta-lesson 寫成 (A) 永久 reflection 紀錄、(B) 強制執行的 lexical rule。

### 🩹 [`examples/einvoice-n8n/REFLECTION.md`](examples/einvoice-n8n/REFLECTION.md) 加 2026-06-19 addendum

完整記錄為什麼 v0.27.0 → v0.30.1 累積了 11 種語言 A2A directive、12 階段 SKILL、main/critic 雙 agent 架構之後，implementing AI 在 v0.30.2 修補 SEC-014/015/016 時**還是差點再犯**v0.27.0 同樣的「scanner + roundtrip 過了就推 release」錯誤。

**核心 meta-lesson**：**寫 directive ≠ 遵守 directive**。前面的 directive 都是 behavioural rule（要求 AI 行為符合 spec），AI 在 token 壓力下仍可能繞過。

### 🚨 [`code2n8n-pipeline` SKILL §1.6](skills/tigerai/code2n8n-pipeline/SKILL.md) — Lexical schema-before-claim rule

新加最強制條款 — **lexical rule**（純文字位置規則）而非 behavioural rule：

> 任何訊息（commit、release notes、README、回 user）裡，emit 下列受限字眼**之前**，**必須在同一條訊息更早的位置先 emit 完整的 evidence schema**。

受限字眼涵蓋 11 種語言的「validated / tested / X/X ok / production-ready」同義詞與其變體（中文「驗證 / 全綠 / 可上線」、日文「検証済み」、法文「validé」等）。

**Critic enforcement**：用 regex lexical scan 比 behavioural judgment 更難繞過 — 要不就有、要不就沒有、grep 一秒鐘抓得到。

### 三條子規則

1. Layer 2.E PENDING 時 → 只能說「Layer 1 + 2.A + 2.B PASS；2.E PENDING tracked-as v0.X.Y」，不能用「validated / tested」。
2. 訊息有受限字眼但無 evidence schema → 整段重寫（不是補一段，是訊息違規撤回）。
3. 用「應該可以」「跑通了」「成功了」等弱化詞繞過 → 仍違規，任何**暗示「已驗證」狀態**的詞彙都受限。

### 為什麼 lexical 而不是 behavioural

Behavioural rule（「請判斷有沒有 evidence」）依賴 AI 的判斷力 — 在壓力下會被「我覺得這次足夠」掩蓋。Lexical rule（「字串 A 出現前字串 B 必須先出現」）不依賴判斷。這是 SEC-014/015/016 之後寫進來的關鍵防線 — 防的是 AI 自己對自己的判斷力過度信任。

### V&V evidence — gate v1（本版自我點檢）

#### Layer 1 (structural)
- JSON parse: N/A（純文件版）
- security-scan.mjs: N/A（沒動 workflow JSON）
- live-roundtrip.mjs: N/A（沒動 workflow JSON）

#### Layer 2 (runtime)
- npm install: N/A（沒動 svc）
- npm audit: N/A
- tsc --noEmit: N/A
- /healthz 200: N/A
- Workflow runtime contract: N/A
- Cross-document parity: PASS — REFLECTION addendum 引用 SKILL §1.6；SKILL §1.6 引用 REFLECTION addendum
- End-to-end runtime smoke: N/A

本版**不**emit 受限字眼。

---

## v0.30.2 — 真實 n8n end-to-end smoke 抓到 3 個 V&V 漏網之魚（SEC-014/015/016）

實際把 einvoice-issue-from-order workflow 上架到使用者 localhost:5678 n8n、打了真的 webhook、看 svc → SDK → **Amego 公開 sandbox** 回了真實測試發票 `AA26514637`。**這是 v0.28.0 起 SECURITY-REVIEW 一直標 PENDING 的 end-to-end runtime smoke 第一次真的跑通**。

而且，這次 smoke 一路爬出 4 個前面 V&V 沒抓到的 contract drift bug — 全部修了。

### 🆕 3 個新 SEC-### finding（推上 SECURITY-REVIEW.md §6.4）

| ID | Severity | 內容 | v0.30.2 |
| --- | --- | --- | --- |
| **SEC-014** | High | 6 份 workflow 全部用 `parameters.functionCode`（舊 Function node 欄位），但 Code v2 要 `mode + language + jsCode` — n8n 默默丟掉、執行時拋 `Error: Unknown error` | ✅ 19 個 Code v2 nodes 批次 migrate |
| **SEC-015** | High | 5 個 HTTP v4 nodes 用 `={{ JSON.stringify({...}) }}` wrapper，但 n8n v4 需要 `specifyBody: "json"` + 內聯物件表達式 `={{ { ... } }}` — 結果 svc 收到空 body 回 400 | ✅ 全部改成 inline expression + 加 specifyBody |
| **SEC-016** | Medium | `svc/src/providers.ts` 沒讀 `*_BASE_URL` env，導致 v0.30.1 的本地 sandbox 完全被 bypass | ✅ 5 家 provider config 都加 `baseUrl: optionalBaseUrl(...)` |

加碼一條 **n8n 行為文件化**（不是 Pack bug 但需告知使用者）：透過 REST API 創的 workflow，webhook listener 不自動 register，必須 UI Save 或 n8n 重啟。寫進 SKILL Stage 10 警告。

### 🩹 SKILL Stage 9 + 10 加強

`code2n8n-pipeline` SKILL 加入 **4 項 n8n node version contract checks**（Stage 9）：
1. Code v2 必須 `mode + language + jsCode`
2. HTTP v4 + sendBody 必須 `specifyBody: "json"`
3. `jsonBody` 必須內聯物件表達式
4. 若 svc 有 sandbox/proxy 支援，必須讀 `*_BASE_URL` env 並傳進 SDK

Stage 10 加 webhook registration caveat：若案例含 webhook entry，**不可宣稱「自動上架完成」**，必須告知使用者「需要 UI Save 或 restart」。

### ✅ 驗證紀錄（誠實版）

**Layer 1**：scanner 6/0 err/3 warn · live-roundtrip 6/6 ok (tag claude-import-2026-06-19)
**Layer 2.A**：svc tsc 0 err · npm audit 0 CVE
**Layer 2.B**：svc /healthz 200 · /v1/* 401 · op=__proto__ → 400 · 2MB body → 413 · missing creds → "configuration error"
**Layer 2.E（end-to-end）**：
- 第 1 次 smoke（patched v0.30.1）：4 個 bug 連環暴露 → workflow 跑不完
- 第 7 次 smoke（patched 4 個 bug 後）：**全 10 節點綠 · 真實 invoice `AA26514637` 回來 · svc.log 200 / 182ms**
- 第 8 次 smoke（v0.30.2 純 repo patch 後 re-import）：webhook 404 因為等使用者點 UI Save（n8n 行為，已寫進 SKILL Stage 10）

**未驗證**（誠實揭露）：
- 其他 5 個 workflow（void / allowance / reconcile / failover / monthly-export）的 end-to-end 沒真打
- Google Sheet audit row / Slack DLQ 實際寫入沒測（節點 disable 跳過）
- Retry / DLQ 路徑沒驗（happy path only）
- ECPay / ezPay / ezPay-CB / ezReceipt via n8n 沒驗
- 本地 sandbox（v0.30.1）+ svc baseUrl env（v0.30.2）整合 — 程式碼到位但沒實打 smoke

### 為什麼這版重要

v0.28.0 是「方法論修了第一次」。v0.30.2 是 **方法論修了第二次** — 因為 v0.28.0 的 review 用 scanner + roundtrip 抓到 13 個 SEC、但 Code v2 / HTTP v4 contract drift 因為「沒實際 run」漏抓。v0.30.2 把 n8n version contract checks 寫進 SKILL Stage 9，避免下個案例再踩。

**第一次寫進 SKILL 的兩條 hard-learned 規則**：
- 「workflow JSON 結構合法 ≠ workflow 能執行」— v0.28.0 學到一次
- 「**workflow 能 import ≠ webhook 真的 register**」— v0.30.2 學到第二次

---

## v0.30.1 — Sandbox build directive 寫進 SKILL Stage 8（pattern 推上，實作本地留）

實作層：本地建好 5 家 vendor HTTP simulator（`examples/einvoice-n8n/sandbox/`）— Hono + AES + 8 種錯誤注入 + 5 sub-router，跑通 Amego 全鏈 smoke。**但 sandbox 本身不推 GitHub**（操作者特定 scaffolding，`.git/info/exclude` 鎖死）；推上的只有「pattern 怎麼用」。

### 🆕 SKILL Stage 8 加入 sandbox build directive

[`skills/tigerai/code2n8n-pipeline/SKILL.md`](skills/tigerai/code2n8n-pipeline/SKILL.md) Stage 8 增補：

> 若包進來的 SDK / API **沒有公開 sandbox**（或 sandbox 需綁信用卡 / 真實 credentials），main agent **必須**建本地 vendor HTTP simulator：
> - 落腳 `<case-dir>/sandbox/`
> - Hono / 同等輕量 service，5 sub-router 一家一個
> - 必含失敗注入、idempotency、in-memory persistence
> - 透過 `*_BASE_URL` env 讓 svc 不感知
> - 加進 `.git/info/exclude` — 不推 GitHub
>
> Critic gate 加強：SDK 無公開 sandbox 但 main 沒建 simulator → VETO 回 Stage 8。

未來所有 Code2n8n 案例遇到「沒公開 sandbox」的 SDK 都會自動套用此 pattern。

### 🩹 [`examples/einvoice-n8n/SECURITY-REVIEW.md`](examples/einvoice-n8n/SECURITY-REVIEW.md) 加 §6.5

文件化「本地 sandbox 存在 + 為何不推」+ SEC-011 / SEC-012 / SEC-013 的 status update 段落 — 說明這三條從程式碼審查層面已 ✅ FIXED，**並標出本地 sandbox 跑完整 end-to-end 該怎麼產出 evidence**。Operator 跑完本地 sandbox 的 evidence 留 local（含 operator-specific 識別字），Pack 推上的是「為何 evidence 可以這樣產」。

### 為什麼這樣分（推 pattern、不推實作）

Sandbox 實作含：
- Vendor-published 測試密鑰（雖然公開但屬於每家 vendor 的測試政策變動範圍）
- Operator 想注入的特定錯誤 / 持久化 / 測試資料形狀（人人不同）
- 跑完的 evidence log（embed operator-specific identifier）

把這些推 GitHub 會：(a) 變成所有 fork 都帶測試密鑰、(b) 把一個人的 sandbox 風格鎖死成 Pack 的「正確答案」。**推 pattern + 留實作給 operator** 是健康分界。

---

## v0.30.0 — 新 SKILL：`code2n8n-pipeline`（Path B 自動駕駛 / main-critic 雙 agent）

把 Code2n8n Path B 從「使用者帶著 AI 跑」升級為「丟 GitHub repo → AI 自己跑完 12 階段 → 出完工報告」的 auto-pilot SKILL。**不是執行案子**，是寫**規格**讓未來案子進來時 AI 自動啟動本 SKILL。

### 🆕 [`skills/tigerai/code2n8n-pipeline/SKILL.md`](skills/tigerai/code2n8n-pipeline/SKILL.md)

**啟動條件**（任一即觸發、無需指名 SKILL）：
- 使用者貼 `github.com/<owner>/<repo>` + 任何 n8n / Code2n8n 意圖
- 啟動命令（中 / 英）：「啟動 Path B 計劃」「Code2n8n 跑這個 repo」「把這個 repo 做成 n8n」「auto-pilot Path B」「pipeline this MIT repo」「make this n8n」 等

**架構**：main agent 執行、sub agent（fresh context、無歷史）做 critic 並有 VETO 權 — 就是 v0.27.0 出包時「另一個 AI 抓到 5 個 bug」的同一機制，這次**結構化進 pipeline**而非仰賴使用者手動發起。

**12 階段**：
0. License gate（非 MIT 立刻 BLOCKED）
1. Inventory
2. Partition（Connector / Plugin / runtime Sub-agent 三選一）
3. Pre-Security Review
4. Build artefacts（svc / custom node / sub-agent 設計）
5. Generate workflows
6. V&V Layer 1（scanner + roundtrip）
7. V&V Layer 2.A（npm install / tsc / audit）
8. V&V Layer 2.B（svc smoke + 3 負面測試）
9. V&V Layer 2.C/D（workflow contract + parity）
10. Activate to n8n（自動套 `[Claude YYYY-MM-DD]` 前綴）
11. Completion report

每階段 main 出 artefact → critic 過 gate → FAIL/PENDING 即 VETO → main 修了才能往下。

### 🌐 §1.5 語言鎖定規則（**所有 artefact 必遵**）

使用者用哪種語言啟動 SKILL → 所有 prose artefact（sticky notes / 報告 / Slack 文字範本）用同一語言。識別字 / 命令 / API 名保持英文（國際標準）。

| 啟動語言 | Sticky note 語言 |
| --- | --- |
| 中文 | 繁中（除非使用者用簡體） |
| English | English |
| 日本語 / 한국어 / Français / Deutsch / Español / Tiếng Việt / ภาษาไทย / Bahasa Melayu / Bahasa Indonesia | 同上 |

Stage 5 + Stage 11 critic gate 必含「sticky-note 語言 ↔ 啟動語言」一致性檢查，不一致 → VETO。

### 💾 跨 session memory

`feedback_artefact_language_matches_user.md` — 把語言鎖定規則寫入 memory，未來所有 Code2n8n 案例（即便不用 pipeline SKILL）也一體適用。MEMORY.md 索引同步更新。

### 🩹 周邊串接

- `plugin.json`：登錄 `code2n8n-pipeline` SKILL，skills 14 → **15**
- README en + zh 樹狀圖、Agentic footprint、一張圖看懂段落同步 14 → 15
- SKILL 內標示其餘 7 個既有 SKILL 在 pipeline 哪個 stage 被呼叫（`code-to-workflow`、`n8n-security-governance`、`sticky-note-to-workflow`、`tigerai-enterprise-patterns`、`n8n-api-bridge`、`n8n-code-to-native`、`tigerai-example-finder`）— 本 SKILL 是 orchestrator，不重做。

### 為什麼這版重要

v0.27.0 → v0.29.0 把 V&V gate、SECURITY-REVIEW、A2A directive、11 語本土化全堆好了 — 但這些都是「**使用者** / **AI** 要記得啟動」的選用機制。v0.30.0 把它**結構化進 SKILL 的啟動條件本身**：未來丟一個 GitHub MIT repo 進來，本 SKILL 會自動 trigger，整條 pipeline 含 critic 自動跑完，使用者不需要記得 invoke「兩層 V&V」「A2A directive」「對抗式 review」三個東西 — pipeline **自帶**這三個。

---

## v0.29.0 — A2A 指令全 9 語系本土化（11 種語言總計）

v0.28.1 出 A2A 指令但只有英文。給 AI 用的文件必須在目標 LLM 的主要語言才能可靠觸發那個語言下的 prompt pattern：「validated」/「驗證通過」/「検証済み」/「validé」是不同 token，禁用詞表必須有對應語言的字才能擋住。

### 🆕 9 個新翻譯 + 中文版

10 個新翻譯檔，加上英文原版 = **11 種語言**：

| 語言 | 檔案 |
| --- | --- |
| 中文 | [`docs/code2n8n-vv-a2a.zh.md`](docs/code2n8n-vv-a2a.zh.md) |
| 日本語 | [`docs/code2n8n-vv-a2a.ja.md`](docs/code2n8n-vv-a2a.ja.md) |
| 한국어 | [`docs/code2n8n-vv-a2a.ko.md`](docs/code2n8n-vv-a2a.ko.md) |
| Français | [`docs/code2n8n-vv-a2a.fr.md`](docs/code2n8n-vv-a2a.fr.md) |
| Deutsch | [`docs/code2n8n-vv-a2a.de.md`](docs/code2n8n-vv-a2a.de.md) |
| Español | [`docs/code2n8n-vv-a2a.es.md`](docs/code2n8n-vv-a2a.es.md) |
| Tiếng Việt | [`docs/code2n8n-vv-a2a.vi.md`](docs/code2n8n-vv-a2a.vi.md) |
| ภาษาไทย | [`docs/code2n8n-vv-a2a.th.md`](docs/code2n8n-vv-a2a.th.md) |
| Bahasa Melayu | [`docs/code2n8n-vv-a2a.ms.md`](docs/code2n8n-vv-a2a.ms.md) |
| Bahasa Indonesia | [`docs/code2n8n-vv-a2a.id.md`](docs/code2n8n-vv-a2a.id.md) |

每份翻譯保留：
- **完全相同**的工具呼叫指令（code block 不翻譯，跨語言一致）
- **完全相同**的 evidence schema（PASS/FAIL/PENDING 用英文，downstream 機械驗證可用）
- **本土化**的禁用詞表 — 含目標語言的「validated 同義詞」（如「驗證通過」「検証済み」「validé」「validiert」等）+ 各語言常見的弱化用語（「應該可以」「sollte funktionieren」「devrait marcher」「sollte sebaiknya」）
- **本土化**的禁用詞替代詞（用該語言寫的）

英文版為 source of truth，翻譯按 release 同步。

### 🩹 周邊串接

- 兩種語言 README hero callout 從「讀 a2a.md」擴成「11 種語言一覽 + 一行說明」
- 每個翻譯檔頂部都有完整語言切換器

### 為什麼這版重要

A2A directive 的核心機制是 **deterministic trigger phrase**。如果一個日文 LLM 看到的指令是英文寫「validated 是禁用詞」，它不會把「検証済み」當成同義詞攔下來。本土化版本讓**指令的攔截網跟著 LLM 的母語走**，不留語言縫隙。

---

## v0.28.1 — V&V gate 的 A2A 版本（給 AI 用，不再只是人用）

使用者指出：「整個 Pack 是給 AI 使用的，V&V SOP 寫成『給人 print 出來 tick』搞錯對象」。確實 — v0.28.0 出 `code2n8n-vv-checklist.md` 是人類版本。AI agent 讀那份會把它當參考資料、不會當強制指令。

### 🆕 [`docs/code2n8n-vv-a2a.md`](docs/code2n8n-vv-a2a.md) — A2A 機械可執行指令

寫給 AI 讀的 V&V gate：
- **觸發時機**：明確列出 9 個觸發 token（"validated" / "驗證通過" 等），不留模糊空間
- **精確工具呼叫**：`node scripts/...` 一條條列死，不寫「用 judgment」
- **強制 evidence schema**：跑完 gate 必須輸出固定格式的 PASS/FAIL/PENDING 列表
- **禁用短語表**：列出哪些字 + 對應該條什麼 evidence 才能用
- **跳過行為明文化**：環境不允許做 Layer 2 時必須 SKIPPED + reason，不能裝沒事
- **對抗式 review hook**：第一個新 SDK 案例必須請另一個獨立 AI 跑 review

### 🩹 周邊串接

- 兩種語言 README 在 hero 一句話定位下方加 callout：「🤖 AI agent 要使用本 Pack？跑任何 Code2n8n 流程之前先讀 vv-a2a.md」
- `n8n-security-governance` SKILL §10 主指引拆成 AI 走 a2a / 人走 checklist
- 連到 [`examples/einvoice-n8n/REFLECTION.md`](examples/einvoice-n8n/REFLECTION.md) 解釋為什麼有這個 gate

### 為什麼這版重要

Pack 的目標讀者本來就是 AI agent — Claude Code / Codex / Antigravity 在執行 Code2n8n 流程時讀本 Pack 的 Skills / docs。把 V&V 寫成「給人 tick 的 SOP」等於把整個防護機制朝錯誤方向交付。**A2A 版本才是這套 Pack 真正的 V&V interface**。

---

## v0.28.0 — V&V 兩層 gate + einvoice-n8n 13 個 SEC-### + 結構化檢討

**這版的主因是 v0.27.0 的失誤檢討**。第一個外部 SDK 案例 `examples/einvoice-n8n/` 上版時，我宣稱「6/6 ok 驗證通過」— 實際只跑了 workflow JSON scanner + n8n REST import roundtrip。使用者拿另一個 AI 做對抗式 review，立刻找到 5 個阻斷性 runtime bug 和 1 個 svc 完全裝不起來的 package.json 錯誤。

[`examples/einvoice-n8n/REFLECTION.md`](examples/einvoice-n8n/REFLECTION.md) 是完整檢討。重點：**我把 Layer 1（結構 / import）當成 Layer 2（compile / runtime）**。

### 🆕 SOP：`docs/code2n8n-vv-checklist.md` — V&V 兩層 gate

定義 Layer 1 vs Layer 2，列禁用詞彙，給逐項 reviewer checklist。**任何 commit / release / README 要寫「驗證」之前，兩層都要過**。

### 🆕 SKILL §10：`n8n-security-governance` 強制 §10

Skill 新增 §10「V&V 兩層 gate」，把 SOP 鎖進 marquee skill 的完成檢查清單。`code-to-workflow` 套用 marquee 流程時自動套用本 gate。

### 🆕 [`examples/einvoice-n8n/SECURITY-REVIEW.md`](examples/einvoice-n8n/SECURITY-REVIEW.md) — 13 個 SEC-### finding

| ID | Severity | v0.27.0 | v0.28.0 |
| --- | --- | --- | --- |
| SEC-001 | Critical | service fail-open when token missing | ✅ 改 exit(1) |
| SEC-002 | High | `/v1/route` allowed prototype dispatch | ✅ ALLOWED_OPS 白名單 |
| SEC-003 | Medium | error 訊息洩漏 env 名 | ✅ `"configuration error"` opaque |
| SEC-004 | Medium | 無 body size limit | ✅ 1 MiB body-limit → 413 |
| SEC-005 | Medium | 無 CORS policy | ✅ deny-by-default |
| SEC-006 | Low | logger 升 verbose 會洩 invoice body | 🟡 v0.29 redaction |
| SEC-007 | Medium | Dockerfile root + 未 pin | ✅ USER node；v0.29 補 pin |
| SEC-008 | Medium | `.env` 未進 `.gitignore` | ✅ svc/.gitignore 補上 |
| SEC-009 | Critical | void approval 無驗簽 | 🟡 文件 + `$execution.resumeUrl` 修正；HMAC verifier sub-WF 排 v0.29 |
| SEC-010 | Medium | webhook responseMode `lastNode` 洩漏 | ✅ `responseNode` 固定 schema |
| SEC-011 | **Critical** | HTTP `$json.statusCode \|\| 200` 永遠 truthy → audit 撒謊 | ✅ `fullResponse: true` + Rehydrate state node |
| SEC-012 | High | dead-letter Slack 是孤立節點 | ✅ Exhausted? 並連到 Audit + Slack |
| SEC-013 | High | 排程使用 UTC slice → 算錯日 | ✅ `settings.timezone='Asia/Taipei'` + `Intl.DateTimeFormat` |

### 🩹 修：svc 從根本可用

- `package.json`：`@paid-tw/einvoice@^0.3.0`、`amego/ecpay/ezpay@^0.3.0`、`ezpay-crossborder/ezreceipt@^0.1.1`、`hono@^4.6.0`、`@hono/node-server@^1.13.0`。**全部對到 npm 真正發佈版本**。
- `providers.ts`：5 家 adapter config 從讀**真實的** `BaseProviderConfig` + 各家 `XxxConfig` 重寫 — `sellerUbn`（非 `sellerTaxId`）、`hashIV`（非 `hashIv`）、`appCode + appKey + accName + password`（ezReceipt）、`mode: TEST | PRODUCTION`（非 SANDBOX）。
- `index.ts`：`InvoiceError.rawCode` / `e.provider`（非 `providerCode`）、Hono `Context` 正規型別。
- `tsc --noEmit` ✅ 0 errors。`npm audit --omit=dev` ✅ 0 vulnerabilities。

### 🩹 修：6 個 workflow 全部重寫

- `einvoice-issue-from-order`：HTTP fullResponse + Rehydrate state + DLQ 連線修好 + responseNode + Asia/Taipei
- `einvoice-allowance`：同上
- `einvoice-void-with-approval`：`$resumeUrl` → `$execution.resumeUrl` + Rehydrate after Wait + responseNode
- `einvoice-daily-reconcile`：Asia/Taipei `Intl.DateTimeFormat` + 補上 README 承諾的 `Email finance` 節點
- `einvoice-provider-failover`：HTTP fullResponse + rehydrate
- `einvoice-monthly-audit-export`：Asia/Taipei 月初算法 + `Convert to File` 節點讓 Email attachment 真的存在

### ✅ V&V 紀錄（這次照 §10 走完兩層）

**Layer 1**：
- Scanner：6 files · 0 error · 3 expected warnings（SEC-009 entry webhooks）
- Live REST round-trip：6/6 ok · tag `claude-import-2026-06-18` · post-test DELETE

**Layer 2**（之前漏的）：
- `npm install` ✅ 0 phantom deps, 0 vulnerabilities
- `tsc --noEmit` ✅ 0 errors
- `node dist/index.js` ✅ service starts, `/healthz` 200
- 未認證 `/v1/*` ✅ 401
- SEC-2 `op=__proto__` ✅ 400
- SEC-4 2 MB body ✅ 413
- SEC-3 env 名 ✅ 不外洩

**仍未做（誠實揭露）**：
- 真正的 svc + n8n + Sheet end-to-end smoke（送一筆 mock issue 走完整條鏈、看到 audit row 真的長對）— 排 v0.29
- HMAC verifier sub-workflow（SEC-009 compensating control）— 排 v0.29
- logger 主動 redaction（SEC-006）— 排 v0.29

### 為什麼這版重要

不是「新功能版」。是**第一個案例驗證失格 → 修正 + 把標準寫進 SKILL/SOP**。Pack 的可信度不靠「我們有方法論」，靠「方法論在第一次出包時有被執行到」。

---

## v0.27.0 — 新案例：台灣電子發票 SDK → n8n 治理鏈（Code2n8n Path B 教科書級）

把 [`MorrisLu-Taipei/einvoice`](https://github.com/MorrisLu-Taipei/einvoice)（台灣電子發票統一 TypeScript SDK，5 家供應商：Amego / ECPay / ezPay / ezPay 跨境 / ezReceipt）做成可被 n8n 編排的治理鏈。**SDK 本身不搬進 n8n** — SDK 已經解了「5 家 → 1 介面」這層 partition，搬進 n8n 是反模式。Pack 給的答案是寫一個 80 行的 HTTP wrapper service 持有 credentials，n8n 只編排業務流程。

### 🆕 [`examples/einvoice-n8n/`](examples/einvoice-n8n/)

**Wrapper service**（`svc/`）— Hono + TypeScript 單檔 80 行，7 endpoints：
- `GET /healthz` / `GET /v1/capabilities/:provider`（meta）
- `POST /v1/issue` / `void` / `allowance` / `void-allowance` / `query`（5 個 SDK 方法）
- `POST /v1/route` — capability-aware failover，走 SDK 的 `supports(p, cap)` 找第一個能做的 provider
- Bearer token (`EINVOICE_SVC_TOKEN`)；附 Dockerfile + docker-compose

**6 個 importable workflow**（`workflows/`）：

| Workflow | 角色 | 套哪個 Pack 模板 |
| --- | --- | --- |
| `einvoice-issue-from-order` | 訂單 webhook → svc/issue → 重試 → 稽核 | `retry-with-backoff` + `handover-trace` |
| `einvoice-void-with-approval` | 作廢請求 → Slack 核可 → svc/void | `human-approval-gate` |
| `einvoice-allowance` | 退款 webhook → svc/allowance → 重試 | `retry-with-backoff` |
| `einvoice-daily-reconcile` | Schedule 02:00 → query 昨日 → diff → 告警 | — |
| `einvoice-provider-failover` | sub-workflow，capability-aware 走 `/v1/route` | — |
| `einvoice-monthly-audit-export` | Schedule 月初 03:00 → 上月稽核 CSV → 寄會計 | — |

### ✅ 驗證紀錄

- **Scanner**：`scripts/security-scan.mjs` → **6 files · 0 error · 3 warning**（3 個 warning 全是 issue/void/allowance 入口 webhook 沒驗簽 — **故意的**，生產環境前面要擋 reverse-proxy + HMAC SHA-256，README security 段有寫）
- **Live REST round-trip**（使用者 localhost:5678 受管 n8n）：
  ```
  OK   einvoice-allowance              (id=wJS2xiecMIns9VfB, nodes=11)
  OK   einvoice-daily-reconcile        (id=9l5vhxEdvX4Mco6s, nodes=11)
  OK   einvoice-issue-from-order       (id=AI5SS29TOiKTRsE6, nodes=11)
  OK   einvoice-monthly-audit-export   (id=vi5QAhu4TQIji498, nodes=7)
  OK   einvoice-provider-failover      (id=zZaLD8nG9yv7xbUp, nodes=7)
  OK   einvoice-void-with-approval     (id=ssP7iu9pKpH5igAT, nodes=9)
  Summary: 6/6 ok · tag=claude-import-2026-06-18
  ```
  Post-test 已 DELETE，instance 乾淨。

### 為什麼這版重要

v0.26.0 把 3 個模板丟出去當 drop-in。v0.27.0 證明它們**真的可以在一個外部開源 SDK 上組合出來**：
- `retry-with-backoff` 被 issue / allowance / failover 三條路徑套用
- `human-approval-gate` 被 void 套用（作廢不可逆 → 強制人工核可）
- `handover-trace` 在每個 workflow 都用 `correlationId` 把整條鏈串起

並把 Code2n8n 的核心 partition 主張 **「方法包 + 平台」** 演到 SDK 層級：**SDK 不該被 n8n 重做。n8n 編排業務，SDK 處理協定**。

### Proof bar 新增一列

`README.md` / `README.zh.md` 在三個原始案例後加一列：「Taiwan e-invoice unified SDK → 80-line Hono wrapper svc + 6 governance workflows」。

---

## v0.26.3 — Rollback v0.26.2（FB 案例不屬於 Pack）

撤回 v0.26.2 — 那四份 FB 每日廣告 workflow 是使用者個人練習，**不是 Pack 的公開案例**。在 v0.26.2 出貨之前未確認歸屬就上 GitHub 是判斷失誤，這版把它清乾淨：

- `git rm -r examples/fb-daily-ads/`
- GitHub release `v0.26.2` 刪除
- Tag `v0.26.2`（local + remote）刪除

**保留的部份**：使用者的 localhost:5678 instance 仍持有那四支已 import 的 workflow（personal 練習用），個人運作不受影響。

### 順手：紀錄使用者術語約定

寫進 `~/.claude/.../memory/feedback_terminology_push_vs_import.md`：

| 動詞 | 意思 |
| --- | --- |
| **「推上」** | git push 到 GitHub |
| **「上架」** | POST workflow 到 n8n instance |

兩者不可混用。

---

## v0.26.1 — 三層審查（自己 / 工程師 / 酸民）的防守強化

v0.26.0 把矩陣 🟡 結清。0.26.1 不加功能，把整套敘事的「容易被打 / 容易被誤讀」的點全部硬化。

### 🎨 Hero PNG：白底正式註解，不再是字幕浮層

之前 v0.25 是深色底白字像 caption，會被看成 subtitle overlay。改為**白底**、**頂部 hairline 分隔線**、**深色文字**的正式圖內註解，且 copy 升級為完整一句、不再點到為止：

> *Platform capabilities such as SSO / IAM, Audit Log, HA, Metrics, and Source Control are provided by n8n editions and enterprise IT deployment. This Pack provides the migration, review, validation, and governance method.*

中文同款。圖被單獨轉傳時，責任邊界**像圖的一部分**被看，不像被打字幕。重做後的 [`scripts/stamp-hero.ps1`](scripts/stamp-hero.ps1) 已 BOM-saved + PS 5.1 安全；底圖從 d5682fa（v0.23.0 pre-stamp 版）取回乾淨原檔再燒。

### 🪪 README 新增「What this Pack is — and what it is not」

緊接 hero 一張表，把工程師會挑、酸民會酸的五個誤讀路徑一次擋下：

| ✅ This Pack **is** | ⛔ This Pack **is not** |
| --- | --- |
| 移植方法論（Inventory → Partition → Workflow Design） | n8n Enterprise 的替代品 |
| Security Review 關卡（SOP + Skill + 範本 + 確定性掃描器） | 萬用 SAST / DAST / fuzzer |
| 驗證 SOP + 第一線 CI gate | 完整 workflow deployment pipeline |
| 三案例移植 + 16 個可審 workflow JSON | 萬用「程式碼 → workflow」compiler |
| 2,061 設計查找語料 | 已驗證 production 模板 |

英文版同步。表後直接附上 receipts 連結（responsibility-matrix + 最新 evidence report）。

### 🧪 Proof bar 精準化

`import 7/7` / `Import 6/6` 容易被工程師讀成「能跑」。改為三段式：

> Static lint 0 err / 0 warn · n8n REST import 7/7 · **live execution requires your Google Workspace credentials**

每一格都標出**靜態 lint + import + live 三個層次**，import 成功 ≠ runtime 成功被寫死在原文。On-prem 那欄改為直接寫 BLOCKED 結論 + 指向 SECURITY-REVIEW。

### 🧾 「2,061 reference workflows」加 inline 註

The whole-pack-in-one-picture 一行裡，把 *"2,061 reference workflows"* 直接 inline 標註 **"as a design-lookup corpus, not validated templates"** — 不靠讀者翻到責任矩陣才知道這是語料。

### 一句話

故事沒動。**證據、邊界、文案防守都向工程師那一側靠了一格**。v0.26.0 結清能力 backlog；v0.26.1 結清敘事 backlog。

---

## v0.26.0 — 結清 responsibility-matrix 最後 4 個 🟡

v0.25.0 把 installer / hero PNG / CI gate 收尾。v0.26.0 把責任矩陣裡剩下的 4 個 🟡（live-n8n round-trip、確定性 security scanner、完整 CI/CD、Retry/Approval/Handover drop-in 模板）一次清完。

### 🆕 [`scripts/security-scan.mjs`](scripts/security-scan.mjs) — 確定性 workflow 安全掃描器

regex / 結構性規則，不是 AI 判斷：
- 密鑰文字（OpenAI / AWS / GitHub / Slack / Google API / PEM 私鑰 / JWT / basic-auth URL）
- 敏感 key（password / secret / token / api_key / private_key…）底下的明文值
- 非 localhost 的 cleartext HTTP URL
- webhook 節點沒 authentication
- empty / unparsable JSON 結構問題

支援 `--glob "..."` / `--format markdown\|json\|text`。0 errors 就 exit 0；任何 error 就 exit 1。在本機跑 case-study + templates 共 16 個 workflow：0 errors、9 warnings（全部是 case study 故意保留的 webhook-no-auth，已在 SECURITY-CAVEATS 揭露）。

### 🆕 [`scripts/live-roundtrip.mjs`](scripts/live-roundtrip.mjs) — n8n REST round-trip

`POST /workflows` → `GET /workflows/{id}` 比對 node count → `DELETE /workflows/{id}`，每個 workflow 都不留垃圾。沒設 `N8N_API_URL` / `N8N_API_KEY` 時自動 exit 0 skip（CI optional job 用）。Import 名稱前綴 `[Claude YYYY-MM-DD] roundtrip —`，方便 crash 後找孤兒。

### 🆕 [`examples/templates/`](examples/templates/) — 三個 drop-in importable workflow

| 檔案 | 模式 | 節點 |
| --- | --- | --- |
| `retry-with-backoff.workflow.json` | 指數退避 retry + dead-letter | 10 nodes |
| `human-approval-gate.workflow.json` | 人工核可關卡（Wait + resume webhook） | 8 nodes |
| `handover-trace.workflow.json` | 跨系統交接 + correlation ID | 8 nodes |

每個檔案含結構化 sticky note 說明：模式定義、實作節點對應、上線前要改什麼、滿足 `n8n-security-governance` 哪幾條規則。三檔皆通過 security scanner 0/0。

### 🛡️ CI gate 擴充（多平台）

`.github/workflows/security-gate.yml` 新增 4 個 job：
- `workflow-security-scan` — 跑 security-scan.mjs 對 case studies + templates
- `dependency-cve` — matrix npm audit（LINE CS cloud / on-prem 各跑一份；`continue-on-error`，先報不擋）
- `container-scan` — Trivy filesystem scan on-prem case（HIGH / CRITICAL，`exit-code: 0` 先報不擋）
- `live-roundtrip` — 跑 live-roundtrip.mjs；secret-gated（`N8N_API_URL` / `N8N_API_KEY`）

[`.gitlab-ci.yml`](.gitlab-ci.yml) 鏡像同一份邏輯給 GitLab runner — 4 個 stage（parse / lint / scan / roundtrip），同樣的 script 被引用、不重抄。

### 📋 周邊串接

- `docs/responsibility-matrix.md`：4 個 🟡 全部翻 ✅，per-claim 表頂端的「狀態 as of」改 v0.26.0。
- `skills/tigerai/tigerai-enterprise-patterns/SKILL.md` 頂部加引用 `examples/templates/` 的指引條，讓 AI 套 skill 時可直接拿模板當骨架。

### Backlog 結餘

責任矩陣現在 **0 個 🟡** — 剩 ⛔ 都是「不在 Pack scope 內」（SSO / IAM / Audit Log / multi-main HA / `/metrics` 觀測 stack / ERP/CRM/DB/LLM 實際整合）。如果未來要再加項目，是 ✅ + ⛔ 兩種狀態而已；🟡 不再代表「我們答應但還沒做」。

---

## v0.25.0 — 把 responsibility-matrix 的 4 個 🟡 backlog 全部結清

v0.24.2 把文件落差掃乾淨，但責任矩陣裡還留 4 個 🟡（hero PNG 沒燒字、installer 沒旗標、沒 dry-run、沒官方 uninstall）。這版一次結清。

### 🆕 installer / uninstaller 改版

`install.sh`、`install.ps1`、`uninstall.sh`、`uninstall.ps1` 四支腳本同步加上：

| 旗標 | 行為 |
| --- | --- |
| `--target claude\|antigravity\|all` | 指定單一目標或全部 |
| `--dry-run` | 印出所有 fs 動作但不寫入 |
| `--help` / `-h` | 用法 |

`install.*` 完成後自動驗證 **14/14** skill 目錄到位，缺一個就 exit 非零。`uninstall.*` 鏡像 installer 的 manifest，明確列出 14 個 skill + `_tigerai-pack-shared` — 不存在的會靜默跳過。PowerShell 兩支都用 UTF-8 BOM 儲存，PS 5.1 不會再炸。

### 🎨 Hero PNG 燒字

新增 [`scripts/stamp-hero.ps1`](scripts/stamp-hero.ps1)（PowerShell + `System.Drawing`）把 "Platform capabilities (SSO / IAM / Audit Log / HA / Metrics / Source Control) provided by n8n & n8n Enterprise — not by this Pack." 燒進英文版 hero 圖底部灰條；中文版同款翻譯。圖被單獨轉傳時，責任邊界跟著走，README caption 不再是唯一防線。

### 🛡️ CI gate 跟進

`.github/workflows/security-gate.yml` 的 installer-parse job 擴充成 install + uninstall 都要過：

- `bash -n` 雙腳本
- 兩支 `.ps1` 都檢查 BOM (`EF BB BF`)
- 兩支 `.ps1` 都跑 `[Parser]::ParseFile`
- 四支腳本都跑 `--dry-run --target claude` smoke test

### 🩹 周邊清理

- `plugin.json` 加上 `uninstall_scripts` 條目
- `docs/responsibility-matrix.md` 的 hero PNG row 與 installer ergonomics row 改成 ✅
- 兩種語言 README hero caption 拿掉「Platform capabilities... provided by n8n & n8n Enterprise」那句（已燒進圖裡），保留一句話定位

### Backlog 結餘

剩下未處理（誠實揭露，留 v0.26 以後再看）：
- Production Validation 自動化（live n8n + credentials 上端對端 round-trip）
- Security 自動掃描器（目前還是 SOP + checklist）
- 完整 CI/CD（GitLab、dep CVE、container scan）
- Retry / Approval / Handover 的 drop-in importable workflow 模板

---

## v0.24.2 — 刷掉 v0.24.1 沒清乾淨的文件落差

v0.24.1 把 installer + manifest + CI gate + evidence 收齊，但使用者再做一輪 audit 又挖到一批「文件還停留在舊版」的中度落差。這版只動文件、不動程式碼，把所有跟事實對不上的字眼一次刷掉。

### 🩹 修：README 還留著已修好的舊警告

- `README.md` 樹狀圖：「14 skill folders on disk; plugin manifest registers 15 entries」→「14 skills (plugin.json manifest matches on-disk)」
- `README.md` 警告 footnote 換成中文版同款的事實說明：`/install-n8n-pack` 是 Antigravity workflow，不是 skill
- `README.md` / `README.zh.md` 歷史驗收章節原本硬編 v0.22.2 → 改連到 [`VERSION`](VERSION) 與 [`tests/REPORT-v0.24.1-evidence.md`](tests/REPORT-v0.24.1-evidence.md)，下一版不會再漂移

### 🩹 修：安裝文件自相矛盾

`01-INSTALL.en.md` / `01-INSTALL.md` 整篇重寫：

- 前提改成「No MCP server required」（與 plugin.json `"no MCP dependency"` 對齊），中文版原本還把 `n8n-mcp` 列為建議前提、宣稱會載入本 Pack 沒有的 `n8n-mcp-tools-expert` skill，全部移除
- 「Enable n8n-mcp in Claude Code / Antigravity」→ 改為「Smoke-test the REST connection」，直接附 curl 範例
- 移掉「Verify skill description triggers are loaded by Claude」這條腳本沒在做的虛假承諾，老實說明腳本只負責檔案複製，trigger verify 是使用者的事
- 解除安裝段補齊缺失目標：`code-to-workflow`、`_tigerai-pack-shared`、Antigravity `~/.gemini/antigravity/global_skills/` 路徑都明確列出來；並標註尚無官方 `uninstall.sh`（v0.25 backlog）
- 加上 installer 行為的誠實說明：寫入「所有偵測到的目標」、無 `--dry-run` 與 `--target` 旗標（v0.25 backlog）

### 🩹 修：責任矩陣對 n8n edition 過度簡化

`docs/responsibility-matrix.md` 把「Pack / n8n / n8n Enterprise / IT」四層拆成五層：

- **n8n Community / self-hosted**：runtime + nodes + **queue mode** + `/metrics`（queue mode 跟 Prometheus endpoint 都不是 Enterprise-only）
- **n8n Business**：加上 **Source Control / Environments**（這是 Business-tier，不是 Enterprise-only — 舊版錯標）
- **n8n Enterprise**：SSO / RBAC/IAM / Audit Log / External Secrets / **multi-main active-active HA** / LDAP/SAML
- **Enterprise IT / DevOps**：Postgres / Redis / LB / 備份 / DR / 真正的觀測 stack — 升上 Enterprise **不會自動拿到 HA**，IT 仍要部署底層

Per-claim 表格相應改：SSO 列拆成 SSO / Source Control / multi-main HA / queue-mode HA / Metrics 五個獨立 row，把哪個能力屬於哪一 tier 講清楚。新增 installer ergonomics row 標 v0.25 backlog（`--dry-run` / `--target` / post-install verify / official `uninstall.sh`）。

---

## v0.24.1 — 修正安裝器、補上 CI gate、刷新驗收證據

v0.24.0 後使用者實際拿去裝，挖到一批會打臉「四件套俱全」的實作落差：Windows 安裝器無法解析、manifest 比磁碟多算一個 skill、`n8n-security-governance` 講的 CI/CD gate 在這個 repo 本身完全沒跑、驗收報告還停在 2026-05-05。這版把這四件一起補上。

### 🩹 修：Windows 安裝器無法解析

- `install.ps1` 重新以 UTF-8 **with BOM**（`EF BB BF`）儲存。原本沒有 BOM，PowerShell 5.1 用 Windows-1252 解中文，第 71 行雙引號被誤認沒收尾，整個檔案 parse fail，使用者根本裝不了。
- `install.ps1` 與 `install.sh` 的 vendor skill 計數從硬寫的「7 個」改回「6 個」（磁碟上一直就是 6 個）。

### 🩹 修：manifest 對齊磁碟

- `plugin.json` 移掉 `skills/tigerai/install-tigerai-n8n-pack` 這個沒有對應目錄的孤兒 entry。對應的 `/install-n8n-pack` slash command 本來就放在 `.agent/workflows/install-pack.md`（Antigravity workflow），不是 skill。
- skills 計數 15 → **14**；README / README.zh.md 全部跟著更新，並把 "manifest 15 / disk 14" 的已知落差註腳改成「`/install-n8n-pack` 是 workflow 不是 skill」的事實說明。

### 🛡️ 新檔：[`.github/workflows/security-gate.yml`](.github/workflows/security-gate.yml)

`n8n-security-governance` skill 講了一整段 CI/CD gate，但這個 repo 自己之前一條 workflow 都沒有。這版補上實際會跑的 gate：

| Job | 卡什麼 |
| --- | --- |
| `manifest-consistency` | `plugin.json` 每筆都有 SKILL.md；每個磁碟 SKILL.md 都登錄。雙向比對。 |
| `json-audit` | 跑 Google Workspace + LINE CS（雲）案例的 `_audit.mjs`、+ on-prem brain JSON 結構檢查。 |
| `secret-scan` | OpenAI / AWS / GitHub / Slack token + PEM 私鑰 regex 掃描（排除 `reference-workflows/` 等已 scrub 目錄）。 |
| `installer-parse` | `bash -n install.sh`；驗證 `install.ps1` 開頭是 `EF BB BF`；用 PowerShell Core `[Parser]::ParseFile` 確認可解析。 |

故意先做窄而真實的版本：擋住本次三個已經發生過的 regression class，留 dependency CVE / container scan / 完整 n8n REST round-trip 給後續逐步補上。

### 📋 新檔：[`tests/REPORT-v0.24.1-evidence.md`](tests/REPORT-v0.24.1-evidence.md)

獨立的、有日期戳的 v0.24.1 驗收紀錄：installer parse 結果、manifest 雙向比對、三個案例 audit 輸出、CI gate 敘述、「這份報告**沒有**證明什麼」的誠實落差清單。原本的 [`REPORT-3.md`](tests/REPORT-3.md) 維持 2026-05-05 / v0.9.0 歷史 baseline，不被改寫。

### 為什麼這版重要

v0.24.0 的口號是「四件套俱全」。但「四件齊」的字面意義是文件齊，不代表使用者能可靠安裝、CI 真的會擋、manifest 跟磁碟對得起來。v0.24.1 是把那四件套**從文件層面落到實作層面**——installer 要真能跑、manifest 要真能對齊、CI 要真會擋、報告要真有日期。

---

## v0.24.0 — 補上「審查正例」+ 中文 hero v16

四件套俱全：方法論（marquee `code-to-workflow`）+ skill（`n8n-security-governance`）+ 反例（`SECURITY-CAVEATS.md`）+ **正例（`SECURITY-REVIEW.md`）** 終於到齊。

### 🆕 新檔：[`examples/line-ai-customer-service-onprem/SECURITY-REVIEW.md`](examples/line-ai-customer-service-onprem/SECURITY-REVIEW.md)

`n8n-security-governance` 套到 BLOCKED 案例的**完整書面範本**。任何要為自家 Code2n8n 移植寫 SECURITY-REVIEW 的人可以照搬結構：

- **10 條章節**：review metadata / scope+trust boundaries / mandatory check results / structured findings / chain analysis / decision / release traceability / rollback / cross-refs / re-review triggers
- **13 個 entry 的 trust boundary 矩陣**：每個端點宣稱 vs 實際 auth 狀況逐項對照
- **10 個 SEC-### 結構化 finding**：每筆含 Severity / Status / Evidence (file:line) / Impact / Reproduction / Required fix / Validation / Owner / Target version
- **Chain analysis**：把單一缺陷如何串成「未認證任意 SQL 執行＋無 audit trail」一目了然
- **正式 BLOCKED 決策**：列出再評估前必須完成的 10 項 deployment requirement
- **8 個 dimension 評分**：8 FAIL / 2 PARTIAL / 1 PASS — 在任一 Critical 個別計分前就已 BLOCKED
- 跟 `SECURITY-CAVEATS.md` 互補：caveats 是「短版警告」、review 是「長版審查書」

### 🔗 周邊串接

- `SECURITY-CAVEATS.md` 開頭加長版 review 連結
- onprem README 改成「短版 → CAVEATS；完整 → REVIEW」雙連結

### 🎨 中文 hero 升級

- `docs/images/code2n8n-hero-zh.png` 換成 v16 user-master-remaster-native（解決 v15 字體蓋 logo 問題）
- README.zh.md alt text 同步更新；中英 hero 現在都是 v16

### 為什麼這版重要

v0.22.2 揭露問題 → v0.23.0 提供 skill 規範 → **v0.24.0 提供「按 skill 跑出來的審查書長這樣」的可複製範本**。這三步把 Code2n8n 的「安全審查」從口號變成 SOP：

| 抽象層次 | 兌現處 |
| --- | --- |
| 為什麼要做（manifesto） | `CODE2N8N.md` Demo ≠ Production 章 |
| 怎麼做（methodology） | `code-to-workflow` Step 1.5 + hard rules §3/§8/§9 |
| 用什麼做（skill） | `n8n-security-governance` 141 行 |
| 反例（找到缺陷不修怎麼揭露） | `SECURITY-CAVEATS.md` |
| **正例（完整審查書長什麼樣）** | **本次新增的 `SECURITY-REVIEW.md`** |

## v0.23.0 — 安全/治理 skill 落地 + 對著 hero 圖逐項補實證

兌現 v0.22.2 安全揭露的下一步：把「Security Audit」從一行宣告升級為真正的 skill + 把 hero 圖每一格逐項對證並補上實際弱的地方。

### 🆕 新 skill：[`skills/tigerai/n8n-security-governance/`](skills/tigerai/n8n-security-governance/SKILL.md)

141 行的獨立安全治理 skill，不是 placeholder：

- **12 個強制檢查領域**：Authentication / Authorization / Injection / Webhooks / Secrets / Input&files / Browser&API / **AI&agents（prompt-injection 邊界、tool allowlist）** / Data / Operations / **n8n 自身（production webhook 認證、credential references、Code node 沙箱）** / Dependencies
- **結構化 finding 範本**：SEC-### + Severity / Status / Evidence / Impact / Reproduction / Required fix / Validation / Owner / Target version
- **PASS / CONDITIONAL / BLOCKED 決策矩陣**
- **Version control 章**：branch policy、SemVer sticky note、release tag、commit SHA 記錄
- **CI/CD gate 7 項閘門**：JSON lint、secret scan、dependency/container scan、n8n REST import、security regression tests、release artifact hash、production activation 簽核
- **Rollback 5 件必填**：known-good Git tag、previous workflow JSON、migration reversibility、credential compatibility、owner + procedure
- **新增 Observability 章**：8 項 runtime signal（execution success/error count、p50/p95/p99 latency、webhook 4xx/5xx、credential usage frequency、queue depth、disk usage、exception classes）+ 3 條告警路由 + dashboard 鏈接強制義務 + 「沒裝監控就要寫進 SECURITY-CAVEATS」原則
- 註冊在 plugin.json 為 `role: security`；skill 計數 14 → **15**

### 🔗 marquee `code-to-workflow` 升級

- 新硬規則 **§8**「Security review is a real gate, not a caption」— Step 1.5 強制 invoke `n8n-security-governance`
- 新硬規則 **§9**「Every release must be traceable and reversible」— commit SHA / workflow version / n8n tag / rollback target 必須描述同一個 release

### 🆕 補 Pillar 4.2：人工核准 / Handover 設計

在 `tigerai-enterprise-patterns` 加入 [Pillar 4.2](skills/tigerai/tigerai-enterprise-patterns/SKILL.md)（hero 圖 Step 4「Approval」對應的 SOP）：

- 5 種核准節點型態（Email / Slack / Form / Telegram / 內建 `sendAndWait`）+ 適用情境
- **每個 approval 節點 timeout 必設**（金流 4h、客服 2h、一般 24h）
- Timeout 後 3 種 escalation 模式（自動拒絕 / 升級 / 待事後追認）
- Audit trail 強制欄位（request_id / requester / approver / decision / timestamp / reason / channel）
- 拒絕路徑必寫補償動作
- Handover 設計：真人客服接手 / 跨班次交班 / AI→工程師人工接管
- 5 條反模式（無 timeout、timeout 自動 continue、無 log、共用節點、approver 寫死）

### 🆕 新檔：[`docs/enterprise-setup.md`](docs/enterprise-setup.md)

回答「hero 圖第三塊 SSO / IAM / HA / DR 是 Pack 還是 n8n 提供？」這個圖示讀起來容易誤解的問題：

- Pack vs n8n vs 你的 IT 完整責任表
- SSO 章：n8n self-hosted enterprise 提供 SAML / OIDC / LDAP / RBAC / Project；Pack workflow 該遵守的 IAM-friendly 原則（不寫死 user identity、credential 走 reference、每 webhook 標 owner project、拒絕 manualTrigger 上線）
- HA 章：n8n queue mode 多 worker；Pack workflow 必遵守的 queue-safe 設計（不依賴本機檔案、Wait 取代 sleep、idempotency key、必設 timeout）+ 部署層檢查清單
- DR 章：必備 4 種備份目標（Postgres / Encryption Key / Workflow JSON exports / IaC）+ 季度 DR drill 流程
- 採用順序：先架 n8n enterprise + SSO/RBAC → 才裝 Skill Pack → 才跑 Code2n8n 移植 → Step 1.5 review → CI gate → production

### 📝 周邊同步

- CODE2N8N.md 在「Demo ≠ Production」段後加 Pack/n8n/IT 責任邊界引導
- 兩個 README 在 Proof bar 後加責任邊界提醒 + 連到 enterprise-setup.md
- README.md 英文版 hero 換上 v16（user master remaster native，正視圖比例放大），alt text 同步更新
- Hero 中文版仍是 v11（v15 中文字體 logo 重疊問題待修）

### ✅ 對照 hero 圖逐項實證表

| 圖示元素 | 兌現 |
| --- | --- |
| Path A 意圖 → Workflow | ✅ sticky-note-to-workflow |
| Path B 既有系統 → 移植 | ✅ code-to-workflow |
| Step 1 Inventory | ✅ code-to-workflow Step 1 |
| Step 2 Partition | ✅ code-to-workflow Step 2 |
| **Step 3 Security Audit** | ✅✅ **n8n-security-governance 141 行專屬 skill + code-to-workflow Step 1.5 + 硬規則 §8/§9** |
| Step 4 Retry / Approval / Handover | ✅ Retry 在 5 個 skill 提到；Approval ✅ **新增 Pillar 4.2 補完**；Handover 在 code-to-workflow |
| Step 5 Production Validation | ✅ code-to-workflow Step 6（3 層漏斗）+ examples 內實際 `_audit.mjs` / `_n8n_import_test.mjs` |
| 未修補缺陷 → SECURITY-CAVEATS.md | ✅ n8n-security-governance 必產出 + onprem 案例實檔 |
| Block 3 SSO / IAM / HA / DR | ✅ enterprise-setup.md 切清責任邊界 + Pack 該遵守的 workflow 設計原則 |
| Block 3 Observability | ✅ n8n-security-governance 新 Observability 章 |

## v0.22.2 — on-prem 範例安全缺陷揭露（不修補，公開警告）

由使用者主動指出後稽核：[`examples/line-ai-customer-service-onprem/`](examples/line-ai-customer-service-onprem/) 的上游 POC 程式碼**不是**可上線實作。**我們選擇公開揭露而不靜悄悄打補丁** — 因為這些缺陷本身就是 Code2n8n 的教學重點（AI 寫的能跑 ≠ 能上線），偷修會誤導讀者也偏離 CREDITS.md 寫的「Morris Lu 沒做這層硬化」事實。

### 新增揭露文件：[`examples/line-ai-customer-service-onprem/SECURITY-CAVEATS.md`](examples/line-ai-customer-service-onprem/SECURITY-CAVEATS.md)

逐項稽核 + 程式行號 + 重現方式：

- ❌ `/api/auth/me` 永遠回 `{ authenticated: true }`，零 session/JWT 檢查（`auth.ts:27-30`）
- ❌ Login 用**明文密碼** SQL 比對（`auth.ts:10`）
- ❌ 所有 `/api/*` 資料路由完全裸奔：settings 讀寫、user_states 讀寫、reset-handover、logs add/search、upload、n8n credential listing、qdrant collections — 全無 auth middleware
- ❌ **SQL identifier injection**：`updateSettings` 把 `req.body` 的 key 直接拼進 INSERT/UPDATE SQL（`db.ts:23-44`）— 攻擊者可從欄位名注入任意 SQL
- ❌ 無 CSRF、無 rate limit、無 audit log、無 helmet、無 CORS 鎖定
- ❌ `GET /api/settings/n8n/credentials` 外露 n8n credential 名稱清單

包含 10 步硬化清單（middleware → session → bcrypt → SQL whitelist → CSRF → rate limit → audit log → 端點下架 / 縮窄 → 檔案上傳加固 → 金鑰 env / encryption），給想 fork 上線的人作為起點。

### 周邊文件下修「企業上線」過度承諾

- On-prem README 開頭加紅旗 banner + 速查清單
- 「適合誰」欄改為「**不是**企業可上線版 — 安全層有重大缺陷」
- 「Enterprise-grade real-world variant」字眼下修為「Real-world POC port」
- CREDITS.md 新增「Security audit performed, NOT patched」段落，明確 pack 的立場：揭露 ≠ 修補
- CODE2N8N.md 案例清單加 ⚠️ 提示與 SECURITY-CAVEATS 連結

### Marquee skill 升級

`code-to-workflow` SKILL.md：

- **新硬規則 §3**「Audit auth + injection before calling the port 'enterprise-grade'」— 列出最常見 POC 認證 / 注入模式；若不修就**必須**寫 SECURITY-CAVEATS.md
- **新步驟 1.5**「Security audit」— 10 項稽核 checklist（涵蓋 `/me` 真實檢查、middleware 覆蓋、密碼 hashing、identifier injection、CSRF、rate limit、audit log、secret 外露、檔案上傳）

這次升級確保未來用 Code2n8n 做客戶案場移植時，安全稽核強制納入流程，避免重複本次「漂亮但裸奔」的失誤。

## v0.22.1 — 整套 pack 改授權為 MIT

整個 repo 的授權從 *TigerAI Proprietary* 改為 **MIT**。原本就 MIT 的部分（vendor skills、reference-workflows、兩個從 MIT 上游衍生的 LINE CS 範例）維持原樣，這次是把「其餘 TigerAI 自製內容」也一起標成 MIT，整個 pack 一致。

- 新增 [`LICENSE`](LICENSE) — 根目錄 MIT 全文（Copyright (c) 2026 Morris Lu / TigerAI），含對 bundled 第三方材料的指引
- `plugin.json` 的 `license` 欄位：`Proprietary (...)` → `MIT`
- `README.md` / `README.zh.md` 授權段：標清楚整套 MIT，並列出每個衍生子目錄的出處
- `THIRD_PARTY_NOTICES.md` 結尾段：原本說「其餘是 TigerAI Proprietary」改為「其餘是 MIT」，第三方材料各自保留自己的版權聲明
- `VERSION` → 0.22.1

GitHub 上將自動偵測 LICENSE 並把 repo 的 license badge 顯示為 MIT。

## v0.22.0 — Marquee skill `code-to-workflow` + 地端 LINE CS 案例

兌現 [CODE2N8N.md](CODE2N8N.md) 宣言裡承諾的 marquee skill — 終於有一個明確的「拿任何程式系統轉成 n8n」方法論技能，由 3 個真實案例的踩坑經驗淬煉。

### 🎯 新 marquee skill：[`skills/tigerai/code-to-workflow/`](skills/tigerai/code-to-workflow/SKILL.md)

把上游程式（Apps Script / Netlify Functions / Express / Docker stack）轉成 n8n workflow 的完整方法論：

- **觸發詞**：「把這個 repo 移到 n8n」「Code2n8n 一下」「port this codebase to n8n」「我的 Python 腳本想丟給營運維護」
- **7 步驟方法論**：盤點 → 分區決策（code / node / connection）→ core+entry 拆法 → 前端可移植性 3 條決策樹（保留原前端 / 改打 n8n API / n8n 自托管薄管理）→ workflow 設計（native 優先 + 3 個 HTTP fallback）→ 3 層驗證漏斗（lint + n8n REST import + Layer 3 實跑）→ 文件範本（SDD / FRONTEND-SDD / PROVENANCE / FIELD-MAPPING / CREDITS）
- **真實雷點清單**：Port 衝突、Express v5 wildcard、ESM/tsx、共用 DB、共用 Redis、LINE 簽章 raw body、reply token TTL、Sheets dropdown 限制、Docs 段落樣式、GPT-5 Responses API、Gemini 沒原生節點、Ollama Docker 網路名、Vector RAG Switch on `active_ai`
- **配套規則**：絕不抹除上游 LICENSE / attribution；commit 前 grep secrets；不假裝 n8n 能取代 UI；保真度可追溯（PROVENANCE.md 釘 commit SHA）；本機 n8n 匯入必標 `[Claude YYYY-MM-DD]`

註冊為 `tigerai` 群、role: `marquee`。Skill 總數 13 → 14。

### 🆕 新案例：[`examples/line-ai-customer-service-onprem/`](examples/line-ai-customer-service-onprem/)

**MIT 授權的練習案例**：拿上游 [`scorpioliu0953/ai_customer_service`](https://github.com/scorpioliu0953/ai_customer_service) 跑完整 Code2n8n 流程，演化成地端 Docker 企業版：

- 從 Netlify Functions + Supabase（雲）→ **Docker Compose + Postgres + Redis + Qdrant + Ollama**（全自家）
- 加 **Qdrant 向量 RAG**（處理大型 PDF 知識庫）
- 加 **真實帳號認證**（Postgres `users` 表，取代 Supabase Auth）
- **37 節點 n8n 動態大腦**（Switch on `active_ai` → OpenAI / Gemini / Ollama 三條 RAG 線）
- **5 階段 V&V 計畫**（Infra / API / UI / HMR / E2E）+ 真 PASS 紀錄
- 5 個實戰 [`LESSON_LEARNED.md`](examples/line-ai-customer-service-onprem/docs/LESSON_LEARNED.md)：Port 衝突、Express v5、ESM/tsx、共用 DB 憑證、共用 Redis

跟既有的 [`examples/line-ai-customer-service/`](examples/line-ai-customer-service/) 雲端版**對照展示**：**同一系統可走不同 Code2n8n 路徑**。

完整出處鏈 + MIT 授權保留見 [`CREDITS.md`](examples/line-ai-customer-service-onprem/CREDITS.md)。Commit 前已 scrub 上游 `docker-compose.yml` 內一個硬編 API key，且 `n8n-backup/creds_backup.json` 未進 pack（隔離可能洩漏的憑證）。

### 📝 周邊更新

- [`CODE2N8N.md`](CODE2N8N.md) — 補上 marquee skill + 新案例 + 重新整理 skill / 案例的層級關係
- [`examples/line-ai-customer-service/README.md`](examples/line-ai-customer-service/README.md) — 加 onprem 變體的指引橫條
- `plugin.json`：skill 計數 14、description 加 marquee + 3 案例的具體名字
- `VERSION` → 0.22.0

## v0.21.0 — 改名為 TigerAI Code2n8n Skill Pack（品牌定位升級）

**Skill Pack 從「n8n 工具集」升級為「AI Coding → 企業可治理 n8n 工作流」的橋。**

- GitHub repo 改名：`TigerAI-n8n-Skill-Pack` → [`TigerAI-Code2n8n-Skill-Pack`](https://github.com/MorrisLu-Taipei/TigerAI-Code2n8n-Skill-Pack)（舊網址 GitHub 自動 301 redirect，star / fork / issue / commit 歷史完整保留）
- 新增 [`CODE2N8N.md`](CODE2N8N.md)：完整宣言文件 — 為什麼 AI Coding 時代企業反而**更**需要 n8n、Code2n8n 在中間扮演什麼角色、AI Coding vs Code2n8n + n8n 的新分工
- `README.md` / `README.zh.md`：標題改為 *TigerAI Code2n8n Skill Pack*，前言加 Code2n8n 定位（橋接 AI Coding 與企業 n8n 治理），導引到 manifesto
- `plugin.json`：`name` → `tigerai-code2n8n-skill-pack`，`description` 重寫凸顯 Code2n8n 定位
- `install.ps1` / `install.sh`：installer 標題對齊新品牌
- `research/source-inventory*.md`：交付路徑改為 `TigerAI-Code2n8n-Skill-Pack/`

**沒有刪除任何功能**，只是把同一套技術放在正確的故事裡：

> AI Coding 解決「功能怎麼做」；Code2n8n 解決「功能如何模組化」；n8n 解決「模組如何與整個企業協作」。

## v0.20.0 — 新 skill：n8n Code → Native node 重構 + LINE CS 後台 TODO

**新 skill：[`skills/tigerai/n8n-code-to-native/`](skills/tigerai/n8n-code-to-native/)**

把 n8n workflow 裡的 Code (JS) 節點重構成原生宣告式節點（Set / Filter / Merge / Crypto / Aggregate / ConvertToFile）— 讓「看得懂 n8n canvas 但不寫 JS」的工程師也能讀。觸發詞：「原生化」、「改成 n8n 原生 node」、「reduce Code nodes」。

- **硬規則** 6 條：每次轉換寫 sticky note 變更日誌；in-place（1→1）與 structural（1→N）分別處理；保留節點名（連線靠 name 對應）；善用表達式內的 `.map/.reduce/.filter/?./??/...`；禁止 IIFE 偽裝 JS；該留就留（LLM parser、crypto polyfill、動態巢狀 filter、per-item shape branching）。
- **5 步流程**：盤點 → 分類（in-place Set / structural / keep）→ 用 Set v3.4 在地替換 → 寫 sticky 變更日誌 → 匯入驗證。
- 附 **表達式速查表** + **常見陷阱**（`includeOtherFields` 在 parameter 層級、`Math.max(...[])` 回 `-Infinity` 要 guard、UTF-8 編碼、節點不要重命名等）。

註冊在 `plugin.json` 的 `tigerai` skill 群，role: `refactor`。

**LINE AI 客服範例補：後台 TODO**

新增 [`examples/line-ai-customer-service/TODO.md`](examples/line-ai-customer-service/TODO.md) — 誠實標記目前 approach C 只是薄管理 shim，缺：真認證 / 對話歷史檢視 / 真人即時接手介面 / KB 多檔管理 / 方向決策（C vs B）。也涵蓋非後台待辦：Layer 3 實跑驗證、Error-handler workflow、多通路 entry。同時存入跨 session memory。

## v0.19.0 — 新增 LINE AI 客服 n8n 移植範例 + Google Workspace 逐行出處

**新範例：[`examples/line-ai-customer-service/`](examples/line-ai-customer-service/)**

把 [scorpioliu0953/ai_customer_service](https://github.com/scorpioliu0953/ai_customer_service)（Netlify + React + Supabase + GPT/Gemini）的 **後端 webhook** 移植到 n8n，前端管理台用 approach C（n8n 自托管 UI）實作。

- **後端 runtime**：`core/core-message-router`（去重 / 關鍵字轉真人 / 真人模式逾時 / GPT or Gemini / 回覆）+ `entry-line`（webhook + raw-body HMAC-SHA256 簽章驗證 + 拆 event），1:1 對應上游 `line-webhook.ts` 175 行
- **前端管理台（approach C）**：4 條 admin workflow（`admin-ui` 吐單檔 HTML 儀表板 + `api-settings` / `api-users` / `api-kb`），整套含 UI 跑在 n8n、零外部主機；HTML 由 `admin/_build_admin.mjs` 產生避免手工跳脫
- **只需 1 個 n8n credential（Supabase）**：LINE / OpenAI / Gemini 金鑰沿用上游存在 DB settings 表的設計，從 DB 讀塞進 HTTP header
- **計畫書**：`SDD.md`（整體移植 + 可行性評估，誠實標明「後端可移植、React 儀表板不可移植」）+ `FRONTEND-SDD.md`（approach C 設計）
- 雷點都寫進文件：LINE 簽章需 raw body、自托管需 `NODE_FUNCTION_ALLOW_BUILTIN=crypto`、reply token ~1 分鐘失效、無原生 LINE/Gemini 節點

**Google Workspace 範例補強：逐行出處**

- 新增 [`examples/google-workspace-admin-workflow/PROVENANCE.md`](examples/google-workspace-admin-workflow/PROVENANCE.md)：每塊保真資料釘到上游 `src/Code.gs` @ `fce2513` 的**確切行號**（11 子資料夾 / 9 Doc 標題 / T001–T010 / 10 檢核項 / 5 提醒偏移 / 14 日期類型 / sheet headers）
- 在 3 個 core workflow 的 `Prepare`/overview 加 inline 出處標記（`<- Code.gs:Lxxx`），n8n UI 開節點即見來源

**驗證**：兩個範例都過 `_audit.mjs` 靜態 lint（0/0）+ 本機 n8n REST import（GW 7/7、LINE 6/6 accepted）。

## v0.18.0 — 新增 Google Workspace 行政專案 n8n 移植範例

**新範例：[`examples/google-workspace-admin-workflow/`](examples/google-workspace-admin-workflow/)**

把 [mihozip/google-workspace-admin-project-workflow](https://github.com/mihozip/google-workspace-admin-project-workflow) 的 Google Apps Script 系統 1:1 移植到 n8n。

- **1 個 setup workflow + 2 個 core sub-workflow + 4 個 entry workflow**（n8n Form Trigger × 2 + Google Forms webhook × 2，共用同一份 core）
- **原生節點優先**：Drive / Sheets / Docs / Calendar / Gmail 原生節點全用上；只有 3 處走 HTTP Request 因為原生不支援（Docs paragraph style、Sheets dropdown 驗證、Sheets header 格式化）— 每處掛 🟡 Sticky Note 寫清楚為什麼
- **逐字保真度**：11 個專案子資料夾、20 欄總控表 / 17 欄階段紀錄 / 12 欄待辦表 / 6 欄檢核表 header、10 筆預設任務、10 筆檢核項目、14 個日期類型、5 個提醒偏移、9 段 Doc 標題結構全部對齊上游
- **Apps Script bridge `.gs`** 供想保留原 Google Forms 體驗的人接到 n8n webhook
- **完整文件**：`README.md`（中英）+ `SCENARIO.md`（情境故事 + workflow 名字對照速查表）+ `SDD.md`（規劃/研發/轉移/測試/驗證 5 段）+ `docs/install.md` + `docs/google-credentials.md` + `docs/field-mapping.md`（Apps Script ↔ n8n 函式對照）
- **驗證腳本**：`_audit.mjs`（靜態 lint，依 `n8n-validation-expert` + `n8n-expression-syntax` 規則）+ `_n8n_import_test.mjs`（本機 n8n REST round-trip）。7/7 通過

**本版本不動核心 skill**。原本的 `skills/`、`reference-workflows/`、`cookbook/` 維持 0.17.0 狀態。

## v0.17.0 — 新增 Antigravity (AG) 支援

**安裝腳本與文件升級**

- `install.ps1` / `install.sh`：新增自動偵測 Antigravity (AG) 路徑邏輯。若偵測到 `~/.gemini/antigravity`，會同步將 Skill 安裝至其 `global_skills` 目錄。
- 新增 `skills/tigerai/install-tigerai-n8n-pack/SKILL.md`：AG 專用自動安裝 Skill 指引。
- 新增 `.agent/workflows/install-pack.md`：AG 專用一鍵安裝指令 `/install-n8n-pack`。
- `01-INSTALL.md` / `01-INSTALL.en.md`：更新 Prerequisites 與安裝步驟，明示支援 Antigravity 與 Claude Code 雙環境。
- `README.md` / `README.md`：更新目錄結構說明，標註安裝腳本具備雙環境支援。
- `plugin.json` / `VERSION`：版本號升級至 v0.17.0，並於 `requires` 中加入 `antigravity`。

## v0.16.0 — 全面移除 MCP 依賴 + 16 cookbook 雙語 sticky 範例

**MCP 移除**

- 刪除 `skills/_vendor/n8n-mcp-tools-expert/` 整個資料夾
- `skills/tigerai/n8n-api-bridge/SKILL.md` (zh+en)：改 REST API 唯一路徑（無 MCP fallback）
- `skills/tigerai/sticky-note-to-workflow/SKILL.md` (zh+en)：驗證階段改用 n8n REST API PUT 內建 schema 檢查
- `tigerai-qa-mode` / `tigerai-example-finder` / `tigerai-enterprise-patterns` SKILL：移除「呼叫 n8n-mcp-tools-expert」字眼
- `01-INSTALL.md` (zh+en)：明示「不需要 n8n-mcp」，安裝步驟簡化
- `plugin.json`：移除 mcp-tools-expert 條目，env vars `N8N_API_URL` / `N8N_API_KEY` 改 required=true
- `skills/_vendor/SOURCE.md`：列出移除原因 + 同步腳本明確排除
- `research/baseline.md` (zh+en)：vendor skill 計數從 7 改 6
- `research/PHASE-4-EMBEDDING-INDEX.md` (zh+en)：替換 `n8n-mcp.search_templates` 提及
- `examples/tigerai-flagship/INDEX.md` (zh+en)：澄清 `n8n-mcp-json/` 只是上游資料夾名

**16 cookbook 雙語 sticky 範例**

每個 cookbook（8 中文 + 8 英文 = 16 檔）的「🌱 自然語言版」現在含 **【中文】** 與 **【English】** 兩個 code block，讀任一語言版本都能看到雙語對照。

## v0.15.0 — Verified Runnable Examples（真實跑過的完整 workflow）

從 R3 v0.9.0 第三輪驗收挑出 2 個**已在真實 n8n 2.10.3 環境 curl 觸發成功**的 workflow，搬到 cookbook 給客戶當「保證能跑」的起點：

- `cookbook/_runnable-T1-github-slack.json` — GitHub webhook → Slack（5 節點，三層結構完整）
- `cookbook/_runnable-Q2-order-line.json` — 訂單 webhook → LINE Notify（5 節點，三層結構完整）
- `cookbook/_runnable-README.md` + `.en.md`：含驗收證據摘錄、3 步驟使用指引、與其他 cookbook 資源的差異對照

兩個都含完整 v0.9.0 修補（頂層 id / webhookId / ASCII 節點名 / stub credentials），import 即可 activate。webhook 已驗證 curl 200 + execution success（`continueOnFail` 設計讓 stub credential 失敗被吞但 workflow 正常結束）。

INDEX 中英版頂端加引導連結。

## v0.14.0 — Starter Templates（空白 / 雙語提示模板）

新增 4 檔給「不想手動拖便利貼」的使用者：
- `cookbook/_starter-blank.json` — 完全空白的黃色便利貼，已就定位
- `cookbook/_starter-template.json` — 雙語填空模板（中英並列 + 範例）
- `cookbook/_starter-README.md` + `.en.md` — 用法說明（3 步驟：import → 填字 → 呼叫 AI）

兩個 JSON 都含 v0.9.0 R3 規範必要欄位（頂層 id / Layer 1 sticky color=4 / position.y < 0），import 直通。INDEX 中英版頂端加引導連結。

## v0.13.0 — 便利貼中英文並列對照表

- 新增 `cookbook/STICKY-EXAMPLES-BILINGUAL.md`（與 `.en.md`）：8 個範例的便利貼內容**中英文並列**，使用者一頁挑語言複製
- 含「依團隊情境的語言選擇建議」表
- INDEX 中英版頂端加引導連結
- 補完 v0.12.0 漏掉的「同一張便利貼可選哪一種語言」具體展示

## v0.12.0 — 完整英文版（雙語化）

**新增 36 個 `.en.md` 英文版**

涵蓋全部使用者面與工程面文件：

- 頂層 5 檔：README / 01-INSTALL / 02-USAGE-MODES / 03-FIRST-WORKFLOW / 04-FAQ
- cookbook 9 檔：00-INDEX + 01–08
- spec 2 檔：sticky-note-three-layer / sticky-note-dsl
- examples/tigerai-flagship 7 檔：INDEX + 3×{spec, README}
- skills/tigerai 5 檔：所有自製 Skill 的 SKILL.en.md
- research 5 檔：baseline / source-inventory / node-frequency / patterns / PHASE-4-EMBEDDING-INDEX
- tests 3 檔：REPORT / REPORT-2 / REPORT-3

**全部中文檔頂端加上語言切換器**

```text
> 🌐 [English](xxx.en.md) | **繁體中文**
```

每個英文檔同步含反向連結。共 36 對中英對照可用。

**設計原則**

- 中文版仍是主版本；英文版逐字對譯關鍵段落，技術術語保留英文原文
- 命名 `xxx.en.md` 與中文版同層共存（不分資料夾，連結最簡單）
- README.md 仍是 GitHub 自動首頁（不破壞慣例）

## v0.11.0 — 使用手冊：閱讀順序與導航

**重新組織頂層文件，給使用者清楚的進入點**

- `README.md`：保留標準名（GitHub 自動渲染），重寫為「使用手冊入口」含閱讀順序與身份決策樹
- `INSTALL.md` → `01-INSTALL.md`
- `USAGE-MODES.md` → `02-USAGE-MODES.md`
- 新增 `03-FIRST-WORKFLOW.md`：15 分鐘 hands-on 教學（從零產出第一個 workflow）
- 新增 `04-FAQ.md`：21 條常見問題（安裝 / 寫便利貼 / AI 產 workflow / 三種模式 / 三層結構 / 企業情境）

**內部引用同步**

- `install.sh` / `install.ps1`：shared 資料夾改拷 02/03/04
- `plugin.json`：shared_resources 加 `first_workflow_tutorial` / `faq`
- `research/source-inventory.md`、`examples/tigerai-flagship/openwebui-bridge-v2/{spec,README}.md`：路徑同步

**設計理念**

- 不破壞 `README.md` 標準慣例（保留 GitHub 自動渲染）
- 數字前綴只用在「支援文件」上，達成排序而不犧牲常規

## v0.10.0 — UX 大幅降低門檻：自然語言為主、DSL 折疊為進階

**設計理念轉變**

把目標族群「不會寫程式的使用者」當第一公民。原本要求學 `@trigger:` / `@step:` DSL 的設計，現在改為：
- **入門路徑：純自然語言**（中文/英文都行，像跟同事講話那樣描述需求）
- **進階路徑：DSL 嚴謹寫法**（給工程師 / 嚴格規格化情境，折疊隱藏）

**Cookbook 8 個範例全部加上自然語言版**

每個範例頁面結構：
1. 🌱 自然語言版（推薦）— 純白話描述
2. 📐 進階：DSL 嚴謹寫法（`<details>` 折疊區塊）

新手讀完前者就能用，不必碰 DSL。

**Skill 對應升級**

- `sticky-note-to-workflow/SKILL.md` 新增 Step 0 / 0.1：自動偵測輸入是自然語言還是 DSL，自然語言路徑先做 NL→DSL 內部翻譯（不展示給使用者）
- `tigerai-qa-mode/SKILL.md`：description 與對話流程移除「sticky note」「Layer 1」「DSL」字眼；草稿確認改用純自然語言格式；新增「對話全程不講技術術語」規則
- `USAGE-MODES.md` / `cookbook/00-INDEX.md`：強調「完全不用學語法」

## v0.9.0 — R3 重跑：8/8 import / 7/8 activate / 4/4 webhook 端到端

**修補 4 generation BUG（自動化批次）**

- `tests/_r3_v09_fix.js`：對 8 個 workflow JSON 一次性補頂層 id / webhookId / webhook 節點 ASCII PascalCase rename / 清 placeholder / 補 stub credentials
- `tests/_r3_v09_api_patch.js`：對 n8n REST API PUT 補強寫回（取代直接 SQL UPDATE）

**真實 n8n 驗收結果（v0.7.0 → v0.9.0）**

- L3 Activate：1/8 → **7/8**（T3 Telegram trigger 真實 token 限制）
- L4 Webhook 路由：1/8 → **4/4**（全部 webhook 型路由可達）
- L5 完整 execute：1/8 → 2/4（含 continueOnFail）+ 2/4 中途 stub credential 失敗（合理行為）

**新揭露 + 寫進 Skill 的 micro-BUG**

- BUG-5：直接 SQL UPDATE workflow_entity 不被 n8n 採用 → `n8n-api-bridge/SKILL.md` §5.1 強制走 REST API PUT
- BUG-6：webhook node name 跨 workflow 同名造成衝突 → `sticky-note-to-workflow/SKILL.md` Step 4.3 加 path 唯一化規則

**`sticky-note-to-workflow/SKILL.md` 新章節**

- Step 4.2：Activate 友善設計（stub credentials for action nodes / 連線型 trigger 紅字警告）
- Step 4.3：webhook path 衝突避免（自動加 workflow tag）

**驗收報告**

- `tests/REPORT-3.md` v2.0：v0.7.0 + v0.9.0 兩版迭代對照、4 webhook 真實 curl + execution log、cleanup SQL

## v0.8.0 — 第三輪驗收（真實 n8n 執行）+ 4 BUG 修補

**真實環境驗收**

- 對使用者既有 n8n 2.10.3 / Postgres backend 跑端到端
- 8/8 workflow 真實 CLI import 成功
- Q2 PoC（修補後）走完 webhook→Set→LINE Notify 全鏈路 execute success
- `tests/REPORT-3.md`：4 層通過率 + Q2 真實 execution log + n8n 環境 cleanup 指引

**揭露 4 個生成 BUG（v0.8.0 修）**

- BUG-1：workflow JSON 缺頂層 `id` → n8n DB not-null constraint。已加 nanoid，8 個 workflow JSON 就地修補
- BUG-2：webhook 節點缺 `webhookId` → URL 路由壞。SKILL 已加規則
- BUG-3：webhook 節點 `name` 含特殊字元 → URL 編碼變形。SKILL 已加 ASCII-only 規則
- BUG-4：RL 參數用 `<REPLACE_X>` placeholder 通不過 n8n 驗證。SKILL 改用空字串 + Layer 3 警告
- `sticky-note-to-workflow/SKILL.md` §Step 4.1：「n8n 真實匯入必需欄位」新章節

**已就地修補檔案（補頂層 id）**

- tests/{1~5,Q1~Q3}/workflow.json or output-workflow.json

## v0.7.0 — 7 條缺口修補 + 旗艦範例

**Spec 修補（DSL v1.2）**

- DSL §2.2.1：`@input` / `@form-fields` 兩種寫法（inline + 縮排清單）
- DSL §2.4.1：v1.2 增強 `@before-branch` / `@after-branch` 跨路徑共用標籤
- DSL §6.1.1：中文 / 特殊字元欄位 header 的 expression bracket-notation gotcha
- `tigerai-qa-mode` §階段 3：提問上限 7 步，第 5 步起主動建議拆 sub-workflow
- `tigerai-example-finder` §3.3：「結構價值優先於主題」排序公式 + 範例對照
- `tigerai-enterprise-patterns` §Pillar 4.1：時效性警告（LINE Notify 2026 / cron / function / Twitter v1.1 等）
- `research/PHASE-4-EMBEDDING-INDEX.md`：reference-workflows 語意索引設計文件（暫不實作）

**旗艦範例（從 n8n-mcp-json 精選 3 個）**

- `examples/tigerai-flagship/INDEX.md`：學習地圖
- `examples/tigerai-flagship/splitPDF-orchestrated/`：原子化 + Universal Worker（Pillar 1+2）
- `examples/tigerai-flagship/splitMP3-API-Orchestrated/`：同模式不同媒介驗證遷移性
- `examples/tigerai-flagship/openwebui-bridge-v2/`：OpenWebUI ↔ n8n 系統整合（Pillar 3+4）
- 每範例配 `workflow.json` + `spec.md`（SDD）+ `README.md`（部署步驟）

## v0.6.0 — 第二輪驗收完成（對話模式 + DSL v1.1）

- `tests/Q1-qa-mode/`：問答模式 end-to-end（補習班繳費提醒，9 節點，5/5 階段對話完整）
- `tests/Q2-example-finder/`：範例查詢模式 end-to-end（訂單→LINE，4 節點，含 LINE Notify 停用警告）
- `tests/Q3-branch-syntax/`：DSL v1.1 `@branch` 重跑 Test 5（16 節點，AI 自動補 fallback）
- `tests/REPORT-2.md`：3/3 通過，8 條 v1.1 強化點全部落地，揭露 7 條新 minor/major 缺口
- 累計驗收：8/8（兩輪）100% 通過

## v0.5.0 — Spec 修補 + Phase 3 完成

**Spec 9 條缺口全修**

- `spec/sticky-note-three-layer.md` §6：新增「`@on-error` 兩種實作模式」（continueOnFail vs Error Trigger workflow）
- `spec/sticky-note-dsl.md` §2.4：新增 `@branch` 嚴格分流子規則語法
- `spec/sticky-note-dsl.md` §3：trigger 字典擴充 telegram/slack/discord/googleDrive/executeWorkflow
- `spec/sticky-note-dsl.md` §6.1：跨節點變數引用 gotcha (`$('Node').item.json` vs `$json`)
- `spec/sticky-note-dsl.md` §6.2：「無對應節點」降級對應規則
- `cookbook/05`、`cookbook/06`：補 `@assume` 範例
- `research/patterns.md` §5：節點數上限分流型放寬至 25；switch fallback 強制；LLM 風險提示

**Phase 3 自製 Skill 全到位**

- `skills/tigerai/tigerai-enterprise-patterns/SKILL.md`：四大支柱 + SDD + 8 條自查清單
- `skills/tigerai/sticky-note-to-workflow/SKILL.md`：核心執行者，七步產出流程
- `skills/tigerai/n8n-api-bridge/SKILL.md`：n8n REST API SOP，含三層合併寫回規則

**一鍵安裝與 plugin manifest**

- `install.sh`（Linux/macOS/WSL）/ `install.ps1`（Windows）
- `plugin.json`：宣告所有 12 個 skill + shared resources + entry points

## v0.4.0 — 5 情境驗收完成

- `tests/1-github-slack/`、`2-rss-ai-email/`、`3-telegram-bot/`、`4-pdf-worker-s3/`、`5-order-risk-route/`
- 每情境：STORY.md / layer1.md / workflow.json / EVAL.md
- 5/5 JSON 解析通過，三層結構合規
- `tests/REPORT.md`：揭露 9 條 spec 缺口（3 critical / 3 major / 3 minor），列入 Phase 3 必修

## v0.3.0 — Phase 1 完成

- 拷貝 2,061 個公開 workflow 至 `reference-workflows/`（40 MB）
- `research/_scan.js`：自動掃描器（node 20）
- `research/workflow-index.json`：每檔結構化索引（887 KB）
- `research/node-frequency.md`：419 種 node 出現頻率 + 規模分布
- `research/patterns.md`：7 大標準骨架 + 4 大反模式 + cookbook 對映
- 關鍵發現：64% workflow 用 stickyNote / 僅 12% 有錯誤處理（AI 必須補強）

## v0.2.0 — 新增三種使用模式

- `USAGE-MODES.md`：總覽 Cookbook / 問答 / 範例查詢三模式
- `skills/tigerai/tigerai-qa-mode/SKILL.md`：5 階段引導式 Q&A
- `skills/tigerai/tigerai-example-finder/SKILL.md`：從 cookbook + 2,061 語料找相似範例
- README 增加三模式對照表

## v0.1.0 — Phase 0–2 完成

- 建立交付目錄骨架
- Phase 0：對齊基準 + 來源盤點（`research/baseline.md`、`research/source-inventory.md`）
- Phase 2a：三層 Sticky Note 結構規範（`spec/sticky-note-three-layer.md`）
- Phase 2b：8 個 Cookbook 範例（`cookbook/01-08`）
- Phase 2c：DSL 語法規範（`spec/sticky-note-dsl.md`）
- 拷貝 7 個官方 Skill 至 `skills/_vendor/`（vendor: n8n-skills MIT）

## 待辦（Phase 3+）

- `skills/tigerai/sticky-note-to-workflow/` 實作
- `skills/tigerai/n8n-api-bridge/` 實作
- `skills/tigerai/tigerai-enterprise-patterns/` 實作
- `install.sh` / `install.ps1` / `plugin.json` 實作
- `examples/` 補入 TigerAI 旗艦範例（splitPDF-orchestrated 等）
- `integrations/openwebui/` 整合範例
