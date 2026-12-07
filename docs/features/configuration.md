# 配置参考：actions.json 全字段

**简体中文** ｜ [English](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/configuration.en.md)

> 返回 [README](https://github.com/pure-craft/dsh-actions/blob/main/README.md) ｜ 相关：场景文档（[策展散落的脚本入口](https://github.com/pure-craft/dsh-actions/blob/main/docs/scenarios/01-curate-scripts.md) / [CI 流水线](https://github.com/pure-craft/dsh-actions/blob/main/docs/scenarios/02-ci-pipeline.md) / [会话草稿本](https://github.com/pure-craft/dsh-actions/blob/main/docs/scenarios/03-session-scratchpad.md)）｜ [面板](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/panel.md) ｜ [会话层](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/session-layer.md)

Action 定义的唯一来源是独立的 `actions.json`（**JSONC**：允许注释与尾逗号），分三个完全独立的来源读取：

| 层 | 路径 | 适用 |
| --- | --- | --- |
| 全局 | `~/.dsh/actions.json`（`DSH_HOME` 可覆盖根目录） | 个人常用、跨工作区 |
| 工作区 | `<workspace>/.dsh/actions.json` | 项目共享，随仓库提交（默认选择） |
| 会话 | `<dshHome>/sessions/<projectKey>/<sessionId>/actions.json` | 仅当前会话可见，由 `actions_configure` 写入（见[会话层](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/session-layer.md)） |

每个文件必须声明 `"version": "1.0.0"`——这是枚举白名单门，不是 semver；其他取值整层降级为 `unsupported-version`。

顶层还可包含会话专用的 `folders: string[]`：它只在会话文件中有效，用来加载所列目录各自的 `.dsh/actions.json`。路径相对会话工作区（绝对路径按原样用）；未写或空数组表示没有额外目录；重复目录合并为一个来源；写在工作区或全局文件里会被忽略并报错；目录不能是工作区根，也不能再声明 `folders`。它不参与三层合并，也不会改写目录中的配置：所选目录里的 Action 保持独立身份（`folder:<相对路径>:<label>`），其 `${workspaceFolder}` 与默认 cwd 都指向该目录。完整语义见[会话层](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/session-layer.md)。

## 字段全表

| 字段 | 必备 | 含义 |
| --- | --- | --- |
| `label` | 是 | 展示名与稳定 id（`<layer>:<label>`）的基础；同一来源文件内必须唯一 |
| `command` | 是（`extends` 条目可省略，继承基定义） | Shell 命令，经 `shell -c` 按入口与审批决定的权限执行；可引用 `${input:id}` |
| `detail` | 否 | 一行描述，面板与 `actions_query` 都展示——Agent 靠它判断任务是否合用，务必写 |
| `agentVisible` | 否 | 布尔，默认 true；false 禁止 Agent 发现/执行，不影响面板显示 |
| `favorite` | 否 | UI-only 常用标记，默认 false；不随 `extends` 继承 |
| `icon` | 否 | UI-only Iconify 图标；与 `favorite` 一起从 Agent 常规投影中排除 |
| `visibility` | 否 | 已弃用但兼容：`ui` 对应 false，`all`/`agent` 对应 true；显式 `agentVisible` 优先；load 输出 warnings |
| `approval` | 否 | `never`（默认）/ `agent` / `always`——运行前的审批要求，见下文 |
| `options.cwd` | 否 | 工作目录，相对工作区根（默认工作区根） |
| `options.env` | 否 | 额外环境变量 |
| `runOptions.instanceLimit` | 否 | 最大并发实例数，≥1 钳制（默认 1） |
| `runOptions.instancePolicy` | 否 | `reuse`（默认，重复运行返回现有实例 `already-running`）/ `reject`（排他，返回 `rejected`） |
| `presentation.panel` | 否 | `new`（默认）/ `dedicated` / `append`——面板呈现档，见下文 |
| `inputs` | 否 | 声明式参数列表，见下文 |
| `extends` | 否 | 引用另一 Action id 作为基定义继承，见下文 |

## inputs（声明式参数）

只保留 `string` / `select` 两种类型。在 `command`、`options.cwd`、`options.env` 值与 `detail` 中以 `${input:id}` 引用：

| 参数字段 | 必备 | 含义 |
| --- | --- | --- |
| `id` | 是 | 标识符，以 `${input:id}` 引用 |
| `type` | 是 | `string`（自由文本）/ `select`（`options` 中选一） |
| `description` | 否 | 展示在面板表单，也帮助 Agent 取值 |
| `required` | 否 | 为 true 时，无值且无 `default` 则运行报错（`invalid-params`，列出缺失 id） |
| `default` | 否 | 未提供值时的兜底；`select` 必须落在 `options` 内 |
| `options` | `select` 必备 | 允许取值，非空 |

两条关键规则：**替换是原文替换、不加引号不转义**（值可能含空格或 shell 元字符时由作者自行加引号）；**参数参与冲突判定**——同一 Action 不同参数的运行互不冲突。运行时的取值链为 显式传参 > 配置 `default`；不存在会话级参数记忆（见[会话层](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/session-layer.md)与[面板](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/panel.md)）。

## approval（审批要求）

**Agent 发起普通运行时，DSH 会话策略优先。** 切到「完全权限 + 不询问」后，已有的 `agent`、`always` 都无需改配置：Action 直接使用会话已有权限，不弹窗，也不额外提权。

| `approval` | Agent：完全权限 + 不询问 | Agent：允许询问 | Agent：受限权限 + 不询问 | 面板手动运行 |
| --- | --- | --- | --- | --- |
| `never`（默认） | 直接运行 | 继承会话权限，不询问 | 继承会话权限，不询问 | 不额外确认 |
| `agent` | 直接运行 | 请求审批 | 不启动 | 不额外确认 |
| `always` | 直接运行 | 请求审批 | 不启动 | 需要确认 |

需要审批时，参数先求值，审批展示实际执行内容，并明确申请本次 `danger-full-access`；批准只对本次运行有效，不改变会话策略。用户拒绝时返回 `approval-declined`，不启动新实例。通过 `retryRunId` 与 `justification` 发起的提权重试仍需要单独审批。

例如，已有的发布 Action 即使配置了 `approval: "always"`，在「完全权限 + 不询问」的会话中也能由 Agent 直接启动；从面板手动点击时仍需确认。

## presentation.panel（呈现档）

决定面板 run tab 工作区里新运行与 tab 的关系（纯展示层，不影响运行语义）：

- `new`（默认）：每次运行开一个新 tab，旧运行保留为独立 tab；
- `dedicated`：该任务独占一个 tab，重跑原地替换内容（上次输出从视图丢弃，运行记录保留）；
- `append`：同 dedicated，但新输出接在历史输出下方，中间插入边界行。

面板行为细节见[面板](https://github.com/pure-craft/dsh-actions/blob/main/docs/features/panel.md)。

## extends（继承）

`extends: "<layer>:<label>"` 引用本会话可见的另一 Action 作为基定义：继承其 `command`/`options`/`inputs`/`runOptions` 等，本条写了的字段覆盖。解析规则：

- 按**来源限定的原始条目**解析：`extends: "global:build"` 始终指向全局自己的定义，不受其他来源同名条目影响；
- 链式继承（a extends b extends c）与声明顺序无关；
- 引用解析不到时条目保留标记，运行时报 `unknown-extends`。

## 独立来源与容错

所有来源完全独立；跨层同名 Action 并存，不覆盖也不隐式继承字段。复用必须显式 `extends`；仅显式继承中 `options.env` 按键、`inputs` 按 `id` 合并，但 `favorite` 不继承。同一文件重复 label 的所有条目全部排除并记录 source 错误，其他 label 照常加载；非法条目以字段级错误报告。配置检查与写入遇到重复 label 文件返回 `invalid-file`，不会静默选中某一条。

## 变量替换与生效时机

`${workspaceFolder}`、`${workspaceFolderBasename}`、`${userHome}`、`${env:NAME}`、`${input:id}`；每次运行重新求值。**保存任一 `actions.json` 即自动生效**——Host 轮询各层配置并把刷新后的目录推送到每个打开的面板，面板工具栏的刷新按钮是手动兜底。

不支持的能力：`type: process`、command 型 inputs、`dependsOn`、`problemMatcher`、平台覆盖块等。
