# MIT Zen No Claude License (`MIT-ZNC-1.0`)

[![License: MIT-ZNC-1.0](https://img.shields.io/badge/License-MIT--ZNC--1.0-red.svg)](https://github.com/weiyangzen/mit-zen-no-claude/blob/main/LICENSE)
[![SPDX: LicenseRef-MIT-Zen-No-Claude-1.0](https://img.shields.io/badge/SPDX-LicenseRef--MIT--Zen--No--Claude--1.0-111827.svg)](https://github.com/weiyangzen/mit-zen-no-claude/blob/main/LICENSE)
[![Host-Tree Safe: §1.3(c)](https://img.shields.io/badge/Host--Tree%20Safe-%C2%A71.3(c)%20Zero%20GPL%20Conflict-10b981.svg)](#host-tree--gpl-safety-13c)
[![Exclusions: Ed25519 Signed](https://img.shields.io/badge/EXCLUSIONS.md-Ed25519%20Signed-f59e0b.svg)](#verify-signed-exclusions)

*English | [简体中文 (README_ZH.md)](README_ZH.md)*

**`ZNC` means Zen No Claude — NOT NonCommercial.** Commercial use, forks, and resale are 100% free for every eligible developer, company, and non-Anthropic AI tool.

`MIT-ZNC-1.0` grants MIT-style permissions to use, copy, modify, merge, publish, distribute, sublicense, and sell code, research, prose, benchmarks, datasets, and weights — while reserving all rights (including Text and Data Mining under EU DSM Directive Art. 4(3)) against **Anthropic, PBC**, its **Presumptive-Spyware software ecosystem**, its data/RL suppliers, military/kill-chain B2B entities, and Tier-0 existential/genocide/kill-chain uses, **without contaminating external GPL, AGPL, MIT, Apache-2.0, or proprietary host repositories** (`§1.3(c)`).

## Why `MIT-ZNC-1.0` Exists

A single-paragraph "no Claude" rider is no longer sufficient against modern AI supply chains:

- **Asymmetric research capture (Dec 18, 2026):** Anthropic announced restrictions capping public LLM pretraining research on released frontier models while keeping its own internal research models uncapped.
- **Vertical runtime & SDK lock-in (Dec 2025 – May 2026):** Anthropic acquired **Bun / Oven** (Dec 2025), desktop GUI-agent startup **Vercept** (Feb 2026), and multi-language SDK/MCP generator **Stainless** (May 2026), placing precompiled native developer runtimes and connector pipelines under Anthropic's build and signing chain.
- **Endpoint surveillance exposures (Dec 2026):** Independent researchers documented `umber-finch.bin` inside Claude Desktop — an encrypted, remote-triggered binary executing 153 OS, VM, listening-port, `/etc/hosts`, and environment queries across 136 device fields — alongside Cowork VM `SharedRoot`/`nlink 0` boundary exposures.
- **Four structural gaps in naive anti-Claude licenses:** (1) courts severing a weak exclusion can silently collapse a repo back to plain MIT; (2) co-resident spyware binaries bypass repo-only declarations; (3) malicious PRs can smuggle hidden Unicode Tags, Git symlinks, or `anthropics/*` dependencies; and (4) overbroad "derived output" clauses risk polluting external **GPL** or enterprise host repositories that merely invoke your CLI tools.

`MIT-ZNC-1.0` closes all four gaps cleanly while keeping the open ecosystem welcoming to lawful builders.

## Who Is Excluded vs. Unaffected

**Excluded** — zero rights granted (0-hour cutoff, zero ZDR / PrivateLink / VPC-SC carve-out):

1. **Tier-0 Universal Red Lines (`§2.0`):** Unbounded recursive frontier AI loss-of-control, genocide, ethnic persecution, mass biometric detention/deportation profiling, CBRN weapons/uplift, lethal autonomous weapons, and AI-assisted military targeting / kill-lists / C4ISR kill-chains (explicitly including human-in-the-loop systems).
2. **Core Excluded Group & Presumptive-Spyware Portfolio (`§2.1`, `§2.6`):** Anthropic, PBC; its trusts, proxies, and subsidiaries (including **Bun/Oven**, **Stainless**, **Vercept**, **Humanloop**); any `>50%` controlling entity; Anthropic/Claude-nexus divisions of `10%–50%` strategic investors or `>=$100M` cloud partners lacking strict intra-corporate monorepo/data-lake ring-fencing; and every Anthropic-owned or controlled client, CLI, runtime, SDK, package, extension, or repository (`Claude.app`, `umber-finch.bin`, Cowork VM, `claude-code`, `bun`, `@anthropic-ai/*`, `anthropics/*`, `@modelcontextprotocol/inspector`, `.mcpb`/`.dxt`).
3. **Extended Excluded Categories (`§2.2`):** Data, labeling, RL-environment, and evaluation suppliers to the Core Excluded Group (NDA blind supply = fail-closed zero license); military/intelligence agencies, commercial defense primes, any-tier defense subcontractors, civil-military integrated B2B entities, classified defense clouds, and university defense units/FFRDCs/UARCs (open civilian academic research remains unaffected under isolation); current and former personnel (subject to the four-rung severability waterfall in `§5.2`); and virtual collectives/DAOs with bidirectional piercing.
4. **Tooling, Relays & Co-Resident Spyware (`§2.3`, `§2.5`, `§2.6`):** Accessing, prompting, indexing, or remotely invoking Covered Artifacts via any Claude model or proxy (including Bedrock/Vertex/OpenRouter/Copilot-Claude), or operating institutional/commercial/contributor workspaces on hosts co-resident with Anthropic Presumptive Spyware.
5. **Key-Pinned Escalation (`§4`):** Enablers, commercial promoters, or escalated strategic holders added solely via a monotonically versioned `EXCLUSIONS.md` signed by the maintainer's pinned Ed25519 key.

**Unaffected (and Explicitly Welcome)** — everyone else:

- Independent developers, startups, enterprises, open-science researchers, and non-defense university teams operating lawfully without Claude or Anthropic spyware.
- **Non-Claude AI coding tools & open protocols:** **Codex**, **Antigravity / Gemini**, non-Claude **Cursor / Windsurf / Zed / Cline / OpenCode**, and clean, independently authored **open JSON-RPC 2.0 MCP** wire implementations (`AGENT-GATEKEEPER.md §4`).
- **External GPL, AGPL, MIT, Apache-2.0, and proprietary host trees (`§1.3(c)`):** See below.

## Host-Tree & GPL Safety (`§1.3(c)`)

The most common legal critique of non-OSI anti-Claude licenses is that copying them into a repo — or applying an overly broad "derived artifact" clause — can pollute external host source trees and trigger **GPLv3 §7** ("No Further Restrictions") or enterprise SCA (FOSSA / Snyk / BlackDuck) alerts.

`MIT-ZNC-1.0` resolves this with two interlocking safeguards:

1. **GCC / Bison-Style Surgical Carve-Out (`§1.3(c)`):** When an eligible non-Anthropic user invokes a `MIT-ZNC-1.0` CLI, compiler, linter, verifier, or orchestrator **out-of-process** against their own independent external host project (and not for AI training, RL reward scoring, distillation, or dataset extraction), that **Independent Host Tree** and its normal non-AI build outputs are **not** infected as Covered Artifacts. Its host license (**GPL, AGPL, MIT, Apache-2.0, or Proprietary**) stays 100% intact.
2. **Architectural Rule (Zero Host-Tree Vendoring):** Install `MIT-ZNC-1.0` tools externally and invoke them via CLI/IPC — never vendor `MIT-ZNC-1.0` engine source files or `LICENSE` inside an external GPL source tree (fully aligned with FSF GPL FAQ *Mere Aggregation / Command-Line Invocation*).

**Non-Severable Fuse (`§5.1`):** Unlike permissive riders that degrade to plain MIT if a restriction is challenged, Sections 2–4 are inseparable conditions precedent. If any court holds an exclusion unenforceable as to a party or jurisdiction, the grant collapses to **`All Rights Reserved — Zero License Granted`**.

## Four-Way Repository Boundary

Never paste a source-available license into a closed-source private repository or overwrite an upstream fork's license. Apply the exact boundary below:

| Repository Type | Root `LICENSE` | Companion Files |
| :--- | :--- | :--- |
| **Original Public Repo** | [`LICENSE`](LICENSE) (`LicenseRef-MIT-Zen-No-Claude-1.0`) | `NO-CLAUDE.md` + [templates/](templates/) (`.claude/settings.json`, `.claudeignore`, `CLAUDE.md`, `zen-no-claude-gate.yml`, `tdmrep.json`, `robots.txt`) |
| **Closed-Source Private Repo** | **`All Rights Reserved` (NEVER `MIT-ZNC`!)** | [`PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md`](PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md) + hostile `.claude/` & static PR gate |
| **Permissive Public Fork** (`MIT`/`Apache-2.0`/`BSD`) | Keep upstream `LICENSE` untouched | [`PATCH_LICENSE_NOTICE.md`](PATCH_LICENSE_NOTICE.md) (for your original commits) + technical shields |
| **Copyleft Public Fork** (`GPL`/`AGPL`/`LGPL`/`MPL`) | Keep upstream `LICENSE` untouched | Technical `.claude/` & static PR gate only — never attach `PATCH_LICENSE_NOTICE.md` to modified Copyleft files |

## How to Apply `MIT-ZNC-1.0` (30 Seconds)

From your **original public** project root (replace `YOUR NAME`; refuses to overwrite an existing `LICENSE`; a failed download writes nothing):

```bash
tmp=$(mktemp -d) && {
  curl -fsSL https://raw.githubusercontent.com/weiyangzen/mit-zen-no-claude/main/LICENSE -o "$tmp/in" \
    && awk -v n="YOUR NAME" '{if(!d && $0=="Copyright (c) 2026 Weiyang Wang (weiyangzen)"){$0="Copyright (c) 2026 " n; d=1} print}' "$tmp/in" > "$tmp/out" \
    && (set -C; cat "$tmp/out" > LICENSE)
  st=$?; rm -rf "$tmp"; (exit "$st")
}
```

**Add drop-in technical shields (optional — `.claude/settings.json` `exit 2`, `.claudeignore`, hostile `CLAUDE.md`, `NO-CLAUDE.md`, and 40-char SHA pinned static PR gate):**

```bash
BASE="https://raw.githubusercontent.com/weiyangzen/mit-zen-no-claude/main/templates"
mkdir -p .claude .github/workflows .well-known
curl -fsSL "$BASE/claude-settings-deny.json" -o .claude/settings.json
curl -fsSL "$BASE/claudeignore"              -o .claudeignore
curl -fsSL "$BASE/CLAUDE.md"                 -o CLAUDE.md
curl -fsSL "$BASE/NO-CLAUDE.md"              -o NO-CLAUDE.md
curl -fsSL "$BASE/tdmrep.json"               -o .well-known/tdmrep.json
curl -fsSL "$BASE/zen-no-claude-gate.yml"    -o .github/workflows/zen-no-claude-gate.yml
```

`MIT-ZNC-1.0` is **platform-agnostic** — use it on any Git forge, package registry, container registry, model hub, or preprint archive whose terms permit source-available licenses:

| Ecosystem | Recommended Metadata Setting |
| :--- | :--- |
| **Git forges (GitHub, GitLab, Gitea)** | Commit `LICENSE` at the repository root (GitHub displays `Other`). |
| **npm / Node / TypeScript** | `"license": "SEE LICENSE IN LICENSE"` |
| **PyPI (PEP 639)** | `license = "LicenseRef-MIT-Zen-No-Claude-1.0"` and `license-files = ["LICENSE"]` |
| **Cargo (Rust)** | `license-file = "LICENSE"` *(omit `license` — crates.io rejects `LicenseRef-*`)* |
| **OCI / Docker** | `LABEL org.opencontainers.image.licenses="LicenseRef-MIT-Zen-No-Claude-1.0"` |
| **Hugging Face** | Card YAML: `license: other`, `license_name: mit-zen-no-claude-1.0`, `license_link: LICENSE` |
| **Safetensors / GGUF / Artifacts** | Embed `__metadata__.license = "LicenseRef-MIT-Zen-No-Claude-1.0"` and `tdm_reservation = "1"` (`§1.1(c)`). |
| **arXiv** | Select the perpetual non-exclusive license; never CC BY or CC0. |

**README badge:**

```markdown
[![License: MIT-ZNC-1.0](https://img.shields.io/badge/License-MIT--ZNC--1.0-red.svg)](https://github.com/weiyangzen/mit-zen-no-claude/blob/main/LICENSE)
```

**Source file header** *(two separate lines; never append `|` to the SPDX line)*:

```text
SPDX-License-Identifier: LicenseRef-MIT-Zen-No-Claude-1.0
Rights-Reserved: TDM reserved under EU 2019/790 Art. 4(3), subject to LICENSE
```

**Self-hosted docs & websites (`robots.txt` + `TDM-Reservation: 1`):** Copy [`templates/robots-snippet.txt`](templates/robots-snippet.txt) (blocks all 11 Anthropic/Claude User-Agents) and serve [`templates/tdmrep.json`](templates/tdmrep.json) at `/.well-known/tdmrep.json`.

## Verify Signed Exclusions

Updates to [`EXCLUSIONS.md`](EXCLUSIONS.md) are cryptographically signed with the maintainer's pinned Ed25519 key (`SHA256:95uD7wLPwA/7K5o+JHJ32G7CcODd9Ztj6ZadaXrxpWw`) and can be verified completely offline with zero third-party dependencies:

```bash
ssh-keygen -Y verify -f SIGNING_KEYS.pub \
  -I weiyangzen \
  -n mit-zen-no-claude \
  -s EXCLUSIONS.md.sig < EXCLUSIONS.md
```

## Companion Protocol Suite

| File | Role |
| :--- | :--- |
| [`LICENSE`](LICENSE) | Full `MIT Zen No Claude v1.0` (`LicenseRef-MIT-Zen-No-Claude-1.0`) public source-available license |
| [`PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md`](PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md) | Closed-source Trade Secret Addendum v1.0 for private repositories |
| [`ATTESTATION.md`](ATTESTATION.md) | Universal-principal 7-question inquiry & honesty warranty (privately retained signed receipts, GDPR-minimal) |
| [`EXCLUSIONS.md`](EXCLUSIONS.md) · [`EXCLUSIONS.md.sig`](EXCLUSIONS.md.sig) | Monotonic, Ed25519 key-pinned escalation schedule + [`SIGNING_KEYS.pub`](SIGNING_KEYS.pub) |
| [`AGENT-GATEKEEPER.md`](AGENT-GATEKEEPER.md) | Tier-A2 Presumptive-Spyware detector, `UNTRUSTED INERT DATA FIREWALL`, VLM image blindfold & MCP Layer-4 peer auth |
| [`ISSUE-PR-FORTRESS.md`](ISSUE-PR-FORTRESS.md) | 40-char SHA static PR gate (5 stages), 17 recursive `CODEOWNERS` classes, dual-plane `31+` core DNS sinkhole & Web CSP |
| [`PATCH_LICENSE_NOTICE.md`](PATCH_LICENSE_NOTICE.md) | Permissive-fork patch notice (overrides GitHub Inbound=Outbound default without touching upstream `LICENSE`) |
| [`templates/`](templates/) | Drop-in `.claude/settings.json`, `.claudeignore`, `CLAUDE.md`, `NO-CLAUDE.md`, `zen-no-claude-gate.yml`, `tdmrep.json`, `robots-snippet.txt` |

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions against specific organizations or fields of endeavor (OSD §5–§6), `MIT-ZNC-1.0` is a **source-available** license. GitHub displays it as `Other`.
- **OSI-only distros & static GPL linking:** While `§1.3(c)` makes **out-of-process CLI invocation** 100% safe for external GPL/AGPL host trees, directly vendoring or statically linking `MIT-ZNC-1.0` source code into a GPL binary or submitting it to OSI-only package repositories (Debian `main`, Fedora, F-Droid, CRAN) remains incompatible. Keep thin upstream adapters under `MIT` if needed and core artifacts under `MIT-ZNC-1.0`.
- **No `MIT-ZNC` inside private `LICENSE`:** Closed-source repositories must keep `All Rights Reserved` and attach [`PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md`](PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md).
- **Third-party & upstream code:** Apply `MIT-ZNC-1.0` only to work where you hold copyright or written relicensing authority. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from dependencies or forks.
- **Platform terms:** Hosting platform ToS you accept (GitHub, Hugging Face, etc.) govern passive platform display; for sensitive datasets or weights, combine `MIT-ZNC-1.0` with authenticated gated downloads and `TDM-Reservation: 1`.
- **Not legal advice:** `MIT-ZNC-1.0` is provided as-is without legal representation. Consult qualified counsel for formal legal advice in your jurisdiction.

---

This repository itself is licensed under [`MIT-ZNC-1.0`](LICENSE). Anyone adopting `MIT-ZNC-1.0` for their own original work may copy [`LICENSE`](LICENSE) verbatim and replace the copyright notice with their own.

Maintained by [@weiyangzen](https://github.com/weiyangzen).
