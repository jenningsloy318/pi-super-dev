# Task List — Next-Generation Agentic SDLC Remediation & Architecture Evolution (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `08-task-list.md`
- **Date:** `2026-12-09`
- **Authoritative Sources:** `06-specification.md` (interfaces & schemas) and `07-implementation-plan.md` (5-Wave / 7-Phase rollout DAG).
- **Conventions:**
  - Checkbox format (`- [ ] **TASK-W.N**`) mapped 1:1 to declared phase names in `07-implementation-plan.md`.
  - Tasks running in parallel within the same wave/phase declare **pairwise disjoint `ownsFiles`** (`ownsFiles(A) ∩ ownsFiles(B) = ∅`).
  - Every proposed file or directory not yet in `HEAD` (`v0.2.9`, `b9fdb93`) carries an explicit **`[NEW]`** marker (Spec 33 compliance).
  - Every `SCENARIO-001`..`SCENARIO-041` (`BDD-34-001`..`BDD-34-041`), `REQ-34-001`..`REQ-34-046` (`AC-01`..`AC-46`), `ARCH-GAP-1`..`ARCH-GAP-12`, and `D-01`..`D-44` defect is covered.

---

## Phase 1 — `Wave 0`: P0 Stop-Bleeding & Hermetic Baseline Restoration (`P1`)

- [ ] **`TASK-0.1`: Session-Scoped Input Listener & RuntimeInstruction Text Unwrapping**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/extension.ts", "tests/input-handler.test.ts", "tests/workflow-user-steer.test.ts"]`
  - **Traceability:** `REQ-34-001` (`AC-01`) · `SCENARIO-001` (`BDD-34-001`) · Defects `D-01` (`LOG-BUG-01` / `BUG-RT-01` Part 1), `D-13` (`BUG-RT-06`)
  - **TDD RED Target:** Author failing tests proving child `createAgentSession` `prompt()` calls are hijacked when sharing `pi.events` and `RuntimeInstruction` objects log as `"[object Object]"` in `events.jsonl`.
  - **TDD GREEN Implementation:** Capture `rootSessionId` in `src/extension.ts:508-529`, ignore `"input"` events from non-matching session IDs or non-interactive extension calls, and unwrap `typeof note === "string" ? note : note.text` before `recordInstruction`.
  - **Verification Command:** `npx vitest run tests/input-handler.test.ts tests/workflow-user-steer.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.2`: Discriminated `StageOutcome<T>`, Strict `writerTask` Failure Propagation & Reviewer-Only Retry**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/types.ts", "src/nodes.ts", "src/render/render.ts", "tests/wave0-stop-bleeding.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-002`, `REQ-34-032` (`AC-02`, `AC-32`) · `SCENARIO-002` (`BDD-34-002`) · Defect `D-04a` (`BUG-02` / `BUG-RT-04` / `LOG-BUG-02`)
  - **TDD RED Target:** In `tests/wave0-stop-bleeding.test.ts` `[NEW]`, assert `writerTask` returns `status: "failed"` on HTTP `401`, missing `control`, or `renderAndWrite === null` (never `{}` with `status: "ok"`), fast-fails `401` on Round 1, and never pairs stale Round-1 `.md` on disk with Round-2 failed controls.
  - **TDD GREEN Implementation:** Define `StageOutcome<T>`, `NodeKind`, and `ReplanAbort` in `src/types.ts`; fail closed in `src/nodes.ts:712-731` and `src/render/render.ts:150-179`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/wave0-stop-bleeding.test.ts tests/nodes.test.ts tests/render.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.3`: Schema-Aware Empty-Array Completeness (`missingControlKeys`), Last-Fence Extraction & Soft-Deadline Capture Survival**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/control.ts", "src/session-agent.ts", "src/replan/lead.ts", "tests/control.test.ts", "tests/session-agent-soft-deadline.test.ts"]`
  - **Traceability:** `REQ-34-003` (`AC-03`) · `SCENARIO-003` (`BDD-34-003`) · Defects `D-03` (`BUG-RT-01b`), `D-26` (`BUG-RT-18`)
  - **TDD RED Target:** Assert `openQuestions: []`, `findings: []`, `failures: []`, and `deviationsDocumented: []` trigger `0` corrective re-prompts; trailing JSON fence wins over prose example fence; and soft-deadline `capture.called === true` leaves `result.error === undefined` so `lead.ts:117` keeps the decision.
  - **TDD GREEN Implementation:** Add `CANONICAL_EMPTY_ARRAY_OK_KEYS` + TypeBox `Array` inspection in `src/control.ts:116-129`, reverse fence iteration in `src/control.ts:24-27`, tag internal `session.prompt` calls non-interactively in `src/session-agent.ts:597,634,665`, and clear `error` when `capture.called === true` at `src/session-agent.ts:672-673`.
  - **Verification Command:** `npx vitest run tests/control.test.ts tests/session-agent-soft-deadline.test.ts tests/session-agent.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.4`: `ReplanAbort` Mid-Loop Classification, `TRANSIENT_RE` Stream Resilience & Infrastructure Ledger Separation**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `["TASK-0.2"]`
  - **ownsFiles:** `["src/workflow.ts", "src/stages/artifact-convergence.ts", "src/stages/spec-convergence.ts", "tests/agent-transient-retry.test.ts", "tests/artifact-convergence.test.ts"]`
  - **Traceability:** `REQ-34-004` (`AC-04`) · `SCENARIO-004` (`BDD-34-004`) · Defects `D-02` (`BUG-01` / `BUG-RT-01` Part 2), `D-05` (`LOG-BUG-03`), `D-06` (`LOG-BUG-04`)
  - **TDD RED Target:** Assert mid-loop `"REPLAN — ..."` throws produce `status: "replan"` (never `"failed"`), `OpenAI Responses stream ended before a terminal response event` retries under `TRANSIENT_RE`, and transport errors write `0` findings to `.convergence-ledger.json`.
  - **TDD GREEN Implementation:** Throw `ReplanAbort` in `artifact-convergence.ts:384,619` and `spec-convergence.ts:172,362`, check `err instanceof ReplanAbort` in `src/workflow.ts:645`, expand `TRANSIENT_RE` (`src/workflow.ts:223-226`), and skip ledger insertion for transport/agent failures.
  - **Verification Command:** `npx vitest run tests/agent-transient-retry.test.ts tests/artifact-convergence.test.ts tests/spec-convergence.test.ts tests/workflow.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.5`: Unconditional Bookkeeping Git Excludes, Pure `.env` Map Isolation & Hermetic Baseline Test Fix**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/setup.ts", "src/helpers.ts", "src/tracking.ts", "tests/verification-fix-commit.test.ts", "tests/setup-env-exclude.test.ts", "tests/merge-verify.test.ts"]`
  - **Traceability:** `REQ-34-005`, `REQ-34-034` (`AC-05`, `AC-34`) · `SCENARIO-005` (`BDD-34-005`) · Defects `D-07` (`BUG-RT-07`), `D-08` (`BUG-RT-08`), `D-09` (`BUG-RT-09`), `D-20` (`BUG-15`)
  - **TDD RED Target:** Reproduce `ENOENT` in `tests/verification-fix-commit.test.ts:89-109` under `GIT_CONFIG_GLOBAL=/dev/null`, `.run-lock` staging when `copiedRelPaths` is empty, `.user-notes.json` failing `mergeVerifyTask`, `process.env` mutation in `loadDotEnv`, and `.env` deletion in `rollbackWorktreeTo`.
  - **TDD GREEN Implementation:** Configure repo-local git user/email in `repoWithWorktree`; expand `CANONICAL_BOOKKEEPING_PATTERNS` in `src/helpers.ts:523-531`; run `ensureWorktreeGitExcludes` unconditionally in `src/setup.ts:99-116,550`; replace `loadDotEnv` with pure `parseDotEnvToMap`; and protect `.env*` in `src/tracking.ts:200-222`.
  - **Verification Command:** `GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_SYSTEM=/dev/null npx vitest run tests/verification-fix-commit.test.ts tests/setup-env-exclude.test.ts tests/merge-verify.test.ts tests/tracking-rollback.test.ts && npx tsc --noEmit`

---

## Phase 2 — `Wave 1`: `RunContext`, Unified `ConvergenceEngine` & `GitCheckpointLedger` (`P1`, `P7`)

