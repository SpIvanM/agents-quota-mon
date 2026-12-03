---
title: "Project Roadmap"
status: "active"
owner: "engineering-team"
last_updated: "2026-12-03"
context_weight: "high"
summary: "Phased delivery plan for agents-quota-mon covering Phase 1 (Windows + WSL agy-cli), Phase 2 (Cursor and additional providers), and UI stack status."
---

# Project Roadmap

`agents-quota-mon` is a Rust system tray and popup quota monitor for AI coding agents and CLI fleets.

## Technology & UI Stack

- **Core Runtime**: Rust (`edition = "2021"`).
- **UI Stack (Tray + Popup)**: **TBD** — framework/library selection for the cross-environment Windows tray icon, popup window, and consumption chart will be recorded in an ADR under `docs/architecture/adr/`.

## Phase 1: Windows + WSL `agy-cli` Quota Monitoring

Focus: core quota collection, local/WSL fleet visibility, and foundational tray + popup UX.

- **Environments**: Windows host and WSL (`agy-cli` fleet discovery and quota polling across both environments).
- **Initial Providers & Runtimes**:
  - Antigravity (App, IDE, CLI, ACP)
  - `agy-cli` fleet
  - Codex
  - Claude
- **Core Features**:
  - System tray indicator with popup dashboard (UI stack TBD)
  - Quota packages tracking and reset-window visibility
  - Aggregated and separate (per-provider / per-instance) views
  - Change logging for quota deltas and resets
  - Consumption chart for usage history and burn-rate visibility

## Phase 2: Cursor and Additional Providers

Focus: expanding provider coverage beyond Phase 1.

- **Cursor**: Quota and usage adapter integration.
- **Additional Providers**: Extensible provider trait/adapter support for further AI coding tools and agent runtimes.
- **Cross-Cutting Enhancements**: Refinement of fleet aggregation, alerting thresholds, and packaging based on Phase 1 usage.

## References

- [Documentation Index](INDEX.md)
- [README (EN)](../README.md)
- [README (RU)](../README.ru.md)
