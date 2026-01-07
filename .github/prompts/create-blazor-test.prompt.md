---
name: Create Blazor Test
description: Create a unit test for a Blazor component or service.
---
.github/instructions/bunit.instructions.md を参照して、指定された Blazor コンポーネントの単体テストを作成してください。
テストは BlazorApp16.Tests プロジェクトに追加してください。

## Planning（必須）

テスト作成タスクでは、作業開始前に必ず Planning ツール（`plan`）を使用して実行プランを作成してください。
以降の作業は、作成したプランのステップに沿って順番に実行し、進捗が変わるたびに `update_plan_progress` で現在の作業状況とプランの状態を同期してください。

### 進捗同期の必須ルール

- `run_build` / `dotnet build` を実行したら、直後に該当ステップを `update_plan_progress` で `completed`（失敗時は `failed`）に更新してください。
- `dotnet test` を実行したら、直後に該当ステップを `update_plan_progress` で `completed`（失敗時は `failed`）に更新してください。
- プランには、最低限「Run build」「Run tests」のように **ビルドとテスト実行が 1 対 1 で対応するステップ**を含めてください。

### 既存テストの参照（最小限）

- 既存のテスト実装パターン（`BunitContext` の継承、共通セットアップ等）を踏襲したい場合は、`BlazorApp16.Tests` 配下で **ルート直下（または `Tests` フォルダ）にあるテストファイルを 1?2 件だけ**確認してください。
- 該当が見つからない場合は、探索を続けずに新規テストの作成に進んでください。

### `finish_plan` 実行前チェック（必須）

- `finish_plan` を呼び出す前に、プラン上の全ステップが `completed` / `failed` / `skipped` のいずれかになっていることを確認してください。
- `pending` / `in-progress` のステップが残っている場合は、必ず先に `update_plan_progress` で状態を同期してから `finish_plan` を呼び出してください。

作業が完了したら、必ず `finish_plan` を呼び出してプランを完了状態にしてください。

## 検証

テスト追加・修正後は、必ずビルドとテスト実行まで行い、成功することを確認してください。

可能であれば、利用可能なツールを優先して使用してください。

- ビルド: `run_build`
- テスト実行: `run_command_in_terminal`（例: `dotnet test`）

これらのツールが利用できない、または失敗して原因特定のために必要な場合のみ、`dotnet` CLI を直接使用してください。

- ビルド: ツールでビルドを実行（代替: `dotnet build`）
- テスト実行: ツールでテストを実行（代替: `dotnet test`）
