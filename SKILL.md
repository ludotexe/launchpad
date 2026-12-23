---
name: launchpad
description: >
  Generates modern, high-signal GitHub README.md files and matching GitHub Actions
  CI/CD workflows (.github/workflows/ci.yml) tailored to the repository's actual
  stack. Use whenever the user asks to create, improve, or modernize a README,
  add badges, or set up GitHub Actions CI/CD for a project.
author: "ludotexe (Lucas Ribeiro Batista)"
license: MIT
---

# README & CI/CD

Create clean, informative, scannable GitHub `README.md` files paired with working `.github/workflows/ci.yml` pipelines. Never invent features, benchmarks, screenshots, or commands that do not exist in the repository.

## 1. Inspect the Repository First
Before writing anything, read:
- `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, or `Dockerfile` (to detect runtime, scripts, linters, and test commands).
- Existing `.github/workflows/` and `LICENSE`.
- `git remote -v` (to infer `<owner>/<repo>` for badges and links; if no remote exists, omit repo-specific badges or ask the user).

## 2. Modern `README.md` Structure
Adapt sections to what the project actually has (omit empty or irrelevant sections):
1. **Hero Header**: Centered project title, 1-sentence value proposition, and clean shields.io badges (CI status, license, version/language).
2. **Collapsible Table of Contents**: `<details><summary>Table of Contents</summary>...</details>` for repos > 150 lines.
3. **Overview / Features**: Concise bullet points of real capabilities (no marketing fluff).
4. **Quickstart**: Prerequisites, exact install command, and minimal runnable usage example.
5. **Configuration / Architecture**: Environment variables or a compact Mermaid diagram if the flow has multiple components.
6. **Development & CI**: How to run tests/linters locally.
7. **License & Author**: Link to `LICENSE` and credits.

## 3. GitHub Actions CI/CD (`.github/workflows/ci.yml`)
- **Skip CI/CD for Agent Skills:** If the repository is an Agent Skill (contains `SKILL.md` at root or `skills/*/SKILL.md`), **do not** generate `.github/workflows/ci.yml` unless the user explicitly asks for CI/CD (or the skill contains executable code/tests and the user confirms they want it).

Otherwise, generate a minimal, fast workflow matching the detected stack:
- Trigger on `push` (default branch) and `pull_request`.
- Use official actions (`actions/checkout@v4`, `actions/setup-node@v4`, `actions/setup-python@v5`, etc.) with dependency caching enabled.
- Run **only** commands verified in the repo (lint, typecheck, test, build).
- If no test or lint scripts exist, include a minimal syntax/build check (e.g., `python -m py_compile`, `tsc --noEmit`) or inform the user before creating an empty workflow.
- If the user asks for CD (release, Docker push, or GitHub Pages), add a separate job gated on tags or default branch with explicit secret placeholders (`${{ secrets.TOKEN }}`) — never hardcode secrets.

## 4. Verify Before Finishing
- Confirm every command in `README.md` and `ci.yml` matches the repository's actual files and scripts.
- Validate YAML syntax of `.github/workflows/ci.yml` (e.g., `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml'))"` if PyYAML is available).
