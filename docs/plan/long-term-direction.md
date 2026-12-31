# ComfyUI fork — 長期方針

本書は2026-12-03の停止時評価記録。現行の長期計画は [`docs/GOAL_LONG_TERM.md`](../GOAL_LONG_TERM.md)。

2026-12-03 の評価基点はローカル `origin/main` の `fc3a8a399f299d28f1d8046a003c32e93a8e4d23`。目的・失敗数や CI の期待値・非目標・マイルストーンの正本は [charter](../../.concept/charter.yml)。作業入口は [ORDER.md](../../ORDER.md)、評価手順は [EVAL.md](../../EVAL.md)、現行状態と次作業は [実行用マイルストーン](../MILESTONES.md) を参照する。

## 目的と到達点

charter の推定 north star に従い、画像生成研究を起点に画像・動画・3D・音声を扱うノードグラフ型 ComfyUI fork を安定提供する。fork 固有の基盤とアセット永続化の整合を保ち、概念の追跡境界と fork の状態を確認できる状態を目指す。上流の取り込みは所有者が指示した時だけ扱う。開発 dispatch と着地は TAS、CI は Woodpecker が担当する。運用の責務と起動条件は [AUTOMATION.md](../../AUTOMATION.md)、自律 run の規約は [LOOP.md](../../LOOP.md) に従う。

| 段階 | 現状との差 | 優先順・依存・出口と次の作業 |
|---|---|---|
| 受入基盤の回復 | MS-001 の Makefile と Woodpecker の gate は現存する。MS-003 の追跡回帰は単体テストの既知の阻害要因。対象 SHA の PR / main push 両方の CI 証拠は未確認。 | [WP-C0](milestones.md#次の一枠-wp-c0) を最優先とし、境界の確認と対象候補の全件テストを揃える。続いて MS-001 の CI 条件を照合する。 |
| 永続化と概念同期の受入 | MS-002 はモデル6表と revision 0001〜0008 の線形連鎖があり、WP-A1 の隔離実行証跡もある。README との整合の受入判断と対象候補の全件テストは pending。MS-003 は境界復元後の受入証拠が必要。 | WP-C0 後に WP-A2、続いて WP-C2。charter 更新は直列に行い、各 MS の [Acceptance](../MILESTONES.md) を満たした証拠が揃えば状態を更新する。 |
| 計画候補と運用の照合 | [実行波](milestones.md#計画接続の判定--wp-s2-1--wp-s2-2) に TAS が計画候補を比較した観測がある。当該計画接続の結果を記録したコミットはローカル既定ブランチの祖先にない。 | 既存 dispatch の対象、選択結果、着地を照合し、候補接続の可否を確定する。運用と LOOP の変更可否は既存の所管と権限に従う。 |
| fork 状態の継続確認と手順の整合 | MS-004 の固定基準での計測は下記のとおり。上流の現在値は未確認。MS-005 は具体的な未修正候補が未特定。 | 新鮮な upstream ref が利用できる時に MS-004 の claim を照合する。MS-005 は LOOP の候補選択で差分が見つかった時に、手順と実装の一致までを有界な一件として扱う。 |

計画全体の状態は実行用マイルストーンで判定する。全項目の受入後は既存目的に沿う増分があるかを評価し、目的の達成も証拠で確認できた時点で `Plan-Status: achieved` とする。

## 停止時評価

- **停止理由**は `unknown`（今回の TAS 入力は `last_execution=null`、`reason=unknown`）。直近の失敗記録 `20261201-095848-218612` は、`worker_stderr.txt` に無出力1800秒で watchdog が停止したと記録し、`exit_code.txt` は 1。確認できるのはその run の終了経路までで、今回の停止との因果は未確認。
- **着地の依存**。計画 PR #71 の内容はローカル `origin/main` の `fc3a8a39` に含まれる。TAS のローカル `origin/main` `c273dbda49` の `tas_autopilot/control_plane/post_dispatch.py` では、個別登録のない Woodpecker リポにも共通の `ci/woodpecker/pr/woodpecker` と発行元 `tas-bot` を求める。稼働中の TAS への反映、対象候補の CI 結果と TAS の着地結果は未確認。
- **追跡境界**。2026-12-03T00:43Z に基点で再測定し、`.concept` の追跡は14件、runtime 12件の通常の `git check-ignore` は1/12、`--no-index` は12/12、YAML parse は成功。追跡状態とテスト入力が基点と同じ計画候補で `python3 -m pytest -q tests-unit/concept_metadata_tracking_test.py` を実行し、4 passed / 11 failed（exit 1）を再現した。次の約30分枠は [WP-C0](milestones.md#次の一枠-wp-c0) を維持する。
- **fork 状態**。同日、`git rev-list --count 'a402fd40^2..origin/main'` は80件。契約の固定 upstream pin と基点の `git rev-list --left-right --count '43f4f0b1c715bfee306a10f335e0c48567880e72...origin/main'` は 0 / 65。このゼロは固定 pin との実測値で、上流の現在値は `unknown`。
- **判断と再開条件**。実行順と段階を維持し、評価と入口を整備する。TAS が既存経路で新規 dispatch を発行し、最新ベースと残り実行枠を確認できたら WP-C0 で追跡境界とガードを約30分で検証する。全件テストの結果が枠内に届かない場合は、同じ候補で有効な証拠を回収してから受け入れる。計画の配送、停止理由の解明、元タスクと各マイルストーンの受入は [評価](../../EVAL.md) に従い個別に判定する。
