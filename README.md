<div align="center">

# Launchpad

Generates modern, high-signal GitHub `README.md` files and matching GitHub Actions CI/CD workflows tailored to a repository's actual stack.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](#license)

</div>

## Workflow

1. **Inspect the repository first:** Reads `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, `Dockerfile`, `.github/workflows/`, `LICENSE`, and `git remote -v` before writing anything.
2. **Modern `README.md` structure:** Generates a hero header with shields.io badges, collapsible TOC (for >150-line READMEs), overview, quickstart, configuration/architecture, development & CI, and license.
3. **Smart CI/CD (`.github/workflows/ci.yml`):**
   - Uses official actions with dependency caching and runs only commands verified in the repo.
   - **Skips CI/CD for Agent Skills** (repos with `SKILL.md`) unless explicitly requested.
4. **Verify before finishing:** Confirms every command exists and validates `ci.yml` YAML syntax.

## Usage

Install as an Agent Skill by copying this directory into your skills folder (e.g. `~/.agents/skills/launchpad/`).

## License

MIT — [ludotexe](https://github.com/ludotexe)
