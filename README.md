# agentic

agent 主導開発のベーステンプレート

AI エージェントが複数のタスクを並行して進める開発で、状態・判断・証拠をリポジトリ内に残し、セッションが変わっても続きから再開するための雛形

## 構造

```text
.
├── AGENTS.md.example          運用ルール、導入先の AGENTS.md になる
├── docs/
│   └── dev/
│       ├── status.md           再開メモとタスク台帳
│       ├── user-feedback.md    ユーザー発言の原簿
│       ├── user-decisions.md   人間の判断が要る問い
│       ├── preferences.md      ユーザーの好み
│       ├── decisions.md        設計判断の理由
│       └── log.md              出来事の時系列
├── skills/
│   ├── fastsh/                 fastsh MCP の使い分け
│   ├── japanese-writing/       専門用語の直訳や不自然な日本語を防ぐ
│   ├── rtk/                    rtk の対応コマンド
│   ├── ui-quality/             AI がやりがちな UI の失敗を防ぐ確認事項
│   └── vision-inspection/      WebUI と 3D の見た目を精査する skill、単独でも利用可
├── SETUP.md                    導入と移行の手順
└── .gitignore.example          除外設定の例
```

作業中に増えるもの

```text
docs/dev/tasks/T-1.md           台帳の一行に収まらない受入条件
docs/dev/archive/list-title-1/  T-1 の要約と代表画像
docs/dev/archive/               過去の台帳と旧文書
.work/list-title-1/             T-1 の作業ツリーと実行証拠
.work/shared-xxxx/               複数タスクの共用作業場
```

## 仕組み

- メインのエージェントは配分・判断・統合を担当し、実装と精査はサブエージェントへ委任
- 完了には、検査の実行結果を記録した証拠が必須
- 公開・課金・不可逆な操作などは、人間の明示回答まで保留
- 完了したタスクは要約と代表画像だけを残し、作業場は参照が無いことを確認してから削除

## 使い方

[導入手順](SETUP.md)を参照、文書だけで動作し、特定のツールや OS に依存しない
