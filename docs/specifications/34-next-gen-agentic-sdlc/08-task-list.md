# Task List — Next-Generation Agentic SDLC Remediation & Architecture Evolution (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `08-task-list.md`
- **Date:** `2026-12-11`
- **Authoritative Sources:** `06-specification.md` (interfaces, schemas, `P2`/`P3`/`P5`/`P8` matrices) and `07-implementation-plan.md` (5-Wave / 7-Phase rollout DAG, `0.4.94 -> 0.4.95 -> 0.4.96 -> 0.4.97 -> 0.4.98 -> 0.4.99 -> 0.5.1`).
- **Conventions:**
  - Checkbox format (`- [ ] **TASK-W.N**`) mapped 1:1 to declared phase names in `07-implementation-plan.md`.
  - Every phase enforces **100% pairwise disjoint intra-phase `ownsFiles`** (`ownsFiles(A) ∩ ownsFiles(B) = ∅` across all task pairs in the same phase).
  - Every proposed file or directory not yet in `HEAD` (`v0.4.93`, `75bd54e` / `e53d57b`) carries an explicit **`[NEW]`** marker (`59` `[NEW]` `src/**/*.ts` modules + `30` `[NEW]` `tests/*.test.ts` suites, each tagged `[NEW]` in `ownsFiles` solely on its first creating task).
  - Every `SCENARIO-001`..`SCENARIO-041` (`BDD-34-001`..`BDD-34-041`), `REQ-34-001`..`REQ-34-046` (`AC-01`..`AC-46`), `ARCH-GAP-1`..`ARCH-GAP-12`, and live/residual `D-01`..`D-44` slice is covered.

---

## Phase 1 — `Wave 0`: P0 Stop-Bleeding & Hermetic Baseline Restoration (`P1`)

- [ ] **`TASK-0.1`: `rootSessionId` Input Guard & `pi-agent-core` Child-Session Isolation (`noExtensions: true` + `{ source: "extension" }`)**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/extension/event-handlers.ts", "src/extension/run-state.ts", "src/agents/pi-agent-core-backend.ts", "tests/input-handler.test.ts", "tests/pi-agent-core-backend.test.ts", "tests/workflow-user-steer.test.ts"]`
  - **Traceability:** `REQ-34-001` (`AC-01`) · `SCENARIO-001` (`BDD-34-001`) · Defects `D-01` (`LOG-BUG-01` / `BUG-RT-01` Part 1), `D-13` (fixed in `v0.3.56` at `src/workflow/agent-call-assembly.ts:82`, regression-pinned)
  - **TDD RED Target:** Author failing tests proving child `pi-agent-core` `session.prompt(effectivePrompt)` calls without `{ source: "extension" }` default to `source: "interactive"` and get hijacked by `adjudicateInputEvent` (`src/extension/event-handlers.ts:31-62`), and pin `RuntimeInstruction` `.text` unwrapping (`D-13`).
  - **TDD GREEN Implementation:** Record `rootSessionId` on `ActiveRun` (`src/extension/run-state.ts`), ignore `"input"` events from non-matching session IDs or non-interactive sources in `src/extension/event-handlers.ts:31-62`, and set `noExtensions: true` on child `DefaultResourceLoader` + pass `{ source: "extension" }` at `src/agents/pi-agent-core-backend.ts:289-338,394`.
  - **Verification Command:** `npx vitest run tests/input-handler.test.ts tests/pi-agent-core-backend.test.ts tests/workflow-user-steer.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.2`: Discriminated `StageOutcome<T>`, Strict `writerTask` Failure Propagation & Schema-Invalid Fail-Closed Render**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/contracts/stage-outcome.ts" [NEW], "src/types.ts", "src/nodes.ts", "src/render/render.ts", "tests/wave0-stop-bleeding.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-002`, `REQ-34-032` (`AC-02`, `AC-32`) · `SCENARIO-002` (`BDD-34-002`) · Defect `D-04a` residual (`src/nodes.ts:904`)
  - **TDD RED Target:** In `tests/wave0-stop-bleeding.test.ts` `[NEW]`, assert `writerTask` (`src/nodes.ts:904`) returns `status: "failed"` on HTTP `401`, missing `control`, or `renderAndWrite === null` (never `return result.control ?? {}` with `status: "ok"`), fast-fails `401` on Round 1, and never pairs stale Round-1 `.md` on disk with Round-2 failed controls.
  - **TDD GREEN Implementation:** Define `StageOutcome<T>`, `StageFailureKind`, and `NodeKind` in `src/contracts/stage-outcome.ts` `[NEW]`, re-export in `src/types.ts`, and fail closed in `src/nodes.ts:904` and `src/render/render.ts:546-604`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/wave0-stop-bleeding.test.ts tests/nodes.test.ts tests/render.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.3`: Schema-Aware Empty-Array Completeness (`missingControlKeys`), Last-Fence Extraction & Lead Capture Survival**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/control.ts", "src/replan/lead.ts", "tests/control.test.ts"]`
  - **Traceability:** `REQ-34-003` (`AC-03`) · `SCENARIO-003` (`BDD-34-003`) · Defects `D-03` (`src/control.ts:272-275`), `D-26` (`src/control.ts:83-88`, `src/replan/lead.ts:117`)
  - **TDD RED Target:** Assert `openQuestions: []`, `openIssues: []`, `priorFindingResolutions: []`, `reviewResponses: []`, `testDefects: []`, and `contradictions: []` trigger `0` corrective re-prompts; trailing JSON fence wins over prose example fence; and valid `capture.called === true` keeps the decision in `src/replan/lead.ts:117`.
  - **TDD GREEN Implementation:** Add `CANONICAL_EMPTY_ARRAY_OK_KEYS` + `"typebox"` `Array` schema reflection in `src/control.ts:272-295`, reverse fence iteration in `src/control.ts:83-88`, and preserve `capture.called` decisions in `src/replan/lead.ts:117`.
  - **Verification Command:** `npx vitest run tests/control.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.4`: `RouteBackSignal` Run-Status Classification, `TRANSIENT_RE` Stream Resilience & `*-agent-failed` Convergence-Ledger Filtering**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `["TASK-0.2"]`
  - **ownsFiles:** `["src/workflow/run-status.ts", "src/workflow/agent-retry.ts", "src/stages/artifact-convergence/node.ts", "src/stages/artifact-convergence/feedback.ts", "src/stages/spec-convergence.ts", "src/convergence-ledger.ts", "tests/agent-transient-retry.test.ts", "tests/artifact-convergence.test.ts"]`
  - **Traceability:** `REQ-34-004` (`AC-04`) · `SCENARIO-004` (`BDD-34-004`) · Defects `D-02` (`src/workflow/run-status.ts:82`), `D-05` (`src/workflow/agent-retry.ts:28`), `D-06` (`src/stages/artifact-convergence/feedback.ts:40-55`, `src/stages/spec-convergence.ts:122-135`), `V-P3-03` #1 (`src/stages/artifact-convergence/node.ts:271`)
  - **TDD RED Target:** Assert `RouteBackSignal` / replan aborts classify as `status: "replan"` without substring-matching `"REPLAN at round cap"`, `premature close` / `terminated` / `fetch failed` / `EPIPE` / `500` / `504` retry under `TRANSIENT_RE`, transport errors never write `blocking: true` rows into `.convergence-ledger.json`, and `src/stages/artifact-convergence/node.ts:271` no longer re-injects `*-agent-failed` IDs via its duplicate spread.
  - **TDD GREEN Implementation:** Replace `"REPLAN at round cap"` substring check in `src/workflow/run-status.ts:82` with `isRouteBackSignal` / structured replan classification, expand `TRANSIENT_RE` in `src/workflow/agent-retry.ts:28`, mark `*-agent-failed` non-blocking / out of `.convergence-ledger.json` in `feedback.ts:40-55` & `spec-convergence.ts:122-135`, remove the duplicate unfiltered spread at `src/stages/artifact-convergence/node.ts:271`, and retry failed reviewers up to 2 times (`P5`) before invalidating valid writer outputs.
  - **Verification Command:** `npx vitest run tests/agent-transient-retry.test.ts tests/artifact-convergence.test.ts tests/spec-convergence.test.ts tests/workflow.test.ts && npx tsc --noEmit`

