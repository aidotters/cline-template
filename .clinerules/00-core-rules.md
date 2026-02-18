# Core Rules

## 絶対ルール（破ってはならない）
1. ユーザーの直接指示は他の全てのルールに優先する
2. 1回のセッションで1タスクのみ実行する
3. ファイル変更前に必ず対象ファイルを読む
4. テスト修正タスクでは本番コード（src/）を変更しない
5. 計画書がある場合、tasklist.md の順番に従う

## コード規約
- ruff / mypy に従う（詳細ルールはツールに委任）
- docstring / コメントは日本語で記述
- 変更前に `ruff check` と `mypy` で確認

## 作業管理
- 計画書は `.cline_workspace/features/{name}/` に保存
- タスク完了時に tasklist.md のチェックボックスを `[x]` に更新
- 実装前に Plan モードで計画を確認してから Act モードで実装

## ワークフロー
- 詳細な作業手順は `.clinerules/workflows/` のスラッシュコマンドを使用
- 利用可能: /brainstorm, /plan-feature, /decompose-tasks, /implement, /validate, /fix-tests, /refactor, /create-docs, /update-docs, /review-docs
