# NotebookLM CLI & MCP Server

[![Read in English](https://img.shields.io/badge/Language-English-blue)](README.md)

![NotebookLM MCP Header](docs/media/header.jpg)

[![PyPI version](https://img.shields.io/pypi/v/notebooklm-mcp-cli)](https://pypi.org/project/notebooklm-mcp-cli/)
[![PyPI downloads](https://img.shields.io/pypi/dm/notebooklm-mcp-cli)](https://pypistats.org/packages/notebooklm-mcp-cli)
[![Total downloads](https://static.pepy.tech/badge/notebooklm-mcp-cli)](https://pepy.tech/projects/notebooklm-mcp-cli)
[![Python](https://img.shields.io/pypi/pyversions/notebooklm-mcp-cli)](https://pypi.org/project/notebooklm-mcp-cli/)
[![License](https://img.shields.io/pypi/l/notebooklm-mcp-cli)](https://github.com/jacob-bd/notebooklm-mcp-cli/blob/main/LICENSE)

> 🎉 **2026年1月 — メジャーアップデート！** 本プロジェクトは完全にリファクタリングされ、**NotebookLM-MCP** と **NotebookLM-CLI** が単一の強力なパッケージに統合されました。一度のインストールで、CLI (`nlm`) と MCP サーバー (`notebooklm-mcp`) の両方が利用可能です。詳細は [CLI ガイド](docs/CLI_GUIDE.md) および [MCP ガイド](docs/MCP_GUIDE.md) をご覧ください。

**Google NotebookLM へのプログラムアクセス** — コマンドラインインターフェース (CLI) または Model Context Protocol (MCP) サーバー経由で利用可能です。

> **注意:** Pro/無料版アカウントで動作確認済みです。NotebookLM Enterprise アカウントでも動作する可能性がありますが、未テストです。

📺 **デモ動画を見る**

### MCP デモ

| **概要** | **Claude デスクトップ** | **Perplexity デスクトップ** | **MCP スーパーアシスタント** |
|:---:|:---:|:---:|:---:|
| [![General](https://img.youtube.com/vi/d-PZDQlO4m4/mqdefault.jpg)](https://www.youtube.com/watch?v=d-PZDQlO4m4) | [![Claude](https://img.youtube.com/vi/PU8JhgLPxes/mqdefault.jpg)](https://www.youtube.com/watch?v=PU8JhgLPxes) | [![Perplexity](https://img.youtube.com/vi/BCKlDNg-qxs/mqdefault.jpg)](https://www.youtube.com/watch?v=BCKlDNg-qxs) | [![MCP SuperAssistant](https://img.youtube.com/vi/7aHDbkr-l_E/mqdefault.jpg)](https://www.youtube.com/watch?v=7aHDbkr-l_E) |

### CLI デモ

| **CLI 概要** | **CLI, MCP & スキル詳細** | **最新: セットアップ, Doctor & ワンクリックインストール** |
|:---:|:---:|:---:|
| [![CLI Overview](https://img.youtube.com/vi/XyXVuALWZkE/mqdefault.jpg)](https://www.youtube.com/watch?v=XyXVuALWZkE) | [![CLI, MCP & Skills](https://img.youtube.com/vi/ZQBQigFK-E8/mqdefault.jpg)](https://www.youtube.com/watch?v=ZQBQigFK-E8) | [![Latest: Setup, Doctor & mcpb](https://img.youtube.com/vi/5tOUilBTJ3Q/mqdefault.jpg)](https://www.youtube.com/watch?v=5tOUilBTJ3Q) |


## 2つの利用方法

### 🖥️ コマンドラインインターフェース (CLI)

スクリプト作成、自動化、または対話的な利用のために、ターミナルで直接 `nlm` を使用します：

```bash
nlm notebook list                              # 全ノートブックを一覧表示
nlm notebook create "Research Project"         # ノートブックを作成
nlm source add <notebook> --url "https://..."  # ソースを追加
nlm audio create <notebook> --confirm          # ポッドキャストを作成
nlm download audio <notebook> <artifact-id>    # 音声ファイルをダウンロード
nlm share public <notebook>                    # 公開リンクを有効化
```

包括的な AI アシスタントドキュメントを確認するには `nlm --ai` を実行してください。

### 🤖 MCP サーバー (AI エージェント用)

AI アシスタント (Claude, Gemini, Cursor など) を NotebookLM に接続します：

```bash
# 自動セットアップ — 各ツールに適切な設定を選択
nlm setup add claude-code
nlm setup add gemini
nlm setup add cursor
nlm setup add cline
nlm setup add antigravity
```
```

その後、自然言語で使用します：*"量子コンピュータについてのノートブックを作成して、ポッドキャストを生成して"*

## 機能

| 機能 | CLI コマンド | MCP ツール |
|---|---|---|
| ノートブック一覧 | `nlm notebook list` | `notebook_list` |
| ノートブック作成 | `nlm notebook create` | `notebook_create` |
| ソース追加 (URL, テキスト, ドライブ, ファイル) | `nlm source add` | `source_add` |
| ノートブックへのクエリ (AI チャット) | `nlm notebook query` | `notebook_query` |
| スタジオコンテンツ作成 (音声, 動画など) | `nlm studio create` | `studio_create` |
| アーティファクトのダウンロード | `nlm download <type>` | `download_artifact` |
| Web/ドライブ リサーチ | `nlm research start` | `research_start` |
| ノートブック共有 | `nlm share public/invite` | `notebook_share_*` |
| ドライブソースの同期 | `nlm source sync` | `source_sync_drive` |
| AI ツールの設定 | `nlm setup add/remove/list` | — |
| AI スキルのインストール | `nlm skill install/update` | — |
| 問題の診断 | `nlm doctor` | — |

📚 **詳細ドキュメント:**
- **[CLI ガイド](docs/CLI_GUIDE.md)** — 完全なコマンドリファレンス
- **[MCP ガイド](docs/MCP_GUIDE.md)** — 全29個の MCP ツールと例
- **[認証](docs/AUTHENTICATION.md)** — セットアップとトラブルシューティング
- **[API リファレンス](docs/API_REFERENCE.md)** — 貢献者向け内部 API ドキュメント

## 重要な免責事項

この MCP および CLI は以下の **内部 API** を使用しています：
- ドキュメント化されておらず、予告なく変更される可能性があります
- ブラウザからのクッキー抽出が必要です (そのためのツールを用意しています！)

個人的/実験的な目的で、自己責任において使用してください。

## インストール

> 🆕 **Claude デスクトップユーザー:** [拡張機能をダウンロード](https://github.com/jacob-bd/notebooklm-mcp-cli/releases/latest) (`.mcpb` ファイル) → ダブルクリック → 完了！ 設定不要のワンクリックインストールです。

PyPI からインストールします。この単一パッケージには **CLI と MCP サーバーの両方** が含まれています：

### uv を使用 (推奨)
```bash
uv tool install notebooklm-mcp-cli
```

### uvx を使用 (インストールなしで実行)
```bash
uvx --from notebooklm-mcp-cli nlm --help
uvx --from notebooklm-mcp-cli notebooklm-mcp
```

### pip を使用
```bash
pip install notebooklm-mcp-cli
```

### pipx を使用
```bash
pipx install notebooklm-mcp-cli
```

**インストール後、以下が利用可能になります:**
- `nlm` — コマンドラインインターフェース
- `notebooklm-mcp` — AI アシスタント用 MCP サーバー

<details>
<summary>代替手段: ソースからインストール</summary>

```bash
# リポジトリをクローン
git clone https://github.com/jacob-bd/notebooklm-mcp-cli.git
cd notebooklm-mcp

# uv でインストール
uv tool install .
```
</details>

## アップグレード

```bash
# uv を使用
uv tool upgrade notebooklm-mcp-cli

# pip を使用
pip install --upgrade notebooklm-mcp-cli

# pipx を使用
pipx upgrade notebooklm-mcp-cli
```

アップグレード後、更新された MCP サーバーに再接続するために AI ツールを再起動してください：

- **Claude Code:** アプリケーションを再起動するか、`/mcp` を使用して再接続
- **Cursor:** アプリケーションを再起動
- **Gemini CLI:** CLI セッションを再起動

## 旧バージョンからのアップグレード

以前に CLI と MCP パッケージを **個別に** インストールしていた場合、統合パッケージへの移行が必要です。

### ステップ 1: インストール済みのものを確認

```bash
uv tool list | grep notebooklm
```

**削除すべき旧パッケージ:**
| パッケージ | 説明 |
|---|---|
| `notebooklm-cli` | 古い CLI 専用パッケージ |
| `notebooklm-mcp-server` | 古い MCP 専用パッケージ |

### ステップ 2: 旧パッケージのアンインストール

```bash
# 古い CLI パッケージを削除 (インストールされている場合)
uv tool uninstall notebooklm-cli

# 古い MCP パッケージを削除 (インストールされている場合)
uv tool uninstall notebooklm-mcp-server
```

### ステップ 3: 統合パッケージの再インストール

旧パッケージを削除した後、シンボリックリンクを修正するために再インストールします：

```bash
uv tool install --force notebooklm-mcp-cli
```

> **なぜ `--force`？** 複数のパッケージが同じ実行ファイルを提供する場合、`uv` はアンインストール後に壊れたシンボリックリンクを残すことがあります。`--force` フラグはクリーンなシンボリックリンクを保証します。

### ステップ 4: インストールの確認

```bash
uv tool list | grep notebooklm
```

以下のように表示されるはずです：
```
notebooklm-mcp-cli v0.2.0
- nlm
- notebooklm-mcp
```

### ステップ 5: 再認証

既存のクッキーはそのまま機能するはずですが、認証の問題が発生した場合は：

```bash
nlm login
```

> **注意:** MCP サーバーの設定 (Claude Code, Cursor など) を変更する必要はありません — 実行ファイル名 `notebooklm-mcp` は同じです。

## アンインストール

MCP を完全に削除するには：

```bash
# uv を使用
uv tool uninstall notebooklm-mcp-cli

# pip を使用
pip uninstall notebooklm-mcp-cli

# pipx を使用
pipx uninstall notebooklm-mcp-cli

# キャッシュされた認証トークンとデータを削除 (オプション)
rm -rf ~/.notebooklm-mcp-cli
```

AI ツールからも削除してください：

```bash
nlm setup remove claude-code
nlm setup remove cursor
# ... または設定済みの任意のツール
```

## 認証

CLI または MCP を使用する前に、NotebookLM で認証を行う必要があります：

### CLI 認証 (推奨)

```bash
# 自動モード: Chrome を起動し、ログインするとクッキーが自動的に抽出されます
nlm login

# 認証済みか確認
nlm login --check

# 名前付きプロファイルを使用 (複数の Google アカウント用)
nlm login --profile work
nlm login --profile personal

# 手動モード: ファイルからクッキーをインポート
nlm login --manual --file cookies.txt

# 外部 CDP プロバイダー (例: OpenClaw 管理ブラウザ)
nlm login --provider openclaw --cdp-url http://127.0.0.1:18800
```

**プロファイル管理:**
```bash
nlm login --check                    # 現在の認証ステータスを表示
nlm login switch <profile>           # デフォルトプロファイルを切り替え
nlm login profile list               # メールアドレス付きで全プロファイルを一覧表示
nlm login profile delete <profile>   # プロファイルを削除
nlm login profile rename <old> <new> # プロファイル名を変更
```

各プロファイルは独自の隔離された Chrome セッションを持つため、複数の Google アカウントに同時にログインできます。

### スタンドアロン認証ツール

MCP サーバーのみが必要な場合 (CLI 不要)：

```bash
nlm login              # 自動モード (Chrome を起動)
nlm login --manual     # 手動ファイルモード
```

**仕組み:** 自動モードでは専用の Chrome プロファイルが起動し、Google にログインするとクッキーが自動的に抽出されます。ログイン状態は将来の認証リフレッシュのために保持されます。

詳細な手順とトラブルシューティングについては、**[docs/AUTHENTICATION.md](docs/AUTHENTICATION.md)** を参照してください。

## MCP 設定

> **⚠️ コンテキストウィンドウの警告:** この MCP は **29個のツール** を提供します。コンテキストを節約するため、NotebookLM を使用しないときは無効にしてください。Claude Code では `@notebooklm-mcp` で切り替えられます。

### 自動セットアップ (推奨)

`nlm setup` を使用して AI ツール用に MCP サーバーを自動設定します — 手動での JSON 編集は不要です：

```bash
# サポートされているツールに追加
nlm setup add claude-code
nlm setup add claude-desktop
nlm setup add gemini
nlm setup add cursor
nlm setup add windsurf

# 設定されているツールを確認
nlm setup list

# インストールと認証の問題を診断
nlm doctor
```

### AI スキルのインストール (オプション)

ツールを効果的に使用できるよう、AI アシスタント用の NotebookLM エキスパートガイドをインストールします。**Cline**, **Antigravity**, **OpenClaw**, **Codex**, **OpenCode**, **Claude Code**, **Gemini CLI** でサポートされています。

```bash
# スキルファイルをインストール
nlm skill install cline
nlm skill install openclaw
nlm skill install codex
nlm skill install antigravity

# スキルを更新
nlm skill update
```

### ツールから削除

```bash
nlm setup remove claude-code
```

### uvx を使用 (インストール不要)

パッケージをインストールしたくない場合は、`uvx` を使用してオンザフライで実行できます：

```bash
# CLI コマンドを直接実行
uvx --from notebooklm-mcp-cli nlm setup add cursor
uvx --from notebooklm-mcp-cli nlm login
```

JSON 設定を使用するツールの場合は、uvx を指定します：
```json
{
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "uvx",
      "args": ["--from", "notebooklm-mcp-cli", "notebooklm-mcp"]
    }
  }
}
```

<details>
<summary>手動セットアップ (お好みの場合)</summary>

**Claude Code / Gemini CLI** は独自の CLI 経由での MCP サーバー追加をサポートしています：
```bash
claude mcp add --scope user notebooklm-mcp notebooklm-mcp
gemini mcp add --scope user notebooklm-mcp notebooklm-mcp
```

**Cursor / Windsurf** は `PATH` からコマンドを解決するため、コマンド名だけで十分です：
```json
{
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "notebooklm-mcp"
    }
  }
}
```

| ツール | 設定ファイルの場所 |
|---|---|
| Cursor | `~/.cursor/mcp.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |

**Claude Desktop / VS Code** は `PATH` を解決しない場合があるため、バイナリへのフルパスを使用してください：
```json
{
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "/full/path/to/notebooklm-mcp"
    }
  }
}
```

パスは以下で確認できます：`which notebooklm-mcp`

| ツール | 設定ファイルの場所 |
|---|---|
| Claude Desktop | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| VS Code | `~/.vscode/mcp.json` |

</details>

📚 **設定の詳細:** [MCP ガイド](docs/MCP_GUIDE.md) — サーバーオプション、環境変数、HTTP トランスポート、マルチユーザー設定、コンテキストウィンドウ管理。

## できること

AI ツール (Claude Code, Cursor, Gemini CLI) と自然言語でチャットするだけです。以下は例です：

### リサーチ & 発見

- "私の NotebookLM ノートブックをすべてリストして"
- "'AI戦略リサーチ' という新しいノートブックを作成して"
- "'エンタープライズ AI ROI 指標' について Web リサーチを開始し、見つかったソースを表示して"
- "'クラウド市場のトレンド' について詳細なリサーチを行い、トップ10のソースをインポートして"
- "Google ドライブから 'プロダクトロードマップ' に関するドキュメントを検索してノートブックを作成して"

### コンテンツの追加

- "この URL をノートブックに追加して: https://example.com/article"
- "Kubernetes に関するこの YouTube 動画をノートブックに追加して"
- "私のミーティングメモをテキストソースとしてこのノートブックに追加して"
- "この Google ドキュメントを私のリサーチノートブックにインポートして"

### AI による分析

- "このノートブックの主な発見は何？"
- "これらすべてのソースにわたる主な議論を要約して"
- "このソースはセキュリティのベストプラクティスについて何と言っている？"
- "このノートブックが何についてか、AI による要約を取得して"
- "より長い回答を行う学習ガイドスタイルを使用するようにチャットを設定して"

### コンテンツ生成

- "このノートブックの深掘り形式の音声ポッドキャスト概要を作成して"
- "クラシックなビジュアルスタイルの動画解説を生成して"
- "これらのソースからブリーフィング資料を作成して"
- "学習用のフラッシュカードを作成して、難易度は中で"
- "横向きのインフォグラフィックを生成して"
- "リサーチソースからマインドマップを構築して"
- "このノートブックからスライドデッキプレゼンテーションを作成して"

### スマート管理

- "どの Google ドライブソースが古くなっているか確認し、同期して"
- "このノートブック内のすべてのソースと、その鮮度ステータスを表示して"
- "このソースをノートブックから削除して"
- "音声概要の生成ステータスを確認して"

### 共有 & コラボレーション

- "このノートブックの共有設定を表示して"
- "リンクを知っている全員が閲覧できるように、このノートブックを公開して"
- "このノートブックへの公開アクセスを無効にして"
- "user@example.com を編集者としてこのノートブックに招待して"
- "閲覧者を私のリサーチノートブックに追加して"

**プロのヒント:** スタジオコンテンツ (音声、動画、レポートなど) を作成した後、生成が完了するとダウンロード URL を取得するためにステータスをポーリングしてください。

## 認証ライフサイクル

| コンポーネント | 期間 | 更新 |
|---|---|---|
| クッキー | ~2-4週間 | ヘッドレス Chrome 経由で自動更新 (プロファイルが保存されている場合) |
| CSRF トークン | ~数分 | リクエスト失敗時に毎回自動更新 |
| セッション ID | MCP セッションごと | MCP 開始時に自動抽出 |

**v0.1.9+**: サーバーはトークンの有効期限を自動的に処理します：
1. 有効期限切れ時に CSRF トークンを即座に更新
2. 外部で更新された場合、ディスクからクッキーをリロード
3. 保存されたログインプロファイルがある場合、ヘッドレス Chrome 認証を実行

また、`refresh_auth()` を呼び出してトークンを明示的にリロードすることも可能です。

自動更新に失敗した場合 (Google ログインが完全に期限切れの場合)、再度 `nlm login` を実行してください。

## トラブルシューティング

### `uv tool upgrade` が最新バージョンをインストールしない

**症状:**
- `uv tool upgrade notebooklm-mcp-cli` を実行しても古いバージョン (例: 0.1.9 ではなく 0.1.5) がインストールされる
- `uv cache clean` でも解決しない

**原因:** `uv tool upgrade` は元のインストール時のバージョン制約を尊重します。最初に古いバージョンや制約付きでインストールした場合、`upgrade` は設計上その範囲内に留まります。

**解決策 — 強制再インストール:**
```bash
uv tool install --force notebooklm-mcp-cli
```

これはキャッシュされた制約をバイパスし、PyPI から絶対的な最新バージョンをインストールします。

**確認:**
```bash
uv tool list | grep notebooklm
# 表示されるはずです: notebooklm-mcp-cli v0.1.9 (または最新)
```


## 制限事項

- **レート制限**: 無料枠は ~50 クエリ/日
- **公式サポートなし**: API は予告なく変更される可能性があります
- **クッキーの有効期限**: 数週間ごとにクッキーを再抽出する必要があります

## 貢献

詳細な API ドキュメントと新機能の追加方法については [CLAUDE.md](CLAUDE.md) を参照してください。

## Vibe Coding Alert (AI コーディングについて)

完全な透明性：このプロジェクトは AI コーディングアシスタントを使用した非開発者によって構築されました。経験豊富な Python 開発者であれば、このコードベースを見て顔をしかめるかもしれません。それでも構いません。

ここでの目標は、個人的な要望（NotebookLM へのプログラムアクセス）を満たし、その過程で学ぶことでした。コードは機能しますが、長年の経験だけが提供できるパターン、最適化、または優雅さが欠けている可能性があります。

**ここであなたの出番です。** 何か気になる点があれば、ただタブを閉じるのではなく、貢献することを検討してください。人間の専門知識がかけがえのないものであるため、これはオープンソースになっています。リファクタリング、より良いエラー処理、型ヒント、アーキテクチャのガイダンスなど、PR や Issue は大歓迎です。

コードレビューを通じて AI 支援開発者を指導する機会だと考えてください。経験豊富な開発者が知識を共有することで、私たち全員が利益を得られます。

## クレジット

以下の方々に感謝します：
- **Le Anh Tuan** ([@latuannetnam](https://github.com/latuannetnam)) HTTP トランスポート、デバッグログシステム、パフォーマンス最適化への貢献。
- **David Szabo-Pele** ([@davidszp](https://github.com/davidszp)) `source_get_content` ツールと Linux 認証の修正。
- **saitrogen** ([@saitrogen](https://github.com/saitrogen)) リサーチポーリングクエリのフォールバック修正。
- **VooDisss** ([@VooDisss](https://github.com/VooDisss)) マルチブラウザ認証の改善。
- **codepiano** ([@codepiano](https://github.com/codepiano)) 認証 CLI の設定可能な DevTools タイムアウト。
- **Tony Hansmann** ([@997unix](https://github.com/997unix)) `nlm setup` および `nlm doctor` コマンドと CLI ガイドドキュメントへの貢献。


## スター履歴

[![Star History Chart](https://api.star-history.com/svg?repos=jacob-bd/notebooklm-mcp-cli&type=Date)](https://star-history.com/#jacob-bd/notebooklm-mcp-cli&Date)

## ライセンス

[MIT License](LICENSE)
