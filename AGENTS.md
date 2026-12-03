# Project Rules & Memory Contract for AI Agents

> **IMPORTANT**: This repository follows a strict **Production-Grade Feature-First Architecture**.
> All AI assistants (Codex, Claude, Antigravity) MUST read and obey these rules for every task.

---

## 1. Directory Structure Map & File Locations

- **Source Code (`src/`)**:
  - `src/modules/[feature]/`: Feature-First business modules. Put domain entities, use cases, controllers, and tests HERE.
  - `src/common/`: Shared kernel WITHOUT business domain logic (`components/`, `errors/`, `guards/`, `utils/`, `types/`).
  - `src/config/`: Env schemas and app config ONLY.
- **Documentation (`docs/`)**:
  - `docs/INDEX.md`: Central machine-readable navigation index. MUST be updated when adding active docs.
  - `docs/architecture/adr/`: Record all architectural decisions here using `docs/templates/adr-template.md`.
  - Every markdown document in `docs/` MUST start with a YAML frontmatter header.
- **Tests (`tests/`)**: Global E2E suites and fixtures in `tests/e2e/` and `tests/fixtures/`. Unit tests live co-located in `src/modules/[feature]/`.
- **Scratch & Work**:
  - Use `tmp/` for visible workspace scratch files and migration manifests.
  - Use `.tmp/` for hidden, gitignored runtime caches, heavy I/O dumps, and raw execution logs.
  - Use `.work/` for worklog notes. Never commit junk to root.

---

## 2. Mandatory Rules for AI Agents

1. **Feature-First Co-location**:
   - Group by feature module (`src/modules/orders`), NOT by technical layer across the whole app.
   - Keep unit tests (`*.spec.ts` / `*.test.py`), styles, and types inside the feature module directory.
2. **Barrel Exports (`index.ts`)**:
   - Every module in `src/modules/[feature]/` MUST have an `index.ts` exporting ONLY its public API.
   - Do NOT import internal module files directly from outside the module.
3. **Path Aliases**:
   - Always use absolute path aliases (`@/common/...`, `@/modules/...`). NEVER use deep relative imports (`../../../../`).
4. **File Size Limits**:
   - Max file size: 200–300 lines. Decompose if exceeded. Max function size: 30–50 lines.
5. **Context Barriers**:
   - Respect `.cursorignore` / `.gitignore`. Do NOT load `docs/archive/` or raw logs into context.

>>>bd>>>
Если ты оркестратор прочитай /bd/orchestrator.
Если ты исполнитель прочитай /bd/worker.
<<<bd<<<
