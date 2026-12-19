# 崩溃监视（crash-watch）

## 为什么存在

桌面上的崩溃是**看不见的**。一个程序被信号打死，窗口直接消失；内核或服务段错误，
只在 `journalctl` 里留下几行，用户不会去看。等到有人想起去查，现场已经被重启、
日志滚屏、升级覆盖掉了。

崩溃监视解决的是「现场留存」，不是「修复」。它在崩溃发生的那一刻就把证据写成文本，
放进一个可以事后翻阅、也可以交给 agent 的目录。这一步不需要模型参与，
因此**捕获本身不花任何 token**。

抓完证据就停下。只有用户在通知里**显式选了一个动作**，才会有一个 agent 被唤起。

## 职责边界

| 负责 | 具体内容 |
|---|---|
| 捕获 | 监视 systemd-coredump 的新条目，记录崩溃的程序、信号、时间与 `dumpRef` |
| 初筛 | 判断这次崩溃是否值得进队列，抑制重复与已知噪声 |
| 写工作区 | 把文本证据写进调试工作区，维护索引与待办队列 |
| 通知 | 用 `notify-send` 发出带动作按钮的通知，把「要不要看」交给用户 |

| 不负责 | 原因 |
|---|---|
| 自动修复 | 崩溃大多需要人判断；自动改配置会把一次崩溃变成一次事故 |
| 自动唤起 agent | 捕获与诊断解耦，没有用户动作就不消耗算力，也不产生误改 |
| 拥有系统配置 | 配置的读写入口属于 `linxira-config`，崩溃监视只读它的诊断信息 |
| 保存 core dump | 转储体留在 systemd-coredump 里，工作区只保存引用（`dumpRef`） |

## 工作区

工作区默认在 `~/Linxira/debug`，可通过配置项 `[workspace].path` 更改。
它是一个 **git 仓库，且只存放文本**：索引、队列、日志摘录、命令输出。
二进制与 core dump 不进工作区，所以仓库可以放心提交、对比、回溯。

| 路径 | 作用 |
|---|---|
| `INDEX.md` | 人读的崩溃索引，按时间排列，指向各批次的证据 |
| `backlog.json` | 机器可读的待处理队列 |
| `mute.json` | 按程序的静音规则 |
| `batches/<日期>-<程序>/` | 按程序归并的活动批次：`events/*.json`、`backtrace.txt`、`logs/`、`notes.md` |
| `batches/.../logs/journal-<id>.txt` | 崩溃时间窗口内的 journal 摘录（纯文本，头里带 tags 与窗口） |
| `batches/.../logs/pacman-<id>.txt` | 同一时间窗口内 `/var/log/pacman.log` 的改动摘录（纯文本，带 tags） |
| `batches/.../notes.md` | agent 结论，YAML frontmatter 带 `tags` / `status` |
| `archive/<YYYY-MM>/<批次>/` | 周期归档后的已关闭批次（日志、笔记、backtrace 原样保留） |
| `archive/INDEX.md` | 归档索引：批次、事件、日志路径与 tags、notes tags |
| `.agents/skills/<name>/SKILL.md` | 工作区自带的技能，`gitignored`（属工具，不是证据） |
| `.zeta/sessions/` | agent 会话记录，`gitignored`（属工具状态，不是崩溃证据） |

`gitignore` 掉 `.agents/skills/` 与 `.zeta/sessions/` 是有意为之：技能和会话
是工具状态，不属于「这次崩溃发生了什么」的记录。工作区第一次被创建时会执行
`git init`，并补齐 `INDEX.md`、`backlog.json`、`mute.json`、`archive/INDEX.md`
与 `.gitignore`。

配置文件是 `~/.config/linxira/crash-watch.toml`：

```toml
[workspace]
path = "~/Linxira/debug"

[triage]
timeout          = "6h"
repeat_threshold = 3

[escalate]
driver_related = true

[logs]
before = "15m"          # 崩溃前日志窗口
after  = "2m"           # 崩溃后日志窗口

[archive]
enabled = true          # 守护进程周期归档
after   = "30d"         # 已关闭且不在 backlog 的批次保留多久后归档

[lane.unattended]
enabled  = false
schedule = "04:00"
tools    = "read,grep,glob,lsp"
```

## 怎么用

后台捕获由用户服务 `linxira-crash-watch.service` 承担，preset 在首次登录时启用；
它运行 `linxira-crash daemon --interval 60`。日常操作都在同一个 CLI 里：

```bash
linxira-crash status                    # 工作区、超时、无人值守开关、事件计数
linxira-crash list --state pending      # 按状态列出事件
linxira-crash pin <id>                  # 只进 backlog，0 token
linxira-crash ignore <id>               # 忽略，可加 --reason
linxira-crash restore <id>              # 撤销分流，回到 pending
linxira-crash mute <program>            # 按程序静音（--list / --off <program>）
linxira-crash investigate <id>          # 启动 zetacode（会花 token）
linxira-crash investigate <id> --dry-run # 只打印将要执行的命令
linxira-crash open                      # 在 debug 工作区直接启动 zetacode（会花 token）
linxira-crash open --dry-run            # 只打印将要执行的命令
linxira-crash batch                     # 用一个会话统一处理 backlog 中积攒的崩溃（花 token）
linxira-crash batch --dry-run           # 只生成清单并打印命令
linxira-crash resolve <id>              # agent 修复后结案并移出 backlog（0 token）
linxira-crash archive [--dry-run]       # 把已关闭且超过保留期的批次移入 archive/（0 token）
linxira-crash ensure                    # 确保 debug 工作区存在并打印路径（0 token）
```

