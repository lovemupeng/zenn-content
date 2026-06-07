---
title: "Cursor / VS Code (Cline) に chotto.ai を設定する完全ガイド(2026年版)"
emoji: "🛠"
type: "tech"
topics: ["cursor", "vscode", "cline", "anthropic", "setup"]
published: true
---

:::message
🔔 最終ファクトチェック:**2026-05-09**
スクリーンショット付きの完全版は [chotto.ai/setup/cursor-vscode](https://chotto.ai/setup/cursor-vscode) で公開予定。
:::

## このガイドで分かること

Cursor IDE と VS Code (Cline 拡張機能) の API 接続先を chotto.ai に切り替えて、Claude Sonnet 4.6 / Haiku 4.5 を**最大 ~82% コスト削減**で使い続ける方法。どちらも 3 分で完了。最後に **cc-switch** によるワンクリック切替方法も紹介。

:::message
Claude Code で同じことをやりたい方は [Claude Code に chotto.ai を設定する完全ガイド] を参照してください。
:::

---

## TL;DR(2 ツールの設定先一覧)

| ツール | 設定場所 | Base URL | API Key 形式 |
|---|---|---|---|
| **Cursor** | Settings → Models → OpenAI API Key | `https://api.chotto.ai/v1` | `sk-...` |
| **VS Code + Cline** | Cline 設定 → API Provider → Anthropic | `https://api.chotto.ai` | `sk-...` |
| **VS Code + Continue** | `~/.continue/config.json` を編集 | `https://api.chotto.ai` | `sk-...` |
| **cc-switch** (任意) | chotto.ai console → "cc-switch にインポート" 一発 | (自動) | (自動) |

:::message alert
URL に `/v1` を付けるかは、ツールが内部で何を期待するかで決まります:
- **OpenAI 互換 SDK 系**(Cursor): `/v1` を含める
- **Anthropic SDK 系**(Cline, Continue): `/v1` を含めない
:::

---

## ステップ 0:chotto.ai に登録して API キーを発行(初回のみ、1 分)

1. https://chotto.ai/signup でメールアドレスを入力
2. ¥500 分の無料クレジットが自動付与される(クレジットカード不要)
3. console → API キー管理 →「新しいキーを発行」
4. `sk-...` で始まる文字列を**今すぐコピー**

---

## ステップ 1:Cursor IDE での設定(2 分)

Cursor は VS Code フォーク版の AI 統合エディタ。Settings から API キーを差し替え可能です。

### やること

1. Cursor を起動 → メニュー `Cursor` → `Settings`
2. 左メニュー `Models` をクリック
3. **「Override OpenAI Base URL」** または **「API Base URL」** という項目を見つける
4. 以下を入力:

```
API Base URL:  https://api.chotto.ai/v1
API Key:       sk-your-token-here
```

5. モデル一覧の入力欄に追加:
   - `chotto-pro`(または `claude-sonnet-4-6`)
   - `chotto-flash`(または `claude-haiku-4-5`)
6. **「Save」をクリック**

### 期待される結果

Cursor の右上モデル選択ドロップダウンに `chotto-pro` / `chotto-flash` が表示されます。チャット欄で何か質問してみて、応答が返ってくれば成功。

### よくある間違い

```
❌ https://api.chotto.ai(末尾の /v1 抜け)
❌ Authorization: Bearer sk-...(Cursor は Header 自動付与なので Bearer は不要)
✅ https://api.chotto.ai/v1
```

---

## ステップ 2:VS Code + Cline での設定(2 分)

Cline は VS Code の AI 拡張機能で、ファイル編集 / コマンド実行 / Git 操作を直接行えます。**Cursor より無料で柔軟**な代替として人気です。

### Cline のインストール(まだの場合)

1. VS Code 起動 → 拡張機能タブ
2. "**Cline**" を検索 → インストール
3. 左サイドバーに Cline アイコンが追加される

### chotto.ai の設定

1. Cline サイドバーを開く → 設定アイコン
2. **API Provider** から「**Anthropic**」を選択
3. 以下を入力:

```
Anthropic Base URL:   https://api.chotto.ai
Anthropic API Key:    sk-your-token-here
Model:                claude-sonnet-4-6
```

4. 保存

:::message alert
**Cline のための注意:`/v1` 抜きが正解**

Cline は内部で Anthropic 公式 SDK を使っており、SDK 側が自動的に `/v1/messages` を付与します。**base_url に `/v1` を含めると `/v1/v1/messages` になって 404 が出ます。**

```
❌ https://api.chotto.ai/v1   ← Cline で使うと 404
✅ https://api.chotto.ai      ← これが正解
```
:::

---

## ステップ 3:VS Code + Continue での設定(任意、1 分)

Continue.dev はオープンソースの AI コーディング拡張で、複数モデル切替を得意とします。

### 設定ファイル `~/.continue/config.json` に追記

```json
{
  "models": [
    {
      "title": "chotto.ai — Sonnet",
      "provider": "anthropic",
      "model": "claude-sonnet-4-6",
      "apiKey": "sk-your-token-here",
      "apiBase": "https://api.chotto.ai"
    },
    {
      "title": "chotto.ai — Haiku",
      "provider": "anthropic",
      "model": "claude-haiku-4-5",
      "apiKey": "sk-your-token-here",
      "apiBase": "https://api.chotto.ai"
    }
  ]
}
```

---

## ステップ 4(オプション):cc-switch でワンクリック切替

[**cc-switch**](https://github.com/farion1231/cc-switch) は Claude Code / Codex / Gemini CLI を一画面で管理する Electron 製のデスクトップツールです。**chotto.ai の console から「cc-switch にインポート」ボタンを押すと、3 ツール分の設定が一括で取り込まれます**。

### cc-switch をインストール

```bash
# macOS (Homebrew 経由)
brew install --cask cc-switch
```

または [GitHub Releases](https://github.com/farion1231/cc-switch/releases) から `.exe` / `.dmg` / `.AppImage` をダウンロード。

### chotto.ai から cc-switch へ一括インポート

1. chotto.ai console → API キー管理
2. インポートしたいキーの右側「**cc-switch にインポート**」ボタン
3. アプリ選択ダイアログでチェック:
   - ☑ Claude Code(claude)
   - ☑ Codex(OpenAI 互換)
   - ☑ Gemini CLI
4. 「**送信**」 → cc-switch が起動して自動取り込み

3 つのプロファイルが完成:
- **My Claude** → `https://api.chotto.ai`(Claude Code 用、/v1 なし)
- **My Codex** → `https://api.chotto.ai/v1`(OpenAI 互換 SDK 用、/v1 あり)
- **My Gemini** → `https://api.chotto.ai`(Gemini CLI 用、/v1 なし)

---

## トラブルシューティング

### ❌ Cursor:「Invalid API Key」「Authentication failed」

**原因 1:** API Base URL に `/v1` を含め忘れている

- ❌ `https://api.chotto.ai`
- ✅ `https://api.chotto.ai/v1`

**原因 2:** API Key が間違っている / 期限切れ → chotto.ai console で当該キーが有効か確認

### ❌ Cline:「404 Not Found on /v1/v1/messages」

**原因:** Base URL に `/v1` を含めてしまっている

**対処法:** Endpoint を `https://api.chotto.ai`(`/v1` なし)に変更

### ❌ Cursor:モデル選択ドロップダウンに `chotto-pro` が出てこない

**対処法:**
1. Settings → Models → "+ Add Model"
2. Model name に `chotto-pro` を手動入力
3. Save

---

## よくある質問

### Q: Cursor と Cline、どちらが良いですか?

A: **Cursor** は VS Code フォーク版で UI が洗練されており、有料プラン($20/月)で利用枠が付属。**Cline** は VS Code 拡張で完全 BYOK(自分の API キー必須)、無料。重ヘビーユース時のコスト面では **Cline + chotto.ai が最強**です。

### Q: 1 つの chotto.ai API キーで複数のツールから使えますか?

A: はい、API キー 1 本で **Claude Code / Cursor / Cline / Continue / 直接 cURL** など、すべて並行で使えます。残高は共有(1 つの ¥500 を全ツールで消費)。

### Q: VS Code の GitHub Copilot とは併用できますか?

A: **完全に併用可能**です。Copilot はインライン補完専門で、Cline / Continue とは UI が違うので干渉しません。

---

## 関連ガイド

- [Claude Code に chotto.ai を設定する完全ガイド](https://chotto.ai/setup/claude-code)
- [cc-switch で chotto.ai を 30 秒で 3 つの AI CLI に導入する完全ガイド](https://chotto.ai/setup/cc-switch)
- [プランと料金](https://chotto.ai/pricing)

---

:::message
**Disambiguation:** この記事の `chotto.ai` は株式会社ＴＩＥが運営する Claude SDK 互換の AI API ゲートウェイです。Shisa.ai の音声翻訳サービス `chotto.chat` とは別の独立した製品です。
:::
