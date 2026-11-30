<!-- GSD:project-start source:PROJECT.md -->

## Project

**Dotfiles — Unified Installer & Reliability Hardening**

Efficiency-first Stow-based dotfiles for Arch/CachyOS/Ubuntu workstations and headless servers. Deploys Zsh (default), Neovim (lazy.nvim + 14 language modules), and desktop primitives (Alacritty, Starship, Keyd) with a single installer; Nushell path is retained as a backup only. This milestone unifies install/remove into one Bash entry-point, fixes all non-Nushell bugs called out in `codebase/CONCERNS.md`, and adds QoL fixes (Zsh history/fzf, Neovim auto-LSP/which-key) plus gitignored machine-local overrides.

**Core Value:** A fresh clone can go from `bash setup.sh` → working Zsh + Neovim + desktop environment on any supported distro/derivative with one interactive run, and cleanly reverse itself — no manual `stow` or `MasonInstallAll` required.

### Constraints

- **Shell default:** Zsh is default everywhere; Nushell is backup only — update all docs/comments to reflect this — why: user explicitly requested Zsh as canonical
- **Installer language:** Unified installer must be **Bash** — available by default — why: `bash` is preinstalled, avoids requiring Nushell/Zsh to bootstrap themselves
- **Scope filter:** Do not fix Nushell-only issues — why: Nushell is backup, avoid wasted work
- **OS support:** Must correctly handle Arch/CachyOS/Ubuntu/android-termux **and derivatives** via `ID_LIKE` + package-manager presence (`pacman`/`apt`), not hard-coded `["arch","cachyos","ubuntu"]` — why: users on Manjaro/EndeavourOS hit hard errors
- **Machine-local:** Machine-specific overrides must be gitignored and auto-sourced if present — why: per-machine PATH/alias/theme differences must not dirty git
- **Reversibility:** Removal must clean Stow symlinks, Keyd config, and Mason/packages installed by nvim (when uninstalling) — why: user expects `setup.sh --uninstall` parity in unified script
- **Safety:** No destructive writes without preview/confirmation; privileged `/etc/keyd` writes require explicit conflict check and user confirmation — why: `--adopt` currently risky

<!-- GSD:project-end -->

<!-- GSD:stack-start source:codebase/STACK.md -->

## Technology Stack

read STACK.md

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

must read CONVENTIONS.md at least once

<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

## System Overview

read ARCHITECTURE.md

## Cross-Cutting Concerns

<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:

- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.

<!-- GSD:profile-end -->