应用菜单的「Linxira Crash Watch」执行 `linxira-crash status`。`status`、`list`、
`pin`、`ignore`、`restore`、`mute`、`resolve`、`archive`、`ensure` 都不花 token，
也可以离线使用；只有 `investigate`、`batch` 与 `open` 会启动 agent。
在 TTY 中（例如从 Welcome 打开的终端）这三条命令直接在**当前终端** `exec zetacode`，
不会嵌套打开第二个终端；从通知触发的非 TTY 调用仍由 `plan_lane` 包装终端。

## 三条 lane

崩溃监视不自己写 agent 的调用逻辑，而是把三种入口固定成三条 lane。
三条 lane 都以同一个工作区为 `--cwd`，区别只在于会话形态与工具权限。
通知动作、`linxira-crash investigate` / `open` / `batch` 走的都是交互 lane；
另外两条是固定的命令形状，需要时手动执行：

| lane | 命令 | 用途 |
|---|---|---|
| 交互 | `zetacode --cwd <ws> --session-dir <ws>/.zeta/sessions "<PROMPT> @<evidence>"` | 用户在场，边看边问；会话落在工作区里，可续 |
| 批处理 | `zetacode --cwd <ws> -p "<PROMPT>"` | 打印模式，一次给目标，跑完即止，用于成批整理证据 |
| 无人值守 | `zetacode --cwd <ws> -p --tools=read,grep,glob,lsp "<PROMPT>"` | 无人值守形状，工具集**只读**：读、搜、glob、LSP 查询 |

crash-watch 源码里的批处理 lane 写的是 `--goal`，但当前 Zetacode CLI 没有这个开关；
本页因此给出可用的 `-p` 打印模式。无人值守 lane 默认关闭，由 `[lane.unattended].enabled` 控制；即便开启，它的
`--tools` 也只给 `read`、`grep`、`glob`、`lsp`，没有编辑与执行——产物是结论，不是补丁。
当前版本没有调度器会自己启动这条 lane：通知和 `investigate` / `open` / `batch` 走的都是交互 lane。
`schedule` 键会被读取，但不会触发运行。

## 技能

工作区里随崩溃监视一起物化的技能只有一个：`diagnose-crash`，
落在 `<ws>/.agents/skills/diagnose-crash/SKILL.md`。它是这个子系统的诊断流程说明，
内容随 crash-watch 的版本一起发布，不由用户手写。

当前版本**不再**把 `linxira-config` 技能复制进工作区。
系统级技能留在系统位置，工作区只放与这个子系统相关的那一个：

- 系统技能：`/usr/share/linxira/agent/skills/<name>/SKILL.md`
  （目前只有 `linxira-config`，由 `linxira-config-hub` 的 PKGBUILD 安装）
- 配套清单：`/usr/share/linxira/agent/capabilities.json`

技能的作用域、安装方式与 `linxira-skills` CLI 见 [Agent 技能](agent-skills.md)。
工作区本身是什么、为什么按子系统划分见 [Agent 工作区](agent-workspace.md)。

## 交互

通知用 `notify-send` 发出，带五个固定动作：

| 动作 | 行为 |
|---|---|
| **立即解决**（`investigate`） | 直接在 debug 工作区启动一个 Zeta 会话处理当前崩溃 |
| **积攒**（`pin`） | 只把当前崩溃加入 `backlog.json`，0 token，不启动 agent |
| **统一处理**（`batch`） | 先把当前崩溃积攒起来，再对全部 backlog 项启动**一个** Zeta 会话 |
| **复制提示词**（`copy`） | 复制可粘贴到终端的 `zetacode` 命令 |
| **静音**（`mute`） | 按程序静音后续通知 |

**在用户点下按钮之前，什么都不会运行**——没有后台 agent，没有预先写好的补丁。

KDE Plasma 会为五个动作渲染按钮。COSMIC 当前版本能收到动作回调，但通知卡片
不渲染动作按钮；点击整条通知会触发第一个动作（「立即解决」），其余动作可通过
`linxira-crash` CLI（`batch`、`resolve`、`copy` 等）使用。

通知触发的 `investigate` / `batch` 通过 systemd 用户管理器启动独立的 transient unit，
不继承采集服务单元的限制；`zetacode` 以当前用户身份运行，每次启动都是独立的进程与会话。

静音是**按程序**的：`mute.json` 里记录的是程序名，不是这次崩溃。
一个已知会崩的第三方程序被静音后，它的新崩溃不再弹通知，
但记录仍按策略写入工作区，需要时还能翻出来。

