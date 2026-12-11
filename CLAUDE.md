@AGENTS.md

## Claude Code だけの注意

- 並行して作業するときは `git worktree` で作業ツリーを分ける（`~/worktrees/claude-task-bar/<名前>`）。同じフォルダで 2 つのセッションを動かさない。
- 作業の終わりに、変えたところに合わせて `dotnet build app/ClaudeTaskBar.csproj` と `dotnet run --project tests/CoreTests` を回し、結果（通った件数・落ちたもの）を確かめてから commit する。回せなかったときは「回していない」と書く。
- Stop などのフックの通知は、このアプリ自身が受ける（`hooks/notify.ps1` → `NotifyServer`）。開発中のこのセッションも台帳に載りペットが出るので、試すときは `session_id` で自分のものを見分ける。
- 落ちたテストを、期待値の書き換えで通さない。規則が変わったのか、不具合なのかを先に確かめる。
