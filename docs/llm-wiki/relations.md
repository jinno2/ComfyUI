# Repository relations
Repository: comfyui

## business_operation_notes
- Status: confirmed
- Relationship: parent/child and escalation — this fork belongs under `business_operation_notes`, which owns cross-repository context and is the direct escalation parent. The registry’s `spec.parent` is authoritative; jinno approved the current arrangement in the 2026-09-26 parent review.
- Responsibility: `business_operation_notes` owns cross-repository ownership and hierarchy decisions. ComfyUI owns the local node-graph AI content engine and its fork-specific changes, including ongoing autonomous development without automatic upstream updates.
- Canonical sources: `contracts:registry/organization/repositories/comfyui.yaml` (`spec.parent`); `contracts:registry/principles/escalation-chain.yaml`; `ComfyUI:docs/llm-wiki/index.md`; `ComfyUI:AUTOMATION.md`
- Change rule: resolve questions from this repository’s wiki and canonical sources first, then escalate unresolved ownership questions to the parent. If `spec.parent` changes, update this section and re-hash the registry file, citing the contracts commit.
- Evidence: `contracts:registry/organization/repositories/comfyui.yaml` sha256:13d83bcea7a49803dc1a3cdb1bce5fb0a30404c6ef1458bb834eb284ba2df618
- Evidence: `ComfyUI:docs/llm-wiki/index.md` sha256:9d0167be9fc74020d51022448e0adbbc34ec6507f035c1e86f8e3f0c2d7e5ad1
- Follow-up: [ ] `business_operation_notes`: when the parent repository’s authoritative file is available locally, hash its actual bytes and record the peer file path and SHA-256 here. Complete when direct, hashed peer evidence is recorded.
- Follow-up: [ ] business_operation_notes: its relations memo omits ComfyUI although the registry names it as the parent; add ComfyUI to the child list and complete when the entry has current evidence.

## Comfy-Org/ComfyUI
- Status: confirmed
- Relationship: source/copy — this repository is a fork of upstream Comfy-Org/ComfyUI. Upstream is pinned (`upstreamPolicy: pinned-planned-upgrades`, `pinnedAt: 43f4f0b1c715bfee306a10f335e0c48567880e72`, per the contracts registry). Merge upstream only on the owner’s explicit instruction.
- Responsibility: upstream owns the source project. This fork owns its fork-specific changes and infrastructure, including Makefile standardization, cross-platform support, Woodpecker gates, and upstream workflow guards.
- Canonical sources: `ComfyUI:.git/config` (upstream remote); `contracts:registry/organization/repositories/comfyui.yaml` (`annotations.upstream`, `upstreamPolicy`, and `pinnedAt`); `ComfyUI:AUTOMATION.md`
- Change rule: if the upstream remote URL or registry pin changes, update this section and re-hash `.git/config` and the registry file. Import upstream only on the owner’s explicit instruction; when synchronizing, re-check the merge base and fork-specific commit count. Do not push upstream.
- Evidence: `ComfyUI:.git/config` sha256:076d5741a211211dae5b1d84af58e6607c1561ff4be5f9456a0d4c37f90cdf8a
- Evidence: ComfyUI:README.md sha256:224e65e44969e84401213f00765c69709b762a81566ef6123a26f495892d4797
- Evidence: `contracts:registry/organization/repositories/comfyui.yaml` sha256:13d83bcea7a49803dc1a3cdb1bce5fb0a30404c6ef1458bb834eb284ba2df618
- Observation: At c6904572 (2026-10-22T20:18Z), `a402fd40^2..HEAD` = 48 and local `up/master..HEAD` = 543; `HEAD..up/master` = 0. Local `up/master` f6c162dd is dated 2026-06-23 and stale, so this does not establish current upstream lag.
- Observation: The 2026-09-26 fork investigation found the fork 515 commits ahead of upstream, mostly from upstream merges, with about 20 fork-specific commits. Re-measure after fetching upstream with `git log upstream/master..`.
- Observation: No provider/consumer relationship with another repository is verified in the inspected imports, CLI calls, dependency declarations, generated artifacts, CI/configuration, or work rules. The 2026-09-26 parent review also confirmed that no such relationship had been verified.

## tas-repository-standard
- Status: confirmed
- Relationship: provider/consumer — tas-repository-standard supplies the pinned shared repository-maintenance skill and commit-guard bundle; ComfyUI consumes the bundle for its registered-repository entrypoints and commit-time rules.
- Responsibility: tas-repository-standard owns shared placement, rule format, and runner behavior. ComfyUI owns its repository-specific goal, milestones, worker guidance, rule configuration, and active worktree hook integration.
- Canonical sources: `tas-repository-standard@1aa386135fb9fc0de84f4c3dc0be733f26af8e83:skills/repository-standard-maintenance/SKILL.md`; `ComfyUI:AGENTS.md`; `ComfyUI:COMMIT_GUARD.json`; `ComfyUI:tools/commit_guard.py`
- Change rule: when the pinned bundle or shared standard revision changes, rerun the bounded rollout against the pinned assets, preserve ComfyUI-specific rules, and validate the canonical goal pointer and wiring before publishing.
- Evidence: `ComfyUI:AGENTS.md` sha256:71fa2062e2cab57af250ac38156f7bd4161f5d55672a9c2ce3cb06b49ed0948b
- Evidence: `tas-repository-standard:skills/repository-standard-maintenance/SKILL.md` sha256:a74791d3546e22fe64d318a1799b581a39f9695da17199f9d269da772bd43b7e
- Observation: At ComfyUI commit `6d2c744ab0272a565e2b6530643f15399bcad0c7`, `docs/GOAL.md`, `docs/MILESTONES.md`, and `docs/DOT.md` were tracked; `tools/commit_guard.py` and `COMMIT_GUARD.json` were absent. The active target branch used the repository's configured origin; upstream remains read-only.

