# ComfyUI fork — 現行実行波

目的・状態の正本は [`.concept/charter.yml`](../../.concept/charter.yml)。長期計画は [docs/GOAL_LONG_TERM.md](../GOAL_LONG_TERM.md)、2026-12-03の停止時評価は [記録](long-term-direction.md)。[実行用マイルストーン](../MILESTONES.md) に現行状態を置き、本書はWorkの手順と依存を示す。

<!-- BEGIN: GENERATED -->

## 実行順と取得済みの証拠

- 優先順: MS-003 WP-C0（追跡境界の復元・make test 回帰の最優先）→ P1 の MS-002 WP-A2 → P2 の MS-003 WP-C2。charter を更新する WP は直列に行う。
- 停止時の判断と再開条件は [長期方針の停止時評価](long-term-direction.md#停止時評価)を参照。
- WP-A1 は完了。隔離 DB の `upgrade head` と `current` が単一 `0008_missing_content_age` になった証拠は [wp-a1-alembic-chain.md](evidence/wp-a1-alembic-chain.md) にある。
- WP-A2 は main で README と migration の整合、同一候補 test の証拠が未確認。詳細は [MS-002](../MILESTONES.md#ms-002-asset-persistence-layer-integrity)。

## 次の一枠 WP-C0

- **Plan Ref**: `COMFYUI-FORK-STABILITY`（[ORDER](../../ORDER.md)）。状態は `docs/MILESTONES.md` の WP-C0 カードが正本。
- 目的: #55（`3b4784fb`、2026-11-17 着地）が再追跡した `.concept` runtime 生成物 11 ファイルの Git 追跡を解除し、MS-003 の追跡境界（seed 3 ファイル追跡・runtime 12 ファイル除外）を復元する。
- 約30分の作業: ベース SHA と追跡 14 件を確認（5分）。seed 以外の runtime 11 ファイル（ambiguities.yml, claims.ndjson, conflicts.yml, decisions.md, invariants.yml, mappings.yml, ontology.yml, ontology_metrics.json, run_state.json, term_queue.yml, tombstones.yml）を `git rm --cached` で追跡から外す（10分）。Git の追跡・除外結果とガードを確認し、対象 SHA と結果を記録する（15分）。
- 枠内の確認: `git ls-files .concept` が charter.yml / autopilot.yml / ontology_budget.yml の3ファイルのみ。ガードの `CONCEPT_RUNTIME` にある12ファイルすべてが `git check-ignore -q` で exit 0（archive/ontology.snapshots/ontology.yml を含む）。`python -m pytest tests-unit/concept_metadata_tracking_test.py -q` が15件合格。確認結果はいずれも同じ候補に結び付ける。
- Acceptance: 枠内の確認がすべて合格し、同一候補の `make test` が 0 failed。収集エラーやタイムアウトは pending。全件の実測が枠内に収まらなければ、既存の許可済み検証枠で同じ候補の結果を回収する。必要なテスト環境は `requirements.txt` と `tests-unit/requirements.txt` を参照。
- 依存: TAS が再開し、既存の検証環境を利用できること。`.gitignore` の既存規則を使い、runtime のローカルファイルと #55 の履歴を保持する。
- 完了時: MS-003 の charter evidence と [実行用マイルストーン](../MILESTONES.md#ms-003-concept-synchronization) を実測に合わせ、metadata formatter を再実行する。WP-A2 を次の枠に戻す。

## 後続 — WP-A2（約30分、WP-C0 の後）

- **Plan Ref**: `COMFYUI-FORK-STABILITY`（[ORDER](../../ORDER.md)）。状態は [WP-A2カード](../MILESTONES.md#work-wp-a2) が正本: waiting。
- 目的: CFLT-ASSETPERSIST-001 の main 上の状態を確認し、MS-002 を証拠に基づいて確定する。
- 作業: `alembic_db/README.md` と versions 0001〜0008 を照合する。必要なら隔離 DB で `alembic upgrade head` / `alembic current` を確認し、同一候補に対する有効な `make test` 結果を確認する。
- Acceptance: migration 実行が exit 0、単一 head が一致、README が実装と一致、同一候補の `make test` が 0 failed。確認できない項目は pending とする。
- 依存: WP-A1 の証拠取得済み。WP-C2 は同じ charter の編集を避けるため後続。
- 完了時: charter と `docs/MILESTONES.md` の MS-002 を証拠に合わせて更新し、metadata formatter を再実行する。

## 後続 — WP-C2（約30分）

- **Plan Ref**: `COMFYUI-FORK-STABILITY`（[ORDER](../../ORDER.md)）。状態は [WP-C2カード](../MILESTONES.md#work-wp-c2) が正本: waiting。
- 対象 SHA、実行条件、`make test` の passed / failed / skipped を記録する。WP-C0 または WP-A2 の結果は同じ候補と条件であれば再利用できる。MET-001 を実測に合わせ、MS-003 の状態は charter の exit criteria と証拠に従って確定する。
- WP-A2 の charter 更新後に着手する。過去の観測値は現在値へ転用しない。

## 計画接続の判定 — WP-S2-1 / WP-S2-2

判定: dispatch の候補比較経路は plan 由来の作業を選択できており、LOOP.md への候補源追加は不要。2026-10-30 の記録では plan 参照 13/14 run、plan 由来候補の比較 12/14 run、選択・実行 10/14 run、waiting 2 run、成果着地 5 commit。WP-S2-1 の結果は `8bb2cfcc`、WP-S2-2 の現状維持方針は `eb51e196` に記録された。両コミットは2026-12-03のローカル `origin/main` `fc3a8a39` に対し `git merge-base --is-ancestor` が exit 1。既存 dispatch の選択記録・対象 SHA に紐づく着地の結果が確認できるまで verifying。
