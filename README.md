# agents-quota-mon

[Русский (README.ru.md)](README.ru.md)

A Rust system tray and popup quota monitor for AI coding agents and CLI fleets.

## Overview

`agents-quota-mon` tracks model and subscription quota usage across local and fleet-managed AI agent runtimes from a lightweight system tray icon and popup window.

### Supported Agents & Runtimes

- **Antigravity**: App, IDE, CLI, and ACP
- **Codex**
- **Claude**
- **Cursor** *(planned in Phase 2 — see [Roadmap](docs/ROADMAP.md))*
- **`agy-cli` fleet**: Multi-instance fleet monitoring across Windows and WSL

### Planned Capabilities

- **Tray & Popup UI**: Always-available status indicator with quick-glance popup dashboard (UI stack TBD).
- **Change Logging**: Timestamped history of quota changes, resets, and consumption events.
- **Consumption Chart**: Visual usage timeline for tracking burn rate and remaining capacity.
- **Aggregated & Separate Views**: Switch between combined totals and per-provider / per-instance breakdowns.
- **Quota Packages**: Track individual quota packages, tiers, and reset windows.
- **Fleet Monitoring**: Monitor Windows and WSL `agy-cli` instances from a unified view.

## Status & Roadmap

The project is currently in early scaffolding (`0.1.0`, Rust crate initialized). See [Roadmap (`docs/ROADMAP.md`)](docs/ROADMAP.md) for delivery phases:

- **Phase 1**: Windows + WSL `agy-cli` quota monitoring, Antigravity (App/IDE/CLI/ACP), Codex, and Claude support, core tray/popup UI (UI stack TBD).
- **Phase 2**: Cursor and additional providers.

## License

Licensed under the [MIT License](LICENSE).

---

## Directory Navigation

- 🗺️ [Roadmap (`docs/ROADMAP.md`)](docs/ROADMAP.md) — Delivery phases and UI stack status.
- 📄 [AI Agent Rules (`AGENTS.md`)](AGENTS.md) — Mandatory guidelines for AI assistants.
- 📚 [Documentation Index (`docs/INDEX.md`)](docs/INDEX.md) — Central documentation map.
- 🏗️ [Architecture Record (`docs/architecture/README.md`)](docs/architecture/README.md) — ADRs and HLA designs.
- ⚙️ [Configuration (`docs/config/README.md`)](docs/config/README.md) — Environment variables and topology.
- 🧪 [Test Suites (`tests/README.md`)](tests/README.md) — E2E and unit test setup.
- 🛠️ [Scripts (`scripts/README.md`)](scripts/README.md) — Seed, build, and scaffolding scripts.
- 📦 [Source Code (`src/README.md`)](src/README.md) — Feature modules and shared kernel.
