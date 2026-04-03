# AGENTS.md — IC Vibe Coding Template (Rust)

## 0. Identity & Ecosystem

- **Repo:** `pt-icp-hub/IC-Vibe-Coding-Template-Rust`
- **Role:** Rust‑centric vibe‑coding template for the ICP ecosystem.
- **Ecosystem repos:**
  - `pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index` — canonical **bootcamp index** (modules, examples, templates, metadata).
  - `pt-icp-hub/ICP-Bootcamp-Vibe-Coding` — bootcamp content / flows that **consume templates** like this one.
  - `Ditto190/awesome-copilot` — global library of prompts, agents, skills, and review checklists.
- **Future integration:** this template will be a component in a broader **`mcpapp-ai` starter** (MCP / multi‑agent app scaffold).

All agents (Copilot, Claude, Cursor, etc.) MUST understand this repo as a **reusable Rust template**, not a one‑off app.

---

## 1. MUST‑READ Order for Agents

Before making changes or generating code, agents MUST read, in this order:

1. `AGENTS.md` (this file)
2. `README.md`
3. `CONTRIBUTING.md`
4. `.github/pull_request_template.md`
5. Any `docs/` files referenced in the README (especially around ICP, canisters, or bootcamp flows)

If any of these files do not exist, agents MUST:

- note this in their PR description, and
- propose adding them.

---

## 2. Purpose of This Template

This repository is intended to:

- Provide a **Rust‑first, ICP‑aware vibe coding template** that:

  - can be **jumpstarted by agents** (Copilot cloud, MCP clients),
  - fits cleanly into bootcamp scenarios (labs, exercises, demo apps),
  - can be plugged into the **mcpapp-ai** starter as a Rust template "module".

- Serve as a **standard shape** for:
  - folder structure,
  - configuration files,
  - canister/service layout (if applicable),
  - testing & CI patterns for Rust + ICP.

Agents MUST treat this repo as a **template**, not a random Rust project:

- avoid project‑specific branding, data, and logic,
- focus on **reusable, parameterizable patterns**.

---

## 3. Relationship to the Bootcamp Index

- `pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index` is the **canonical index** for:
  - available templates (including this Rust template),
  - learning paths/modules,
  - example references and metadata.

Agents working in this repo MUST:

1. Assume that **entries in the Bootcamp-Index may point here** as a template source.
2. Preserve or improve **stability of paths and public API surfaces** that the index might reference.
3. When adding new features or variants that are **bootcamp‑relevant**:
   - ensure there is a corresponding index entry (or propose one),
   - document the entry location in the PR.

---

## 4. Integration with `awesome-copilot` and Index‑based Reuse

- Canonical agent assets (prompts, skills, checklists) live in **`Ditto190/awesome-copilot`**.
- This repo SHOULD maintain a local, cached **search index** of those assets (and possibly of Bootcamp-Index entries) under:

  - `vendor/awesome-copilot-index/`
  - optionally `vendor/bootcamp-index/`

- Index update policy:
  - **Event‑driven** on pushes to the upstream repos,
  - with an optional scheduled fallback.

Agents MUST:

1. Consult the local index (if present) for:
   - prompts and skills relevant to Rust, ICP, bootcamps, MCP integration,
   - review checklists for templates and safety.
2. Prefer using documented prompts/skills from `awesome-copilot` over ad‑hoc, one‑off prompt blocks.
3. Note in each PR which assets from `awesome-copilot` were used, or explicitly state "none".

---

## 5. Jumpstart with Copilot (Optional, but Recommended)

This repo supports **"jumpstart by Copilot cloud agent"** usage:

> Tell Copilot cloud agent what you want to build in this repository. After creation, Copilot will open a pull request with generated files — such as a basic Rust/ICP app, starter code, or other features you describe — then request your review when it's ready.

Rules for jumpstart PRs:

1. Must still follow the **PR template** and **AGENTS.md**.
2. Must keep the repo as a **template**:
   - no hard‑coded product names unless clearly template placeholders.
3. Must structure code so `mcpapp-ai` can later:
   - import this template as a module,
   - parameterize names, env vars, and wiring.

---

## 6. Languages & Tooling Expectations

Primary languages/tools in this ecosystem:

- **Rust** — core template code (ICP canisters, backends, domain logic).
- **TypeScript / JavaScript** — CLI tools, MCP client bits, frontends, Actions.
- **Shell** — scripts for local dev, CI, bootcamp scaffolding.
- Potential integration with **MCP** (Model Context Protocol) and agent frameworks.

Agents MUST:

- Use **idiomatic Rust** for core template logic.
- Use **TypeScript** (preferably) for GitHub Actions or repo tooling.
- Keep Shell scripts POSIX‑compatible where possible.
- Avoid introducing heavy or exotic dependencies without strong justification.

---

## 7. PR Authoring Rules (All Agents)

Every PR MUST include, at minimum:

1. **Intent & Scope**
   - what is being changed (template structure, new variant, docs, tooling).
   - explicitly out‑of‑scope items.
2. **Rust / ICP Impact**
   - does this affect canister APIs, bootcamp flows, or deployment assumptions?
3. **Validation**
   - how to run tests/checks locally (e.g., `cargo test`, `cargo fmt`, `npm test`, etc.).
4. **awesome‑copilot / Bootcamp Index Reuse**
   - what prompts/skills were used from `awesome-copilot` (if any),
   - whether new template capabilities require changes in `IC-Vibe-Coding-Bootcamp-Index`.
5. **Future `mcpapp-ai` Integration**
   - if the change affects how a template might plug into `mcpapp-ai`, note it.

---

## 8. Review Rules (Code Review & Agent Review)

Reviewers (human or agent) MUST check:

1. **Template integrity**
   - no project‑specific bias unless clearly parameterized.
   - consistent naming & config that can be reused by bootcamp and mcpapp‑ai.
2. **Rust correctness & safety**
   - idiomatic Rust,
   - avoid footguns where possible (unsafe, unchecked unwraps, etc.),
   - good error handling and logging.
3. **Compatibility with Bootcamp Index**
   - no breaking path/interface changes without corresponding index update.
4. **Agent‑friendliness**
   - clear structure for future agents to build upon (e.g., `templates/`, `examples/`, `scripts/`).

---

## 9. Cross‑Repo Coordination (Template ↔ Bootcamp ↔ Index)

When making significant changes:

- **If you change the shape or capabilities of this template**:
  - consider whether bootcamp exercises or index entries should be updated in:
    - `pt-icp-hub/ICP-Bootcamp-Vibe-Coding`
    - `pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index`
- **If you add new variants or example apps**:
  - document them,
  - propose corresponding new entries to the Bootcamp Index.

Agents SHOULD include links or references to these follow‑up changes in their PR description (even if implemented in separate PRs).

---

## 10. Safety, Licensing, and Data Handling

Agents MUST:

- Not commit secrets or private keys.
- Respect licensing of any imported code or assets.
- Treat prompts, skills, and templates as **first‑class, reviewed artifacts**, not scratchpad text.

---

## 11. If Instructions Conflict

If instructions from different files conflict, resolution order is:

1. **AGENTS.md** (this file)
2. `README.md`
3. `CONTRIBUTING.md`
4. `.github/*` docs (PR templates, workflows)
5. Inline comments in code

Agents MUST follow the highest‑priority source in that order.
