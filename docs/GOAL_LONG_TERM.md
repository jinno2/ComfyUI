# ComfyUI fork — 全体計画（長期）

本書は登録リポジトリの耐久的な全体計画であり、成果・依存・証拠・改訂基準を保持する。個別 Work の手順と日次の優先は持たない。

- 目的・非目標・成功指標の正本: [`.concept/charter.yml`](../.concept/charter.yml#product_goal)
- 短期計画と Plan ID: [`ORDER.md`](../ORDER.md)
- Work の状態と証拠: [`MILESTONES.md`](MILESTONES.md)
- 受入の判定手順: [`EVAL.md`](../EVAL.md)
- 2026-12-03の停止時評価と再開条件: [記録](plan/long-term-direction.md)
- 現行実行波の約30分手順: [実行波](plan/milestones.md)
- ワーカー指示: [`DOT.md`](DOT.md)

## 計画IDと再評価条件

- Plan ID: `COMFYUI-FORK-STABILITY`（[短期計画](../ORDER.md)と同一）
- 許可済み事業参照: none（今回のTask Packetに指定なし。目的は [.concept/charter.yml](../.concept/charter.yml#product_goal) が所有する）
- 対象範囲: fork 固有基盤、アセット永続化、概念追跡、fork 状態の可視化。
- 再評価条件: repoの目的・制約変更、Acceptance結果による依存変更、対象範囲の証拠が計画前提を崩した時、または許可済み事業参照が追加された時。HEADや経過日数だけでは再評価しない。

## 目的と成功指標

上流 Comfy-Org/ComfyUI のローカル fork として、画像・動画・3D・音声を扱うモジュラー型ノードグラフ生成エンジンを、上流へ自動追従しない恒久自律開発で画像生成研究向けに安定提供し続ける。

| 指標 | 目標 |
|---|---|
| MET-001 unit test gate | 全 run で `make test`（pytest tests-unit）が 0 failed。既存テストを壊したまま commit しない。 |
| MET-002 CI gate と fork 状態の可視化 | Woodpecker（Ruff + tests-unit）が PR と main への push で green。fork 固有コミット数は新鮮な git 計測で把握し、docs 内の歴史値と混同しない。 |

非目標は charter の `non_goals` が正本であり、本書では列挙し直さない（upstream への自動追従・upstream 操作・deploy と対外送信・core への外部通信 path 追加・third-party custom_nodes 管理・互換シム保持）。

## 全体計画（成果・依存・証拠）

| 成果 | 優先 | 依存 | 現行の証拠 | 状態 |
|---|---|---|---|---|
| [MS-001](MILESTONES.md#ms-001-fork-infrastructure-stability) fork 固有基盤の安定 | P0 | MS-003 の追跡境界復元（WP-C0） | Makefile 標準ターゲットと `.woodpecker.yml` は存在。現行候補の全件合格と PR / main push 両方の CI 結果は未確認。 | in_progress |
| [MS-002](MILESTONES.md#ms-002-asset-persistence-layer-integrity) アセット永続化の整合 | P1 | WP-A1 → WP-A2 | [WP-A1 実行証跡](plan/evidence/wp-a1-alembic-chain.md)は隔離 DB で `upgrade head` exit 0、`heads` / `current` が単一 `0008_missing_content_age`。README 判定と同一候補の全件合格は未確認。 | in_progress |
| [MS-003](MILESTONES.md#ms-003-concept-synchronization) 概念同期と追跡境界 | P2 | 境界復元は WP-C0、charter 更新は WP-A2 の後（WP-C2） | 対象 `52a5030` で `.concept` は14件追跡（seed 3件とruntime 11件）。runtime 11件の通常 `check-ignore` は失敗し、`--no-index` では12/12が除外。2026-12-03の専用テストは 4 passed / 11 failed。現行候補のテストは未実行。 | in_progress |
| [MS-004](MILESTONES.md#ms-004-フォーク状態の可視化) fork 状態の可視化 | P1 | 新鮮な upstream baseline | 固定 pin との実測は 0 / 65。上流の現在値は `unknown`。 | in_progress |
| [MS-005](MILESTONES.md#ms-005-documentation-and-implementation-alignment) 文書と実装の整合 | P2 | なし | 具体的な未修正候補は未特定。 | planned |

## 段階と順序

1. **受入基盤の回復**: MS-003 の追跡境界を WP-C0 で復元し、同一候補の `make test` 証拠を揃えたうえで MS-001 の CI 条件を照合する。
2. **永続化と概念同期の受入**: WP-A2 で MS-002 を判定し、続いて WP-C2 で MS-003 の受入証拠を charter と MILESTONES に反映する。charter を更新する Work は直列に行う。
3. **fork 状態の継続確認**: MS-004 は新鮮な upstream ref が利用できる時に計測し、欠けた入力は `unknown` と記録する。
4. **手順と実装の整合**: MS-005 は LOOP の候補選択で具体的な不一致が見つかった時に、手順と実装の一致までを有界な一件として扱う。

## 改訂基準

- 各 MS の Acceptance を同一候補 SHA の証拠で満たした時に状態を更新する。未計測は `unknown`、証拠不足は pending のまま残し、欠測を 0 や成功へ補完しない。
- 依存（WP-C0 → WP-A2 → WP-C2）を変える時だけ本書の順序を改訂する。個別の作業手順は実行波と MILESTONES が所有する。
- 外部依存だけが残る場合は `docs/GOAL.md` の `## Active Goal` と `## Next Action` を `none` にし、待機根拠と解除条件を MILESTONES と長期方針の停止時評価に置く。
- 一時的な目標が完了しても本書は削除しない。全 MS 達成後も charter の目的が続く限り保持し、`Plan-Status: achieved` の判定は MILESTONES が行う。
- 新しい driver・台帳・通知経路・cron は作らない。dispatch と着地は TAS、CI は Woodpecker が担当する。
