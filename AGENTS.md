# AGENTS.md — claude-task-bar

複数の Claude セッションの「終わった／質問待ち／実行中」を、タスクバー上を歩くドット絵のペット（1セッション＝1体）で知らせる Windows 専用の常駐アプリ（.NET / C# / WPF）。設計は `DESIGN.md`、実行手順は `RUN.md`、導入は `INSTALL.md`。
返事・コードのコメント・commit・PR・Issue は日本語で書く。

## 構成

| 場所 | 中身 |
| :-- | :-- |
| `app/` | アプリ本体。`NotifyServer`（フックの受信）、`Sessions`（セッション台帳）、`PetStage`・`PetAnim`（置き方と絵。WPF 非依存）、`PetBarWindow`（表示）、`WindowFocus`・`ConsoleProbe`・`JumpTarget`・`OrcaJump`（押したとき飛ぶ）、`LiveSessions`・`SessionLiveness`（動いているセッションの一覧と生死）、`UsageReader`（5時間枠の使用量）、`AppConfig` |
| `hooks/` | `notify.ps1`（Claude Code のフックから台帳へ送る）、`settings-snippet.json` |
| `tools/sprites/` | 絵の正（`sprite-book.html`）と書き出し（`export.js` → `app/assets/pet`） |
| `tests/CoreTests/` | WPF 非依存の部分の確認（テスト用パッケージなしの console） |
| `install.ps1` `uninstall.ps1` `publish.ps1` | 導入・削除・配布 zip の作成 |

## コマンド

```
dotnet build app/ClaudeTaskBar.csproj          # ビルド（.NET 10 SDK）
dotnet run --project tests/CoreTests           # コアのテスト
dotnet run --project app -c Release            # 起動（トレイに常駐）
powershell -ExecutionPolicy Bypass -File .\publish.ps1   # 配布 zip（dist/）
node tools/sprites/export.js                   # 絵を変えたとき
```

## ブランチと PR

- 本線は `main`。直接 push しない。作業ブランチ（`<feat|fix|docs|chore>/<名前>`）→ PR。
- マージは merge commit。マージするかは持ち主が決める。
- commit は何をしたかの文で書く。PR の本文は、何を・なぜ・確かめたこと・確かめていないこと。Issue を閉じるなら `Closes #番号`。着手の前に同じ主題の Issue を探し、無ければ立てる。
- 1 つの PR に関係のない変更を混ぜない。公開リポジトリなので、個人名・メール・絶対パスを書かない。

## このアプリで気をつけること

- Windows 専用。`tests/CoreTests` は net8.0 で、`app/` の WPF 非依存のファイルだけを取り込む。新しい規則はここで確かめられるよう、WPF 非依存の側に置く。
- 常駐中の exe は、ビルドで上書きできない。止めるのは持ち主の許しを得てから。
- 画面・動きの変更は、動かして確かめる（ペットが実際に出ることを見る）。型が通る・テストが通る、だけでは確かめたことにならない。
- 失敗は `%TEMP%\ctb.log` に1行残す。握りつぶさない。
- 設定は `%LOCALAPPDATA%\claude-task-bar\config.json`。`~/.claude/sessions/` は読むだけで、書かない。

## オーケストレーション

- 頭役（メインのセッション）が受けて仕分け、考える係（thinker）が点に割り、実行する係（executor）が1点ずつやり、照合する係（verifier）が指摘を原文で確かめる。
- このPCでは `~/.claude/CLAUDE.md` からハーネスの核が読まれる（公開版は `issei0423/token-saving-harness` の `core/graph.md`）。詳しくはそちら。本文は写さない。
- 要点：予算は GO/STOP で見る。同時の係は4体まで。同じファイルを書く点は並べない。コードを直す係は worktree で作業する。

### 指揮所と実行セッション（`.orchestra/` があるとき）

- 指揮所セッション：メインで `/orch-*` を回す。分解・振り分け・共通変更・回収・統合・片付け。同時に1本。
- 実行セッション：`~/worktrees/<repo>/<タスクID>` で `/orch-work`。最初に `.orchestra-map.md`・`.orchestra-task.md` を読み、全体を調べ直さない。カードの write に書かれたファイル以外は変えない（要るなら完了報告の「共通変更依頼」へ）。終わったら commit し、カード末尾に完了報告を書く。ボードと他のカードは触らない。
- 振り分け：共通ファイルを変える→common（指揮所が先に main へ）／調査だけ→survey／小さい（30分未満か3ファイル以下）→sub（worktree のサブエージェント）／大きく write が重ならない→session／他に依存→session（待ち）。write が重なるタスクは並列にしない。実行セッションは上限（既定3本）まで。
- ブランチは `<feat|fix|docs|chore>/<タスクID>`。`.orchestra*` はコミットしない（`.git/info/exclude`）。
