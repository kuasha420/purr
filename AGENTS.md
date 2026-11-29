# 🐾 Purr Project & Architecture Invariants

## 1. System Python & Runtime Environment
- **System Python Shebangs**: All executable scripts in `bin/` (`purr`, `purr-tray`, `purr-integrate`) and subprocess launchers MUST target `/usr/bin/python3` to ensure system Qt bindings (`python-pyqt6`) and desktop libraries are loaded rather than user-level pyenv/virtualenv shims.
- **Dependency Guarding**: Always import PyQt6 and other desktop libraries inside `try/except ImportError` blocks with user-friendly remediation instructions.

## 2. Non-Destructive KDE Plasma 6 Desktop Integrations
- **Zero-Crash Task Manager Updates**: Never invoke destructive DBus methods like `refreshCurrentShell` or restart `plasmashell`.
- **In-Memory Configuration Reloads**: When modifying Task Manager pinned launchers (`org.kde.plasma.icontasks` / `taskmanager`), use `qdbus6 org.kde.plasmashell /PlasmaShell evaluateScript` to update the `launchers` configuration array and invoke `w.reloadConfig()`.

## 3. Package Management & Conflict Resolution
- **Pacman Automation**: Always pass `--needed --noconfirm --ask 4` (to auto-confirm package replacements) and use `--overwrite "*"` when resolving unowned file conflicts.
- **AUR (yay) Automation**: Always pass `--noconfirm --answerclean All --answerdiff None --answeredit None --answerupgrade None --removemake --cleanafter --overwrite "*"`.
- **Flatpak Maintenance**: Always pass `-y --noninteractive` and prune unreferenced/EOL runtimes via `flatpak uninstall --unused -y --noninteractive`.
- **Stale Locks**: Check and remove abandoned `/var/lib/pacman/db.lck` locks before starting package transactions.

## 4. In-Lockstep Maintainability Invariant
Whenever any new CLI flag, subcommand, cache file, or desktop integration is added or modified, the following MUST be updated in lockstep:
1. Built-in CLI help (`parser.epilog` / `parser.description` in `bin/purr`)
2. UNIX manual pages in `man/man1/` (`purr.1`, `purr-tray.1`, `purr-integrate.1`, `tuki.1`)
3. Shell completions (`completions/purr.bash`, `completions/_purr.zsh`)
4. Installer (`install.sh`) and complete uninstaller (`uninstall.sh`)
5. Packaging definitions (`PKGBUILD`, `.SRCINFO`) via `make aur`
6. Project documentation (`README.md`, `docs/ARCHITECTURE.md`, `docs/ROADMAP.md`, `CHANGELOG.md`)
7. **Zero Error Swallowing & Silent Failure Audit**: No error swallowing in committed code. Every `try/except` block must catch explicit exception types, log forensic diagnostics (`logger.debug(..., exc_info=True)`, `sys.stderr.write`, or `print(..., file=sys.stderr)`), or surface honest failure states upstream. Blind `except: pass`, unlogged broad catches, and subprocess stderr blackholing (`stderr=subprocess.DEVNULL`) are strictly prohibited and mechanically enforced via automated static AST audit (`make audit-errors` / `make test` / `python3 scripts/audit_errors.py`).

## 5. Versioning & Changelog Convention (`n.e.x.t`)
- **No Premature Version Bumping in PRs**: No pull request or feature branch may hardcode or reference a specific future release version (e.g. `1.1.0`, `1.2.0`).
- **Unreleased Heading Standard**: All unreleased features and changes in `CHANGELOG.md` and roadmap/feature documentation MUST be noted as `## [n.e.x.t] - YYYY-MM-DD`.
- **Release Workflow Finalization**: Concrete semantic version tags (`vX.Y.Z`) and actual release dates are strictly finalized in a separate release workflow where placeholders are replaced.

