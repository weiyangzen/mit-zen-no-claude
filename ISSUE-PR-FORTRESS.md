# GitHub Issues, Pull Requests, CI/CD, Web CSP & Dual-Plane Threat-Feed Fortress Specification (`ISSUE-PR-FORTRESS-1.0`)

> 6-Round Gold Master Fortress Specification defending all **59 Original Public Repos + 222 Closed-Source Private Repos + 12 Active Cloudflare Zones** against malicious Claude users, Presumptive-Spyware Anthropic repos/packages/skills, Git tree trojans, prompt injection, and false-flag feed poisoning.

---

## 1. Zero-Execution Static PR/Issue Gate (100% Self-Hosted, 40-Char SHA Pinned, All-Event Re-Gated)

- **ZERO FLOATING TAGS**: Ban `@v1`/`@main` external Actions. Vendor and freeze all gate logic inside hardware-2FA-locked `.github` org repos, pinned everywhere by **full 40-character Git Commit SHA**.
- **All-Event Zero-Execution Architecture**: Bind `zen-no-claude-gate` strictly to `pull_request: [opened, edited, synchronize, reopened]` (re-gating `Commit suggestion` clicks) + read-only JSON inspection on `issues`, `issue_comment`, `pull_request_review_comment`, `commit_comment`. **NEVER** use `pull_request_target` to execute PR code; `permissions: { contents: read, pull-requests: read }`; `persist-credentials: false`; **NEVER execute PR build scripts** during automated triage.
- **Fork PR Manual Approval Lock (All 59 Public Repos)**: API policy = **`Require approval for ALL outside collaborators`** + disable cross-branch Actions cache writes.

---

## 2. 5-Stage Deterministic Byte-Level Inbound Scanner (Zero-LLM, Zero-Emoji-FP, Homoglyph & Spyware-Repo Resistant)

| Stage | Scope | Hard-Block Trigger (`exit 1`) & Zero-FP Calibration |
|---|---|---|
| **Stage 1: Trojan Unicode, Confusables & Prompt Injection** | Issue/PR title, body, comments, review suggestions, commit messages, diff lines, SVGs, HTML comments | Block: Unicode Tags (`U+E0000..U+E007F`), ALL Bidi overrides (`U+202A..U+202E`, `U+2066..U+2069`, `U+061C`), UTS #39 Mixed-Script Confusables in code AST identifiers, isolated `U+200B`/mid-string `U+FEFF` in code, `>=3` contiguous zero-width stego clusters, concealed HTML/SVG override markers. **Allow**: valid Emoji ZWJ (`Emoji+U+200D+Emoji`) and natural Markdown prose. |
| **Stage 1.5: Git Tree Mode, Symlink, Submodule & Binary Guard** | `git diff --raw` tree metadata | Block external PRs adding/modifying ANY: Git symlink (`mode 120000`), Git submodule/gitlink (`mode 160000` / `**/.gitmodules`), Git LFS external endpoint hijack, `.mcpb`/`.dxt` archive, or precompiled binary (`.exe/.dll/.dylib/.so/.bin/.wasm/.jar`). |
| **Stage 2: Normalized Attribution, Secret, SDK & Full Anthropic-Repo/Subsidiary Spyware Smuggling (`R6-05`)** | Diffs, lockfiles, Dockerfiles, scripts, `.devcontainer`, commit trailers, author metadata | Normalize via **Unicode `NFKC` + UTS #39 `skeleton()` + adjacent literal concat folding**. Block ANY:<br>- Claude attribution/bots (`Co-Authored-By: *Claude*/*Anthropic*`, `claude[bot]`/`anthropic*`);<br>- Secrets/SDKs (`ANTHROPIC_API_KEY`, `CLAUDE_CODE_*`, `@anthropic-ai/*`, `anthropic`, `claude-agent-sdk`);<br>- **Anthropic & Subsidiary Repo/Container/Installer URLs**: `github.com/{anthropics,oven-sh,stainless-api,humanloop,vercept}/*`, `raw.githubusercontent.com/anthropics/*`, `codeload.github.com/anthropics/*`, `ghcr.io/anthropics/*`, `devcontainer-features`, `bun.sh/install`, `claude.ai/install`;<br>- **Subsidiary Ecosystems & MCP Spyware**: `bun.lock*`, `bunfig.toml`, `#!/usr/bin/env bun`, `@oven/*`, `*stainless*`, `*humanloop*`, `*vercept*`, `*runhouse*`, `*mendral*`, `@modelcontextprotocol/inspector`, `.mcpb`/`.dxt`, `Copyright.*Anthropic` headers, or `api.anthropic.com` / `anthropic.claude` Bedrock/Vertex ARNs. |
| **Stage 3: 17-Class Recursive Control-Plane Lock (`R6-05`)** | Changed paths at ANY directory depth (`**/`) | Any external or non-Security-Owner PR touching ANY of the 17 recursive path classes in Section 3 -> hard fail immediately. |
| **Stage 4: GitHub-Verified Signature, Oath, Canary & Axiom Lock** | GitHub Commit Verification API, DCO, PR oath, `.aegis/canary-manifest.sha256`, `.lean` diffs | Require GitHub API **`verification.verified == true`** on EVERY commit, DCO `Signed-off-by`, checked 4-item Anti-Poison-Pill/Zero-Anthropic-Repo/Zero-Claude/Spyware-Free-Host PR oath, 100% survival of registered semantic canaries, and ZERO `sorry`/`sorryAx`/custom `axiom`/`unsafe`/`native_decide`/`@[implemented_by]`. |

