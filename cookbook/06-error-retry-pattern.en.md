# Cookbook 06 — Error handling and retry

> 🌐 **English** | [繁體中文](06-error-retry-pattern.md)

## Use case
Calling an unstable external API (network jitter, transient 5xx); needs retry; alert humans on exhaustion.

---

## Sticky note content

### 🌱 Plain-language version (recommended)

**【English】**

```text
When someone calls my webhook, I fetch https://flaky-api.example.com/data.

This API is flaky, so:
  - On failure, retry up to 3 times (wait 1s, 2s, 4s in between)
  - Only retry on server errors (5xx); 4xx errors give up immediately
  - After 3 failures → notify Slack #ops-alert AND email oncall@example.com

On success, write the data into Google Sheets.

⚠️ Assumptions: oncall mailbox + #ops-alert exist; Slack and Gmail credentials configured
```

**【繁體中文】**

```text
有人 call 我的 webhook 時，我要去抓 https://flaky-api.example.com/data。

這個 API 不太穩定，所以：
  - 失敗時重試最多 3 次（中間等 1 秒、2 秒、4 秒）
  - 但只有伺服器錯誤（5xx）才重試；4xx 那種錯誤直接放棄不要硬撐
  - 三次都失敗 → Slack 通知 #ops-alert，同時寄信給 oncall@example.com

成功的話就把資料寫進 Google Sheet。

⚠️ 假設：oncall 信箱與 #ops-alert 已存在、Slack 與 Gmail credential 都設好了
```

<details>
<summary>📐 Advanced: DSL strict syntax</summary>

```markdown
## Need: API call retry + failure alert

@trigger: webhook POST /trigger-sync
@step: call API GET https://flaky-api.example.com/data
  - retry: up to 3 times, exponential backoff (1s, 2s, 4s)
  - retry on 5xx only; fail-fast on 4xx
@step: success → write Google Sheet
@step: failure (after 3 retries) → Slack #ops-alert + Email oncall@example.com
@on-error: same as failure path

@assume: 5xx is transient, 4xx is permanent (e.g. 401 should not retry)
@assume: oncall@example.com and #ops-alert exist
@assume: Slack and Gmail credentials configured
```

</details>

---

## Layer 2 nodes

```text
[Webhook]
   ↓
[HTTP Request]   ← built-in retry: 3, retryInterval=exponential
   │ success                    │ continueOnFail
   ↓                            ↓
[Google Sheets: append]    [IF: $json.error?]
                                ↓ true
                           [Slack: #ops-alert]
                                ↓
                           [Gmail: oncall@]
```

| Node | Highlights |
|---|---|
| HTTP | `retry.enabled=true`, `maxTries=3`, `waitBetween=1000` (n8n native is fixed-interval; need code for exp) |
| Code (alt) | hand-write fetch + try/catch + `await new Promise(r=>setTimeout(r, 2**i*1000))` |
| IF | check `$json.error` exists |
| Slack / Gmail | parallel notifications |

