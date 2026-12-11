# claude-task-bar

複数の Claude セッションの「終わった／まだ動いてる／聞きたいことがある」を一目で分かるようにする、Windows 常駐（システムトレイ）アプリ。

セッションごとに、タスクバーの上にドット絵のペットが1体住む。作業中は席でノートPCを叩き、終わったら歩いて出てきて跳ね、質問待ちなら手を振る。ペットを押すと、そのセッションのウィンドウが前に出る（Windows Terminal ならタブも、Orca ならそのタブも選ぶ）。

## 何を解決するか

IDE・ターミナル・claude.ai(web)・Claude in Chrome・Claude Desktop で Claude を同時に走らせていると、
どのセッションが応答／推論を終えたのか分からず、いちいち全部を見に行くことになる。

claude-task-bar は各セッションの状態（実行中・質問待ち・完了）を台帳で持ち、見に行く必要があるセッションのペットを前に出して知らせる。

## 全体構成

利用面 → アダプタ → 中央の常駐アプリ → ペットバーの表示＆フォーカス制御。

| 利用面 | 検知方法（アダプタ） | 状態 |
|---|---|---|
| Claude Code（IDE） | フック（`hooks/notify.ps1`） | 実装済み |
| Claude Code（ターミナル） | フック（`hooks/notify.ps1`） | 実装済み |
| claude.ai（web） | ブラウザ拡張 | 未実装 |
| Claude in Chrome | ブラウザ拡張 | 未実装 |
| Claude Desktop | OS 通知リスナー | 未実装 |

実装済みのフックは5種類（SessionStart / UserPromptSubmit / Stop / Notification / SessionEnd）。
`notify.ps1` が、フックの JSON から `session_id`・`cwd`・イベント種別などを集め、
ローカルの `POST http://127.0.0.1:<port>/event` へ送る。
未実装の利用面も、同じ形のイベントを `POST /event` に送れば、ペットになる（`RUN.md`）。

中央アプリはイベントを受けて、セッション台帳（どのウィンドウか、いまの状態）を持つ。
アプリの起動時と5秒おきに、Claude Code の動いているセッションの一覧（`~/.claude/sessions/*.json`、読むだけ）も読み、
フックが来る前から開いているセッションのペットも出す。

## 技術スタック

- .NET 10 / C#（Windows 専用）。WPF ＋ Windows Forms
- システムトレイ常駐：`NotifyIcon`
- ペットのオーバーレイ：WPF の透明・最前面ウィンドウ。フォーカスを奪わず（`WS_EX_NOACTIVATE`）、透明な所はクリックが下の窓へ抜ける。
  絵は PNG のスプライトシート（`app/assets/pet`）を WPF で描く。WebView2 は使っていない
- イベント受信：ローカルの `TcpListener`（127.0.0.1 のみ）で HTTP を読む。ポートは設定でき、既定は 8765
- ウィンドウへのフォーカス：Win32 の `SetForegroundWindow`。窓は、そのセッションのコンソールに聞いて決める。
  Windows Terminal のタブは UI Automation で選び、Orca の中のタブは `orca.exe terminal switch` で選ぶ

## ペット

- 32×32 ドットの四角い子1種。1ドットを画面の何ピクセルで描くかは設定（`petScale`）
- 表示は最大5体。あふれは「+N」。優先順位は 質問待ち → 完了（未確認）→ 実行中
- 実行中は席でノートPCを叩く。完了・質問待ちになったら歩いて出てきて、完了は跳ね、質問待ちは手を振り、吹き出しを出す
- 押すとそのセッションへ飛ぶ（ペットは消えず、知らせを引っこめて席へ戻る）。右クリックで、飛ばずにペットだけ消す
- セッションが終わる（SessionEnd・プロセスが無くなる）とペットが居なくなる
- 5時間枠の使用量が一定（既定 90%）以上になると、知らせの要らないペットがバーの上を走り回る
- バーは右下が既定。設定（`petSide`）で左下にもできる

絵の正は `tools/sprites/sprite-book.html`。作り直し方は `RUN.md`。

## 動かす・入れる

- 入れる（Releases の zip・ソースからのビルド）：`INSTALL.md`
- 実行手順・フックの設定・設定ファイル・仕組み・現在の制限：`RUN.md`
- 設計の確定内容：`DESIGN.md`

## テスト

コアロジック（台帳・表示選択・イベント解析・設定・受信パースなど、Windows 非依存の部分）のテスト：

```
dotnet run --project tests/CoreTests
```

2026-12-11 時点で 630 件が通る。画面（WPF）の動きは、このテストの対象外。

## ステータス

動いている。Claude Code のフックから、セッションごとのペットを出し、押すとそのセッションへ飛べる。

未実装：

- web / Claude in Chrome 用のブラウザ拡張アダプタ
- Claude Desktop 用の通知リスナー
- Windows Terminal のタブ選びが効かない場合の対応（タブの名前を手で変えている、同じ名前のタブが2つある、のときは窓を前に出すだけ）
- 設定の画面（設定は `config.json` を手で書く）
