# ComfyUI の計画

- [目的と成功条件の正本](.concept/charter.yml#product_goal)
- [現在地と長期方針](docs/plan/long-term-direction.md)
- [実行用マイルストーン](docs/MILESTONES.md)
- [評価](EVAL.md)

## 現在の優先順

[停止時評価](docs/plan/long-term-direction.md#停止時評価)では、追跡対象に戻った `.concept` の実行時ファイルが回帰テストを止めている。再開時は対象の `main` で追跡状態を確認し、[WP-C0](docs/plan/milestones.md#次の一枠-wp-c0) の境界復元から着手する。

1. WP-C0でseed 3件の追跡、runtime 12件の除外、専用テスト15件を確認し、同じ候補の `make test` を完走させる。
2. WP-C0の受入後、WP-A2で隔離SQLiteのmigrationとREADMEを照合する。続くWP-C2は実測で概念同期を受け入れる。作業条件は [実行手順](docs/plan/milestones.md) を参照する。
3. 段階を進める前に [EVAL.md](EVAL.md) で対象SHAごとのテスト範囲を照合する。全件実行の結果が欠ける場合は、既存の検証枠で同じ候補の証拠を回収する。
