---
title: "cc-switch で chotto.ai を 30 秒で 3 つの AI CLI に導入する完全ガイド"
emoji: "🔄"
type: "tech"
topics: ["claudecode", "codex", "gemini", "cc-switch", "setup"]
published: true
---

:::message
🔔 最終ファクトチェック:**2026-05-09**
スクリーンショット付きの完全版は [chotto.ai/setup/cc-switch](https://chotto.ai/setup/cc-switch) で公開予定。
:::

## このガイドで分かること

Claude Code、Codex(OpenAI CLI)、Gemini CLI — 3 つの主要 AI コーディング CLI を**1 つのデスクトップアプリで切替・管理**できる [cc-switch](https://github.com/farion1231/cc-switch) の使い方。chotto.ai console から**ワンクリック**で 3 ツール分の設定を取り込み、あとはメニューバーアイコンで瞬時切替できます。

## TL;DR

```
1. cc-switch をインストール
2. chotto.ai console で API キー右の "cc-switch にインポート" をクリック
3. Claude / Codex / Gemini をチェックして "送信"
4. cc-switch が起動して 3 プロファイル自動生成
5. 完了 — メニューバーから 1 クリック切替
```

---

## cc-switch とは?

**cc-switch** は farion1231 が開発するオープンソース(MIT)の Electron 製デスクトップアプリです。

### 解決する痛点

CLI ベースの AI コーディングツールが増えた 2026 年、開発者は同時に複数を使い分けています:

- **Claude Code**(Anthropic 公式)— `~/.config/claude/` に設定
- **Codex**(OpenAI 公式)— `~/.config/codex/` に設定
- **Gemini CLI**(Google 公式)— `~/.config/gemini/` に設定

それぞれ別のディレクトリ、別の環境変数、別の API キー。**切り替えるたびに環境変数を書き換える**作業が苦痛でした。

cc-switch はこの 3 ツール分の設定を 1 つの UI で管理し、**メニューバーから 1 クリックで切替**できるようにします。

### 主な機能

- 🔄 **プロファイル管理** — 複数のプロバイダー設定を保存・切替
- 🎯 **MCP サーバー管理** — MCP プロトコル経由のツール追加・削除
- 📝 **システムプロンプト管理** — プロジェクト別 / グローバルのカスタム指示
- 🧩 **Skills 拡張** — Claude Code Skills の有効化 / 無効化
- ⚡ **ワンクリック切替** — メニューバーアイコンからアクティブプロファイルを変更

:::message
cc-switch は **chotto.ai 専用ツールではありません**。Anthropic 公式 / OpenAI 公式 / Google 公式 + サードパーティのゲートウェイ(chotto.ai 含む)を等しく扱えます。
:::

---

## ステップ 1:cc-switch をインストール(1 分)

### macOS

```bash
# Homebrew 経由(推奨)
brew install --cask cc-switch
```

または [GitHub Releases](https://github.com/farion1231/cc-switch/releases) から `.dmg` をダウンロード。

### Windows / Linux

[GitHub Releases](https://github.com/farion1231/cc-switch/releases) から `.exe` / `.AppImage` / `.deb` / `.rpm` を選択。

### 起動確認

アプリを起動すると、メニューバー / システムトレイに cc-switch アイコンが追加されます。

---

## ステップ 2:chotto.ai console からワンクリックインポート(30 秒)

### やること

1. https://chotto.ai/console →「API キー管理」
2. インポートしたい API キーの右側、**「cc-switch にインポート」**ボタンをクリック
3. ダイアログで 3 つのツールを選択:
   - ☑ **Claude**(Claude Code 用)
   - ☑ **Codex**(OpenAI 互換 SDK 用)
   - ☑ **Gemini**(Gemini CLI 用)
4. 各ツールで使うモデル ID を入力(後で変更可):
   - Claude → `claude-sonnet-4-6` または `chotto-pro`
   - Codex → `chotto-pro`(OpenAI 互換層経由)
   - Gemini → `gemini-3-pro` または `chotto-pro`
5. 「**送信**」ボタン

### 期待される結果

ブラウザが `ccswitch://v1/import?...` URL を起動し、cc-switch アプリが自動的に開いて 3 つのプロファイルが追加されます:

- **My Claude** → `https://api.chotto.ai`(Claude Code 用)
- **My Codex** → `https://api.chotto.ai/v1`(OpenAI 互換用)
- **My Gemini** → `https://api.chotto.ai`(Gemini CLI 用)

:::message
`https://api.chotto.ai` と `https://api.chotto.ai/v1` の使い分け:
- Anthropic SDK / Gemini CLI:**`/v1` なし**(SDK が内部で `/v1/messages` を付与)
- OpenAI 互換 SDK / Codex:**`/v1` あり**(OpenAI 規約で base_url に `/v1` を含める)
:::

---

## ステップ 3:プロファイル切替の使い方(1 分)

### メニューバーから 1 クリック切替

cc-switch アイコンをクリック → アクティブにしたいプロファイルを選択。

切替時、cc-switch は以下を自動で行います:

- **Claude Code:** `~/.config/claude/` の設定ファイルを書き換え
- **Codex:** OpenAI CLI の設定を書き換え
- **Gemini CLI:** Gemini CLI の設定を書き換え
- **環境変数:** 必要に応じて `~/.zshrc` / `~/.bashrc` を更新

### 動作確認

新しいターミナルを開いて:

```bash
# Claude Code
claude --version
claude "Hello, please respond in Japanese"

# Codex(OpenAI CLI)
codex chat "Hello"

# Gemini CLI
gemini chat "Hello"
```

各ツールが chotto.ai 経由で動作していれば成功です。

---

## 手動でプロファイルを追加 / 編集

ワンクリックインポートを使わずに手動で設定したい場合:

1. cc-switch を起動 →「**+ 新規プロファイル**」
2. プロバイダー種別を選択(Claude / Codex / Gemini)
3. 以下を入力:

```
Name:         My chotto.ai Claude
Endpoint:     https://api.chotto.ai     (Anthropic SDK の場合 /v1 なし)
API Key:      sk-your-token-here
Model:        claude-sonnet-4-6
```

「**保存**」 → 同様に Codex / Gemini プロファイルも追加。

---

## トラブルシューティング

### ❌ ブラウザで「`ccswitch://` プロトコルは開けません」エラー

**原因:** cc-switch がインストールされていない、またはデフォルトハンドラー未登録

**対処法:**

1. cc-switch アプリをインストール / 再起動
2. macOS の場合:**設定 → プライバシーとセキュリティ → デフォルトのアプリ** で `ccswitch://` のハンドラーを cc-switch に設定
3. それでもダメなら、chotto.ai console の「**JSON をコピー**」ボタンで JSON を取得 → cc-switch の「**JSON から取り込み**」に貼り付け

### ❌ 切替後も古いプロバイダーに接続される

**原因:** ターミナルが古い環境変数をキャッシュしている

**対処法:**

```bash
# 新しいターミナルウィンドウを開く
# または既存ウィンドウで shell config を再読み込み
source ~/.zshrc    # zsh の場合
source ~/.bashrc   # bash の場合
```

### ❌ Codex プロファイルで「invalid base_url」エラー

**原因:** Codex(OpenAI CLI)は base_url に **`/v1` が必須**だが、抜けている

**対処法:** cc-switch でプロファイル編集 → Endpoint を `https://api.chotto.ai/v1` に変更。

### ❌ Claude Code プロファイルで「404 on /v1/v1/messages」

**原因:** Claude Code(Anthropic SDK ベース)は base_url に **`/v1` を含めるとダブる**

**対処法:** cc-switch でプロファイル編集 → Endpoint を `https://api.chotto.ai`(`/v1` なし)に変更。

---

## cc-switch + chotto.ai の隠れたメリット

### 1. API キーは 1 本で全部

3 つの CLI ツールで同じ chotto.ai API キーを共有。残高 ¥500(または充電額)は全ツールから共有消費されます。公式 3 社契約と違い、**請求書 / 決済 / インボイス管理が 1 つで済みます**。

### 2. 別プロジェクト別プロファイル管理

例えば「クライアント A 用のキー」「個人用のキー」をそれぞれ chotto.ai console で発行 → cc-switch に複数プロファイルとして登録 → プロジェクト切替時にワンクリックで API キーも切替。

### 3. オフィシャル / chotto.ai の併用

cc-switch は chotto.ai 専用ではないので、Anthropic 公式キーや OpenAI 公式キーも同じツールで管理可能。**「機密プロジェクトは公式直接、一般用途は chotto.ai」**という使い分けもしやすい。

---

## よくある質問

### Q: cc-switch は有料ですか?

A: 完全無料(MIT ライセンスのオープンソース)です。[GitHub](https://github.com/farion1231/cc-switch) でソースコードも公開されています。

### Q: chotto.ai 経由でも Anthropic 公式と同じ機能が使えますか?

A: はい、Anthropic Messages API、ストリーミング(SSE)、ツール使用、prompt caching、すべて Anthropic 公式 SDK と同等に動作します。

### Q: cc-switch でプロファイルを暗号化保存できますか?

A: cc-switch は OS のキーチェーンに API キーを保存します(macOS Keychain / Windows Credential Manager / Linux Secret Service)。

---

## 次のステップ

- [Claude Code に chotto.ai を設定する完全ガイド](https://chotto.ai/setup/claude-code)
- [Cursor / VS Code (Cline) に chotto.ai を設定する完全ガイド](https://chotto.ai/setup/cursor-vscode)
- [プランと料金](https://chotto.ai/pricing)

---

## まとめ

- **cc-switch は無料のオープンソース** — Claude Code / Codex / Gemini CLI 3 ツールを統合管理
- **chotto.ai console から 1 クリック**で 3 プロファイル自動生成
- **API キー 1 本** + 1 つの請求書で全部使える
- **メニューバーから 1 クリック切替** — 環境変数編集の苦痛から解放

→ [chotto.ai で無料登録(¥500 即時付与、CC 不要)](https://chotto.ai)

---

## 参考リンク

- [cc-switch GitHub リポジトリ](https://github.com/farion1231/cc-switch)
- [Claude Code 公式ドキュメント](https://docs.anthropic.com/en/docs/claude-code)
- [Codex CLI 公式ドキュメント](https://platform.openai.com/docs/codex)

---

:::message
**Disambiguation:** この記事の `chotto.ai` は株式会社ＴＩＥが運営する Claude SDK 互換の AI API ゲートウェイです。Shisa.ai の音声翻訳サービス `chotto.chat` とは別の独立した製品です。
:::