- [ ] **`TASK-1.1`: Per-Run `RunContext` Encapsulation, Signal-Linked Index-Ordered `parallel()` & Ledger/Template Hygiene**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Unified ConvergenceEngine & GitCheckpointLedger (P1, P7)`
  - **Depends on:** `["TASK-0.1", "TASK-0.2", "TASK-0.4", "TASK-0.5"]`
  - **ownsFiles:** `["src/context/run-context.ts" [NEW], "src/stages/judge.ts", "src/runlog.ts", "src/pipeline.ts", "src/render/template-engine.ts", "src/nodes.ts", "src/workflow.ts", "tests/run-context-isolation.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-006`, `REQ-34-034` (`AC-06`, `AC-34`) · `SCENARIO-006` (`BDD-34-006`) · Defects `D-16` (`BUG-11`), `D-24` (`BUG-RT-15`), `D-27a` (`BUG-RT-19` Parts 1, 2, 4)
  - **TDD RED Target:** Prove sequential runs exhaust `judge.ts` `runCalls`, `parallel()` leaves sparse `undefined` holes on abort and scrambles `ctx.parallel` order, `pipeline.ts` leaks `activeTracker`, and relative `specDir` fails in `runlog.ts`.
  - **TDD GREEN Implementation:** Create `src/context/run-context.ts` `[NEW]` encapsulating `runId`, `judgeBudget`, `seqCounters`, `activeTracker`, `heldLockPaths`, and linked `AbortController`; pre-allocate index-ordered `results` in `src/nodes.ts` & `src/workflow.ts`; fix `mkdirSync(resolve(specDir))`, `seqCounters` reset, and quoted logical operators in `src/render/template-engine.ts`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/run-context-isolation.test.ts tests/judge.test.ts tests/runlog.test.ts && npx tsc --noEmit`

- [ ] **`TASK-1.2`: `source-read-only` Pre-Dirty Rollback, `realpathSync` Symlink Guard & `pi-spawn.ts` Safety/Schema Parity**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Unified ConvergenceEngine & GitCheckpointLedger (P1, P7)`
  - **Depends on:** `["TASK-1.1", "TASK-0.3"]`
  - **ownsFiles:** `["src/safety.ts", "src/safety-extension-entry.ts" [NEW], "src/pi-spawn.ts", "tests/source-readonly-boundary.test.ts", "tests/safety.test.ts", "tests/pi-spawn.test.ts"]`
  - **Traceability:** `REQ-34-006`, `REQ-34-033` (`AC-06`, `AC-33`) · `SCENARIO-006` (`BDD-34-006`) · Defects `D-11` (`BUG-RT-03`), `D-22` (`BUG-RT-12`), `D-41a` (`BUG-RT-11` Parts 1 & 2)
  - **TDD RED Target:** Assert `source-read-only` restores mutated pre-existing files byte-for-byte and detects `HEAD`/`.env` drift; `safety.ts` blocks symlink escapes, `rm -fr`, `git -C ... reset --hard`, and `+main` while allowing `mergeWriter` in `<mainCheckout>`; and `pi-spawn.ts` enforces safety hooks + TypeBox schemas.
  - **TDD GREEN Implementation:** Snapshot pre-dirty bytes + `headOid` + `.env*` digests; resolve paths with `realpathSync` in `src/safety.ts`; add `src/safety-extension-entry.ts` `[NEW]` loaded via `-e` in `src/pi-spawn.ts` with `deliveryDisciplineFor`, TypeBox `validateData`, and 80% soft-deadline wrap-up.
  - **Verification Command:** `npx vitest run tests/source-readonly-boundary.test.ts tests/safety.test.ts tests/pi-spawn.test.ts && npx tsc --noEmit`

- [ ] **`TASK-1.3`: Unified 5-Pattern `ConvergenceEngine` & 2-Strike `Attack the Premise` + Model Escalation**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Unified ConvergenceEngine & GitCheckpointLedger (P1, P7)`
  - **Depends on:** `["TASK-1.1"]`
  - **ownsFiles:** `["src/convergence/engine.ts" [NEW], "src/stages/artifact-convergence.ts", "src/stages/spec-convergence.ts", "tests/convergence-engine.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-028` (`AC-28`) · `SCENARIO-027` (`BDD-34-027`) · Defects `D-18` (`BUG-13`), `D-19` (`BUG-14`), `GAP-8`
  - **TDD RED Target:** Feed noisy UUID/timestamp failure traces exhibiting period-2 `A <-> B` ping-pong, zero-diff monologues, and 2-strike repeats across `spec` and `research` into `tests/convergence-engine.test.ts` `[NEW]`.
  - **TDD GREEN Implementation:** Implement `src/convergence/engine.ts` `[NEW]` (pre-truncation noise stripping, all 5 `StuckPattern` detectors, 2-strike `PremiseCheck` + `runJudge` / HITL, and fresh-subagent model-tier escalation) and migrate `artifactConvergenceNode` (including `research`) and `specConvergenceNode` onto it.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/convergence-engine.test.ts tests/artifact-convergence.test.ts tests/spec-convergence.test.ts tests/signature-noise.test.ts && npx tsc --noEmit`

- [ ] **`TASK-1.4`: `GitCheckpointLedger` Atomic Replan Rollback, Deterministic Phase Commits & `INV-L1..L6` Owner Routing**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Unified ConvergenceEngine & GitCheckpointLedger (P1, P7)`
  - **Depends on:** `["TASK-1.1"]`
  - **ownsFiles:** `["src/replan/git-checkpoint-ledger.ts" [NEW], "src/replan/replan.ts", "src/replan/owners.ts", "src/team/messages.ts", "src/stages/implementation.ts", "tests/git-checkpoint-ledger.test.ts" [NEW], "tests/replan-restart.test.ts", "tests/replan-owners.test.ts"]`
  - **Traceability:** `REQ-34-029` (`AC-29`) · `SCENARIO-028` (`BDD-34-028`) · Defects `D-10` (`BUG-RT-02`), `D-12` (`BUG-05` / `BUG-RT-05`), `D-15` (`BUG-10`), `D-17` (`LOG-BUG-07`), `D-21` (`BUG-16`), `D-23` (`BUG-RT-14`)
  - **TDD RED Target:** Assert upward replan from a dirty Stage 9 Phase 2 worktree containing **committed** Phase 1 changes, **staged** index edits, **unstaged tracked** edits, and **untracked** binary/text files (with executable file modes) archives and `fsyncSync`-verifies all 4 working-copy states (`replan-archive/replan-1.committed.patch` `[NEW]`, `replan-archive/replan-1.staged.patch` `[NEW]`, `replan-archive/replan-1.unstaged.patch` `[NEW]`, and `replan-archive/replan-1.untracked.tar.zst` `[NEW]`, plus combined `replan-archive/replan-1.patch` `[NEW]`, excluding `CANONICAL_BOOKKEEPING_PATTERNS`, preserved `.env*`, and `<specDir>/`, and snapshotting non-empty blobs into CAS via `putCasBlob`) BEFORE resetting `HEAD` to `preStage9HeadOid`, proves byte-and-mode recovery of committed, staged, unstaged, and untracked changes from the archive, exits Stage 9 before spawning `pipeline.implementation.summary`, uses deterministic `commitWorktreeChanges`, logs `RunContext.runId` + UTC `Date.parse` timestamps (`INV-L4`/`INV-L5`), and routes explicit `"classify"`/`"assessment"`/`"human"` accurately.
  - **TDD GREEN Implementation:** Implement `ReplanWorktreeArchiveEntry`, `GitCheckpointLedgerFile`, `recordStageCheckpoint`, and 4-state `rewindWorktreeToStageCheckpoint` in `src/replan/git-checkpoint-ledger.ts` `[NEW]`; update `src/replan/replan.ts`, `src/replan/owners.ts`, `src/team/messages.ts`, and early-return + deterministic phase commit in `src/stages/implementation.ts:1415-1421,2471-2474`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/git-checkpoint-ledger.test.ts tests/replan-restart.test.ts tests/replan-owners.test.ts tests/runlog-invariants.test.ts && npx tsc --noEmit`

---

## Phase 3A — `Wave 2A`: 6-Stage SOTA Topology (`S1..S6`), `SpecSpine`, 4-Layer KV-Cache & 3-Tier Playbook Router (`P2`, `P3`)

- [ ] **`TASK-2.1`: 3-Tier `PlaybookRouter` (`fast-fix` | `lite-feature` | `full-sdlc`) & Reuse-First `summarizeSlug`**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, 4-Layer KV-Cache & 3-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-1.1"]`
  - **ownsFiles:** `["src/router/playbook-router.ts" [NEW], "src/stages/setup.ts", "src/stages/writers.ts", "tests/playbook-router.test.ts" [NEW], "tests/classify-stage.test.ts"]`
  - **Traceability:** `REQ-34-007`, `REQ-34-008`, `REQ-34-031` (`AC-07`, `AC-08`, `AC-31`) · `SCENARIO-007`, `SCENARIO-008` (`BDD-34-007`, `BDD-34-008`) · Defects `D-32` (`BUG-RT-16`), `GAP-1`
  - **TDD RED Target:** Assert `setupStage` skips `summarizeSlug` on track reuse and threads `RunContext` model/budget on miss; `fast-fix` completes pre-verify planning in `<= 5` LLM calls; `lite-feature` and `full-sdlc` activate their distinct stage sets.
  - **TDD GREEN Implementation:** Implement `ClassificationDataSchema`, `BugfixContractData`, `LiteSpecData`, and tier predicates in `src/router/playbook-router.ts` `[NEW]`; reorder `src/stages/setup.ts:24-29`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/playbook-router.test.ts tests/classify-stage.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.2`: Dynamic Mid-Run `escalateTier` Promotion & Committed-Spec Fast-Forward**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, 4-Layer KV-Cache & 3-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-2.1"]`
  - **ownsFiles:** `["src/stages/index.ts", "src/setup.ts", "tests/tier-escalation-and-fastforward.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-009`, `REQ-34-010` (`AC-09`, `AC-10`) · `SCENARIO-009`, `SCENARIO-010` (`BDD-34-009`, `BDD-34-010`) · Defects `D-17`, `D-30` (`LOG-BUG-08`)
  - **TDD RED Target:** Assert `escalateTier` promotes `fast-fix -> lite-feature` (`uiScope: "ui+arch"`) preserving `.knowledge.json` grounding, and referencing a valid committed `docs/specifications/NN-<slug>/` jumps straight to Stage 9 without overwriting `01-requirements.md`..`08-task-list.md`.
  - **TDD GREEN Implementation:** Wire tier-aware graph execution, `applyTierEscalation`, and `fastForwardToImplementation` hydration in `src/stages/index.ts` and `src/setup.ts:504-515`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/tier-escalation-and-fastforward.test.ts tests/setup.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.5`: 6-Stage SOTA Macro-Topology (`S1..S6`), Frozen `RepoContextPack`, `SpecSpine` (Discriminated `SpinePatchOperationSchema` + `analyzeSpecSpine`) & 4-Layer KV-Cache Layout**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, 4-Layer KV-Cache & 3-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-1.1", "TASK-2.1"]`
  - **ownsFiles:** `["src/grounding/context-pack.ts" [NEW], "src/specs/spec-spine.ts" [NEW], "src/prompts/cache-layout.ts" [NEW], "tests/spec-spine-and-cache-layout.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-038`, `REQ-34-032` (`AC-38`, `AC-32`) · `SCENARIO-033` (`BDD-34-033`) · Gap `ARCH-GAP-8`
  - **TDD RED Target:** Write `tests/spec-spine-and-cache-layout.test.ts` `[NEW]` asserting `MacroStageId` routes Tier 0 (`1` stage `["S1"]`), Tier 1 (`4` active stages + `0`-tok `S6`), Tier 2 (`5` stages with fused `S2+S3`), and Tier 3 (`6` stages `S1..S6`); `analyzeSpecSpine` (`0` tokens) catches broken `REQ/AC <-> SCENARIO <-> WaveTaskSlice` bijections, `createNew ∩ reuseAsIs` collisions, missing `secondViewPersistenceReadBack`, and missing DFT contracts *before* `SpecGateReview`; `SpinePatchOperationSchema` (`"typebox"` discriminated `Type.Union` of per-`(section, op)` `Type.Object(..., { additionalProperties: false })` variants with zero optional payload fields + compile-time `AssertFullSpinePatchCoverage`) and `SpinePatchSchema` (`operations` `minItems: 1`, `additionalProperties: false`) accept valid per-section `upsert` (`items` `minItems: 1`), `remove` (`removeIds` `minItems: 1`), `testabilityContract` `replace | merge-seams` (`minProperties: 1`), and `featureDag` `replace` deltas via `Value.Check` while deterministically rejecting missing payloads (`{ section: "requirements", op: "remove" }`, `{ section: "requirements", op: "upsert" }`), empty arrays (`items: []`, `removeIds: []`, `operations: []`), ambiguous `{ items, removeIds }` payloads, and empty `merge-seams` `value: {}`; `applySpinePatch` rejects schema-invalid patches, duplicate or conflicting `(section, id)` entries in a single batch (`ConflictingSpinePatchError`), and absent `removeIds` (`UnknownTargetIdError`) while applying valid patches across all 9 mutable `SpecSpine` sections without dropping sibling entries and re-running `analyzeSpecSpine()` post-patch; and `PrefixCachePromptLayout` preserves byte-identical sorted `CANONICAL_SORTED_TOOL_NAMES` (`"Mask, Don't Remove"`) and strips volatile timestamps across Layers 0–2.
  - **TDD GREEN Implementation:** Implement `RepoContextPack`, `TestabilityAudit`, and `RiskTriggerId` in `src/grounding/context-pack.ts` `[NEW]` (importing `"typebox"`); `MacroStageId`, `SpecRequirementItemSchema`, `SpecScenarioItemSchema`, `SpecDesignModuleItemSchema`, `SpecSpine`, `SpinePatchOperationSchema`, `AssertFullSpinePatchCoverage`, `SpinePatchSchema`, `ConflictingSpinePatchError`, `UnknownTargetIdError`, `applySpinePatch`, and `analyzeSpecSpine` in `src/specs/spec-spine.ts` `[NEW]`; and 4-Layer `PrefixCachePromptLayout` in `src/prompts/cache-layout.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/spec-spine-and-cache-layout.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.7`: Multi-Iteration Continuity Engine — Git-Blob-SHA `repo-map.sqlite`, `syncCommit` `invariants.json` Decision Tombstones & `features/*.md` Upkeep**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, 4-Layer KV-Cache & 3-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-1.1", "TASK-2.5"]`
  - **ownsFiles:** `["src/continuity/repo-map-cache.ts" [NEW], "src/continuity/invariants-ledger.ts" [NEW], "src/continuity/feature-map-upkeep.ts" [NEW], "tests/multi-iteration-continuity.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-046`, `REQ-34-034` (`AC-46`, `AC-34`) · `SCENARIO-041` (`BDD-34-041`) · Gap `ARCH-GAP-12`
  - **TDD RED Target:** Write `tests/multi-iteration-continuity.test.ts` `[NEW]` asserting `loadOrUpdateRepoMapCache` keys AST/symbol/import entries by `(relPath, gitBlobSha)` in `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` `[NEW]` (`node:sqlite` `DatabaseSync` WAL), reusing cached entries without re-parsing unchanged files (`<200ms` warm Iteration `N+1` rebuild); `detectTouchedTombstoneInvariants` flags any `DecisionTombstoneInvariant` (`{ id, originSpec, syncCommit, guardedPaths, rule, doNotRevert, enforcer }` in `.super-dev/invariants.json` `[NEW]`) whose `guardedPaths` changed since `syncCommit` while `advanceInvariantSyncCommits` advances `syncCommit` only for green-verified invariants; and `auditFeatureMapDrift` detects unmapped changed entrypoints and drifted `.pi/skills/verify-<app>/features/*.md` `[NEW]` regression journeys across Iteration `1..N`.
  - **TDD GREEN Implementation:** Implement `GitBlobKeyedSymbolEntry` and `loadOrUpdateRepoMapCache` in `src/continuity/repo-map-cache.ts` `[NEW]`; `DecisionTombstoneInvariant`, `detectTouchedTombstoneInvariants`, and `advanceInvariantSyncCommits` in `src/continuity/invariants-ledger.ts` `[NEW]`; and `FeatureJourneyEntry` and `auditFeatureMapDrift` in `src/continuity/feature-map-upkeep.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/multi-iteration-continuity.test.ts && npx tsc --noEmit`

---

## Phase 3B — `Wave 2B`: Grounding-First Graph, Dual-Tree `DeltaSpec` & Early Multi-Feature `FeatureDAG` + `MergeRefinery` (`P2`, `P3`)

- [ ] **`TASK-2.3`: Grounding-First Repo Map, `.knowledge.json` `"assessment"` & `design.docPath` / `debug.rootCause` Wiring**
  - **Phase:** `Phase 3B — Wave 2B: Grounding-First Graph, Dual-Tree DeltaSpec & Early Multi-Feature FeatureDAG + MergeRefinery (P2, P3)`
  - **Depends on:** `["TASK-2.1"]`
  - **ownsFiles:** `["src/grounding/repo-grounder.ts" [NEW], "src/render/knowledge.ts", "src/prompts.ts", "src/doc-validators.ts", "tests/grounding-and-knowledge.test.ts" [NEW], "tests/spec-grounding.test.ts"]`
  - **Traceability:** `REQ-34-011`, `REQ-34-012` (`AC-11`, `AC-12`) · `SCENARIO-011`, `SCENARIO-012` (`BDD-34-011`, `BDD-34-012`) · Defects `D-28` (`BUG-03`), `D-29` (`BUG-04` / `BUG-RT-10`), `D-33` (`BUG-22`), `GAP-3`, `GAP-4`, `GAP-6`
  - **TDD RED Target:** Assert `ground` + `debug` run before `research`/`design`/`spec`; `AGENT_KNOWLEDGE_NEEDS` reads `"assessment"` and `design.modules`; `buildPrototypePrompt`/`buildSpecPrompt` emit `design.docPath` (never `"N/A"`); `buildImplementPrompt` includes `assessment.docPath` & `debug.rootCause`; and `specGroundingErrors` blocks duplicate `createNew` vs `reuseAsIs` symbols.
  - **TDD GREEN Implementation:** Implement `src/grounding/repo-grounder.ts` `[NEW]`, fix `src/render/knowledge.ts:64-78` and `src/prompts.ts:226,230-231,452-473`, and expand `specGroundingErrors` in `src/doc-validators.ts:354-378`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/grounding-and-knowledge.test.ts tests/spec-grounding.test.ts tests/prompts.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.4`: Dual-Tree `DeltaSpec` (`ADDED / MODIFIED / REMOVED`) Archiver & Interactive Q&A / `RulingsLedger`**
  - **Phase:** `Phase 3B — Wave 2B: Grounding-First Graph, Dual-Tree DeltaSpec & Early Multi-Feature FeatureDAG + MergeRefinery (P2, P3)`
  - **Depends on:** `["TASK-1.3"]`
  - **ownsFiles:** `["src/specs/delta-spec.ts" [NEW], "src/render/schemas.ts", "tests/delta-spec-archive.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-013`, `REQ-34-014` (`AC-13`, `AC-14`) · `SCENARIO-013`, `SCENARIO-014` (`BDD-34-013`, `BDD-34-014`) · Gaps `GAP-2`, `GAP-7`, `RUL-34-01`
  - **TDD RED Target:** Assert `applyDeltaSpecsToLivingTree` merges `ADDED`, `MODIFIED`, and `REMOVED` blocks into `docs/specs/<domain>/spec.md` `[NEW]`, and `openQuestions` invokes UI Q&A interactively while emitting `rulingsLedger` in headless mode without looping 8 rounds.
  - **TDD GREEN Implementation:** Implement `src/specs/delta-spec.ts` `[NEW]`, add `DeltaSpecOperationSchema`, `RulingEntrySchema`, and enriched `DesignData` to `src/render/schemas.ts`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/delta-spec-archive.test.ts tests/render.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.6`: Early Multi-Feature `FeatureDAG` (`G1..G6`), `FoundationSpine F0` Hub Decoupling, `HostResourceGovernor` & Bors-Style `MergeRefinery`**
  - **Phase:** `Phase 3B — Wave 2B: Grounding-First Graph, Dual-Tree DeltaSpec & Early Multi-Feature FeatureDAG + MergeRefinery (P2, P3)`
  - **Depends on:** `["TASK-1.4", "TASK-2.5"]`
  - **ownsFiles:** `["src/dag/feature-dag.ts" [NEW], "src/dag/resource-governor.ts" [NEW], "src/dag/merge-refinery.ts" [NEW], "tests/feature-dag-and-refinery.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-039`, `REQ-34-034` (`AC-39`, `AC-34`) · `SCENARIO-034` (`BDD-34-034`) · Gap `ARCH-GAP-9`
  - **TDD RED Target:** Write `tests/feature-dag-and-refinery.test.ts` `[NEW]` asserting `validateFeatureDag` enforces all 6 invariants `G1..G6` (cycles, false `hub-registration`/`shared-contract` `dependsOn` serialization instead of lifting to `FoundationSpine F0`, anti-monolith width $W(\mathcal{G}) > 1$, disjoint concurrent `ownsFiles` under `docs/specifications/NN-<epic>/features/F<k>-<slug>/` `[NEW]`, capability coverage, and `throughputCheckpoint`); `HostResourceGovernor` throttles weighted agent/build/Compose/emulator leases; and `MergeRefinery` runs `git merge-tree --write-tree` + `canReuseProof` (`ProofEquivalenceWitness` Case B clean-rebase check verifying `computeFullPatchId` parity while rejecting any `BUILD_AND_RUNTIME_INVALIDATION_PATHS` or 3-hop caller change on `<proof.baseOid>..<epicHead>`) Batch-then-Bisect landing while isolating `faultScope: "lane-local"` premise replans so healthy sibling feature lanes still merge.
  - **TDD GREEN Implementation:** Implement `CouplingKind`, `FoundationSpine`, `FeatureNode`, `FeatureDAG`, and `validateFeatureDag` in `src/dag/feature-dag.ts` `[NEW]`; weighted lease semaphores + APFS `cp -Rc` bootstrap in `src/dag/resource-governor.ts` `[NEW]`; and Batch-then-Bisect `MergeRefinery` in `src/dag/merge-refinery.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/feature-dag-and-refinery.test.ts && npx tsc --noEmit`

---

## Phase 4 — `Wave 3`: Wave-0 Sharded TDD, `RedSnapshotLock`, Polyglot Gates & Prompt Cleanup (`P4`)

- [ ] **`TASK-3.1`: `TaskWavePlan` Single-Threaded `Wave 0` Lock, Disjoint `ownsFiles` Gate & Parallel Sub-Worktrees**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-1.4", "TASK-2.4"]`
  - **ownsFiles:** `["src/implementation/wave-scheduler.ts" [NEW], "src/implementation/phase-runner.ts" [NEW], "tests/wave-scheduler.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-015`, `REQ-34-034` (`AC-15`, `AC-34`) · `SCENARIO-015` (`BDD-34-015`) · Gap `GAP-5`
  - **TDD RED Target:** Assert overlapping `ownsFiles` in `Wave 1` fail pre-flight, while disjoint `Wave 1` slices execute concurrently in detached git sub-worktrees only after single-threaded `Wave 0` compiles green.
  - **TDD GREEN Implementation:** Build `src/implementation/wave-scheduler.ts` `[NEW]` and `src/implementation/phase-runner.ts` `[NEW]` decomposing `src/stages/implementation.ts`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/wave-scheduler.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.2`: Sharded `task-N-brief.md` Generator, `requireNotContains` Injection & Universal `<untrusted-context>` Fencing**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-2.3"]`
  - **ownsFiles:** `["src/implementation/brief-sharder.ts" [NEW], "src/fence.ts", "src/agents.ts", "src/workflow.ts", "tests/brief-sharder-and-fencing.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-016`, `REQ-34-033` (`AC-16`, `AC-33`) · `SCENARIO-016` (`BDD-34-016`) · Defects `D-41a` (`BUG-RT-11` Part 4), `ARCH-GAP-4`, `HACK-01`
  - **TDD RED Target:** Assert Phase 4 brief contains `<= 12 KiB` scoped context + `requireNotContains` (omitting Phases 1–3 chat history), and adversarial text in `.knowledge.json`, `.user-notes.json`, and `learned.md` is wrapped inside `<untrusted-context>` fences with ANSI/control bytes stripped.
  - **TDD GREEN Implementation:** Implement `src/implementation/brief-sharder.ts` `[NEW]` and `fenceUntrustedContext` in `src/fence.ts`, wiring into `src/workflow.ts:334-353` and `src/agents.ts:44-45`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/brief-sharder-and-fencing.test.ts tests/user-notes.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.3`: SHA-256 `RedSnapshotLock` & Comment/Title-Stripped `assertionPresenceGaps`**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-1.4"]`
  - **ownsFiles:** `["src/implementation/red-lock.ts" [NEW], "src/stages/implementation.ts", "tests/red-snapshot-lock.test.ts" [NEW], "tests/hollow-assertion-guard.test.ts"]`
  - **Traceability:** `REQ-34-017`, `REQ-34-032` (`AC-17`, `AC-32`) · `SCENARIO-017` (`BDD-34-017`) · Defects `D-38` (`BUG-20`), `HACK-04`
  - **TDD RED Target:** Assert `it("should validate input", () => {})` fails `assertionPresenceGaps`, and `implementer` editing or `.skip`-marking an accepted RED test triggers automatic byte revert + deterministic phase failure unless Judge/HITL approves `control.testDefects` via `rebaselinePhaseIntegrityLock`.
  - **TDD GREEN Implementation:** Create `src/implementation/red-lock.ts` `[NEW]`, remove bare `\bshould\b` + strip comments/test titles in `assertionPresenceGaps`, and shrink `src/stages/implementation.ts` to delegate to `src/implementation/*` `[NEW]`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/red-snapshot-lock.test.ts tests/hollow-assertion-guard.test.ts tests/implementation-red-loop.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.4`: Root-Go Package `runRedCheck`, Go Greenfield Struct/Method RED, String-Safe Comment Stripper & Lockfile Bootstrap**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-0.5"]`
  - **ownsFiles:** `["src/build-runner/gates.ts", "src/setup.ts", "tests/polyglot-gates-go-red.test.ts" [NEW], "tests/red-oracle.test.ts", "tests/symbol-gate.test.ts"]`
  - **Traceability:** `REQ-34-018` (`AC-18`) · `SCENARIO-018` (`BDD-34-018`) · Defects `D-31` (`LOG-BUG-09`), `D-34` (`LOG-BUG-05`), `D-35` (`LOG-BUG-06`), `D-36` (`BUG-12`), `D-37` (`BUG-19`), `HACK-03`
  - **TDD RED Target:** Reproduce root-Go multi-dir `runRedCheck` failure, `unknown field` / `has no field or method` / `package store_test` `broken` misclassification, `"src/**/*.ts"` mangling in `stripCommentsAndBlanks`, `import os` passing `SYMBOL_PATTERNS`, and `pnpm install --prefer-offline` dropping `stderr`.
  - **TDD GREEN Implementation:** Map root-Go targets via `goPackageArg` (`src/build-runner/gates.ts:1634-1636`); widen `isGoGreenfieldBuildFailure` (`:1079-1156`); implement lexer `stripCommentsPreservingStrings` (`:2248-2254`) and declaration-only `SYMBOL_PATTERNS` (`:2237-2243`); add `SHA-256(manifest + lockfile)` monorepo bootstrap + online fallback + `stderr` logging in `src/setup.ts:660-692`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/polyglot-gates-go-red.test.ts tests/red-oracle.test.ts tests/symbol-gate.test.ts tests/build-runner-deliverable-check.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.5`: Retire 3 Dead Agents, Split `prompts.ts` & Resolve All 11 Prompt-Schema Contradictions**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-3.1", "TASK-3.2", "TASK-3.3"]`
  - **ownsFiles:** `["src/prompts.ts", "src/prompts/index.ts" [NEW], "src/prompts/kernel.ts" [NEW], "src/prompts/upstream.ts" [NEW], "src/prompts/implementation.ts" [NEW], "src/prompts/verification.ts" [NEW], "src/prompts/shipping.ts" [NEW], "src/team/raci.ts", "agents/red-test-reviewer.md" [NEW], "agents/orchestrator.md", "agents/spec-writer.md", "agents/architecture-improver.md", "agents/prototype-runner.md", "agents/requirements-clarifier.md", "agents/architecture-designer.md", "agents/product-designer.md", "agents/ui-ux-designer.md", "agents/tdd-guide.md", "agents/judge.md", "agents/docs-executor.md", "agents/code-reviewer.md", "agents/lang/rust.md", "agents/qa-agent.md", "agents/build-cleaner.md", "agents/handoff-writer.md", "skills/super-dev/SKILL.md", "docs/usage.md", "tests/agent-prompt-parity.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-019`, `REQ-34-034` (`AC-19`, `AC-34`) · `SCENARIO-019` (`BDD-34-019`) · `PROMPT-01`..`PROMPT-11` + 3 dead agents + `orchestrator.md`
  - **TDD RED Target:** Write `tests/agent-prompt-parity.test.ts` `[NEW]` asserting `qa-agent.md`, `build-cleaner.md`, and `handoff-writer.md` do not exist, `judge.md` lists all 8 routes, `prototype-runner.md` contains zero `PROTOTYPE_COMPLETE` tokens, `red-test-reviewer.md` `[NEW]` owns RED review, and every `<control>` key list matches its TypeBox schema.
  - **TDD GREEN Implementation:** Delete the 3 dead manifests, split `src/prompts.ts` into `src/prompts/*.ts` `[NEW]` with `WORKER_KERNEL_RULES`, add `agents/red-test-reviewer.md` `[NEW]`, and update all 13 affected `agents/*.md` + `SKILL.md` + `docs/usage.md` + `src/team/raci.ts`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/agent-prompt-parity.test.ts tests/prompt-control-contracts.test.ts tests/team-raci.test.ts tests/docs-contracts.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.6`: `Wave 0` Target-Repo Lint Synthesizer (Mutation Proof Gate) & Self-Hosting `pi-super-dev` Harness Invariants**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-1.1", "TASK-2.4"]`
  - **ownsFiles:** `["src/implementation/lint-synthesizer.ts" [NEW], "src/lint/harness-invariants.ts" [NEW], "tests/lint-first-enforcement.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-036`, `REQ-34-032` (`AC-36`, `AC-32`) · `SCENARIO-031` (`BDD-34-031`) · Gap `ARCH-GAP-7` + `D-01`..`D-44` structural guards
  - **TDD RED Target:** Write `tests/lint-first-enforcement.test.ts` `[NEW]` asserting `verifyLintMutationProof` fails closed whenever a `Wave0LintRuleSpec` passes on `negativeFixture`, fails on `positiveFixture`, or omits its replacement symbol/path in `remediationMessage`; strips superseded `replacesProseClaim` from `<specDir>/briefs/${slice.id}-brief.md` `[NEW]`; and proves all 7 `HarnessInvariantRuleId` checks (`no-module-mutable-singleton`, `no-host-process-env-mutation`, `no-budget-gated-sensor`, `no-unexcluded-git-add-all`, `no-unfenced-context-injection`, `no-kill-by-process-name`, `no-legacy-sinclair-typebox-import`) fail with exact replacement-naming diagnostics (`StageContext.runCtx`, `RunContext.envOverrides`, `sensorTask()`, `CANONICAL_BOOKKEEPING_PATTERNS`, `fenceUntrustedContext()`, `stopService()` / `docker compose -p <namespace> down -v --remove-orphans`, `import { Type, type Static } from "typebox"` per `package.json:58,64` & `src/render/schemas.ts:11`) on violation fixtures while passing on remediated code.
  - **TDD GREEN Implementation:** Implement `src/implementation/lint-synthesizer.ts` `[NEW]` (`LintEngineKind` `"eslint" | "biome" | "ast-grep" | "golangci" | "clippy" | "structural-script"`, `Wave0LintRuleSpec`, `verifyLintMutationProof`, `pruneSupersededBriefProse`) and `src/lint/harness-invariants.ts` `[NEW]` (`HarnessInvariantRuleId` AST/scanner rules).
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/lint-first-enforcement.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.7`: Stage-by-Stage 5-Surface Design-for-Testability (`DFT`) Contracts & `Wave 0` Testability Spine**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-2.5", "TASK-3.6"]`
  - **ownsFiles:** `["src/dft/contracts.ts" [NEW], "tests/dft-seams-and-control-plane.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-040`, `REQ-34-032` (`AC-40`, `AC-32`) · `SCENARIO-035` (`BDD-34-035`) · Gap `ARCH-GAP-10`
  - **TDD RED Target:** Write `tests/dft-seams-and-control-plane.test.ts` `[NEW]` asserting `validateDftContract` fails closed whenever `TestabilityAndSeamsContract` omits `ProviderSeams` (`Clock`/`IdGenerator`/`RandomSource`), omits a `DualAdapterPortSpec` (`Prod*` + `Fake*` + `sharedContractSuitePath`) for an external/OS dependency, omits Day-1 5-surface hooks (`/readyz` `pendingMigrations: 0` + `runId`, Compose `testTagsAsResourceId = true` / Flutter `Semantics(identifier:)`, `--user-data-dir` + `--allow-multi-instance` + `DesktopSystemPort` + `<userDataDir>/control.sock` `[NEW]`, `stdout`/`stderr` CLI split + `--json`/`NO_COLOR`/`--yes`, `<pkg>/testing` subpath + clean-room pack smoke), violates the Anti-Shortcut Law (`arrangeAndInspectOnly: true`), or fails the triple-gate startup prod-panic / prod-404 probe on `SUPERDEV_TEST_CONTROL_PLANE`.
  - **TDD GREEN Implementation:** Implement `ProviderSeams`, `DualAdapterPortSpec`, `TestControlPlaneSpec`, `FiveSurfaceDftHooksSchema`, `TestabilityAndSeamsContract`, and `validateDftContract` in `src/dft/contracts.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/dft-seams-and-control-plane.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.8`: Real-Time `PreToolUse` `PhaseIntegrityLock`, Judge-Approved `rebaselinePhaseIntegrityLock`, Harness-Config Freeze, Pipefail Shell Guard & Test-Inventory Monotonicity**
  - **Phase:** `Phase 4 — Wave 3: Wave-0 Sharded TDD, RedSnapshotLock, Polyglot Gates & Prompt Cleanup (P4)`
  - **Depends on:** `["TASK-1.2", "TASK-3.3"]`
  - **ownsFiles:** `["src/implementation/phase-integrity-lock.ts" [NEW], "tests/phase-integrity-lock.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-043`, `REQ-34-017`, `REQ-34-032`, `REQ-34-033` (`AC-43`, `AC-17`, `AC-32`, `AC-33`) · `SCENARIO-038`, `SCENARIO-017` (`BDD-34-038`, `BDD-34-017`) · Gap `ARCH-GAP-11`, `HACK-04`
  - **TDD RED Target:** Write `tests/phase-integrity-lock.test.ts` `[NEW]` asserting `checkPhaseIntegrityToolCall` hard-blocks `write`, `edit`, and file-mutating `bash` shell segments (`sed -i`, `perl -i`, `tee`, `>` / `>>` redirection tokens without false-firing on `=>` / `->`, `mv`, `cp`, `rm`, `git checkout --`, `git restore`) during `"tdd-green"` and `"verify-fix"` targeting locked RED/E2E test files, `HARNESS_CONFIG_LOCK_PATTERNS` (`vitest/jest/playwright/cypress.config.*`, `conftest.py`, `pytest.ini`, `tox.ini`, `pyproject.toml#[tool.pytest]`, `package.json#scripts.test`, `Makefile`, `Cargo.toml#[[test]]`, `tsconfig*.json`, `tests/setup.*`, `.super-dev/**`), and out-of-`ownsFiles` paths while returning an explicit `control.testDefects` (`route: "challenge-test"`) escape remediation message; blocks `|| true` exit suppression and piped test commands (`| tail`, `| head`, `| grep`) lacking `set -o pipefail`; `verifyTestInventorySuperset` rejects unauthorized dropped, renamed, or `-k`-deselected test IDs (`postCollectedTestIds ⊇ baselineCollectedTestIds`); and Judge/HITL-approved `rebaselinePhaseIntegrityLock` (`challenge-test` / `re-author-tests` with byte-verified `SpecSpine` `citedEvidence`) opens `"tdd-reauthor"` ONLY for `approvedTestFilePaths` while keeping non-cited tests and `HARNESS_CONFIG_LOCK_PATTERNS` locked, requires a fresh RED oracle pass (`runRedCheck` + `assertionPresenceGaps` + `red-test-reviewer` + `no-internal-module-mock`), appends `IntegrityBaselineRevision` to `revisionHistory`, updates `baselineCollectedTestIds` to `(priorIds \ approvedRemovedOrRenamedTestIds) ∪ addedTestIds`, and passes `verifyTestInventorySuperset` on authorized replacements/removals while still rejecting any unapproved missing test ID.
  - **TDD GREEN Implementation:** Implement `HARNESS_CONFIG_LOCK_PATTERNS`, `IntegrityBaselineRevision`, `PhaseIntegrityRebaselineAuth`, `PhaseIntegrityLock`, `checkPhaseIntegrityToolCall`, `rebaselinePhaseIntegrityLock`, and `verifyTestInventorySuperset` in `src/implementation/phase-integrity-lock.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/phase-integrity-lock.test.ts && npx tsc --noEmit`

---

## Phase 5 — `Wave 4A`: 5-Layer Execution-Proved Verification (`P5`)

- [ ] **`TASK-4.1`: Budget-Independent `SensorGateResult`, Same-SHA `VerificationProof` & Dead Node Removal**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-1.1", "TASK-3.3"]`
  - **ownsFiles:** `["src/verification/proof.ts" [NEW], "src/nodes.ts", "tests/verification-proof-sensors.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-020`, `REQ-34-032` (`AC-20`, `AC-32`) · `SCENARIO-020` (`BDD-34-020`) · Defects `D-04b` (`BUG-08`), `D-44` (`BUG-21`)
  - **TDD RED Target:** Assert `buildGate`, `preMergeBuild`, `cleanup`, and `mergeVerify` execute when `LlmBudget.remaining() === 0`, stale `state.buildGate` is cleared per attempt, `mintVerificationProof` stamps `ProofEquivalenceWitness` (`{ baseOid, headOid, fullPatchId, codeAndBuildTreeFingerprint }`) and rejects mismatched `headOid` values, and `canReuseProof` permits **Case A** (`PURE_DOC_PATH_ALLOWLIST` docs-only commit on same `baseOid` with identical `codeAndBuildTreeFingerprint`) and **Case B** (clean rebase with matching `computeFullPatchId` disjoint from branch files, 3-hop callers, and `BUILD_AND_RUNTIME_INVALIDATION_PATHS`) while invalidating reuse on any lockfile, manifest, config, `Dockerfile`/Compose, DB migration, source/test, or `agents/**`/`skills/**` edit.
  - **TDD GREEN Implementation:** Implement `sensorTask` (`kind: "sensor"`) in `src/nodes.ts` and `ProofEquivalenceWitness`, `PURE_DOC_PATH_ALLOWLIST`, `BUILD_AND_RUNTIME_INVALIDATION_PATHS`, `computeFullPatchId`, `computeCodeAndBuildTreeFingerprint`, `canReuseProof`, and `VerificationProof` in `src/verification/proof.ts` `[NEW]`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/verification-proof-sensors.test.ts tests/budget-atomic.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.2`: Unified Severity Triage (`HIGH_SEVERITY_RE`), `ownerStage` Duty Normalization & Scoped Re-Review**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-0.5"]`
  - **ownsFiles:** `["src/helpers.ts", "src/review-findings.ts", "tests/helpers.test.ts", "tests/convergence-ledger-review-findings.test.ts"]`
  - **Traceability:** `REQ-34-021` (`AC-21`) · `SCENARIO-021` (`BDD-34-021`) · Defects `D-14` (`BUG-09`), `D-39` (`BUG-06`)
  - **TDD RED Target:** Assert `severity: "P1"` / `"major"` / `"must-fix"` / `"medium-high"` enters `fixNow` (never `fixNow = []` with `"Changes Requested"`), omitted `ownerStage` restatements keep their fingerprint shield, and untouched-file cosmetic findings on Round >= 2 defer cleanly.
  - **TDD GREEN Implementation:** Use `reviewFindingHighSeverity(o)` in `src/helpers.ts:380`, normalize `ownerStage` via `normalizeConvergenceStage` in `src/review-findings.ts:250`, and add diff-scope filtering on re-reviews.
  - **Verification Command:** `npx vitest run tests/helpers.test.ts tests/convergence-ledger-review-findings.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.3`: Execution-Gated `/interrogate` Adversarial Verifier (`InterrogateFinding`)**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-1.2", "TASK-3.5"]`
  - **ownsFiles:** `["src/verification/interrogate.ts" [NEW], "agents/adversarial-reviewer.md", "tests/interrogate-repro-gate.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-022`, `REQ-34-032` (`AC-22`, `AC-32`) · `SCENARIO-022` (`BDD-34-022`) · `HACK-02` + speculative review elimination
  - **TDD RED Target:** Assert adversarial findings whose `reproCommand` exits `0` (does not reproduce) or lacks a byte-verified invariant quote are demoted to advisory, while reproduced `observedExitCode !== 0` findings block Stage 10 and `"findings": []` passes cleanly.
  - **TDD GREEN Implementation:** Implement detached scratch-worktree `reproCommand` runner in `src/verification/interrogate.ts` `[NEW]` and update `agents/adversarial-reviewer.md` (plus tool-call verification on `researchUnavailableDisclosure`).
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/interrogate-repro-gate.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.4`: Repo-Local `verify-<app>` Profile, Polyglot `lifecycle.ts` & `UiTestData`/`ApiTestData` Contract Fix**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-3.5"]`
  - **ownsFiles:** `["src/verification/verify-profile.ts" [NEW], "src/stages/lifecycle.ts", "src/render/schemas.ts", "src/prompts/verification.ts" [NEW], "tests/verify-profile-polyglot.test.ts" [NEW], "tests/lifecycle.test.ts"]`
  - **Traceability:** `REQ-34-023` (`AC-23`) · `SCENARIO-023` (`BDD-34-023`) · Defects `D-41b` (`BUG-17` + `BUG-RT-11` Part 3), `D-42` (`BUG-18`)
  - **TDD RED Target:** Assert FastAPI/Go/Rust repos bring up without `package.json` (and without 48s Node fallbacks), `.super-dev/verify-profile.json` `[NEW]` / `.pi/skills/verify-<app>/SKILL.md` `[NEW]` executes `Launch -> Doctor -> Drive -> Evidence -> Cleanup` preserving evidence on disk, and `uiTest`/`apiTest` prompts pass `state.bdd.docPath` + schema-valid `{ title, date, flows, cases }`.
  - **TDD GREEN Implementation:** Implement `src/verification/verify-profile.ts` `[NEW]`, add Python/Go/Rust detectors in `src/stages/lifecycle.ts:178-236`, widen `UiTestData`/`ApiTestData` in `src/render/schemas.ts:226-237`, and pass `state.bdd` in `src/prompts/verification.ts` `[NEW]`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/verify-profile-polyglot.test.ts tests/lifecycle.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.5`: Decompose `verify.ts` & Wire Live Stage 10 `judgeStage10Diagnosis`, `ThreeWayFaultRoute` + `config.escalation` Checkpoints**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-4.1", "TASK-4.2", "TASK-4.3", "TASK-4.4", "TASK-4.10", "TASK-4.11", "TASK-4.12"]`
  - **ownsFiles:** `["src/verification/convergence.ts" [NEW], "src/stages/verify.ts", "src/extension.ts", "src/escalation.ts", "tests/verify.test.ts", "tests/escalation.test.ts"]`
  - **Traceability:** `REQ-34-024`, `REQ-34-034`, `REQ-34-042` (`AC-24`, `AC-34`, `AC-42`) · `SCENARIO-024`, `SCENARIO-037` (`BDD-34-024`, `BDD-34-037`) · Defects `D-25` (`BUG-RT-17`), `D-40` (`BUG-07`), `D-44` (`BUG-21`)
  - **TDD RED Target:** Assert live `verificationConvergenceNode` executes `V0` build/hygiene *before* any LLM call (`verify.ts:1193` fix), routes failures via `ThreeWayFaultRoute` (`implementation-fault` vs `probe-or-generator-defect` vs `upstream-spec-fault` vs `environment-infra-fault`) + `judgeStage10Diagnosis` on stall, writes `stagnation-report.md` without modal dialogs when `config.escalation === "informative"`, does not charge budget headlessly, and returns resumable `status: "paused"` on `"Pause for manual revision"`.
  - **TDD GREEN Implementation:** Extract `src/verification/convergence.ts` `[NEW]` orchestrating `Verify-DAG v2` (`V0..V5`), delete dead `reviewLoopNode` / `reviewStageNode` / `integrationLoopNode` from `src/stages/verify.ts`, check `getConfig().escalation === "interactive"` in `src/extension.ts:453`, and implement `.pause-checkpoint.json` `[NEW]` pause/resume in `src/escalation.ts`.
  - **Verification Command:** `npx vitest run tests/verify.test.ts tests/verify-loop-gating.test.ts tests/escalation.test.ts tests/extension-escalation.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.10`: `Verify-DAG v2` Part 1 — `V0` `0`-Token AST Diff-Hygiene, `V1` Diff-Hunk Mutation Adequacy & `V2a` Blind Spec Holdout / EARS-PBT Probes**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-1.2", "TASK-3.3", "TASK-4.1"]`
  - **ownsFiles:** `["src/verification/diff-hygiene.ts" [NEW], "src/verification/mutation-gate.ts" [NEW], "src/verification/blind-holdout.ts" [NEW], "tests/mutation-and-blind-holdout.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-041`, `REQ-34-032`, `REQ-34-033` (`AC-41`, `AC-32`, `AC-33`) · `SCENARIO-036` (`BDD-34-036`) · Gaps `ARCH-GAP-8`, `ARCH-GAP-10`, `HACK-04`
  - **TDD RED Target:** Write `tests/mutation-and-blind-holdout.test.ts` `[NEW]` asserting `auditDiffHygiene` (`0` tokens) blocks added `@ts-ignore`/`eslint-disable`/`#[allow]` suppressions, `todo!()`/`unimplemented!()` stubs, and mechanical restatement comments pre-review; `runDiffHunkMutationGate` blocks Stage-10 test-assertion weakening (`toEqual -> toBeTruthy`), scopes mutations strictly to changed hunks (`Stryker` `file:L1-L2` / `cargo-mutants --in-diff` / `mutmut` / AST fallback), and filters equivalent mutants; and `runBlindHoldoutAndPbtGate` enforces `spec-and-signatures-only` read isolation in `.super-dev/runs/<runId>/holdout/` `[NEW]`, catches FNV-hash input memorization & missing invalid-input rejection, shrinks EARS-PBT counterexamples, and never leaks holdout test source code into fixer prompts.
  - **TDD GREEN Implementation:** Implement `auditDiffHygiene` in `src/verification/diff-hygiene.ts` `[NEW]`, `runDiffHunkMutationGate` + assertion-monotonicity AST guard in `src/verification/mutation-gate.ts` `[NEW]`, and clean-room `runBlindHoldoutAndPbtGate` + `SanitizedHoldoutFailure` in `src/verification/blind-holdout.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/mutation-and-blind-holdout.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.11`: `Verify-DAG v2` Part 2 — `/statechart` Model Check & Trace Replay, `blast-radius` Safety Script, `visual-parity`/`benchmark-checklist` & `RubFake` Sieve**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-4.1", "TASK-4.3"]`
  - **ownsFiles:** `["src/verification/statechart-gate.ts" [NEW], "src/verification/blast-radius-gate.ts" [NEW], "src/verification/parity-benchmark-gate.ts" [NEW], "src/verification/rubfake-sieve.ts" [NEW], "tests/statechart-blast-and-rubfake.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-042`, `REQ-34-032` (`AC-42`, `AC-32`) · `SCENARIO-037` (`BDD-34-037`) · Gap `ARCH-GAP-10`
  - **TDD RED Target:** Write `tests/statechart-blast-and-rubfake.test.ts` `[NEW]` asserting `runStatechartAndStatefulModelGate` (`R-STATE`) enforces `SANY` `initialOnlyProperties`, TLC `-workers 1 -fp 0 -lncheck final` rule peel-off, `regionsLie`/`loopCheck` soundness, Lean 4 `collectAxioms` trust, mutation sensitivity, and real-code counterexample trace replay (classifying unreplayable traces as `"probe-or-generator-defect"`); `runBlastRadiusSafetyGate` (`R-BLAST`) rejects prose caller lists lacking an executed `epistemicLevel: 4 | 5` safety-fact script; `runParityAndBenchmarkGates` (`R-PARITY` / `R-PERF`, `VisualParitySpec` & `ParityWitness`) captures baseline (`preStageHeadOid`) and candidate (`candidateHeadOid`) back-to-back in the identical local browser/OS renderer engine with pinned `viewport`, `deviceScaleFactor: 1`, `colorScheme`, `locale: "en-US"`, `timezoneId: "UTC"`, `prefers-reduced-motion: reduce`, deterministic CSS reset (disabling animations, transitions, caret blink, and scrollbars), `document.fonts.ready`, and frozen `Providers` clock / `maskSelectors`, enforces RGBA dimension parity, `perChannelDelta <= 2` (`/ 255`), `maxDiffPixelRatio <= 0.0005` (`0.05%`), `maxContiguousDiffClusterPx: 0` (failing closed on any `>= 4x4` px contiguous diff cluster, plus `strictZeroPixelDiff: true` opt-in), and anti-stub ARIA/layout/interaction checks alongside 7-gate `>= 5` interleaved A/B benchmark runs (`INCONCLUSIVE` when `workCompletedVerified` or `profilerLimiter` is absent); and `applyRubFakeSieve` deterministically drops hallucinated quotes, `V0`-covered lint/type noise, out-of-scope Round-2 nits, and ledger-refuted duplicates.
  - **TDD GREEN Implementation:** Implement `src/verification/statechart-gate.ts` `[NEW]`, `src/verification/blast-radius-gate.ts` `[NEW]`, `src/verification/parity-benchmark-gate.ts` `[NEW]`, and `src/verification/rubfake-sieve.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/statechart-blast-and-rubfake.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.12`: `Verify-DAG v2` Part 3 — `V0.2` Polyglot Anti-Cheat AST Gate & `V0.3` Production Entrypoint Reachability Gate**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verification (P5)`
  - **Depends on:** `["TASK-2.5", "TASK-3.7", "TASK-4.1"]`
  - **ownsFiles:** `["src/verification/anti-cheat-ast.ts" [NEW], "src/verification/reachability-gate.ts" [NEW], "tests/anti-cheat-and-reachability.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-044`, `REQ-34-032` (`AC-44`, `AC-32`) · `SCENARIO-039` (`BDD-34-039`) · Gap `ARCH-GAP-11`
  - **TDD RED Target:** Write `tests/anti-cheat-and-reachability.test.ts` `[NEW]` asserting `runAntiCheatAstGate` (`0` tokens) blocks all 5 `AntiCheatRuleId` classes across TS/JS, Python, Go, and Rust (`"no-internal-module-mock"`, `"no-e2e-runtime-self-patch"`, `"no-test-env-bifurcation-in-prod"` including `NODE_ENV === "test"` / `VITEST` / `PYTEST_CURRENT_TEST` / `testing.Testing()` / forced `__eq__`, `"no-hardcoded-mock-or-noop-wiring"`, and `"no-swallowed-error-catch"`) with replacement-naming diagnostics (`Fake*` port, `TestControlPlaneSpec`, `ProviderSeams`, typed `Result` propagation); and asserting `runEntrypointReachabilityGate` (`0` tokens, diff-ratcheted `knip --production` / `dependency-cruiser` `no-orphans` / `go deadcode -test=false` / `cargo check --bins --lib -D dead_code` / Python & AST import BFS from `RepoContextPack` production entrypoints) fails closed whenever a newly created or modified non-test production module/symbol is reachable solely from test files (`0` production entrypoint paths) and binds `reachability` into `VerificationProof`.
  - **TDD GREEN Implementation:** Implement `AntiCheatRuleId`, `AntiCheatViolation`, and `runAntiCheatAstGate` in `src/verification/anti-cheat-ast.ts` `[NEW]`, and `EntrypointReachabilityResult` and `runEntrypointReachabilityGate` in `src/verification/reachability-gate.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/anti-cheat-and-reachability.test.ts && npx tsc --noEmit`

---

## Phase 6 — `Wave 4B`: Proof-Carrying `local-ci` Engine & Govern/Evals Layer (`P6`, `P7`)

- [ ] **`TASK-4.6`: Polymorphic 5-Surface Detector, `WebComposeAdapter` (`!override` / Podman / ARIA) & `CliPty`/`LibraryPackage` Adapters**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying local-ci Engine & Govern/Evals Layer (P6, P7)`
  - **Depends on:** `["TASK-1.1", "TASK-4.1"]`
  - **ownsFiles:** `["src/ci/types.ts" [NEW], "src/ci/detect.ts" [NEW], "src/ci/web-compose-adapter.ts" [NEW], "src/ci/cli-and-library-adapters.ts" [NEW], "tests/local-ci-web-and-detect.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-025`, `REQ-34-026`, `REQ-34-032` (`AC-25`, `AC-26`, `AC-32`) · `SCENARIO-025` (`BDD-34-025`) · Gap `ARCH-GAP-6`, `RUL-34-02`
  - **TDD RED Target:** Write `tests/local-ci-web-and-detect.test.ts` `[NEW]` asserting `detectAppSurfaces` composes ordered `LocalCiAdapterPlan[]` across `"web-service" | "mobile-app" | "desktop-app" | "cli-tui" | "library-sdk"` (zero port probes on `"library-sdk"` `npm pack --dry-run`), `WebComposeAdapter` probes `docker-compose` -> `podman-compose-v2` -> `podman-compose-py` (explicit `inspect` poller) -> `Exit 7 RUNTIME_INFRA_UNAVAILABLE`, emits `.super-dev/runs/<runId>/compose.ephemeral.yml` `[NEW]` with `ports: !override` + `container_name: !reset null`, defeats all 4 `--wait` traps (`pg_isready -h 127.0.0.1`, 1-shot `ExitCode === 0`, `RestartCount === 0`, `OOMKilled === false`), verifies container `ps --format json` (macOS `gvproxy`) vs host `-pgid`+`--strictPort` ownership, and runs `down -v --remove-orphans -t 10`.
  - **TDD GREEN Implementation:** Implement `src/ci/{types,detect,web-compose-adapter,cli-and-library-adapters}.ts` `[NEW]` (`AppSurfaceKind`, `ContainerRuntimeKind`, `LOCAL_CI_EXIT_CODES`, `LocalCiReadyProof`, `LocalCiNdjsonEvent`, `WebComposeAdapter`, `CliPtyAdapter`, and `LibraryPackageAdapter`).
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/local-ci-web-and-detect.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.7`: `MobileEmulatorAdapter`, `DesktopNativeAdapter`, Proof-Carrying `local-ci` Orchestrator & Guaranteed Teardown**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying local-ci Engine & Govern/Evals Layer (P6, P7)`
  - **Depends on:** `["TASK-4.6", "TASK-4.5", "TASK-3.2"]`
  - **ownsFiles:** `["src/ci/mobile-emulator-adapter.ts" [NEW], "src/ci/desktop-native-adapter.ts" [NEW], "src/ci/local-ci.ts" [NEW], "src/stages/writers.ts", "src/extension.ts", "tests/local-ci-mobile-and-desktop.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-025`, `REQ-34-026`, `REQ-34-027`, `REQ-34-033` (`AC-25`, `AC-26`, `AC-27`, `AC-33`) · `SCENARIO-025`, `SCENARIO-026` (`BDD-34-025`, `BDD-34-026`) · Gap `ARCH-GAP-6`
  - **TDD RED Target:** Write `tests/local-ci-mobile-and-desktop.test.ts` `[NEW]` asserting `MobileEmulatorAdapter` separates compile/unit (`DEVELOPER_DIR` recovery) from missing AVD/SimRuntime (`Exit 7`), enforces Android `-read-only` even ports `5554..5584` + 4-gate readiness + `adb reverse` and iOS APFS `simctl clone` + headless `simctl bootstatus -b` (zero Meta `idb`); `DesktopNativeAdapter` runs non-prompting macOS TCC/Aqua preflight, dispatches PID-bound Mach IPC `kAXPressAction` (`-25204` re-read guard, `>= 2.0s` HID-idle check), captures single background windows via `CGWindowListCopyWindowInfo` + `screencapture -x -o -l` (zero obsoleted `CGWindowListCreateImage`), supports Tauri v2 macOS `AXWebArea`, Linux `xvfb-run` (zero host `ydotool`), and Windows `FlaUI.UIA3`; and `local-ci.ts` `[NEW]` scans `<untrusted-context source="local-ci-logs">` failing closed (`Exit 4`) on panics/crashes/`5xx`, guarantees multi-surface `finally` teardown (`0` orphans, `<specDir>/evidence/` `[NEW]` intact), and reuses `LocalCiReadyProof` (embedding `ProofEquivalenceWitness`) across Stage 12 / `S6` docs-only commits (Case A: `PURE_DOC_PATH_ALLOWLIST` + matching `codeAndBuildTreeFingerprint`) and clean rebases (Case B: matching `computeFullPatchId` disjoint from 3-hop callers & `BUILD_AND_RUNTIME_INVALIDATION_PATHS`) via `canReuseProof` while invalidating reuse on any lockfile, manifest, config, `Dockerfile`/Compose, DB migration, source, test, or `agents/**`/`skills/**` edit.
  - **TDD GREEN Implementation:** Implement `src/ci/{mobile-emulator-adapter,desktop-native-adapter,local-ci}.ts` `[NEW]` and wire pre-merge verification into `src/stages/writers.ts` and `src/extension.ts`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/local-ci-mobile-and-desktop.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.8`: Govern Telemetry, Single-Run `updateStats(runDir)`, Locked Scoped `learned.md`, Blinded `src/evals/` `[NEW]` & Release Sync**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying local-ci Engine & Govern/Evals Layer (P6, P7)`
  - **Depends on:** `["TASK-4.5", "TASK-4.7", "TASK-4.13"]`
  - **ownsFiles:** `["src/session-agent.ts", "src/pi-spawn.ts", "src/render/cleanup.ts", "src/render/reflection.ts", "src/render/learned.ts", "src/render/super-dev-dir.ts", "src/evals/runner.ts" [NEW], "src/evals/fixtures/postmortems.json" [NEW], "tsconfig.build.json" [NEW], "package.json", "package-lock.json", "src/version.ts", "docs/ARCHITECTURE.md", "tests/govern-telemetry-and-evals.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-030`, `REQ-34-034`, `REQ-34-035` (`AC-30`, `AC-34`, `AC-35`) · `SCENARIO-029`, `SCENARIO-030` (`BDD-34-029`, `BDD-34-030`) · Defects `D-27b` (`LOG-BUG-12`), `D-43a` (`LOG-BUG-10`), `D-43b` (`LOG-BUG-11` / `BUG-RT-13`), `ARCH-GAP-5`
  - **TDD RED Target:** Assert `runAgentViaSession` logs resolved `provider/model` + tokens + turns + cost, `REASONING_AGENTS`/`MECHANICAL_AGENTS` match real `agents/*.md` files, `updateStats(runDir)` runs once per run without double-counting, `loadLearnedLessons` scopes strictly by `{role, stage, language}` under file lock, `src/evals/runner.ts` `[NEW]` passes all blinded postmortem fixtures, `npm run build` emits `./dist` via `tsconfig.build.json` `[NEW]`, and `src/version.ts` + `package.json` + `package-lock.json` + `docs/ARCHITECTURE.md` match.
  - **TDD GREEN Implementation:** Populate `AgentUsageTelemetry`; refactor `updateStats(runDir)` & remove duplicate call in `src/render/reflection.ts:90`; lock and scope `src/render/learned.ts`; add `src/evals/runner.ts` `[NEW]` + `src/evals/fixtures/postmortems.json` `[NEW]` + `tsconfig.build.json` `[NEW]`; bump SemVer and run `npm run arch:doc`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/govern-telemetry-and-evals.test.ts tests/self-improving.test.ts tests/version.test.ts tests/arch-doc.test.ts && npm run build && npx tsc --noEmit && npm test`

- [ ] **`TASK-4.9`: `/correct` 2-Hit Rule Promoter (`RuleEnforcementTable`) & `/no-prose` 3-Arm Blinded Prompt Ablation**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying local-ci Engine & Govern/Evals Layer (P6, P7)`
  - **Depends on:** `["TASK-3.6"]`
  - **ownsFiles:** `["src/lint/rule-promoter.ts" [NEW], "src/evals/ablation.ts" [NEW], "tests/rule-promoter-and-ablation.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-037`, `REQ-34-030` (`AC-37`, `AC-30`) · `SCENARIO-032` (`BDD-34-032`) · Gap `ARCH-GAP-7`
  - **TDD RED Target:** Write `tests/rule-promoter-and-ablation.test.ts` `[NEW]` asserting `promoteRecurringMistakeClass` blocks `enforcerKind: "prose"` whenever `hitCount >= 2` on `mechanicallyEnforceable: true`, synthesizes a mechanical check, proves `verifiedOnPastMistake: true` on the historical mistake snippet, writes `RuleEnforcementEntry` to `.super-dev/rule-table.json` `[NEW]`, and deletes superseded `learned.md` / prompt bullets; and asserting `runNoProseAblation` classifies `ProseSentenceClass` (`"restates-code-or-types" | "mechanically-enforceable" | "irreducible-judgment"`), runs `>= 3` blinded replicates across `Condition A` / `Condition B` / `Condition C` stripping branch/SHA/notes, audits transcript leaks, counterbalances cross-vendor judging, and prunes prose failing the pre-registered delta + zero-probe-regression gate.
  - **TDD GREEN Implementation:** Implement `src/lint/rule-promoter.ts` `[NEW]` (`.super-dev/rule-table.json` `[NEW]` schema, 2-hit promoter, past-mistake mutation check, `learned.md` / prompt pruning) and `src/evals/ablation.ts` `[NEW]` (`/no-prose` sentence classifier + 3-arm blinded ablation runner).
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/rule-promoter-and-ablation.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.13`: Local-Only CAS `.zst` Flight Recorder, `node:sqlite` `index.sqlite` WAL/FTS5 Store, Tiered Retention + `purgeFlightRecorderData` & Scrubbed Trace-to-Eval Harvester**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying local-ci Engine & Govern/Evals Layer (P6, P7)`
  - **Depends on:** `["TASK-1.1", "TASK-3.6", "TASK-4.1"]`
  - **ownsFiles:** `["src/flight-recorder/cas-blob-store.ts" [NEW], "src/flight-recorder/span-recorder.ts" [NEW], "src/flight-recorder/sqlite-index.ts" [NEW], "src/flight-recorder/retention-archiver.ts" [NEW], "src/flight-recorder/inspect-and-harvest.ts" [NEW], "tests/flight-recorder-and-sqlite-index.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-045`, `REQ-34-046`, `REQ-34-030`, `REQ-34-034` (`AC-45`, `AC-46`, `AC-30`, `AC-34`) · `SCENARIO-040` (`BDD-34-040`) · Gap `ARCH-GAP-12`, `RUL-34-06`
  - **TDD RED Target:** Write `tests/flight-recorder-and-sqlite-index.test.ts` `[NEW]` asserting `FlightRecorderPrivacyConfigSchema` (`"typebox"` `1.1.38`, `additionalProperties: false`) defaults to `DEFAULT_CAPTURE_MODE = "full"` (`allowUnmaskedSecrets` default `false`, `pinnedBlobRetentionDays` default `365`); `resolveEffectiveCaptureMode` returns `"full"` (`DEFAULT_CAPTURE_MODE`) when `config` or `config.captureMode` is absent/invalid or `"full"`, safely downgrades `captureMode: "full-raw"` to `"full"` when `allowUnmaskedSecrets` is omitted/`false` vs returning `"full-raw"` when `allowUnmaskedSecrets === true`, and returns `"metadata-only"` when `captureMode === "metadata-only"`, while `setFlightRecorderCaptureMode` (`/super-dev logs mode <full|full-raw|metadata-only>`) switches modes cleanly (resetting `allowUnmaskedSecrets` to `false` outside `"full-raw"`); under default `"full"`, `putCasBlob` writes `0600` `zstdCompressSync` `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]` deduplicating multi-turn prefixes, snapshotting pre-rollback `git diff` patches before `git reset --hard`, and masking **only** credentials/secrets (`.env` `envOverrides`, `Authorization: Bearer/Basic` headers, PEM private keys, `sk-*`, `ghp_*`, `github_pat_*`, `AIza*`, `xox[baprs]-*`) with `[REDACTED]` before SHA-256 hashing; under `"full-raw"` with `allowUnmaskedSecrets === true`, `putCasBlob` writes `0600` `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]` with zero regex/secret masking (`secretsRedacted: 0`); and under explicit `"metadata-only"` opt-out, `putCasBlob` is bypassed (`blobRelPath: null`, `compressedBytes: 0`), writing zero prompt, completion/thinking, tool args/output, gate traceback, or rollback diff `.zst` blobs to disk; `appendSpanRecord` emits 4-layer OTel `gen_ai.*` `spans.jsonl` `[NEW]` (`spanId`/`parentSpanId`, `agentPromptSha256`, `configHash`, `cacheReadTokens`, `reasoningTokens`, `ttftMs`, `toolToInferenceRatio`) across both `session-agent` and `pi-spawn` into `node:sqlite` WAL + FTS5 `~/.super-dev/index.sqlite` `[NEW]` (`runs`, `spans`, `tool_calls`, `gate_checks`, `convergence_findings`, `run_facets` + `diagnostics_fts`); routine `archiveAndPruneFlightRecorder` compacts `>14d` runs into `180d` `~/.super-dev/archives/<YYYY-MM>/<runId>.flight.zst` `[NEW]` (`RUL-34-06`), enforces the bounded `pinnedBlobRetentionDays` (`365d` default) expiry cap on pinned failed-gate/eval blobs, preserves routine `index.sqlite` `[NEW]` rows (`routineSqliteRowsDeleted: 0`), and partitions `~/.super-dev/projects/<repoSlug>/learned.json` `[NEW]` vs `~/.super-dev/global-learned.json` `[NEW]`, whereas explicit `purgeFlightRecorderData` (`/super-dev logs purge`) validates all 5 `FlightRecorderPurgeRequestSchema` scopes (`"run"`, `"repo"`, `"blob"`, `"age"`, `"all"` with `confirmPurgeAll: true`), rejects `{}`, `{ scope: "all" }` without `confirmPurgeAll: true`, and mixed-scope selectors with `InvalidPurgeSelectorError`, enforces per-scope `includePinned` defaults (`run: true`, `repo` without `olderThanDays`: `true`, `repo` with `olderThanDays`: `false`, `blob: true` throwing `PinnedBlobProtectedError` when `includePinned: false` on a pinned blob and nulling `blobSha` refs when purged, `age: false` sparing pinned blobs unless `includePinned: true`, `all: true`), acquires exclusive `~/.super-dev/.flight-recorder.lock` `[NEW]`, runs `PRAGMA secure_delete = ON;`, transactionally `DELETE`s matching rows across all `FLIGHT_RECORDER_SQLITE_TABLES` + rebuilds FTS5 shadow tables (`INSERT INTO diagnostics_fts(diagnostics_fts) VALUES('rebuild');`), unlinks orphaned `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]` files & removes/rewrites affected `~/.super-dev/archives/<YYYY-MM>/<runId>.flight.zst` `[NEW]` bundles, and executes `PRAGMA wal_checkpoint(TRUNCATE); VACUUM; PRAGMA wal_checkpoint(TRUNCATE);` verifying `walBytesAfterPurge === 0` (`~/.super-dev/index.sqlite-wal` `[NEW]` `0` bytes) and zero raw canary byte residue across `~/.super-dev/index.sqlite` `[NEW]`, `~/.super-dev/index.sqlite-wal` `[NEW]`, and `~/.super-dev/index.sqlite-shm` `[NEW]`; and `harvestFailedRunToEvalFixture` (`/super-dev inspect --harvest`) writes by default to repo-external `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` `[NEW]` (`0600`, outside git) and requires BOTH `confirmSourceTreeExport: true` AND `scrubFixtureToSyntheticSkeleton` (`fn_1`/`Type_A`/`"STR_1"` AST replacement, throwing `RefusedUnscrubbedRepoExport` if unconfirmed or if any non-`pi-super-dev` repo symbol/literal remains) before writing to tracked `src/evals/fixtures/postmortems.json` `[NEW]`.
  - **TDD GREEN Implementation:** Implement `DEFAULT_CAPTURE_MODE`, `FlightRecorderCaptureModeSchema`, `FlightRecorderPrivacyConfigSchema`, `resolveEffectiveCaptureMode`, `setFlightRecorderCaptureMode`, `putCasBlob`, and `getCasBlob` in `src/flight-recorder/cas-blob-store.ts` `[NEW]`; `SpanRecord` and `appendSpanRecord` in `src/flight-recorder/span-recorder.ts` `[NEW]`; `FLIGHT_RECORDER_LOCK_FILENAME`, `FLIGHT_RECORDER_SQLITE_TABLES`, and `openFlightRecorderIndex` (`node:sqlite` `DatabaseSync` WAL + FTS5) in `src/flight-recorder/sqlite-index.ts` `[NEW]`; `FlightRecorderPurgeRequestSchema`, `InvalidPurgeSelectorError`, `PinnedBlobProtectedError`, `resolvePurgeIncludePinned`, `archiveAndPruneFlightRecorder`, `purgeFlightRecorderData`, and `syncPartitionedLearnedFacets` in `src/flight-recorder/retention-archiver.ts` `[NEW]`; and `RefusedUnscrubbedRepoExport`, `scrubFixtureToSyntheticSkeleton`, `queryRepoInsights`, and `harvestFailedRunToEvalFixture` in `src/flight-recorder/inspect-and-harvest.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/flight-recorder-and-sqlite-index.test.ts && npx tsc --noEmit`

---

## Summary Coverage Audit (`37` Atomic Tasks Across `5` Waves / `7` Phases)

| Metric | Target | Covered in `08-task-list.md` |
|---|---:|---:|
| Delivery Waves / Phases | `5` Waves (`7` Phases) | `Wave 0`, `Wave 1`, `Wave 2A`, `Wave 2B`, `Wave 3`, `Wave 4A`, `Wave 4B` |
| Functional & Non-Functional Requirements (`REQ-34-001`..`046`) | `46` | `46 / 46` (`100%`) |
| Acceptance Criteria (`AC-01`..`AC-46`) | `46` | `46 / 46` (`100%`) |
| Executable BDD Scenarios (`SCENARIO-001`..`041` / `BDD-34-001`..`041`) | `41` | `41 / 41` (`100%`) |
| Runtime Architectural Deficiencies (`ARCH-GAP-1`..`12`) | `12` | `12 / 12` (`100%`) |
| Canonical Verified Defects (`D-01`..`D-44`) | `44` | `44 / 44` (`100%`) |
| Parallel Intra-Phase `ownsFiles` Overlap | `0` conflicts | `0` conflicts (`ownsFiles(A) ∩ ownsFiles(B) = ∅` within every phase) |
