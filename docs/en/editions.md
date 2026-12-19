# Editions and build strategy

This page sets out Linxira's build strategy and the promises attached to it.
The site announcement is
[Build strategy and promises](https://linxira-os.github.io/en/blog/editions-and-build-strategy/).

## Positioning

Linxira is not a distribution built from scratch. It is a **removable layer on
top of an upstream distribution**: catalog, transaction plan/confirm/receipt,
signed repository, configuration entry points, update notifications, crash
watch and welcome. Each base provides the kernel, hardware enablement and base
userland.

## Product lines and promises

- **Arch x86_64**: the current mainline and the only committed product line.
  Rolling updates, a planned monthly ISO snapshot; removing `linxira-*` returns
  you to vanilla Arch.
- **Ubuntu**: only a possible direction, not committed. There is no timeline,
  and it may not happen in the next few years. There is currently no Ubuntu
  image and no schedule; at most there is internal apt-backend / exit-semantics
  proof-of-concept work, which is not a product promise. Only after Ubuntu
  publishes a stable release whose kernel has entered 7.x will we evaluate
  whether to build a long-term support edition on its LTS.
- **Arch Linux ARM (indefinitely deferred)**: the previously planned ARM edition
  based on Arch Linux ARM for devices with special chips is indefinitely
  deferred. Linxira OS will revisit it only after NVIDIA ships its
  next-generation DGX and the project has sufficient budget. It is not released,
  has no fixed date, and is not a current product commitment. Linxira OS is not
  affiliated with or endorsed by the Arch Linux ARM project.
- **NixOS**: not a product line. Zeta already has Nix builds; use upstream Nix
  in a container or VM. We do not need to maintain a NixOS configuration.

| Line | Base | Role | Cadence | Exit | Status |
|---|---|---|---|---|---|
| Arch x86_64 | Arch Linux | Primary development machine; also inference | Rolling; planned monthly ISO snapshot | Remove `linxira-*`, return to vanilla Arch | Current mainline (only committed line) |
| Ubuntu (possible direction) | TBD: only an Ubuntu LTS after a stable release with a 7.x kernel | Uncommitted; at most internal apt-backend / exit-semantics proof of concept | No schedule | Must stay removable if ever started | Uncommitted |
| Arch Linux ARM (indefinitely deferred) | Arch Linux ARM | ARM edition for special-chip devices (shelved) | No schedule | If ever started, must stay removable | Indefinitely deferred (revisit only after NVIDIA ships its next-generation DGX and the project has sufficient budget) |

**Indefinitely deferred: Arch Linux ARM edition.** The previously planned Arch
Linux ARM edition is indefinitely deferred. Linxira OS will revisit it only
after NVIDIA ships its next-generation DGX and the project has sufficient
budget. It is not released, has no fixed date, and is not a current product
commitment. Linxira OS is not affiliated with or endorsed by the Arch Linux ARM
project; this is not an official Arch Linux ARM edition.

There is currently no Ubuntu image and no schedule; internal proof-of-concept
work does not constitute a product promise.

## Product inclusion scope

| Product | Desktop edition (Plasma/COSMIC) | Headless / minimal | WSL |
|---|---|---|---|
| Zeta | Bundled as the `linxira-zeta` suite (meta + c-bin + IDE) | Not bundled | Not bundled |
| Bio SDK | Not bundled | Not bundled | Not bundled |

Zeta follows the desktop only: the c-bin alone is on the order of 300 MiB installed
(~194 MiB compressed), and the IDE adds about 19 MiB compressed. Shipping the
suite in non-desktop images would inflate every release. Bio SDK is an
independently distributed external product and is never part of a default image.

## Ubuntu release cadence (external background)

Ubuntu has a fixed cadence of LTS and interim releases, but that is external
background only, not a Linxira schedule, and it implies no Ubuntu image plan.
Whether and when to start an Ubuntu line is undecided, and it may not happen in
the next few years. Only after Ubuntu publishes a stable release whose kernel
has entered 7.x will we evaluate whether to build a long-term support edition
on its LTS.

## China network and mirrors

- **Arch**: the best mirror coverage in China (TUNA, USTC, Aliyun and others);
  the monthly ISO is planned for GitCode / domestic object storage.
- **Ubuntu**: the official archive has Chinese mirrors (TUNA, USTC, Aliyun,
  Huawei Cloud and others); apt and ISOs can be served domestically. The
  installer will offer a domestic mirror option.
- **Chinese GPUs**: Moore Threads, Ascend and similar vendors ship drivers and
  toolchains mainly for Ubuntu.
- **DGX Spark / N1X**: NVIDIA DGX OS is based on Ubuntu 26.04 LTS ARM64, but
  image downloads may be account- or network-gated. Support is limited to a
  hardware allowlist, not generic ARM.
- **NixOS**: mirrors are unreliable in China and it is not a product entry
  point.

## Build and transaction contracts

- **catalog** is the single source of truth for software and target platforms.
  Each application maps to package targets per edition; the UI and installer do
  not hard-code package names.
- **components** keeps `plan → confirm → apply → receipt`; the execution layer
  selects a backend per edition:
  - Arch: fixed-argv `pacman`;
  - Ubuntu: fixed-argv `apt-get` / `dpkg-query`.
- **update / config-hub** select sources and update methods through edition
  adapters; the UI shares one status schema.
- **ISO**: Arch maintains its build scripts; if an Ubuntu line is ever started,
  it keeps its own build scripts but shares the selection/confirmation/receipt
  UX.

## Boundaries

1. Thin and removable: on Arch, removing every `linxira-*` package leaves a
   working vanilla Arch. If an Ubuntu line is ever started, it keeps the layer
   removable too.
2. Common software only: no sponsor bloat, no strange system-level components.
3. Conservative supply chain: AUR is off by default on Arch; unreviewed PPAs are
   off by default on Ubuntu; vendor debs are reviewed and republished in our
   signed repository; `curl | sh` is not recommended.
4. No home-grown kernel: Arch uses the official latest kernel; if an Ubuntu
   line is started, it uses HWE or vendor kernels. No v3 / CachyOS-derived
   kernel until a complete automation pipeline exists.
5. AI is optional: no agent auto-runs by default. Crash Watch performs
   zero-token triage; analysis starts only when the user clicks, stays local,
   read-only, and is never uploaded.
