# CLAUDE.md から移した詳細

`CLAUDE.md` から原文のまま移した節。

## ディレクトリ構造（.claude/ の内訳）

```text
    ├── agents/           # カテゴリ別カスタムエージェント (9 個)
    │   ├── phase/        # フェーズ別ビルダー (brainstorm / poc-planner / behavior / task-decomposer / roadmap)
    │   ├── research/     # 調査系 (reference-researcher / sub-investigator)
    │   └── quality/      # 品質系 (doc-reviewer / gate-checker)
    ├── rules/            # 共通ルール (japanese / phase-gate / convention / delegation / delegation-impl / document-quality / phase-doc-criteria / github-actions / context-budget / worktree)
    ├── skills/           # ワークフロースキル (5 個) + upstream への symlink
    └── workflows/        # implement-issue-tree.js (.agents/skills/ への相対 symlink)
```
