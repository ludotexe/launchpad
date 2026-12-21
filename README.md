<div align="center">

# Launchpad

Generates modern, high-signal GitHub `README.md` files and matching GitHub Actions CI/CD workflows tailored to a repository's actual stack.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

## Workflow

1. **Inspect the repository first:** Reads `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, `Dockerfile`, `.github/workflows/`, `LICENSE`, and `git remote -v` before writing anything.
2. **Modern `README.md` structure:** Generates a hero header with shields.io badges, collapsible TOC (for >150-line READMEs), overview, quickstart, configuration/architecture, development & CI, and license.
3. **Smart CI/CD (`.github/workflows/ci.yml`):**
   - Uses official actions with dependency caching and runs only commands verified in the repo.
   - **Skips CI/CD for Agent Skills** (repos with `SKILL.md`) unless explicitly requested.
   - CD (release, Docker, Pages) only on request, with secret placeholders, never hardcoded values.
4. **Verify before finishing:** Confirms every command exists and validates `ci.yml` YAML syntax.

## Try it

| You say | You get |
| --- | --- |
| `Improve the README of this repo` | README built from the files actually in the repository |
| `Add CI for this project` | A `ci.yml` that runs only commands that exist in the repo |

**Not for:** inventing features, badges or commands the repository does not have.

## Install

```bash
# Claude Code
git clone https://github.com/ludotexe/launchpad.git ~/.claude/skills/launchpad
# Other agents that read ~/.agents/skills
git clone https://github.com/ludotexe/launchpad.git ~/.agents/skills/launchpad
```

## License

MIT — [ludotexe](https://github.com/ludotexe)

---

<div align="center">

[All my skills](https://github.com/ludotexe/skills)

</div>
