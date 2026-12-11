# huuuuuho-skills

[中文](#chinese) | [English](#english)

---

<a id="english"></a>

My personal collection of Skills — open-source tools that extend Agent's capabilities for content creation, development logging, and productivity workflows.

## Skills Overview

| Skill                 | Description                                                                        | README                                       | Article                                                   |
| --------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------- | --------------------------------------------------------- |
| **mp-article-writor** | Route multiple WeChat article types through a lightweight 4-step writing, SSPai proofreading, and visual-production workflow (v3.0.0) | [README](skills/mp-article-writor/README.md) | [Link](https://mp.weixin.qq.com/s/ayye6aaSlxAwf7gFjPHsRQ) |
| **logging-session**   | Record and query AI coding session logs to your Obsidian vault                     | [README](skills/logging-session/README.md)   | [Link](https://mp.weixin.qq.com/s/jGSc1NjR_DPMWhZEYi8OJQ) |
| **article2ticktick**  | Convert tech newsletter articles to TickTick todos with auto-categorization        | [README](skills/article2ticktick/README.md)  | [Link](https://mp.weixin.qq.com/s/xbvFmOwk0SwdWMw4BUczSg) |

## Quick Start

### Install all skills at once

In Claude Code:
```
/plugin marketplace add balabalabalading/huuuuuuho-skills
/plugin install mp-article-writor@huuuuuuho
/plugin install logging-session@huuuuuuho
/plugin install article2ticktick@huuuuuuho
```

### Install a single skill

```
/plugin install <skill-name>@huuuuuuho
```

Replace `<skill-name>` with `mp-article-writor`, `logging-session`, or `article2ticktick`.

`mp-article-writor` 3.0.0 (**Breaking Change**) streamlines the legacy 11-step pipeline into a 4-step workflow tailored to upgraded frontier models, defers SSPai typography proofreading to the final pass, and keeps optional external author profiles outside the public package. **Gemini 4-generation models** are recommended; avoid using this skill in **Codex** so coding-oriented system prompts do not affect writing voice. See its [README](skills/mp-article-writor/README.md) and [CHANGELOG](skills/mp-article-writor/CHANGELOG.md) for migration details and optional Guizang visual skill installation commands. Missing Guizang skills do not block article writing, and their visual outputs remain pending.

Image publishing is local-first. The skill generates local images and relative Markdown links by default. PicGo Desktop or PicGo Core Server can be enabled explicitly to upload through any image host already configured in PicGo; PicGo is optional and the skill never reads image-host credentials.

### Branch migration

The default branch is now `main`. The remote `master` branch remains available during the migration window. If an existing clone still tracks `master`, run:

```bash
git fetch origin
git switch main
git branch --set-upstream-to=origin/main main
```

The `master` branch will be removed after the migration window. New clones use `main` automatically.

## Repository Structure

```
huuuuuuho-skills/
├── README.md
├── LICENSE
├── .claude-plugin/
│   └── marketplace.json
└── skills/
    ├── mp-article-writor/
    │   ├── README.md
    │   ├── SKILL.md
    │   └── references/
    ├── logging-session/
    │   ├── README.md
    │   ├── SKILL.md
    │   ├── scripts/
    │   ├── references/
    │   └── evals/
    └── article2ticktick/
        ├── README.md
        ├── SKILL.md
        └── scripts/
```

## License

[MIT](LICENSE)

---

<a id="chinese"></a>

我的 Skills 个人合集 — 扩展 Agent 在内容创作、开发日志记录、效率工作流方面的能力。

## Skills 一览

| Skill | 简介 | README | 公众号文章 |
|---|---|---|---|
| **mp-article-writor** | 微信公众号多类型静态图文生成（v3.0.0 轻量版）：4 步写作、末尾少数派校对与视觉交付 | [README](skills/mp-article-writor/README.md) | [链接](https://mp.weixin.qq.com/s/ayye6aaSlxAwf7gFjPHsRQ) |
| **logging-session** | AI 编码会话记录与查询，支持 Obsidian 集成 | [README](skills/logging-session/README.md) | [链接](https://mp.weixin.qq.com/s/jGSc1NjR_DPMWhZEYi8OJQ) |
| **article2ticktick** | 技术周报文章批量/单篇转滴答清单待办 | [README](skills/article2ticktick/README.md) | [链接](https://mp.weixin.qq.com/s/xbvFmOwk0SwdWMw4BUczSg) |

## 快速开始

### 一次性安装所有 Skills

在 Claude Code 中运行：
```
/plugin marketplace add balabalabalading/huuuuuuho-skills
/plugin install mp-article-writor@huuuuuuho
/plugin install logging-session@huuuuuuho
/plugin install article2ticktick@huuuuuuho
```

### 单独安装某个 Skill

```
/plugin install <skill-name>@huuuuuuho
```

将 `<skill-name>` 替换为 `mp-article-writor`、`logging-session` 或 `article2ticktick`。

`mp-article-writor` 3.0.0（**破坏性变更**）因模型能力升级将旧版 11 步严格串行流程精简为 4 步轻量工作流，把少数派排版规范后置到终稿校对阶段，并继续保持外部作者画像与公开包隔离。推荐使用 **Gemini 4 代模型**，并建议**不要在 Codex 中使用**，防止编程导向的系统 Prompt 影响写作语感。迁移说明、回退指引与两个可选归藏视觉 Skill 的安装命令见其 [README](skills/mp-article-writor/README.md) 与 [CHANGELOG](skills/mp-article-writor/CHANGELOG.md)。缺少归藏 Skill 不影响文章写作，对应视觉素材会保留为待完成项目。

图片发布默认使用本地模式，生成本地图片和相对 Markdown 链接。用户可以显式启用 PicGo Desktop 或 PicGo Core Server，让工作流通过 PicGo 中已经配置的任意图床上传图片。PicGo 属于可选集成，Skill 不读取具体图床凭据。

### 分支迁移

仓库默认分支已经切换为 `main`。迁移期间会暂时保留远程 `master` 分支。已有本地副本如果仍跟踪 `master`，请执行：

```bash
git fetch origin
git switch main
git branch --set-upstream-to=origin/main main
```

迁移窗口结束后会删除 `master` 分支，新克隆的仓库会自动使用 `main`。

## 仓库结构

```
huuuuuuho-skills/
├── README.md
├── LICENSE
├── .claude-plugin/
│   └── marketplace.json
└── skills/
    ├── mp-article-writor/
    │   ├── README.md
    │   ├── SKILL.md
    │   └── references/
    ├── logging-session/
    │   ├── README.md
    │   ├── SKILL.md
    │   ├── scripts/
    │   ├── references/
    │   └── evals/
    └── article2ticktick/
        ├── README.md
        ├── SKILL.md
        └── scripts/
```

## 许可证

[MIT](LICENSE)
