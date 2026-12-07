# Legal AI · 中国法律人的开源 AI 工作流与本地知识库技能包

> **面向中国律师、法务与法律研究者的开源 Agent 技能与本地法律知识库工作流合集（MIT License）。**  
> 不折腾复杂工程配置、不追浮夸概念——把在真实民商事诉讼与执行办案中跑通的系统，整理成可以直接交给 AI Agent 使用的标准化技能包。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)
[![CaseBoard Website](https://img.shields.io/badge/配套桌面工作台-案件看板_lawtools.top-c6f36b?style=flat-square&labelColor=121212)](https://lawtools.top/?utm_source=github&utm_medium=readme&utm_campaign=legal-ai)
[![Author Site](https://img.shields.io/badge/作者主页与文章-ajkb.app-555555?style=flat-square)](https://ajkb.app/?utm_source=github&utm_medium=readme&utm_campaign=legal-ai)
[![Stars](https://img.shields.io/github/stars/leo123-tto/legal-ai?style=social)](https://github.com/leo123-tto/legal-ai/stargazers)

[中文文档](#这个仓库解决什么问题) · [English Summary](#english-summary) · [配套免费桌面端（案件看板）](#想要开箱即用的桌面端办案工作台) · [快速开始](#快速开始) · [目录结构](#仓库结构)

---

## 这个仓库解决什么问题

法律人用通用 AI 办案时，经常卡在三个断层里：
1. **资料零散无法沉淀**：好文章、裁判文书、扫描件、法规条文散在微信收藏和电脑文件夹里，下次办同类案子还得重头找。
2. **检索与知识库脱节**：查完专业法律数据库（如元典）和 OCR 完扫描 PDF 后，缺乏统一结构化归档与去重规范。
3. **团队难以复用**：同事整理的判例与专题研究，很难无损打包、查重并合并进另一个律师的本地知识库。

`legal-ai` 把这一整条链路拆解为**给 AI Agent 直接读取和执行的标准化技能包（Skills）与脚本**，支持 Claude Code、Codex、Antigravity 等主流 Coding / Desktop Agent。

---

## 当前主项目：`legal-kb-yuandian-bundle`（法律知识库组合技能包）

路径：[`legal-kb-yuandian-bundle/`](./legal-kb-yuandian-bundle/)（v1.0.0 · MIT License · 已上架 [法律元力平台](https://yuanli.ailaw.cn) 工具包模块）

一套能自洽运转的「采集 → OCR → 入库治理 → 本地优先检索 → 外部法规案例补检 → 团队共享」闭环组合：

| 模块 | 职责说明 |
|---|---|
| **`legal-kb`** | 本地法律知识库主技能：定义 `raw / source / topic / reports` 分层目录治理规则，支持查重、本地优先检索、公众号文章入库与文件归档 |
| **`yuandian-legal-search`** | 元典专业法律检索技能：对接法规全文、裁判案例与企业风险查询，结果标准化沉淀入库，避免重复消耗查询额度 |
| **`ocr-mineru`** | 文档解析技能：把扫描件 PDF、图片、Word、PPT、Excel 转成干净 Markdown 供 Agent 进一步理解与引用 |
| **共享 ZIP 打包与查重脚本** | 带 `manifest` 清单与导入前去重校验，方便律所团队把脱敏后的类案研究与法规专题打包互传 |
| **双视角文档** | 同时提供给人看的 [`HUMAN-GUIDE.md`](./legal-kb-yuandian-bundle/HUMAN-GUIDE.md) 和给 Agent 读的 [`AGENT-ONBOARDING.md`](./legal-kb-yuandian-bundle/AGENT-ONBOARDING.md) |

---

## 想要开箱即用的桌面端办案工作台？

如果你不想自己配 Agent 技能、只想要一个**打开就能管案件、看提醒、写文书、用本地知识库**的免费桌面软件，欢迎直接使用我做的另一款产品：

- **案件看板 CaseBoard（`0.5` 免费新版）**：支持 **macOS Apple 芯片** 与 **Windows 64 位**，**不动你的源文件（原始文件只读）**，BYOK 自备云端 API，不卖平台模型积分池。
  - 官网与免费下载：**[https://lawtools.top/](https://lawtools.top/?utm_source=github&utm_medium=readme&utm_campaign=legal-ai)**
  - 免下载在线交互演示：**[https://lawtools.top/demo/index.html](https://lawtools.top/demo/index.html?utm_source=github&utm_medium=readme&utm_campaign=legal-ai)**
  - `0.4.x` 历史开源底座源码：**[leo123-tto/case-board](https://github.com/leo123-tto/case-board)**（★62）

---

## 快速开始

### 方式 1：直接让你的 AI Agent 读入并安装（推荐）

```bash
git clone https://github.com/leo123-tto/legal-ai.git
```

然后打开你的 AI Agent（如 Claude Code / Codex / OpenClaw 等），直接对它说：

> 「请先阅读 `legal-ai/legal-kb-yuandian-bundle/AGENT-ONBOARDING.md`，帮我把这套法律知识库技能包配置好，不要擅自改动我已有的案件原文件。」

### 方式 2：人工阅读与按需挑选

1. 先读 [`legal-kb-yuandian-bundle/HUMAN-GUIDE.md`](./legal-kb-yuandian-bundle/HUMAN-GUIDE.md) 了解目录分层与日常用法；
2. 团队共享知识库前，先看 [`legal-kb-yuandian-bundle/TEAM-SHARING.md`](./legal-kb-yuandian-bundle/TEAM-SHARING.md) 的脱敏与查重约定；
3. 如需接入元典法规/案例检索或 MinerU OCR，按服务商官方规则自行配置自己的 API Key（BYOK，费用按量直付服务商）。

---

## 仓库结构

```text
legal-ai/
├── legal-kb-yuandian-bundle/
│   ├── skills/
│   │   ├── legal/
│   │   │   ├── legal-kb/               # 本地法律知识库治理与检索主技能
│   │   │   └── yuandian-legal-search/  # 元典法规、案例与主体检索技能
│   │   └── ocr-mineru/                 # MinerU 文档与扫描件 OCR 解析技能
│   ├── scripts/                        # 团队共享 ZIP 导出 / 导入 / 查重脚本
│   ├── README.md                       # 技能包总入口
│   ├── HUMAN-GUIDE.md                  # 写给律师与法务的使用指南
│   ├── AGENT-ONBOARDING.md             # 写给 AI Agent 的接入说明
│   └── TEAM-SHARING.md                 # 团队脱敏共享规范
├── .github/                            # Issue / PR 模板
├── CHANGELOG.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── LICENSE                             # MIT
└── README.md
```

---

## English Summary

**`legal-ai`** is an open-source collection of **Chinese Legal AI workflows, local legal knowledge base conventions, and reusable AI Agent skills** (MIT Licensed), maintained by practicing litigation partner **Liu Cheng (刘成)**.

- **Flagship bundle (`legal-kb-yuandian-bundle`)**: Combines three modular agent skills—`legal-kb` (local-first legal knowledge base curation & retrieval), `yuandian-legal-search` (Chinese statute, precedent & corporate lookup via Yuandian), and `ocr-mineru` (PDF/scan/office document parsing)—plus deduplicated ZIP import/export scripts for team knowledge sharing.
- **Companion desktop app**: Looking for an out-of-the-box local-first lawyer case management workbench? Check out **[CaseBoard (案件看板)](https://lawtools.top/?utm_source=github&utm_medium=readme&utm_campaign=legal-ai)** (macOS & Windows, read-only on original case files, BYOK cloud AI).

---

## 关于作者与生态矩阵

**刘成**（笔名「不折腾的刘律」），上海邦信阳律师事务所合伙人，2016 年起执业，主做民商事诉讼与执行；微信公众号「零代码法律人」主理人。

- **免费律师办案软件与法律计算器**：[https://lawtools.top/](https://lawtools.top/)
- **个人主页与 90+ 篇法律 AI 实操文章**：[https://ajkb.app/](https://ajkb.app/)
- **相关开源项目**：
  - [`case-board`](https://github.com/leo123-tto/case-board) — 案件看板 0.4.x 公开源码（★62）
  - [`mempack`](https://github.com/leo123-tto/mempack) — 记忆行李箱：跨 AI 个人记忆收回与启动包技能（MIT）
  - [`deck-kit`](https://github.com/leo123-tto/deck-kit) — 上台讲课与路演专用断网可用网页幻灯（AGPL-3.0）
  - [`claudio`](https://github.com/leo123-tto/claudio) — 大模型当 DJ 的网页版个人 AI 电台（MIT）
  - [`api-usage-monitor`](https://github.com/leo123-tto/api-usage-monitor) — macOS 菜单栏 AI 额度监控（Apache-2.0）

## 合规与使用提示

本仓库仅提供知识库治理工作流、自动化脚本与 Agent 技能规范，**不构成任何个案法律意见**。所有法规条文、裁判案例与 AI 生成内容，均须由法律专业人士人工复核原始出处；对外共享知识库前请务必做好客户与案件脱敏。

## License

MIT © 2026 刘成（Liu Cheng）。详见 [LICENSE](./LICENSE)。
