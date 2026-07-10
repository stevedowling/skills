# skills

Personal AI agent skills, managed with [skillshare](https://skillshare.runkids.cc).

- One directory per skill, each with a `SKILL.md` ([Agent Skills](https://agentskills.io) format)
- Synced into each AI CLI's skill directory (e.g. `~/.claude/skills`) via `skillshare sync`

## Setting up a new machine

Official install instructions: <https://skillshare.runkids.cc/docs/> · [GitHub releases](https://github.com/runkids/skillshare/releases)

**Ubuntu / Linux / macOS**

```bash
curl -fsSL https://raw.githubusercontent.com/runkids/skillshare/main/install.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/runkids/skillshare/main/install.ps1 | iex
```

Then bootstrap from this repo:

```bash
skillshare init                                  # detects installed AI CLIs, creates config
git clone git@github.com:stevedowling/skills.git ~/.config/skillshare/skills
skillshare sync                                  # symlinks each skill into the detected targets
```

If `init` created the source directory before the clone, remove it first (`rm -rf ~/.config/skillshare/skills`), or clone elsewhere and point `sources.skills` in `~/.config/skillshare/config.yaml` at it. On Windows the tool uses NTFS junctions instead of symlinks — see the official docs for paths.

## Day-to-day

```bash
skillshare new <name>     # scaffold a new skill
skillshare sync           # push changes into AI CLI targets (edits are live via symlink)
git commit && git push    # version it; other machines: git pull && skillshare sync
```

Community skills can be added with `skillshare install <github-url>`; the built-in audit scans them before they go live.

> **Note:** this repo is public — keep secrets and private infrastructure details out of skills.
