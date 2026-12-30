---
name: n8n-security-governance
description: Review an AI-coded application or n8n workflow for production security and change-control readiness. Use for security audits, production readiness, enterprise governance, auth/SQL/secret review, SECURITY-CAVEATS.md, version control, rollback, release tagging, CI/CD, advisory security guardrails when building a workflow, or before declaring a Code2n8n port deployable.
---

# n8n Security Governance

Use this skill as the production gate for AI Coding and Code2n8n work. A working demo is not automatically safe, traceable, or reversible.

## Required outputs

Produce all applicable artifacts:

1. `SECURITY-REVIEW.md`: scope, trust boundaries, checks, evidence, findings, and decision.
2. `SECURITY-CAVEATS.md`: unresolved findings that block or limit deployment.
3. `CHANGELOG.md` entry: user-visible security or workflow behavior changes.
4. Workflow change-history sticky note: internal version, date, and plain-language change.
5. Release traceability: source commit SHA, workflow version/tag, validation result, and rollback target.

Never include real secrets, tokens, passwords, credential values, or sensitive customer data.

## Generation-time guardrails (advisory)

Security starts when the workflow is built, not only when it is scanned afterwards. A "guardrail" here is a recommendation or risk reminder the AI raises on its own initiative. Both generation and review use the rule IDs in [`spec/security-guardrails.md`](../../../spec/security-guardrails.md) (English: [`security-guardrails.en.md`](../../../spec/security-guardrails.en.md)) as the single source; do not restate or rename them here.

How the AI behaves:

- Adopt the safer choice by default and say why in a sentence or two. The user may decline.
- If the user wants a different approach, follow the user's decision. Explain the risk, offer an alternative, and record the choice. Do not refuse, block, or ask for a justification.
- Scan output is information and recommendations. Report it as it is and let the user decide what to act on; findings do not stop delivery.
- Optionally, with the user's agreement, leave one line in the node's notes: `guardrail-ack: <rule ID> -- <the user's explanation, may be omitted>`. The scanner prints it as an `ACK` line instead of a reminder; it has no effect on detection rules such as `secret:*` and `jscode:*`.
- The recommendations are advice only. The final decision and responsibility rest with the user.

### Guardrail checklist (review and generation)

Go through each rule ID and record one of: adopted, user chose not to adopt, not applicable, cannot be checked automatically yet. Each item is a recommendation; the user decides.

- [ ] `secret:hardcoded`: keep secrets in n8n credentials rather than parameters, headers, URLs, Code, `pinData`, or sticky notes.
- [ ] `webhook:no-auth`: set Header, Basic, or JWT authentication on Webhooks; add an IP allowlist where feasible; use an unguessable path.
- [ ] `form:no-auth`: set authentication on externally exposed Form Triggers; note internal-only use in the notes.
- [ ] `tls:allow-unauthorized-certs`: keep TLS certificate checks on; use https for non-local addresses.
- [ ] `exec:execute-command`, `exec:ssh`: prefer alternatives to Execute Command and SSH nodes; if used, note why.
- [ ] `file:rw-access`: prefer alternatives to local file read/write nodes; if used, confine paths and note why.
- [ ] `header:hardcoded-authorization`: use credentials instead of a literal Authorization header value.
- [ ] `approval:destructive-needs-gate`: put a human approval step before destructive or money-moving actions (pattern: `examples/templates/human-approval-gate`).
- [ ] `error:no-handling`: give external calls `onError` handling or an Error Workflow; use backoff for retries; avoid silent failures.
- [ ] `ai:agent-no-guardrails`: pass an externally facing AI Agent's input and output through the native Guardrails node (`@n8n/n8n-nodes-langchain.guardrails`) instead of a hand-written Code node.
- [ ] `ai:agent-code-tool`: prefer not to attach arbitrary-code tools to an Agent; use least-privilege tools; suggest human approval for side-effect tools; treat external text as untrusted; limit iterations and cost.
- [ ] `data:pii-minimization`: keep personal data minimal; avoid real data in `pinData` or sticky notes; keep secrets and personal data out of logs.

### Scan and annotations

