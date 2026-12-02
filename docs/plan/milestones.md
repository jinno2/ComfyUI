# ComfyUI fork — 現行実行波

目的・状態の正本は [`.concept/charter.yml`](../../.concept/charter.yml)。[長期方針](long-term-direction.md) に停止時評価、[実行用マイルストーン](../MILESTONES.md) に現行状態と次の一枠を置く。本書は WP の手順、依存、過去の実行波の ID と根拠を保持する。

<!-- BEGIN: GENERATED -->

## 実行順と取得済みの証拠

- 優先順: MS-003 WP-C0（追跡境界の復元・make test 回帰の最優先）→ P1 の MS-002 WP-A2 → P2 の MS-003 WP-C2。charter を更新する WP は直列に行う。
- 停止時の判断と再開条件は [2026-12-03 の評価](long-term-direction.md#停止時評価--2026-12-03) を参照。以下の旧評価は当時の観測。
- WP-A1 は完了。隔離 DB の `upgrade head` と `current` が単一 `0008_missing_content_age` になった証拠は [wp-a1-alembic-chain.md](evidence/wp-a1-alembic-chain.md) にある。
- WP-A2 は main で README と migration の整合、同一候補 test の証拠が未確認。詳細は `docs/MILESTONES.md` MS-002。
- WP-C1 は着地済み（2026-11-03、`eadbeeeb`）。WP-C2 の新鮮な MET-001 実測は未取得。
- WP-S2-1 / WP-S2-2 の記録は、plan 由来候補の参照（14 run 中13）と選択・実行（14 run 中10）を根拠に、TAS dispatch の接続を現状維持とした。追加の LOOP 変更は不要との判断で、LOOP 管理印は変更しない。
- WP-S2 の記録コミット `8bb2cfcc` / `eb51e196` は、2026-12-03 にローカル `origin/main` `9d5da807` と `git merge-base --is-ancestor` で照合し、いずれも exit 1。記録の実行結果と方針はあるが、default 着地は未確認のため M-S2 は verifying。

## 停止時評価 — run-5707669ae112

- 観測: 制御平面は `prod-conservative` / `failed`、reason `unknown`。関連する ComfyUI run `20261118-173303-344644` の評価入力と worker 報告では、期限超過との誤認から読み取り専用の実行可能性調査を選択・記録し、期限内との訂正後も元の bounded-improvement mission と定義範囲が異なるため、改善・テスト・commitを行わず終了したとある。
- 判定: worker 報告上は deadline の誤認と選択タスク定義の範囲不一致が未実行の原因。制御平面の独立した失敗分類は未確認なので reason は unknown のまま保持し、コード/CI/資源障害とは判定しない。
- 計画: 既存の MS-001〜MS-005 と優先順を維持する。現在の次項目は WP-A2。停止した bounded-improvement mission の再開は TAS が新しい dispatch を発行するまで待つ。
- 再開条件・次の一手（約30分）: 新 dispatch で UTC deadline と元 mission を照合し、LOOP の優先順から候補を一つ選び、その候補の指定検証と1 commitまで完了する。選択タスク定義を元 mission の範囲に合わせ、push/deploy は行わない。制御平面の停止理由は、構造化 outcome が得られた時だけ更新する。

## 停止時評価 — 2026-11-23（run 20261122-193842-311751 landing block）

- 観測: 制御平面の停止観測は前回評価済みの `run-5707669ae112`（上記）のまま。最新の失敗は 2026-11-22T19:38Z の bug-fix run `20261122-193842-311751` で、worker は定義タスク（PR #66 auto-merge block の root-cause 証拠作成）を完了し、run branch に commit `9b073fbc`（`docs/plan/evidence/20261123-pr66-outcome-check-registration.md` + `docs/llm-wiki/relations.md` 観察）を残したが、着地が merge 前に blocked（evaluation-or-landing-failed）。成果は保存済み worktree にあり、default（main @ `128be722`）には未着地。
- 判定: 原因は repo 外。tas_autopilot `post_dispatch.py`（sha256 `e5c66eec…`）の `_REQUIRED_CHECK_*` テーブルに `jinno2/ComfyUI` が未登録で、`_repo_expects_pr_checks` が `.woodpecker.yml` 存在だけで fail-closed に True を返すため、green CI を含む全 PR の auto-merge が block される。PR #66 は owner 手動 merge、PR #63 は OPEN のまま。repo 内に残る欠陥なし（charter parse exit 0）。
- 計画: 維持。MS-001〜MS-005 の状態・優先順・次の一枠（WP-A2）は変更しない。
- 未解決依存: (1) tas_autopilot 側の登録修正（外部 follow-up、`docs/llm-wiki/relations.md` に記録済み）、(2) commit `9b073fbc` の着地 — 本 run では再作成・再適用せず既存 TAS landing 経路で処理する。
- 再開条件: 登録完了後に TAS が既存経路で dispatch を継続し、着地 blocked が再発しないこと。次の約30分作業は WP-A2 のまま。

## 停止時評価 — 2026-11-27

- 観測: 制御平面の停止観測は `run-5707669ae112`（`prod-conservative` / `failed` / reason `unknown`、2026-11-18 評価）のまま変化なし。2026-11-23 の 3 失敗 run を経て前回の停止時評価は PR #67 として 2026-11-24T04:10:24Z に着地（main `f5536936`）。最新の失敗は 2026-11-24T09:38Z run `20261124-093848-120294`: worker は `[push_denied]` 403 root-cause 調査を完了し commit `48a929c2`（evidence `20261124-push-denied-403-root-cause.md`）を保存済み worktree に残したが着地 blocked。
- 判定: 停止原因は repo 外。403 はホスト GitHub 資格層（`insteadOf` 資格埋め込み + `nobu007` 資格注入）で、`setup` commit `65a2fae` で是正済み。着地 blocked の構造原因は tas_autopilot の `_REQUIRED_CHECK_*` への `jinno2/ComfyUI` 未登録による全 PR auto-merge block（前回評価と同一）。repo 内欠陥なし（charter parse 再確認 exit 0）。
- 計画: 維持。MS-001〜MS-005 の状態・優先順・次の一枠（WP-A2）は変更しない。
- 未解決依存: (1) tas_autopilot 側の登録修正（外部 follow-up、`docs/llm-wiki/relations.md` 記録済み）、(2) commit `48a929c2` の着地、(3) commit `9b073fbc` の着地 — いずれも既存 TAS landing 経路で処理し本 run では再作成しない。
- 再開条件: 登録完了後に着地 blocked が再発しないこと。次の約30分作業は WP-A2 のまま。詳細は[長期方針の 2026-11-27 評価](long-term-direction.md#停止時評価--2026-11-27)を参照。

## 停止時評価 — 2026-11-28

- 観測: 制御平面の停止観測は `run-5707669ae112`（`prod-conservative` / `failed` / reason `unknown`、2026-11-18 評価）のまま変化なし。2026-11-27T14:07Z care run は正常完了し、その評価 commit `88c457f0` は PR #68 として push 済み（CI green は worker 報告、未再観測）だが未 merge。最新の失敗は 2026-11-27T20:15Z run `20261127-201502-331895`: worker は commit `0261cdcf`（2026-11-28 停止評価・MS-001 証拠反映・relations 再検証）を旧 base `f5536936` 上に残したが、着地 ff-merge が diverging、続く base tip `88c457f0` への rebase が `REPO_METADATA.json` / `docs/plan/*` で衝突し失敗。成果は保存済み worktree `/home/jinno/ComfyUI-aihub-20261127-201502-331895` にある。
- 判定: 停止原因は repo 外。PR #68 が tas_autopilot `_REQUIRED_CHECK_*` 未登録による auto-merge block で未 merge のため、後続 run が旧 base 上で同じ計画ファイルを編集して着地 rebase 衝突する積み上げ構造が直接原因。根本は前回評価と同一の登録欠落。repo 内欠陥なし（charter parse 再確認 exit 0）。
- 計画: 維持。MS-001〜MS-005 の状態・優先順・次の一枠（WP-A2）は変更しない。
- 未解決依存: (1) tas_autopilot 側の登録修正（外部 follow-up、`docs/llm-wiki/relations.md` 記録済み）、(2) PR #68（`88c457f0`）の着地、(3) commit `0261cdcf` の成果の着地、(4) commit `48a929c2` / `9b073fbc` の着地 — 再作成せず既存 TAS landing 経路で処理する。
- 再開条件: 登録完了後に着地 blocked が再発しないこと。次の約30分作業は WP-A2 のまま。本 run は base tip `88c457f0` 上で直接作業して rebase 衝突構造を回避した。詳細は[長期方針の 2026-11-28 評価](long-term-direction.md#停止時評価--2026-11-28)を参照。

## 停止時評価 — 2026-11-30

- 観測: 制御平面は `run-5707669ae112`（`prod-conservative` / `failed` / reason `unknown`、2026-11-18 評価）のまま変化なし。2026-11-28 評価後、PR #68（`88c457f0`）は `061577c9` として、PR #69 相当の孤児ブランチ `tas/auto/4b4cfc7bb619` は owner 手動着地 `48f9f325`（2026-11-30T03:22 JST）として main へ着地し、本評価時点で open PR なし（`gh pr list` 実測）。2026-11-30 の失敗: 00:28Z bug-fix aborted（interactive session active）、01:15Z / 07:41Z bug-fix（final stage evaluation or landing failed）、06:17Z care `20261130-061755-297978`（worker commit `9fa73c55`・次枠 WP-C0 提案）と 12:29Z care `20261130-122954-603762`（worker commit `95e72c42`・WP-A2 維持）はいずれも着地の ff-merge が diverging、続く rebase が `REPO_METADATA.json` / `docs/plan/*` で衝突して失敗。孤児 `0513878a` / `9fa73c55` / `95e72c42` はいずれも main の祖先でない。
- 判定: 停止原因は repo 外（tas_autopilot `post_dispatch.py` の `_REQUIRED_CHECK_*` テーブルへの `jinno2/ComfyUI` 未登録による全 PR auto-merge block。#68/#69 は owner 手動着地）。着地失敗の直接原因は、未着地孤児 commit を含まない新 base `48f9f325` 上での計画ファイル群の再編集による rebase 衝突で、本 run は現 base tip 上で直接作業して回避した。
- repo 内の確認された欠陥: #55 `3b4784fb`（2026-11-17 着地）が `.concept` runtime 生成物 11 ファイル（ambiguities.yml, claims.ndjson, conflicts.yml, decisions.md, invariants.yml, mappings.yml, ontology.yml, ontology_metrics.json, run_state.json, term_queue.yml, tombstones.yml）を再追跡した。main `48f9f325` で `git ls-files .concept` = 14 ファイル、runtime 11 ファイルの `git check-ignore` が不成立（rc=1 ×11、本評価の実測）で `tests-unit/concept_metadata_tracking_test.py` の `test_runtime_metadata_is_ignored` は 11 パラメータ不合格（conftest が torch を要求するため本 worktree では pytest 実行不可、ガードと同値の git 実測で検証）。CI の PR 経路は `.woodpecker.yml` が 4 ファイルのみ選別するため green のまま。`make test` は main で 0 failed を満たさない。
- 計画: 維持しつつ改訂する。目的・milestone 状態・優先順の枠組みは不変だが、LOOP.md の候補順（1. make test の失敗）に従い、直近の一枠を WP-A2 から WP-C0（追跡境界の復元）へ変更し、WP-A2 は後続枠へ繰り下げる。孤児 `9fa73c55` の WP-C0 提案を独立検証のうえ採用し、`95e72c42` の不採用判断（WP-A2 維持）は、独立検証した回帰と LOOP 候補順に照らして本評価で覆した。
- 未解決依存: (1) tas_autopilot 側の slug 登録修正（外部 follow-up、`docs/llm-wiki/relations.md` 記録済み）、(2) 孤児 commit `0513878a` / `9fa73c55` / `95e72c42` / `48a929c2` / `9b073fbc` / `0261cdcf` の着地（再作成せず既存 TAS landing 経路）。
- 再開条件: tas_autopilot への `jinno2/ComfyUI` 登録完了後、TAS が既存経路で dispatch を継続し、着地 blocked が再発しないこと。次の約30分作業は WP-C0。停止解除・mode 変更・host 割当は本リポジトリの権限外。詳細は[長期方針の 2026-11-30 評価](long-term-direction.md#停止時評価--2026-11-30)を参照。

## 次の一枠 WP-C0

- 目的: #55（`3b4784fb`、2026-11-17 着地）が再追跡した `.concept` runtime 生成物 11 ファイルの Git 追跡を解除し、MS-003 の追跡境界（seed 3 ファイル追跡・runtime 12 ファイル除外）を復元する。
- 約30分の作業: ベース SHA と追跡 14 件を確認（5分）。seed 以外の runtime 11 ファイル（ambiguities.yml, claims.ndjson, conflicts.yml, decisions.md, invariants.yml, mappings.yml, ontology.yml, ontology_metrics.json, run_state.json, term_queue.yml, tombstones.yml）を `git rm --cached` で追跡から外す（10分）。Git の追跡・除外結果とガードを確認し、対象 SHA と結果を記録する（15分）。
- 枠内の確認: `git ls-files .concept` が charter.yml / autopilot.yml / ontology_budget.yml の3ファイルのみ。ガードの `CONCEPT_RUNTIME` にある12ファイルすべてが `git check-ignore -q` で exit 0（archive/ontology.snapshots/ontology.yml を含む）。`python -m pytest tests-unit/concept_metadata_tracking_test.py -q` が15件合格。確認結果はいずれも同じ候補に結び付ける。
- Acceptance: 枠内の確認がすべて合格し、同一候補の `make test` が 0 failed。収集エラーやタイムアウトは pending。全件の実測が枠内に収まらなければ、既存の許可済み検証枠で同じ候補の結果を回収する。必要なテスト環境は `requirements.txt` と `tests-unit/requirements.txt` を参照。
- 依存: TAS が再開し、既存の検証環境を利用できること。`.gitignore` の既存規則を使い、runtime のローカルファイルと #55 の履歴を保持する。
- 完了時: MS-003 の charter evidence と [実行用マイルストーン](../MILESTONES.md#ms-003-concept-synchronization) を実測に合わせ、metadata formatter を再実行する。WP-A2 を次の枠に戻す。

## 後続 — WP-A2（約30分、WP-C0 の後）

- 目的: CFLT-ASSETPERSIST-001 の main 上の状態を確認し、MS-002 を証拠に基づいて確定する。
- 作業: `alembic_db/README.md` と versions 0001〜0008 を照合する。必要なら隔離 DB で `alembic upgrade head` / `alembic current` を確認し、同一候補に対する有効な `make test` 結果を確認する。
- Acceptance: migration 実行が exit 0、単一 head が一致、README が実装と一致、同一候補の `make test` が 0 failed。確認できない項目は pending とする。
- 依存: WP-A1 の証拠取得済み。WP-C2 は同じ charter の編集を避けるため後続。
- 完了時: charter と `docs/MILESTONES.md` の MS-002 を証拠に合わせて更新し、metadata formatter を再実行する。

## 後続 — WP-C2（約30分）

- 対象 SHA、実行条件、`make test` の passed / failed / skipped を記録する。WP-C0 または WP-A2 の結果は同じ候補と条件であれば再利用できる。MET-001 を実測に合わせ、MS-003 の状態は charter の exit criteria と証拠に従って確定する。
- WP-A2 の charter 更新後に着手する。過去の観測値は現在値へ転用しない。

## 計画接続の判定 — WP-S2-1 / WP-S2-2

判定: dispatch の候補比較経路は plan 由来の作業を選択できており、LOOP.md への候補源追加は不要。2026-10-30 の記録では plan 参照 13/14 run、plan 由来候補の比較 12/14 run、選択・実行 10/14 run、waiting 2 run、成果着地 5 commit。WP-S2-1 の結果は `8bb2cfcc`、WP-S2-2 の現状維持方針は `eb51e196` に記録された。default 着地を確認するまでは、この記録を確定完了として扱わない。