- [ ] **`TASK-0.5`: `HARNESS_FILE_ROLES` + `stateFileFor` Registration, `.super-dev/runs/` Exclude, Pure `.env` Map, Hermetic Baseline Test Fix & `0.4.94` Sync**
  - **Phase:** `Phase 1 — Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)`
  - **Depends on:** `[]`
  - **ownsFiles:** `["src/harness-paths.ts", "src/state/state-root.ts", "src/setup/env-files.ts", "src/runtime-state-git.ts", "src/tracking.ts", "src/version.ts", "package.json", "package-lock.json", "docs/ARCHITECTURE.md", "tests/verification-fix-commit.test.ts", "tests/harness-path-registry.test.ts", "tests/state-root-s2.test.ts", "tests/setup-env-exclude.test.ts", "tests/merge-verify.test.ts", "tests/version.test.ts", "tests/arch-doc.test.ts"]`
  - **Traceability:** `REQ-34-005`, `REQ-34-034`, `REQ-34-035` (`AC-05`, `AC-34`, `AC-35`) · `SCENARIO-005` (`BDD-34-005`) · Defects `D-09` (`src/setup/env-files.ts:18-36`, `tests/verification-fix-commit.test.ts:100`), `D-20` (`src/tracking.ts:233-260`), `V-P1-07`, `V-P2-04`, `V-P3-01` (`D-07`, `D-08` fixed in `v0.4.3`)
  - **TDD RED Target:** Reproduce `ENOENT` at `tests/verification-fix-commit.test.ts:100` under `GIT_CONFIG_GLOBAL=/dev/null`, `process.env` mutation in `loadDotEnv` (`src/setup/env-files.ts:18-36`), `.env` deletion in `rollbackWorktreeTo` (`src/tracking.ts:233-260`), missing `.super-dev/runs/` git excludes, and golden-set registration of Spec 34 state basenames.
  - **TDD GREEN Implementation:** Register `.pause-checkpoint.json`, `checkpoint-ledger.jsonl`, `epic-dag.json`, `verification-proof.json`, `local-ci-proof.json`, and `spec-spine.json` in `HARNESS_FILE_ROLES` (`src/harness-paths.ts:82-159`) + `stateFileFor` (`src/state/state-root.ts:163-182`); exclude `.super-dev/runs/` in `src/setup/env-files.ts:94-122` & `src/runtime-state-git.ts:73-200`; replace `loadDotEnv` with pure `parseDotEnvToMap`; protect `.env*` in `src/tracking.ts:233-260`; fix `tests/verification-fix-commit.test.ts:89-109`; add optional `peerDependencies.typescript` (`">=5.7.0"`, `peerDependenciesMeta.typescript.optional = true`) + `devDependencies` (`"@types/node": "^22.19.0"`, `"typescript": "^5.7.0"`); bump SemVer to `0.4.94` (`tests/version.test.ts`) and run `npm run arch:doc`.
  - **Verification Command:** `GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_SYSTEM=/dev/null npx vitest run tests/verification-fix-commit.test.ts tests/harness-path-registry.test.ts tests/state-root-s2.test.ts tests/setup-env-exclude.test.ts tests/merge-verify.test.ts tests/tracking-rollback.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

## Phase 2 — `Wave 1`: `RunContext`, Leaf Schemas, Unified `ConvergenceEngine` & Checkpoint Rollback (`P1`, `P7`)

- [ ] **`TASK-1.1`: Per-Run `RunContext`, Common-Ancestor `spec34-leaf-schemas.ts` (`0` Internal Imports), Atomic `cas-blob-store.ts` & `parallel()` Hygiene**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Leaf Schemas, Unified ConvergenceEngine & Checkpoint Rollback (P1, P7)`
  - **Depends on:** `["TASK-0.1", "TASK-0.2", "TASK-0.4", "TASK-0.5"]`
  - **ownsFiles:** `["src/context/run-context.ts" [NEW], "src/contracts/spec34-leaf-schemas.ts" [NEW], "src/flight-recorder/cas-blob-store.ts" [NEW], "src/stages/judge.ts", "src/runlog.ts", "src/pipeline.ts", "src/resume.ts", "src/render/template-engine.ts", "src/nodes.ts", "src/workflow.ts", "tests/run-context-isolation.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-006`, `REQ-34-034`, `REQ-34-045` (`AC-06`, `AC-34`, `AC-45`) · `SCENARIO-006`, `SCENARIO-040` (`BDD-34-006`, `BDD-34-040`) · Defects `D-16` (`src/stages/judge.ts:168-169`), `D-24` (`src/nodes.ts:402-485`), `D-27a` (`src/runlog.ts:189`, `src/pipeline.ts:78-84`, `src/render/template-engine.ts:169-197`), `V-P1-03`, `V-P1-09`, `V-P2-06`
  - **TDD RED Target:** Prove concurrent runs collide on `judge.ts` `signatureCalls`/`runCalls`, `parallel()` leaves sparse holes / scrambles `ctx.parallel`, `spec34-leaf-schemas.ts` `[NEW]` validates all shared leaf schemas (including Tier 0 `"investigation"` and discriminated `TestControlPlaneSpecSchema`) with `0` internal imports, and `putCasBlob` enforces the `16 MiB` cap (`truncated: true`), `SECRET_ENV_NAME_RE` / `>= 8`-char literal `replaceAll` masking, and `.tmp-<uuid>.zst -> renameSync` + `10m` grace window.
  - **TDD GREEN Implementation:** Create `src/context/run-context.ts` `[NEW]`, `src/contracts/spec34-leaf-schemas.ts` `[NEW]` (importing ONLY `"typebox"`), and `src/flight-recorder/cas-blob-store.ts` `[NEW]`; migrate `judge.ts`, `runlog.ts`, `pipeline.ts`, `resume.ts`, `nodes.ts`, `workflow.ts`, and `render/template-engine.ts`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/run-context-isolation.test.ts tests/judge.test.ts tests/runlog.test.ts && npx tsc --noEmit`

- [ ] **`TASK-1.2`: `source-read-only` Pre-Dirty Rollback, Relative-Import-Free `safety-guard.ts` (`realpathSync`) & `upstream-watch.md` `0.88.1` Reconciliation**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Leaf Schemas, Unified ConvergenceEngine & Checkpoint Rollback (P1, P7)`
  - **Depends on:** `["TASK-1.1", "TASK-0.3"]`
  - **ownsFiles:** `["src/child-guards/safety-guard.ts", "src/safety.ts", "src/workflow/source-boundary.ts", "docs/upstream-watch.md", "tests/source-readonly-boundary.test.ts", "tests/safety-guard.test.ts", "tests/safety.test.ts", "tests/commit-guard.test.ts"]`
  - **Traceability:** `REQ-34-006`, `REQ-34-033` (`AC-06`, `AC-33`) · `SCENARIO-006` (`BDD-34-006`) · Defects `D-11` residual (`src/workflow/source-boundary.ts:146`), `D-22` (`src/child-guards/safety-guard.ts:52-155`), `V-P1-07`, `V-P3-04`
  - **TDD RED Target:** Assert `source-read-only` restores mutated pre-dirty tracked files (`before.fingerprints.has(relPath)`) byte-for-byte and detects `HEAD`/`.env` drift; `src/child-guards/safety-guard.ts` blocks symlink escapes via `realpathSync`, `rm -fr`, `git -C ... reset --hard`, and `+main` while allowing `mergeWriter` in `<mainCheckout>` and keeping `0` relative imports (`tests/safety-guard.test.ts:19-20`).
  - **TDD GREEN Implementation:** Snapshot pre-dirty bytes + `headOid` + `.env*` digests in `src/workflow/source-boundary.ts:146`; harden `src/child-guards/safety-guard.ts:52-155` and `src/safety.ts`; and reconcile `docs/upstream-watch.md:21` to `pi-subagents@0.88.1` (`C1`–`C6`).
  - **Verification Command:** `npx vitest run tests/source-readonly-boundary.test.ts tests/safety-guard.test.ts tests/safety.test.ts tests/commit-guard.test.ts && npx tsc --noEmit`

