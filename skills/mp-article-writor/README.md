# mp-article-writor

[中文](#chinese) | [English](#english)

---

<a id="english"></a>

A lightweight Agent Skill for creating WeChat Official Account (公众号) static articles across five genres: software-update briefs, product reviews, workflow retrospectives, technical explainers, and narrative essays. Built for modern frontier models (recommended: **Gemini 4-generation models**), v3.0.0 streamlines the workflow into 4 steps and defers SSPai typography proofreading to the final pass.

> **Breaking Change in v3.0.0**: Because modern models have significantly improved in long-form structure and natural writing, v3.0.0 replaces the legacy 11-step serial workflow, pre-writing rule dumps, `.mp-article-review/` baseline copies, 32-item checklist, HKR scoring template, and 4,000–8,000 word target with a lean 4-step workflow. See [CHANGELOG.md](CHANGELOG.md) for migration details and rollback instructions (`131ca6d` for v2.2.0).
>
> **Model & Environment Recommendation**: Prefer **Gemini 4-generation models**. **Do not use this skill in Codex**, as Codex's coding-oriented system prompt interferes with writing voice and narrative rhythm.

## Features

- **4-step lightweight workflow**: Align intent & outline → Write first draft → Fact-check, polish & SSPai proofreading → Produce visuals & deliver
- **Article-type routing**: Selects one primary structure for software-update briefs, product reviews, workflow retrospectives, technical explainers, or narrative essays (consolidated directly in `SKILL.md`)
- **Release-brief mode**: Opens with the date or version range and an unordered update list, then explains each change, impact, use case, and essential boundary without per-section commit links
- **WeChat heading levels**: Keeps one `#` document title and uses `###` headings for all body sections so pasted articles match the native editor more closely
- **Combined verification & polishing**: Verifies facts, attribution, scope, and certainty while allowing natural rhythm and readability improvements without distorting facts or author stance
- **Post-draft SSPai proofreading**: Defers `references/行文风格指南.md` until the draft is settled so typography rules do not dilute creative focus during drafting, while preserving WeChat heading and short-paragraph precedence
- **Style calibration**: A neutral public baseline plus an optional external author profile (`MP_ARTICLE_AUTHOR_PROFILE` or `~/.config/mp-article-writor/author-profile.md`)
- **Static illustrations**: A WeChat static-only Visual Brief supplies titles, thesis, sections, supporting points or steps, paths to existing source materials (screenshots, photos and original charts) and the target directory. `guizang-social-card-skill` handles all cover and illustration design, canvas sizes, and styles. Automatic pre-draft checks and manifest delivery require a compatible version. Otherwise follow the installed version’s review process.
- **Local-first image delivery**: Read `output/manifest.json` first. Set front matter `cover` to the main cover and insert body images by section. Record both independent covers (21:9 main and 1:1 share) in `SOURCES.md` when present. Only use `PROMPTS.md` as needed for AI text-to-image generation.

## Installation

### Via Claude Code Marketplace

In Claude Code:
```
/plugin marketplace add balabalabalading/huuuuuuho-skills
/plugin install mp-article-writor@huuuuuuho
```

The static visual workflow uses `guizang-social-card-skill`. Install it separately to generate covers and explanatory cards:

```bash
npx skills add https://github.com/op7418/guizang-social-card-skill --skill guizang-social-card-skill
```

If the skill is unavailable, you can still complete the article and use existing assets. The handoff lists the remaining cover and illustrations as pending.

Version 3.0.0 is a **breaking change** motivated by upgraded model capabilities: it simplifies the 11-step serial workflow into 4 steps, moves the SSPai style guide to post-draft proofreading, folds `文章类型路由.md` and `去模板化审读.md` into `SKILL.md`, removes the `.mp-article-review/` baseline, 32-item checklist, HKR scoring template, and 4,000–8,000 word default range, recommends Gemini 4-generation models, and warns against running in Codex. All environment variables, external author profile paths, `local`/`picgo` publishing modes, and visual directory conventions remain backward-compatible. See [CHANGELOG.md](CHANGELOG.md) for full details. Earlier versions remain available at commit `131ca6d` (v2.2.0) and tags `mp-article-writor--v2.0.0` / `mp-article-writor--v1.0.0`.

The repository default branch is `main`. Existing clones that still track `master` should migrate before the remote branch is removed:

```bash
git fetch origin
git switch main
git branch --set-upstream-to=origin/main main
```

### Local testing

```bash
/plugin marketplace add ./path/to/huuuuuuho-skills
/plugin install mp-article-writor@huuuuuuho
```

Forward-eval specifications are stored in `evals/evals.json`. Each case supplies all intake choices, a confirmed outline, an isolated `/tmp` output directory, and `local` image publishing so it can proceed without another user turn. These are model-behavior evaluations; the deterministic Node.js tests cover the PicGo script and local-mode documentation.

## Image publishing modes

Image publishing defaults to `local`. This mode generates all images and uses relative Markdown paths such as:

```markdown
![Diagram](article-assets/my-article/output/example-diagram.png)
```

The article remains complete and editable without PicGo. Upload the local images manually in the WeChat editor when publishing.

Set `MP_ARTICLE_IMAGE_MODE=picgo` to enable automatic upload. This is an explicit persistent authorization for the workflow to send final images to the PicGo Server. PicGo Desktop 2.2+ and PicGo Core Server 2.0+ are supported. Configure Tencent Cloud COS, GitHub, Alibaba Cloud OSS, or another image host inside PicGo; the skill never reads those credentials.

An explicit `local` or `picgo` choice in the current request overrides the environment default for that task. Only the final selected `picgo` mode authorizes cloud upload.

Requirements for PicGo mode:

- Node.js 18 or newer.
- A running PicGo Server. The default address is `http://127.0.0.1:36677`.
- Final image URLs must use HTTPS so the WeChat editor can load them publicly.

Environment variables:

```text
MP_ARTICLE_IMAGE_MODE=picgo
PICGO_SERVER_URL=http://127.0.0.1:36677
PICGO_SERVER_SECRET=<optional shared secret>
PICGO_REQUEST_TIMEOUT_MS=10000
```

`PICGO_SERVER_URL` accepts either a base address or a full `/upload` URL. You can also override it per command:

```bash
node scripts/upload-images-to-picgo.mjs \
  --article-title "My article" \
  --endpoint "http://127.0.0.1:36677/upload" \
  --file "main-cover=/absolute/path/to/cover.png" \
  --file "share-cover=/absolute/path/to/share.png" \
  --file "body-01=/absolute/path/to/V01.png"
```

Use `--dry-run` to inspect filenames and endpoints without contacting PicGo. If the server uses a shared secret, pass it only through `PICGO_SERVER_SECRET`; it is sent as a Bearer token and never printed.

Common failures:

- Connection failure: start PicGo Server and verify the host and port.
- Timeout: increase `PICGO_REQUEST_TIMEOUT_MS` or check the selected image host.
- HTTP 401: set the matching `PICGO_SERVER_SECRET`.
- Non-HTTPS result: configure PicGo to return a public HTTPS URL before replacing article links.

Verify every HTTPS response returns a 2xx status and an image content type before replacing references. If upload or verification fails, local files and relative links are preserved. The delivery report marks image publishing as pending and includes the retry command.

### Without PicGo

PicGo is not required. Keep the default `local` mode and the skill will still generate the article, covers, body illustrations, editable files, and relative Markdown image links. Upload those local images manually in the WeChat editor when publishing.

## Usage

Describe your writing needs in Claude Code and the Skill triggers automatically:

- "Help me write a WeChat article about XX"
- "Turn these materials into a blog post"
- "Write a draft for my newsletter"
- "Summarize the September 7 and 8 software updates as a concise WeChat brief"

The Skill follows a lean 4-step workflow.

## Workflow

```
Step 1  Align intent & outline         → Select article type, ask only missing gaps, confirm outline & Visual Brief
Step 2  Write first draft              → Apply optional author profile, draft naturally by information density
Step 3  Verify, polish & SSPai check   → Fact-check, refine rhythm, load SSPai style guide for final typography pass
Step 4  Produce visuals & deliver      → Delegate design, read the manifest, write local or authorized PicGo links
```

## Customization

The public package contains no author-specific voice profile, historical essay samples, fixed footer, or personal output path.

Keep personal writing preferences in an external Markdown file. The Skill loads the first readable profile in this order:

1. A path explicitly provided for the current task.
2. The file referenced by `MP_ARTICLE_AUTHOR_PROFILE`.
3. `$HOME/.config/mp-article-writor/author-profile.md`.

The profile may define preferences under any of the five existing article types, but it must not add new route types or override the current request, factual verification, platform rules, or article-type routing. If no profile is available, the Skill uses its neutral public baseline. Private profile content is never copied into the public repository or article delivery artifacts.

## Related Article

[AI + Skill，能够让生成的文章去除 AI 味吗？](https://mp.weixin.qq.com/s/ayye6aaSlxAwf7gFjPHsRQ)

## License

[MIT](../LICENSE)

---

<a id="chinese"></a>

一个面向新一代强写作模型的微信公众号静态图文创作 Skill，覆盖软件更新简报、产品测评、工作流复盘、技术解析和叙事观点五种文章类型。v3.0.0 将旧版 11 步严格流水线大幅精简为 4 步，并把少数派排版规范后置到终稿校对阶段。

> **v3.0.0 破坏性变更说明**：随着新一代模型能力显著升级，旧版为弥补早期模型短板而堆叠的 11 步串行流程、写前千行规则加载、`.mp-article-review/` 基线副本、32 项自检清单、HKR 打分模板及 4,000–8,000 字默认篇幅区间反而会稀释上下文并限制表达力。v3.0.0 已将其精简为 4 步轻量流程，完整迁移与回退说明见 [CHANGELOG.md](CHANGELOG.md)（v2.2.0 对应提交 `131ca6d`）。
>
> **模型与环境建议**：优先使用 **Gemini 4 代模型**；**不要在 Codex 中使用本 Skill**，防止编程导向的系统 Prompt 影响文章语感与叙事节奏。

## 功能特性

- **4 步轻量工作流**：对齐意图与大纲 → 编写初稿 → 核查、提纯与少数派规范校对 → 视觉生产与交付
- **文章类型路由**：为软件更新简报、产品测评、工作流复盘、技术解析和叙事观点选择一个主结构（规则已精简内置于 `SKILL.md`）
- **更新简报模式**：以日期或版本范围和无序更新列表开头，逐项说明改动、影响、应用场景和必要边界，不在每节末尾附 commit 链接
- **公众号标题层级**：保留一个 `#` 文档主标题，正文章节统一使用 `###` 三级标题，复制到公众号后更接近原生字号
- **合并核查与表达提纯**：严守事实、归因、范围与确定程度底线，同时允许在不改原意的前提下润色节奏与表达张力
- **后置少数派规范校对**：正文定型后再加载 `references/行文风格指南.md` 做末尾排版与标点校准，公众号场景下明确保留主文档的标题层级与短段规则
- **风格校准**：公开中性基线加可选外部作者画像（`MP_ARTICLE_AUTHOR_PROFILE` 或 `~/.config/mp-article-writor/author-profile.md`）
- **静态配图**：视觉需求单（Visual Brief）只传公众号静态图文限制、主标题与备选标题、主旨、章节与观点或步骤、已有真实素材路径（真实截图、照片和原始图表）及目标目录。`guizang-social-card-skill` 负责全部封面和正文插图设计、画板、风格。首稿前静默硬错检查与清单回收依赖配套新版，旧版按其现有流程核查。
- **本地优先的图片交付**：优先读取 `output/manifest.json`，主封面写入 front matter 的 `cover`，正文图按章节引用。若有独立双封面，在 `SOURCES.md` 分别记录 21:9 主封面与 1:1 分享封面的路径和适用的链接。仅调用 AI 文生图时按需记录 `PROMPTS.md`。

## 安装

### 通过 Claude Code Marketplace

在 Claude Code 中运行：
```
/plugin marketplace add balabalabalading/huuuuuuho-skills
/plugin install mp-article-writor@huuuuuuho
```

需要生成封面和正文解释性插图时，可单独安装 `guizang-social-card-skill`：

```bash
npx skills add https://github.com/op7418/guizang-social-card-skill --skill guizang-social-card-skill
```

该技能不可用时仍可完成文章和整理已有素材，需要生成的封面和插图会列为待完成。

3.0.0 版本为**破坏性变更**：随着模型能力升级，将 11 步串行流程精简为 4 步，将少数派风格指南后置到终稿校对阶段，将 `文章类型路由.md` 与 `去模板化审读.md` 核心规则合入 `SKILL.md`，移除 `.mp-article-review/` 基线目录、32 项打勾清单、HKR 评分模板与 4,000–8,000 字默认区间；同时推荐使用 Gemini 4 代模型并明确建议不要在 Codex 中使用。全部环境变量、外部作者画像路径、`local` 与 `picgo` 图片发布模式及视觉目录规范均保持向后兼容，详见 [CHANGELOG.md](CHANGELOG.md)。旧版稳定源码保留在提交 `131ca6d`（v2.2.0）及标签 `mp-article-writor--v2.0.0`、`mp-article-writor--v1.0.0`。

仓库默认分支已经切换为 `main`。已有本地副本如果仍跟踪 `master`，请在远程分支清理前执行：

```bash
git fetch origin
git switch main
git branch --set-upstream-to=origin/main main
```

### 本地测试

```bash
/plugin marketplace add ./path/to/huuuuuuho-skills
/plugin install mp-article-writor@huuuuuuho
```

前向行为评测定义在 `evals/evals.json`。每个案例均提供完整的前置信息、已确认大纲、隔离的 `/tmp` 输出目录和 `local` 图片发布方式，可以在没有后续用户回复的情况下继续。它们属于模型行为评测；确定性的 Node.js 测试覆盖 PicGo 上传脚本和本地模式文档约定。

## 图片发布模式

图片发布默认使用 `local`。该模式生成全部图片，并在文章中使用相对 Markdown 路径，例如：

```markdown
![关系图](article-assets/my-article/output/example-关系图.png)
```

没有安装 PicGo 时，文章和图片仍然正常生成并保持可编辑。正式发布公众号时，在公众号编辑器中手动上传这些本地图片。

设置 `MP_ARTICLE_IMAGE_MODE=picgo` 后启用自动上传。这个设置代表用户对工作流的持久上传授权。支持 PicGo Desktop 2.2+ 和 PicGo Core Server 2.0+。腾讯云 COS、GitHub、阿里云 OSS 等具体图床均在 PicGo 内配置，Skill 不读取这些图床的凭据。

当前请求明确选择 `local` 或 `picgo` 时，会覆盖本次任务的环境变量默认值。只有最终选定 `picgo` 才包含云端上传授权。

PicGo 模式要求：

- Node.js 18 或更高版本。
- PicGo Server 正在运行，默认地址为 `http://127.0.0.1:36677`。
- 最终图片地址使用 HTTPS，确保公众号编辑器可以公开加载。

环境变量：

```text
MP_ARTICLE_IMAGE_MODE=picgo
PICGO_SERVER_URL=http://127.0.0.1:36677
PICGO_SERVER_SECRET=<可选的 shared secret>
PICGO_REQUEST_TIMEOUT_MS=10000
```

`PICGO_SERVER_URL` 可以填写基础地址，也可以填写完整的 `/upload` 地址。单次运行可以通过命令覆盖：

```bash
node scripts/upload-images-to-picgo.mjs \
  --article-title "文章标题" \
  --endpoint "http://127.0.0.1:36677/upload" \
  --file "主封面=/绝对路径/cover.png" \
  --file "分享封面=/绝对路径/share.png" \
  --file "正文01=/绝对路径/V01.png"
```

添加 `--dry-run` 可以检查文件名和服务地址，不会访问 PicGo。服务启用 shared secret 时，只通过 `PICGO_SERVER_SECRET` 提供；脚本使用 Bearer 请求头发送，不会打印该值。

常见问题：

- 连接失败，启动 PicGo Server，并检查主机和端口。
- 请求超时，增加 `PICGO_REQUEST_TIMEOUT_MS`，或检查当前图床服务。
- HTTP 401，设置与 PicGo Server 一致的 `PICGO_SERVER_SECRET`。
- 返回非 HTTPS 地址，先在 PicGo 中配置公开 HTTPS 域名，再替换文章链接。

逐图确认 HTTPS 响应为 `2xx` 且内容类型为图片后再替换引用。上传或验证失败时，本地文件和相对路径会保留。交付报告将图片发布标记为待完成，并提供重新执行命令。

### 没有 PicGo

PicGo 不是必需依赖。保持默认的 `local` 模式，Skill 仍会生成文章、封面、正文插图、可编辑文件和相对 Markdown 图片链接。正式发布时，在公众号编辑器中手动上传这些本地图片。

## 使用

在 Claude Code 中直接描述写作需求即可触发：

- 「帮我写一篇关于 XX 的公众号文章」
- 「把这些素材整理成推文」
- 「发公众号」
- 「把 9 月 7 日和 8 日的软件更新整理成一篇简洁的公众号简报」

Skill 按 4 步轻量工作流依次执行。

## 工作流

```
Step 1  对齐意图与大纲          → 选择文章类型，只问缺失项，确认大纲与视觉需求单
Step 2  编写初稿                → 按需加载外部作者画像，按信息密度自然成稿
Step 3  核查、提纯与少数派校对  → 事实与语义核查、表达提纯，后置加载少数派风格指南校准排版
Step 4  视觉生产与交付          → 委托设计，按清单回收成品，写入本地路径或已授权的 PicGo 链接
```

## 自定义配置

公开包不包含任何作者专属声音、历史范文样本、固定结尾或个人输出路径。

个人写作偏好保存在仓库外的 Markdown 文件中。Skill 按以下顺序加载第一个可读取的画像：

1. 本次任务中明确提供的路径。
2. `MP_ARTICLE_AUTHOR_PROFILE` 指向的文件。
3. `$HOME/.config/mp-article-writor/author-profile.md`。

画像可以在现有五种文章类型下分别定义偏好，但不能新增路由类型，也不能覆盖本次要求、事实核查、平台规则和文章类型路由。未找到画像时使用公开中性基线。私有画像内容不会被复制到公开仓库或文章交付资料中。

## 相关文章

[AI + Skill，能够让生成的文章去除 AI 味吗？](https://mp.weixin.qq.com/s/ayye6aaSlxAwf7gFjPHsRQ)

## 许可证

[MIT](../LICENSE)
