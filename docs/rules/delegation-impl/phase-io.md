# phase エージェントの入出力（delegation-impl.md から移動）

[`.claude/rules/delegation-impl.md`](../../../.claude/rules/delegation-impl.md) の「入出力の受け渡し」節を原文のまま移したもの。

## 入出力の受け渡し

| 委譲先 | 主な入力 | 主な出力 |
|--------|---------|---------|
| `behavior` | `03-poc/` の検証結果・`01-brainstorm.md` の要件概要 | 優先度・ステータス付きビヘイビア（`<PREFIX>-N`）・画面／API／横断ファイル群 |
| `task-decomposer` | `04-behavior/` のビヘイビア（`<PREFIX>-N`） | 依存関係・担当区分・工数・対象ビヘイビアを含むタスク（TASK-N） |
| `roadmap` | `05-tasks.md` のタスク（TASK-N） | マイルストーン・タイムライン・着手判定欄 |
