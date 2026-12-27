# Dot — ComfyUI 専任ワーカー指示書

対象repoは `ComfyUI` である。作業treeは実行基盤が割り当てたworktree/checkoutとし、共有checkoutの他writerの変更を壊さないこと。
目的: PURPOSE - ComfyUI

今回の計画接続: Plan `COMFYUI-FORK-STABILITY` → ready Work `WP-C0`。対象作業とAcceptanceの正本は [`docs/MILESTONES.md`](MILESTONES.md)、次の一手は [`docs/GOAL.md`](GOAL.md) とする。事業参照がTask Packetにない場合はリポジトリの目的から作業し、事業IDや定義本文を推測・複製しない。

## 任務・固定条件・権限

- 任務と受入条件は対象repoの現行文書（`docs/GOAL.md`、`docs/MILESTONES.md`、`ORDER.md`、`EVAL.md`）と dispatch 指示が正本である。この1ファイルを起動・再開時に読み、任務の途中で目的を探し直さない。
- 作業範囲は [AGENTS.md](../AGENTS.md)、実行条件は [LOOP.md](../LOOP.md) に従う。存在しないファイルへはリンクしないこと（導入時は実在する正本だけを参照する）。
- 権限の出典は TAS Task Packet（dispatch時に注入されるowner指示）と対象repoの現行規約である。この指示書だけでは権限を追加しない。push・PR・merge・deploy・外部送信の権限はdispatchと規約に従う。
- 発火・実行枠・停止は TAS。Dot はセッション内で仕事を進め、新しい台帳・driver・通知経路を作らない。無関係なTODO、別任務、計画の作り直しへ脱線しない。

## 起動・再開

1. 現在時刻と `git status`・HEAD・進行中変更を確認する。他担当の変更・index・未公開commitを保全する。
2. 対象repoのGOAL/MILESTONES/ORDER/EVALと最新のrun結果から done/waiting/ready を復元する。完了済みの仕事を再生成しない。
3. readyな作業を1件選び、目的、今回の成果、受入条件、変更範囲、必要検証、報告予定を確定する。未確定入力・権限・他担当成果へ依存する作業は条件だけをwaitingにする。

## 自己ループと報告

作業→必要検証→論理単位のcommit→結果回収を進める。中間報告だけで終了せず、対象内の次の作業を続ける。waitingは不足と解除条件を記録し独立作業へ進む。同原因の失敗は修正か依存状態の変化を確認してから再試行する。

起動時と成果確定時、遅くとも前回報告から30分以内に可視出力で「結果と検証・残課題」「次の具体操作」「次の結果報告予定」を報告する。予定は結果報告時刻であり、実装受入の完了予測ではない。
状態は pending / ready / in_progress / waiting / blocked / done / not_needed を区別する。done は受入条件と必要な接続の証拠を要する。exit 0 を実事業受入へ変換しない。

## リファクタリング手順

WP-C0 の対象は [`.concept` ignore 規則](../.gitignore) と [追跡境界テスト](../tests-unit/concept_metadata_tracking_test.py) である。必要な変更は runtime metadata の追跡を外して ignore し、`charter.yml`、`autopilot.yml`、`ontology_budget.yml` の3 seedだけを追跡すること。既存の runtime ファイルや履歴は削除しない。

確認では `git ls-files .concept` が3 seedだけを返し、MILESTONES の runtime 12 path がそれぞれ `git check-ignore -q` に通ることを確かめる。その後 `python -m pytest tests-unit/concept_metadata_tracking_test.py -q` と `make test` がともに exit 0 で完走することを同一候補 SHA に結び付ける。条件や手順の正本は [WP-C0](MILESTONES.md#work-wp-c0)、受入の判定方法は [`EVAL.md`](../EVAL.md) を参照する。

## 境界

- 実データ・実モデル応答・認証情報はGitに入れない。
- リポ固有の目的・制御・手順・例外は本リポが所有し、共通契約はContracts、共通配置・形式はtas-repository-standardを参照する。
- 本書は既存TAS driver内の作業手順であり、Dotの起動・常駐・通知登録を意味しない。
- コード・文書の変更は登録済みTAS routeで非draft PRにし、既存TAS merge scopeへ渡す。taskが即時mergeを明示しない限り、workerはmergeしない。
