# 品牌系统

Linxira OS 使用自有品牌标识，完全独立于上游发行版。

## 品牌资产

所有品牌资产存放在 `linxira-artwork` 仓库中。

### Logo 变体

| 文件 | 用途 |
|------|------|
| `linxira-logo.svg` | 主 Logo |
| `linxira-icon.svg` | 图标 (64×64) |
| `linxira-lockup.svg` | Logo + 文字组合 |

### 壁纸

深色是默认主题；壁纸保持低对比，不在图标区放亮面或文字。

| 名称 | 源文件 | KDE 主题 |
|------|--------|----------|
| Origin Deep（默认深色） | `origin-deep.svg` | `usr/share/wallpapers/LinxiraOS/` |
| Origin Glass（深色玻璃） | `origin-glass.svg` | `usr/share/wallpapers/LinxiraOS-glass/` |
| Origin Light（浅色） | `origin-light.svg` | `usr/share/wallpapers/LinxiraOS-light/` |

### 品牌色

canonical Scale L 使用以下品牌色。颜色值在代码和设计资产中统一使用大写十六进制形式。

| 颜色 | 色值 |
|------|------|
| Scale L 青绿 | `#20B8B0` |
| Scale L 珊瑚红 | `#F36F5D` |
| Scale L 墨黑 | `#0E1417` |

## 系统标识

Linxira OS 修改了以下文件以显示自有品牌：

- `/etc/os-release`
- `/etc/lsb-release`
- Calamares branding 描述符
