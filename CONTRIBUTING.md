# Contributing to IC Vibe Coding Template (Rust)

Thank you for your interest in contributing! This document provides guidelines for contributing to the IC Vibe Coding Template (Rust).

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Reporting Issues](#reporting-issues)

---

## Code of Conduct

This project follows a simple principle: be respectful, constructive, and collaborative. We welcome contributions from everyone regardless of experience level.

---

## How to Contribute

1. **Fork** the repository and create your branch from `main`.
2. **Read** `AGENTS.md` and `README.md` before making any changes.
3. **Make your changes** following the coding standards below.
4. **Write or update tests** as appropriate.
5. **Run the full test suite** and ensure everything passes.
6. **Submit a pull request** using the PR template.

### Types of Contributions Welcome

- 🐛 Bug fixes
- ✨ New template features or variants
- 📚 Documentation improvements
- 🧪 Test coverage improvements
- 🔧 Tooling and CI improvements
- 🤖 Copilot/agent integration enhancements

---

## Development Setup

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (stable toolchain + `wasm32-unknown-unknown` target)
- [DFX](https://internetcomputer.org/docs/current/developer-docs/setup/install/) (ICP SDK)
- [Node.js](https://nodejs.org/) v20+
- [Ollama](https://ollama.com/) (for local LLM testing)

### Setup Steps

```bash
# 1. Clone your fork
git clone https://github.com/<your-username>/IC-Vibe-Coding-Template-Rust.git
cd IC-Vibe-Coding-Template-Rust

# 2. Install Node dependencies
npm install

# 3. Add the wasm target for Rust
rustup target add wasm32-unknown-unknown

# 4. Start the local ICP replica
dfx start --clean --background

# 5. Deploy canisters
dfx deploy

# 6. Start the frontend dev server
npm start
```

---

## Pull Request Guidelines

All pull requests MUST follow the `.github/pull_request_template.md`.

Key requirements (per `AGENTS.md` Section 7):

1. **Intent & Scope** — describe what you changed and what is out of scope.
2. **Rust / ICP Impact** — note any canister API or deployment changes.
3. **Validation** — describe how reviewers can verify your changes.
4. **awesome-copilot / Bootcamp Index Reuse** — list any prompts/skills used.
5. **Future `mcpapp-ai` Integration** — note any template-plug-in implications.

### Template Integrity

Since this is a **reusable template**, contributors MUST:

- Avoid project‑specific branding or hard‑coded data.
- Keep code parameterizable and reusable.
- Maintain stable folder structures and public API surfaces.

---

## Coding Standards

### Rust

- Follow [Clippy](https://github.com/rust-lang/rust-clippy) linting rules.
- Use `cargo fmt` for formatting.
- Avoid `unsafe` unless absolutely necessary (and document why).
- Use proper error handling — avoid bare `unwrap()` in production code.
- Annotate canister functions with `#[ic_cdk::query]` or `#[ic_cdk::update]`.

```bash
# Check formatting and linting
cargo fmt --check
cargo clippy --target wasm32-unknown-unknown
```

### TypeScript / Frontend

- Use [Prettier](https://prettier.io/) for formatting.
- Follow TypeScript best practices with proper type annotations.
- Avoid `any` types — use `unknown` when necessary.

```bash
# Check formatting
npx prettier --check .
```

### Shell Scripts

- Keep scripts POSIX‑compatible where possible.
- Add comments to explain non-obvious steps.

### Combined lint + format

```bash
# Format everything
npm run format

# Check everything (lint only, no changes)
npm run lint
```

---

## Testing

This project uses:

- **PocketIC + Vitest** for backend (canister) tests
- **React Testing Library + Vitest** for frontend tests

### Running Tests

```bash
# Run all tests
npm test

# Run backend tests only
npm run test:backend

# Run frontend tests only
npm run test:frontend

# Run a specific test file
npm test tests/src/backend.test.ts
```

### Writing Tests

- Follow the existing test structure with `describe`/`it` blocks.
- Include setup, execution, and assertion phases.
- Test both happy path and edge cases.
- See `.github/instructions/backend-test.instructions.md` and `.github/instructions/frontend-test.instructions.md` for detailed guidance.

---

## Reporting Issues

Use the **Limit Candidate Form Issue** template for reporting limits or blockers you encounter. For bugs, describe:

1. What you expected to happen.
2. What actually happened.
3. Steps to reproduce.
4. Your environment (OS, Rust version, DFX version, Node version).

---

## Cross-Repo Coordination

When making significant changes, consider whether updates are needed in:

- [`pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index`](https://github.com/pt-icp-hub/IC-Vibe-Coding-Bootcamp-Index) — update index entries if template shape changes.
- [`pt-icp-hub/ICP-Bootcamp-Vibe-Coding`](https://github.com/pt-icp-hub/ICP-Bootcamp-Vibe-Coding) — update bootcamp flows if they reference this template.

See `AGENTS.md` Section 9 for full cross-repo coordination guidance.

---

**Happy vibe coding! 🚀🦀**