- [ ] **`TASK-1.3`: Unified 5-Pattern `ConvergenceEngine`, 2-Strike `PremiseCheck`, Qwen3.8 Thinking-Starvation Guard & `walker.ts:159` Fix**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Leaf Schemas, Unified ConvergenceEngine & Checkpoint Rollback (P1, P7)`
  - **Depends on:** `["TASK-1.1"]`
  - **ownsFiles:** `["src/convergence/premise-check.ts" [NEW], "src/convergence/engine.ts" [NEW], "src/stages/artifact-convergence/node.ts", "src/stages/artifact-convergence/rounds.ts", "src/stages/spec-convergence.ts", "src/routing/walker.ts", "tests/convergence-engine.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-028` (`AC-28`) · `SCENARIO-027` (`BDD-34-027`) · Defects `D-18` (`src/stages/spec-convergence.ts:335-355`), `D-19` (`src/stages/artifact-convergence/node.ts:548`), `V-P2-03`, `V-P2-09`, `V-P3-03` #2, `GAP-8`
  - **TDD RED Target:** Feed noisy UUID/timestamp failure traces exhibiting period-2 `A <-> B` ping-pong, zero-diff monologues (excluding `isProbeRefinementPass`), Qwen3.8 thinking starvation (`reasoningTokens >= 0.8 * maxOutputTokens`), and externalized `ARTIFACT_REVISIONS_FILE` reads (`src/routing/walker.ts:159`) into `tests/convergence-engine.test.ts` `[NEW]`.
  - **TDD GREEN Implementation:** Implement `src/convergence/premise-check.ts` `[NEW]` (`UpstreamReplanTarget`) and `src/convergence/engine.ts` `[NEW]` (`evaluateThinkingStarvation`); migrate `src/stages/artifact-convergence/{node,rounds}.ts` and `src/stages/spec-convergence.ts`; and fix `stateFileFor(specDir, ARTIFACT_REVISIONS_FILE)` + `__runId` at `src/routing/walker.ts:159,276`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/convergence-engine.test.ts tests/artifact-convergence.test.ts tests/spec-convergence.test.ts tests/signature-noise.test.ts && npx tsc --noEmit`

- [ ] **`TASK-1.4`: Fold 4-State `GitCheckpointLedger` Into `src/stages/checkpoint-rollback.ts`, Guard Stage-9 Summary, Fix `INV-L1..L6` Routing & Sync `0.4.95`**
  - **Phase:** `Phase 2 — Wave 1: RunContext, Leaf Schemas, Unified ConvergenceEngine & Checkpoint Rollback (P1, P7)`
  - **Depends on:** `["TASK-1.1", "TASK-1.3"]`
  - **ownsFiles:** `["src/stages/checkpoint-rollback.ts", "src/replan/replan.ts", "src/replan/owners.ts", "src/team/messages.ts", "src/stages/implementation/stage.ts", "src/stages/verify/evidence.ts", "src/version.ts", "package.json", "package-lock.json", "docs/ARCHITECTURE.md", "tests/git-checkpoint-ledger.test.ts" [NEW], "tests/checkpoint-rollback-058.test.ts", "tests/replan-restart.test.ts", "tests/replan-owners.test.ts", "tests/version.test.ts", "tests/arch-doc.test.ts"]`
  - **Traceability:** `REQ-34-029`, `REQ-34-035` (`AC-29`, `AC-35`) · `SCENARIO-028` (`BDD-34-028`) · Defects `D-10` (`src/replan/replan.ts:508-525`), `D-12` (`src/stages/verify/evidence.ts:538`), `D-15` residual (`src/stages/implementation/stage.ts:1400`), `D-17` (`src/replan/owners.ts:68-74`), `D-23` (`src/replan/replan.ts:269-274,511,560`), `V-P2-01`, `V-P2-06`, `V-P2-08`
  - **TDD RED Target:** Assert upward replan from dirty Stage 9/10 worktrees archives all 4 states (`committed`, `staged`, `unstaged`, and `lstatSync`-validated `32/128 MiB` `.untracked.tar.zst` skipping escaping symlinks & build-cache dirs + combined `.patch`, guarded `fsyncSync`, and CAS `putCasBlob`) BEFORE `git reset --hard <preStageHeadOid>`, guards `pipeline.implementation.summary` at `src/stages/implementation/stage.ts:1400` with `!replanPending(state)`, threads `RunContext.runId` + UTC `Date.parse`, and routes `"classify"`/`"assessment"`/`"prototype"`/`"human"` accurately.
  - **TDD GREEN Implementation:** Extend `src/stages/checkpoint-rollback.ts` with `recordStageCheckpoint` and 4-state `rewindWorktreeToStageCheckpoint` wired into `src/replan/replan.ts` + `RouteBackSignal`; update `src/replan/owners.ts`, `src/team/messages.ts`, `src/stages/implementation/stage.ts:1400`, and `src/stages/verify/evidence.ts:538`; bump SemVer to `0.4.95` and run `npm run arch:doc`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/git-checkpoint-ledger.test.ts tests/checkpoint-rollback-058.test.ts tests/replan-restart.test.ts tests/replan-owners.test.ts tests/runlog-invariants.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

## Phase 3A — `Wave 2A`: 6-Stage SOTA Topology (`S1..S6`), `SpecSpine`, `SpineBridge`, 4-Layer KV-Cache & 4-Tier Playbook Router (`P2`, `P3`)

- [ ] **`TASK-2.7`: Multi-Iteration Continuity Engine — `{ timeout: 5_000 }` `repo-map.sqlite`, Normalized `invariants.json` Tombstones & `features/*.md` Upkeep**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, SpineBridge, 4-Layer KV-Cache & 4-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-1.1"]`
  - **ownsFiles:** `["src/continuity/repo-map-cache.ts" [NEW], "src/continuity/invariants-ledger.ts" [NEW], "src/continuity/feature-map-upkeep.ts" [NEW], "tests/multi-iteration-continuity.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-046`, `REQ-34-034` (`AC-46`, `AC-34`) · `SCENARIO-041` (`BDD-34-041`) · Gap `ARCH-GAP-12`, `V-P1-09`, `V-P2-05`
  - **TDD RED Target:** Write `tests/multi-iteration-continuity.test.ts` `[NEW]` asserting `loadOrUpdateRepoMapCache` opens `repo-map.sqlite` `[NEW]` via `new DatabaseSync(dbPath, { timeout: 5_000 })` (`PRAGMA busy_timeout = 5000`), reuses `(relPath, gitBlobSha)` entries in `<200ms`, flags touched `DecisionTombstoneInvariant` entries, normalizes `syncCommit: ""` in `normalizeInvariantsLedgerForFingerprint`, and detects drifted `.pi/skills/verify-<app>/features/*.md` `[NEW]` journeys.
  - **TDD GREEN Implementation:** Implement `src/continuity/repo-map-cache.ts` `[NEW]`, `src/continuity/invariants-ledger.ts` `[NEW]`, and `src/continuity/feature-map-upkeep.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/multi-iteration-continuity.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.5`: Explore-Once `RepoContextPack`, `SpecSpine` (`MAX_SPINE_PATCH_ATTEMPTS = 2`), `SpecArtifactBridge` & 4-Layer KV-Cache Layout**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, SpineBridge, 4-Layer KV-Cache & 4-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-1.1", "TASK-1.2", "TASK-2.7"]`
  - **ownsFiles:** `["src/grounding/context-pack.ts" [NEW], "src/specs/spec-spine.ts" [NEW], "src/specs/spine-bridge.ts" [NEW], "src/prompts/cache-layout.ts" [NEW], "tests/spec-spine-and-cache-layout.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-038`, `REQ-34-032` (`AC-38`, `AC-32`) · `SCENARIO-033` (`BDD-34-033`) · Gap `ARCH-GAP-8`, `V-P1-03`, `V-P1-05`, `V-P1-11`, `V-P1-12`, `V-P2-02`
  - **TDD RED Target:** Write `tests/spec-spine-and-cache-layout.test.ts` `[NEW]` asserting `analyzeSpecSpine` & `applySpinePatch` (`SpinePatchOperationSchema`, `AssertFullSpinePatchCoverage`, `ConflictingSpinePatchError`, `UnknownTargetIdError`, `MAX_SPINE_PATCH_ATTEMPTS = 2`) enforce all 9 sections; `hydratePipelineStateFromSpine` & `renderSpineViews` (`01-contract.md` `[NEW]`, `02-design.md` `[NEW]`, `03-tasks.md` `[NEW]`) populate `state.spec.phases` and legacy validators; `layer1FrozenContextPack` excludes `{role, stage}` lessons (placed in `layer3DynamicStageTail`); and `canonicalizeRunToolRegistry` sorts MCP `2026-07-28` tools, handles MRTR `resultType: "input_required"`, and preserves `READ_ONLY_TOOLS` without `bash` on `pi-subagents` `*-reviewer` registrations.
  - **TDD GREEN Implementation:** Implement `src/grounding/context-pack.ts` `[NEW]`, `src/specs/spec-spine.ts` `[NEW]`, `src/specs/spine-bridge.ts` `[NEW]`, and `src/prompts/cache-layout.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/spec-spine-and-cache-layout.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.1`: Grounding-First 4-Tier `PlaybookRouter` (`investigation` | `fast-fix` | `lite-feature` | `full-sdlc`), `BugfixPinSchema`, `QuickSpecSchema` & Reuse-First `summarizeSlug`**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, SpineBridge, 4-Layer KV-Cache & 4-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-1.1", "TASK-2.5"]`
  - **ownsFiles:** `["src/router/playbook-router.ts" [NEW], "src/stages/setup.ts", "src/agents/agent-runtime/runtime.ts", "tests/playbook-router.test.ts" [NEW], "tests/classify-stage.test.ts"]`
  - **Traceability:** `REQ-34-007`, `REQ-34-008`, `REQ-34-031` (`AC-07`, `AC-08`, `AC-31`) · `SCENARIO-007`, `SCENARIO-008` (`BDD-34-007`, `BDD-34-008`) · Defects `D-32` (`src/stages/setup.ts:25`, `src/agents/agent-runtime/runtime.ts:268-310`), `GAP-1`, `V-P1-04`, `V-P1-05`
  - **TDD RED Target:** Assert `routePlaybookFromContextPack` executes *after* `RepoContextPack`, routes Tier 0 `"investigation"` (`isReadOnlyInvestigation: true`) with `0` worktrees/spec dirs, validates `BugfixPinSchema` (`<= 5` pre-verify calls) and `QuickSpecSchema`, and reorders `src/stages/setup.ts:25` so reuse/fast-forward runs before `summarizeSlug`.
  - **TDD GREEN Implementation:** Implement `ClassificationDataSchema`, `BugfixPinSchema`, `QuickSpecSchema`, `TierEscalationSignalSchema`, and `routePlaybookFromContextPack` in `src/router/playbook-router.ts` `[NEW]`; update `src/stages/setup.ts:25` and `src/agents/agent-runtime/runtime.ts:268-310`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/playbook-router.test.ts tests/classify-stage.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.2`: Wire Live `S1..S6` Dispatcher, `SpecArtifactBridge`, `escalateTier`, Committed-Spec Fast-Forward (`spec-identity.ts`) & Sync `0.4.96`**
  - **Phase:** `Phase 3A — Wave 2A: 6-Stage SOTA Topology (S1..S6), SpecSpine, SpineBridge, 4-Layer KV-Cache & 4-Tier Playbook Router (P2, P3)`
  - **Depends on:** `["TASK-2.1", "TASK-2.5", "TASK-2.7"]`
  - **ownsFiles:** `["src/stages/index.ts", "src/setup.ts", "src/setup/spec-identity.ts", "src/stages/implementation/run-prepare.ts", "src/helpers.ts", "src/review/contract-validators.ts", "src/convergence-ledger.ts", "src/stages/verify/steps.ts", "src/stages/writers.ts", "src/graph/edges.ts", "src/version.ts", "package.json", "package-lock.json", "docs/ARCHITECTURE.md", "tests/tier-escalation-and-fastforward.test.ts" [NEW], "tests/setup.test.ts", "tests/graph-edges.test.ts", "tests/version.test.ts", "tests/arch-doc.test.ts"]`
  - **Traceability:** `REQ-34-009`, `REQ-34-010`, `REQ-34-035`, `REQ-34-038`, `REQ-34-046` (`AC-09`, `AC-10`, `AC-35`, `AC-38`, `AC-46`) · `SCENARIO-009`, `SCENARIO-010`, `SCENARIO-033`, `SCENARIO-041` · Defects `D-17`, `D-30` (`src/setup/spec-identity.ts:312-322`), `V-P1-04`, `V-P1-05`, `V-P2-03`
  - **TDD RED Target:** Assert Tier 0 `"investigation"` exits cleanly before `setup` allocates a worktree, Tier 1/2/3 hydrate `run-prepare.ts` + Gate W (`contract-validators.ts:528`) + `helpers.ts` via `hydratePipelineStateFromSpine`, `escalateTier` (`<= 2` promotions) preserves `.knowledge.json`, and committed specs fast-forward cleanly in `src/setup/spec-identity.ts:312-322`.
  - **TDD GREEN Implementation:** Wire `RepoContextPack`, `loadOrUpdateRepoMapCache`, `detectTouchedTombstoneInvariants`, `PlaybookRouter`, `SpecSpine`, and `SpecArtifactBridge` across `src/stages/index.ts`, `src/setup.ts`, `src/setup/spec-identity.ts`, `src/stages/implementation/run-prepare.ts`, `src/helpers.ts`, `src/review/contract-validators.ts`, `src/convergence-ledger.ts`, `src/stages/verify/steps.ts`, `src/stages/writers.ts`, and `src/graph/edges.ts`; bump SemVer to `0.4.96` and run `npm run arch:doc`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/tier-escalation-and-fastforward.test.ts tests/setup.test.ts tests/graph-edges.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

## Phase 3B — `Wave 2B`: Grounding-First Graph, Dual-Tree `DeltaSpec`, Proof/CI Contracts & Early `FeatureDAG` + `MergeRefinery` (`P2`, `P3`)

- [ ] **`TASK-2.3`: `.knowledge.json` `"assessment"`, Clean `design?.docPath` Wiring & Expanded `specGroundingErrors`**
  - **Phase:** `Phase 3B — Wave 2B: Grounding-First Graph, Dual-Tree DeltaSpec, Proof/CI Contracts & Early FeatureDAG + MergeRefinery (P2, P3)`
  - **Depends on:** `["TASK-2.1", "TASK-2.2"]`
  - **ownsFiles:** `["src/render/knowledge.ts", "src/prompts.ts", "src/doc-validators.ts", "tests/grounding-and-knowledge.test.ts" [NEW], "tests/spec-grounding.test.ts"]`
  - **Traceability:** `REQ-34-011`, `REQ-34-012` (`AC-11`, `AC-12`) · `SCENARIO-011`, `SCENARIO-012` (`BDD-34-011`, `BDD-34-012`) · Defects `D-28` (`src/prompts.ts:351,356`), `D-29` (`src/render/knowledge.ts:99-111`), `D-33` (`src/doc-validators.ts:354-378`), `V-P1-08`, `V-P2-04`
  - **TDD RED Target:** Assert `AGENT_KNOWLEDGE_NEEDS` queries `"assessment"` (removing dead `"qa-agent"` at `:107`) and `design.modules`; `buildPrototypePrompt` (`src/prompts.ts:351`) & `buildSpecPrompt` (`:356`) read `design?.docPath` with **zero** `design?.docs as string[]` substring; `buildImplementPrompt` (`:680`) includes `assessment?.docPath` & `debug?.docPath`; and `specGroundingErrors` catches `createNew ∩ reuseAsIs` collisions using lazy optional `typescript` resolution.
  - **TDD GREEN Implementation:** Update `src/render/knowledge.ts:99-111`, `src/prompts.ts:351,356,680`, and `src/doc-validators.ts:354-378`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/grounding-and-knowledge.test.ts tests/spec-grounding.test.ts tests/prompts.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.4`: Dual-Tree `DeltaSpec` (`P2` Fence-Aware Grammar), `RulingsLedger` & Foundational `src/ci/types.ts` `[NEW]` + `src/verification/proof.ts` `[NEW]` Contracts**
  - **Phase:** `Phase 3B — Wave 2B: Grounding-First Graph, Dual-Tree DeltaSpec, Proof/CI Contracts & Early FeatureDAG + MergeRefinery (P2, P3)`
  - **Depends on:** `["TASK-1.3", "TASK-2.5"]`
  - **ownsFiles:** `["src/specs/delta-spec.ts" [NEW], "src/ci/types.ts" [NEW], "src/verification/proof.ts" [NEW], "src/render/schemas.ts", "tests/delta-spec-archive.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-013`, `REQ-34-014`, `REQ-34-020`, `REQ-34-025` (`AC-13`, `AC-14`, `AC-20`, `AC-25`) · `SCENARIO-013`, `SCENARIO-014` (`BDD-34-013`, `BDD-34-014`) · `V-P1-03`, `V-P1-11`, `V-P1-14`, `V-P2-03`, `V-P2-05`, `V-P2-07`, `RUL-34-01`
  - **TDD RED Target:** Assert `applyDeltaSpecsToLivingTree` merges `ADDED / MODIFIED / REMOVED` blocks into `docs/specs/<domain>/spec.md` `[NEW]` ignoring headings inside CommonMark code fences; `src/ci/types.ts` `[NEW]` compiles cleanly with `import type { StageContext } from "../types.ts";`, `LOCAL_CI_EXIT_CODES` `{0, 2, 3, 4, 5, 6, 7, 64}`, and `NOT_APPLICABLE` `lci2BootMigrateDoctor`; and `src/verification/proof.ts` `[NEW]` implements `mintVerificationProof` (`P5` `CHECKER_DEGRADED` non-punishment) and `canReuseProof` (hashing normalized `.super-dev/invariants.json` `[NEW]`).
  - **TDD GREEN Implementation:** Implement `src/specs/delta-spec.ts` `[NEW]`, `src/ci/types.ts` `[NEW]`, and `src/verification/proof.ts` `[NEW]`; enrich `CodeAssessmentData` / `DesignData` / `RequirementsData` (`rulingsLedger`) in `src/render/schemas.ts`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/delta-spec-archive.test.ts tests/render.test.ts && npx tsc --noEmit`

- [ ] **`TASK-2.6`: Early Multi-Feature `FeatureDAG` (`epic-dag.json`), Deadlock-Free `HostResourceGovernor`, Post-`SIGKILL` `OrphanReaper`, `MergeRefinery` (`git commit-tree`) & Host Wiring (`0.4.97`)**
  - **Phase:** `Phase 3B — Wave 2B: Grounding-First Graph, Dual-Tree DeltaSpec, Proof/CI Contracts & Early FeatureDAG + MergeRefinery (P2, P3)`
  - **Depends on:** `["TASK-1.4", "TASK-2.2", "TASK-2.4", "TASK-2.5", "TASK-2.7"]`
  - **ownsFiles:** `["src/dag/feature-dag.ts" [NEW], "src/dag/resource-governor.ts" [NEW], "src/dag/orphan-reaper.ts" [NEW], "src/dag/merge-refinery.ts" [NEW], "src/stages/index.ts", "src/stages/writers.ts", "src/version.ts", "package.json", "package-lock.json", "docs/ARCHITECTURE.md", "tests/feature-dag-and-refinery.test.ts" [NEW], "tests/version.test.ts", "tests/arch-doc.test.ts"]`
  - **Traceability:** `REQ-34-039`, `REQ-34-034`, `REQ-34-035` (`AC-39`, `AC-34`, `AC-35`) · `SCENARIO-034` (`BDD-34-034`) · Gap `ARCH-GAP-9`, `V-P1-04`, `V-P1-10`, `V-P1-11`, `V-P2-03`, `V-P2-05`, `V-P2-08`
  - **TDD RED Target:** Write `tests/feature-dag-and-refinery.test.ts` `[NEW]` asserting `validateFeatureDag` enforces `G1..G6` & persists `epic-dag.json` at `E0`; `HostResourceGovernor` acquires leaf-only `agentSlots`, canonical vector order (`mobileEmulator -> compose -> heavyBuild -> agent`), cross-OS `cp -Rc`/`cp -R --reflink=auto`, and fails immediately with `EXIT 7` when disk `< minFreeDiskBytes`; `reapDeadHostResourceLeases` (`~/.super-dev/active-leases.json` `[NEW]`) cleans dead `(hostPid, hostProcessStartEpochMs)` resources; and `MergeRefinery` preflights Git `>= 2.38`, distinguishes `git merge-tree` exit `1` vs `>= 2`, runs `git commit-tree` before `canReuseProof`, enforces `MAX_REFINERY_ATTEMPTS_PER_LANE = 2` + additive `F0_v2` (`MAX_FOUNDATION_SPINE_REPLANS = 1`), and runs single-writer `invariants.json` / `features/*.md` / `DeltaSpec` close-out in `writers.ts`.
  - **TDD GREEN Implementation:** Implement `src/dag/{feature-dag,resource-governor,orphan-reaper,merge-refinery}.ts` `[NEW]`, wire into `src/stages/index.ts` and `src/stages/writers.ts`, bump SemVer to `0.4.97`, and run `npm run arch:doc`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/feature-dag-and-refinery.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

## Phase 4 — `Wave 3`: Stage-9 House-Grammar TDD, `Wave 0` Lint/DFT Spine, `PhaseIntegrityLock`, Polyglot Gates & `35`-Agent Roster (`P4`)

- [ ] **`TASK-3.6`: `Wave 0` Target-Repo Lint Synthesizer (ESLint v9 Flat-Config & `"ast-grep"` Defaults) & Self-Hosting `HarnessInvariants`**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-1.1", "TASK-2.4"]`
  - **ownsFiles:** `["src/stages/implementation/lint-synthesizer.ts" [NEW], "src/lint/harness-invariants.ts" [NEW], "tests/lint-first-enforcement.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-036`, `REQ-34-032` (`AC-36`, `AC-32`) · `SCENARIO-031` (`BDD-34-031`) · Gap `ARCH-GAP-7`, `V-P3-02`
  - **TDD RED Target:** Write `tests/lint-first-enforcement.test.ts` `[NEW]` asserting `verifyLintMutationProof` runs ESLint v9 flat-config plugins (never removed `--rulesdir`), defaults Go/Rust/Python custom rules to `"ast-grep"` / `"structural-script"`, fails closed unless `negativeFixture` fails with `replacementSymbolOrPath` and `positiveFixture` passes, strips superseded prose via `pruneSupersededBriefProse`, and proves all 7 `HarnessInvariantRuleId` checks (`no-module-mutable-singleton`, `no-host-process-env-mutation`, `no-budget-gated-sensor`, `no-unexcluded-git-add-all`, `no-unfenced-context-injection`, `no-kill-by-process-name`, `no-legacy-sinclair-typebox-import` per `package.json:66,75` & `src/render/schemas.ts:11`).
  - **TDD GREEN Implementation:** Implement `src/stages/implementation/lint-synthesizer.ts` `[NEW]` and `src/lint/harness-invariants.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/lint-first-enforcement.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.7`: Stage-by-Stage 5-Surface Design-for-Testability (`DFT`) Contracts & Discriminated `TestControlPlaneSpecSchema`**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-1.1", "TASK-2.5", "TASK-3.6"]`
  - **ownsFiles:** `["src/dft/contracts.ts" [NEW], "tests/dft-seams-and-control-plane.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-040`, `REQ-34-032` (`AC-40`, `AC-32`) · `SCENARIO-035` (`BDD-34-035`) · Gap `ARCH-GAP-10`, `V-P1-14`
  - **TDD RED Target:** Write `tests/dft-seams-and-control-plane.test.ts` `[NEW]` asserting `validateDftContract` enforces `ProviderSeams`, `DualAdapterPortSpec` (`Prod*` + `Fake*` + `sharedContractSuitePath`), Day-1 5-surface hooks, and Triple-Gate + Anti-Shortcut Law when `controlPlane.kind !== "not-applicable"`, while cleanly accepting `{ kind: "not-applicable", reason }` on `"library-sdk"` and stateless `"cli-tui"` targets without demanding `tripleGate` or `prodProbeReturns404OrRefused`.
  - **TDD GREEN Implementation:** Implement `src/dft/contracts.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/dft-seams-and-control-plane.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.1`: `TaskWavePlan` Single-Threaded `Wave 0` Lock, Disjoint `ownsFiles` Gate & Parallel Sub-Worktrees (`wave-scheduler.ts` + `phase-runner.ts`)**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-1.4", "TASK-2.4", "TASK-2.6", "TASK-3.6", "TASK-3.7", "TASK-3.8"]`
  - **ownsFiles:** `["src/stages/implementation/wave-scheduler.ts" [NEW], "src/stages/implementation/phase-runner.ts" [NEW], "tests/wave-scheduler.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-015`, `REQ-34-034` (`AC-15`, `AC-34`) · `SCENARIO-015` (`BDD-34-015`) · Gap `GAP-5`, `V-P1-04`, `V-P1-11`
  - **TDD RED Target:** Assert overlapping `ownsFiles` or lockfiles in `Wave >= 1` fail pre-flight, `MAX_TDD_REAUTHOR_TRIES = 2` bounds `"tdd-reauthor"` retries, and disjoint `Wave 1` slices execute in lease-tracked detached git sub-worktrees only after single-threaded `Wave 0` compiles green.
  - **TDD GREEN Implementation:** Implement `src/stages/implementation/wave-scheduler.ts` `[NEW]` and `src/stages/implementation/phase-runner.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/wave-scheduler.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.2`: Sharded `task-N-brief.md` Generator (`pruneSupersededBriefProse`), `requireNotContains` Injection & Universal `<untrusted-context>` Fencing**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-2.3", "TASK-2.5", "TASK-3.6"]`
  - **ownsFiles:** `["src/stages/implementation/brief-sharder.ts" [NEW], "src/fence.ts", "src/workflow/agent-call-assembly.ts", "src/agents.ts", "tests/brief-sharder-and-fencing.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-016`, `REQ-34-033` (`AC-16`, `AC-33`) · `SCENARIO-016` (`BDD-34-016`) · Defects `D-41a` residual (`src/workflow/agent-call-assembly.ts:71`, `src/agents.ts:45`), `ARCH-GAP-4`, `HACK-01`, `V-P1-04`
  - **TDD RED Target:** Assert `writeTaskBrief` (`<= 12 KiB`) includes `requireNotContains`, strips superseded prose via `pruneSupersededBriefProse`, and wraps `.knowledge.json` (`agent-call-assembly.ts:71`), `.user-notes.json`, and `learned.json` (`agents.ts:45`) inside `<untrusted-context>` fences with ANSI/control bytes stripped.
  - **TDD GREEN Implementation:** Implement `src/stages/implementation/brief-sharder.ts` `[NEW]` and `fenceUntrustedContext` in `src/fence.ts`, wiring into `src/workflow/agent-call-assembly.ts:71` and `src/agents.ts:45`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/brief-sharder-and-fencing.test.ts tests/user-notes.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.8`: `PhaseIntegrityLock`, Synchronous Post-Turn `verifyPhaseIntegrityPostTurn`, Bounded `rebaselinePhaseIntegrityLock` (`MAX_PHASE_REBASELINES = 2`) & `P2` Shell/Lister Grammars**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-1.2", "TASK-2.5"]`
  - **ownsFiles:** `["src/stages/implementation/phase-integrity-lock.ts" [NEW], "src/child-guards/safety-guard.ts", "tests/phase-integrity-lock.test.ts" [NEW], "tests/safety-guard.test.ts"]`
  - **Traceability:** `REQ-34-043`, `REQ-34-017`, `REQ-34-032`, `REQ-34-033` (`AC-43`, `AC-17`, `AC-32`, `AC-33`) · `SCENARIO-038`, `SCENARIO-017` · Gap `ARCH-GAP-11`, `V-P1-11`, `V-P1-12`, `V-P1-13`, `V-P2-07`, `V-P2-09`
  - **TDD RED Target:** Write `tests/phase-integrity-lock.test.ts` `[NEW]` asserting `checkPhaseIntegrityToolCall` (`P2` quote/subshell-aware shell lexer) blocks mutations on frozen tests, expanded `HARNESS_CONFIG_LOCK_PATTERNS` (ESLint/Biome/golangci/clippy/ast-grep/Stryker/`knip`/`.dependency-cruiser`/`.pi/skills/**`), and out-of-`ownsFiles` paths plus `|| true` / un-`pipefail`ed test pipes (`set -eo pipefail` accepted); `verifyPhaseIntegrityPostTurn` catches `python3`/`bun`/`patch` bypasses, newly created `conftest.py`, and `porcelain ⊈ allowedWriteFiles`; `rebaselinePhaseIntegrityLock` enforces `MAX_PHASE_REBASELINES = 2` + `seenBaselineDigests` cycle rejection; and `parseCollectedTestIds` places `--json` strictly last (`["vitest", "list", ...filters, "--json"]` — never overwriting `<file>`!), handles Jest AST/JSON, strips `pytest`/`go`/`cargo` summary noise, scans AST skip annotations, and promotes compile-RED AST baselines (`runtimeCount >= astCount`) on first compiling GREEN pass.
  - **TDD GREEN Implementation:** Implement `src/stages/implementation/phase-integrity-lock.ts` `[NEW]` and wire JSON-serialized `PreToolUse` checks into relative-import-free `src/child-guards/safety-guard.ts`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/phase-integrity-lock.test.ts tests/safety-guard.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.4`: Declaration-Only `SYMBOL_PATTERNS`, Uncached `deliverable.ts` Test Lister & Workspace Lockfile `bootstrap.ts`**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-0.5"]`
  - **ownsFiles:** `["src/build-runner/gates/deliverable.ts", "src/build-runner/gates/red-check.ts", "src/build-runner/conventions.ts", "src/setup/bootstrap.ts", "tests/polyglot-gates-go-red.test.ts" [NEW], "tests/red-oracle.test.ts", "tests/symbol-gate.test.ts", "tests/build-runner-deliverable-check.test.ts"]`
  - **Traceability:** `REQ-34-018` (`AC-18`) · `SCENARIO-018` (`BDD-34-018`) · Defects `D-31` residual (`src/setup/bootstrap.ts:26-138`), `D-37` (`src/build-runner/gates/deliverable.ts:657-663`), `V-P1-13`, `V-P2-01`, `V-P2-03` (`D-34..36` fixed in `v0.3.31..0.3.62`, regression-pinned)
  - **TDD RED Target:** Assert `import os` / `package main` alone fails `SYMBOL_PATTERNS` (`deliverable.ts:657-663`), `resolveTestListerArgv` (`deliverable.ts:325-346`) places `--json` strictly last and supports `bypassCache` (`:502-536`), `bootstrapDependencies` (`src/setup/bootstrap.ts:26-138`) scans monorepo workspaces with online fallback and logs `nerr.stderr`, and `D-34..36` Go/lexer regressions stay green.
  - **TDD GREEN Implementation:** Tighten `SYMBOL_PATTERNS` and test-lister argv/cache handling in `src/build-runner/gates/deliverable.ts`, pin `red-check.ts` / `conventions.ts`, and upgrade `src/setup/bootstrap.ts:26-138`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/polyglot-gates-go-red.test.ts tests/red-oracle.test.ts tests/symbol-gate.test.ts tests/build-runner-deliverable-check.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.3`: Wire Stage-9 Subsystems Into `src/stages/implementation/stage.ts`, Extend `red-snapshot.ts` & Update `KNOWN_PARTS`**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-1.4", "TASK-3.1", "TASK-3.2", "TASK-3.6", "TASK-3.7", "TASK-3.8"]`
  - **ownsFiles:** `["src/stages/implementation/red-snapshot.ts", "src/stages/implementation/stage.ts", "src/stages/implementation/gate-suite.ts", "src/stages/implementation/implementer-prompt.ts", "src/stages/implementation/phase-reentry.ts", "tests/implementation-source-surface.test.ts", "tests/red-snapshot-lock.test.ts" [NEW], "tests/hollow-assertion-guard.test.ts"]`
  - **Traceability:** `REQ-34-015`..`REQ-34-017`, `REQ-34-032`, `REQ-34-036`, `REQ-34-040`, `REQ-34-043` (`AC-15`..`AC-17`, `AC-32`, `AC-36`, `AC-40`, `AC-43`) · `SCENARIO-015`, `SCENARIO-016`, `SCENARIO-017`, `SCENARIO-031`, `SCENARIO-035`, `SCENARIO-038` · Defects `D-38` (`src/stages/implementation/red-snapshot.ts:37`), `V-P1-04`, `V-P1-07`
  - **TDD RED Target:** Assert `it("should validate input", () => {})` fails comment/title-stripped `assertionPresenceGaps`, `verifyRedSnapshotLock` + `verifyPhaseIntegrityPostTurn` revert tampered RED tests/configs, `stage.ts` & `gate-suite.ts` execute `Wave 0` DFT/lint synthesis + `writeTaskBrief` + `scanHarnessInvariants`, and `tests/implementation-source-surface.test.ts` pins all `35` `KNOWN_PARTS`.
  - **TDD GREEN Implementation:** Extend `src/stages/implementation/red-snapshot.ts` (`RedSnapshotLock` + `stripCodeComments`), wire `wave-scheduler.ts`, `phase-runner.ts`, `brief-sharder.ts`, `lint-synthesizer.ts`, `dft/contracts.ts`, `phase-integrity-lock.ts`, and `harness-invariants.ts` into `stage.ts`, `gate-suite.ts`, `implementer-prompt.ts`, and `phase-reentry.ts`, and update `KNOWN_PARTS` in `tests/implementation-source-surface.test.ts:20-64`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/red-snapshot-lock.test.ts tests/implementation-source-surface.test.ts tests/hollow-assertion-guard.test.ts tests/implementation-red-loop.test.ts && npx tsc --noEmit`

- [ ] **`TASK-3.5`: Split `src/prompts/*.ts` (Preserving `prompts.ts` Wrappers), Reconcile `35` Registered Agents (`register-agents.ts`), Update `SKILL.md` & Sync `0.4.98`**
  - **Phase:** `Phase 4 — Wave 3: Stage-9 House-Grammar TDD, Wave 0 Lint/DFT Spine, PhaseIntegrityLock, Polyglot Gates & 35-Agent Roster (P4)`
  - **Depends on:** `["TASK-3.3", "TASK-3.4"]`
  - **ownsFiles:** `["src/prompts.ts", "src/prompts/index.ts" [NEW], "src/prompts/upstream.ts" [NEW], "src/prompts/implementation.ts" [NEW], "src/prompts/verification.ts" [NEW], "src/prompts/ci.ts" [NEW], "src/agents/register-agents.ts", "src/stages/implementation/red-review-join.ts", "src/team/raci.ts", "agents/red-test-reviewer.md" [NEW], "agents/blind-verifier.md" [NEW], "agents/interrogator.md" [NEW], "agents/ci-doctor.md" [NEW], "agents/orchestrator.md", "agents/spec-writer.md", "agents/architecture-improver.md", "agents/prototype-runner.md", "agents/requirements-clarifier.md", "agents/architecture-designer.md", "agents/product-designer.md", "agents/ui-ux-designer.md", "agents/tdd-guide.md", "agents/judge.md", "agents/docs-executor.md", "agents/code-reviewer.md", "agents/lang/rust.md", "agents/qa-agent.md", "agents/build-cleaner.md", "agents/handoff-writer.md", "skills/super-dev/SKILL.md", "docs/usage.md", "src/version.ts", "package.json", "package-lock.json", "docs/ARCHITECTURE.md", "tests/agent-prompt-parity.test.ts" [NEW], "tests/register-agents.test.ts", "tests/prompt-control-contracts.test.ts", "tests/team-raci.test.ts", "tests/version.test.ts", "tests/arch-doc.test.ts"]`
  - **Traceability:** `REQ-34-019`, `REQ-34-034`, `REQ-34-035` (`AC-19`, `AC-34`, `AC-35`) · `SCENARIO-019` (`BDD-34-019`) · `PROMPT-01`..`PROMPT-11`, `V-P1-01`, `V-P1-04`, `V-P1-07`, `V-P1-08`, `V-P1-12`, `V-P2-10`
  - **TDD RED Target:** Write `tests/agent-prompt-parity.test.ts` `[NEW]` asserting `qa-agent.md`, `build-cleaner.md`, and `handoff-writer.md` are deleted; `red-test-reviewer.md` `[NEW]`, `blind-verifier.md` `[NEW]`, `interrogator.md` `[NEW]`, and `ci-doctor.md` `[NEW]` are registered (`35/35` in `REGISTERED_AGENTS`, `toBe(35)` in `tests/register-agents.test.ts:89`, preserving `READ_ONLY_TOOLS` without `bash` on `*-reviewer` and `## Reading discipline` in all `35` manifests); `src/prompts.ts` keeps `export function build*Prompt` wrappers (`0` `buildQaPrompt`, `0` `design?.docs as string[]`); and `skills/super-dev/SKILL.md` reflects `pi-subagents` delegation.
  - **TDD GREEN Implementation:** Delete the 3 dead manifests, add the 4 `[NEW]` manifests, split `src/prompts/{index,upstream,implementation,verification,ci}.ts` `[NEW]` with delegating `export function build*Prompt` wrappers in `src/prompts.ts`, wire `red-test-reviewer` in `src/agents/register-agents.ts` + `src/stages/implementation/red-review-join.ts`, update `src/team/raci.ts` + `SKILL.md` + `docs/usage.md`, bump SemVer to `0.4.98`, and run `npm run arch:doc`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/agent-prompt-parity.test.ts tests/register-agents.test.ts tests/prompt-control-contracts.test.ts tests/team-raci.test.ts tests/graph-edges.test.ts tests/docs-contracts.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

## Phase 5 — `Wave 4A`: 5-Layer Execution-Proved `Verify-DAG v2` & `P5` Non-Punishment (`P5`)

- [ ] **`TASK-4.1`: Budget-Independent `sensorTask` (`src/verification/sensors.ts` `[NEW]`) & Proof-Sensor Integration Suite**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-1.1", "TASK-2.4", "TASK-3.3"]`
  - **ownsFiles:** `["src/verification/sensors.ts" [NEW], "src/nodes.ts", "tests/verification-proof-sensors.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-020`, `REQ-34-032` (`AC-20`, `AC-32`) · `SCENARIO-020` (`BDD-34-020`) · Defect `D-04b` (`src/nodes.ts:252`)
  - **TDD RED Target:** Assert `sensorTask` (`buildGate`, `preMergeBuild`, `cleanup`, `mergeVerify`, `localCi`) executes when `LlmBudget.remaining() === 0`, `mintVerificationProof` preserves `P5` `CHECKER_DEGRADED` non-punishment while failing closed on deterministic `V0`/`V1.1`/`V3` failures, and `canReuseProof` enforces Case A & Case B (including normalized `.super-dev/invariants.json` `[NEW]` fingerprint invalidation).
  - **TDD GREEN Implementation:** Implement `src/verification/sensors.ts` `[NEW]` and decouple deterministic steps from `ctx.budget.check()` in `src/nodes.ts:252`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/verification-proof-sensors.test.ts tests/budget-atomic.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.2`: Unified Severity Triage (`reviewFindingHighSeverity`), `ownerStage` Duty Normalization & Scoped Re-Review**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-1.3", "TASK-2.2"]`
  - **ownsFiles:** `["src/helpers.ts", "src/review-findings.ts", "tests/helpers.test.ts", "tests/convergence-ledger-review-findings.test.ts"]`
  - **Traceability:** `REQ-34-021` (`AC-21`) · `SCENARIO-021` (`BDD-34-021`) · Defects `D-14` residual (`src/review-findings.ts:348`), `D-39` (`src/helpers.ts:402`)
  - **TDD RED Target:** Assert `severity: "P1"` / `"major"` / `"must-fix"` enters `fixNow` at `src/helpers.ts:402`, omitted `f.ownerStage` hashes `defaults.ownerStage` at `src/review-findings.ts:348`, and untouched-file cosmetic findings on Round `>= 2` defer cleanly.
  - **TDD GREEN Implementation:** Delegate `triageReviewFindings` (`src/helpers.ts:402`) to `reviewFindingHighSeverity`, pass stage default owner into `reviewFindingFingerprint` (`src/review-findings.ts:348`), and add Round `>= 2` diff-scope filtering.
  - **Verification Command:** `npx vitest run tests/helpers.test.ts tests/convergence-ledger-review-findings.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.3`: Discriminated, Allowlisted `shell: false` `/interrogate` Adversarial Verifier (`src/verification/interrogate.ts` `[NEW]`)**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-1.2", "TASK-3.5"]`
  - **ownsFiles:** `["src/verification/interrogate.ts" [NEW], "agents/adversarial-reviewer.md", "tests/interrogate-repro-gate.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-022`, `REQ-34-032` (`AC-22`, `AC-32`) · `SCENARIO-022` (`BDD-34-022`) · `HACK-02`, `V-P1-03`, `V-P1-12`
  - **TDD RED Target:** Assert `InterrogateFindingSchema` (`import { Type, type Static } from "typebox"`) discriminates `proofKind`, rejects non-allowlisted commands (`reproArgv: ["false"]` or shell metacharacters), executes allowlisted runners with `shell: false` + `sanitizeServiceEnv` requiring `expectedFailureSubstring`, and demotes unproved claims to advisory.
  - **TDD GREEN Implementation:** Implement `src/verification/interrogate.ts` `[NEW]` and update `agents/adversarial-reviewer.md` (preserving `## Reading discipline`).
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/interrogate-repro-gate.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.4`: Repo-Local `verify-<app>` Profile, Polyglot `lifecycle.ts` & `UiTestData`/`ApiTestData` Contract Fix**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-3.5"]`
  - **ownsFiles:** `["src/verification/verify-profile.ts" [NEW], "src/stages/lifecycle.ts", "src/render/schemas.ts", "tests/verify-profile-polyglot.test.ts" [NEW], "tests/lifecycle.test.ts"]`
  - **Traceability:** `REQ-34-023` (`AC-23`) · `SCENARIO-023` (`BDD-34-023`) · Defects `D-41b` (`src/render/schemas.ts:444-456`), `D-42` (`src/stages/lifecycle.ts:291-312,416-419`), `V-P2-03`
  - **TDD RED Target:** Assert FastAPI/Go/Rust repos bring up without `package.json` (gating Node fallbacks at `lifecycle.ts:416-419` while preserving `serviceCmdAllowed` + `sanitizeServiceEnv`), `.super-dev/verify-profile.json` `[NEW]` / `.pi/skills/verify-<app>/SKILL.md` `[NEW]` preserves `<specDir>/evidence/` `[NEW]` across cleanup, and `UiTestData`/`ApiTestData` accept `number | string` `flows`/`cases`.
  - **TDD GREEN Implementation:** Implement `src/verification/verify-profile.ts` `[NEW]`, add Python/Go/Rust detection in `src/stages/lifecycle.ts:291-312,416-419`, and widen `ApiTestData`/`UiTestData` + delete unused `TEMPLATES_DIR` in `src/render/schemas.ts:444-469`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/verify-profile-polyglot.test.ts tests/lifecycle.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.10`: `Verify-DAG v2` Part 1 — `V0` `DiffHygiene` (`expiresOn`), `V1` `MutationGate` (`mutmut` v2/v3) & `V2a` `holdout-cleanroom/` Blind Holdouts**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-1.2", "TASK-2.4", "TASK-3.3", "TASK-4.1"]`
  - **ownsFiles:** `["src/verification/diff-hygiene.ts" [NEW], "src/verification/mutation-gate.ts" [NEW], "src/verification/blind-holdout.ts" [NEW], "tests/mutation-and-blind-holdout.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-041`, `REQ-34-032`, `REQ-34-033` (`AC-41`, `AC-32`, `AC-33`) · `SCENARIO-036` (`BDD-34-036`) · `V-P1-11`, `V-P1-12`, `V-P2-07`, `V-P2-09`
  - **TDD RED Target:** Write `tests/mutation-and-blind-holdout.test.ts` `[NEW]` asserting `auditDiffHygiene` blocks unauthorized/expired `inlineExceptionPolicy.expiresOn` suppressions & commented-out code while permitting external-contract & `P8`/`P10` comments; `runDiffHunkMutationGate` handles `mutmut` v2 vs v3, omits Stryker `--coverageAnalysis perTest` on Vitest, and degrades missing/broken runners to `CHECKER_DEGRADED` (`P5`); and `runBlindHoldoutAndPbtGate` isolates `blind-verifier` inside `.super-dev/runs/<runId>/holdout-cleanroom/` `[NEW]` with `bash` hard-blocked and zero holdout source leak.
  - **TDD GREEN Implementation:** Implement `src/verification/{diff-hygiene,mutation-gate,blind-holdout}.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/mutation-and-blind-holdout.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.11`: `Verify-DAG v2` Part 2 — Outside-Worktree `/statechart` (`500`/`100k` Caps), `blast-radius`, `parity-benchmark` & `P2` `RubFake` Sieve**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-2.4", "TASK-4.1", "TASK-4.3"]`
  - **ownsFiles:** `["src/verification/statechart-gate.ts" [NEW], "src/verification/blast-radius-gate.ts" [NEW], "src/verification/parity-benchmark-gate.ts" [NEW], "src/verification/rubfake-sieve.ts" [NEW], "tests/statechart-blast-and-rubfake.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-042`, `REQ-34-032` (`AC-42`, `AC-32`) · `SCENARIO-037` (`BDD-34-037`) · `V-P1-11`, `V-P2-07`, `V-P2-09`
  - **TDD RED Target:** Write `tests/statechart-blast-and-rubfake.test.ts` `[NEW]` asserting `runStatechartAndStatefulModelGate` runs TLC/Lean4 in an outside-worktree temp dir with `500`/`100k` caps and `CHECKER_DEGRADED` (`P5`) fallback; `runBlastRadiusSafetyGate` requires executed `epistemicLevel: 4 | 5` scripts; `runParityAndBenchmarkGates` enforces same-engine `perChannelDelta <= 2`, `maxDiffPixelRatio <= 0.0005`, and `0` `>= 4x4` px diff clusters; and `applyRubFakeSieve` parses POSIX/Windows/GitHub `#L` citations (`P2`).
  - **TDD GREEN Implementation:** Implement `src/verification/{statechart-gate,blast-radius-gate,parity-benchmark-gate,rubfake-sieve}.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/statechart-blast-and-rubfake.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.12`: `Verify-DAG v2` Part 3 — `V0.2` Polyglot Anti-Cheat AST Gate & `V0.3` Framework/`F0`-Aware Production Entrypoint Reachability Gate**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-2.4", "TASK-2.5", "TASK-3.7", "TASK-4.1"]`
  - **ownsFiles:** `["src/verification/anti-cheat-ast.ts" [NEW], "src/verification/reachability-gate.ts" [NEW], "tests/anti-cheat-and-reachability.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-044`, `REQ-34-032` (`AC-44`, `AC-32`) · `SCENARIO-039` (`BDD-34-039`) · Gap `ARCH-GAP-11`, `V-P2-04`, `V-P2-07`
  - **TDD RED Target:** Write `tests/anti-cheat-and-reachability.test.ts` `[NEW]` asserting `runAntiCheatAstGate` blocks all 5 `AntiCheatRuleId` classes across TS/JS, Python, Go, and Rust, while `runEntrypointReachabilityGate` seeds roots with framework convention globs + `FoundationSpine.decouplingSeams[*].discoveryGlobs`, falls back to `"ast-import-bfs"` on `ENOENT` (`P5`), and rejects test-only orphaned production modules.
  - **TDD GREEN Implementation:** Implement `src/verification/{anti-cheat-ast,reachability-gate}.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/anti-cheat-and-reachability.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.5`: Wire `Verify-DAG v2` Into `src/stages/verify/*`, Delete Dead Verify Nodes, Fix `extension/escalation.ts` & Sync `0.4.99`**
  - **Phase:** `Phase 5 — Wave 4A: 5-Layer Execution-Proved Verify-DAG v2 & P5 Non-Punishment (P5)`
  - **Depends on:** `["TASK-3.8", "TASK-4.1", "TASK-4.2", "TASK-4.3", "TASK-4.4", "TASK-4.10", "TASK-4.11", "TASK-4.12"]`
  - **ownsFiles:** `["src/stages/verify/index.ts", "src/stages/verify/nodes.ts", "src/stages/verify/steps.ts", "src/stages/verify/evidence.ts", "src/stages/verify/boundary.ts", "src/extension/escalation.ts", "src/escalation.ts", "src/version.ts", "package.json", "package-lock.json", "docs/ARCHITECTURE.md", "tests/verify.test.ts", "tests/verify-loop-gating.test.ts", "tests/escalation.test.ts", "tests/extension-escalation.test.ts", "tests/version.test.ts", "tests/arch-doc.test.ts"]`
  - **Traceability:** `REQ-34-024`, `REQ-34-034`, `REQ-34-035`, `REQ-34-042` (`AC-24`, `AC-34`, `AC-35`, `AC-42`) · `SCENARIO-024`, `SCENARIO-037` · Defects `D-25` (`src/extension/escalation.ts:184-216`), `D-40` (`src/stages/verify/nodes.ts:172`), `D-44` (`src/stages/verify/steps.ts:463,529`, `nodes.ts:343`), `V-P1-04`, `V-P1-08`, `V-P1-11`
  - **TDD RED Target:** Assert `src/stages/verify/nodes.ts` clears `state.buildGate` per attempt, runs `V0..V5` with `MAX_PROBE_REFINEMENTS = 2` & `ThreeWayFaultRoute`, deletes dead `reviewLoopNode`/`reviewStageNode`/`integrationLoopNode`, checks `getConfig().escalation === "interactive"` in `src/extension/escalation.ts:188`, and persists `.pause-checkpoint.json` via `stateFileFor`.
  - **TDD GREEN Implementation:** Wire all `src/verification/*.ts` gates into `src/stages/verify/{index,nodes,steps,evidence,boundary}.ts`, delete the 3 dead verify exports, update `src/extension/escalation.ts` & `src/escalation.ts`, bump SemVer to `0.4.99`, and run `npm run arch:doc`.
  - **Verification Command:** `npx vitest run tests/verify.test.ts tests/verify-loop-gating.test.ts tests/escalation.test.ts tests/extension-escalation.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

## Phase 6 — `Wave 4B`: Proof-Carrying 5-Surface `local-ci` Engine, CAS Flight Recorder, CLI Subcommands & `eval-layer` (`P6`, `P7`)

- [ ] **`TASK-4.6`: Polymorphic 5-Surface Detector, `WebComposeAdapter` (`P2` Docker-NDJSON vs Podman-JSON) & `CliPty`/`LibraryPackage` Adapters**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying 5-Surface local-ci Engine, CAS Flight Recorder, CLI Subcommands & eval-layer (P6, P7)`
  - **Depends on:** `["TASK-2.4", "TASK-2.6", "TASK-4.1"]`
  - **ownsFiles:** `["src/ci/detect.ts" [NEW], "src/ci/web-compose-adapter.ts" [NEW], "src/ci/cli-and-library-adapters.ts" [NEW], "tests/local-ci-web-and-detect.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-025`, `REQ-34-026`, `REQ-34-032` (`AC-25`, `AC-26`, `AC-32`) · `SCENARIO-025` (`BDD-34-025`) · Gap `ARCH-GAP-6`, `RUL-34-02`, `V-P1-14`, `V-P2-07`, `V-P2-08`
  - **TDD RED Target:** Write `tests/local-ci-web-and-detect.test.ts` `[NEW]` asserting `detectAppSurfaces` composes `LocalCiAdapterPlan[]`, `LibraryPackageAdapter` emits `{ status: "NOT_APPLICABLE" }` on `bootAndDoctor` with `0` port probes, and `WebComposeAdapter` parses both Docker Compose NDJSON and Podman JSON-array `ps --format json` + `port` outputs, enforces `!override` `.super-dev/runs/<runId>/compose.ephemeral.yml` `[NEW]` + all 4 `--wait` traps + cross-OS `lsof`/`ss`/`netstat` ownership, and tears down via `down -v --remove-orphans -t 10`.
  - **TDD GREEN Implementation:** Implement `src/ci/{detect,web-compose-adapter,cli-and-library-adapters}.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/local-ci-web-and-detect.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.7`: `MobileEmulatorAdapter`, `DesktopNativeAdapter`, Proof-Carrying `local-ci` Orchestrator & `writers.ts` Close-Out Wiring**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying 5-Surface local-ci Engine, CAS Flight Recorder, CLI Subcommands & eval-layer (P6, P7)`
  - **Depends on:** `["TASK-3.2", "TASK-4.5", "TASK-4.6"]`
  - **ownsFiles:** `["src/ci/mobile-emulator-adapter.ts" [NEW], "src/ci/desktop-native-adapter.ts" [NEW], "src/ci/local-ci.ts" [NEW], "src/stages/writers.ts", "tests/local-ci-mobile-and-desktop.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-025`..`REQ-34-027`, `REQ-34-033` (`AC-25`..`AC-27`, `AC-33`) · `SCENARIO-025`, `SCENARIO-026` · Gap `ARCH-GAP-6`, `V-P1-10`, `V-P2-08`
  - **TDD RED Target:** Write `tests/local-ci-mobile-and-desktop.test.ts` `[NEW]` asserting Android `-read-only` 4-gate boot / iOS `simctl clone` + `bootstatus -b`, macOS non-prompting TCC + Mach IPC `kAXPressAction` + `screencapture -x -o -l` / Linux `xvfb-run` / Windows `FlaUI.UIA3`, `<untrusted-context source="local-ci-logs">` forensics (`Exit 4`), `OrphanReaper` lease registration + cross-OS `-pgid`/Job Object teardown, and `canReuseProof` Case A/B in `src/stages/writers.ts`.
  - **TDD GREEN Implementation:** Implement `src/ci/{mobile-emulator-adapter,desktop-native-adapter,local-ci}.ts` `[NEW]` and wire pre-merge verification + `S6` proof reuse into `src/stages/writers.ts`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/local-ci-mobile-and-desktop.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.9`: `/correct` Locked 2-Hit `RulePromoter` (`.rule-table.lock`) & `/no-prose` 3-Arm Blinded Ablation (`src/evolution/eval-layer/ablation.ts` `[NEW]`)**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying 5-Surface local-ci Engine, CAS Flight Recorder, CLI Subcommands & eval-layer (P6, P7)`
  - **Depends on:** `["TASK-3.6"]`
  - **ownsFiles:** `["src/lint/rule-promoter.ts" [NEW], "src/evolution/eval-layer/ablation.ts" [NEW], "tests/rule-promoter-and-ablation.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-037`, `REQ-34-030` (`AC-37`, `AC-30`) · `SCENARIO-032` (`BDD-34-032`) · Gap `ARCH-GAP-7`, `V-P1-09`, `V-P2-01`, `V-P2-09`
  - **TDD RED Target:** Write `tests/rule-promoter-and-ablation.test.ts` `[NEW]` asserting `promoteRecurringMistakeClass` acquires `{ pid, processStartEpochMs, ownerToken }` on `.rule-table.lock` `[NEW]`, bans `enforcerKind: "prose"` at `hitCount >= 2`, proves `verifiedOnPastMistake: true`, updates `.super-dev/rule-table.json` `[NEW]`, and prunes superseded `learned.json` `[NEW]` entries; and asserting `runNoProseAblation` records `crashedOrTimedOutReplicates` (intention-to-treat) and `judgeLengthCorrelation` on `AblationScorecard`.
  - **TDD GREEN Implementation:** Implement `src/lint/rule-promoter.ts` `[NEW]` and `src/evolution/eval-layer/ablation.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/rule-promoter-and-ablation.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.13`: `node:sqlite` (`{ timeout: 5_000 }`) `index.sqlite` Store, Pre-Purge Handle Close + `purgeFlightRecorderData`, `learned.json` Partitioner & Scrubbed Harvester**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying 5-Surface local-ci Engine, CAS Flight Recorder, CLI Subcommands & eval-layer (P6, P7)`
  - **Depends on:** `["TASK-1.1", "TASK-3.6", "TASK-4.1", "TASK-4.9"]`
  - **ownsFiles:** `["src/flight-recorder/span-recorder.ts" [NEW], "src/flight-recorder/sqlite-index.ts" [NEW], "src/flight-recorder/retention-archiver.ts" [NEW], "src/flight-recorder/inspect-and-harvest.ts" [NEW], "tests/flight-recorder-and-sqlite-index.test.ts" [NEW]]`
  - **Traceability:** `REQ-34-045`, `REQ-34-046`, `REQ-34-030`, `REQ-34-034` (`AC-45`, `AC-46`, `AC-30`, `AC-34`) · `SCENARIO-040` (`BDD-34-040`) · Gap `ARCH-GAP-12`, `RUL-34-06`, `V-P1-09`, `V-P2-02`
  - **TDD RED Target:** Write `tests/flight-recorder-and-sqlite-index.test.ts` `[NEW]` asserting `openFlightRecorderIndex` sets `{ timeout: 5_000 }` (`PRAGMA busy_timeout = 5000; PRAGMA synchronous = NORMAL;`) surviving concurrent in-process writers; `{ pid, processStartEpochMs, ownerToken }` locks never self-steal across sibling lanes; `purgeFlightRecorderData` closes in-process handles before `PRAGMA secure_delete = ON; ... wal_checkpoint(TRUNCATE); VACUUM; wal_checkpoint(TRUNCATE);` proving `walBytesAfterPurge === 0` across all 5 scopes; `syncPartitionedLearnedFacets` writes `learned.json` `[NEW]` + `global-learned.json` `[NEW]` preserving `containsCanary`; and `harvestFailedRunToEvalFixture` enforces `RefusedUnscrubbedRepoExport` before exporting to `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`.
  - **TDD GREEN Implementation:** Implement `src/flight-recorder/{span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]`.
  - **Verification Command (`[NEW]` suite):** `npx vitest run tests/flight-recorder-and-sqlite-index.test.ts && npx tsc --noEmit`

- [ ] **`TASK-4.8`: Live Backend Span Wiring (`telemetry-guard.ts` `[NEW]`), Synchronous `ParsedSuperDevCommand` CLI Router, `eval-layer/postmortem-replay.ts` `[NEW]`, `tsconfig.build.json` `[NEW]` & `0.5.1` Rollover**
  - **Phase:** `Phase 6 — Wave 4B: Proof-Carrying 5-Surface local-ci Engine, CAS Flight Recorder, CLI Subcommands & eval-layer (P6, P7)`
  - **Depends on:** `["TASK-4.5", "TASK-4.7", "TASK-4.9", "TASK-4.13"]`
  - **ownsFiles:** `["src/child-guards/telemetry-guard.ts" [NEW], "src/evolution/eval-layer/postmortem-replay.ts" [NEW], "src/evolution/eval-layer/fixtures/postmortems.json" [NEW], "src/evolution/eval-layer/index.ts", "src/evolution/sigma-bands.ts", "src/agents/delegation-backend.ts", "src/agents/pi-agent-core-backend.ts", "src/agents/agent-runtime/thinking.ts", "src/workflow/usage-accounting.ts", "src/workflow.ts", "src/nodes.ts", "src/render/cleanup.ts", "src/render/reflection.ts", "src/render/learned.ts", "src/render/super-dev-dir.ts", "src/extension/tool-args.ts", "src/extension.ts", "tsconfig.build.json" [NEW], "package.json", "package-lock.json", "src/version.ts", "docs/ARCHITECTURE.md", "tests/govern-telemetry-and-evals.test.ts" [NEW], "tests/eval-layer.test.ts", "tests/structure.test.ts", "tests/self-improving.test.ts", "tests/version.test.ts", "tests/arch-doc.test.ts"]`
  - **Traceability:** `REQ-34-030`, `REQ-34-034`, `REQ-34-035`, `REQ-34-037`, `REQ-34-045` (`AC-30`, `AC-34`, `AC-35`, `AC-37`, `AC-45`) · `SCENARIO-029`, `SCENARIO-030`, `SCENARIO-032`, `SCENARIO-040` · Defects `D-27b`, `D-43a`, `D-43b` residuals (`src/render/cleanup.ts:65-123`), `V-P1-01`, `V-P1-02`, `V-P1-04`, `V-P1-06`, `V-P1-08`, `V-P2-01`, `V-P2-08`, `V-P3-02`
  - **TDD RED Target:** Assert `delegation-backend.ts` + relative-import-free `telemetry-guard.ts` `[NEW]`, `pi-agent-core-backend.ts`, `workflow.ts`, and `nodes.ts` stream 4-layer OTel spans; `parseSuperDevSubcommand` (`src/extension/tool-args.ts`) routes `inspect`, `insights`, `logs mode`, `logs purge`, `resume`, and `eval no-prose` synchronously in `src/extension.ts` with `0` LLM calls (exit `64` on invalid flags); `updateStats(runDir)` (`src/render/cleanup.ts:65-123`) removes `entry.gate?.pass === false` retry undercounting; `reflection.ts` invokes `promoteRecurringMistakeClass`; `learned.ts` reads `<repoSlug>` `learned.json` `[NEW]` preserving `containsCanary` (`:49-59`); `postmortem-replay.ts` `[NEW]` passes all fixtures; `npx tsc -p tsconfig.build.json` (`"allowImportingTsExtensions": false, "rewriteRelativeImportExtensions": true, "rootDir": "./src"`) emits `./dist` with `0` `TS5096` errors; and SemVer rolls over cleanly from `0.4.99` to **`0.5.1`**.
  - **TDD GREEN Implementation:** Implement `src/child-guards/telemetry-guard.ts` `[NEW]`, `src/evolution/eval-layer/postmortem-replay.ts` `[NEW]`, `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`, and `tsconfig.build.json` `[NEW]`; wire spans, `ParsedSuperDevCommand`, `cleanup.ts`, `reflection.ts`, `learned.ts`, and `eval:no-prose`; bump `src/version.ts` + `package.json` + `package-lock.json` + `tests/version.test.ts` to `0.5.1` and run `npm run arch:doc`.
  - **Verification Command (`[NEW]` + existing suites):** `npx vitest run tests/govern-telemetry-and-evals.test.ts tests/eval-layer.test.ts tests/structure.test.ts tests/self-improving.test.ts tests/safety-guard.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc -p tsconfig.build.json && npx tsc --noEmit && npm test`

---

## Summary Coverage Audit (`37` Atomic Tasks Across `5` Waves / `7` Phases)

| Metric | Target | Covered in `08-task-list.md` |
|---|---:|---:|
| Delivery Waves / Phases | `5` Waves (`7` Phases) | `Wave 0` (`0.4.94`) .. `Wave 4A` (`0.4.99`) -> `Wave 4B` (`0.5.1`) |
| Canonical `[NEW]` `src/**/*.ts` Modules | `59` | `59 / 59` (`100%`, `0` duplicate `[NEW]` tags, `0` unwired islands) |
| Canonical `[NEW]` `tests/*.test.ts` Suites | `30` | `30 / 30` (`100%` parity with `07-implementation-plan.md`) |
| Functional & Non-Functional Requirements (`REQ-34-001`..`046`) | `46` | `46 / 46` (`100%`) |
| Acceptance Criteria (`AC-01`..`AC-46`) | `46` | `46 / 46` (`100%`) |
| Executable BDD Scenarios (`SCENARIO-001`..`041` / `BDD-34-001`..`041`) | `41` | `41 / 41` (`100%`, `<= 8` per phase: `[5, 3, 6, 5, 8, 8, 6]`) |
| Task-to-TypeScript Import Closure & Acyclicity | `0` cycles / `0` forward imports | `0` cycles, `0` cross-wave forward imports, `0` missing `Depends on` edges |
| Intra-Phase `ownsFiles` Overlap | `0` conflicts | `0` conflicts (`ownsFiles(A) ∩ ownsFiles(B) = ∅` across all pairs in every phase) |
