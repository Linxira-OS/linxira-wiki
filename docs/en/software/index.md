# Software

This is the index of Linxira-specific software. Each page describes one program: why it exists, what it owns, what it deliberately does not own, and when you should reach for it.

Pages are grouped by the workflow you are in, not by repository name.

!!! warning "Under construction"
    Some pages below are still being written. If a page is empty or missing detail, the Chinese wiki and the project's own `document/` directory remain authoritative.

## System entry

The programs you meet first, from first boot onward.

| Page | What it is |
|---|---|
| [Welcome](welcome.md) | The fixed entry screen: reads catalog and installation receipts, shows workstation state, launches a whitelisted set of tools |
| [Shell profiles](shell.md) | Reviewed bash / fish / zsh / nushell profiles and Starship themes |
| [Completion Agent](completion-agent.md) | Presents the plan for finishing setup on first online start, and delegates the actual transactions |
| [Gaming Manager](gaming-manager.md) | Game library, compatibility launching and per-user backup |

## Software management

Everything that installs, removes or updates software goes through one transaction shape.

| Page | What it is |
|---|---|
| [Components](components.md) | The transaction engine: planning, confirmation, privileged apply and receipts — the only owner of root-level change |
| [Package Center](package-center.md) | Installed-state presentation for packages |
| [Component Manager](component-manager.md) | Capability-state presentation for components and software stacks |
| [Update](update.md) | Background update checks, tray notifications and the snapshot-integrated update flow |

## Hardware and kernel

Read-only detection first, then policy and plans.

| Page | What it is |
|---|---|
| [HWD Detector](hwd-detector.md) | Read-only hardware detection and the hardware fact contract |
| [Hardware Driver Manager](hardware-driver-manager.md) | Driver policy UI, DKMS report and driver plans |
| [Kernel Manager](kernel-manager.md) | Kernel policy UI, boot-state report and kernel plans |

## Data and signing

| Page | What it is |
|---|---|
| [Catalog](catalog.md) | The versioned, reviewed metadata source for software, categories and workstation presets |
| [Keyring](keyring.md) | Signing keys and keyring distribution for Linxira packages |

## Platform and diagnostics

| Page | What it is |
|---|---|
| [Config](config.md) | `linxira-config`: settings, mirrors, environment, software stacks, SSH, firewall, remote desktop, virtualization and diagnostics |
| [Recovery](recovery.md) | Read-only evidence collection first, then a repair plan behind explicit authorisation |
| [Crash Watch](crash-watch.md) | Captures crash evidence as text before anything is restarted, and only invokes an agent after you choose an action |
| [Workspace Guard](workspace-guard.md) | Independent root snapshots of user workspaces, so an accidental `rm -rf` is recoverable |
| [Agent Workspace](agent-workspace.md) | The per-subsystem directory an agent starts in, holding sessions and evidence |
| [Agent Skills](agent-skills.md) | Scoped `SKILL.md` context that teaches an agent how a subsystem works |
| [WSL](wsl.md) | The Linxira toolchain as a WSL2 rootfs distribution, without kernel, firmware or bootloader |

## Product inclusion policy

What an image carries is decided by the **installation scope**, not by whether a
user selects a software category:

| Product | Desktop ISO (Plasma / COSMIC) | Headless ISO (full / minimal) | WSL | Distribution |
|---|---|---|---|---|
| Zeta | **Bundled** as the `linxira-zeta` suite: meta package + `linxira-zeta-c-bin` + `linxira-zeta-ide` | Not bundled | Not bundled | Built into the desktop image; elsewhere install npm `@linxiraos/zeta` |
| Bio SDK | Not bundled | Not bundled | Not bundled | Install from Bioconda / PyPI / GitHub Releases |

Zeta follows the desktop only. `linxira-zeta` is a dependency-only meta package;
the real weight is `linxira-zeta-c-bin` (`zetacode`) and `linxira-zeta-ide`
(`zetaide`). The c-bin alone is on the order of **300 MiB installed** (~194 MiB
compressed), and the IDE adds about 19 MiB compressed. Shipping it in every
image would inflate every release, so server/minimal installs and WSL explicitly
exclude Zeta.

Bio SDK is an independently distributed bioinformatics product. No default image
carries it, and it is never auto-selected by the scientific or bioinformatics
categories. Install it from the upstream Bioconda, PyPI or GitHub Release
instructions when needed.

!!! note "Policy versus current release"
    This page describes the build policy. If an already-published image predates
    it, the download page and release notes remain authoritative; the next
    desktop image is built with this policy.

## External products

Zeta and Linxira Bio SDK are external products, not Linxira OS system components. Each page here is an entry point: it states what the product is and where its authoritative documentation lives, then sends you there. The wiki does not carry their usage docs — both products ship and evolve their documentation on their own schedule, so a command reference copied here would only go stale.

