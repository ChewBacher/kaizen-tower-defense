# Kaizen Tower Defense — Public Issues

This is the public issue tracker for **Kaizen Tower Defense**. The
game's source repo is private; bug reports, crash logs, and feature
requests live here so the community can browse, search, and upvote
known issues.

## Filing a bug

The fastest path is **inside the game**: open Settings → Privacy →
Report a Bug, or shake your phone if "Shake to report" is enabled.
That captures a screenshot + recent logs automatically.

If the game itself isn't running, file a manual issue here using the
**Bug Report** template.

## Triage labels

- **kind:fatal** — uncaught crashes (highest priority)
- **kind:user** — manually-filed reports from players
- **kind:error / kind:warning** — automated diagnostics from `Debug.LogError` / `LogWarning`
- **regression** — a previously-fixed bug fired again on a new build
- **auto-unverified** — automated capture awaiting human triage
- **build:<sha>** — the exact commit a report came from
- **release:<tag>** — the closest release tag (durable across rebases)
- **hits:50+ / hits:100+ / hits:1000+** — coarse occurrence count tier

## Privacy

Reports are anonymous. We collect:
- Build commit + tag (e.g. `abc1234`, `v0.4.2`)
- Device model + OS (e.g. *Pixel 8 Pro · Android 14*)
- Active scene + screen
- Stack trace (method + class names; line numbers stripped on Release IL2CPP)
- Last 200 in-app log lines
- Screenshot (only on fatal crashes or when you tap Report Bug)
- Free-text description (only on user-initiated reports)

We do **not** collect: email, name, device ID, location, or anything
else that could identify you. Reports are public — anything you write
in the description field will be visible here.
