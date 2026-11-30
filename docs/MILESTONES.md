# Milestones — ComfyUI fork

Plan-Status: in_progress

正本: [`.concept/charter.yml`](../.concept/charter.yml)（目的・非目標・指標・マイルストーン）  
長期方針と現在地: [long-term-direction.md](plan/long-term-direction.md)  
実行波と WP: [milestones.md](plan/milestones.md)

本書は charter MS-001〜MS-005 の実行用分解。定義・優先順位・状態は charter が正本で、WP の手順と依存は実行波に置く。`achieved` は受入条件に対する記録済み証拠を示す。未確認の実行や最新 CI は pending のままにする。

## 停止時評価 — 2026-11-28

制御平面の停止観測は前回評価済みの `run-5707669ae112`（`failed` / reason `unknown`、2026-11-18 評価）のまま変化なし。2026-11-27T14:07Z care run の停止時評価は commit `88c457f0` として PR #68 へ push 済み（CI green は worker 報告、本評価では未再観測）だが未 merge。最新の失敗は 2026-11-27T20:15Z の care run `20261127-201502-331895` で、worker は 2026-11-28 停止評価の記録（commit `0261cdcf`）を旧 base `f5536936` 上の run branch に残したが、着地の ff-merge が diverging、続く base tip `88c457f0` への rebase が `REPO_METADATA.json` / `docs/plan/*` で衝突して失敗した（成果は保存済み worktree にある）。停止原因は repo 外: PR #68 が tas_autopilot `_REQUIRED_CHECK_*` テーブルへの `jinno2/ComfyUI` 未登録による auto-merge block で未 merge のため、後続 run が旧 base 上で同じ計画ファイルを編集し着地 rebase 衝突する積み上げ構造（根本は 2026-11-23 評価と同一の登録欠落）。repo 内に残る欠陥は確認されていない（charter parse を本評価時に再確認、exit 0）。長期目的と現状の差（MS-002 WP-A2 の main 上の証拠が未取得）に変化はなく、計画は維持、milestone の状態・優先順・次の一枠（WP-A2）は変更しない。未解決依存は tas_autopilot 側の登録修正、PR #68（`88c457f0`）と commit `0261cdcf` / `48a929c2` / `9b073fbc` の着地（いずれも既存 TAS 経路で処理、本 run では再作成しない）。再開条件は登録完了後に着地 blocked が再発しないこと。本 run は base tip `88c457f0` 上で直接作業し、同一の rebase 衝突構造を回避した。詳細な根拠と再開条件は[長期方針の停止時評価](plan/long-term-direction.md#停止時評価--2026-11-28)と[現行実行波の停止時評価](plan/milestones.md#停止時評価--2026-11-28)を参照。

## 停止時評価 — 2026-11-30

制御平面の停止観測は前回評価済みの `run-5707669ae112`（`failed` / reason `unknown`、2026-11-18 評価）のまま変化なし。2026-11-28 評価以降、PR #68（`88c457f0`）は `061577c9` として、PR #69 相当の孤児ブランチ `tas/auto/4b4cfc7bb619` は owner 手動着地 `48f9f325`（2026-11-30T03:22 JST）として main へ着地し、open PR なし（`gh pr list` 実測）。2026-11-30 の 06:17Z / 12:29Z care run は worker が 2026-11-30 停止評価（`9fa73c55`・次枠 WP-C0 提案 / `95e72c42`・WP-A2 維持）を旧 base 上の run branch に残したが、着地の ff-merge が diverging、続く rebase が `REPO_METADATA.json` / `docs/plan/*` で衝突して失敗（01:15Z / 07:41Z bug-fix も evaluation or landing failed、00:28Z は aborted）。孤児 `0513878a` / `9fa73c55` / `95e72c42` は main の祖先でない。停止原因は repo 外（tas_autopilot `_REQUIRED_CHECK_*` への `jinno2/ComfyUI` 未登録による全 PR auto-merge block、2026-11-23 評価と同一）で、着地失敗は未着地孤児を含まない新 base `48f9f325` 上での計画ファイル再編集による rebase 衝突。本 run は現 base tip `48f9f325` 上で直接作業して同じ構造を回避した。新たに確認された repo 内欠陥: #55 `3b4784fb`（2026-11-17 着地）が `.concept` runtime 生成物 11 ファイルを再追跡し、main で `git ls-files .concept` = 14 ファイル・runtime 11 ファイルの check-ignore が不成立（rc=1 ×11、本評価の実測）でガードテストが 11 パラメータ不合格、`make test` が 0 failed を満たさない（CI の PR 経路は 4 ファイルのみ選別のため green のまま）。判定は計画を維持しつつ改訂: 直近の一枠を WP-A2 から WP-C0（追跡境界の復元）へ変更し、WP-A2 は後続枠へ繰り下げる（LOOP.md の候補順「1. make test の失敗」に従い、独立検証のうえ孤児 `9fa73c55` の WP-C0 提案を採用）。milestone の状態は変更しない。未解決依存は tas_autopilot 側の登録修正と孤児 commit `0513878a` / `9fa73c55` / `95e72c42` / `48a929c2` / `9b073fbc` / `0261cdcf` の着地（いずれも既存 TAS 経路、本 run では再作成しない）。再開条件は登録完了後に着地 blocked が再発しないこと。詳細は[長期方針の 2026-11-30 評価](plan/long-term-direction.md#停止時評価--2026-11-30)と[現行実行波の 2026-11-30 評価](plan/milestones.md#停止時評価--2026-11-30)を参照。

