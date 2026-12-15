# 项目总览

本 wiki 讨论**每个项目的大体设计流程**：为什么存在、职责边界、何时用哪个、权限模型。
具体项目的内部设计、数据结构与实现决策不在本 wiki，在各项目自己仓库的 `document/` 目录。

## 产品附带策略

镜像带什么，由**安装范围**决定，不由用户是否勾选某个软件分类决定：

| 产品 | 桌面 ISO（Plasma / COSMIC） | 无桌面 ISO（完整 / 最小） | WSL | 分发方式 |
|---|---|---|---|---|
| Zeta | **预装** `linxira-zeta` 全家桶：元包 + `linxira-zeta-c-bin` + `linxira-zeta-ide` | 不预装 | 不预装 | 桌面镜像内置；其他场景可用 npm `@linxiraos/zeta` |
| Bio SDK | 不预装 | 不预装 | 不预装 | Bioconda / PyPI / GitHub Releases，按上游文档自行安装 |

Zeta 只跟桌面走。`linxira-zeta` 是依赖型元包，真正占体积的是 `linxira-zeta-c-bin`
（`zetacode`）与 `linxira-zeta-ide`（`zetaide`）：仅 c-bin 的安装体积就在
**300 MiB 量级**（压缩包约 194 MiB），IDE 再增加约 19 MiB 压缩体积。把它放进所有
镜像会让每个 release 直接膨胀，因此服务器/最小安装和 WSL 明确排除 Zeta。

Bio SDK 是独立演进的生物信息学产品，任何默认镜像都不带；它不因“科学计算”或
“生物信息”分类被自动选中。需要时按上游仓库的 Bioconda、PyPI 或 GitHub Release
说明安装。

!!! note "策略与当前发布物"
    本页描述构建策略。当前已发布镜像如果早于该策略，附带状态以下载页和发布说明为准；
    下一次桌面镜像按此策略构建。

本页是全表。日常只需要记住几个直接面向用户的入口：

- [Config CLI](config.md) —— 改设置、查网络与 SSH、镜像源、守护的启用入口
- [Shell 配置](shell.md) —— bash / fish / zsh / nushell 的受审查 profile 与 Starship 主题
- [Components](components.md) —— 装软件与一切需要 root 的事务
- [Welcome](welcome.md) —— 首次启动与状态入口
- [更新助手](update.md) —— 检查与应用系统更新、托盘提醒、快照一体化的更新侧
- [恢复诊断](recovery.md) —— 系统出问题时先取只读证据
- [崩溃监视](crash-watch.md) —— 捕获崩溃现场、写文本证据，用户选动作后才唤起 agent
- [工作区守护](workspace-guard.md) —— 跨项目机制，防 agent 误删工作区

## 用户软件索引

| 分组 | 页面 |
|---|---|
| 系统入口 | [Config CLI](config.md)、[Shell 配置](shell.md)、[Components](components.md)、[Welcome](welcome.md)、[更新助手](update.md)、[恢复诊断](recovery.md)、[崩溃监视](crash-watch.md)、[工作区守护](workspace-guard.md) |
| 软件管理 | [Package Center](package-center.md)、[Component Manager](component-manager.md)、[Completion Agent](completion-agent.md)、[Gaming Manager](gaming-manager.md) |
| 硬件与内核 | [HWD Detector](hwd-detector.md)、[Hardware Driver Manager](hardware-driver-manager.md)、[Kernel Manager](kernel-manager.md) |
| 数据与签名 | [Catalog](catalog.md)、[Keyring](keyring.md) |
| 平台与 Agent | [WSL 发行版](wsl.md)、[Agent 工作区](agent-workspace.md)、[Agent 技能](agent-skills.md) |
| 外部产品 | [Zeta](zeta.md)、[Bio SDK](bio-sdk.md)（文档以各自仓库为准，本 wiki 只保留入口页） |