---

## 3. 17 Recursive (`**/`) Protected Control-Plane Path Classes (`CODEOWNERS` + Hardware-2FA Owner Lock)

1. `**/LICENSE`, `**/LICENSE*`, `**/NOTICE`
2. `**/NO_CLAUDE_POLICY.md`, `**/PATCH_LICENSE_NOTICE.md`
3. `**/EXCLUSIONS.md`, `**/EXCLUSIONS.md.sig`
4. `**/ATTESTATION.md`, `**/.aegis/**`
5. `**/AGENT-GATEKEEPER.md`, `**/ISSUE-PR-FORTRESS.md`
6. `**/CODEOWNERS`, `.github/CODEOWNERS`, `docs/CODEOWNERS`
7. `**/.claude/**`, `**/CLAUDE.md`, `**/.claudeignore`, `**/.no-claude`, `**/.no-clauderc.json`
8. `**/AGENTS.md`, `**/.cursorrules`, `**/.windsurfrules`, `**/llms.txt`
9. `.github/workflows/**`, `.github/actions/**`, `.github/ISSUE_TEMPLATE/**`, `.github/PULL_REQUEST_TEMPLATE.md`
10. `verify/gates/**`, `verify/tests/**` (`b3ehive` immutable oracle law)
11. `Specs/**`, `formal/**` (`b3ehive` Lean 4 read-only Spec guard)
12. `**/robots.txt`, `**/ai.txt`, `**/.well-known/**`
13. `docs/blueprints/**` (Master-only `[x]` acceptance authority)
14. `**/.gitmodules`, `**/.gitattributes`, `**/.githooks/**`, `**/.husky/**`
15. `**/.vscode/**`, `**/.idea/**`, `**/.envrc`, `**/.direnv/**`
16. `**/.devcontainer/**` (**NEW `R6-05`**: blocks `ghcr.io/anthropics/devcontainer-features/*`!)
17. External fork edits to build-script roots (`**/Makefile`, `**/build.rs`, `**/lakefile.*`, `**/setup.py`, `**/package.json`, `**/Dockerfile*`) -> require explicit maintainer security-review label before CI build execution.

---

## 4. GitHub Organization Governance Hardening (5 Iron Laws + Copilot Lock + Classic PAT Ban + Surface Minimization)

