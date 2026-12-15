# dotfiles

macOS dotfiles managed with [chezmoi](https://chezmoi.io).

Shell is [fish](https://fishshell.com); zsh is kept as a minimal fallback.
Terminal: Alacritty with Zellij, both themed Catppuccin and switched
automatically with the macOS light/dark setting.

## Install

On a blank Mac, one line:

```sh
/bin/sh -c "$(curl -fsSL https://raw.githubusercontent.com/mehrad-meraji/dotfiles/main/bootstrap.sh)"
```

`bootstrap.sh` installs the Xcode CLT, Homebrew, then only the four packages
chezmoi needs at init time (`chezmoi rbw age pinentry-mac`), logs into
Bitwarden, writes `~/.ssh/key_age`, checks it against the expected public key,
and finally runs `chezmoi init --apply`. It does the same for both roles; the
server still gets none of the laptop's personal material (see Secrets).

**Order is not optional.** `hasSecrets` and `machineRole` are evaluated once,
during `chezmoi init`, and written into `~/.config/chezmoi/chezmoi.toml`. If
`rbw` is missing at that moment, `hasSecrets` is baked to `false` and a later
`chezmoi apply` will not fix it — you have to re-run `chezmoi init`.

## Machine role

`chezmoi init` asks for a role. It decides which Homebrew set is installed and
which scripts run.

| Role | Gets | Skips |
|---|---|---|
| `laptop` | shared + laptop packages, GUI apps, Bitwarden secrets | server scripts |
| `work` | shared + a small work list (`[homebrew.work]` in `homebrew-packages.toml`); never reads Bitwarden (`hasSecrets` and `hasVault` both off); no karabiner, terminal-theme agent or rustup | personal apps, secrets, server scripts |
| `server` | shared + `cloudflared`, `colima`, `docker`, `docker-compose`, `pinentry-mac`, `rbw`, `restic`, `tailscale`; `hasSecrets` forced off, `hasVault` on; the scripts in [Server](#server) | rustup, karabiner, laptop LaunchAgents, alacritty/zellij/zed config, the `Projects/*` externals |

Work Mac: `MACHINE_ROLE=work sh bootstrap.sh`. It skips Bitwarden on its own.

For a throwaway test VM, skip Bitwarden entirely so no real secret enters it:

```sh
CHEZMOI_NO_SECRETS=1 MACHINE_ROLE=server sh bootstrap.sh
```

`--promptString` is keyed by the **prompt text**, not the variable name:

```sh
chezmoi init --apply --promptString "Machine role (laptop/server/work)=server"
```

`--promptString machineRole=server` is silently ignored and you get `laptop`.
`--promptDefaults` also gives `laptop`. Change the prompt text in
`.chezmoi.toml.tmpl` and this flag string has to change with it.

## Not installable from here

chezmoi cannot install these. Do them by hand after the first apply:

| Thing | How |
|---|---|
| Xcode | App Store |
| Adobe Creative Cloud (Photoshop, Illustrator, Premiere, Substance) | Adobe CC desktop app |
| Microsoft 365 (Word, Excel, PowerPoint, Outlook, OneNote, Teams) | Microsoft installer or App Store |
| Toggl Track, Dia | Vendor download, no cask |
| Alacritty | Homebrew disabled the cask on 2026-09-01 (fails Gatekeeper). Download from [GitHub releases](https://github.com/alacritty/alacritty/releases) |
| Licence keys — Sketch | Bitwarden |
| Apple ID, iCloud, Messages | System Settings |

## Secrets

Nothing secret is stored in this repo. Files that need a secret are rendered at
apply time from [Bitwarden](https://github.com/doy/rbw) (`rbw`), and a few SSH
keys are [age](https://age-encryption.org)-encrypted.

There are two gates, because a server needs one secret without wanting the rest:

| Gate | True when | Controls |
|---|---|---|
| `hasSecrets` | role is `laptop` **and** `rbw` is present | personal material — SSH keys, `~/.git-credentials`, Claude history, Plane API key, and the private `Projects/*` externals (they clone with `~/.git-credentials`) |
| `hasVault` | `rbw` is present, any role | server-side secrets only — `/etc/sentinel.conf` and the sentinel agent install |

So a server with `rbw` renders `/etc/sentinel.conf` and still gets none of the
laptop's keys. If `rbw` is absent both are `false`, every secret-backed file is
skipped, and the rest still applies. To force that on a machine that does have
`rbw`:

```sh
CHEZMOI_NO_SECRETS=1 chezmoi apply
```

Turning secrets on for a machine that was set up without them — note the
`init`, not `apply`, because `hasSecrets` is only computed at init time:

```sh
brew install rbw && rbw login
rbw get -f notes age-secret > ~/.ssh/key_age && chmod 600 ~/.ssh/key_age
chezmoi init --apply
```

Vault entries used:

| Entry | Renders |
|---|---|
| `Github Terminal Token` | `~/.git-credentials` |
| `age-secret` (notes field) | `~/.ssh/key_age` — the age identity |
| `Sentinel - meh-labs` (`SENTINEL_URL`, `SENTINEL_KEY` fields) | `/etc/sentinel.conf` and the sentinel CLI download — `server` role only |
| `Sentinel - meh-labs` (`BACKUP_HEARTBEAT_URL` field, optional) | `~/.config/home-server-backup/heartbeat-url`: the URL of a Sentinel cron monitor (daily, 60 min grace), pinged after a clean backup — `server` only |
| `Tailscale - home-server` (password, optional) | read at apply time, never stored: a tagged auth key (e.g. `tag:server`) for `tailscale up` |
| `GitHub - home-server runners` (password, optional) | read at apply time, never stored: a token that may manage self-hosted runners on `SOOPERCOOLER` and the `mehrad-meraji` repos in `github-runners.toml` |

### `/etc/sentinel.conf`

Read every minute by `sentinel agent` from the user crontab. Installed by
`home/.chezmoiscripts/run_onchange_install-sentinel-conf.sh.tmpl` — a script, not
a managed file, because the target is outside `$HOME`. `chezmoi apply` prompts for
sudo when the contents change; rotating the key in Bitwarden and re-applying is
enough to push it out.

Gated on `hasVault`, not `hasSecrets`, so a server renders this one file without
also pulling down the laptop's SSH keys and git credentials.

Without `rbw` the script deliberately leaves an existing `/etc/sentinel.conf`
untouched rather than writing a half-populated one, and warns only if the file is
missing altogether. Both gates are computed at **init** time, so a machine that
gains `rbw` later needs `chezmoi init` re-run, not just `apply`.

`bootstrap.sh` sets this up on a new server. By hand, on a server that was set
up without it:

```sh
rbw config set email <you@example.com>
rbw config set pinentry pinentry-mac   # the TTY pinentries cannot prompt
rbw login
chezmoi init --promptString "Machine role (laptop/server/work)=server"
```

`pinentry-mac` matters more than it looks. With the default `pinentry`, an apply
from anything that is not an interactive terminal dies on `Inappropriate ioctl
for device` and the whole apply fails. On the server, `12_rbw-pinentry` then
switches rbw to `~/.local/bin/pinentry-auto`: over `ssh -t` it prompts in your
terminal (pinentry-mac would open its dialog on the unattended screen and the
apply would hang forever), and with no terminal it falls back to pinentry-mac
for two minutes, then fails. Also note the vault re-locks after
`lock_timeout` (an hour by default), so an apply run long after the last unlock
needs `rbw unlock` first — unattended applies on a server are not possible while
a secret is fetched at apply time.

To apply only this file, without the full run (which would install the brew set
and switch the login shell to fish):

```sh
chezmoi execute-template \
  < ~/.local/share/chezmoi/home/.chezmoiscripts/run_onchange_install-sentinel-conf.sh.tmpl \
  | sh
```

To create the vault entry from a server that still has the file, once. Note this
uses `bw`, not `rbw` — two separate CLIs with separate logins, because `rbw`
cannot create items with custom fields:

```sh
bw login                             # prints a session key
export BW_SESSION=<the key>          # must be BW_SESSION; bw reads no other name
scripts/add-sentinel-to-bitwarden.sh
```

`bw login` already returns a session key, so `bw unlock` is only needed later,
once that session has expired.

## Server

Everything below is in `home/.chezmoiscripts/server/` and renders empty on a
laptop. All are `after_` scripts, so they run once every managed file — in
particular `~/.ssh/authorized_keys` — is already written.

| Script | Does |
|---|---|
| `10_power-and-system` | `pmset` never sleep, wake on LAN, restart after power loss, ignore the lid; hostname `home-server`; download updates but never auto-install macOS updates |
| `15_tailscaled` | `sudo brew services start tailscale` (the formula, run as root); joins the tailnet as `home-server` with the Bitwarden auth key if there is one |
| `20_firewall` | application firewall on, stealth mode, allow `tailscaled` |
| `35_drives` | `drives-setup`: Spotlight off on the data drives, Time Machine to `/Volumes/TimeMachine` |
| `30_sshd` | Remote Login on, keys only, no root. Refuses to run if `authorized_keys` is empty |
| `40_colima` | compose plugin path in `~/.docker/config.json`, then `~/.local/bin/colima-setup` |
| `50_sentinel-agent` | `/usr/local/bin/sentinel` (`hasVault` only); readings every minute come from the `com.mehrad.sentinel-agent` LaunchAgent, since writing a crontab needs Full Disk Access |
| `55_syncthing` | Syncthing as a brew service (GUI on `127.0.0.1:8384`, reach it with `ssh -L 8384:127.0.0.1:8384 home-server`), firewall allow for direct connections. The notes hub: bridges the iCloud Obsidian vault to Syncthing peers |
| `60_launch-agents` | restic password on first run; loads the nightly backup (03:30: Postgres dumps, every other named volume as a tarball, `~/Services` with `.env`s) and weekly docker image + build-cache prune (Sun 04:30) agents |
| `70_github-runners` | registers the runners marked `enabled` in `.chezmoidata/github-runners.toml` (`hasVault` only) |
| `90_headless-check` | every apply: warns if FileVault is on, auto-login is off, or colima/tailscale is down |

SSH access is the key list in `home/.chezmoidata/ssh-authorized-keys.toml`.

### Before the first server apply

- Rename the old tailnet node to `old-home-server`, or the new one gets `home-server-1`.
- Optional Bitwarden entries that remove manual steps (see Vault entries):
  a tagged Tailscale auth key, a GitHub token for runners, and the backup
  heartbeat URL.

### By hand, after the first server apply

1. FileVault off, then System Settings → Users & Groups → automatically log in.
   Sign in to iCloud with iCloud Drive only, with Optimize Mac Storage off, and
   mark the Obsidian `Notes` folder Keep Downloaded. The headless check nags
   until all of that is done.
2. Only without the Tailscale vault entry: `sudo tailscale up --hostname=home-server`.
   Then turn off key expiry for the node in the admin console (tagged keys do this for you).
3. From another tailnet machine: `ssh -o PasswordAuthentication=no home-server true`.
4. Save `~/.config/restic/password` in Bitwarden. Without it the backups cannot be read.
5. Attach the external drives, then run `drives-setup`. No stack bind-mounts
   them, so colima does not share them; `COLIMA_EXTRA_MOUNTS` does if one ever must.
6. As each stack moves over, set its runner to `enabled = true` in
   `.chezmoidata/github-runners.toml` and apply.
7. Full Disk Access for `restic` and `/bin/bash`, so the backup can write to
   `/Volumes/Glacier`. launchd jobs cannot show the permission prompt, so without
   this the backup fails with "Operation not permitted".

## Layout

```
home/
  .chezmoi.toml.tmpl      config template (arch detection, hasSecrets gate)
  .chezmoidata/           package + plugin lists (edit these, not a Brewfile)
  .chezmoiexternal.toml.tmpl  nvim, tmux plugins, and Projects/* (hasSecrets only)
  .chezmoiscripts/server/     server-role scripts (see Server)
  .chezmoiscripts/        install + sync hooks
  private_dot_config/     everything under ~/.config
```

Add or remove a package by editing `home/.chezmoidata/homebrew-packages.toml`
and running `chezmoi apply`.

## Not in here

`nvim` and `karabiner` live in their own repos and are pulled in as chezmoi
externals. See `home/.chezmoiexternal.toml.tmpl`.