> In the workflow settings, select a separate workflow that starts with **Error Trigger** to centralize execution failures that escape node-level handling. Keep API retries in the original workflow. [n8n error handling](https://docs.n8n.io/flow-logic/error-handling/)

### Detect silent failures and track alert delivery

- Define each workflow's success deadline in the business timezone and its minimum expected output. Check on an independent schedule for missed runs, overdue successes, and successful executions with missing outputs. Treat monitoring query errors, incomplete pagination, and missing execution data as unknown, and route them to a monitoring-failure alert.
- Build an event key from the workflow ID, check, expected run window, and notification channel. Claim the event atomically with a durable unique key and a claim expiry before sending. Update state only when the claim is still valid and its identifier matches. Mark the event accepted after the provider acknowledges the request. Keep explicit send failures eligible for bounded retries. If the claim expires, the send outcome is unknown, or the state update fails after sending, reconcile using the same idempotency key or provider records where available. If the channel supports neither idempotent deduplication nor record lookup, keep the outcome unknown and decide how to proceed based on the tolerable risk of missing or duplicate delivery.
- For acceptance, simulate a missed run, missing output, incomplete monitoring data, a failed send, and overlapping schedule runs. Include a case where the first run is still sending when its claim expires and the second run takes over. Verify that the expired claim cannot overwrite the state after takeover. Check alert classification, retries, deduplication, and handling of unknown outcomes. Confirm execution data availability and provider acknowledgement on the target deployment. Verify receipt separately if required.

Design references from static review of public templates. [Template 22417](https://n8n.io/workflows/22417) · [Template 22420](https://n8n.io/workflows/22420) · [Template 23658](https://n8n.io/workflows/23658) · [Template 24084](https://n8n.io/workflows/24084)

### Six design gaps for external entry points and async flows (static review, week of 2026-12-13)

These six items recurred in the static review of the 201 templates in the 2026-12-13 batch (121 created that week, 80 older backfills), as gaps or reusable practices. **Evidence cites template IDs and official links only; no template content is copied. The templates were read statically and the target instance was not tested**, so verify each item on your own n8n instance before relying on it. Official node docs: [Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/), [Respond to Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/), [Wait](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait/), [Crypto](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.crypto/).

1. **Webhook signature verification**: compute the HMAC over the raw body (enable Raw Body on the Webhook node), compare in constant time, add a timestamp window against replay, and return 401 on failure. Keep the secret in a credential or secret manager, never in a node. The only complete practice found statically is [#24604](https://n8n.io/workflows/24604) (all four requirements). Common gaps in partial practices: the secret kept in a Set node field, against "never in a node"; comparison with `includes` or plain string equality instead of constant time; no timestamp window. Counter-example: computing the HMAC over a re-serialized body (`JSON.stringify`), comparing with `===`, having no timestamp window, and filtering a failed check in a later IF instead of returning 401. No signature check was found statically in 4 other templates.
2. **Polling needs an attempt cap and a deadline**: give every polling loop a maximum attempt count and a total deadline, and route terminal states (success, failure, timeout) separately. Treat a timeout as "unknown" and notify; do not record it as success or failure. Before re-submitting, look the job up by its ID to avoid double billing . Caps seen in [#22332](https://n8n.io/workflows/22332), [#24698](https://n8n.io/workflows/24698), [#24721](https://n8n.io/workflows/24721), [#24676](https://n8n.io/workflows/24676), [#24730](https://n8n.io/workflows/24730); one more template showed no attempt cap statically.
3. **Acknowledge first, then process, with a dedup lock and a failure queue**: verify the signature → write a durable processing lock under a unique key → return 200 → process → update state. Failures go to a failure queue that replays with backoff and an isolation cap; a scheduled sweep reclaims stuck locks. Practice seen in [#24604](https://n8n.io/workflows/24604) (acknowledge with 200 first; durable claim, DLQ, backoff and a reclaim sweep); some templates have a durable claim, a DLQ and backoff but respond after forwarding, so they do not acknowledge first, and others only do event dedup and alert registration with no failure queue, so they are partial at best. Three cautions: replying before persisting can lose the event; and when the external step finished but the local mark failed, the event is re-sent, so downstream calls need an idempotency key. The failure queue may retain sensitive content, so set a retention limit.
4. **Out-of-order events apply only if newer**: carry a version or event time and write only when it is newer than the stored one; skip equal or older events and return a success code so retries cannot roll data back. See [#24739](https://n8n.io/workflows/24739); out-of-order deletion is a risk to guard against; approvals tied to a data version in [#24083](https://n8n.io/workflows/24083), [#24128](https://n8n.io/workflows/24128), [#24674](https://n8n.io/workflows/24674).
5. **Spend caps, and preview plus approval**: set a per-run and daily cap or a budget gate before calling a paid API; when the cap is hit, record "not checked", not "no". Preview irreversible or outbound actions, get human approval, apply, then verify. Caps in [#22332](https://n8n.io/workflows/22332), [#23680](https://n8n.io/workflows/23680), [#24663](https://n8n.io/workflows/24663), [#24593](https://n8n.io/workflows/24593), [#24767](https://n8n.io/workflows/24767), [#24721](https://n8n.io/workflows/24721), [#24787](https://n8n.io/workflows/24787); no cost throttle was found statically in 2 other templates. Preview and approval in [#24667](https://n8n.io/workflows/24667), [#24751](https://n8n.io/workflows/24751), [#24781](https://n8n.io/workflows/24781), [#22322](https://n8n.io/workflows/22322), [#22356](https://n8n.io/workflows/22356).
6. **Concurrent Sheet read-modify-write**: a Google Sheets read followed by a write is not atomic, so concurrent webhooks can double-count, send duplicate emails, or defeat duplicate checks (3 templates in this static review; Data Table race also in [#24739](https://n8n.io/workflows/24739)). Serialize updates through a single writer (for example append-only event rows aggregated by one workflow), or use storage that can compare and update the revision in one atomic operation; dedupe on a unique key. Re-reading a revision/version column before writing ([#24674](https://n8n.io/workflows/24674), [#22385](https://n8n.io/workflows/22385)) only narrows the race window: if compare and update are separate requests, two executions can still overwrite each other.

The base practices for error handling, retry and alert delivery stay as described in the sections above; this section only adds the entry-point and async gaps.

### Human approval and external writes (static review, week of 2026-12-20)

These three items come from templates in the 2026-12-20 batch and the 2026-12-13 closeout backfill. **Static review only: nothing was imported or tested on an instance**, so verify on your own n8n instance before relying on them.

1. **Re-read after approval, then act**: source data can change while the workflow waits. After approval, re-read the data relevant to the approved proposal. If it has changed, save a draft or request fresh approval (see [#25205](https://n8n.io/workflows/25205), [#24893](https://n8n.io/workflows/24893)). Bind approval to the proposal version and atomically claim it before acting (see [#24860](https://n8n.io/workflows/24860)). For scheduled actions that re-read state first and advance the stage only after a successful send, see [#25246](https://n8n.io/workflows/25246) and [#25394](https://n8n.io/workflows/25394).
2. **Record write intent first; reconcile when the response is lost**: persist the intent before calling the external system, and on a timeout or unknown result reconcile using a stable key. Keep the result uncertain if the lookup fails, is incomplete, or may lag. Retry automatically only after reliably confirming the write did not occur or when the same idempotency key makes the retry safe. [#25350](https://n8n.io/workflows/25350) illustrates the flow, with a lookup limited to 100 tasks, so a miss does not prove the write did not occur. For lookups before filling in a missing record, see also [#25173](https://n8n.io/workflows/25173) and [#25241](https://n8n.io/workflows/25241).
3. **Check the approval node after import**: a template that says it is approval-gated may not have a configured gate. In the public JSON of 3 templates, all Gmail nodes, including the decision node, have empty parameters, so it cannot be determined whether they were never configured or the public data omits them. For Gmail approvals, verify Send and Wait for Response is configured before activation. Whatever verifiable approval mechanism you use, test approval, rejection, and timeout separately in a test environment. Allow external writes only after valid approval.

### Spend, outbound and import checks (static review, week of 2026-12-27)

These items come from the 18 templates of the 2026-12-27 batch and 17 templates added at the 2026-12-20 closeout. **Static review only: nothing was imported or tested on an instance.** The batch contains groups of near-identical templates by the same author, so counts do not describe all templates. Verify on your own n8n instance before relying on them. Related guardrails: [`spec/security-guardrails.en.md`](../spec/security-guardrails.en.md) 2.2, 2.8 and 2.11.

1. **Paid or outbound actions: preview by default, then quote, cap, approval, idempotency key.** Ship with preview or dry run as the default and real writes or sends off until someone switches them on (in one template `dryRun` defaults to on and settings are checked before the paid call; [#25308](https://n8n.io/workflows/25308): client mails go to the firm unless `sendToClients` is set, and write and send nodes are disabled on import). For a paid API, get a free quote first, check it against a spend cap (including that the quantity matches the request), ask for approval that expires on timeout, then call with an idempotency key ([#26450](https://n8n.io/workflows/26450)). A key only helps if the provider honors it, and sending a header does not make a call safe; a retried write or send step without a de-duplication key can run twice. In [#26387](https://n8n.io/workflows/26387) the paid call node `Post a $1 call` carries an `idempotencyKey` and has no retry; but among its 17 retry nodes, the Gmail sends, the calendar insert and the data table insert have no de-duplication key, so a retry could repeat them (static observation, not tested).
2. **A draft plus a notification plus HTTP 202 is not an approval.** In 4 templates the "human approval" is a Gmail draft, a Slack message and a 202 response. The public JSON shows no waiting or resuming approval node, and whether the external review is bound to the proposal is unverified. For "approve, then execute", use Send and Wait with a time limit ([#26450](https://n8n.io/workflows/26450), [#26387](https://n8n.io/workflows/26387)) and apply the re-read and claim steps above. If offline approval is deliberate, say so and build the resume side separately.
3. **Check LLM drafts mechanically before sending.** In [#24775](https://n8n.io/workflows/24775) every invoice number and amount must appear verbatim in the draft, banned wording is rejected, and one failed draft stops the whole batch and alerts a person. Run cheap deterministic rules before the model ([#25588](https://n8n.io/workflows/25588)) and let the policy cap override the model's suggestion (as one template does). These checks catch format and wording, not whether the content is right, so keep human approval for high-impact messages.
4. **Do not let a write-back trigger yourself.** When a workflow writes to the system whose change event starts it, record the decided value and an `applying` status in a ledger before the write, so the event caused by the write compares equal and opens no new case ([#24863](https://n8n.io/workflows/24863)). A failed write leaves `applying`, which a scheduled sweep must settle. This is evidence from a single template.
5. **Approval ledger and claims.** Update the case with a conditional filter (key plus `status = pending`) so a late answer has no effect, and re-read the case and the source record before the final write, comparing the fields that matter ([#24863](https://n8n.io/workflows/24863)). Write the intent first and skip the action if that write fails ([#25600](https://n8n.io/workflows/25600)). A claim that is written, waited on and read back ([#25588](https://n8n.io/workflows/25588)) is not atomic: it only narrows the overlap window. For strict once-only, use a single writer or a store that can compare and update in one operation. Whether a conditional update is atomic depends on the store and was not verified. Also, in #24863 the `status = pending` condition is used only in the answer write-back and the escalated-state save nodes; the final `applying` write filters on the key only and is not a conditional update.
6. **Fail closed.** An empty allowlist must deny: [#26450](https://n8n.io/workflows/26450) denies; in another template an empty list makes that list check pass, and other access controls are unverified. Test with an empty list and an unlisted ID. For LLM tools, fix the scheme and host in the node and let the model fill only constrained parameters. In that template the `Read a Docs Page` tool takes its whole URL from `$fromAI`, so text injected into a prompt may influence where the request goes; [#25822](https://n8n.io/workflows/25822) and 2 other templates keep the host fixed.
7. **After import, check what each entry point reaches and whether the description matches the nodes.** In the 2026-12-27 batch the 12 Webhook nodes sit in 10 templates: in the 9 templates whose parameters are readable, 11 nodes show no built-in authentication (the JSON has no `authentication` parameter, which is the same as the default none); one node in another template has empty parameters and cannot be confirmed. Verification may sit in later nodes or at the deployment layer, which this review cannot see. For each Webhook and Form entry, confirm authentication or signature validation and list the paid, outbound or writing nodes behind it, especially money-related and writing ones (also check the strength of any home-made token or signature comparison). Then compare the outer title and description with the inner nodes: in some templates the services or trigger named in the title or description differ from the visible nodes, which does not support the outer description; some may have nearly all parameters empty, so no URL, prompt or authentication setting can be confirmed. Judge by the inner JSON, and do not count a claimed control as configured when its parameters are empty.

---

## Layer 3

```markdown
### 🤖 AI implementation notes — Retry + failure alert

**Node choices**
- HTTP node native retry: simple but no exponential backoff
- For strict exponential, use a `code` node (sample provided)
- Failure path: dual Slack + Gmail to avoid single-channel failure

**Required credentials**
- [ ] Google Sheets OAuth2
- [ ] Slack OAuth2
- [ ] Gmail OAuth2

**Assumptions**
- API 5xx is transient, 4xx is permanent (e.g. 401 should NOT retry)
- oncall mailbox and Slack channel exist

**Test recipe**
1. Mock 500 three times → verify retries
2. Mock persistent 500 → verify both Slack + Gmail receive
3. Mock 401 → verify NO retry, fast-fail

**Known limits**
- n8n native retry uses fixed interval, not exponential (alt noted in Layer 2)
- If alert path itself fails (Slack down), no fallback

**Mapped to user requirements**
- @trigger → Webhook
- @step (retry) → HTTP retry config
- @step (success) → Google Sheets
- @step (failure) → Slack + Gmail
- @on-error and failure share the same fallback path
```
