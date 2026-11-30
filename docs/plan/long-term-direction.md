# ComfyUI fork — 長期方針

再確認: 2026-11-30（基準: `origin/main` @ `48f9f325`）。目的・成功指標・非目標とマイルストーン状態の正本は [`.concept/charter.yml`](../../.concept/charter.yml)。本書は現状との差、優先順、到達段階を示す。実行可能な受入条件と次の一手は [`../MILESTONES.md`](../MILESTONES.md) を参照し、詳細を重複して管理しない。

## 目的と境界

charter の推定 north star は、画像生成研究を起点に、画像・動画・3D・音声を扱うモジュラーなノードグラフ型 ComfyUI fork を、上流へ自動追従せず安定提供し続けること。成功指標は `make test` が 0 failed であること（MET-001）、Woodpecker の Ruff + `tests-unit` gate が PR と `main` push で green であること（MET-002）、fork 固有状態を可視化すること。外部通信、deploy/release、上流への自動追従・操作は非目標。

実装・運用の責務は既存の所有者に従う。ComfyUI はノードグラフと fork 固有変更、TAS は dispatch と着地、Woodpecker は CI、所有者は上流取り込みと driver 変更を担う。権限は現在の task packet が定める。上流取り込みは所有者の明示指示時のみ行う。

## 現状と到達点

| ID | 到達点・現状との差 | 状態・根拠 | 優先順・依存・出口 | 次の一手 |
|---|---|---|---|---|
| MS-001 | fork の基盤と CI gate を維持する。標準 Makefile ターゲットと Woodpecker 設定がある。 | achieved。charter の `done`、Makefile、`.woodpecker.yml`。 | P0、依存なし。charter の test と CI gate 条件を維持する。MET-001/002 の過去の記録を現在の実測へ読み替えない。 | 維持。新しい作業は通常候補選択に従う。 |
| MS-002 | アセット永続化の実装はあるが、main 上の README 手順と受入証拠の整合は未確定。WP-A1 の隔離 DB 実行証拠は [`evidence/wp-a1-alembic-chain.md`](evidence/wp-a1-alembic-chain.md) にある。 | in_progress。WP-A2 成果の main 着地と同一候補 `make test` 証拠は未確認。 | P1、WP-A1 → WP-A2。隔離 DB migration、README と versions 整合、同一候補の test acceptance を満たし、charter に証拠を反映する。 | WP-A2 を約30分枠で実施。詳細は [milestones.md](milestones.md)。 |
| MS-003 | `.concept` の追跡構成と runtime 除外は #55（`3b4784fb`、2026-11-17 着地）が runtime 11 ファイルを再追跡して回帰した状態（2026-11-30 再観測）。境界の復元が最優先で、MET-001 の再観測は復元後に整える。 | in_progress。2026-11-30 観測: `git ls-files .concept` = 14 ファイル、runtime 11 ファイルの check-ignore 不成立（rc=1 ×11）、ガードテスト相当の検証で 11 件不合格。2026-11-11 の 3 ファイル追跡は過去観測。 | P2 だが make test 全体を壊す回帰のため LOOP 候補順で最優先。charter の YAML・追跡・除外条件を復元し、MET-001 を復元後の test run と対象 SHA で記録する。 | WP-C0（追跡境界の復元）を次の一枠として実施する。WP-C2 は WP-A2 の後。 |
| MS-004 | fork 固有コミット数と上流同期状態を新鮮な計測で把握する。現在のローカル upstream ref の鮮度は未確認。 | in_progress。新鮮な計測 claim は pending。 | P1、fresh upstream baseline が必要。charter の ForkUpstreamSync 計測条件を満たす。 | 新鮮な参照を利用できる既存の許可済み作業時に計測し、欠けた入力は unknown のままにする。 |
| MS-005 | docs と実装の不一致を継続して解消する。今回、具体的な未修正の不一致は追加調査していない。 | planned。charter の手動レビュー条件が根拠。 | P2、依存なし。具体的な不一致を特定し、実装と文書を照合して解消する。 | LOOP の通常候補選択で具体的な候補が見つかった時に分解する。 |