## 日志截取、笔记与定期归档

- **日志截取是强制的**：每个事件创建时都按时间窗口（默认崩溃前 15 分钟、后 2 分钟）
  采集 `journalctl` 输出与 `/var/log/pacman.log` 摘录，写入批次目录的
  `logs/journal-<id>.txt` 和 `logs/pacman-<id>.txt`；即使来源为空或无权限，
  也会写出带元数据头的文件说明原因。
- **用 tags 记录，不用「有没有日志」布尔值**：事件 JSON 的 `logs[]` 每项包含
  `source`、工作区相对 `path`、`tags`、`since`、`until`。例如 journal 条目带
  `journal,time-window,severity:*,exe:*`，pacman 条目带 `pacman,changes,time-window,...`。
  这样可以在多个崩溃之间按同一时间段的变化关联连续问题（例如一次升级/配置改动）。
- **agent 的 markdown 必须带归档意识**：`diagnose-crash` 技能要求 agent 读取全部
  `logs[]` 与 `backtrace.txt`，跨批次比较时间窗口与 tags，把事实、证据路径/tags、原因与
  修复建议写入批次的 `notes.md`（YAML frontmatter 含 `tags` 与 `status: open|resolved`）。
- **结案**：修复后 agent 运行 `linxira-crash resolve <id>`，事件变为 `investigated`、
  移出 `backlog.json`。也可手动 `linxira-crash resolve`。
- **周期归档**：守护进程检查 `[archive]` 配置；当批次内所有事件都处于终态
  （`ignored` / `investigated`）、不在 backlog 且最新事件早于保留期（默认 30 天）时，
  把整个批次移动到 `archive/<YYYY-MM>/<批次>/`，同步改写事件 `logs[].path`，
  并重建 `archive/INDEX.md`。也可手动运行 `linxira-crash archive [--dry-run]`。
  归档只移动、不删除任何日志、笔记、backtrace 或批次文件。
- 没有 `notes.md` 时，首次写证据会创建带 `tags: []` / `status: open` 的 frontmatter
  模板，之后不覆盖既有内容；已有工作区里未被本地修改的旧版内置技能会在下次打开时刷新为
  带日志/归档意识的新版。

## 何时需要 root

**从不需要。** 捕获端是**无特权用户服务**：`NoNewPrivileges`、`ProtectSystem=strict`
（系统路径只读）、`RestrictAddressFamilies=AF_UNIX`（无网络），用户 home 可写，
用于首次创建 `~/Linxira` 工作区与 `~/.local/state/linxira-crash-watch`。

- `linxira-crash` 的全部子命令都以当前用户运行；`investigate` / `batch` / `open` 也是以当前用户
  启动 `zetacode`，工作区在用户主目录里。
- Zeta 本身没有 Linxira 加的沙箱。通过通知动作触发时，采集服务向 systemd 用户管理器
  申请一个独立的 transient unit 来运行 `linxira-crash investigate` / `batch` 与 `zetacode`，
  agent 不继承采集服务单元的限制，能以普通用户身份访问网络与 `~/.zeta`。
- 原始 core dump 留在 `systemd-coredump` 的存储里，工作区只保存引用；抓取不需要读
  root 文件。完整系统 journal 由普通用户读取时通常需要加入 `systemd-journal` 组；
  没有权限时日志文件仍会写出头部与空内容说明。
- 没有任何上传：分析纯本地，不联网、不自动向上游报 bug。

## 已知限制

- 只捕获 `systemd-coredump` 的新条目；没有经过 coredump 的崩溃（例如被 OOM killer
  直接杀掉的进程）不会出现在队列里。
- 通知依赖 `notify-send`；没有通知守护进程时通知退化为空操作，捕获与分流照常进行。
- 静音按程序名记录在 `mute.json`，不是按单次崩溃；被静音的后续崩溃仍按策略写入工作区。
- 自动分流只在超时后改变状态，永不唤醒 agent；每条决策可用 `restore` 撤销。
- 无人值守 lane 不会自动运行（见上），`schedule` 目前只是配置字段。
- 工作区只存文本；core dump 本体不会被复制进来，事后复查需要 `dumpRef` 指向的原始转储仍在。
- `.agents/skills/` 与 `.zeta/sessions/` 被 gitignore；会话记录不随崩溃证据一起提交。
- 日志窗口是崩溃时间点附近的一段截取（默认 15m/2m），不是全量 journal；
  归档目录月份按归档执行时间生成，批次名保留原始崩溃日期。
- 归档只覆盖“全部事件已终态、已移出 backlog、超过保留期”的批次；仍有 pending/pinned
  或 backlog 引用的批次不会被移走。

## 深入设计

崩溃分类、队列推进、批次布局与 `dumpRef` 的解析规则见
[crash-watch-design.md](https://github.com/Linxira-OS/linxira-crash-watch/blob/main/document/crash-watch-design.md)。

| 项目 | 仓库 |
|---|---|
| 崩溃监视 | [`linxira-crash-watch`](https://github.com/Linxira-OS/linxira-crash-watch) |
