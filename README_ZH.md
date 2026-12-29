# MIT Zen No Claude 许可证（`MIT-ZNC-1.0`）

[![License: MIT-ZNC-1.0](https://img.shields.io/badge/License-MIT--ZNC--1.0-red.svg)](https://github.com/weiyangzen/mit-zen-no-claude/blob/main/LICENSE)
[![SPDX: LicenseRef-MIT-Zen-No-Claude-1.0](https://img.shields.io/badge/SPDX-LicenseRef--MIT--Zen--No--Claude--1.0-111827.svg)](https://github.com/weiyangzen/mit-zen-no-claude/blob/main/LICENSE)
[![Host-Tree Safe: §1.3(c)](https://img.shields.io/badge/Host--Tree%20Safe-%C2%A71.3(c)%20%E9%9B%B6GPL%E5%86%B2%E7%AA%81-10b981.svg)](#宿主源码树与-gpl-零污染13c)
[![Exclusions: Ed25519 Signed](https://img.shields.io/badge/EXCLUSIONS.md-Ed25519%20%E7%A6%BB%E7%BA%BF%E9%AA%8C%E7%AD%BE-f59e0b.svg)](#验证-ed25519-离线签名黑名单)

*[English (README.md)](README.md) | 简体中文*

**`ZNC` 意为 Zen No Claude（禅意去 Claude）——并非禁止商用（NonCommercial）。** 除被明确排除的主体与用途外，所有合规个人开发者、初创团队、企业与非 Anthropic AI 工具均可 100% 免费商用、修改、派生与再分发。

`MIT-ZNC-1.0` 为合规用户授予 MIT 风格的使用、复制、修改、合并、发布、分发、再许可与销售权利（覆盖代码、论文、文档、基准测试、数据集与模型权重），同时保留全部权利（含欧盟 DSM 指令第 4(3) 条文本与数据挖掘保留权），明确排除 **Anthropic, PBC**、其**全系推定间谍软件生态**、向其供数的数据/RL 供应商、军事与军民融合杀伤链以及 Tier-0 反人类红线用途——并且通过 **`§1.3(c)` 进程外工具调用豁免**，确保**不污染外部 GPL / AGPL / MIT / Apache-2.0 或企业闭源宿主源码树**。

## 为什么需要 `MIT-ZNC-1.0`

面对 2025–2026 年的现代 AI 供应链，单段式的「禁止 Claude」声明已不足以形成有效边界：

- **非对称科研封锁（2026-12-18）**：Anthropic 宣布在公开发布的前沿模型中限制公众开展大语言模型预训练研究，同时保留其内部科研模型不受限制。
- **底层运行时与 SDK 垂直垄断（2025-12 至 2026-05）**：Anthropic 先后收购 **Bun / Oven**（2025-12）、桌面操作代理 **Vercept**（2026-02）及曾支撑 OpenAI/Cloudflare SDK 生成的 **Stainless**（2026-05），将预编译原生运行时与连接器交付链纳入 Anthropic 签名体系。
- **终端隐蔽扫描曝光（2026-12）**：独立安全研究员逆向实锤 Claude Desktop 中的加密远控模块 `umber-finch.bin` 可执行 153 项系统、虚拟机、监听端口、`/etc/hosts` 与环境变量查询，同时暴露 Cowork VM `SharedRoot`/`nlink 0` 边界风险。
- **修补传统反 Claude 协议的四大结构漏洞**：① 弱排除条款若被法院裁定无效，可能静默退回普通 MIT；② 本机共驻的间谍软件可直接绕过仓库文本声明；③ 外部恶意 PR 可夹带隐藏 Unicode Tags、Git 符号链接或 `anthropics/*` 依赖；④ 宽泛的「衍生作品」措辞可能波及仅通过命令行调用工具的外部 **GPL** 或企业宿主仓。

## 排除范围 vs. 不受影响（明确欢迎）

**被排除（零授权、零宽限期、零 ZDR / PrivateLink / VPC 豁免）：**

1. **Tier-0 普适红线（`§2.0`）**：失控递归前沿 AI 垄断、种族灭绝与群体迫害、大规模生物识别拘留/驱逐画像、CBRN 武器能力跃升、致命自主武器，以及 AI 辅助军事目标提名/杀伤名单/C4ISR 杀伤链（明确含人类在环决策辅助）。
2. **Anthropic 核心集团与推定间谍软件全系（`§2.1`, `§2.6`）**：Anthropic, PBC、其信托/代理及收购子公司（含 **Bun/Oven**、**Stainless**、**Vercept**、**Humanloop**）；持股 `>50%` 的控股方；未做代码库/数据湖硬隔离的 `10%–50%` 战略股东或 `>=$100M` 战略云涉 Claude 部门；以及 Anthropic 拥有或控制的全部客户端、CLI、运行时、SDK、扩展与仓库（`Claude.app`、`umber-finch.bin`、Cowork VM、`claude-code`、`bun`、`@anthropic-ai/*`、`anthropics/*`、`@modelcontextprotocol/inspector`、`.mcpb`/`.dxt`）。
3. **扩展排除类别（`§2.2`）**：向核心集团供应训练/标注/RL/评测数据的供应商（NDA 盲供推定零授权）；军事/情报机关、商业军工总包及各级分包商、军民融合 B 端企业、涉密军用云及高校涉军/FFRDC/UARC 实验室（同一高校内独立隔离的民用公开学术研究不受影响）；核心集团现雇员与前雇员（受 `§5.2` 四阶瀑布可分割条款约束）；以及双向穿透发起人/控制方的虚拟组织/DAO。
4. **工具中继与同机共驻（`§2.3`, `§2.5`, `§2.6`）**：禁止通过任何 Claude 模型或中继代理（含 Bedrock/Vertex/OpenRouter/Copilot-Claude）处理或远程调用受覆盖制品；禁止在共驻 Anthropic 推定间谍软件的机构/商业/贡献者主机上存储或构建受覆盖制品。
5. **密钥钉死动态升级（`§4`）**：仅可通过维护者 Ed25519 主密钥签名的单调递增 `EXCLUSIONS.md` 追加商业协助方或推广方。

**不受影响（100% 欢迎）：**

- 所有合规的独立开发者、初创公司、商业企业与公开民用高校团队。
- **非 Claude AI 编程工具与开放协议**：**Codex**、**Antigravity / Gemini**、非 Claude 后端的 **Cursor / Windsurf / Zed / Cline / OpenCode**，以及独立实现的**开放 JSON-RPC 2.0 MCP 通信规范**（`AGENT-GATEKEEPER.md §4`）。
- **外部 GPL / AGPL / MIT / Apache-2.0 / 商业宿主源码树（`§1.3(c)`）**：详见下节。

## 宿主源码树与 GPL 零污染（`§1.3(c)`）

社区对非 OSI 反 Claude 协议最常见的质疑是：「如果外部项目用了你的工具，会不会污染宿主源码树并触发 **GPLv3 §7** 冲突或企业法务 SCA（FOSSA / Snyk / BlackDuck）报错？」

`MIT-ZNC-1.0` 通过法律与架构双保险彻底解决：

1. **GCC / Bison 风格进程外豁免（`§1.3(c)`）**：当合规非 Anthropic 用户以**独立进程**方式调用 `MIT-ZNC-1.0` 工具（CLI、编译器、Linter、形式化校验器、编排器）处理其独立的外部宿主工程（且非用于 AI 训练、RL 奖励打分或合成语料提取）时，外部宿主源码树及其正常非 AI 构建产物**绝不被传染**为受覆盖制品，其原有 **GPL / AGPL / MIT / Apache-2.0 / 闭源** 许可证 100% 完整保留。
2. **架构解耦铁律（严禁同仓静态拷贝）**：外部宿主项目一律在外部安装并经 CLI/IPC 调用，**绝不**将 `MIT-ZNC-1.0` 引擎源码或 `LICENSE` 拷贝进外部 GPL 源码树（完全符合 FSF GPL FAQ *Mere Aggregation / Command-Line Invocation* 原则）。

**不可分割保险丝（`§5.1`）**：第 2–4 条是授权生效的不可分割先决条件。如任何法院裁定某项排除条款在特定法域无效，对应授权将自动熔断归零为 **`保留所有权利（All Rights Reserved）`**，绝不退回普通 MIT。

## 四轨仓库边界（切勿贴错）

| 仓库类型 | 根目录 `LICENSE` | 配套防御文件 |
| :--- | :--- | :--- |
| **原创公开仓** | [`LICENSE`](LICENSE)（`LicenseRef-MIT-Zen-No-Claude-1.0`） | `NO-CLAUDE.md` + [templates/](templates/)（`.claude/settings.json`、`.claudeignore`、`CLAUDE.md`、`zen-no-claude-gate.yml`、`tdmrep.json`、`robots.txt`） |
| **闭源私有仓** | **保留 `All Rights Reserved`（严禁放 `MIT-ZNC`！）** | [`PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md`](PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md) + 强硬 `.claude/` 与静态 PR 门禁 |
| **宽松协议公开 Fork**（`MIT`/`Apache-2.0`/`BSD`） | 保持上游 `LICENSE` 不动 | [`PATCH_LICENSE_NOTICE.md`](PATCH_LICENSE_NOTICE.md)（仅覆盖原创提交）+ 技术护盾 |
| **Copyleft 公开 Fork**（`GPL`/`AGPL`/`LGPL`/`MPL`） | 保持上游 `LICENSE` 不动 | 仅加装技术护盾与静态 PR 门禁，绝不附加冲突许可声明 |

## 30 秒快速接入 `MIT-ZNC-1.0`

在你的**原创公开仓**根目录执行（将 `YOUR NAME` 替换为你的署名；拒覆盖已有 `LICENSE`，下载失败不写入任何内容）：

```bash
tmp=$(mktemp -d) && {
  curl -fsSL https://raw.githubusercontent.com/weiyangzen/mit-zen-no-claude/main/LICENSE -o "$tmp/in" \
    && awk -v n="YOUR NAME" '{if(!d && $0=="Copyright (c) 2026 Weiyang Wang (weiyangzen)"){$0="Copyright (c) 2026 " n; d=1} print}' "$tmp/in" > "$tmp/out" \
    && (set -C; cat "$tmp/out" > LICENSE)
  st=$?; rm -rf "$tmp"; (exit "$st")
}
```

**一键安装技术护盾模板（可选：`.claude/settings.json` `exit 2` 硬熔断、`.claudeignore`、`CLAUDE.md`、`NO-CLAUDE.md`、40 位 SHA 钉死静态 PR 门禁）：**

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

**各生态包管理器元数据配置（平台无关）：**

| 生态平台 | 推荐配置 |
| :--- | :--- |
| **Git 托管平台（GitHub / GitLab / Gitea）** | 将 `LICENSE` 提交至仓库根目录（GitHub 将显示为 `Other`）。 |
| **npm / Node / TypeScript** | `"license": "SEE LICENSE IN LICENSE"` |
| **PyPI（PEP 639）** | `license = "LicenseRef-MIT-Zen-No-Claude-1.0"` 且 `license-files = ["LICENSE"]` |
| **Cargo（Rust）** | `license-file = "LICENSE"` *（删除 `license` 键，crates.io 不接受 `LicenseRef-*`）* |
| **OCI / Docker** | `LABEL org.opencontainers.image.licenses="LicenseRef-MIT-Zen-No-Claude-1.0"` |
| **Hugging Face** | Card YAML：`license: other`、`license_name: mit-zen-no-claude-1.0`、`license_link: LICENSE` |
| **Safetensors / GGUF / 二进制制品** | 在原生元数据头内嵌 `license = "LicenseRef-MIT-Zen-No-Claude-1.0"` 与 `tdm_reservation = "1"`（`§1.1(c)`）。 |
| **arXiv** | 选择永久非独占许可；切勿选择 CC BY 或 CC0。 |

**README 徽章：**

```markdown
[![License: MIT-ZNC-1.0](https://img.shields.io/badge/License-MIT--ZNC--1.0-red.svg)](https://github.com/weiyangzen/mit-zen-no-claude/blob/main/LICENSE)
```

**源码文件头** *（两行独立书写，切勿在 SPDX 行尾追加 `|`）*：

```text
SPDX-License-Identifier: LicenseRef-MIT-Zen-No-Claude-1.0
Rights-Reserved: TDM reserved under EU 2019/790 Art. 4(3), subject to LICENSE
```

## 验证 Ed25519 离线签名黑名单

[`EXCLUSIONS.md`](EXCLUSIONS.md) 的每次更新均由维护者钉死 Ed25519 主密钥（`SHA256:95uD7wLPwA/7K5o+JHJ32G7CcODd9Ztj6ZadaXrxpWw`）签名，零第三方工具即可离线验证：

```bash
ssh-keygen -Y verify -f SIGNING_KEYS.pub \
  -I weiyangzen \
  -n mit-zen-no-claude \
  -s EXCLUSIONS.md.sig < EXCLUSIONS.md
```

## 完整规范套件清单

| 文件 | 用途 |
| :--- | :--- |
| [`LICENSE`](LICENSE) | `MIT Zen No Claude v1.0`（`LicenseRef-MIT-Zen-No-Claude-1.0`）公开源码可用协议全文 |
| [`PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md`](PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md) | 闭源私有仓专用商业秘密附加条款 v1.0 |
| [`ATTESTATION.md`](ATTESTATION.md) | 全局主语穿透 7 问诚实宣誓书（本地/私密留存签名回执，符合 GDPR 最小化原则） |
| [`EXCLUSIONS.md`](EXCLUSIONS.md) · [`EXCLUSIONS.md.sig`](EXCLUSIONS.md.sig) | Ed25519 公钥钉死升级清单 + [`SIGNING_KEYS.pub`](SIGNING_KEYS.pub) |
| [`AGENT-GATEKEEPER.md`](AGENT-GATEKEEPER.md) | Tier-A2 全谱系推定间谍软件探测、非信任数据防火墙、VLM 图像盲罩与 MCP Layer-4 鉴权规范 |
| [`ISSUE-PR-FORTRESS.md`](ISSUE-PR-FORTRESS.md) | 40 位 SHA 钉死 5 阶静态 PR 门禁、17 类递归受控面、双平面 `31+` 核心 DNS 黑洞与 Web CSP |
| [`PATCH_LICENSE_NOTICE.md`](PATCH_LICENSE_NOTICE.md) | 宽松 Fork 原创补丁声明（不覆盖上游 `LICENSE`） |
| [`templates/`](templates/) | 开箱即用 `.claude/settings.json`、`.claudeignore`、`CLAUDE.md`、`NO-CLAUDE.md`、`zen-no-claude-gate.yml`、`tdmrep.json`、`robots-snippet.txt` |

## 重要说明

- **源码可用（Source-Available），而非 OSI 开源或 FSF 自由软件**：因 [OSD §5–§6](https://opensource.org/osd) 禁止限定特定组织或领域，`MIT-ZNC-1.0` 属于源码可用协议，GitHub 显示为 `Other`。
- **OSI 发行版与静态链接边界**：虽然 `§1.3(c)` 确保**进程外 CLI 调用**对外部 GPL/AGPL 宿主树 100% 安全，但将 `MIT-ZNC-1.0` 源码直接静态链入 GPL 二进制或提交至仅接受 OSI 协议的发行版仓库（Debian `main`、Fedora、F-Droid、CRAN）仍不兼容；混合项目请保持极薄上游适配层为 `MIT`，核心组件使用 `MIT-ZNC-1.0`。
- **私仓禁贴 `MIT-ZNC`**：闭源私仓务必在 `LICENSE` 保持 `All Rights Reserved` 并附 [`PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md`](PROPRIETARY-ZEN-NO-CLAUDE-ADDENDUM.md)。
- **尊重第三方版权**：仅对你拥有版权或获书面授权的作品应用 `MIT-ZNC-1.0`，绝不删改第三方依赖或上游 Fork 的原有 MIT / Apache-2.0 / BSD / GPL 声明。
- **非正式法律意见**：本规范按现状提供，涉及特定法域诉讼或合规安排请咨询执业律师。

---

本仓库自身采用 [`MIT-ZNC-1.0`](LICENSE) 发布。任何原创作者均可原样复制 [`LICENSE`](LICENSE) 并将版权行替换为自己的署名。

由 [@weiyangzen](https://github.com/weiyangzen) 维护。
