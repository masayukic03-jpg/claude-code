---
description: 記事執筆チーム (リサーチャー3名 + 構成 + 編集長 + ライター) を編成して長尺記事を仕上げる
argument-hint: "<記事テーマ / 問い>"
---

# /write-article — 記事執筆チーム起動

厚みのある長尺記事 (4000 字以上) を複数エージェント協働で仕上げるスキル。
単発の短い下書きは `/write-draft` を使う。

## チーム編成

`.claude/agents/` に定義された 6 エージェントを協調実行する:

1. `article-researcher-dialectic` — テーゼ／アンチテーゼ／ジンテーゼ
2. `article-researcher-technical` — 技術・産業の事実ベース
3. `article-devils-advocate` — 批判的思考
4. `article-structure` — 3 本のリサーチを統合し構成案
5. `article-editor` — 4 軸レビュー (洞察 / 論理 / So What? / 構成)
6. `article-writer` — 編集長 FB を反映して執筆

## 実行フロー

```
(テーマ)
   │
   ├── article-researcher-dialectic   ┐
   ├── article-researcher-technical   │ 並列
   └── article-devils-advocate        ┘
                │
                ▼
        article-structure  (統合 → 構成案)
                │
                ▼
        article-editor  (構成レビュー)
                │
                ▼
        article-writer  (執筆)
                │
                ▼
        article-editor  (最終レビュー)
                │
                ▼
 output/articles/YYYY-MM-DD-<slug>.md
```

## 実行手順

1. **テーマ受領**: 引数があればそれ、無ければユーザーに 1 問で問いを確定させる。
2. **並列リサーチ**: Agent ツールで 3 リサーチャーを同時起動 (1 メッセージ内で 3 回並列呼び出し)。各エージェントは結果を要点リスト + 主要ソースで返す。
3. **構成**: `article-structure` に 3 つのリサーチ結果を渡し、構成案 (見出し / キーメッセージ / So What?) を得る。
4. **構成レビュー**: `article-editor` に 4 軸でスコアリング+改善点を出させる。スコアが基準未満なら構成をやり直す (最大 2 周)。
5. **執筆**: `article-writer` を起動。編集長 FB + 構成案を渡す。
6. **最終レビュー**: `article-editor` 最終パス。必要なら加筆修正。
7. **保存**: `output/articles/YYYY-MM-DD-<slug>.md` にフロントマター付きで書き出し。
8. **ユーザー報告**: 保存先、字数、スコア、主要な論点 3 つ。

## 注意

- 各エージェントはサブタスクとして独立コンテキストで走る。渡す情報はテーマ + 前段の要約のみに絞る。
- 長時間かかる場合は中間成果物 (構成案) をユーザーに見せて確認を取る。
