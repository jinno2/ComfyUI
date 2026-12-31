# Milestones — ComfyUI fork

Plan-Status: in_progress

- 正本: [`.concept/charter.yml`](../.concept/charter.yml)（目的・非目標・指標・マイルストーン）
- 長期計画: [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)
- 実行波と WP: [milestones.md](plan/milestones.md)
- 評価手順: [EVAL.md](../EVAL.md)

本書は charter MS-001〜MS-005 の実行用分解。定義・優先順位・状態は charter が正本で、WP の手順は実行波を参照する。`achieved` には受入条件を満たした対象と証拠を付す。全項目の受入後に既存目的内の次の増分を検討し、目的の達成も確認できた場合に `Plan-Status: achieved` とする。

## Plan and Work IDs

| Plan ID | Plan node | Work IDs |
|---|---|---|
| COMFYUI-FORK-STABILITY | [Long-term outcome](GOAL_LONG_TERM.md) → [ORDER](../ORDER.md): stable ComfyUI fork for image generation research | WP-C0, WP-A2, WP-C2 |

Canonical plan: [ORDER](../ORDER.md). The Task Packet supplied no authorized business reference, so this plan follows the repository purpose.

## Ready Work

### Work WP-C0
Status: ready
Task: `.concept` の追跡を永続シード3ファイルに戻し、runtime metadata 12ファイルを既存のignore規則で除外する。詳細な手順は [現行実行波 WP-C0](plan/milestones.md#次の一枠-wp-c0) に従う。
Acceptance: 同一候補で `git ls-files .concept` が `charter.yml`、`autopilot.yml`、`ontology_budget.yml` のみを返す。runtime 12ファイルが `git check-ignore -q` で除外され、`python -m pytest tests-unit/concept_metadata_tracking_test.py -q` と `make test` がともに0 failedで完走する。

### Work WP-A2
Status: waiting
Task: `alembic_db/README.md` の手順を `versions/0001..0008` と照合し、同一候補のmigrationと `make test` の証拠でMS-002を判定する。WP-A1の隔離実行証拠は再利用条件を照合する。
Acceptance: READMEの手順とmigration実態が一致し、同一候補に有効な証拠がない場合は一時SQLite DBで `alembic upgrade head` がexit 0、`alembic heads` と `alembic current` が単一headで一致する。対象候補の `make test` は0 failedで完走し、結果をSHA付きで記録する。

### Work WP-C2
Status: waiting
Task: WP-A2の後、同一候補で有効な追跡・除外・専用テスト・`make test` の結果を再利用し、`.concept` の受入証拠とMS-003の状態をcharterおよび本書に反映する。
Acceptance: charterと本書が同一候補SHAの観測・テスト結果を記録し、MS-003の状態がcharterのexit criteriaに一致する。必要証拠が欠ける、または失敗した場合は未達・pendingのまま根拠を残す。

## Evidence and dependencies

- WP-C0: 対象 `52a503016b0241a7a60ee69ef4143ff407d43f3b` で `.concept` は14件追跡（seed 3件とruntime 11件）。runtime 11件の通常 `git check-ignore` は失敗し、`--no-index` では12/12が除外。2026-12-03の専用テストは旧候補で4 passed / 11 failed（exit 1）。現行候補のテストは未実行。
- WP-C0着手条件: TASのready gateを通った後に通常開発をdispatchする。`.gitignore` の既存規則を使い、runtimeのローカル内容と履歴は保持する。
- WP-A2着手条件: WP-C0完了後。隔離DBを使い、本番DBへ接続しない。
- WP-C2着手条件: WP-A2完了後。WP-C0/WP-A2と同一候補・条件の有効な証拠は再利用し、候補が変わった場合だけ再計測する。

## 停止時評価と直近の一枠

[2026-12-03 の停止時記録](plan/long-term-direction.md#停止時評価)に停止理由の観測、未解決の依存と再開条件を記録した。現行の長期方針は [docs/GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)。

直近Workの状態と受入条件は上の WP-C0 カードが正本。作業手順と後続依存は[現行実行波](plan/milestones.md)を参照する。

## MS-001: Fork infrastructure stability

Outcome: fork 固有の Makefile、基盤、CI gate、upstream workflow guard を安定して維持し、unit suite の失敗を防ぐ。

Acceptance: 同一候補の `make test` が 0 failed。Ruff と `tests-unit` の Woodpecker gate が PR と main push で green。

Evidence: pending。基点 `fc3a8a39` では MS-003 の追跡回帰があり、現行の全件合格と対象 SHA の PR / main push の両方の結果は未確認。CI の実行対象は [設定](../.woodpecker.yml)を参照。

Status: in_progress

依存: WP-C0 の追跡境界復元と、対象 SHA が分かる Woodpecker の PR / main push 実行結果。

次の一手: 復元後に同一候補の全件テストと既存 CI 結果を照合する。

## MS-002: Asset persistence layer integrity

Outcome: SQLAlchemy schema、migration chain、README の更新手順が実態と一致し、migration を隔離環境で実行できる。

Acceptance: 一時 DB だけに `alembic upgrade head` を実行して exit 0、`alembic heads` と `alembic current` が単一 head で一致する。README の手順と versions 0001〜0008 が一致し、同一候補の `make test` が 0 failed。

Evidence: pending。[`WP-A1` 実行証跡](plan/evidence/wp-a1-alembic-chain.md)は `upgrade head` の終了コード 0 と、`heads` / `current` の単一 `0008_missing_content_age` 一致を記録。WP-A2 の README 判定と対象候補の全件合格は未確認。

Status: in_progress

依存: WP-A1 → WP-A2。

次の一手: 後続枠 WP-A2（WP-C0 の後）を実施し、隔離 DB の出力・exit code と対象 commit を含む検証済み証拠だけを charter に反映する。DB 設定を継承せず、本番 DB に接続しない。

## MS-003: Concept synchronization

Outcome: `.concept` の手管理 seed と runtime 除外が実態に一致し、継続的な test gate が保たれる。

Acceptance: `.concept/*.yml` が parse できる。`git ls-files .concept` が `charter.yml`、`autopilot.yml`、`ontology_budget.yml` の3ファイルを示し、runtime 生成物12ファイルが `check-ignore` される。`pytest tests-unit/concept_metadata_tracking_test.py -q` が成功する。

Evidence: pending。基点 `fc3a8a39` の追跡と除外結果は [停止時評価](plan/long-term-direction.md#停止時評価)を参照。現行の追跡境界は不合格。

Status: in_progress

依存: 追跡境界の復元は WP-C0。WP-C2 の charter 更新は WP-A2 の後。

次の一手: 再開後に WP-C0 を実施し、対象 SHA と結果を記録する。WP-C2 では有効な同一候補の全件テスト結果を使い、候補が変わった場合は再計測する。

## MS-004: フォーク状態の可視化

Outcome: fork 固有コミット数と upstream 同期状態を新鮮な git 計測で把握する。

Acceptance: `.concept/claims.ndjson` に対象 SHA、基準 ref、計測時点を含む ForkUpstreamSync claim がある。

Evidence: pending。[停止時評価](plan/long-term-direction.md#停止時評価)のローカル基点と固定 pin で計測済み。現在の upstream との差は未確認。

Status: in_progress

依存: 新鮮な upstream baseline。

次の一手: 既存の許可済み作業で fresh ref が利用できる時に計測し、欠けた入力は unknown と記録する。

## MS-005: Documentation and implementation alignment

Outcome: docs の手順と実装の不一致を具体的な差分単位で解消する。  
Acceptance: 対象手順と実装を照合し、特定した不一致を解消する。今回の計画更新では新しい不一致を調査していない。  
Evidence: pending — 現在の未修正候補は未特定。  
Status: planned  
依存: なし。  
次の一手: LOOP の通常候補選択で具体的な不一致を見つけた時に分解する。
