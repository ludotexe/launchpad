<div align="center">

# Launchpad

**Escribe READMEs y workflows de GitHub Actions que corresponden a lo que hay en tu repositorio.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## Cómo funciona

1. **Primero lee el repositorio:** manifiestos, `Makefile`, `Dockerfile`, workflows existentes, licencia y el remoto de git.
2. **Escribe el README:** solo las secciones que el proyecto necesita, del inicio rápido a la licencia, con insignias que apuntan a algo real.
3. **Escribe la CI:** actions oficiales, caché de dependencias y solo comandos que existen en el repositorio. Los repositorios de skills quedan sin CI, salvo que la pidas. Las publicaciones y los despliegues se añaden solo a petición, con marcadores para los secretos.
4. **Revisa su trabajo:** compara cada comando con los archivos y valida el YAML del workflow.

## Pruébalo

| Tú dices | Tú recibes |
| --- | --- |
| `Mejora el README de este repositorio` | Un README hecho a partir de los archivos que están ahí |
| `Crea la CI de este proyecto` | Un `ci.yml` que ejecuta solo comandos que el repositorio tiene |

**No sirve para:** inventar funciones, insignias o comandos.

## Instalación

```bash
# Claude Code
git clone https://github.com/ludotexe/launchpad.git ~/.claude/skills/launchpad
# Otros agentes que leen ~/.agents/skills
git clone https://github.com/ludotexe/launchpad.git ~/.agents/skills/launchpad
```

## Licencia y autor

[Licencia MIT](LICENSE). Creado por [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[Más proyectos](https://github.com/ludotexe)
