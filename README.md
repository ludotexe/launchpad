<div align="center">

# Launchpad

Generates modern, high-signal GitHub `README.md` files and matching GitHub Actions CI/CD workflows tailored to a repository's actual stack.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](#license)

</div>

## Overview

- **Repo-aware:** Inspects `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, or `Dockerfile` before writing.
- **High-signal READMEs:** Clean hero header, overview, quickstart, architecture, and development sections without fluff.
- **Smart CI/CD:** Generates `.github/workflows/ci.yml` for code repositories and skips CI/CD for Agent Skills unless requested.

## Usage

Install as an Agent Skill by copying this directory into your skills folder (e.g. `~/.agents/skills/launchpad/`).

## License

MIT — [ludotexe](https://github.com/ludotexe)
