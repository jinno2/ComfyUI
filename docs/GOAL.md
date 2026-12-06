# Goal

## 正本への参照

- 目的と成功条件の正本: [`.concept/charter.yml#product_goal`](../.concept/charter.yml#product_goal)
- 長期計画: [`ORDER.md`](../ORDER.md)
- 評価手順と判定基準: [`EVAL.md`](../EVAL.md)
- Status と実行用マイルストーン: [`docs/MILESTONES.md`](MILESTONES.md)

## Active Goal

- **成果**: [WP-C0](plan/milestones.md#次の一枠-wp-c0) により `.concept` の追跡境界を復元し、[MS-003](MILESTONES.md#ms-003-concept-synchronization) の専用テストと同一候補の `make test` を完走させる。
- **完了条件**: `git ls-files .concept` が seed 3件（`charter.yml`、`autopilot.yml`、`ontology_budget.yml`）のみを示し、runtime 生成物12件が `git check-ignore` で除外され、`pytest tests-unit/concept_metadata_tracking_test.py -q`（15件）および同一候補の `make test` が 0 failed で完走すること。
- **期限**: 次回実行の約30分枠（`WP-C0`）。

## Next Action

1. 対象の `main` で `.concept` の追跡状態を確認し、[WP-C0](plan/milestones.md#次の一枠-wp-c0) の手順で追跡境界の復元と専用テスト・`make test` を実行する。
2. `WP-C0` 受入後、[WP-A2](plan/milestones.md) で隔離 SQLite の migration と `alembic_db/README.md` を照合し、続けて `WP-C2` で概念同期を受け入れる。
