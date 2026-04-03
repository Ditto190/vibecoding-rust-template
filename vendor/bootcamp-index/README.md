# Bootcamp Index Cache

This directory contains a locally cached index of entries from [`pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index`](https://github.com/pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index).

## Contents

Cached index entries may include:

- **Templates** — references to this and other ICP template repositories.
- **Learning paths / modules** — bootcamp module definitions and metadata.
- **Example references** — pointers to example apps and exercises.

## Update Policy

This index is updated:

- **Event-driven**: on pushes to `pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index` (via GitHub Actions workflow dispatch — see planned workflow `vendor-sync.yml`).
- **Scheduled fallback**: periodically to catch any missed updates.

> **Planned feature:** The event-driven sync workflow (`vendor-sync.yml`) is not yet implemented.
> Once added, it will automate keeping this index current.

## Usage by Agents

Agents working in this repository SHOULD consult this index to:

1. Understand which bootcamp modules reference this template.
2. Avoid breaking path or API changes that bootcamp flows depend on.
3. Identify when new features require corresponding index entries.

Per `AGENTS.md` Section 3, agents MUST preserve stability of paths and public API surfaces that the index might reference.

## Status

> **Note:** This index cache is currently empty. It will be populated once the event-driven sync workflow is configured.
> See `AGENTS.md` Section 4 for the full integration specification.
