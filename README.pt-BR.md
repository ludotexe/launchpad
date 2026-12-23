<div align="center">

# Launchpad

**Escreve READMEs e workflows do GitHub Actions que correspondem ao que existe no seu repositório.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## Como funciona

1. **Primeiro lê o repositório:** manifestos, `Makefile`, `Dockerfile`, workflows existentes, licença e o remoto do git.
2. **Escreve o README:** só as seções de que o projeto precisa, do início rápido à licença, com selos que apontam para algo real.
3. **Escreve a CI:** actions oficiais, cache de dependências e apenas comandos que existem no repositório. Repositórios de skills ficam sem CI, a menos que você peça. Releases e deploys só entram a pedido, com espaços reservados para os segredos.
4. **Confere o trabalho:** compara cada comando com os arquivos e valida o YAML do workflow.

## Experimente

| Você diz | Você recebe |
| --- | --- |
| `Melhore o README deste repositório` | Um README feito a partir dos arquivos que estão lá |
| `Crie a CI deste projeto` | Um `ci.yml` que roda só comandos que o repositório tem |

**Não serve para:** inventar recursos, selos ou comandos.

## Instalação

```bash
# Claude Code
git clone https://github.com/ludotexe/launchpad.git ~/.claude/skills/launchpad
# Outros agentes que leem ~/.agents/skills
git clone https://github.com/ludotexe/launchpad.git ~/.agents/skills/launchpad
```

## Licença e autor

[Licença MIT](LICENSE). Criado por [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[Mais projetos](https://github.com/ludotexe)
