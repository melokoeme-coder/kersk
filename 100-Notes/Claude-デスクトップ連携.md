---
title: Claude デスクトップ連携
created: 2026-09-19
updated: 2026-09-19
tags: [claude, obsidian, mcp, setup]
status: active
---

# Claude デスクトップ連携

デスクトップ版 Claude からこの Vault を直接読み書きするための設定手順。
現状は「Obsidian ⇄ GitHub ⇄ Claude（web）」の経路のみ。ここにローカル経路を追加する。

## 前提の整理

デスクトップには性格の違う 2 つの Claude がある。混同しないこと。

- Claude デスクトップアプリ（チャット画面）: MCP サーバー経由でローカルファイルにアクセスする。`CLAUDE.md` は自動では読まない。
- Claude Code（デスクトップアプリ / CLI）: フォルダを開いて直接編集する。`CLAUDE.md` を自動で読む。Git 操作も内蔵。

この Vault には `CLAUDE.md` を置いてあるので、ルールをそのまま活かせるのは Claude Code のほう。

## 選択肢

### 案 A: Claude デスクトップアプリ + Filesystem MCP サーバー

Vault のローカルフォルダを MCP 経由で渡す。公式手順があり、いちばん素直。

- 利点: 公式サーバー。Obsidian を起動していなくても動く。API キー不要。
- 欠点: Node.js が必要。バックリンクやタグ検索など Obsidian 固有の機能は使えない（ただのファイル操作）。`CLAUDE.md` は自動で読まれない。

### 案 B: Obsidian の Local REST API プラグイン内蔵の MCP サーバー

Obsidian 側が MCP サーバーになる。

- 利点: バックリンク、メタデータ、アクティブノートなど Obsidian 固有の情報を扱える。
- 欠点: Obsidian を起動している必要がある。API キー管理が必要。デスクトップアプリがリモート HTTP MCP に非対応のため `mcp-remote` を中継に挟む。自己署名証明書まわりで詰まることがある。

### 案 C: Claude Code（デスクトップ / CLI）でローカルの Vault フォルダを開く

- 利点: `CLAUDE.md` をそのまま適用できる。Git のコミット / push まで一気通貫。web 側の運用と完全に同じ。
- 欠点: チャットアプリの手軽さはない。ターミナル寄りの操作。

### 案 D: デスクトップアプリの GitHub コネクタ

- 利点: ローカル設定が不要。
- 欠点: ローカル連携ではない。結局 push / pull が要る。今の web 経路と大差なし。

## 推奨

まず案 C（Claude Code でフォルダを開く）。`CLAUDE.md` がそのまま効き、Git まで完結するため、いま構築した運用と齟齬が出ない。

チャット UI で気軽に Vault を触りたい場合だけ、案 A を追加する。両方入れても競合しない。

案 B は「バックリンクを辿って整理させたい」など Obsidian 固有の操作が必要になってから。

## 案 A の手順（Filesystem MCP）

1. Node.js をインストール（LTS 推奨）。確認は `node --version`。
2. Vault をローカルにクローン（未実施なら）。
   ```bash
   git clone https://github.com/melokoeme-coder/kersk.git
   ```
3. Claude デスクトップアプリのメニューバーから「Settings…」→ 左サイドバーの「Developer」→「Edit Config」。
   設定ファイルの場所:
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
4. 次の内容を書く。パスは絶対パスにすること。相対パスは動かない。

   macOS:
   ```json
   {
     "mcpServers": {
       "kersk-vault": {
         "command": "npx",
         "args": [
           "-y",
           "@modelcontextprotocol/server-filesystem",
           "/Users/ユーザー名/kersk"
         ]
       }
     }
   }
   ```

   Windows:
   ```json
   {
     "mcpServers": {
       "kersk-vault": {
         "command": "npx",
         "args": [
           "-y",
           "@modelcontextprotocol/server-filesystem",
           "C:\\Users\\ユーザー名\\kersk"
         ]
       }
     }
   }
   ```
5. Claude デスクトップアプリを完全終了して再起動（ウィンドウを閉じるだけでは反映されない）。
6. 入力欄左下の「Add files, connectors, and more」→「Connectors」→「Manage connectors」で `kersk-vault` が出れば成功。

### 案 A の注意

- 指定したフォルダの中だけにアクセスが限定される。Vault のパスだけを渡すこと。
- ファイル操作のたびに承認を求められる。
- `CLAUDE.md` は自動で読まれない。デスクトップアプリ側で Project を作り、`CLAUDE.md` の内容をプロジェクト指示に貼るか、会話の冒頭で「CLAUDE.md を読んでから作業して」と指示する。
- Claude が書いた変更は Obsidian の Git プラグインで push しないと web 側の Claude には見えない。

## 案 B の設定（必要になったら）

Obsidian コミュニティプラグイン「Local REST API」を入れて有効化。設定画面で API キーを取得。
既定ポートは HTTPS 27124、エンドポイントは `/mcp/`。

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": [
        "mcp-remote@latest",
        "https://127.0.0.1:27124/mcp/",
        "--header",
        "Authorization: Bearer <API キー>"
      ]
    }
  }
}
```

API キーはこのノートに書かない。

## つまずいたときの確認

- サーバーが出てこない: アプリを完全終了して再起動 / JSON の構文 / パスが絶対パスか。
- 手動で起動して切り分ける:
  ```bash
  npx -y @modelcontextprotocol/server-filesystem /Users/ユーザー名/kersk
  ```
- ログ:
  - macOS: `~/Library/Logs/Claude/mcp*.log`
  - Windows: `%APPDATA%\Claude\logs\mcp*.log`

## 出典

- https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-local-servers
- https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop
- https://github.com/coddingtonbear/obsidian-local-rest-api

UI の文言やメニュー位置はアプリのバージョンで変わる。合わない場合は要最新確認。