| Product | Status |
|---|---|
| Zeta | External product — [entry page](zeta.md); the authoritative runtime docs live in its own repository |
| Bio SDK | External product — [entry page](bio-sdk.md); the authoritative usage docs live in its GitHub Wiki |

## Project overview

The [ownership and lifecycle](#ownership-and-lifecycle) table below is the full repository map. In daily use you only need a few user-facing entry points:

- [Config](config.md) — change settings, inspect network and SSH, mirrors; the enablement entry point for daemons
- [Shell profiles](shell.md) — reviewed bash / fish / zsh / nushell profiles and Starship themes
- [Components](components.md) — install software and every transaction that needs root
- [Welcome](welcome.md) — first start and the status entry point
- [Update](update.md) — check for and apply system updates, tray notifications, the snapshot-integrated update side
- [Recovery](recovery.md) — collect read-only evidence first when the system misbehaves
- [Crash Watch](crash-watch.md) — capture a crash scene as text evidence and only invoke an agent after you choose an action
- [Workspace Guard](workspace-guard.md) — a cross-project mechanism that survives an agent deleting a workspace by mistake

Build and release repositories (`packages`, `linxira-packages`, `linxira-iso-direct`) and brand assets are not end-user software, so they have no usage page of their own; brand assets are covered by the [branding system](../features/branding.md).

## Ownership and lifecycle

The `owner`, `owns` and `lifecycle` columns below come from `linxira-os/governance/repositories.yaml`. The `ai/manifest.json` in this package is generated from that file and is not maintained by hand.

| Repository | owner | owns | lifecycle |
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
| [`linxira-hello`](https://github.com/Linxira-OS/linxira-hello) | Linxira-OS (fallback) | — | deprecated |
| [`linxira-iso`](https://github.com/Linxira-OS/linxira-iso) | Linxira-OS (fallback) | — | deprecated |
| [`extendai-lab-cli`](https://github.com/BOHUYESHAN-APB/extendai-lab-cli) | BOHUYESHAN-APB | extendai-cli | deprecated |
| [`extendai-lab-Studio`](https://github.com/BOHUYESHAN-APB/extendai-lab-Studio) | BOHUYESHAN-APB | extendai-studio | deprecated |
| [`linxira-pulse`](https://github.com/BOHUYESHAN-APB/linxira-pulse) | BOHUYESHAN-APB | ai-assistant | deprecated |
| [`linxira-skills`](https://github.com/Linxira-OS/linxira-skills) | Linxira-OS | skill-platform | independent |
| [`linxira-bio-sdk`](https://github.com/Linxira-OS/linxira-bio-sdk) | Linxira-OS | bio-sdk | independent |
| [`linxira-knowledge-base`](https://github.com/Linxira-OS/linxira-knowledge-base) | Linxira-OS | knowledge-base | independent |
| [`linxira-zeta`](https://github.com/Linxira-OS/linxira-zeta) | Linxira-OS | zeta | independent |
| [`TSP-sdk`](https://github.com/Linxira-OS/TSP-sdk) | Linxira-OS | tsp-sdk | independent |

Deleted repositories are not listed here; the reasons are in the comments at the end of the registry.

### Reading lifecycle

- **active** — maintained, and the feature commitments hold.
- **review-required** — the ownership is being re-checked. `linxira-hooks` is currently the only one.
- **independent** — has its own cadence and does not follow the system release.
- **paused** — archived and paused: the repository is read-only on GitHub, only to prevent accidental edits. Unarchive it to keep working; it can be reactivated at any time. Paused never means abandoned.
- **deprecated** — superseded and taken over by Zeta; no longer maintained. Do not use it in new work.
- **deleted** — terminal state: the repository is gone from GitHub, its content was merged into the iso skel/artwork, and it is not recreated.

### Who owns what

One capability has exactly one owner. When two repositories appear to own the same thing, `owns` decides: `linxira-config-hub` owns the settings and diagnostics entry points, and `linxira-components` owns transactions and the privileged apply. The UI projects (`linxira-package-center`, `linxira-component-manager`) do not re-implement escalation — see [Config](config.md) and [Components](components.md).

### Root access

The table itself needs no authorisation. Every `linxira-wiki` subcommand is read-only and needs no root:

```bash
linxira-wiki show ownership
linxira-wiki manifest
```

### Further design

The internal design of each project lives in that repository's `document/` directory, not here. The source of the ownership data is [`linxira-os/governance/repositories.yaml`](https://github.com/Linxira-OS/linxira-os/blob/master/governance/repositories.yaml); `ai/manifest.json` in this package is generated from that file and is never hand-edited.

---

Back to the [wiki home](../index.md) · [English features](../features/architecture.md)
