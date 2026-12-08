---
name: rex-update-tailscale
description: Update Tailscale on Mac Studio (Homebrew CLI formula) and Fedora (dnf) through Rex/Tailscale, restarting tailscaled as detached system jobs with no prompts, then verify client/daemon versions match. Use for rex-update-tailscale, update tailscale everywhere, or a client/daemon version mismatch warning.
---

# Rex Tailscale update

## Entry points and boundaries

Run on the Mac: `bash ~/dotfiles/scripts/rex-update-tailscale` (add `--dry-run` to only check). In a Pi session, `/skill:rex-update-tailscale` means: run that command once with tools and report the summary. Do not invoke it recursively.

Scope: the Homebrew `tailscale` formula on macOS and the dnf `tailscale` package on the Rex host `fedora`. NEVER touch the Tailscale GUI app (`/Applications/Tailscale.app`, nodes `macstudio-app` / `alexanders-mac-studio-rex`). Do not act on `fedora-server-rex` or other nodes. No SSH, no extra sudo rights, no editing sudoers from the agent.

## How it works

- `scripts/rex-update-tailscale` (Mac coordinator) runs `scripts/tailscale-self-update` on Fedora through `scripts/rex-fedora-run` first, then locally on the Mac, and prints a per-host summary.
- `scripts/tailscale-self-update` (per host):
  - macOS: `brew update` + `brew upgrade tailscale` as the user, then a detached `nohup sudo -n launchctl kickstart -k system/sh.brew.tailscale`. The running daemon is the ROOT LaunchDaemon `/Library/LaunchDaemons/sh.brew.tailscale.plist`; the user LaunchAgent `~/Library/LaunchAgents/sh.brew.tailscale.plist` (error 78) is a stale duplicate and is ignored.
  - Fedora: `sudo -n systemctl start --no-block tailscale-update.service`, a root oneshot unit that runs `dnf upgrade --refresh -y tailscale` then restarts `tailscaled`. systemd owns it, so it finishes even if the Rex/Tailscale connection drops.
  - Then it polls `tailscale version --daemon` for up to ~2 min until Client == Daemon.
- Logs: Mac `~/Library/Logs/rex-update-tailscale.log`; Fedora `~/.local/state/rex-update-tailscale.log` and `journalctl -u tailscale-update.service`.
- If Fedora's output was lost because the connection dropped, re-run only verification: `python3 scripts/rex-fedora-run bash -lc 'bash "$HOME/dotfiles/scripts/tailscale-self-update" --verify'`.

## One-time setup (user runs; needs password)

Fedora requires these files to be synced there first (commit/push, then rex-sync-dotfiles).

macOS:

```bash
sudo install -m 0440 -o root -g wheel ~/dotfiles/opencode/skills/rex-update-tailscale/system/sudoers-darwin /etc/sudoers.d/rex-update-tailscale && sudo visudo -cf /etc/sudoers.d/rex-update-tailscale
```

Fedora:

```bash
cd ~/dotfiles/opencode/skills/rex-update-tailscale/system && sudo install -m 0644 -o root -g root tailscale-update.service /etc/systemd/system/ && sudo systemctl daemon-reload && sudo install -m 0440 -o root -g root sudoers-linux /etc/sudoers.d/rex-update-tailscale && sudo visudo -cf /etc/sudoers.d/rex-update-tailscale
```

If `visudo -c` fails, remove the file immediately with `sudo rm /etc/sudoers.d/rex-update-tailscale`.

## Report

Per host: old -> new client/daemon versions, OK or MISMATCH, log locations. A missing sudo rule or unit is a setup blocker, not a pass; name the one-time command.