MS-001〜MS-005 の定義と状態は charter、実行可能な AC と次の一手は [`../MILESTONES.md`](../MILESTONES.md) に置く。項目の状態は charter の `done` / `active` / `planned` を同ファイルの語彙へ対応させる。

## 計画段階

1. **回帰を復元し受入証拠を確定する** — MS-003 の WP-C0（追跡境界の復元）を最優先で完了し、MS-002 の WP-A2、MS-003 の MET-001 実測を確定する。共通の charter 更新は直列化する。
2. **計画候補の接続を確認する** — WP-S2-1 / WP-S2-2 の記録は、TAS dispatch が計画候補を比較し、追加の LOOP 変更を要しないという現行方針を示す。14 run 中13 runで計画参照、10 runで計画由来候補の選択・実行を観測した（2026-10-30 の記録）。記録の default 着地は未確認のため、本段階は verifying とする。WP ID と根拠は [milestones.md](milestones.md) を参照。
3. **上流同期の準備** — 自動追従は行わない。所有者の明示指示がある時だけ既存の手順で分割する。

## 停止時評価 — 2026-11-18

- 制御平面の観測は `run-5707669ae112` / `prod-conservative` / `failed`、理由 `unknown`。関連する ComfyUI dispatch run `20261118-173303-344644` の評価入力と worker 報告では、期限を過ぎたと誤認して読み取り専用の実行可能性調査を選び、その定義を記録した後に実際の期限内と訂正している。それでも元の bounded-improvement mission とは記録済み定義の範囲が違うため、改善作業・テスト・commitを行わず終了したと報告されている。
- したがって最も具体的な確認結果は、期限の誤認に続く選択タスクの範囲不一致であり、ComfyUI のコード、CI、または実行資源の障害を示す証拠はない。ただし、制御平面の失敗理由を独立して裏付ける outcome 詳細は確認できていないため、制御平面上の reason は `unknown` のまま扱う。
- 目的・既存 milestone は変更せず計画を維持する。未解決依存は、制御平面に独立した失敗分類がないことと、元 mission が未実行であること。停止解除や runtime 再起動は本リポジトリの権限外。
- 再開条件: TAS が既存経路で元の bounded-improvement mission を新しい dispatch として発行し、deadline を UTC で確認したうえで、記録する選択タスクを元 mission の候補選定・1件実行・検証・commit の範囲に一致させる。次の約30分作業はその新 dispatch で LOOP の候補順を確認して最初の適格候補を一つ完了すること。受入条件は当該候補の指定検証が成功し、変更が1 commitにまとまり、push/deployを行わないこと。現在の製品計画の直近 WP-A2 はこの再開を理由に変更しない。

## 停止時評価 — 2026-11-23

