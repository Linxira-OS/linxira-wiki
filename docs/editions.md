# 多底座与构建策略

本页说明 Linxira 的构建路线与承诺边界。站点公告见
[构建路线与承诺](https://linxira-os.github.io/zh/blog/editions-and-build-strategy/)。

## 定位

Linxira 不是从零构建的发行版，而是**上游发行版之上的可移除层**：catalog、
事务计划/确认/回执、签名仓库、配置入口、更新提醒、崩溃监视与欢迎中心。
每种底座只负责提供内核、硬件 enablement 与基础用户态。

## 产品线与承诺

- **Arch x86_64**：当前主线，也是唯一承诺的产品线。滚动更新，计划每月一次
  ISO 快照；卸掉 `linxira-*` 就回到原生 Arch。
- **Ubuntu**：只是可能方向，尚未承诺：没有时间表，不一定近几年做。目前没有
  Ubuntu 镜像，也没有排期；最多是内部 apt 后端/可退出性概念验证，不构成
  产品承诺。只有等 Ubuntu 发布正式版、内核进入 7.x 之后，才评估是否基于其
  LTS 做长期支持版。
- **Arch Linux ARM（无限期耽搁）**：原计划基于 Arch Linux ARM 维护 ARM 版本，
  用于适配部分特殊芯片设备；现无限期搁置，仅在 NVIDIA 发布下一代 DGX 且项目具备
  相应预算后再重新评估。目前尚未发布，没有固定日期，也不是当前产品承诺。与
  Arch Linux ARM 项目无隶属或背书关系。
- **NixOS**：不作为产品线。Zeta 仓库已有 Nix 构建，容器/VM 里用上游 Nix
  即可；我们不需要维护 NixOS 配置。

| 线 | 底座 | 定位 | 更新节奏 | 退出方式 | 状态 |
|---|---|---|---|---|---|
| Arch x86_64 | Arch Linux | 主力开发机，也可推理 | 滚动；计划月度 ISO 快照 | 卸掉 `linxira-*` 回到原生 Arch | 当前主线（唯一承诺） |
| Ubuntu（可能方向） | 待定：仅考虑 Ubuntu 正式版内核进入 7.x 之后的 LTS | 未承诺；最多做内部 apt 后端/可退出性概念验证 | 无排期 | 若启动须保持层可移除 | 未承诺 |
| Arch Linux ARM（无限期耽搁） | Arch Linux ARM | 面向特殊芯片设备的 ARM 版本（已搁置） | 未定 | 若启动须保持层可移除 | 无限期耽搁（仅在 NVIDIA 发布下一代 DGX 且具备预算后重新评估） |

**无限期耽搁：Arch Linux ARM 版本。** 原计划的 Arch Linux ARM 版本
无限期搁置，仅在 NVIDIA 发布下一代 DGX 且项目具备相应预算后再重新评估。
目前尚未发布，没有固定日期，也不是当前产品承诺。Linxira OS 与
Arch Linux ARM 项目无隶属或背书关系，也不是 Arch Linux ARM 官方版本。

目前没有 Ubuntu 镜像，也没有排期；内部概念验证不构成产品承诺。

## 产品附带范围

| 产品 | 桌面版（Plasma/COSMIC） | 无桌面 / 最小 | WSL |
|---|---|---|---|
| Zeta | 预装 `linxira-zeta` 全家桶（元包 + c-bin + IDE） | 不预装 | 不预装 |
| Bio SDK | 不预装 | 不预装 | 不预装 |

Zeta 只跟桌面走：仅 `linxira-zeta-c-bin` 的安装体积就在 300 MiB 量级（压缩包约
194 MiB），IDE 再增加约 19 MiB 压缩体积。把整套放进非桌面镜像会直接抬高每个
release 的体积。Bio SDK 是独立分发的外部产品，任何默认镜像都不带。

## Ubuntu 发布节奏（外部背景）

Ubuntu 有固定的 LTS 与中间版本发布节奏，但这只是外部背景，不是 Linxira 的
排期，也不代表任何 Ubuntu 镜像计划。是否以及何时启动 Ubuntu 线尚未决定，
不一定近几年做。只有等 Ubuntu 发布正式版、内核进入 7.x 之后，才评估是否
基于其 LTS 做长期支持版。

## 中国网络与镜像

- **Arch**：国内镜像完整（TUNA、USTC、阿里云等）；月度 ISO 计划放
  GitCode / 国内对象存储。
- **Ubuntu**：官方归档有国内镜像（TUNA、USTC、阿里云、华为云等）；apt 源与
  ISO 可走国内。安装器会提供国内源选项。
- **国产 GPU**：摩尔线程、昇腾等驱动与工具链以 Ubuntu 为主。
- **DGX Spark / N1X**：NVIDIA DGX OS 基于 Ubuntu 26.04 LTS ARM64，但下载可能
  受账号/网络限制；只对白名单机型支持，不承诺通用 ARM。
- **NixOS**：镜像访问在国内不稳定，不作为产品入口。

## 构建与事务契约

- **catalog** 是软件与目标平台的唯一真相；每个应用的目标包按 edition 映射，
  不在 UI 或安装器里硬编码包名。
- **components** 保留 `plan → confirm → apply → receipt`；执行层按 edition
  选择后端：
  - Arch：固定 argv `pacman`；
  - Ubuntu：固定 argv `apt-get` / `dpkg-query`。
- **update / config-hub** 通过 edition 适配器选择源与更新方式，UI 共用同一套
  状态 schema。
- **ISO**：Arch 维护构建脚本；若未来启动 Ubuntu 线，则各自维护构建脚本，但
  共用选择/确认/回执的 UX。

## 边界

1. 薄层、可退出：Arch 卸掉 `linxira-*` 后仍是原生 Arch；若未来启动 Ubuntu
   线，同样保持层可移除。
2. 只带常用软件，不塞赞助商软件或奇怪的系统组件。
3. 默认保守的供应链：Arch 不开 AUR；Ubuntu 不开未审核 PPA；厂商 deb 审核后
   进入签名仓库；不推荐 `curl | sh`。
4. 不自建内核：Arch 用官方最新；若启动 Ubuntu 线则用 HWE/厂商内核；没有完整
   自动化流水线之前不做 v3 / CachyOS 派生内核。
5. AI 可选：默认不自动运行 agent；crash-watch 默认 0 token 分流，用户触发才
   启动，本地只读、不上传。
