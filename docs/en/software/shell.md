# Shell profiles (linxira-shell)

## Why it exists

Linxira's shell experience used to be scattered across per-shell dotfiles: bash
prompt, fish completions, zsh plugins and nushell environment variables each had
their own colours and failure behaviour. `linxira-shell` collects the four
profiles into one reviewed source repository: **one brand palette, one Starship
prompt layer, one backup and validation rule**, while each shell keeps its own
completions, syntax highlighting and autosuggestions.

It does not replace the system login shell or decide which shell you use. The
default login shell is still `bash`; `fish` ships in the default offline image;
`zsh` and `nushell` are optional.

## Responsibility boundaries

**It owns**:

- bash / fish / zsh / nushell profiles and the Starship themes;
- `apply.sh`: writes only the current user's home, backs up first, never elevates;
- theme tokens: `linxira-dark` and `linxira-light`, using the
  [brand system](../features/branding.md);
- static validation: shell syntax, Starship TOML and Nushell startup.

**It does not own**:

- **Changing the login shell.** `chsh` is the user's action; the repository
  script only tells you the command, it never runs it.
- **Installing shells.** Installation belongs to
  [Component Manager](component-manager.md) or pacman.
- **System-level configuration.** `/etc/skel` and `/etc/linxira/shell/` come from
  the ISO; personal overrides live in the home directory.
- **Zeta's terminal.** Zeta's terminal workspace uses Nushell by application
  choice; the system side remains user-selected.

## How to use

After installation, new users receive the bash / fish / zsh / nushell profiles
from `/etc/skel`; the dark Starship theme is at
`/etc/linxira/shell/starship.toml`. Existing users can apply the same source:

```bash
git clone https://github.com/Linxira-OS/linxira-shell.git
cd linxira-shell
./apply.sh fish linxira-dark
```

`apply.sh`:

1. writes shared environment to `~/.config/linxira/shell.sh`;
2. writes the theme to `~/.config/linxira/starship.toml`;
3. writes the selected shell's config to its standard path;
4. copies any existing file to `*.linxira-backup` first.

Themes:

```bash
./apply.sh fish linxira-dark
./apply.sh nushell linxira-light
```

Changing the login shell remains your action:

```bash
chsh -s /usr/bin/fish
```

`echo "$SHELL"` changes only after you log out and back in; a new terminal tab
does not change the login shell.

## Relation to Welcome

[Welcome](welcome.md)'s Terminal page detects whether a shell is installed:

- if missing, the button opens Quick System Runtime Setup with `--select`; the
  transaction stays there;
- if installed but not the current login shell, the button only copies
  `chsh -s ...` to the clipboard;
- Welcome writes no dotfiles and runs no `chsh`.

## Themes

`linxira-dark` is the default: deep ink, teal primary and coral endpoint, suited
to most terminals and editors. `linxira-light` is a complete second theme for
bright desktops or projectors. Both change only the prompt and palette, not
shell behaviour.

Themes are Starship TOML data, not a Starship fork; upgrading Starship does not
change Linxira's configuration format.

## When root is needed

**Applying a profile never needs root.** `apply.sh` writes only the current
user's home and never invokes `sudo`, `su`, `doas` or `run0`.

Root is needed for:

- installing shell or Starship packages;
- editing system-level `/etc/skel` or `/etc/linxira/shell/` (distribution/image
  responsibility, not user configuration).

## Current state

The repository is live and CI-backed; the ISO ships `/etc/skel` profiles and
`/etc/linxira/shell/starship.toml`. A standalone installable package and a
Welcome one-click “apply Linxira profile” action are still planned; until then,
use `apply.sh` as above. Do not describe the repository script as an existing
`linxira-shell-config` package.

## Deep design

Repository: <https://github.com/Linxira-OS/linxira-shell>. This wiki covers
boundaries and user entry points only; implementation, versions and CI live in
the repository.
