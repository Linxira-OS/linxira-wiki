# Agent Workspace

## Definition

An **agent workspace** is the directory an agent starts in: `--cwd` points at it, and sessions and evidence are written inside it. It is not a global scratch directory but a **fixed landing place per purpose** — one subsystem per workspace, never shared.

Linxira OS provides two fixed system workspaces:

| Workspace | Path | Purpose | Owner and entry point |
|---|---|---|---|
| `system` | `~/Linxira/system` | Help the user inspect and change the system | `linxira-config agent open system` |
| `debug` | `~/Linxira/debug` | Repair the system and diagnose crashes | `linxira-crash open`, `linxira-crash investigate <id>` |

Both are ordinary user-owned directories, not privileged landing places and not a sandbox for Zeta. Zeta (`zetacode`) runs as the current user with normal user permissions; changes that need root are authenticated by the user in a terminal.

## Responsibilities

**It owns (the convention itself)**:

- The rule that workspaces are split by purpose, store text only, and never mix evidence from two subsystems.
- The split between evidence and tool state (`.agents/skills/`, `.zeta/sessions/`).
- The two fixed paths and their owning components.

**It does not own**:

- Zeta's session format or recovery logic; `--cwd`, `--session-dir` and `.zeta/` semantics belong to Zeta.
- Snapshot or restore; that is [Workspace Guard](workspace-guard.md).
- Installing project skill trees; that is `linxira-skills` in [Agent Skills](agent-skills.md).
- Performing system changes; the `system` workspace carries sessions and text notes only, while configuration goes through controlled entry points such as [`linxira-config`](config.md).

## How to use

The component that creates the workspace provides it; users do not build the directory by hand:

```bash
linxira-config agent status --json      # list both fixed workspaces and their paths
linxira-config agent open system        # start zetacode in ~/Linxira/system (spends tokens)
linxira-config agent open debug         # delegate to linxira-crash open
linxira-crash open                      # start zetacode in ~/Linxira/debug (spends tokens)
linxira-crash investigate <id>          # start zetacode for one crash event in the debug workspace
```

Both `linxira-config agent open system` and `linxira-crash open` start an agent only when the user explicitly runs them. No background process starts Zeta automatically or spends tokens on its own.

