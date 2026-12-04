# BedrockSkinFixer
[![Paper 1.21](https://img.shields.io/badge/Paper-1.21-brightgreen.svg)](https://fill-ui.papermc.io/projects/paper)
[![GitHub release](https://img.shields.io/github/release/gorogoro-space/BedrockSkinFixer.svg)](https://github.com/gorogoro-space/BedrockSkinFixer/releases)
[![Hangar](https://img.shields.io/badge/Hangar-download-blue.svg)](https://hangar.papermc.io/kubotan/BedrockSkinFixer)
[![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](https://github.com/gorogoro-space/BedrockSkinFixer/issues)
[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://github.com/gorogoro-space/BedrockSkinFixer/blob/main/LICENSE)

This plugin fixes skins of Bedrock Edition players.

統合版(Geyser/Floodgate)のプレイヤーのスキンが Java 版のプレイヤーから正しく見えるように、GeyserMC の [Global API](https://geysermc.org/wiki/api/global) からスキンを取得して適用するプラグインです。

# Requirements
- Paper 1.21 以降(1.21 未満のサーバーでは読み込まれません)
- Java 21
- [Floodgate](https://geysermc.org/wiki/floodgate/)

# Installation method
Download the .jar file from [Hangar](https://hangar.papermc.io/kubotan/BedrockSkinFixer) or [GitHub Releases](https://github.com/gorogoro-space/BedrockSkinFixer/releases), and place it in the Paper plugins folder.

.jar ファイルを [Hangar](https://hangar.papermc.io/kubotan/BedrockSkinFixer) か GitHub の [Releases](https://github.com/gorogoro-space/BedrockSkinFixer/releases) からダウンロードし、Paper の plugins フォルダに置き、サーバーを再起動してください。

# Features
- 統合版のプレイヤーが参加すると、少し待ってから Global API でスキンを取得し、そのプレイヤーに適用します
  - 取得できなかったとき(スキンがまだ登録されていない、通信エラーなど)は、間隔をあけて何度か取り直します
  - Java 版のアカウントとリンク済みのプレイヤーは、Java 版のスキンを使うので対象外です
  - 通信は別スレッドで行うので、サーバーの動作(TPS)を止めません
- スキンが正しく表示されないときは、OP がコマンドで取得し直せます

# Commands
- `/skinfix [プレイヤー名]` — 統合版のプレイヤーのスキンを取得し直して適用します。プレイヤー名を省くと自分が対象です。**OP のみ**(コンソールからも実行できます)。リンク済みのプレイヤーにも使えます

# Config
`plugins/BedrockSkinFixer/config.yml`
- `join-delay-ticks` — 参加してからスキンを取得するまでの待ち時間(tick。20 tick で約 1 秒)。既定は 15
- `retry-count` — 取得できなかったときに取り直す回数(参加時のみ)。既定は 2
- `retry-interval-seconds` — 取り直すまでの間隔(秒)。既定は 5
- `language` — メッセージの言語。`en`(英語)か `ja`(日本語)。既定は `en`
- `messages.en.*` / `messages.ja.*` — 各言語のメッセージ。文は自由に書き換えられます。`{player}` はプレイヤー名に、`{reason}` は失敗の理由に置き換わります
  - ほかの言語を使うときは、`messages` の下に `fr:` などを書き足し、`language: fr` にします。書いていない項目は英語で表示します
  - `language` の言語が `messages` に無いときは、起動時に警告を出して英語にします

メッセージは、`/skinfix` を実行した人への返事と、参加時にスキンを取得できなかったときのコンソールの警告に使われます。統合版のプレイヤー本人には何も表示しません。

config.yml が既にある場合、足りない項目は起動時に既定値で追記されます。

# Disclaimer
Do not assume any responsibility by use. Please use it at your own risk.

## ビルド

JDK 21 が必要です。Gradle はラッパー(`gradlew`)が自動でダウンロードするので、別途インストールする必要はありません。

```
gradlew.bat clean build
```

(macOS / Linux では `./gradlew clean build`)

## IntelliJ IDEA でのビルド手順

本プロジェクトはビルドツールに Gradle を使用しています。
IntelliJ IDEA 上で正しくプラグイン（JARファイル）を生成するには、以下の手順を実行してください。
「ビルド → アーティファクトのビルド」はクラスファイルが入らないことがあるので使わないでください。

### 🛠️ ビルド手順

1. IntelliJ IDEA の画面右端にある **「Gradle」タブ** をクリックして開きます。
2. プロジェクト名（BedrockSkinFixer）を展開し、 **`Tasks`** ツリーを開きます。
3. リスト内にある **`clean`** をダブルクリックして実行します（古いビルドキャッシュを削除します）。
4. 続けてリスト内にある **`build`** をダブルクリックして実行します。

### 📦 生成されたファイルの場所
ビルドが成功すると、プロジェクトのルート直下に `build/libs` フォルダが作成（または更新）され、その中に中身の詰まった正しい JAR ファイルが生成されます。

* **生成先:** `build/libs/BedrockSkinFixer-<version>.jar`(例: `BedrockSkinFixer-1.0.jar`。バージョンは `gradle.properties` の `version`)

この JAR ファイルを Minecraft サーバーの `plugins` フォルダに配置してください。

## 開発(IntelliJ IDEA で Claude Code を使う)

このリポジトリには、AI コーディングツール [Claude Code](https://docs.claude.com/ja/docs/claude-code/overview) 向けの作業ルールを書いた `CLAUDE.md` があります。IntelliJ IDEA で使う手順は次のとおりです。

1. Claude の有料プラン(Pro / Max)か、Anthropic API のアカウントを用意します。
2. Windows では、先に [Git for Windows](https://git-scm.com/downloads/win) をインストールします。
3. Claude Code 本体をインストールします。Windows では PowerShell で次を実行します。
   ```
   irm https://claude.ai/install.ps1 | iex
   ```
4. IntelliJ IDEA の「設定 → プラグイン → Marketplace」で「Claude Code」を検索してインストールし、IDE を再起動します。検索結果には Anthropic 以外が作った似た名前のプラグインも表示されます。プラグイン名の下に書かれた提供元が「Anthropic」になっているものを選んでください。
5. プロジェクトを開いて、ターミナルで `claude` を実行します(`Ctrl+Esc` でも起動できます)。初回はブラウザでログインします。

起動すると `CLAUDE.md` が自動で読み込まれ、このプロジェクトの設計方針に沿って作業します。

## ライセンス

[LICENSE](LICENSE) を参照してください。

## kubotan へのメモ

リポジトリを新規作成したら、**必ず Watch を設定すること**(忘れない!)。
GitHub の自動 Watch 機能は 2025 年 5 月に廃止されたため、設定しないと他の人が立てた issue や PR の通知が届かない。

1. リポジトリのページ右上の **「Watch」** を押す
2. **「Custom」** を選び、**Issues**、**Pull requests**、**Security alerts** にチェックを入れる

あわせて、リポジトリの **Settings → Advanced Security** で次の項目を ON にすること。

- **Private vulnerability reporting**: 脆弱性を非公開で報告してもらえるようにする
- **CodeQL analysis**: 「Set up」から **Default** を選び、コードの脆弱性を自動で検査する
- **Secret Protection**(Secret scanning)と **Push protection**: トークンなどの秘密情報がコミットに含まれていないか検査し、含まれる push を止める
- **Dependabot alerts**: 依存ライブラリの既知の脆弱性を知らせる(自作のリポジトリと、独自の変更を入れたフォークだけ。変更のないフォークは OFF のまま)
