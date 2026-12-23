<div align="center">

# Launchpad

**Writes READMEs and GitHub Actions workflows that match what is really in your repository.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## How it works

1. **Reads the repository first:** manifests, `Makefile`, `Dockerfile`, existing workflows, license and git remote.
2. **Writes the README:** only sections the project needs, from quickstart to license, with badges that point to something real.
3. **Writes the CI:** official actions, dependency caching and only commands that exist in the repository. Skill repositories get no CI unless you ask. Releases and deploys are added only on request, with placeholders for secrets.
4. **Checks its work:** every command is compared with the files, and the workflow's YAML is validated.

## Try it

| You say | You get |
| --- | --- |
| `Improve the README of this repo` | A README built from the files that are actually there |
| `Add CI for this project` | A `ci.yml` that runs only commands the repository has |

**Not for:** inventing features, badges or commands.

## Install

```bash
# Claude Code
git clone https://github.com/ludotexe/launchpad.git ~/.claude/skills/launchpad
# Other agents that read ~/.agents/skills
git clone https://github.com/ludotexe/launchpad.git ~/.agents/skills/launchpad
```

## License and author

[MIT License](LICENSE). Created by [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[More projects](https://github.com/ludotexe)
