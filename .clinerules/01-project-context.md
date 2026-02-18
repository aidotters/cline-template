# Project Context

## プロジェクト概要
- 名前: {プロジェクト名}
- 言語: Python
- パッケージ管理: uv

## 技術スタック
- テスト: pytest (`uv run pytest` または `pytest`)
- Lint: ruff (`ruff check .`)
- 型チェック: mypy (`mypy src/`)
- フォーマット: ruff (`ruff format .`)

## 主要ディレクトリ
- `src/` - メインソースコード
- `tests/` - テストコード
- `.clinerules/` - ルール・ワークフロー・Hooks
- `.cline_workspace/` - 計画書・テンプレート・作業データ

## 重要な制約
- Python 3.12+
- docstring / コメントは日本語で記述
- ruff / mypy の設定は pyproject.toml に定義
