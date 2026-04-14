# MCP セットアップ手順

このドキュメントは `.mcp.json` で参照している各 MCP サーバーのローカル接続手順をまとめたものです。
作業は **ローカル環境** で実施してください（サンドボックスでは OAuth が通りません）。

## 0. 準備

1. `.env.example` を `.env` にコピー:
   ```bash
   cp .env.example .env
   ```
2. Node.js 18+ と `npx` が利用可能なことを確認:
   ```bash
   node -v && npx -v
   ```
3. Claude Code を再起動すると `.mcp.json` が読み込まれる。

---

## 1. GitHub

### 手順
1. https://github.com/settings/tokens で **Fine-grained personal access token** を発行
2. 推奨スコープ: `repo`, `read:org`, `workflow`, `project`
3. `.env` の `GITHUB_PERSONAL_ACCESS_TOKEN` に貼り付け

### 接続テスト
Claude Code で:
> 自分のリポジトリ一覧を10件取得して

---

## 2. Google Calendar

### 手順
1. [Google Cloud Console](https://console.cloud.google.com/) で新規プロジェクトを作成
2. "APIs & Services" → "Library" で **Google Calendar API** を有効化
3. "OAuth consent screen" を設定（外部 / 自分だけ許可でOK）
4. "Credentials" → "Create Credentials" → "OAuth client ID" → Desktop app
5. `credentials.json` をダウンロードし、例えば `~/.claude/.gcal/credentials.json` に保存
6. `.env` の `GOOGLE_OAUTH_CREDENTIALS` にそのフルパスを記入
7. 初回起動時にブラウザで認可フローを通過させる

### 接続テスト
> 今日のカレンダー予定を取得して

---

## 3. Notion

### 手順
1. https://www.notion.so/my-integrations で "New integration" を作成
2. "Internal Integration Token" (`secret_xxx...`) を `.env` の `NOTION_API_KEY` に貼り付け
3. 対象の Notion ページ／データベースの右上 "…" → "Connections" から作成したインテグレーションを招待

### 接続テスト
> 連携済みの Notion データベースを一覧してみて

---

## 4. Google Sheets

Google Calendar と同じ `GOOGLE_OAUTH_CREDENTIALS` を利用します。

### 手順
1. Google Cloud Console で同プロジェクトに **Google Sheets API** を追加で有効化
2. 既存の `credentials.json` をそのまま利用可能
3. 初回起動時に Sheets 用スコープで再認可が要求されることがある

### 接続テスト
> 指定のスプレッドシート URL の Sheet1 を読んで

---

## 5. Slack

### 手順
1. https://api.slack.com/apps → "Create New App" → From scratch
2. "OAuth & Permissions" で **Bot Token Scopes** を付与:
   - `channels:history`
   - `channels:read`
   - `chat:write`
   - `users:read`
3. "Install to Workspace" を実行し、発行された Bot User OAuth Token (`xoxb-...`) を `.env` の `SLACK_BOT_TOKEN` に貼り付け
4. ワークスペース ID (`T0xxxxxxx`) を `SLACK_TEAM_ID` に設定
5. Bot を対象チャンネルに `/invite @your-app` で招待

### 接続テスト
> #general の直近10件のメッセージを取得して

---

## 6. Playwright

認証不要。初回起動時に Chromium がダウンロードされます。

### 手順
```bash
npx -y @playwright/mcp@latest --help
```

### 接続テスト
> https://example.com のスクリーンショットを撮って

---

## トラブルシューティング

| 症状 | 確認事項 |
|------|---------|
| `mcp server failed to start` | `npx` でそのパッケージを手動起動してみる。Node バージョン。 |
| Google 認可ループが終わらない | `credentials.json` のパスに日本語・スペースが含まれていないか。 |
| Notion "object_not_found" | 対象ページ／DB にインテグレーションを招待しているか。 |
| Slack `not_in_channel` | Bot を対象チャンネルに `/invite` したか。 |

---

## 参考

- [Claude Code: MCP の使い方](https://docs.claude.com/en/docs/claude-code/mcp)
- [Model Context Protocol 公式](https://modelcontextprotocol.io/)
