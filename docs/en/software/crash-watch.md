# Crash Watch (`crash-watch`)

## Why it exists

Desktop crashes are **invisible**. A program killed by a signal simply loses its window; a kernel or service that segfaults leaves a few lines in `journalctl` that nobody reads. By the time someone thinks to look, the scene has been overwritten by reboots, log rotation and upgrades.

Crash Watch is about **preserving the scene**, not repairing it. The moment a crash happens it writes the evidence as text into a directory that can be browsed later and handed to an agent. No model is involved in that step, so **capture itself costs no tokens**.

It captures and stops. An agent is only started after the user **explicitly picks an action** in the notification.

## Scope

| It is responsible for | Specifically |
|---|---|
| Capture | Watch for new systemd-coredump entries and record the crashing program, signal, time and `dumpRef` |
| Triage | Decide whether this crash deserves the queue, suppress repeats and known noise |
| Writing the workspace | Write text evidence into the debug workspace, maintain the index and the backlog |
| Notification | Send a `notify-send` notification with action buttons and leave "do you want to look" to the user |

| It is not responsible for | Why |
|---|---|
| Automatic repair | Most crashes need human judgement; automatically editing configuration turns one crash into an incident |
| Starting an agent automatically | Capture is decoupled from diagnosis: without a user action no compute is spent and no bad edit is made |
| Owning system configuration | Configuration is read and written by `linxira-config`; Crash Watch only reads its diagnostic information |
| Storing core dumps | The dump body stays in systemd-coredump; the workspace keeps only a reference (`dumpRef`) |

## The workspace

The workspace defaults to `~/Linxira/debug` and can be changed with the `[workspace].path` configuration key. It is a **git repository and holds text only**: index, queue, log excerpts, command output. Binaries and core dumps never enter the workspace, so the repository can be committed, diffed and traced back without worry.

| Path | Purpose |
|---|---|
| `INDEX.md` | Human-readable crash index, in time order, pointing at each batch's evidence |
| `backlog.json` | Machine-readable queue of pending items |
| `mute.json` | Per-program mute rules |
| `batches/<date>-<program>/` | Active batch per program: `events/*.json`, `backtrace.txt`, `logs/`, `notes.md` |
| `batches/.../logs/journal-<id>.txt` | Journal excerpt around the crash window (text-only, header carries tags and window) |
| `batches/.../logs/pacman-<id>.txt` | `/var/log/pacman.log` change excerpt for the same window (text-only, tagged) |
| `batches/.../notes.md` | Agent conclusion; YAML frontmatter carries `tags` / `status` |
| `archive/<YYYY-MM>/<batch>/` | Closed batches moved by periodic archiving (logs, notes, backtraces preserved) |
| `archive/INDEX.md` | Archive index: batches, events, log paths and tags, notes tags |
| `.agents/skills/<name>/SKILL.md` | Skills shipped with the workspace, `gitignored` (tooling, not evidence) |
| `.zeta/sessions/` | Agent session records, `gitignored` (tool state, not crash evidence) |

Ignoring `.agents/skills/` and `.zeta/sessions/` is deliberate: skills and sessions are tool state, not part of the record of "what happened in this crash". The first time the workspace is created it runs `git init` and fills in `INDEX.md`, `backlog.json`, `mute.json`, `archive/INDEX.md` and `.gitignore`.

Configuration lives in `~/.config/linxira/crash-watch.toml`:

```toml
[workspace]
path = "~/Linxira/debug"

[triage]
timeout          = "6h"
repeat_threshold = 3

[escalate]
driver_related = true

[logs]
before = "15m"          # log window before the crash
after  = "2m"           # log window after the crash

[archive]
enabled = true          # periodic archiving by the daemon
after   = "30d"         # retain closed, non-backlog batches this long before archiving

[lane.unattended]
enabled  = false
schedule = "04:00"
tools    = "read,grep,glob,lsp"
```

## How to use

Background capture is the `linxira-crash-watch.service` user service, enabled by its
preset on first login; it runs `linxira-crash daemon --interval 60`. Day-to-day work
is the same CLI:

```bash
linxira-crash status                    # workspace, timeout, unattended lane, event counts
linxira-crash list --state pending      # list events by state
linxira-crash pin <id>                  # backlog only, 0 token
linxira-crash ignore <id>               # ignore, optionally with --reason
linxira-crash restore <id>              # undo triage, back to pending
linxira-crash mute <program>            # mute per program (--list / --off <program>)
linxira-crash investigate <id>          # launch zetacode (spends tokens)
linxira-crash investigate <id> --dry-run # print the command instead of running it
linxira-crash open                      # start zetacode directly in the debug workspace (spends tokens)
linxira-crash open --dry-run            # print the command instead of running it
linxira-crash batch                     # one session for all accumulated backlog items (spends tokens)
linxira-crash batch --dry-run           # write the manifest and print the command only
linxira-crash resolve <id>              # close a fixed event and remove it from backlog (0 token)
linxira-crash archive [--dry-run]       # move closed, old batches into archive/ (0 token)
linxira-crash ensure                    # ensure the debug workspace and print its path (0 token)
```

