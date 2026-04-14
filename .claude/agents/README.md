# Agent Teams

このフォルダにはサブエージェントの定義を置きます。
Claude Code は `.claude/agents/*.md` を自動検出し、Agent ツールの `subagent_type` から呼び出せます。

## チーム 1: 記事執筆チーム (trigger: `/write-article`)

| ファイル | 役割 |
|----------|------|
| `article-researcher-dialectic.md` | テーゼ・アンチテーゼ・ジンテーゼの論考分析 |
| `article-researcher-technical.md` | 技術・産業の事実ベースの調査 |
| `article-devils-advocate.md` | 批判的思考 (Devil's Advocate) |
| `article-structure.md` | 3 本のリサーチを統合し構成案を設計 |
| `article-editor.md` | 4 軸レビュー (洞察 / 論理 / So What? / 構成) |
| `article-writer.md` | 編集長 FB を反映して原稿執筆 |

**フロー**: 3 リサーチャー並列 → 構成 → 編集長レビュー → ライター → 編集長最終レビュー

## チーム 2: 戦略分析チーム (trigger: `/strategy`)

| ファイル | 役割 |
|----------|------|
| `strategy-question-designer.md` | 問いを MECE に分解 |
| `strategy-market-research.md` | 市場規模・競合・トレンド調査 |
| `strategy-quant-analysis.md` | 財務・KPI の定量評価 |
| `strategy-design.md` | 戦略オプションを複数案設計 |
| `strategy-critical-review.md` | 各案の弱点・リスクを指摘 |

**フロー**: 問い設計 → (市場調査 ∥ 定量分析) → 戦略設計 → 批判レビュー