构建/发布仓库（`packages`、`linxira-packages`、`linxira-iso-direct`）与品牌资产不是终端用户软件，不单列使用页；品牌资产见 [品牌系统](../features/branding.md)。Zeta 与 Bio SDK 属外部产品，本 wiki 只保留入口页并指向其仓库与 GitHub Wiki 里的权威文档，不在此复制它们的安装与用法。

## 全表

下表的 `owner`、`owns` 与 `lifecycle` 来自 `linxira-os/governance/repositories.yaml`，
本包内的 `ai/manifest.json` 由该文件生成，不手工维护。

| 仓库 | owner | owns | lifecycle |
|---|---|---|---|
| [`linxira-os`](https://github.com/Linxira-OS/linxira-os) | Linxira-OS | product-architecture、repository-governance、support-matrix、release-manifests | active |
| [`linxira-iso-direct`](https://github.com/Linxira-OS/linxira-iso-direct) | Linxira-OS | live-profile、installer-configuration、target-manifests、iso-build | active |
| [`packages`](https://github.com/Linxira-OS/packages) | Linxira-OS | pkgbuilds、package-ci、signed-repository-publication | active |
| [`linxira-packages`](https://github.com/Linxira-OS/linxira-packages) | Linxira-OS | package-repository-hosting、repository-metadata | active |
| [`linxira-keys`](https://github.com/Linxira-OS/linxira-keys) | Linxira-OS | signing-keys、keyring-distribution | active |
| [`linxira-catalog`](https://github.com/Linxira-OS/linxira-catalog) | Linxira-OS | catalog-schema、applications、capabilities、presets、desktop-metadata | active |
| [`linxira-components`](https://github.com/Linxira-OS/linxira-components) | Linxira-OS | transaction-planning、confirmation、privileged-apply、receipts | active |
| [`linxira-package-center`](https://github.com/Linxira-OS/linxira-package-center) | Linxira-OS | package-center-ui、installed-state-presentation | active |
| [`linxira-component-manager`](https://github.com/Linxira-OS/linxira-component-manager) | Linxira-OS | component-manager-ui、capability-state-presentation | active |
| [`linxira-gaming-manager`](https://github.com/Linxira-OS/linxira-gaming-manager) | Linxira-OS | gaming-library、compatibility-launch、user-backup | active |
| [`linxira-update`](https://github.com/Linxira-OS/linxira-update) | Linxira-OS | system-update、update-status、update-tray | active |
| [`linxira-completion-agent`](https://github.com/Linxira-OS/linxira-completion-agent) | Linxira-OS | first-online-plan-presentation、completion-state、transaction-delegation | active |
| [`linxira-hwd-detector`](https://github.com/Linxira-OS/linxira-hwd-detector) | Linxira-OS | read-only-hardware-detection、hardware-fact-contract | active |
| [`linxira-hardware-driver-manager`](https://github.com/Linxira-OS/linxira-hardware-driver-manager) | Linxira-OS | driver-policy-ui、kernel-dkms-report、driver-plan | active |
| [`linxira-kernel-manager`](https://github.com/Linxira-OS/linxira-kernel-manager) | Linxira-OS | kernel-policy-ui、boot-state-report、kernel-plan | active |
| [`linxira-recovery-diagnostics`](https://github.com/Linxira-OS/linxira-recovery-diagnostics) | Linxira-OS | recovery-readiness、repair-plan、private-support-bundle | active |
| [`linxira-crash-watch`](https://github.com/Linxira-OS/linxira-crash-watch) | Linxira-OS | crash-diagnosis、crash-window、debug-workspace | active |
| [`linxira-welcome`](https://github.com/Linxira-OS/linxira-welcome) | Linxira-OS | welcome-status、lifecycle-guidance、fixed-tool-routing | active |
| [`linxira-config-hub`](https://github.com/Linxira-OS/linxira-config-hub) | Linxira-OS | linxira-cli、diagnostics、runtime-adapters、source-adapters、ssh-network-plans | active |
| [`linxira-shell`](https://github.com/Linxira-OS/linxira-shell) | Linxira-OS | shell-profiles、starship-themes、terminal-color-schemes | active |
| [`linxira-artwork`](https://github.com/Linxira-OS/linxira-artwork) | Linxira-OS | brand-assets、terminal-artwork、visual-policy | active |
| [`linxira-plymouth-theme`](https://github.com/Linxira-OS/linxira-plymouth-theme) | Linxira-OS | plymouth-boot-theme | active |
| [`linxira-hooks`](https://github.com/Linxira-OS/linxira-hooks) | Linxira-OS | pacman-hooks、reboot-state | review-required |
| [`linxira-wiki`](https://github.com/Linxira-OS/linxira-wiki) | Linxira-OS | user-documentation | active |
| [`Linxira-OS.github.io`](https://github.com/Linxira-OS/Linxira-OS.github.io) | Linxira-OS | public-website、publication-endpoint | active |
| [`linxira-wsl`](https://github.com/Linxira-OS/linxira-wsl) | Linxira-OS | wsl-distribution-image、wsl-rootfs-build | active |
| [`linxira-hello`](https://github.com/Linxira-OS/linxira-hello) | Linxira-OS（回退） | — | deprecated |
| [`linxira-iso`](https://github.com/Linxira-OS/linxira-iso) | Linxira-OS（回退） | — | deprecated |
| [`extendai-lab-cli`](https://github.com/BOHUYESHAN-APB/extendai-lab-cli) | BOHUYESHAN-APB | extendai-cli | deprecated |
| [`extendai-lab-Studio`](https://github.com/BOHUYESHAN-APB/extendai-lab-Studio) | BOHUYESHAN-APB | extendai-studio | deprecated |
| [`linxira-pulse`](https://github.com/BOHUYESHAN-APB/linxira-pulse) | BOHUYESHAN-APB | ai-assistant | deprecated |
| [`linxira-skills`](https://github.com/Linxira-OS/linxira-skills) | Linxira-OS | skill-platform | independent |
| [`linxira-bio-sdk`](https://github.com/Linxira-OS/linxira-bio-sdk) | Linxira-OS | bio-sdk | independent |
| [`linxira-knowledge-base`](https://github.com/Linxira-OS/linxira-knowledge-base) | Linxira-OS | knowledge-base | independent |
| [`linxira-zeta`](https://github.com/Linxira-OS/linxira-zeta) | Linxira-OS | zeta | independent |
| [`TSP-sdk`](https://github.com/Linxira-OS/TSP-sdk) | Linxira-OS | tsp-sdk | independent |

已删除仓库不在本表，原因见 registry 文末注释。

## 怎么读 lifecycle

- **active** —— 在维护，功能承诺有效。
- **review-required** —— 归属待复核。`linxira-hooks` 是当前唯一一个。
- **independent** —— 自有节奏，不随系统发布走。
- **paused** —— 归档暂停：仓库在 GitHub 上只读，仅为防误触；取消归档即可继续改，随时能重新激活。
- **deprecated** —— 已被取代，由 Zeta 承担，不再维护；不要在新工作里使用。
- **deleted** —— 终态：仓库已在 GitHub 删除，内容并入 iso skel/artwork，不重建。

## 怎么读这张表

一个能力只有一个拥有者。看到两个仓库都「管」同一件事时，以 `owns` 为准：
`linxira-config-hub` 拥有诊断与设置入口，`linxira-components` 拥有事务与提权执行。
UI 项目（`linxira-package-center`、`linxira-component-manager`）不重新实现提权逻辑。

## 何时需要 root

本页的表本身不需要任何授权。`linxira-wiki` 全部子命令都是只读免 root 的：

```bash
linxira-wiki show ownership
linxira-wiki manifest
```

## 深入设计

各项目的内部设计见其仓库的 `document/` 目录。归属数据的源头是
[`linxira-os/governance/repositories.yaml`](https://github.com/Linxira-OS/linxira-os/blob/master/governance/repositories.yaml)。
