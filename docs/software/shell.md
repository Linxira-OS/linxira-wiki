# Shell 配置（linxira-shell）

## 为什么存在

Linxira 的 shell 体验曾经散落在 shell 各自的 dotfile 里：bash 的提示符、
fish 的补全、zsh 的插件、nushell 的环境变量各写一套，颜色和失败行为都不一致。
`linxira-shell` 把四套配置收拢成一个受审查的源仓：**同一套品牌色、同一个
Starship 提示符层、同一套备份与校验规则**，但保留每个 shell 自己的补全、
语法高亮和自动建议。

它不取代系统登录 shell，也不替用户决定用哪个 shell。默认登录 shell 仍是
`bash`；`fish` 随默认离线镜像安装；`zsh` 与 `nushell` 按需安装。

## 职责边界

**归它**：

- bash / fish / zsh / nushell 的 profile 与 Starship 主题；
- 应用脚本 `apply.sh`：只写当前用户 home，先备份，不提权；
- 主题 token：`linxira-dark` 与 `linxira-light`，颜色来自
  [品牌系统](../features/branding.md)；
- 静态校验：shell 语法、Starship TOML、Nushell 启动。

**不归它**：

- **不切换登录 shell**。`chsh` 是用户自己的动作；仓库脚本只提示，不执行。
- **不安装 shell**。安装走 [快速配置系统运行时](component-manager.md) 或
  pacman；shell 是否可用由系统决定。
- **不改系统级配置**。`/etc/skel` 与 `/etc/linxira/shell/` 由 ISO 提供；
  个人覆盖写 home。
- **不接管 Zeta 终端**。Zeta 的终端工作区使用 Nushell，是应用自己的选择；
  系统侧仍由用户选择。

## 怎么用

装好系统后，新用户的 bash / fish / zsh / nushell 配置由 `/etc/skel` 带入；
Starship 深色主题在 `/etc/linxira/shell/starship.toml`。已有用户想套用同一套
配置：

```bash
git clone https://github.com/Linxira-OS/linxira-shell.git
cd linxira-shell
./apply.sh fish linxira-dark
```

`apply.sh` 会：

1. 把公共环境写入 `~/.config/linxira/shell.sh`；
2. 把主题写入 `~/.config/linxira/starship.toml`；
3. 把对应 shell 的配置写入其标准位置；
4. 已存在的文件先复制为 `*.linxira-backup`。

可用主题：

```bash
./apply.sh fish linxira-dark
./apply.sh nushell linxira-light
```

换登录 shell 仍由用户自己执行：

```bash
chsh -s /usr/bin/fish
```

重新登录后，`echo "$SHELL"` 才会变化；只开一个新终端标签页不会改变登录 shell。

## 和 Welcome 的关系

[Welcome](welcome.md) 的「终端」页负责发现 shell 是否安装：

- 未安装时，按钮带 `--select` 打开快速配置系统运行时，安装事务留在那里；
- 已安装但不是当前登录 shell 时，按钮只把 `chsh -s ...` 复制到剪贴板；
- Welcome 不写 dotfile，也不执行 `chsh`。

## 主题

`linxira-dark` 是默认主题：深墨底、青绿主色、珊瑚端点，适合大多数终端与
编辑器。`linxira-light` 是完整的第二主题，用于亮色桌面或投影。两套主题都只
改提示符与颜色，不改 shell 行为。

主题文件是 Starship TOML，不是 Starship 的 fork；升级 Starship 不需要改
Linxira 的配置格式。

## 何时需要 root

**应用配置从不需要 root。** `apply.sh` 只写当前用户 home，不调用
`sudo`、`su`、`doas` 或 `run0`。

需要 root 的是：

- 安装 shell 或 Starship 的包事务；
- 修改系统级 `/etc/skel` 或 `/etc/linxira/shell/`（发行版/镜像职责，不是用户配置）。

## 当前状态

仓库已建立并通过 CI；ISO 已带 `/etc/skel` 配置与 `/etc/linxira/shell/starship.toml`。
独立可安装包与 Welcome 的一键“应用 Linxira 配置”仍在后续计划中；在它落地前，
按上面的 `apply.sh` 手动套用。不要把仓库脚本描述成已经存在的
`linxira-shell-config` 包。

## 深入设计

仓库：<https://github.com/Linxira-OS/linxira-shell>。本 wiki 只写职责边界与
用户入口；内部实现、版本与 CI 以仓库为准。
