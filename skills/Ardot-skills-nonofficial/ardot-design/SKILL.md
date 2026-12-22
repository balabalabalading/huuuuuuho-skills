---
name: ardot-design
description: 使用脚本式 Ardot MCP 新建页面、编辑已有设计、构建组件库和设计系统、探索视觉主题或排查布局与变量绑定问题时使用。
---

# Ardot 通用设计与组件库

先定位文件、页面和目标节点，再按任务读取官方资源。脚本签名和字段以当前服务返回的契约为准。

## 选择服务与目标

优先本地 `ardot`，不可用时使用云端 `ardot-remote`。切换前确认两端指向同一文件。

| 场景 | 本地 ardot | 云端 ardot-remote |
| --- | --- | --- |
| `batch_read`、`batch_edit` | `fileUrl` 可省，先确认当前文件 | 必填 `fileUrl` 和 `operations` |
| `capture_screenshot` | 传 `nodeIds`，可指定 `screenShotDir` | 传 `fileUrl`、`nodeIds`，无 `screenShotDir`，下载返回的 URL 查看 |
| `G()` | 支持 `ai` 和 `placeholder` | 仅支持 `placeholder`，短标签与设计文案同语言，最多 20 字 |
| HTML 导入 | `html_to_ardot` | `import_to_ardot`，按下表读取资源 |

保留原始文件 URL。解码 `node_id` 后把含分号的实例路径作为完整 ID 传递。
云端新建文件用 `create_design`，在已有文件内加页用脚本中的 `CreateNewPage`。

## 按需读取官方资源

用所选服务的 `read_resource`（MCP `resources/read`）读取下列 URI。首次调用对应操作前读完相关行。
读写交织时同时读取两份脚本说明。资源不可用时说明缺口，避免猜测未确认的参数。

| 触发条件 | Resource URI |
| --- | --- |
| 查询、定位、布局验证或脚本内回读 | `text://ardot/tool-usage/batch-read` |
| 写节点、创建页面或移动图层 | `text://ardot/tool-usage/batch-edit` |
| 创建或更新变量前，查 `ApplyVariables` | `text://ardot/tool-usage/apply-variables` |
| 创建或更新共享样式前，查 `ApplyStyles` | `text://ardot/tool-usage/apply-styles` |
| 本地导入 HTML（优先） | `text://ardot/tool-usage/html-to-ardot` |
| 云端导入 HTML | `text://ardot/tool-usage/import-to-ardot` |
| 新建设计、组织布局或调整排版 | `text://ardot/edit-rules/design-rules` |
| 主组件、变体、实例和后代覆写 | `text://ardot/edit-rules/component-instance` |
| 变量引用、类型和模式切换 | `text://ardot/edit-rules/design-variables` |
| 样式复用和节点挂接 | `text://ardot/edit-rules/shared-styles` |

按内容调用 `fetch_guidelines({topic})`。表格和仪表盘用 `table`，落地页用 `landing-page`，
应用用 `web-app` 或 `mobile-app`，演示稿用 `slides`，海报用 `posters`。跨主题时分别取用。

## 选择任务路径

- 新建页面。查 `FetchEditorState` 的 `pageList` 并确认目标文件，查重后建页、放置主框架、回读页面顺序。
- 建组件库。用 `FetchVariables`、`FetchStyles`、`FetchComponentLib` 盘点可复用项。
  补齐缺失的 Token 和样式，建立主组件与变体，用代表实例验证属性切换、尺寸和主题。
- 局部修改。用 `Read` 和 `CaptureLayout` 取得目标与父级基线，只改命中节点，复查相邻布局。
- 视觉主题探索。从零设计或用户指定风格时，先按下节搜索并构建主题，再绘制代表区域。
  已有明确规范的局部修改沿用原有 Token。

## 一次搜索确定主题

每个任务只调用一次 `search_style_guide`。必填 `styleKeywords`，所有关键词均用英文，设置 `topK: 3`。
例如 `search_style_guide({styleKeywords: 'modern editorial finance dashboard', topK: 3})`。
结合候选的 `summary`、`bestFor` 和用户意图选取，分数仅供参考。
绘制前把候选的 `name` 或 `index` 直接传给 `build_style_guide`，禁止套 `selections`。
顶层域为 `style`、`color`、`typography`、`layout`、`scene`、`composition`，无关域可省略。
直接读取返回的 `design_system` 字段。发生冲突时，在最接近的域内仅调整必要的 Token，
保留背景、前景和卡片对比度，以及字体角色和圆角层级。禁止重搜。

## 编排脚本与保存 ID

