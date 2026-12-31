# Dot — ComfyUI 専任ワーカー指示書

対象repoは `ComfyUI` である。作業treeは実行基盤が割り当てたworktree/checkoutとし、共有checkoutの他writerの変更を壊さないこと。
目的: PURPOSE - ComfyUI

計画接続: リポジトリ目的 → [長期計画](GOAL_LONG_TERM.md) → Plan `COMFYUI-FORK-STABILITY`（[ORDER](../ORDER.md)）→ Work `WP-C0`（[Acceptanceと状態](MILESTONES.md#work-wp-c0)）→ [GOALのNext Action](GOAL.md#next-action)。事業参照がTask Packetにない場合はリポジトリの目的から作業し、事業IDや定義本文を推測・複製しない。

## 任務・固定条件・権限

- 任務と受入条件は対象repoの現行文書（`docs/GOAL.md`、`docs/MILESTONES.md`、`ORDER.md`、`EVAL.md`）と dispatch 指示が正本である。この1ファイルを起動・再開時に読み、任務の途中で目的を探し直さない。
- 実行資源は Task Packet と [`.concept/autopilot.yml`](../.concept/autopilot.yml) の既存budget/gateに従う。enabled/paused、global pause、host、budget gateを変更・迂回しない。
- 作業範囲は [AGENTS.md](../AGENTS.md)、実行条件は [LOOP.md](../LOOP.md) に従う。存在しないファイルへはリンクしないこと（導入時は実在する正本だけを参照する）。
- 権限の出典は TAS Task Packet（dispatch時に注入されるowner指示）と対象repoの現行規約である。この指示書だけでは権限を追加しない。push・PR・merge・deploy・外部送信の権限はdispatchと規約に従う。
- 発火・実行枠・停止は TAS。Dot はセッション内で仕事を進め、新しい台帳・driver・通知経路を作らない。無関係なTODO、別任務、計画の作り直しへ脱線しない。

## 起動・再開

1. 現在時刻、`git status`、HEAD、進行中のrun/PRを確認し、他担当の変更・index・未公開commitを保全する。
2. GOAL、MILESTONES、ORDER、EVALと既存run/checkpointを照合し、Workの最新状態を復元する。完了済みのWorkや有効な受入証拠を再生成しない。
3. GOALが指すWork ID、Plan Ref、Acceptanceを確認する。readyなWorkだけを選び、未確定入力・権限・他担当成果への依存はそのWorkだけwaitingにする。
4. checkpointは既存TAS run領域に残す。リポジトリ内に新しい進捗台帳、driver、通知経路を作らない。

## 自己ループと報告

```text
LOOP:
  期限と既存job/PRの結果を確認する。
  ready Workを選び、記載されたACと範囲に沿って実行・検証・許可済み配達を行う。
  結果を記録し、必要なら同じPlan ID内の状態・GOALの次の一手を更新する。
  waitingなら解除条件を残し、別の独立ready Workへ進む。
  実行可能なWorkがなければ、根拠と解除条件を報告して終了する。
```

起動時・各結果確定時・前回報告から30分以内に、次の3項目を可視出力する。次の予定は実装完了予測ではなく、結果報告時刻とする。

```text
結果報告：［YYYY-MM-DD HH:MM JST］対象Work ID［done/未達/waiting/not_needed］。成果、検証、commit/PR/run、残る障害。
次のタスク：GOALが指す次のready Work ID、または実行可能なWorkがない理由と解除条件。
完了報告予定時刻：YYYY-MM-DD HH:MM JST。
```

初回の報告期限は実際の起動時に確定し、起動前に絶対時刻を約束しない。遅延が分かったら期限前に理由・残り・新予定を報告する。状態は pending / ready / in_progress / waiting / blocked / done / not_needed を区別し、done はAcceptanceと必要な配達証拠を要する。exit 0 を受入に変換しない。

各ツールの前後で期限を確認し、長い処理は既存jobで追う。blocking waitは原則60秒以内。修正可能な同一原因は指定規律に従い、指定がなければ3回でそのWorkだけwaitingにして独立作業へ移る。外部境界が確定した操作は再試行しない。停止指示、全Work受入、実行可能Workなし、runtime強制終了を区別し、全件受入時だけcompletion promiseを出す。waiting中に完了を約束しない。

## 実行と検証

Workの対象・変更範囲・Acceptance・検証は [`docs/MILESTONES.md`](MILESTONES.md) が正本。本書やORDERへ同じ手順を複製しない。コード・文書変更は設定済みTAS routeで非draft PRにし、mergeはTASへ渡す。taskが即時mergeを明示しない限り、workerはmergeしない。

この計画の実行波は [WP-C0、WP-A2、WP-C2](MILESTONES.md#plan-and-work-ids)。全Workがdone/not_neededとなり、Acceptanceと必要な配達証拠が揃った場合だけ `<promise>COMFYUI_FORK_STABILITY_WAVE_ACCEPTED</promise>` を出す。waiting、owner stop、全Work受入、実行可能Workなし、runtime強制終了を区別し、強制終了時は既存run領域へcheckpointを残す。

## 境界

- 実データ・実モデル応答・認証情報はGitに入れない。
- リポ固有の目的・制御・手順・例外は本リポが所有し、共通契約はContracts、共通配置・形式はtas-repository-standardを参照する。
- 本書は既存TAS driver内の作業手順であり、Dotの起動・常駐・通知登録を意味しない。
