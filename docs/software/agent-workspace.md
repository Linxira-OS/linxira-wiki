# Agent 工作区

## 定义

**Agent 工作区**是 agent 被启动时所在的那个目录：`--cwd` 指向它，
会话与证据都写在它里面。它不是一个全局的临时目录，而是**按用途划分**的
固定落点——一个子系统一个工作区，互不混用。

Linxira OS 固定提供两个系统工作区：

| 工作区 | 路径 | 作用 | 归属与入口 |
|---|---|---|---|
| `system` | `~/Linxira/system` | 帮助用户审查、改造系统 | `linxira-config agent open system` |
| `debug` | `~/Linxira/debug` | 修复系统与崩溃排查 | `linxira-crash open`、`linxira-crash investigate <id>` |

两者都是当前用户拥有的普通目录，不是特权落点，也不是 Zeta 的沙箱。
Zeta（`zetacode`）以当前用户身份运行，拥有正常的用户权限；需要 root 的改动
由用户在终端里亲自认证。

## 职责边界

**归它（工作区约定本身）**：

- 规定工作区按用途划分、只存文本、不混放两个子系统的证据。
- 规定哪些路径算证据、哪些算工具状态（`.agents/skills/`、`.zeta/sessions/`）。
- 明确两个固定路径及各自的归属组件。

**不归它**：

- 不定义 Zeta 的会话格式或恢复逻辑；`--cwd`、`--session-dir` 与 `.zeta/` 的语义属于 Zeta。
- 不做快照或恢复；那是 [工作区守护](workspace-guard.md)。
- 不安装项目技能树；那是 [Agent 技能](agent-skills.md) 里 `linxira-skills` 的职责。
- 不执行系统变更；`system` 工作区只承载会话与文本记录，实际配置仍通过
  [`linxira-config`](config.md) 等受控入口完成。

## 怎么用

工作区由创建它的组件给出，不需要用户手工建目录：

```bash
linxira-config agent status --json      # 列出两个固定工作区及其路径
linxira-config agent open system        # 在 ~/Linxira/system 中启动 zetacode（花 token）
linxira-config agent open debug         # 转发给 linxira-crash open
linxira-crash open                      # 在 ~/Linxira/debug 中启动 zetacode（花 token）
linxira-crash investigate <id>          # 在 debug 工作区针对某次崩溃启动 zetacode
```

`linxira-config agent open system` 与 `linxira-crash open` 都只会在用户显式执行时
启动 agent；没有常驻进程会自动拉起 Zeta，也不会自动消耗 token。

