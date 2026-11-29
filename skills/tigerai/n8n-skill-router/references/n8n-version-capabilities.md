# n8n version capabilities

Source review dated 2026-11-29. The rolling channels were stable `2.49.8` and beta `2.50.3`. GitHub also published `3.4.1` as a prerelease. The entries below describe upstream release evidence. Confirm edition, feature flags, permissions, and availability on the target instance before depending on a capability.

## 2.48 series

- The migration report hides archived workflows by default. Explicitly include archived workflows when the migration scope includes them. [2.48.0 release notes](https://github.com/n8n-io/n8n/releases/tag/n8n%402.48.0)

## 2.49 stable series

- Agents gained the API channel and support for approval requests on that channel. When designing an Agent integration, check that the channel is enabled and that the client handles the approval path. [Agent API channel](https://github.com/n8n-io/n8n/pull/43758) · [Approval requests](https://github.com/n8n-io/n8n/pull/43056)
- Instance MCP added dependency and migration-report tools. Discover the tools exposed by the target and use them for dependency and migration analysis where available. Inspect the migration report scope before drawing conclusions about archived workflows. [Dependencies](https://github.com/n8n-io/n8n/pull/43161) · [Migration reports](https://github.com/n8n-io/n8n/pull/40817)
- Public API operation descriptions document required key scopes, and package import, promotion, and change previews have release-specific behavior. Use the target instance's OpenAPI document to choose scopes and check the import preview before applying a change. [2.49.0 release notes](https://github.com/n8n-io/n8n/releases/tag/n8n%402.49.0)

## 2.50 beta series

- Public API gained a workflow run endpoint that uses existing run data. Check its request contract and scopes on the target instance. Treat a replay as an execution that can repeat downstream writes, and account for deduplication before replaying. [Run endpoint](https://github.com/n8n-io/n8n/pull/44012)
- Durable polling and cursors became enabled by default. For workflows depending on poll continuity, check the specific trigger and test restart and duplicate-delivery behavior on the target version. [Durable polling](https://github.com/n8n-io/n8n/pull/44228)
- The workflow SDK checks engine v2 support, and Assistant validation uses the engine saved with the workflow. Check the saved engine when diagnosing validation differences. [SDK engine checks](https://github.com/n8n-io/n8n/pull/44660) · [Assistant validation](https://github.com/n8n-io/n8n/pull/44689)
- Assistant and MCP gained skill-source support. The 2.50.3 editor combines thinking and tool calls in one activity trace. Check target availability before relying on either interface. [Skill sources](https://github.com/n8n-io/n8n/pull/44707) · [2.50.3 release notes](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.3)

## 3.4 prerelease series

- The community node API advances to version 3. When assessing an upgrade, check the package API compatibility and the exported workflow's node `typeVersion` separately.
- Workflow reviews can be enforced per project. Check the target project policy before planning a publish or promotion.
- The 3.4.1 notes list a revert of the removal of Execute Sub-workflow's per-item mode. Use the exact target tag when checking the mode or other migration behavior.

[3.4.1 release notes](https://github.com/n8n-io/n8n/releases/tag/n8n%403.4.1)

## Maintain this reference

### Security patch and historical release checks

Use the advisory's affected and patched ranges for the actual version line, package ecosystem, and image tag. Record the advisory ID and distinguish the minimum patched version from the stable upgrade candidate. For example, the 2026-11-26 WebSocket and execution-data redaction advisories name 2.49.7, 2.50.2, and 3.4.1. Only the WebSocket advisory additionally lists 1.123.102. The expression sandbox advisory separately lists pointer-compression image fixes. [WebSocket advisory](https://github.com/n8n-io/n8n/security/advisories/GHSA-p3cc-p7wp-f2x7) · [Redaction advisory](https://github.com/n8n-io/n8n/security/advisories/GHSA-rqx8-m8xf-23ff) · [Expression sandbox advisory](https://github.com/n8n-io/n8n/security/advisories/GHSA-w6f8-8qh4-h3j4)

For an empty or link-only release, use the upstream comparison for change themes. Record a derived base, a diverged comparison, or capped commit subjects explicitly. Corroborate patch attribution with an official advisory or explicit release note before recommending a fixed version.

On a version-learning pass, update the [release index](n8n-release-index.md) from all pages of the upstream Releases API. Read the notes for added and changed releases. Record actionable feature, migration, and behavior changes here with the first observed version, channel, upstream evidence, and the design decision they affect. When tag notes share changes across version lines, use the target line's own release as evidence. Escalate compatibility from upstream-documented to instance-confirmed only after checking the actual target.