## 直近の一枠（約30分）

- 対象: WP-C0 — #55（`3b4784fb`、2026-11-17 着地）が再追跡した `.concept` runtime 生成物 11 ファイルの Git 追跡を解除し、MS-003 の追跡境界（seed 3 ファイル追跡・runtime 12 ファイル除外）を復元する。
- 完了条件: `git ls-files .concept` が charter.yml / autopilot.yml / ontology_budget.yml の 3 ファイルのみ。runtime ファイルの `git check-ignore` が 12/12 成立（archive/ontology.snapshots/ontology.yml を含む）。`pytest tests-unit/concept_metadata_tracking_test.py -q` が全合格。同一候補の `make test` が 0 failed。完了後 MS-003 の evidence を実測に合わせて更新する。
- 依存: なし。#55 由来の概念 sync 実行波の成果（文書内容）は消さず、Git 追跡だけ解除する。WP-A2（MS-002）はこの後の後続枠に戻す。

## MS-001: Fork infrastructure stability

Outcome: fork 固有の Makefile、基盤、CI gate、upstream workflow guard を安定して維持し、unit suite の失敗を防ぐ。  
Acceptance: charter に定める `make test` が 0 failed。.woodpecker.yml に PR と main push 向けの Ruff と `tests-unit` gate が定義されている。  
Evidence: charter status=`done`。charter MET-001 に 2026-10-10 の `1930 passed / 0 failed / 74 skipped` を記録。Makefile の標準ターゲットと `.woodpecker.yml` の両 gate は 2026-11-03 に確認。最新 CI run はこの計画更新では再観測していない。2026-11-30 再観測で、main では #55 由来の `.concept` 追跡回帰により make test が現行 0 failed でないことを確認（WP-C0 で復元、MS-003 参照）。  
Status: achieved  
依存: なし。  
次の一手: 維持。新しい作業は通常候補選択に従う。次の受入観測時は対象 SHA と既存 Woodpecker run を照合し、最新 gate の結果を記録する。再実装や pipeline の手動起動はしない。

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
Evidence: 2026-11-11 の記録では YAML parse 3/3、追跡3ファイル、runtime 除外12/12 だった。2026-11-30 再観測（main `48f9f325`）で #55 `3b4784fb`（2026-11-17 着地）による回帰を確認: `git ls-files .concept` = 14 ファイル、runtime 11 ファイルの check-ignore が不成立（rc=1 ×11）でガードテスト相当の検証が 11 件不合格、make test は 0 failed でない（CI の PR 経路は 4 ファイルのみ選別のため green のまま）。charter YAML parse は本評価時に exit 0 を再確認。820d2ae4 の 3 ファイル追跡は過去観測。  
Status: in_progress  
依存: 構成確認はなし。WP-C0 で追跡境界を復元する。WP-C2 の charter 更新は WP-A2 更新後。  
次の一手: WP-C0 で runtime 11 ファイルの追跡を解除して境界を復元し（check-ignore 12/12・ガードテスト全合格）、charter evidence と本書を実測に合わせる。WP-C2 の MET-001 実測は WP-C0・WP-A2 の後。

## MS-004: フォーク状態の可視化

Outcome: fork 固有コミット数と upstream 同期状態を新鮮な git 計測で把握する。  
Acceptance: `.concept/claims.ndjson` に対象 SHA、基準 ref、計測時点を含む ForkUpstreamSync claim がある。  
Evidence: pending — fresh upstream baseline に基づく claim を未確認。  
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