[Welcome](https://github.com/Linxira-OS/linxira-welcome) 的主页也提供这两个工作区的
固定入口：每个工作区都有「打开文件夹」与「打开新的 Zeta 会话」两个按钮。打开文件夹
会确保目录存在并在文件管理器中打开；每次点击 Zeta 按钮都会新开一个终端并启动一个
**独立的** `zetacode` 进程与会话，不复用已有窗口。

### `system` 工作区

- 路径固定为 `~/Linxira/system`，由 `linxira-config-hub` 负责创建与打开。
- 首次打开时创建为 git 仓库，写入 `INDEX.md` 与 `.gitignore`
  （忽略 `.agents/skills/` 与 `.zeta/sessions/`）。
- 会话落在 `~/Linxira/system/.zeta/sessions/`。
- 系统级技能仍在 `/usr/share/linxira/agent/skills/`（例如
  `/usr/share/linxira/agent/skills/linxira-config/SKILL.md`），能力清单在
  `/usr/share/linxira/agent/capabilities.json`；不改写到 Zeta 的用户目录。

### `debug` 工作区

- 路径默认 `~/Linxira/debug`，可通过 `~/.config/linxira/crash-watch.toml` 的
  `[workspace].path` 配置。
- 首次使用时由 [崩溃监视](crash-watch.md) 创建为 git 仓库，写入
  `INDEX.md`、`backlog.json`、`mute.json`、`batches/`、`archive/` 与
  `.agents/skills/diagnose-crash/SKILL.md`；每个批次的 `notes.md` 带 `tags`/`status`
  frontmatter，日志摘录与 `archive/` 的归档机制见 [崩溃监视](crash-watch.md)。

| 路径 | 作用 |
|---|---|
| `INDEX.md` | 人读索引 |
| `backlog.json` | 机器可读的待处理队列 |
| `mute.json` | 按程序的静音规则 |
| `batches/` | 按批次存放的崩溃证据：`events/`、`backtrace.txt`、`logs/`、`notes.md` |
| `archive/` | 已关闭旧批次的归档（`archive/INDEX.md` + 按月目录，日志/笔记保留） |
| `.agents/skills/` | 工作区技能，**gitignored** |
| `.zeta/sessions/` | agent 会话记录，**gitignored** |

core dump 本体不入工作区，只在事件里保留指向 systemd-coredump 的 `dumpRef`。

## 硬规则

- **固定两个系统工作区：`system` 改系统，`debug` 修系统。** 不顺手新建第三个目录，
  也不把两者混用。
- **不把 `~/Linxira/debug` 复用于系统与配置类工作。** 崩溃证据混入配置改动会让
  索引失去意义；系统改造应在 `~/Linxira/system` 里进行。
- **不把别的子系统的技能复制进来。** 工作区只带本子系统需要的技能；
  系统级技能留在 `/usr/share/linxira/agent/skills/`，`~/.zeta/agent/skills`
  是 Zeta 的用户数据，包不得写入。
- **只存文本。** 二进制、core dump、大体积转储不进工作区。
- **不把凭据与 root 密码写进工作区。** 需要提权的操作由用户在终端认证。

## 与工作区守护的区别

两个概念都叫「工作区」，但指的不是一回事：

| | Agent 工作区 | 工作区守护注册的工作区 |
|---|---|---|
| 是什么 | agent 的 `--cwd`，会话与证据的落点 | 用户日常干活的目录 |
| 固定路径 / 典型路径 | `~/Linxira/system`、`~/Linxira/debug` | `$HOME/Linxira-OS`、`$HOME/Projects`、`$HOME/work`、`$HOME/src` |
| 谁在用 | agent | 用户自己 |
| 做什么 | 存证据、跑会话 | 默认由同盘守护定时做快照，供误删后恢复 |

工作区守护登记的是**快照目标**，不是 agent 工作区；反过来，
agent 工作区也没有被守护注册。两者的路径、生命周期与用途都不同，不要互相代入。
守护机制本身见 [工作区守护](workspace-guard.md)。

## 权限与运行边界

- 两个工作区都在 `$HOME` 下，由用户自己拥有；创建、写入与读取都不需要 root。
- Zeta 本身没有 Linxira 加的沙箱：由用户显式启动后，它以当前用户身份运行，
  能正常访问网络与 `~/.zeta`。
- [崩溃监视](crash-watch.md)的采集服务是另一个进程，带 systemd 用户服务加固；
  它只负责捕获、记录与通知。用户点击通知动作后，由 systemd 用户管理器启动独立的
  transient unit 来运行 `linxira-crash investigate` 与 `zetacode`，因此 Zeta
  **不继承**采集服务的网络或文件系统限制。
- 工作区不是提权入口。需要 root 的配置改动走 `linxira-config` / `linxira-components`
  的受控流程，由用户在终端完成认证。

## 已知限制

- `system` 工作区与 `debug` 工作区都不注册到工作区守护，没有定时快照；误删会丢证据/记录。
- `.agents/skills/` 与 `.zeta/sessions/` 被 gitignore，克隆或复制工作区不会带来
  技能与会话；技能可重新物化，会话不随证据归档。
- `system` 工作区只保存文本记录与会话；它不代替 `linxira-components` 的事务、验证与回滚。
- `.zeta/sessions/` 不随证据提交；需要保留会话时应从工作区的 `.zeta/sessions/` 单独备份。
- 布局由各实现方决定（`debug` 的 `INDEX.md` / `backlog.json` / `mute.json` / `batches/`，
  `system` 的 `INDEX.md`），本页只记录当前两个固定实现，不是一个可被任意组件套用的通用目录规范。

## 相关

- [Config CLI](config.md) —— `system` 工作区与 `linxira-config agent` 的归属组件
- [崩溃监视](crash-watch.md) —— `debug` 工作区与崩溃通知动作
- [Agent 技能](agent-skills.md) —— 技能作用域、系统技能位置与 `linxira-skills` CLI
- [工作区守护](workspace-guard.md) —— 用户目录的快照与恢复

## 深入设计

`debug` 工作区的布局与分流规则见
[`linxira-crash-watch`](https://github.com/Linxira-OS/linxira-crash-watch)
的 `document/crash-watch-design.md`。`system` 工作区的命令面见
[`linxira-config-hub`](https://github.com/Linxira-OS/linxira-config-hub) 的 `README.md`。
