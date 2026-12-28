# n8n Technical Weekly (unofficial)

> 🌐 **English** | [繁體中文](README.md)

A weekly digest of what was read in the official n8n template library, the official release notes and the official security advisories, written for teams that self-host n8n and want a reference before upgrading. It is an unofficial write-up, **not published or endorsed by n8n**. The official sources prevail: [official templates](https://n8n.io/workflows/) · [official releases](https://github.com/n8n-io/n8n/releases) · [official security advisories](https://github.com/n8n-io/n8n/security/advisories).

**The reports themselves are written in Traditional Chinese.** This page is an English index only.

## Before you read

- Everything is **static reading**; **0 tests were run** on a target n8n instance. "Suggested evaluation targets" in the reports are the author's judgment, not official advice.
- Each issue reflects the data at the end of its period. New releases and advisories appear afterwards: use the latest issue for current patch thresholds, pin exact versions and image digests, and do not follow moving tags such as `latest` or `stable`.
- Text from templates, advisories and release notes is treated as data to read, never as instructions to run.
- The reports in this folder are written by TigerAI and fall under the repository's MIT license (see the root [`LICENSE`](../../LICENSE)). Template IDs, titles and summary descriptions quoted from n8n.io public templates, for commentary and teaching purposes, are not covered by that license; see [`THIRD_PARTY_NOTICES.md` section 5](../../THIRD_PARTY_NOTICES.md#5-n8nio-public-templates--statistics-only-not-redistributed).

## Issues

| Issue | Period (Taipei time) | Highlights | Report | Web page | Card |
| --- | --- | --- | --- | --- | --- |
| 2026-12-27 | 12/21–12/27 | 7 new advisories on 12/23 (5 high, 2 medium); official fixed versions 1.123.112, 2.50.19, 3.7.5, 3.8.1; no same-line fix for 3.4–3.6 and 2.49; 18 templates reviewed | [report](2026-12-27/weekly.md) | [HTML](2026-12-27/index.html) | [card](2026-12-27/card.png) |
| 2026-12-20 | 12/14–12/20 | MongoDB Server 4.2 and older are unsupported, check before upgrading; CVE IDs added to existing advisories; 25 versioned releases; 108 templates created in the period reviewed | [report](2026-12-20/weekly.md) | [HTML](2026-12-20/index.html) | [card](2026-12-20/card.png) |
| 2026-12-13 | 12/07–12/13 | The eight advisories of 12/10 (2 high, 6 medium) and per-line thresholds; 170 templates created in the period reviewed; includes a correction on the MongoDB starting version | [report](2026-12-13/weekly.md) | [HTML](2026-12-13/index.html) | [card](2026-12-13/card.png) |
| 2026-12-06 | 11/30–12/06 | What to check before upgrading a self-hosted instance: install method, version line, data redaction setting; 67 templates listed; includes an update note | [report](2026-12-06/weekly.md) | [HTML](2026-12-06/index.html) | [card](2026-12-06/card.png) |

- The "Web page" is a self-contained HTML file: download it and open it in a browser. GitHub shows its source when opened in the repository view.
- From 2026-12-13 on, phone-width thumbnails `card-390.png` and `card-430.png` are also kept in each issue folder.
- Corrections and notes: the original draft of the 2026-12-13 issue, and the 12/20 11:15 draft of the 2026-12-20 issue, said the MongoDB driver 7.9.1 starts at 1.123.107. That is wrong: the confirmed starting point on 1.x is **1.123.108**. See the correction at the top of the 2026-12-13 issue, the "定稿說明" section of the 2026-12-20 issue and the "更正" section of the 2026-12-27 issue. The 2026-12-06 issue starts with an update note.