- 観測: 制御平面の停止観測は前回評価済みの `run-5707669ae112` / `prod-conservative` / `failed` / reason `unknown` のまま（[2026-11-18 評価](#停止時評価--2026-11-18)参照。新たな構造化 outcome は得られていない）。それ以降の実績では、2026-11-21T08:06Z と 2026-11-22T18:27Z の care run が正常完了し、2026-11-22T19:38Z の bug-fix run `20261122-193842-311751` は worker が定義タスクを完了して run branch に commit `9b073fbc`（`docs/plan/evidence/20261123-pr66-outcome-check-registration.md` 新規 + `docs/llm-wiki/relations.md` 観察追記）を残したが、着地が merge 前に blocked（evaluation-or-landing-failed）となり、成果は保存済み worktree `/home/jinno/ComfyUI-aihub-20261122-193842-311751` にとどまっている。
- 原因: 当該 run の検証済み調査（着地済みの PR #63 調査と同一の外部依存）では、`tas_autopilot/control_plane/post_dispatch.py`（sha256 `e5c66eec…`）の `_REQUIRED_CHECK_CONTEXTS` / `_REQUIRED_CHECK_RUNS` / `_REQUIRED_CHECK_CONTEXT_PRODUCERS` に `jinno2/ComfyUI` が未登録で、`_repo_expects_pr_checks` は `.woodpecker.yml` の存在だけで True（fail-closed）を返すため、green CI の PR を含む全 ComfyUI PR で auto-merge が block される。PR #66（head `7ee1116e`、CI SUCCESS）は owner が 2026-11-22T19:22:54Z に手動 merge し、PR #63 は同理由で未だ OPEN。
- repo 内に残る欠陥は確認されていない: `.concept/charter.yml` の YAML parse は 2026-11-22T19:38Z run で exit 0 を再確認（2026-11-21 評価時の malformed 指摘は #64/#65 で修復済み）。make test / CI の失敗は観測されていない。
- 未解決依存: (1) tas_autopilot 側の slug 登録修正（repo 外。`docs/llm-wiki/relations.md` の follow-up として記録済み）、(2) commit `9b073fbc` の未着地（重複して再作成せず、既存 TAS landing 経路で着地を待つ）。
- 判定: 計画を維持する。停止原因は着地レーンの外部設定欠落であり、目的・milestone・優先順（MS-001 achieved 維持、次の一枠は MS-002 WP-A2）は変更しない。
- 再開条件: tas_autopilot への `jinno2/ComfyUI` 登録完了後、TAS が既存経路で dispatch を継続し、着地 blocked が再発しないこと。次の約30分作業は WP-A2 のまま変更しない。停止解除・mode 変更・host 割当は本リポジトリの権限外。

## 停止時評価 — 2026-11-27

- 観測: 制御平面の停止観測は前回評価済みの `run-5707669ae112` / `prod-conservative` / `failed` / reason `unknown` のまま（新たな構造化 outcome なし）。それ以降の実績では、2026-11-23 の 3 bug-fix run（02:06Z / 10:44Z / 19:46Z、いずれも files_changed=0、final stage evaluation or landing failed）を経て、2026-11-23 の停止時評価は PR #67（head `5cb22df6`）として 2026-11-24T04:10:24Z に main へ着地済み（現 HEAD `f5536936`）。最新の失敗は 2026-11-24T09:38Z の bug-fix run `20261124-093848-120294` で、worker は慢性失敗 `[push_denied]` 403（`Permission to jinno2/ComfyUI.git denied to nobu007`）の root-cause 調査を完了し、commit `48a929c2`（`docs/plan/evidence/20261124-push-denied-403-root-cause.md` 新規 + `docs/llm-wiki/log.md` 記録）を保存済み worktree `/home/jinno/ComfyUI-aihub-20261124-093848-120294` に残したが、着地が merge 前に blocked（evaluation-or-landing-failed）。
- 原因: 403 push_denied は repo 外のホスト GitHub 資格層の欠陥（資格を URL に埋め込むグローバル `url.<base>.insteadOf` 書換えが残留し、push 権限のない自動化アカウント `nobu007` の資格が提示された）。是正は repo 外の `setup` commit `65a2fae`（insteadOf ガード + `~/.git-credentials` の `gh auth token` 日次同期）で実施済み。着地 blocked の残る構造原因は変わらず tas_autopilot `post_dispatch.py` の `_REQUIRED_CHECK_*` テーブルへの `jinno2/ComfyUI` 未登録による全 PR auto-merge block（[2026-11-23 評価](#停止時評価--2026-11-23)参照）。
- repo 内に残る欠陥は確認されていない: `.concept/charter.yml` の YAML parse を本評価時に再確認（exit 0）。make test / CI の失敗は観測されていない。
- 長期目的と現状の差: MS-001〜MS-005 の到達度に変化なし（MS-002 WP-A2 の main 上の証拠が未取得のまま）。停止は着地レーンの外部要因であり、計画上の作業内容の欠陥ではない。
- 未解決依存: (1) tas_autopilot 側の slug 登録修正（repo 外。`docs/llm-wiki/relations.md` の follow-up として記録済み）、(2) commit `48a929c2` の未着地（再作成せず既存 TAS landing 経路で処理）、(3) commit `9b073fbc`（2026-11-22 run 由来）の未着地（同様に既存経路で処理）。
- 判定: 計画を維持する（改訂也不要、達成でもない）。停止原因はすべて repo 外の着地レーン設定であり、目的・milestone・優先順（MS-001 achieved 維持、次の一枠は MS-002 WP-A2）は変更しない。
- 再開条件: tas_autopilot への `jinno2/ComfyUI` 登録完了後、TAS が既存経路で dispatch を継続し、着地 blocked が再発しないこと（403 側は setup で是正済みのため、dry-run push が通る状態を維持）。次の約30分作業は WP-A2 のまま。停止解除・mode 変更・host 割当は本リポジトリの権限外。

## 停止時評価 — 2026-11-28

- 観測: 制御平面の停止観測は前回評価済みの `run-5707669ae112` / `prod-conservative` / `failed` / reason `unknown` のまま（新たな構造化 outcome なし）。2026-11-27T14:07Z の care run は正常完了し、その停止時評価 commit `88c457f0` は PR #68 として push 済み（CI green は worker 報告、本評価では再観測していない）だが未 merge。最新の失敗は 2026-11-27T20:15Z の care run `20261127-201502-331895`: worker は定義タスクを完了し commit `0261cdcf`（2026-11-28 停止評価の記録、MS-001 への green PR gate 証拠の反映、`docs/llm-wiki/relations.md` の再検証）を旧 base `f5536936` 上の run branch に残したが、着地の ff-merge が diverging で失敗し、続く base tip `88c457f0` への rebase が `REPO_METADATA.json` / `docs/plan/long-term-direction.md` / `docs/plan/milestones.md` で衝突して失敗した。成果は保存済み worktree `/home/jinno/ComfyUI-aihub-20261127-201502-331895` にある。
- 原因: 着地の積み上げ構造。PR #68（`88c457f0`）が tas_autopilot `post_dispatch.py` の `_REQUIRED_CHECK_*` テーブルへの `jinno2/ComfyUI` 未登録による auto-merge block で未 merge のため、後続 run が旧 base 上で同じ計画ファイル群を編集し、着地時の rebase で衝突する。根本原因は repo 外の登録欠落で[2026-11-23 評価](#停止時評価--2026-11-23)と同一。repo 内に残る欠陥は確認されていない（charter parse を本評価時に再確認、exit 0）。
- 長期目的と現状の差: MS-001〜MS-005 の到達度に変化なし（MS-002 WP-A2 の main 上の証拠が未取得のまま）。停止は着地レーンの外部要因であり、計画上の作業内容の欠陥ではない。
- 未解決依存: (1) tas_autopilot 側の slug 登録修正（repo 外。`docs/llm-wiki/relations.md` の follow-up として記録済み）、(2) PR #68（`88c457f0`）の着地、(3) commit `0261cdcf` の成果の着地（再作成せず既存 TAS landing 経路で処理）、(4) commit `48a929c2` / `9b073fbc` の着地（同様に既存経路）。
- 判定: 計画を維持する（改訂也不要、達成でもない）。目的・milestone・優先順（MS-001 achieved 維持、次の一枠は MS-002 WP-A2）は変更しない。
- 再開条件: tas_autopilot への `jinno2/ComfyUI` 登録完了後、TAS が既存経路で dispatch を継続し、着地 blocked が再発しないこと。次の約30分作業は WP-A2 のまま。停止解除・mode 変更・host 割当は本リポジトリの権限外。本 run は前回失敗の再発防止として、base tip `88c457f0` の上で直接作業して着地 rebase 衝突の構造を回避した。

## 停止時評価 — 2026-11-30

- 制御平面の停止観測は `run-5707669ae112` / `prod-conservative` / `failed` / reason `unknown` のまま変化なし（新たな構造化 outcome なし。[2026-11-18 評価](#停止時評価--2026-11-18)参照）。2026-11-28 評価以降、PR #68（`88c457f0`）は `061577c9` として main へ着地し、PR #69 相当の孤児ブランチ `tas/auto/4b4cfc7bb619` は owner 手動着地 `48f9f325`（2026-11-30T03:22 JST）として main へ着地した（本評価時点で open PR なし、`gh pr list` 実測）。2026-11-30 の失敗 run は 00:28Z bug-fix aborted（interactive session active）、01:15Z / 07:41Z bug-fix（final stage evaluation or landing failed）、06:17Z care `20261130-061755-297978`（worker は停止評価 commit `9fa73c55`、次枠 WP-C0 提案）、12:29Z care `20261130-122954-603762`（worker は停止評価 commit `95e72c42`、WP-A2 維持）。いずれの care run も着地の ff-merge が diverging で失敗し、続く base tip `48f9f325` への rebase が `REPO_METADATA.json` / `docs/plan/*` で衝突した（孤児 `0513878a` / `9fa73c55` / `95e72c42` はいずれも main の祖先でない）。
- 原因: 停止観測の原因は repo 外のまま（tas_autopilot `post_dispatch.py` の `_REQUIRED_CHECK_*` テーブルへの `jinno2/ComfyUI` 未登録による全 PR auto-merge block。#68/#69 は owner 手動着地で、[2026-11-23 評価](#停止時評価--2026-11-23)と同一の登録欠落）。着地失敗の直接原因は、未着地孤児を含まない新 base `48f9f325` 上で同じ計画ファイル群を再編集する積み上げ構造による rebase 衝突（[2026-11-28 評価](#停止時評価--2026-11-28)と同一）。本 run は現 base tip 上で直接作業して同じ構造を回避した。
- repo 内の確認された欠陥: #55 `3b4784fb`（2026-11-17 着地）が `.concept` runtime 生成物 11 ファイルを再追跡した。main `48f9f325` で `git ls-files .concept` = 14 ファイル、runtime 11 ファイルの `git check-ignore` が不成立（rc=1 ×11、本評価の実測）で `tests-unit/concept_metadata_tracking_test.py` の `test_runtime_metadata_is_ignored` は 11 パラメータ不合格（conftest が torch を要求するため本 worktree では pytest を実行できず、ガードと同値の git 実測で検証した）。CI の PR 経路は `.woodpecker.yml` が 4 ファイルのみ選別するため green のまま。よって `make test` は main で 0 failed を満たさず、MET-001/MS-003 の受入が現行 main で違反している。これは停止原因ではないが、計画上の最優先回復対象である。
- 長期目的と現状の差: MS-002 WP-A2 の main 上の証拠は引き続き未取得。MS-003 は上記回帰で受入違反の状態。それ以外の到達度に変化なし。停止は着地レーンの外部要因であり、計画上の作業内容の欠陥ではない（回帰は着地済み #55 由来で、計画自体は境界構成を正本のまま維持している）。
- 未解決依存: (1) tas_autopilot 側の slug 登録修正（repo 外。`docs/llm-wiki/relations.md` の follow-up として記録済み）、(2) 孤児 commit `0513878a` / `9fa73c55` / `95e72c42` / `48a929c2` / `9b073fbc` / `0261cdcf` の着地（再作成せず既存 TAS landing 経路で処理）。
- 判定: 計画を維持しつつ改訂する（新規不要、達成でもない）。目的・非目標・成功指標・milestone 状態は不変。ただし LOOP.md の候補順（1. make test の失敗）に従い、直近の約30分枠を WP-A2 から WP-C0（追跡境界の復元）へ変更し、WP-A2 は後続枠へ繰り下げる。孤児 `9fa73c55` が提案した WP-C0 を独立検証のうえ採用する（`95e72c42` は WP-C0 不採用・WP-A2 維持と記録したが、独立検証した回帰と LOOP 候補順に照らして本評価では WP-C0 を採るのが現状の事実に合う）。
- 再開条件: tas_autopilot への `jinno2/ComfyUI` 登録完了後、TAS が既存経路で dispatch を継続し、着地 blocked が再発しないこと。次の約30分作業は WP-C0。停止解除・mode 変更・host 割当は本リポジトリの権限外。

## 更新規則

charter を唯一の目的・マイルストーン正本とし、実行分解、計画入口、`REPO_METADATA.json` を同じ変更で整合させる。観測できない受入条件や参照の鮮度は pending/unknown とし、過去値や未着地ブランチを現在の完了根拠にしない。