只读用 `batch_read`。有写入时优先在一次 `batch_edit` 的 `operations` 中交织查询、修改与验证。
按相关性组织，每次建议 5–25 个操作。若写入取决于人工判断，先单独输出查询结果。
严格模式下用 `const` 或 `let` 声明变量。操作结果默认静默，写入默认只返回紧凑的 `summary`。
用 `output(value, label)` 显式返回结果，在 `outputs` 中取值。下例假定同一脚本已取得 `parentId` 和 `componentId`。

```js
const panel = I(parentId, {type: 'FRAME', name: '操作区', width: 360, height: 64})
const action = I(panel, {type: 'ref', ref: componentId, width: 120, height: 40})
output({panel, action}, 'ids')
output(CaptureLayout(panel, {problemsOnly: true}), 'layout')
```

每次 `I()` 只建一个节点，禁止嵌套 `children`。先建父节点，再用其返回值插入子节点。
脚本变量跨调用即失效。及时输出关键 ID，后续调用传真实 ID，不能把变量名当成节点 ID。

## 页面、实例和绑定

在 `batch_edit` 内调用 `CreateNewPage({name, select})`，没有独立的 `create_new_page` 工具。
输出并保存新页 ID，跨页写入先核对目标页和父节点，避免依赖当前选区。
重排页面用 `M('pageId', '0:0', index)`，将占位值替换为真实页 ID，先检查索引范围。
移动后重新读取 `FetchEditorState` 的 `pageList`，核对 ID 和顺序。

`C()` 克隆独立副本。需要关联主组件时用 `I(parent, {type: 'ref', ref: componentId})`。
实例默认继承主组件尺寸。容器尺寸不同时，在插入时显式覆写 `width`、`height` 并检查裁切。
先展开一个代表实例，按回读的后代 ID 构造 `instanceVar + ';childId'`，多层路径保留全部分号。
例如 `U(instanceVar + ';2:47', {characters: '保存'})`，仅在确认该路径对应文字层后使用。
用 `COMPONENT` 和 `COMPONENT_SET` 建立真变体，按真实属性定义调用 `U(instance, {componentProperties})`。
切换后回读实例属性与后代路径，确认命中预期变体。

`$:Set:Var` 可在插入时单步绑定 TEXT 的 `characters` 和 FLOAT 字段，无需先写字面量再更新。
FLOAT 可用于 `cornerRadius`、`padding`、`itemSpacing` 等，先核对变量类型与目标字段。
`variableModes` 使用数组，元素按官方资源填写。切换模式后核对绑定关系和解析值。

## 失败恢复

`batch_edit` 顺序执行，无自动回滚。失败前成功的操作已落盘，严禁盲目重跑整段脚本。
检查 `errors`、`issues`、`potentialIssues`、`summary` 和已返回的 ID，定位受影响的操作与父级。
`C()` 报 `Copy descendant not found` 时，即使返回新 ID，相关属性仍可能保留原值。必须回读副本，定位实际子节点 ID 后补做原先失败的属性覆写（如文案、填充、样式等），并复核。
用 `batch_read` 回读现状。未拿到 ID 时，从父级子树或页面列表查找已创建项，避免重复插入。
区分已完成、部分完成和未执行的操作，只补缺失项或修正错误字段，再验证受影响范围。

## 分级验证

优先使用以下 T1–T5 顺序，按问题选择证据。前几级足以确认时跳过截图。

| 级别 | 检查 |
| --- | --- |
| T1 执行 | 检查 `errors`、`issues`、`potentialIssues`、`summary` 和显式输出，确认目标 ID |
| T2 结构 | 用 `Read`、`GetChildren` 核对数量、父子关系、顺序与属性 |
| T3 语义 | 核对变量绑定、主题模式、共享样式和实例属性 |
| T4 布局 | 必须传容器 ID，不能传 `pageId`。用 `CaptureLayout(panel, {problemsOnly: true})` 查重叠、裁切和溢出，再核对关键尺寸 |
| T5 视觉 | 仅在仍需判断视觉效果时调用 `capture_screenshot` |

严禁对 `pageId` 截图。宽或高超过 2000 的长页选分段框架，单次 `nodeIds` 合并最多 9 个关键节点。
每个修复批次通常截 1 次，最多 2 次。全部计划修复落地后才截首轮，逐张看完并一次汇总问题。
集中修完首轮发现的全部问题后才可截第二轮，禁止每改一处就截图。
截图可能命中陈旧栅格缓存。结构和几何以最新 `Read` 与 `CaptureLayout` 为准，视觉疑点单独标明。
交付时列出文件、页面、关键 ID、已验证项和未决问题，区分脚本回读与实际视觉验收。
