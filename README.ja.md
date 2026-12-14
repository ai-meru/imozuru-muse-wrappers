# imozuru-muse-wrappers

**日本語** | [英語](README.md)

MaryCache 氏の調査スキル [imozuru](https://github.com/MaryCache/imozuru) を Muse で使うためのラッパー集です。

## 概要

imozuru は、知らない分野を用語・中心人物・媒体・引用・著者から芋づる式に掘り、原文を要約せずに保存する調査スキルです。相棒スキルの imogui は、集めた原文を検証済みの洞察へ統合します。

これらのスキルは Claude Code、Codex CLI、Antigravity CLI のようなエージェント環境を想定して書かれています。Muse では前提が少し違います（スラッシュコマンドが無い、調査フォルダの場所が違う、検索手段が違う、ホスト名が予約アドレス帯域に解決されるネットワーク事情）。このリポジトリには、その差分だけを吸収する **Muse 向けの薄いラッパースキルだけ** を収めています。

| パス | 内容 |
| --- | --- |
| `imozuru-muse/` | imozuru 用ラッパー（SKILL.md＋skill.yaml） |
| `imogui-muse/` | imogui 用ラッパー（SKILL.md＋skill.yaml） |
| `manifest.json` | パッケージのメタデータ（対応する上流の基準 commit を含む） |
| `INSTALL.ja.md` / `INSTALL.md` | インストール手順（日本語／英語） |
| `SHA256SUMS.txt` | このリポジトリのラッパーファイルの SHA-256 |

上流スキル本体は含みません。手順の基準になるファイルは上流の SKILL.md で、各ラッパーは Muse 固有の読み替え（自然文での発動、保存先、検索手段、環境変数、運用注記）だけを持ちます。

## 上流

- リポジトリ：https://github.com/MaryCache/imozuru
- このラッパー集の対応版：**3.1.0**
- 基準 commit：`e9088064ea1ad4bd714d65791c9619a1a856e14b`
- 上流のライセンス：MIT（上流リポジトリを参照）

上流に新しい版が出た場合、ラッパー側の見直しが必要になることがあります。`manifest.json` の基準 commit が、このラッパー集の動作確認済みの版です。

## 前提

- Muse のカスタムスキル置き場（標準では `~/workspace/custom-skills/`）が使えること。
- 上流のスクリプトを実行するため、Python 3.10 以上が使えること（上流の要件）。
- ファイルの取得と配置に git が使えること。

## インストール

このリポジトリの URL を Muse に渡し、[INSTALL.ja.md](INSTALL.ja.md) に沿ってインストールを依頼してください。手順の概要は次のとおりです。

1. 上流リポジトリを clone し、基準 commit を checkout する。
2. 上流の `skills/imozuru/` と `skills/imogui/` を **無改造で** Muse のカスタムスキル置き場へコピーする。
3. このリポジトリの `imozuru-muse/` と `imogui-muse/` を、その隣へコピーする（imogui が `../imozuru/` を相対参照するため、4スキルが同階層の兄弟配置であることが必須）。

ユーザーデータは含まれず、ラッパーに定期ジョブの宣言もありません。

## 使い方

Muse のスキル検索で `imozuru-muse` と `imogui-muse` が引けることを確認したあと、自然文でスキルを呼び出します（Muse にはスラッシュコマンドがありません）。

- 知らない分野を用語・中心人物・媒体・引用・著者からたどって調査したいときは、自然文で Muse に `imozuru-muse` での調査を依頼します。
- 集めた原文を検証済みの洞察へ統合したいときは、自然文で Muse に `imogui-muse` での統合を依頼します。

`imozuru-muse` で調査を依頼すると、ラッパーが Muse 向けの保存先や検索手段、運用注記を読み替えたうえで、原文が要約されずに保存されます（`dashboard.py --serve` は使わない前提です）。`imogui-muse` で統合を依頼すると、保存された原文が検証済みの洞察へまとめられます。

## このリポジトリに含まれないもの

- 上流の imozuru／imogui スキル本体（基準 commit で MaryCache/imozuru から取得してください）
- スキルで調査した成果物

## ライセンス

このリポジトリのラッパーは MIT License で公開します。[LICENSE](LICENSE) を参照してください。Copyright (c) 2026 Meru。
上流スキルは著作者の著作物で、同様に MIT ライセンスです。文面は上流リポジトリを参照してください。
