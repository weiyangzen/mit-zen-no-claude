# Multi-Origin Key-Pinned Escalation & Exclusion Schedule (`EXCLUSIONS.md`)

- **Schema**: `mit-zen-no-claude-exclusions/v1.0`
- **Exclusions Epoch**: `1` (Monotonically increasing integer; offline builds never rot)
- **Effective Date (UTC)**: `2026-12-29T00:00:00Z`
- **Root of Trust (Maintainer Pinned Public Keys — Sealed Prior to Rollout)**:
  - `primary_ed25519_ssh_fingerprint`: `SHA256:95uD7wLPwA/7K5o+JHJ32G7CcODd9Ztj6ZadaXrxpWw`
  - `backup_ed25519_ssh_fingerprint`: `SHA256:Bn6zD2SbwqTMiU9NJhEk715B0QwCFR9S9bJ5rBSWnGg`
- **Anti-Takedown Multi-Origin Mirrors (Any Validly Signed Copy Is Authoritative)**:
  1. Primary Git Repository (`EXCLUSIONS.md` + `EXCLUSIONS.md.sig`)
  2. Secondary Mirror Repository / Signed Release Tag
  3. Maintainer Signed HTTPS & DNS-TXT Feed (`_znc-exclusions.weiyang.me`)
- **Cutoff Rules**:
  - **Tier-0 / Tier-1 (Existential/Genocide/Kill-Chain incl. Human-in-the-Loop, Core, >50% Control, 10%–50%/$100M Cloud Anthropic-Nexus or Ring-Fence Collapse, Data Vendors, Commercial Military B2B & University Defense Units, Personnel, Claude Tooling/MCP Coupling, Total Presumptive-Spyware Co-Residency)**: **0-Hour Immediate Cutoff** across all historic, current, and future commits.
  - **Tier-2 (Newly Escalated Enablers, Promoters/Evangelists, >=10% Strategic Investors under §4.1(c), Virtual Collectives, Individuals)**: **0-Hour Cutoff** on new versions + **7-Calendar-Day Orderly Passive Decommissioning Window ONLY** on historic copies (**ZERO** blitz extraction).

## Signed Escalation Entries
| Entry ID | Epoch | Effective UTC | Tier | Target (Entity / Virtual Org / Individual) | Pierced Principals / Handles | Objective Evidence Anchor |
|---|---|---|---|---|---|---|
| `ESC-000` | `1` | `2026-12-29` | `Tier-2` | *(Populated exclusively via pinned-key signed commits)* | — | — |