## 6. Debian-Style Feline Codename Taxonomy & Two-Tier Changelogs
- **Taxonomy Convention**: Major releases (`X.0.0`) use Big Cats (subfamily *Pantherinae*, e.g., *Panthera leo*). Minor releases (`X.Y.0`) use Small Cats (subfamily *Felinae*, e.g., *Prionailurus bengalensis*, *Otocolobus manul*). Scientific names are italicized in headers.
- **Two-Tier Changelog Structure**: All releases must feature:
  - **Tier 1**: `### 🌟 What's New For You` — Human-first outcomes written with warmth and empathy for everyday users.
  - **Tier 2**: `### 🔧 Under the Hood` — Forensic engineering specs, IPC mechanisms, and Zero Silent Failures compliance for systems engineers.
- **Automated Execution**: Once cut and marked for release, `scripts/release.py` executes atomically and deterministically without human interruption loops.

## 7. Subsystem State Convergence Invariant
- **Zero Container Wiping**: Routine package updates or recipe changes MUST NEVER invoke destructive re-provisioning (`waydroid init -f`) or erase user app databases, chats, or logins.
- **Convergence Lifecycle**: All recipes implement `is_deployed() -> bool` and `sync(options) -> RecipeResult`.
- **Automatic Host Upgrade Sync**: `purr upgrade` executes `sync_all_deployed()` in Step 4, converging all active subsystem overlays, companions, framework patches, and KWin rules whenever the host system updates.

<!-- Added by AGYIS-HARNESS -->

<!-- SPDX-License-Identifier: MIT -->

> Inherits universal invariants PSL-INV-001 through PSL-INV-008 from the active global Agyis plugin rules.

## Explicit Project Command Dictionary

_Explicit CLI palettes yield 10x lower human intervention rates:_

```bash
# ◆ Project Verification & Native Toolchain
make test                                      # Run complete project test suite
make clean                                     # Clean build artifacts & caches
make install                                   # Install project dependencies
make dev                                       # Start local development server
make help                                      # Execute help
make reload-tray                               # Execute reload-tray
make uninstall                                 # Execute uninstall
make integrate                                 # Execute integrate
make audit-errors                              # Execute audit-errors
make release                                   # Execute release
make release-check                             # Execute release-check
make changelog-compact                         # Execute changelog-compact
make aur                                       # Execute aur
make push                                      # Execute push

# ◆ Project Verification & Agyis Quality Gates
agyis test --diff                              # Run fast targeted tests for uncommitted changes
agyis test --full                              # Run complete project verification suite
agyis audit aff                                # Audit architectural fitness, boundary & cycle compliance

# ◆ Environment Diagnostics, Auto-Healing & Hygiene
agyis doctor                                   # Audit 3-tier runtime matrix, hooks & DB port collisions
agyis status                                   # Print harness health, active hooks, horizon & telemetry
agyis clean                                    # Clean stale checkpoints, dead worktrees & scratchpads

# ◆ Skills, Rules, Role Playbooks & Cockpit Routing
agyis skills                                   # List installed modular skills & stack triggers
agyis rules --lint                             # Lint workspace skills and rules for echoes
agyis agents                                   # List 9 1x-quota role playbooks (0 custom .md agents)
agyis agents prompt <role>                     # Print [AGYIS-ROLE: <role>] Turn-0 prompt for built-in self/research
agyis subagents --liveness                     # Inspect active subagents & heartbeat liveness
agyis cockpit status                           # Print flight deck status, runway tokens & git state
agyis router <workflow>                        # Display dynamic subagent router briefing & payload
agyis checkpoint status                        # Check pre-compaction state capture & horizon status
agyis crosstalk status                         # Check inbound crosstalk baton, active hops & surface
agyis crosstalk list                           # List Desktop & CLI peer conversations across projects

# ◆ Remote Operations & Empirical Telemetry
agyis remote exec <target> "<cmd>"             # Multiplexed SSH with login-shell promotion
agyis remote script <target> <file>            # Stdin script streaming (zero disk footprint)
agyis remote triage <target>                   # Compact (<2KB) multi-component health report
agyis sync                                     # Bi-directional telemetry synchronization
```

<!-- End AGYIS-HARNESS -->
