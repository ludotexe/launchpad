<div align="center">

# Launchpad

**リポジトリの実際の内容に合った README と GitHub Actions ワークフローを作成します。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## 仕組み

1. **まずリポジトリを読む:** マニフェスト、`Makefile`、`Dockerfile`、既存のワークフロー、ライセンス、git のリモートを確認します。
2. **README を書く:** クイックスタートからライセンスまで、必要な節だけを書きます。バッジは実在するものだけを指します。
3. **CI を書く:** 公式アクションと依存関係のキャッシュを使い、リポジトリに存在するコマンドだけを実行します。スキルのリポジトリには、依頼がない限り CI を追加しません。リリースやデプロイは依頼があった場合にだけ追加し、秘密情報の部分は仮の値にします。
4. **結果を確認する:** すべてのコマンドをファイルと照合し、ワークフローの YAML を検証します。

## 試してみる

| 依頼の例 | 得られるもの |
| --- | --- |
| `このリポジトリの README を改善して` | 実際にあるファイルに基づいた README |
| `このプロジェクトに CI を追加して` | リポジトリにあるコマンドだけを実行する `ci.yml` |

**向いていないもの:** 存在しない機能、バッジ、コマンドを作り出すこと。

## インストール

```bash
# Claude Code
git clone https://github.com/ludotexe/launchpad.git ~/.claude/skills/launchpad
# ~/.agents/skills を読み込むほかのエージェント
git clone https://github.com/ludotexe/launchpad.git ~/.agents/skills/launchpad
```

## ライセンスと作者

[MIT ライセンス](LICENSE)。作者: [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista)。

[ほかのプロジェクト](https://github.com/ludotexe)