The [Welcome](https://github.com/Linxira-OS/linxira-welcome) Home page also exposes fixed entries for both workspaces: each has an "Open folder" button and an "Open new Zeta session" button. Opening the folder ensures the directory exists and opens it in the file manager; every Zeta click opens a fresh terminal and starts a **separate** `zetacode` process and session, never reusing an existing window.

### The `system` workspace

- Fixed path `~/Linxira/system`, created and opened by `linxira-config-hub`.
- On first open it is created as a git repository with `INDEX.md` and `.gitignore` (ignoring `.agents/skills/` and `.zeta/sessions/`).
- Sessions live in `~/Linxira/system/.zeta/sessions/`.
- System-level skills stay in `/usr/share/linxira/agent/skills/` (for example `/usr/share/linxira/agent/skills/linxira-config/SKILL.md`), with the capability manifest at `/usr/share/linxira/agent/capabilities.json`; nothing writes to Zeta's user directory.

### The `debug` workspace

- Default path `~/Linxira/debug`, configurable through `[workspace].path` in `~/.config/linxira/crash-watch.toml`.
- On first use, [Crash Watch](crash-watch.md) creates it as a git repository containing `INDEX.md`, `backlog.json`, `mute.json`, `batches/`, `archive/` and `.agents/skills/diagnose-crash/SKILL.md`; each batch's `notes.md` carries `tags`/`status` frontmatter, and log excerpts plus `archive/` are documented in [Crash Watch](crash-watch.md).

| Path | Purpose |
|---|---|
| `INDEX.md` | Human-readable index |
| `backlog.json` | Machine-readable queue of pending items |
| `mute.json` | Per-program mute rules |
| `batches/` | Crash evidence by batch: `events/`, `backtrace.txt`, `logs/`, `notes.md` |
| `archive/` | Archived closed old batches (`archive/INDEX.md` plus monthly folders; logs/notes preserved) |
| `.agents/skills/` | Workspace skills, **gitignored** |
| `.zeta/sessions/` | Agent session records, **gitignored** |

The raw core dump never enters the workspace; each event keeps a `dumpRef` pointing into systemd-coredump.

## Hard rules

- **Two fixed system workspaces: `system` changes the system, `debug` repairs it.** Do not invent a third directory or mix the two.
- **Do not reuse `~/Linxira/debug` for system or configuration work.** Mixing configuration changes into the crash evidence makes the index meaningless; system work belongs in `~/Linxira/system`.
- **Do not copy another subsystem's skills in.** A workspace carries only the skills its own subsystem needs; system-level skills stay in `/usr/share/linxira/agent/skills/`, and `~/.zeta/agent/skills` is Zeta's user data, which packages must not write to.
- **Text only.** Binaries, core dumps and large dumps do not enter the workspace.
- **Never write credentials or root passwords into a workspace.** Privileged operations are authenticated by the user in a terminal.

## Difference from the workspace guard

Both concepts are called "workspace", but they are not the same thing:

| | Agent workspace | Workspace registered with the guard |
|---|---|---|
| What it is | The agent's `--cwd`, where sessions and evidence land | A directory the user works in |
| Fixed / typical paths | `~/Linxira/system`, `~/Linxira/debug` | `$HOME/Linxira-OS`, `$HOME/Projects`, `$HOME/work`, `$HOME/src` |
| Who uses it | The agent | The user |
| What it does | Stores evidence and runs sessions | Snapshotted on a timer by the same-disk guard, for recovery after accidental deletion |

The guard registers **snapshot targets**, not agent workspaces; conversely, an agent workspace is not registered with the guard. Their paths, lifetimes and purposes differ, so do not substitute one for the other. The mechanism itself is described in [Workspace Guard](workspace-guard.md).

## Privileges and runtime boundary

- Both workspaces live under `$HOME` and are owned by the user; creating, writing and reading them need no root.
- Zeta does not have a Linxira-imposed sandbox: once explicitly started by the user, it runs as the current user and can reach the network and `~/.zeta` normally.
- Crash Watch's capture service is a separate process with systemd user-service hardening; it only captures, records and notifies. After the user picks a notification action, the systemd user manager starts an independent transient unit to run `linxira-crash investigate` and `zetacode`, so Zeta does **not** inherit the capture service's network or filesystem restrictions.
- The workspace is not an escalation path. Root-requiring configuration changes go through the controlled `linxira-config` / `linxira-components` flow and are authenticated by the user in a terminal.

## Known limitations

- Neither the `system` workspace nor the `debug` workspace is registered with the workspace guard, so there are no timed snapshots; deleting one loses its evidence or notes.
- `.agents/skills/` and `.zeta/sessions/` are gitignored, so cloning or copying a workspace brings neither skills nor sessions; skills can be re-materialised, sessions are not archived with the evidence.
- The `system` workspace holds text records and sessions only; it does not replace `linxira-components` transactions, verification and rollback.
- `.zeta/sessions/` is not committed with evidence; back up the workspace's `.zeta/sessions/` separately if sessions must be kept.
- The layout belongs to each implementation (`debug`: `INDEX.md`, `backlog.json`, `mute.json`, `batches/`; `system`: `INDEX.md`). This page records the two current fixed implementations, not a generic directory contract any component may assume.

## Related

- [Config CLI](config.md) — owner of the `system` workspace and `linxira-config agent`
- [Crash Watch](crash-watch.md) — the `debug` workspace and crash notification actions
- [Agent Skills](agent-skills.md) — skill scopes, the system skill location and the `linxira-skills` CLI
- [Workspace Guard](workspace-guard.md) — snapshot and restore for user directories

## Further design

The `debug` workspace layout and triage rules are in
[`linxira-crash-watch`](https://github.com/Linxira-OS/linxira-crash-watch)
`document/crash-watch-design.md`. The `system` workspace command surface is in
the [`linxira-config-hub`](https://github.com/Linxira-OS/linxira-config-hub) `README.md`.