## tas_autopilot
- Status: confirmed
- Relationship: operator/operated — tas_autopilot's control plane dispatches this repo's autonomous runs and gates PR auto-merge through registered required-outcome check identities (post_dispatch.py).
- Responsibility: tas_autopilot owns the `_REQUIRED_CHECK_*` registration tables and the auto-merge gate. ComfyUI owns its CI (Woodpecker context `ci/woodpecker/pr/woodpecker`, posted by tas-bot) and repo-local planning metadata.
- Canonical sources: `tas_autopilot:tas_autopilot/control_plane/post_dispatch.py`; `ComfyUI:AUTOMATION.md`
- Change rule: when the auto-merge gate reports `required outcome check identity is not registered for this repository`, inspect tas_autopilot's registration tables against this repo's origin slug (`jinno2/ComfyUI`) and actual CI context before changing anything in this repo; cite AUTOMATION.md for the TAS/Woodpecker division of labor.
- Evidence: `tas_autopilot:tas_autopilot/control_plane/post_dispatch.py` sha256:e5c66eec834b1cf6c12e0a9d11df0d9fa0e5f959f1d6d3d1c8bdaced0c23c5af
- Evidence: `ComfyUI:docs/plan/evidence/20261123-pr63-outcome-check-registration.md` sha256:24f60f2c284d0a6d6e2a8e4ab51888899fa31392c908d0446d721c01c2c12f5d
- Observation: PR #63 (head f713921686f8971711f667643a248d7bdd9cb8d1) CI is green (`ci/woodpecker/pr/woodpecker` SUCCESS, creator tas-bot), but auto-merge failed because `jinno2/ComfyUI` is absent from `_REQUIRED_CHECK_CONTEXTS`/`_REQUIRED_CHECK_RUNS` and the PR modifies `.woodpecker.yml` base->head (2026-11-23 investigation).
- Follow-up: [ ] `tas_autopilot`: register `jinno2/ComfyUI` -> `ci/woodpecker/pr/woodpecker` (producer `tas-bot`) in `_REQUIRED_CHECK_CONTEXTS` and `_REQUIRED_CHECK_CONTEXT_PRODUCERS`. Complete when a tas_autopilot commit registers the slug and a ComfyUI PR head with green Woodpecker no longer produces `auto_merge_blocked: required outcome check identity is not registered`.
- Evidence: tas_autopilot:tests/unit/control_plane/test_post_dispatch.py sha256:11f929b4ee9dd9a29c92ee279842f851223094df48d27ff4e390200cae9e84fe
- Observation: At tas_autopilot 3dfc7d0f (observed 2026-10-26), the pr create path pins --repo <origin slug> (:982) but the collision-recovery adoption query gh_list_open_pr (:229) does not; from this checkout gh 2.46.0 resolves the default repo to Comfy-Org/ComfyUI, so adoption misses open PRs on jinno2/ComfyUI and false auto_merge_blocked escalations recur (PR #46 case). post_dispatch.py at 3dfc7d0f hashed sha256:2fa168013ddd7a4fe7b8a3581d81d52c6d730a8f28410d2a5ae2a1215f15a7a4.
- Observation: At tas_autopilot a7b32ab on branch tas/auto-care/20261026 (observed 2026-10-26T15:23Z), gh_list_open_pr/_adopt_existing_pr accept repo_slug and the gh_create_pr collision path passes the origin slug; the Evidence hashes above are of the file contents at that commit, verified by running test_post_dispatch.py from an archive of it (148 passed, tas_autopilot venv pytest), including the fork-parent regressions test_fork_parent_adoption_query_pins_origin_repo and test_adoption_query_without_slug_omits_repo_flag. Not merged to main as of observation.
- Follow-up: [x] tas_autopilot: pass the origin repo_slug into _adopt_existing_pr/gh_list_open_pr and add ["--repo", slug] to the pr list args, with a fork-parent regression test (upstream remote present); complete when the adoption query is repo-pinned and the regression test exists in tas_autopilot. — verified 2026-10-26 at a7b32ab, tests 148 passed.
- Follow-up: [ ] tas_autopilot: land a7b32ab (repo-pinned adoption query + fork-parent regression tests) to main via tas_autopilot's own PR path; complete when tas_autopilot main contains the repo-pinned gh_list_open_pr and the Evidence hash above matches main.