The "Linxira Crash Watch" menu entry runs `linxira-crash status`. `status`, `list`,
`pin`, `ignore`, `restore`, `mute`, `resolve`, `archive` and `ensure` cost no tokens
and work offline; only `investigate`, `batch` and `open` start an agent. On a TTY
(for example inside a Welcome-launched terminal) these three `exec zetacode`
directly in the current terminal without nesting another terminal; non-TTY calls
from notifications keep the `plan_lane` terminal wrapper.

## The three lanes

Crash Watch does not implement its own agent invocation logic; instead it fixes three entry points as three lanes. All three use the same workspace as `--cwd`; the only differences are the session shape and the tool permissions. Notifications and `linxira-crash investigate` / `open` / `batch` all use the interactive lane; the other two are fixed command shapes you run deliberately:

| Lane | Command | Purpose |
|---|---|---|
| Interactive | `zetacode --cwd <ws> --session-dir <ws>/.zeta/sessions "<PROMPT> @<evidence>"` | The user is present and asks as they look; the session lives in the workspace and can be resumed |
| Batch | `zetacode --cwd <ws> -p "<PROMPT>"` | Print mode: give it one goal, it finishes and exits; used for tidying evidence in bulk |
| Unattended | `zetacode --cwd <ws> -p --tools=read,grep,glob,lsp "<PROMPT>"` | The unattended shape, with a **read-only** tool set: read, grep, glob, LSP queries |

Crash Watch's source defines the batch lane as `--goal`, but the current Zetacode CLI
has no such flag, so this page gives the usable `-p` print mode instead. The unattended lane is off by default and gated by `[lane.unattended].enabled`. Even when enabled, `--tools` grants only `read`, `grep`, `glob` and `lsp`, with no editing and no execution, so its output is a conclusion, not a patch. This release has no scheduler that starts the lane by itself: notifications and `investigate` / `open` / `batch` use the interactive lane, and the `schedule` key is read but never triggers a run.

## Skills

Exactly one skill is materialised into the workspace along with Crash Watch: `diagnose-crash`, at `<ws>/.agents/skills/diagnose-crash/SKILL.md`. It describes this subsystem's diagnostic procedure and ships with the Crash Watch version rather than being written by the user.

Current releases **no longer** copy the `linxira-config` skill into the workspace. System-level skills stay in the system location and the workspace carries only the one belonging to this subsystem:

- System skill: `/usr/share/linxira/agent/skills/<name>/SKILL.md` (currently only `linxira-config`, installed by the `linxira-config-hub` PKGBUILD)
- Companion manifest: `/usr/share/linxira/agent/capabilities.json`

For skill scopes, installation and the `linxira-skills` CLI, see [Agent Skills](agent-skills.md). For what the workspace itself is and why it is split per subsystem, see [Agent Workspace](agent-workspace.md).

## Interaction

Notifications go out through `notify-send` with five fixed actions:

| Action | Behaviour |
|---|---|
| **Solve now** (`investigate`) | Start one Zeta session in the debug workspace for the current crash |
| **Accumulate** (`pin`) | Only add the current crash to `backlog.json`; 0 tokens, no agent |
| **Process together** (`batch`) | Pin the current crash first, then start **one** Zeta session for all backlog items |
| **Copy prompt** (`copy`) | Copy a ready-to-paste `zetacode` command |
| **Mute** (`mute`) | Mute future notifications for that program |

**Nothing runs until the user presses a button** — there is no background agent and no prepared patch.

KDE Plasma renders buttons for all five actions. Current COSMIC receives action callbacks but does not render action buttons on notification cards; clicking the whole notification triggers the first action ("solve now"), while the remaining actions stay available through the `linxira-crash` CLI (`batch`, `resolve`, `copy`, etc.).

Notification-triggered `investigate` / `batch` starts an independent transient unit through the systemd user manager, so it does not inherit the capture service unit's restrictions; `zetacode` runs as the current user and every launch is an independent process and session.

Muting is **per program**: `mute.json` records program names, not this particular crash. Once a known-crashy third-party program is muted its new crashes no longer raise a notification, but by policy the records are still written into the workspace and can be found when needed.

