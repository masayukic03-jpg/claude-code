---
description: 戦略分析チーム (問い設計 + 市場調査 + 定量分析 + 戦略設計 + 批判レビュー) を編成して戦略オプションを整理する
argument-hint: "<分析したい問い / 論点>"
---

# /strategy — 戦略分析チーム起動

事業・サービス・意思決定に関する問いを複数エージェントで多面的に分析するスキル。

## チーム編成

`.claude/agents/` に定義された 5 エージェント:

1. `strategy-question-designer` — 問いを MECE に分解
2. `strategy-market-research` — 市場規模・競合・トレンド
3. `strategy-quant-analysis` — 財務・KPI の定量評価
4. `strategy-design` — 戦略オプションを複数案設計
5. `strategy-critical-review` — 各案の弱点・リスクを指摘

## 実行フロー

```
(問い)
   │
   ▼
strategy-question-designer  (問いの構造化)
   │
   ├── strategy-market-research  ┐
   └── strategy-quant-analysis   ┘ 並列
           │
           ▼
strategy-design  (オプション 2-3 案)
           │
           ▼
strategy-critical-review  (弱点・前提の揺さぶり)
           │
           ▼
output/digest/strategy-YYYY-MM-DD-<slug>.md
```

## 実行手順

1. **問い受領**: 引数があればそれ、無ければユーザーに 1 文で問いを確定させる。
2. **問い構造化**: `strategy-question-designer` に渡し、サブ問いと評価基準を設計させる。
3. **並列調査**: `strategy-market-research` と `strategy-quant-analysis` を同時起動。
4. **戦略設計**: 集まった情報から `strategy-design` が 2-3 案を提示 (各案: 狙い / 想定効果 / 必要リソース / 想定期間)。
5. **批判レビュー**: `strategy-critical-review` が各案の前提・リスク・反証可能性を指摘。
6. **統合 & 保存**: `output/digest/strategy-YYYY-MM-DD-<slug>.md` に
   - 元の問い
   - サブ問い / 評価基準
   - 調査サマリ
   - 戦略オプション比較表
   - 各案のリスク
   - 暫定推奨 + 根拠
   を書き出す。
7. **ユーザー報告**: 保存先と推奨案の概要を返す。

## 注意

- 顧客固有の定量データを扱う場合、保存先に機密タグを明記し、公開しないこと。
- 最終意思決定は必ずユーザーが行う。このスキルは "整理" まで。
