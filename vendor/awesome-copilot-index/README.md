# awesome-copilot Index Cache

This directory contains a locally cached search index of agent assets from [`Ditto190/awesome-copilot`](https://github.com/Ditto190/awesome-copilot).

## Contents

Cached assets include:

- **Prompts** — reusable prompt templates for Rust, ICP, and bootcamp workflows.
- **Skills** — agent skill definitions for canister development, testing, and deployment.
- **Checklists** — review checklists for templates, safety, and code quality.

## Update Policy

This index is updated:

- **Event-driven**: on pushes to `Ditto190/awesome-copilot` (via GitHub Actions workflow dispatch — see planned workflow `vendor-sync.yml`).
- **Scheduled fallback**: periodically to catch any missed updates.

> **Planned feature:** The event-driven sync workflow (`vendor-sync.yml`) is not yet implemented.
> Once added, it will automate keeping this index current.

## Usage by Agents

Agents working in this repository MUST consult this index for:

1. Prompts and skills relevant to Rust, ICP, bootcamps, and MCP integration.
2. Review checklists for templates and safety.
3. Documented workflows to prefer over ad‑hoc prompt blocks.

Per `AGENTS.md` Section 4, agents MUST note in each PR which assets from `awesome-copilot` were used, or explicitly state "none".

## Status

> **Note:** This index cache is currently empty. It will be populated once the event-driven sync workflow is configured.
> See `AGENTS.md` Section 4 for the full integration specification.