Before delivery run `node scripts/security-scan.mjs <workflow.json>` and report the output honestly, as information and recommendations. Rules with no scanner coverage are recorded as "cannot be checked automatically yet", not as passed. Write the references, the recommendations (this checklist's statuses) and the scan result into the Layer 3 note and the relevant node notes, and put only a summary in the conversation; the order and format are defined in [`spec/references-disclosure.md`](../../../spec/references-disclosure.md) Chapter 4 (scan in Chapter 8) and are not repeated here. Guardrails reduce risk; they do not make a workflow secure, and the annotations should not claim otherwise.

## Security review

### 1. Establish scope and trust boundaries

Inventory:

- Public and internal entry points: webhook, REST, form, queue, schedule, CLI.
- Identities: user, admin, service account, n8n credential, worker.
- Sensitive data: secrets, PII, files, prompts, database records, logs.
- Side effects: writes, deletes, notifications, external calls, privileged actions.
- Trust transitions: internet to webhook, workflow to worker, worker to database, AI agent to tool.

### 2. Run mandatory checks

| Area | Minimum checks |
| --- | --- |
| Authentication | Real session/JWT/OAuth validation; no constant-success stubs; login rate limiting |
| Authorization | Route/node-level permission checks; least privilege; tenant/resource ownership |
| Injection | Parameterized SQL values; allowlisted identifiers; command/path/template injection |
| Webhooks | Signature/token verification; replay protection; timestamp tolerance; fast response |
| Secrets | n8n Credentials or approved secret manager; no source/env/log/UI disclosure |
| Input/files | Schema validation; size/MIME limits; filename sanitization; isolated storage |
| Browser/API | CSRF, CORS, secure cookies, security headers, safe error responses |
| AI/agents | Untrusted tool/retrieval content; prompt-injection boundaries; tool allowlists |
| Data | Retention, deletion, encryption, log redaction, backup access |
| Operations | Audit logs, alerts, retry/idempotency, incident owner, credential rotation |
| n8n | Authenticated production webhooks; credential references; restricted Code node/env access |
| Dependencies | Lockfiles, vulnerability scan, pinned images/actions, license review |

Use deterministic scanners when supported: dependency audit, secret scan, SAST, container scan, and n8n instance audit. Record tool versions and commands. Scanner results never replace manual auth and trust-boundary review.

#### Webhook and async design gaps (static review, week of 2026-12-13)

Recurring gaps in the 201 templates in the 2026-12-13 batch (121 created that week, 80 older backfills), read statically; the target instance was not tested, so verify on your own instance. Details and template IDs: [cookbook 06](../../../cookbook/06-error-retry-pattern.en.md).

- Verify an HMAC over the raw body in constant time with a timestamp window; return 401 on failure (complete practice found statically only in [#24604](https://n8n.io/workflows/24604); some templates are partial; 3 templates showed none).
- Cap every polling loop by attempts and deadline; a timeout is "unknown" ([#24721](https://n8n.io/workflows/24721), [#24698](https://n8n.io/workflows/24698); one template showed no cap statically).
- Persist a unique-key lock before acknowledging; send failures to a bounded failure queue; make downstream calls idempotent ([#24604](https://n8n.io/workflows/24604); some templates have the lock and queue but respond after forwarding, or reply before persisting).
- Apply out-of-order events only when newer than the stored version ([#24739](https://n8n.io/workflows/24739)).
- Put a spend cap or budget gate before paid APIs, and for irreversible or outbound actions, preview the action, obtain approval, execute it, and verify the result ([#22332](https://n8n.io/workflows/22332), [#24767](https://n8n.io/workflows/24767), [#24667](https://n8n.io/workflows/24667), [#24751](https://n8n.io/workflows/24751)).
- Do not rely on a Sheet read-then-write for counters or dedup under concurrency; serialize updates through a single writer, or use storage that can compare and update a revision in one atomic operation. A separate re-read before writing does not close the race ([#24674](https://n8n.io/workflows/24674)).

#### Approval and external-write checks (static review, week of 2026-12-20)

Not tested on any instance. Details and template IDs: [cookbook 06](../../../cookbook/06-error-retry-pattern.en.md).

- After a human approval, re-read the data relevant to the approved proposal; if it changed, save a draft or request fresh approval. Bind approval to the proposal version and atomically claim it before acting ([#25205](https://n8n.io/workflows/25205), [#24860](https://n8n.io/workflows/24860)).
- Persist write intent before an external write. Reconcile by a stable key; keep the result uncertain if the lookup fails, is incomplete, or may lag, and retry automatically only after reliably confirming no write occurred or when the same idempotency key makes it safe ([#25350](https://n8n.io/workflows/25350), whose lookup covers at most 100 tasks).
- Do not accept an approval gate from a template's title or notes. For Gmail approvals, verify Send and Wait for Response is configured (in the public JSON of 3 templates, all Gmail nodes, including the decision node, have empty parameters). Test approval, rejection, and timeout separately; allow external writes only after valid approval.

#### Gates for external actions and imports (static review, week of 2026-12-27)

Not tested on any instance; the batch contains groups of near-identical templates, so counts do not describe all templates. Details and template IDs: [cookbook 06](../../../cookbook/06-error-retry-pattern.en.md).

- Paid or outbound actions: default to preview or dry run, then quote, spend cap, approval that expires on timeout, and an idempotency key (only useful if the provider honors it; sending the header alone is not protection), in that order ([#26450](https://n8n.io/workflows/26450), [#25308](https://n8n.io/workflows/25308)).
- A draft plus a notification plus HTTP 202 is not an approval gate: the public JSON shows no waiting or resuming approval node, and whether external review is bound to the proposal is unverified. For "approve, then execute", use Send and Wait with a time limit (4 templates versus [#26450](https://n8n.io/workflows/26450), [#26387](https://n8n.io/workflows/26387)).
- Check an LLM draft mechanically before sending: required facts appear verbatim, banned wording is absent, and one failure stops the batch. Run deterministic rules before the model, and never let model output exceed a policy cap ([#24775](https://n8n.io/workflows/24775), [#25588](https://n8n.io/workflows/25588)).
- When the workflow writes back to the system whose change event starts it, record the decided value and an `applying` status first so the resulting event is recognized as its own ([#24863](https://n8n.io/workflows/24863)).
- Use a conditional update and re-read before the final write; write the intent first and skip the action if that write fails ([#24863](https://n8n.io/workflows/24863), [#25600](https://n8n.io/workflows/25600)); in #24863 the final `applying` write filters on the key only. A claim that is written, waited on and read back ([#25588](https://n8n.io/workflows/25588)) is not atomic and only narrows the overlap window. Whether a conditional update is atomic depends on the store and was not verified.
- Fail closed: an empty allowlist must deny ([#26450](https://n8n.io/workflows/26450) denies; in another template an empty list makes that list check pass, and other access controls are unverified). Fix the scheme and host of LLM tool URLs and let the model fill only constrained parameters (one template takes the whole URL from the model; fixed hosts in [#25822](https://n8n.io/workflows/25822) and one other template).
- After import, list every Webhook and Form entry, confirm its authentication or signature, and note which paid, outbound or writing nodes it reaches (12/27 batch: of the 12 Webhook nodes in 10 templates, 11 nodes in the 9 templates with readable parameters show no built-in authentication, because the `authentication` parameter is absent, which equals the default none; one node in another template has empty parameters and cannot be confirmed; verification may sit in later nodes or at the deployment layer). Compare the outer description with the inner nodes, remember that the visible nodes may not support the outer description, and look for empty parameters; judge by the inner JSON.

### 3. Record findings

Each finding must contain:

```markdown
## SEC-001: Short title
- Severity: Critical | High | Medium | Low | Informational
- Status: Open | Mitigated | Accepted | False positive
- Evidence: file:line, workflow/node, request/response, or reproducible command
- Impact:
- Reproduction:
- Required fix:
- Validation:
- Owner:
- Target version:
```

Do not call an issue fixed without a regression test or repeatable validation.

### 4. Make a deployment decision

- **PASS**: no unresolved Critical/High findings; validation and rollback evidence exist.
- **CONDITIONAL**: only documented Medium/Low risks remain with owner and due date.
- **BLOCKED**: unresolved Critical/High finding, fake/missing auth, exposed secret, injection, or no rollback path.

If the decision is not PASS, publish `SECURITY-CAVEATS.md` and remove "production-ready" or "enterprise-ready" claims.

## Version control and change governance

Security without traceability is incomplete. Apply these controls to source, workflow JSON, and operational configuration.

### Source control

- Work from a named branch; protect the release branch with review and CI.
- Commit workflow JSON, SDD, field mapping, security review, tests, and migration notes together.
- Keep credentials, `.env`, execution data, and local backups out of Git.
- Add a security-impact note when auth, permissions, credentials, data access, or webhook behavior changes.
- Tag approved releases using the repository convention and record the commit SHA.

### Workflow versioning

- Maintain SemVer in the first sticky note: `v<major.minor.patch> YYYY-MM-DD: summary`.
- Major: breaking contract or behavior change.
- Minor: backward-compatible capability or node path.
- Patch: fix, hardening, documentation, or non-breaking refactor.
- Export the exact reviewed workflow JSON after validation.
- Apply an n8n tag containing the release/version identifier; keep import separate from production activation.

### n8n runtime upgrade review

Record the installed and proposed fixed versions, package or image variant, and image digest where applicable. Check each advisory against the deployment line and its affected features. Record the selected minimums in `SECURITY-REVIEW.md` and include worker and task runner versions in the rollout evidence.

**Source and date:** minimums come from the advisories published 2026-12-10 (eight) and 2026-12-23 (seven). The targets and channel pointers were checked on 2026-12-28 (21:22–21:25 Taipei), after the 12/21–12/27 period ended; no newer advisory or fixed release had appeared by then. The targets are this review's judgment, not vendor advice, and were not tested on any instance. It is a static review of published GitHub security advisories, releases, lockfiles and registry data; upgrading a live instance needs separate owner authorization. It supersedes the 2026-12-20 targets (1.123.111, 2.50.16, 3.6.8 or 3.5.8, 3.7.4).

The eight advisories published 2026-12-10 (npm `n8n` and standard Docker images; as of 2026-12-17, crff is CVE-2026-154447, 3jgj CVE-2026-154448, hgrm CVE-2026-154449, with no change to ranges or fixes since, and the other five have no CVE) are [wmc2](https://github.com/n8n-io/n8n/security/advisories/GHSA-wmc2-39vm-5q69) (high 8.7), [crff](https://github.com/n8n-io/n8n/security/advisories/GHSA-crff-57pm-j5ph) (high 8.6), [3jgj](https://github.com/n8n-io/n8n/security/advisories/GHSA-3jgj-pgcx-f7g2), [2hp6](https://github.com/n8n-io/n8n/security/advisories/GHSA-2hp6-wg77-qcr7), [hgrm](https://github.com/n8n-io/n8n/security/advisories/GHSA-hgrm-32rp-xj83), [fjj8](https://github.com/n8n-io/n8n/security/advisories/GHSA-fjj8-gr6h-jqvj), [892g](https://github.com/n8n-io/n8n/security/advisories/GHSA-892g-7hjg-m9qv), and [3gj2](https://github.com/n8n-io/n8n/security/advisories/GHSA-3gj2-h35g-8228) (medium).

The seven advisories published 2026-12-23 (CVSS 4.0 scores from the vendor; none has a CVE as of 2026-12-28): [74cg](https://github.com/n8n-io/n8n/security/advisories/GHSA-74cg-w924-5fhq) Onfleet node (high 8.7), [2mww](https://github.com/n8n-io/n8n/security/advisories/GHSA-2mww-g3mx-q2gq) Code node HTTP request agent options (high 8.7), [grmv](https://github.com/n8n-io/n8n/security/advisories/GHSA-grmv-q83v-hvpr) Edit Image node versions 1 and 1.1 (high 8.7), [p92p](https://github.com/n8n-io/n8n/security/advisories/GHSA-p92p-r46p-g8gw) community-package disable setting not enforced (high 7.5), [35pc](https://github.com/n8n-io/n8n/security/advisories/GHSA-35pc-7m6h-6c56) binary data in expressions exposes process memory (high 7.1), [73vr](https://github.com/n8n-io/n8n/security/advisories/GHSA-73vr-6rfj-jg48) project restriction on external secrets not applied when testing or connecting credentials (medium 6.0), and [w8hp](https://github.com/n8n-io/n8n/security/advisories/GHSA-w8hp-vwfm-fppx) MySQL node when `NO_BACKSLASH_ESCAPES` is enabled (medium 5.8). Most need an authenticated member who can create and run workflows; the vendor says 74cg applies even when the Execute Command node is disabled.

| Deployment line | 12/23 seven: lowest fixed release | Earlier advisories (12/10 eight and p3cc): fixed releases listed | Evaluation target (this review) |
| --- | --- | --- | --- |
| 1.123.x | 1.123.112 for six; 73vr lists no 1.x range or fix | wmc2, fjj8: 1.123.106; 2hp6: 1.123.83; p3cc: 1.123.102. crff, 3jgj, 892g, 3gj2, hgrm list no 1.x fixed release | [1.123.112](https://github.com/n8n-io/n8n/releases/tag/n8n%401.123.112); covers only the advisories that list a 1.x fix |
| 2.49.x | No same-line fix; the first fixed release is 2.50.19 | 3gj2, p3cc: 2.49.7. wmc2, crff, fjj8, 3jgj, 892g list no 2.49.x fix. 2hp6 and hgrm are already covered | Cross to [2.50.20](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.20) |
| 2.50.x | 2.50.19 (all seven) | wmc2, crff, fjj8, 3jgj, 892g: 2.50.9; 3gj2: 2.50.2; p3cc: 2.50.2 | [2.50.20](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.20) |
| 3.4.x (Docker) | No same-line fix | 3gj2, p3cc: 3.4.1. wmc2, crff, fjj8, 3jgj, 892g list no 3.4.x fix | Cross to [3.7.6](https://github.com/n8n-io/n8n/releases/tag/n8n%403.7.6) |
| 3.5.x (Docker) | No same-line fix; the last 3.5 release is 3.5.8 | The same five: 3.5.6 | Cross to 3.7.6 |
| 3.6.x (Docker) | No same-line fix; the last 3.6 release is 3.6.8 | The same five: 3.6.1 (3.6.0 is affected) | Cross to 3.7.6 |
| 3.7.x (current stable, Docker) | 3.7.5 for six; grmv lists no 3.x | Above all eight advisory ranges | 3.7.6 |
| 3.8.x prerelease (Docker) | 3.8.1 for six; grmv lists no 3.x | Above all eight advisory ranges | [3.8.2](https://github.com/n8n-io/n8n/releases/tag/n8n%403.8.2), only for deployments already on the prerelease line |

Notes for reading the table:

- Crossing to another line is a migration, not a patch: never describe 2.49.x, 3.4.x, 3.5.x or 3.6.x as fixed for the 12/23 advisories. For 2.49.x and 3.4.x, "no same-line fix" follows the literal `<` ranges in the advisories; the vendor did not separately state whether those lines are affected. For 1.x, the same literal reading places it in range for crff, 3jgj, 892g, 3gj2, and hgrm with no 1.x fix, but the vendor does not say whether 1.x has the affected feature.
- Three points the vendor leaves open; assume neither "fixed" nor "not affected" until the vendor says so or you test. (1) 73vr on 1.x: no 1.x range or fix is listed, and a source file touched by the fix exists in 2.50.18 but not in 1.123.112 (indirect evidence, not a vendor conclusion). (2) grmv on 3.x: only 1.123.112 and 2.50.19 are listed; the 3.7.6 Edit Image declares the same versions as 2.x (`[1, 1.1, 2]`, default 2); it differs in being smaller (about 21 KB versus about 37 KB in 2.50.19) and in lacking the character check added in 1.x and 2.x, but whether 3.x is affected is unverified. (3) The 74cg mitigation names the Notion node too, but its affected-feature text covers only Onfleet, and 2.50.19 and 3.7.5 changed Notion v3; whether Notion is affected is not stated.
- The vendor-listed mitigations are short-term only and do not fully remove the risk. For each applicable advisory, apply its listed mitigations and verify that the relevant feature and configuration are available on the deployed release: restrict the instance to fully trusted users, `NODES_EXCLUDE` for the affected node types (Onfleet, Notion, Code, Edit Image), and for p92p set `N8N_UNVERIFIED_PACKAGES_ENABLED=false` and `N8N_COMMUNITY_PACKAGES_PREVENT_LOADING=true`, because `N8N_COMMUNITY_PACKAGES_ENABLED=false` was not applied to install and load. Where the Assistant advisory applies and the Assistant is unused, verify that disabling it (`N8N_INSTANCE_AI_ENABLED=false`) takes effect.
- Channel pointers move; do not treat any alias as proof of a fixed state. Checked 2026-12-28: GitHub tag `stable` and Latest Release point to 3.7.6, `beta` to 3.8.2, `v2` to 2.50.20; Docker `stable` and `latest` are 3.7.6, `beta` and `next` are 3.8.2, `2` is 2.50.20. **Docker `1` was last pushed on 2026-03-25 and is far below 1.123.112, so following `:1` gets no 1.x fix.** There is no Docker `3` tag. npm `latest` is 2.50.20 and `rc` is 1.123.112, but npm `stable` is 2.49.9 (below the five 12/10 thresholds of 2.50.9 and all seven 12/23 thresholds; it does meet 3gj2, p3cc, hgrm and 2hp6) and `beta` and `next` are 2.50.5 (below 2.50.9 and 2.50.19). npm `n8n` has no 3.x release; use the Docker image for 3.x. Pin by version and record the digest.
- The advisories do not list image suffixes. The 2026-12-20 review saw `-pc` and `-debian` tags for 3.6.8 and a `-pc` tag for 2.50.16; this review did not check them for the new targets, so choosing a matching tag is an inference from the version number, not vendor text.
- Do not use 1.123.107 as a target: it has npm and Docker artifacts but no GitHub Release or tag. Image aliases (`latest`, `stable`, `beta`, `next`, `2`) move.
- Earlier minimums for the cited 2026-12-06 issues (1.123.102, 2.49.7, 2.50.2, 3.4.1) are lower than the targets above and remain satisfied by them. Check current advisories before each rollout. Pointer-compression images have their own listed tags for the expression advisory. [WebSocket advisory (CVE-2026-154440)](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3cc-p7wp-f2x7) · [Execution-data redaction advisory](https://github.com/n8n-io/n8n/security/advisories/GHSA-rqx8-m8xf-23ff) · [Expression advisory](https://github.com/n8n-io/n8n/security/advisories/GHSA-w6f8-8qh4-h3j4)
- Outbound destination validation first appears in the release notes for 2.50.7, 3.4.3, and the 3.5.2 prerelease on their respective lines. These are release-note hardening versions, not upgrade targets; the targets above are later releases. Verify expected outbound calls in staging. [2.50.7](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.7) · [3.4.3](https://github.com/n8n-io/n8n/releases/tag/n8n%403.4.3) · [3.5.2](https://github.com/n8n-io/n8n/releases/tag/n8n%403.5.2)
- The redaction configuration change was introduced in 2.50.7. When upgrading to 2.50.7 or later (including 2.50.20) with `N8N_SECURITY_POLICY_MANAGED_BY_ENV=true` and existing redaction enforcement, explicitly set `N8N_DATA_REDACTION_ENFORCEMENT_SCOPE` to the intended scope. The default is `none`. Carrying the behavior to later releases is inferred from the version order; verify the effective policy in staging. [Redaction configuration change](https://github.com/n8n-io/n8n/pull/46064)
- For self-hosted upgrades from npm 2.x to 3.x, run the Migration Report on the 2.x instance and evaluate a fixed Docker image. Check workflow node versions, community nodes, and storage and execution settings before switching. [npm deprecation notice](https://github.com/n8n-io/n8n/pull/45887) · [Migration Report](https://docs.n8n.io/changelog/v30-migration-tool) · [3.0 breaking changes](https://docs.n8n.io/changelog/v30-breaking-changes)

#### MongoDB incompatibility in newer releases

**MongoDB Server 4.2 (inclusive) and earlier is not supported** by MongoDB driver 7.9.1; upgrade MongoDB to 4.4 or later before upgrading n8n (4.2 fails with `MongoServerSelectionError`). This affects the MongoDB, MongoDB Chat Memory, and MongoDB Atlas Vector Store nodes. It is listed in [`BREAKING-CHANGES.md`](https://github.com/n8n-io/n8n/blob/n8n%403.7.0/packages/cli/BREAKING-CHANGES.md), not in the release notes ([change](https://github.com/n8n-io/n8n/pull/45289)).

- Has the new driver: 1.x from 1.123.108 (confirmed by tag and compare; 1.123.107 has no tag and its npm and Docker artifacts predate the merge of the 1.x backport, so whether it has the driver cannot be confirmed), 2.x from 2.50.11, and 3.x from 3.7.0. The vendor text for these is unchanged through 1.123.112, 2.50.20, 3.7.6, and 3.8.2, so the current targets include it.
- Does not have it: 1.123.106, 2.50.0–2.50.10, 3.5.0–3.5.8, 3.6.0–3.6.8.
- Every fixed release for the 12/23 advisories (1.123.112, 2.50.19, 3.7.5, 3.8.1) includes the new driver, so there is no fixed release without it for those advisories. If MongoDB cannot be upgraded yet, 1.123.106, 2.50.9 and 2.50.10, 3.5.8, and 3.6.8 meet only the 12/10 thresholds (1.123.106 only three of them) and none of the 12/23 ones. Treat them as temporary, apply the vendor-listed mitigations, recheck current advisories before deployment, and upgrade MongoDB to 4.4 or later before moving affected workflows to any release that includes driver 7.9.1.

#### Behavior checks when moving to these targets

From release notes, PR summaries and the vendor's BREAKING-CHANGES file only; not tested.

- Built-in authentication header masking in Webhook 2.3, Form Trigger 2.8, and Wait 1.3 applies to those node versions only. The runtime upgrade does not change existing node versions; check whether each workflow uses the new masking behavior on outputs carrying built-in authentication headers ([2.50.11](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.11)).
- An OAuth2 token response with HTTP 200 and an `error` field is now treated as a failure ([2.50.12](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.12), [3.6.4](https://github.com/n8n-io/n8n/releases/tag/n8n%403.6.4)); credentials shown as connected may start failing.
- [2.50.16](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.16) aligns credential-based execution redaction with the workflow run permission check in personal projects ([#47947](https://github.com/n8n-io/n8n/pull/47947)); re-check who can see execution data.
- 2.50.15 includes Alpine and Debian runtime image build changes ([#47911](https://github.com/n8n-io/n8n/pull/47911)). If you build images `FROM` the official image, rebuild and test them against the exact target image and platform when changing the pinned upstream image.
- 1.123.112 adds a database migration (`TrackOAuthRefreshTokenRotation`) that the release notes and BREAKING-CHANGES do not mention. This review's judgment: back up the database before moving 1.x, because rolling back after a migration may not be possible.
- Node.js requirements differ by target (package `engines`): 1.123.112 `>=20.19 <= 24.x`, 2.50.20 `>=24`, 3.7.6 and 3.8.2 `>=26`. Check the runtime or base image before the upgrade.
- 3.7.6 and 3.8.2 remove previously granted project access when an SSO project-role claim is missing ([#48594](https://github.com/n8n-io/n8n/pull/48594), [#48595](https://github.com/n8n-io/n8n/pull/48595); release notes, not in BREAKING-CHANGES). This review's judgment: confirm your identity provider sends the claim consistently before moving.
- 3.8.x prerelease only: 3.8.0 stops reading `N8N_SCHEDULER_SYSTEM_TASKS_ENABLED` (System tasks), and 3.8.1 no longer writes `manifest.json` in Promote (Promotions preview). Read the vendor's BREAKING-CHANGES file for both.

### CI/CD gate

Require:

1. JSON/static lint.
2. Secret scan.
3. Dependency/container scan when applicable.
4. n8n REST import/schema validation.
5. Security regression tests for changed trust boundaries.
6. Artifact hash or commit SHA in release evidence.
7. Explicit approval before production activation.

### Rollback

Document:

- Previous known-good Git tag/commit.
- Previous exported workflow JSON and n8n workflow ID.
- Database/config migration reversibility.
- Credential compatibility and rotation impact.
- Owner and rollback command/procedure.

Do not claim production readiness when the change cannot be traced to a commit or rolled back.

## Observability minimum

Security review without runtime visibility is incomplete: an undetected silent failure is functionally equivalent to a missing control. Every production workflow must expose at least the following.

### Required runtime signals

| Signal | Where it lives | Why it matters |
| --- | --- | --- |
| Workflow execution success / error / canceled count | n8n Executions DB or `executions/list` API | Detect regression after a deploy |
| Error rate per workflow (5-minute window) | derived from the above | Alert when > 2x baseline |
| Latency p50 / p95 / p99 per workflow | n8n execution `startedAt` → `stoppedAt` | Detect upstream slow-downs |
| Webhook 4xx / 5xx response rate | reverse proxy / n8n metrics | Catch auth or signature failures |
| Credential usage frequency per credential ID | execution logs | Detect rotation lag or unauthorized lateral use |
| Queue depth (if running queue mode) | Redis `LLEN` on the n8n queue | Catch worker starvation |
| Disk usage on n8n + worker volumes | host monitoring | Pre-empt OOM and outage |
| Code node / HTTP node exception classes | n8n execution data `error.message` | Top-N for triage |

### Required alert routes

At minimum, three escalation channels with documented owners:

1. **High-volume soft signal** (latency, queue depth) → a chat channel; reviewed daily.
2. **Single-event hard signal** (auth failure spike, credential rotation lag, repeated 5xx) → on-call paging.
3. **Security incident** (signature failure, identifier-injection attempt, secret exfil pattern in logs) → security on-call; auto-create incident ticket.

### Dashboard targets

Pack-agnostic. Pick one and document the link in the workflow's sticky note:

- n8n Insights (Cloud and self-hosted Pro feature)
- Grafana + Prometheus, scraping the n8n metrics endpoint and Postgres execution data
- Datadog / New Relic / Honeycomb if already adopted

A dashboard does not exist until a link is in the sticky note. "Available via Grafana" is not enough.

### Honesty rule

Workflows whose risk profile demands monitoring but ship without it must publish that absence in `SECURITY-CAVEATS.md` exactly as auth/injection findings would. Lack of observability is itself a finding.

---

## Code2n8n integration

1. Run this skill after source inventory and before partition/design.
2. Carry findings into the SDD and partition decision.
3. Re-run affected checks after workflow generation.
4. Include the final security decision and release traceability in validation results.

## §10 — V&V two-layer gate (added v0.28.0 after the einvoice-n8n incident)

> 📜 **Why this exists**: in Pack v0.27.0 the first external-SDK case study (`examples/einvoice-n8n/`) shipped with claims of "validated" backed only by `scripts/security-scan.mjs` (regex pass on workflow JSON) and `scripts/live-roundtrip.mjs` (n8n import/export round-trip). An adversarial review by a second AI immediately found 5 blocking-severity runtime bugs (broken HTTP status check, orphan dead-letter nodes, wrong resume URL variable name, timezone off-by-one for daily/monthly schedulers, missing CSV binary conversion) plus a `package.json` with non-existent dependency versions. Root cause: equating Layer 1 (structural / import-time) with validation. This section enforces both layers from now on.

**Rule**: before any text in a commit, release note, README, or sticky note may say "validated" / "tested" / "verified", the case MUST pass both layers below. Layer 1 alone is necessary but **never sufficient**.

### Layer 1 — Structural / import-time (must pass, does not count as validation)

- `scripts/security-scan.mjs` — 0 errors on workflow JSON.
- `scripts/live-roundtrip.mjs` — every workflow JSON imports / GET / DELETE round-trips cleanly.
- Workflow JSON parses; manifest consistency holds.

### Layer 2 — Compile / runtime / cross-document (required for the "validated" claim)

- **Dependency reality**: `npm install` (or equivalent) succeeds without `--force`; `npm audit --omit=dev` reports 0 high+ CVEs.
- **Compile**: `tsc --noEmit` (or equivalent) exits 0.
- **Service starts**: `/healthz` returns 200; authn enforced on protected paths (`curl /protected/*` without bearer → 401).
- **Negative tests**: oversized body → 413; prototype-pollution payload to dynamic dispatch endpoints → 400; unknown enum → 400.
- **Workflow runtime contract** (each of these is a Pack v0.27.0 failure):
  - HTTP nodes branching on status MUST set `options.response.response.fullResponse = true`. Otherwise `$json.statusCode` is undefined and `|| 200` defaults true → silent failures with corrupted audit log.
  - Wait + resume uses `$execution.resumeUrl` (NOT `$resumeUrl` — that is a hallucination).
  - Every node a sticky note or README promises is actually graph-connected (open the canvas and trace each dead-letter / notification edge).
  - Webhook responseMode = `responseNode` with a fixed-schema `respondToWebhook` node (NOT `lastNode`, which leaks whatever the final node returned).
  - Schedule triggers MUST have `settings.timezone` set; Code-node date math MUST use `Intl.DateTimeFormat({ timeZone })` instead of UTC `toISOString().slice(0,10)`.
  - Email / file attachments preceded by `Convert to File` node when the source is a string.
- **Cross-document parity**: every README claim points at the file/line that implements it; sticky notes do not promise behavior the JSON omits.
- **At least one end-to-end smoke** per pattern (real svc + real workflow + real Sheet row).

### Required output

- **AI agents**: follow [`docs/code2n8n-vv-a2a.md`](../../../docs/code2n8n-vv-a2a.md) — the A2A directive with exact tool invocations, mandatory evidence schema, forbidden phrases, and skip behavior.
- **Human reviewers**: tick every box in [`docs/code2n8n-vv-checklist.md`](../../../docs/code2n8n-vv-checklist.md) **explicitly**. No aggregated "all good".
- Release notes / READMEs must distinguish ✅ what was tested · ❌ what was NOT tested · 🟡 what is known-partial (with target version).
- Forbidden phrases unless backed by Layer 2 evidence: "Tested", "X/X ok", "Validated", "Production-ready". Use the substitutes in the A2A directive / checklist.

### Worked example

[`examples/einvoice-n8n/SECURITY-REVIEW.md`](../../../examples/einvoice-n8n/SECURITY-REVIEW.md) is the retroactive application of this gate to the v0.27.0 case. **13 structured SEC-### findings (SEC-001 … SEC-013)** — SEC-011 / SEC-012 / SEC-013 are the exact failure modes this gate exists to catch (broken status check, orphan dead-letter, timezone trap). The gate would have blocked v0.27.0.

## Completion checklist

- [ ] Trust boundaries and sensitive data are documented.
- [ ] Auth, authorization, injection, webhook, secret, file, AI-agent, and audit controls were reviewed.
- [ ] Each guardrail rule ID in [`spec/security-guardrails.md`](../../../spec/security-guardrails.md) has a status in the "Recommendations" block of the Layer 3 note (adopted / user chose not to adopt / not applicable / cannot be checked automatically yet).
- [ ] Findings have evidence, severity, status, owner, and target version.
- [ ] Unresolved risks are disclosed in `SECURITY-CAVEATS.md`.
- [ ] Workflow sticky-note version and repository changelog were updated.
- [ ] The Layer 3 note's "Change log" section has a row for this change (recommendation; a missing one only draws `notes:missing-change-log`, see [`spec/sticky-note-three-layer.md`](../../../spec/sticky-note-three-layer.md) §4.4). The scanner's other reminder-only rules, `egress:external-domain` and `impact:high-impact-node`, are reported in the scan result for the approver ([`spec/security-guardrails.md`](../../../spec/security-guardrails.md) 2.13 to 2.15).
- [ ] Reviewed JSON maps to a Git commit SHA and n8n release tag.
- [ ] CI validation and rollback evidence exist.
- [ ] Deployment decision is PASS, CONDITIONAL, or BLOCKED.
- [ ] **§10 V&V two-layer gate**: Layer 1 + Layer 2 both pass per [`docs/code2n8n-vv-checklist.md`](../../../docs/code2n8n-vv-checklist.md). Every checklist box ticked explicitly, not aggregated.