## Log excerpts, notes, and periodic archiving

- **Log capture is mandatory**: when an event is created, Crash Watch captures `journalctl` output and `/var/log/pacman.log` excerpts for a time window (default 15 minutes before and 2 minutes after the crash) and writes `logs/journal-<id>.txt` and `logs/pacman-<id>.txt` into the batch directory. Even when a source is empty or unavailable, a headed file is still written explaining why.
- **Tags, not a "has logs" boolean**: every entry in an event's `logs[]` contains `source`, workspace-relative `path`, `tags`, `since`, and `until`. For example journal refs carry `journal,time-window,severity:*,exe:*`, and pacman refs carry `pacman,changes,time-window,...`. This lets several crashes be correlated against changes in the same period (for example one upgrade or configuration change).
- **The agent markdown is archive-aware**: the `diagnose-crash` skill requires the agent to read every `logs[]` ref and `backtrace.txt`, compare time windows and tags across batches, and write facts, evidence paths/tags, cause, and fix recommendation into the batch `notes.md` (YAML frontmatter with `tags` and `status: open|resolved`).
- **Closing**: after a fix, the agent runs `linxira-crash resolve <id>`, which marks the event `investigated` and removes it from `backlog.json`. The user can also run `linxira-crash resolve`.
- **Periodic archiving**: the daemon applies the `[archive]` settings. When every event in a batch is in a terminal state (`ignored` / `investigated`), none is in the backlog, and the newest event is older than the retention window (default 30 days), the whole batch moves to `archive/<YYYY-MM>/<batch>/`; event `logs[].path` refs are rewritten and `archive/INDEX.md` is rebuilt. `linxira-crash archive [--dry-run]` triggers the same logic manually. Archiving only moves files and never deletes logs, notes, backtraces, or batch files.
- When no `notes.md` exists, the first evidence write creates a template with `tags: []` / `status: open` frontmatter and never overwrites existing notes. Existing workspaces whose bundled copy is unmodified get refreshed to the log/archive-aware skill revision on the next open.

## When root is needed

**Never.** Capture is an **unprivileged user service**: `NoNewPrivileges`,
`ProtectSystem=strict` (system paths read-only), and only the `AF_UNIX` address
family (no network). The user's home is writable so the first run can create the
`~/Linxira` workspace and `~/.local/state/linxira-crash-watch`.

- Every `linxira-crash` subcommand runs as the current user; `investigate` / `batch` / `open` also start `zetacode` as the current user, with the workspace in the home directory.
- Zeta has no Linxira-imposed sandbox. When a notification action triggers it, the capture service asks the systemd user manager for an independent transient unit to run `linxira-crash investigate` / `batch` and `zetacode`; the agent does not inherit the capture service unit's restrictions and can reach the network and `~/.zeta` as a normal user.
- Raw core dumps stay in `systemd-coredump`'s store and the workspace keeps only a reference; capture reads no root-owned file. Reading the full system journal as a regular user usually requires membership in `systemd-journal`; without it the log file still gets a header and an explicit empty-content note.
- Nothing is uploaded: analysis is local, with no network access and no automatic upstream report.

## Known limitations

- Only new `systemd-coredump` entries are captured; a crash that never produces a coredump (for example a process killed directly by the OOM killer) does not enter the queue.
- Notifications need `notify-send`. With no notification daemon the notification degrades to a no-op while capture and triage keep working.
- Muting is recorded per program name in `mute.json`, not per crash; later crashes from a muted program are still written to the workspace by policy.
- Auto-triage only changes state after the timeout and never wakes the agent; every decision can be undone with `restore`.
- The unattended lane does not run automatically (see above); `schedule` is currently a configuration field only.
- The workspace holds text only. The core dump body is never copied in, so later review depends on the original dump behind `dumpRef` still being present.
- `.agents/skills/` and `.zeta/sessions/` are gitignored; session transcripts are not committed with crash evidence.
- The log window is a bounded excerpt around the crash time (default 15m/2m), not the full journal; the archive month is based on archival time while the batch directory name keeps the original crash date.
- Archiving only moves batches whose events are all terminal, removed from the backlog, and older than retention; batches with pending/pinned events or backlog references stay in `batches/`.

## Deeper design

Crash classification, queue advancement, batch layout and the `dumpRef` resolution rules are in [crash-watch-design.md](https://github.com/Linxira-OS/linxira-crash-watch/blob/main/document/crash-watch-design.md).

| Project | Repository |
|---|---|
| Crash Watch | [`linxira-crash-watch`](https://github.com/Linxira-OS/linxira-crash-watch) |
