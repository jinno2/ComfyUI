# Milestones — ComfyUI fork

Plan-Status: in_progress

正本: [`.concept/charter.yml`](../.concept/charter.yml)（目的・非目標・指標・マイルストーン）  
長期方針と現在地: [long-term-direction.md](plan/long-term-direction.md)  
実行波と WP: [milestones.md](plan/milestones.md)

本書は charter MS-001〜MS-005 の実行用分解。定義・優先順位・状態は charter が正本で、WP の手順と依存は実行波に置く。`achieved` は受入条件に対する記録済み証拠を示す。未確認の実行や最新 CI は pending のままにする。

## 停止時評価と直近の一枠

[2026-12-03 の停止時評価](plan/long-term-direction.md#停止時評価--2026-12-03)に、停止理由、過去の着地障害、再開条件を記録した。以前の評価と根拠は同文書の各日付に残す。

TAS から再開できたら、約30分枠で [WP-C0](plan/milestones.md#次の一枠-wp-c0) の追跡境界を復元し、seed 3 件、runtime 除外 12/12、ガード全合格を確認する。同一候補の `make test` 0 failed までを WP-C0 の受入条件とし、完走結果が枠内に得られない場合は同一候補で証拠を回収する。その後に WP-A2、WP-C2 の順で進める。

## MS-001: Fork infrastructure stability

Outcome: fork 固有の Makefile、基盤、CI gate、upstream workflow guard を安定して維持し、unit suite の失敗を防ぐ。

Acceptance: 同一候補の `make test` が 0 failed。Ruff と `tests-unit` の Woodpecker gate が PR と main push で green。

Evidence: pending。2026-10-10 の `1930 passed / 0 failed / 74 skipped` と [PR #63 の green](plan/evidence/20261123-pr63-outcome-check-registration.md) は過去の受入証拠。現行の全件合格と main push 側の結果は未確認。現行 gate の実行対象は [設定](../.woodpecker.yml)を参照。

Status: in_progress

依存: WP-C0 の追跡境界復元と、対象 SHA が分かる Woodpecker の PR / main push 実行結果。

次の一手: 復元後に同一候補の全件テストと既存 CI 結果を照合する。

## MS-002: Asset persistence layer integrity

Outcome: SQLAlchemy schema、migration chain、README の更新手順が実態と一致し、migration を隔離環境で実行できる。  
Acceptance: 一時 DB だけに `alembic upgrade head` を実行して exit 0、`alembic heads` と `alembic current` が単一 head で一致する。README の手順と versions 0001〜0008 が一致し、同一候補の `make test` が 0 failed。  
Evidence: [`WP-A1` 実行証拠](plan/evidence/wp-a1-alembic-chain.md) は `upgrade head` と `current` の単一 `0008_missing_content_age` を記録。WP-A2 の README 判定と同一候補の test 証拠は main の charter で未確認。  
Status: in_progress  
依存: WP-A1 → WP-A2。  
次の一手: 後続枠 WP-A2（WP-C0 の後）を実施し、隔離 DB の出力・exit code と対象 commit を含む検証済み証拠だけを charter に反映する。DB 設定を継承せず、本番 DB に接続しない。

## MS-003: Concept synchronization

Outcome: `.concept` の手管理 seed と runtime 除外が実態に一致し、継続的な test gate が保たれる。

Acceptance: `.concept/*.yml` が parse できる。`git ls-files .concept` が `charter.yml`、`autopilot.yml`、`ontology_budget.yml` の3ファイルを示し、runtime 生成物12ファイルが `check-ignore` される。`pytest tests-unit/concept_metadata_tracking_test.py -q` が成功する。

Evidence: pending。復元前の `origin/main` `9d5da807` は追跡 14 件、通常の runtime 除外 1/12、`--no-index` では 12/12、ガード実測は 4 passed / 11 failed。以前の合格記録と #55 による回帰の経緯は [charter](../.concept/charter.yml) を参照。

Status: in_progress

依存: 追跡境界の復元は WP-C0。WP-C2 の charter 更新は WP-A2 の後。

次の一手: 再開後に WP-C0 を実施し、対象 SHA と結果を記録する。WP-C2 では有効な同一候補の全件テスト結果を使い、候補が変わった場合は再計測する。

## MS-004: フォーク状態の可視化

Outcome: fork 固有コミット数と upstream 同期状態を新鮮な git 計測で把握する。

Acceptance: `.concept/claims.ndjson` に対象 SHA、基準 ref、計測時点を含む ForkUpstreamSync claim がある。

Evidence: pending。ローカル `origin/main` `9d5da807` の fork 固有範囲は 79 件。固定 pin からの差分のみ再計測済み。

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