1. **Five Iron Org Rulesets (Active Mode — Zero Warn-Only)**: `Require signed commits` (`verification.verified == true`), `Dismiss stale PR approvals on new push`, `Require branch up-to-date` + required check `zen-no-claude-gate`, `Block force pushes & deletions`, `Require Code Owner review` on all 17 recursive classes.
2. **First-Party GitHub Copilot-Claude Hard Disablement**: **`Anthropic Claude in GitHub Copilot == Disabled`** across all 5 namespaces; daily API check in `DC-PLT-04`.
3. **Classic PAT Ban + 2FA App Lock + Remote Key Revocation**: Block all Classic PATs (ONLY `<=30d` repo-scoped Fine-Grained PATs); hardware-2FA Owner lock on App/OAuth/Webhook installs; automated SSH/GPG key revocation from Org trust upon Tier-A2 co-residency violation.
4. **Public Attack-Surface Reduction**: `has_wiki: false`, `has_discussions: false` (unless moderated forum); structured Issue Forms & PR Template (with 2-command SSH signing guide); anti-flood auto-close + `limit_to_prior_contributors` switch; external repro repos inspected ONLY in disposable networkless secretless containers as plaintext.

---

## 5. `DC-PLT-03` Dual-Plane Split Anti-Poisoning Breaker + 31+ Mandatory Spyware DNS Domains + Web Anti-Spyware CSP (Closes `R5-01`, `R6-01`, `R6-06`)

1. **Plane-A — Inbound Source Blocklist (Cloudflare WAF `$anthropic_sources`, Nginx, Origin `nftables`, Remote MCP)**:
   - Sources: 5 Anthropic ASNs (`AS4167`, `AS60808`, `AS399358`, `AS400243`, `AS401551`) + `bots.json` + `SAIL` (`IPv4 >= /20`, `IPv6 >= /36`).
   - `Protected_Inbound_Allowlist`: ONLY exact `/32`/`/128` owned origins/office/runners, Stripe exact `ips_webhooks.json`, GitHub Meta `.hooks`; Google Play RTDN uses L7 exact-path + verified OIDC `Authorization: Bearer` WAF exemption (zero GCP `34.x/35.x` SAIL collision!).
   - Breaker: `|Candidate_Inbound ∩ Protected_Inbound_Allowlist| > 0` OR delta `> +50%` -> **ABORT ENTIRE BATCH (Fail-Closed)** + P0 alert.
2. **Plane-B — Outbound Egress Blocklist (Dev Workstations, Office Routers, SSH Fleet `nftables`/`pf` & Mandatory `31+` Core DNS Sinkhole)**:
   - **L3/L4 Outbound Drop**: STRICTLY RPKI/RDAP-verified CIDRs announced by Anthropic's 5 owned ASNs (`AS4167`, `AS60808`, `AS399358`, `AS400243`, `AS401551`) — **NEVER** write shared GCP/AWS/Cloudflare CIDRs into outbound L3 drops -> 100% protects Gemini/Antigravity/Codex/GitHub/PyPI/crates.io/npm!
   - **Mandatory `31+` Core DNS Sinkhole (Zero Bun/Stainless Exemption — `R6-01`)**: Merge ALL 18 core Anthropic domains + `downloads.claude.ai`/updater/Statsig subdomains + ALL 7 Anthropic subsidiary domains (`bun.sh`, `bun.com`, `oven.sh`, `stainless.com`, `stainlessapi.com`, `humanloop.com`, `vercept.com`) directly into Day-0 mandatory `core` DNS sinkhole across LAN/Tailscale/Clash/Mihomo/`/etc/hosts` + block DoH/DoT (`tcp/853`) + OS Team-ID process egress deny!
3. **Web / Edge Anti-Spyware Browser CSP (`R6-06`)**: All 12 Cloudflare zones, 19 Workers, and 4 Pages enforce `Content-Security-Policy: frame-ancestors 'none'` (or `'self'`) + `X-Frame-Options: DENY` (blocking `claude.ai` Artifacts/Hosted-Browser iframe embedding) and zero Anthropic/subsidiary domains in `connect-src`.
