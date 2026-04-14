---
description: 1週間の業務・成果をまとめた週次レポートを output/digest/ に保存する
argument-hint: "[任意: 対象週 YYYY-Www  例: 2026-W15]"
---

# /weekly-report — 週次レポート

過去 1 週間の動きを集約してダイジェストを作成するスキル。

## 集約対象

1. **DAILY.md** の過去 7 日分エントリ — 工程表・タスク・ログ・持ち越し
2. **GitHub**: `mcp__github__list_issues` で 直近 7 日に close した Issue / 新規作成した Issue
3. **output/articles/**: 同期間に作成・更新された記事
4. **output/trends/**: 同期間に収集したトレンド
5. **02_finance/**: 同期間の請求・入金 (ファイル更新日で判定)
6. **03_projects/**: 各プロジェクトの README.md から直近コミットに相当する変更

## 実行手順

1. **対象週決定**: 引数があればそれ、無ければ今週 (月曜始まり)。
2. **各ソース集約**: 上記 1–6 を順に取得。
3. **構造化**:
   - 完了したこと (What we shipped)
   - 継続中・翌週へ (In-flight)
   - 学び・気づき (Insights)
   - 数字 (請求、SNS, 執筆本数など分かる範囲)
   - リスク / ブロッカー
4. **保存**: `output/digest/YYYY-Www.md` として書き出し (既存があれば追記ではなく再生成し上書き確認)。
   フォーマット:
   ```markdown
   # 週次ダイジェスト YYYY-Www (YYYY-MM-DD 〜 YYYY-MM-DD)

   ## Shipped
   - …

   ## In-flight
   - …

   ## Insights
   - …

   ## Numbers
   - …

   ## Risks / Blockers
   - …

   ## 来週のフォーカス (提案)
   - …
   ```
5. **ユーザー報告**: 保存パスと要約 5 行をチャットに返す。

## 注意

- 公開はしない (個人用)。ただし顧客名は一般化してもよい (後で共有資料へ流用する可能性があるため)。
