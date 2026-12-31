# ComfyUI の評価

[短期計画](ORDER.md)、[長期計画](docs/GOAL_LONG_TERM.md)

作業の開始・再開時に、[目的と成功指標](.concept/charter.yml)、[長期計画](docs/GOAL_LONG_TERM.md)、対象の [Acceptance](docs/MILESTONES.md) を確認する。成果受入と段階移行の前に、検証対象の SHA（未コミットなら差分も）、実行条件、観測時刻、コマンド・終了コードまたは照合した原本と結果を残す。CI はイベント、対象 SHA、チェックの識別子・発行元・結果を確認する。同じ対象と条件の証拠は再利用できる。

| 成果 | 手順と期待値の出典 | 合否を判定する証拠 |
|---|---|---|
| [MS-001 基盤](docs/MILESTONES.md#ms-001-fork-infrastructure-stability) | [Makefile](Makefile) の `make test`、または [Woodpecker](.woodpecker.yml) の manual イベントで `tests-unit` 全体を実行し、MET-001と照合する。MET-002は候補PRとマージ後の `main` の対応するSHA・イベントを照合する。 | 合格は全件テストの完走と必要な両イベントの green。PR・main push はCPUの選抜スイートを実行するため、両方が green でも全件完走の証拠は別に要る。確認したテストの失敗または必要な gate の失敗は不合格。収集不能、SHA 不明、片方の結果の欠落は該当条件を未確認とする。 |
| [MS-002 アセット永続化](docs/MILESTONES.md#ms-002-asset-persistence-layer-integrity) | [README](alembic_db/README.md) と [モデル](app/assets/database/models.py)・[revision 連鎖](alembic_db/versions/) を照合する。[実行手順のWP-A2](docs/plan/milestones.md) に従い、一時 SQLite DB での結果を [WP-A1 の実行証跡](docs/plan/evidence/wp-a1-alembic-chain.md) と比較し、対象候補の `make test` を確認する。 | 合格には手順の照合結果、隔離 DB での適用終了コードと heads/current の一致、および全件テストの完走結果が必要。実装との不一致・migration やテストの失敗は不合格。必要な証拠が欠ける条件は未確認。 |
| [MS-003 概念同期](docs/MILESTONES.md#ms-003-concept-synchronization) | [WP-C0](docs/plan/milestones.md#次の一枠-wp-c0) と [追跡ガード](tests-unit/concept_metadata_tracking_test.py) に従い、YAMLと `git ls-files .concept` を照合し、runtime 12件を通常の `git check-ignore` で確認する。専用テスト15件と同じ候補の `make test` の結果を記録する。 | 合格は charter の追跡境界・YAML と必要なテストの成立。境界違反、parse エラーまたはテスト失敗は不合格。テストが実行できない場合はその結果を未確認とする。 |
| [MS-004 fork 状態](docs/MILESTONES.md#ms-004-フォーク状態の可視化) | [長期計画](docs/plan/long-term-direction.md) の Git 計測と charter の ForkUpstreamSync claim を照合する。 | 対象 SHA・基準 ref・計測時刻・コマンド出力が再現可能な claim は合格。対象違いまたは出力との不整合は不合格。新鮮な upstream 参照を確認できない場合、現在の同期差は未確認。 |
| [MS-005 文書と実装](docs/MILESTONES.md#ms-005-documentation-and-implementation-alignment) | [LOOP.md](LOOP.md) で選ばれた具体的な不一致について、文書の手順と実装および既存の検証入口を照合する。 | 対象手順を実装に照らして一致を確認できれば合格。不一致が確認できれば不合格。対象が特定されていない場合や証拠が不足する場合は未確認。 |

合格した条件は [実行用マイルストーン](docs/MILESTONES.md) の証拠に反映し、依存と段階の出口が揃った次の作業を選ぶ。不合格は再現した差分を修正候補に戻す。未確認は必要な観測、入手条件、待ち先を記し、現行の権限で実行できる独立作業を進める。未計測値は `unknown` とし、完走した測定の出力だけを実測ゼロとして扱う。

計画整備の受入では、相互リンク、MS の ID と各必須行、メタデータの共通 formatter `check` と正本の blob を照合する。計画配送はコミットと TAS の着地結果、停止原因の解消は制御平面の観測、製品の受入は上表の証拠でそれぞれ判定する。
