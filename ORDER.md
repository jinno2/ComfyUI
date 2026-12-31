# ComfyUI の計画

Plan ID: `COMFYUI-FORK-STABILITY`

- 事業参照: none（今回のTask Packetに許可済み事業参照なし。リポジトリの目的は [.concept/charter.yml](.concept/charter.yml#product_goal) と [PURPOSE.md](PURPOSE.md) を参照）
- 計画ノード: fork 固有基盤・アセット永続化・概念追跡境界を整合した状態で維持し、画像生成研究向けComfyUI forkを安定提供する。
- 対象Work: WP-C0（ready）→ WP-A2（waiting）→ WP-C2（waiting）。各WorkのTask・Acceptance・Plan Refは [docs/MILESTONES.md](docs/MILESTONES.md) を参照。

- [目的と成功条件の正本](.concept/charter.yml#product_goal)
- [全体計画（長期）](docs/GOAL_LONG_TERM.md)
- [2026-12-03 の停止時記録](docs/plan/long-term-direction.md)
- [実行用マイルストーン](docs/MILESTONES.md)
- [評価](EVAL.md)

## 現在の優先順

[2026-12-03 の停止時記録](docs/plan/long-term-direction.md#停止時評価)と対象commit `ba0e925621863502d19ebf960bb7f927da534325` の追跡状態で `.concept` の境界回帰を確認した。現在の長期方針は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。次は [WP-C0](docs/MILESTONES.md#work-wp-c0) の追跡境界復元から着手する。

1. WP-C0でseed 3件の追跡、runtime 12件の除外、専用テスト15件を確認し、同じ候補の `make test` を完走させる。
2. WP-C0の受入後、WP-A2で隔離SQLiteのmigrationとREADMEを照合する。続くWP-C2は実測で概念同期を受け入れる。作業条件は [実行手順](docs/plan/milestones.md) を参照する。
3. 段階を進める前に [EVAL.md](EVAL.md) で対象SHAごとのテスト範囲を照合する。全件実行の結果が欠ける場合は、既存の検証枠で同じ候補の証拠を回収する。
