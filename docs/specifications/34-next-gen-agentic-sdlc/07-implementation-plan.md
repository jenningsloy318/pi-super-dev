# Implementation Plan — Next-Generation Agentic SDLC Remediation & Architecture Evolution (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `07-implementation-plan.md`
- **Date:** `2026-12-09`
- **Authoritative Technical Design:** `docs/specifications/34-next-gen-agentic-sdlc/06-specification.md`
- **Companion Atomic Tasks:** `docs/specifications/34-next-gen-agentic-sdlc/08-task-list.md` (`TASK-0.1` .. `TASK-4.13`, `37` tasks)
- **Entry Condition:** Repository `HEAD` at `v0.2.9` (`b9fdb93`); `npx tsc --noEmit` clean (`0` errors); `155/156` baseline Vitest files passing (`tests/verification-fix-commit.test.ts` restored in `TASK-0.5` as the very first Wave 0 baseline check).
- **Exit Condition:** All 5 Delivery Waves (`Wave 0` .. `Wave 4`, structured into **7 independently shippable phases** with `[5, 3, 6, 5, 8, 8, 6] = 41` scenarios — every phase `<= 8`) landed; `41/41` BDD scenarios (`SCENARIO-001` .. `SCENARIO-041`) and `46/46` acceptance criteria (`AC-01` .. `AC-46`) verified green; `0` process-global mutable run singletons; `0` dead agent manifests; `src/version.ts`, `package.json`, `package-lock.json`, and `docs/ARCHITECTURE.md` synchronized at each wave commit.

> **Spec 33 Grounding Rule:** Every path without `[NEW]` in this plan is a verified file in `HEAD` (`v0.2.9`, `b9fdb93`). Every proposed file or directory introduced by Spec 34 carries an explicit `[NEW]` marker.

---

## 1. Macro Wave Dependency DAG & Parallelism Topology

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Wave 0: P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)                          │
│   Parallel Lanes: [TASK-0.1 Input Guard] ‖ [TASK-0.2 StageOutcome]                     │
│                   ‖ [TASK-0.3 Empty-Array Control] ‖ [TASK-0.4 ReplanAbort & Stream]   │
│                   ‖ [TASK-0.5 Bookkeeping, Pure .env & Baseline Test Fix]              │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ (Barrier 0: 156/156 existing suites + Wave 0 RED/GREEN pass)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Wave 1: RunContext Isolation, Unified ConvergenceEngine & GitCheckpointLedger (P1, P7) │
│   Step 1A (Contract Lock): [TASK-1.1 RunContext & Parallel/Signal/Runlog Hygiene]      │
│          ├──► [TASK-1.2 Sandbox/Subprocess Parity (source-read-only + pi-spawn)]       │
│          ├──► [TASK-1.3 Unified 5-Pattern ConvergenceEngine + 2-Strike Premise Check]  │
│          └──► [TASK-1.4 GitCheckpointLedger Atomic Replan Rollback & Owner Routing]    │
└─────────────────────┬─────────────────────────────────────────────┬────────────────────┘
                      │ (Barrier 1: Clean RunContext + Replan)      │
                      ▼                                             ▼
┌─────────────────────────────────────────────┐ ┌────────────────────────────────────────┐
│ Wave 2A & 2B: 6-Stage SOTA Spine, KV-Cache, │ │ Wave 3: Wave-0 DFT Spine, Sharded TDD, │
│   Router, Grounding, Deltas & FeatureDAG    │ │         RED Lock, Gates & Prompts (P4) │
│  Sub-Wave 2A (Phase 3A):                    │ │  [TASK-3.1 WaveScheduler & Disjoint]   │
│   [TASK-2.1 3-Tier PlaybookRouter & Slug]   │ │  [TASK-3.2 BriefSharder & Fencing]     │
│   [TASK-2.2 EscalateTier & Spec Fast-Fwd]   │ │  [TASK-3.3 RedSnapshotLock & Assert]   │
│   [TASK-2.5 SpecSpine, ContextPack & Cache] │ │  [TASK-3.4 Polyglot/Go & Bootstrap]    │
│   [TASK-2.7 Continuity Engine & Tombstones] │ │  [TASK-3.5 Agent & Prompt Cleanup]     │
│  Sub-Wave 2B (Phase 3B):                    │ │  [TASK-3.6 Wave 0 Lint & Invariants]   │
│   [TASK-2.3 Grounding-First & Knowledge Fix]│ │  [TASK-3.7 Day-1 5-Surface DFT Spine]  │
│   [TASK-2.4 DeltaSpec & RulingsLedger]      │ │  [TASK-3.8 PhaseIntegrityLock & Inv]   │
│   [TASK-2.6 FeatureDAG, Gov & MergeRefinery]│ │                                        │
└─────────────────────┬───────────────────────┘ └───────────────────┬────────────────────┘
                      │ (Note: Wave 2A/2B and Wave 3.3/3.4/3.6/3.7/ │
                      │  3.8 touch disjoint files and can run in    │
                      │  parallel; TASK-3.2/3.5 sequence after 2.3) │
                      └──────────────────────┬──────────────────────┘
                                             ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Wave 4: Risk-Adaptive Verify-DAG v2, 5-Surface local-ci Engine & Govern/Evals (P5-P7)  │
│   Sub-Wave 4A (Verify-DAG v2 — P5, Phase 5):                                           │
│     [TASK-4.1 SensorGateResult & VerificationProof v2] ‖ [TASK-4.2 Triage & Duty]      │
│     ‖ [TASK-4.3 /interrogate Repro Gate] ‖ [TASK-4.4 verify-<app> & Polyglot Lifecycle]│
│     ‖ [TASK-4.10 DiffHygiene, DiffHunk Mutation & Blind Holdouts/EARS-PBT]             │
│     ‖ [TASK-4.11 Statechart, BlastRadius, Parity/Benchmark & RubFake Sieve]            │
│     ‖ [TASK-4.12 Anti-Cheat AST & Production Entrypoint Reachability]                  │
│     ──► [TASK-4.5 Live Stage 10 Judge, 3-Way Fault Router & Escalation Checkpoint]     │
│   Sub-Wave 4B (Polymorphic 5-Surface Local CI, CAS Flight Recorder & Govern/Evals — P6, P7):│
│     [TASK-4.6 Surface Detector, WebCompose & CLI/Lib] ──► [TASK-4.7 Mobile, Desktop & LCI]│
│     ‖ [TASK-4.8 Govern Telemetry, Single-Run Stats, Locked learned.md & Evals]         │
│     ‖ [TASK-4.9 /correct 2-Hit Rule Promoter & /no-prose Blinded Ablation]             │
│     ‖ [TASK-4.13 Zero-Dep CAS Flight Recorder, node:sqlite Index & Eval Harvester]     │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Detailed Wave & Phase Specifications

To satisfy `phaseIndependenceErrors` and `phaseTestDeliverableErrors` in `src/doc-validators.ts:276-337` (`<= 8` mapped scenarios per phase and mandatory `requireScenarios` contracts), the 5 Waves map to **7 independently landable phases** (`Wave 0`, `Wave 1`, `Wave 2A`, `Wave 2B`, `Wave 3`, `Wave 4A`, `Wave 4B`) with scenario distribution `[5, 3, 6, 5, 8, 8, 6] = 41` scenarios (every phase `<= 8`).

---

### Phase 1 — `Wave 0`: P0 Stop-Bleeding & Hermetic Baseline Restoration (`P1`)

- **Goal:** Eliminate the 9 highest-frequency production failure mechanisms causing immediate `0`-turn crashes, silent error/schema swallowing, false re-prompts on `[]`, mid-loop replan aborts, `.run-lock`/`.env` leaks, and the `1/156` baseline test failure.
- **Pillar & Defects Remediated:** `P1` · `D-01`..`D-03`, `D-04a`, `D-05`..`D-09`.
- **Requirements & ACs:** `REQ-34-001`..`REQ-34-005`, `REQ-34-032`, `REQ-34-034` · `AC-01`..`AC-05`, `AC-32`, `AC-34`.
- **Scenario refs:** `SCENARIO-001`, `SCENARIO-002`, `SCENARIO-003`, `SCENARIO-004`, `SCENARIO-005` (`5` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-0.1`, `TASK-0.2`, `TASK-0.3`, `TASK-0.4`, `TASK-0.5` (all 5 touch disjoint primary modules and execute in parallel once `StageOutcome` types land in `src/types.ts`).
- **Key Modified / Created Files:**
  - Modify: `src/types.ts`, `src/extension.ts`, `src/session-agent.ts`, `src/workflow.ts`, `src/nodes.ts`, `src/render/render.ts`, `src/control.ts`, `src/pi-spawn.ts`, `src/stages/artifact-convergence.ts`, `src/stages/spec-convergence.ts`, `src/setup.ts`, `src/helpers.ts`, `src/tracking.ts`, `tests/verification-fix-commit.test.ts`.
  - Create: `tests/wave0-stop-bleeding.test.ts` `[NEW]`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-001", "SCENARIO-002", "SCENARIO-003", "SCENARIO-004", "SCENARIO-005"]`
- `requireFiles`: `["tests/wave0-stop-bleeding.test.ts"]` (`[NEW]`)
- `requireContains`:
  - `{ file: "src/workflow.ts", pattern: "ReplanAbort" }`
  - `{ file: "src/control.ts", pattern: "CANONICAL_EMPTY_ARRAY_OK_KEYS" }`
  - `{ file: "src/helpers.ts", pattern: "CANONICAL_BOOKKEEPING_PATTERNS" }`
- `requireNotContains`:
  - `{ file: "src/workflow.ts", pattern: "includes\\(\"REPLAN at round cap\"\\)" }`
  - `{ file: "src/nodes.ts", pattern: "return result\\.control \\?\\? \\{\\}" }`
- **Wave 0 Gate Command (targets `[NEW]` Wave 0 suite + existing suites):** `GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_SYSTEM=/dev/null npx vitest run tests/verification-fix-commit.test.ts tests/wave0-stop-bleeding.test.ts && npx tsc --noEmit && npx vitest run`

---

### Phase 2 — `Wave 1`: `RunContext`, Unified `ConvergenceEngine` & `GitCheckpointLedger` (`P1`, `P7`)

- **Goal:** Eliminate all 7 process-global mutable singletons via `RunContext`, unify the 4 diverging convergence loops onto a 5-pattern `ConvergenceEngine` with 2-strike `Attack the Premise` + fresh-subagent model escalation, enforce `source-read-only` pre-dirty restoration + `realpathSync` + `pi-spawn.ts` safety/schema parity, and guarantee atomic 4-state git worktree archival (`committed`, `staged`, `unstaged` tracked, and `untracked` `.tar.zst` + combined `.patch`, `fsyncSync`-verified and CAS-snapshotted) before `git reset --hard <preStageHeadOid>` on upward replans.
- **Pillars & Defects Remediated:** `P1`, `P7` · `D-10`..`D-26`, `D-27a`, `D-41a` (safety/schema), `GAP-8`, `ARCH-GAP-1`..`ARCH-GAP-3`.
- **Requirements & ACs:** `REQ-34-001`, `REQ-34-003`, `REQ-34-005`..`REQ-34-006`, `REQ-34-028`..`REQ-34-029`, `REQ-34-033`..`REQ-34-034` · `AC-06`, `AC-28`, `AC-29`, `AC-33`, `AC-34`.
- **Scenario refs:** `SCENARIO-006`, `SCENARIO-027`, `SCENARIO-028` (`3` scenarios).
- **Tasks (`08-task-list.md`):** `TASK-1.1` (Contract lock) -> (`TASK-1.2` ‖ `TASK-1.3` ‖ `TASK-1.4`).
- **Key Modified / Created Files:**
  - Create: `src/context/run-context.ts` `[NEW]`, `src/safety-extension-entry.ts` `[NEW]`, `src/convergence/engine.ts` `[NEW]`, `src/replan/git-checkpoint-ledger.ts` `[NEW]`, `tests/run-context-isolation.test.ts` `[NEW]`, `tests/convergence-engine.test.ts` `[NEW]`, `tests/git-checkpoint-ledger.test.ts` `[NEW]`.
  - Modify: `src/workflow.ts`, `src/nodes.ts`, `src/safety.ts`, `src/pi-spawn.ts`, `src/session-agent.ts`, `src/stages/judge.ts`, `src/stages/artifact-convergence.ts`, `src/stages/spec-convergence.ts`, `src/stages/implementation.ts`, `src/replan/replan.ts`, `src/replan/owners.ts`, `src/replan/lead.ts`, `src/runlog.ts`, `src/pipeline.ts`, `src/render/template-engine.ts`, `src/team/messages.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-006", "SCENARIO-027", "SCENARIO-028"]`
- `requireFiles`: `["src/context/run-context.ts", "src/convergence/engine.ts", "src/replan/git-checkpoint-ledger.ts", "tests/run-context-isolation.test.ts", "tests/convergence-engine.test.ts", "tests/git-checkpoint-ledger.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/convergence/engine.ts", pattern: "period-2-3-oscillation" }` (`[NEW]`)
  - `{ file: "src/replan/git-checkpoint-ledger.ts", pattern: "committedPatchRelPath" }` (`[NEW]`)
  - `{ file: "src/safety.ts", pattern: "realpathSync" }`
- `requireNotContains`:
  - `{ file: "src/stages/judge.ts", pattern: "let runCalls = 0" }`
- **Wave 1 Gate Command (includes `[NEW]` suites):** `npx vitest run tests/run-context-isolation.test.ts tests/convergence-engine.test.ts tests/git-checkpoint-ledger.test.ts tests/replan-restart.test.ts tests/replan-owners.test.ts tests/source-readonly-boundary.test.ts tests/safety.test.ts tests/runlog-invariants.test.ts && npx tsc --noEmit`

---

### Phase 3A — `Wave 2A`: 6-Stage SOTA Topology (`S1..S6`), `SpecSpine`, 4-Layer KV-Cache & 3-Tier Playbook Router (`P2`, `P3`)

- **Goal:** Collapse the 18-stage prose waterfall into 6 orthogonal macro-stages (`S1..S6`) backed by explore-once `RepoContextPack` + `TestabilityAudit` (`src/grounding/context-pack.ts` `[NEW]`), single-source `SpecSpine` + strictly discriminated 9-section `SpinePatchOperationSchema` (`AssertFullSpinePatchCoverage`, `ConflictingSpinePatchError`, `UnknownTargetIdError`) + `0`-token `analyzeSpecSpine` (`src/specs/spec-spine.ts` `[NEW]`), 4-Layer `PrefixCachePromptLayout` (`"Mask, Don't Remove"` sorted tools + zero mid-prompt timestamps in `src/prompts/cache-layout.ts` `[NEW]`), and the Multi-Iteration Continuity Engine (`src/continuity/repo-map-cache.ts` `[NEW]` keying AST/symbol graphs by `(relPath, gitBlobSha)` in `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` `[NEW]`, `src/continuity/invariants-ledger.ts` `[NEW]` tracking `syncCommit` `DecisionTombstoneInvariant` entries in `.super-dev/invariants.json` `[NEW]` — a committed repo invariant file when opted in, unlike ephemeral `.super-dev/runs/` `[NEW]` — and `src/continuity/feature-map-upkeep.ts` `[NEW]` keeping `.pi/skills/verify-<app>/features/*.md` `[NEW]` regression journeys synced across Iteration `1..N`), while cutting bugfix/small-refactor ceremony by `>= 70%` via `ComplexityTier` (`fast-fix` | `lite-feature` | `full-sdlc`), dynamic `escalateTier` promotion, and committed-spec fast-forward.
- **Pillars & Defects Remediated:** `P2`, `P3`, `P7` · `D-17` (`escalateTier`), `D-30`, `D-32`, `GAP-1`..`GAP-4`, `ARCH-GAP-1`, `ARCH-GAP-8`, `ARCH-GAP-12` (multi-iteration continuity).
- **Requirements & ACs:** `REQ-34-007`..`REQ-34-010`, `REQ-34-031`, `REQ-34-032`, `REQ-34-038`, `REQ-34-046` · `AC-07`..`AC-10`, `AC-31`, `AC-32`, `AC-38`, `AC-46`.
- **Scenario refs:** `SCENARIO-007`, `SCENARIO-008`, `SCENARIO-009`, `SCENARIO-010`, `SCENARIO-033`, `SCENARIO-041` (`6` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-2.1` -> `TASK-2.2` ‖ `TASK-2.5` ‖ `TASK-2.7`.
- **Key Modified / Created Files:**
  - Create: `src/router/playbook-router.ts` `[NEW]`, `src/grounding/context-pack.ts` `[NEW]`, `src/specs/spec-spine.ts` `[NEW]`, `src/prompts/cache-layout.ts` `[NEW]`, `src/continuity/repo-map-cache.ts` `[NEW]`, `src/continuity/invariants-ledger.ts` `[NEW]`, `src/continuity/feature-map-upkeep.ts` `[NEW]`, `.super-dev/invariants.json` `[NEW]` (committed repo invariant ledger when opted in), `tests/playbook-router.test.ts` `[NEW]`, `tests/tier-escalation-and-fastforward.test.ts` `[NEW]`, `tests/spec-spine-and-cache-layout.test.ts` `[NEW]`, `tests/multi-iteration-continuity.test.ts` `[NEW]`.
  - Modify: `src/stages/index.ts`, `src/stages/setup.ts`, `src/stages/writers.ts`, `src/setup.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-007", "SCENARIO-008", "SCENARIO-009", "SCENARIO-010", "SCENARIO-033", "SCENARIO-041"]`
- `requireFiles`: `["src/router/playbook-router.ts", "src/grounding/context-pack.ts", "src/specs/spec-spine.ts", "src/prompts/cache-layout.ts", "src/continuity/repo-map-cache.ts", "src/continuity/invariants-ledger.ts", "src/continuity/feature-map-upkeep.ts", "tests/playbook-router.test.ts", "tests/tier-escalation-and-fastforward.test.ts", "tests/spec-spine-and-cache-layout.test.ts", "tests/multi-iteration-continuity.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/router/playbook-router.ts", pattern: "fast-fix" }` (`[NEW]`)
  - `{ file: "src/specs/spec-spine.ts", pattern: "analyzeSpecSpine" }` (`[NEW]`)
  - `{ file: "src/prompts/cache-layout.ts", pattern: "PrefixCachePromptLayout" }` (`[NEW]`)
  - `{ file: "src/continuity/invariants-ledger.ts", pattern: "DecisionTombstoneInvariant" }` (`[NEW]`)
- **Wave 2A Gate Command (includes `[NEW]` suites):** `npx vitest run tests/playbook-router.test.ts tests/tier-escalation-and-fastforward.test.ts tests/spec-spine-and-cache-layout.test.ts tests/multi-iteration-continuity.test.ts tests/classify-stage.test.ts tests/setup.test.ts && npx tsc --noEmit`

---

### Phase 3B — `Wave 2B`: Grounding-First Graph, Dual-Tree `DeltaSpec` & Early Multi-Feature `FeatureDAG` + `MergeRefinery` (`P2`, `P3`)

- **Goal:** Execute `ground` + `debug` *before* `research`/`design`/`spec`, repair `.knowledge.json` `"assessment"` and `design.docPath` wiring, resolve `openQuestions` via HITL Q&A or `RulingsLedger`, archive `DeltaSpec` changes into `docs/specs/<domain>/spec.md` `[NEW]`, and decompose multi-capability epics right after grounding into `FoundationSpine F0` + validated `FeatureDAG` (`G1..G6`) + `HostResourceGovernor` + Bors-style Batch-then-Bisect `MergeRefinery` with `faultScope: "lane-local"` replan isolation (`src/dag/{feature-dag,resource-governor,merge-refinery}.ts` `[NEW]`).
- **Pillars & Defects Remediated:** `P2`, `P3` · `D-28`..`D-29`, `D-33`, `GAP-2`..`GAP-7`, `ARCH-GAP-9`.
- **Requirements & ACs:** `REQ-34-011`..`REQ-34-014`, `REQ-34-034`, `REQ-34-039` · `AC-11`..`AC-14`, `AC-34`, `AC-39`.
- **Scenario refs:** `SCENARIO-011`, `SCENARIO-012`, `SCENARIO-013`, `SCENARIO-014`, `SCENARIO-034` (`5` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-2.3` ‖ `TASK-2.4` ‖ `TASK-2.6`.
- **Key Modified / Created Files:**
  - Create: `src/grounding/repo-grounder.ts` `[NEW]`, `src/specs/delta-spec.ts` `[NEW]`, `src/dag/feature-dag.ts` `[NEW]`, `src/dag/resource-governor.ts` `[NEW]`, `src/dag/merge-refinery.ts` `[NEW]`, `tests/grounding-and-knowledge.test.ts` `[NEW]`, `tests/delta-spec-archive.test.ts` `[NEW]`, `tests/feature-dag-and-refinery.test.ts` `[NEW]`.
  - Modify: `src/render/knowledge.ts`, `src/render/schemas.ts`, `src/prompts.ts`, `src/doc-validators.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-011", "SCENARIO-012", "SCENARIO-013", "SCENARIO-014", "SCENARIO-034"]`
- `requireFiles`: `["src/grounding/repo-grounder.ts", "src/specs/delta-spec.ts", "src/dag/feature-dag.ts", "src/dag/resource-governor.ts", "src/dag/merge-refinery.ts", "tests/grounding-and-knowledge.test.ts", "tests/delta-spec-archive.test.ts", "tests/feature-dag-and-refinery.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/render/knowledge.ts", pattern: "stage: \"assessment\"" }`
  - `{ file: "src/specs/delta-spec.ts", pattern: "applyDeltaSpecsToLivingTree" }` (`[NEW]`)
  - `{ file: "src/dag/feature-dag.ts", pattern: "validateFeatureDag" }` (`[NEW]`)
  - `{ file: "src/dag/merge-refinery.ts", pattern: "MergeRefinery" }` (`[NEW]`)
- `requireNotContains`:
  - `{ file: "src/render/knowledge.ts", pattern: "stage: \"code-assessment\"" }`
  - `{ file: "src/prompts.ts", pattern: "design\\?\\.docs as string\\[\\]" }`
- **Wave 2B Gate Command (includes `[NEW]` suites):** `npx vitest run tests/grounding-and-knowledge.test.ts tests/delta-spec-archive.test.ts tests/feature-dag-and-refinery.test.ts tests/spec-grounding.test.ts tests/doc-validators.test.ts && npx tsc --noEmit`

---

### Phase 4 — `Wave 3`: Wave-0 Sharded TDD, `RedSnapshotLock`, Polyglot Gates & Prompt Cleanup (`P4`)

- **Goal:** Decompose `src/stages/implementation.ts` (2,511 LOC) and `src/prompts.ts` (630 LOC), enforce single-threaded `Wave 0` Testability & Contract Spine locks (`src/dft/contracts.ts` `[NEW]`: Functional Core, `ProviderSeams`, `DualAdapterPortSpec` `Prod* + Fake*` shared `*.contract.test.*`, triple-gated `TestControlPlaneSpec` with Anti-Shortcut Law + prod-404 probe, and Day-1 5-surface hooks) + target-repo `Wave 0` lint synthesis with mutation-fail proof (`src/implementation/lint-synthesizer.ts` `[NEW]`) + self-hosting harness invariants (`src/lint/harness-invariants.ts` `[NEW]`) + pairwise disjoint `ownsFiles` parallel wave sub-worktrees, shard context into `task-N-brief.md` `[NEW]` with `<untrusted-context>` fences, enforce real-time `PreToolUse` `PhaseIntegrityLock` + Judge/HITL-approved `rebaselinePhaseIntegrityLock` (`IntegrityBaselineRevision` reconciling `testDefects` with inventory monotonicity) + harness-config freeze + pipefail shell guard + `verifyTestInventorySuperset` (`src/implementation/phase-integrity-lock.ts` `[NEW]`) alongside SHA-256 `RedSnapshotLock` + comment-stripped `assertionPresenceGaps`, fix root-Go package `runRedCheck` + greenfield struct/method diagnostics + string-safe comment stripping + lockfile-hashed monorepo bootstrap, retire the 3 dead agent manifests, and eliminate all 11 `PROMPT-01..11` contradictions.
- **Pillar & Defects Remediated:** `P4` · `D-31`, `D-34`..`D-38`, `D-41a` (`<untrusted-context>`), `GAP-5`, `ARCH-GAP-7` (`Wave 0` lint synthesis & harness invariants), `ARCH-GAP-10` (Day-1 5-surface DFT & `Wave 0` Testability Spine), `ARCH-GAP-11` (`PreToolUse` `PhaseIntegrityLock`, Judge-approved `rebaselinePhaseIntegrityLock`, harness-config freeze, pipefail guard & test-inventory monotonicity), `PROMPT-01`..`PROMPT-11`, `HACK-01`..`HACK-04`.
- **Requirements & ACs:** `REQ-34-015`..`REQ-34-019`, `REQ-34-032`..`REQ-34-034`, `REQ-34-036`, `REQ-34-040`, `REQ-34-043` · `AC-15`..`AC-19`, `AC-32`..`AC-34`, `AC-36`, `AC-40`, `AC-43`.
- **Scenario refs:** `SCENARIO-015`, `SCENARIO-016`, `SCENARIO-017`, `SCENARIO-018`, `SCENARIO-019`, `SCENARIO-031`, `SCENARIO-035`, `SCENARIO-038` (`8` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-3.1` ‖ `TASK-3.2` ‖ `TASK-3.3` ‖ `TASK-3.4` ‖ `TASK-3.6` ‖ `TASK-3.7` ‖ `TASK-3.8` -> `TASK-3.5`.
- **Key Modified / Created / Deleted Files:**
  - Create: `src/implementation/wave-scheduler.ts` `[NEW]`, `src/implementation/brief-sharder.ts` `[NEW]`, `src/implementation/red-lock.ts` `[NEW]`, `src/implementation/phase-integrity-lock.ts` `[NEW]`, `src/implementation/phase-runner.ts` `[NEW]`, `src/implementation/lint-synthesizer.ts` `[NEW]`, `src/lint/harness-invariants.ts` `[NEW]`, `src/dft/contracts.ts` `[NEW]`, `src/prompts/index.ts` `[NEW]`, `src/prompts/kernel.ts` `[NEW]`, `src/prompts/upstream.ts` `[NEW]`, `src/prompts/implementation.ts` `[NEW]`, `src/prompts/verification.ts` `[NEW]`, `src/prompts/shipping.ts` `[NEW]`, `agents/red-test-reviewer.md` `[NEW]`, `tests/wave-scheduler.test.ts` `[NEW]`, `tests/brief-sharder-and-fencing.test.ts` `[NEW]`, `tests/red-snapshot-lock.test.ts` `[NEW]`, `tests/phase-integrity-lock.test.ts` `[NEW]`, `tests/polyglot-gates-go-red.test.ts` `[NEW]`, `tests/agent-prompt-parity.test.ts` `[NEW]`, `tests/lint-first-enforcement.test.ts` `[NEW]`, `tests/dft-seams-and-control-plane.test.ts` `[NEW]`.
  - Modify: `src/stages/implementation.ts`, `src/prompts.ts` (thin barrel re-exporting `src/prompts/index.ts` `[NEW]`), `src/fence.ts`, `src/workflow.ts`, `src/agents.ts`, `src/build-runner/gates.ts`, `src/setup.ts`, `src/team/raci.ts`, `agents/orchestrator.md`, `agents/spec-writer.md`, `agents/architecture-improver.md`, `agents/prototype-runner.md`, `agents/requirements-clarifier.md`, `agents/architecture-designer.md`, `agents/product-designer.md`, `agents/ui-ux-designer.md`, `agents/tdd-guide.md`, `agents/judge.md`, `agents/docs-executor.md`, `agents/code-reviewer.md`, `agents/lang/rust.md`, `skills/super-dev/SKILL.md`, `docs/usage.md`.
  - Delete: `agents/qa-agent.md`, `agents/build-cleaner.md`, `agents/handoff-writer.md`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-015", "SCENARIO-016", "SCENARIO-017", "SCENARIO-018", "SCENARIO-019", "SCENARIO-031", "SCENARIO-035", "SCENARIO-038"]`
- `requireFiles`: `["src/implementation/wave-scheduler.ts", "src/implementation/brief-sharder.ts", "src/implementation/red-lock.ts", "src/implementation/phase-integrity-lock.ts", "src/implementation/lint-synthesizer.ts", "src/lint/harness-invariants.ts", "src/dft/contracts.ts", "agents/red-test-reviewer.md", "tests/wave-scheduler.test.ts", "tests/brief-sharder-and-fencing.test.ts", "tests/red-snapshot-lock.test.ts", "tests/phase-integrity-lock.test.ts", "tests/polyglot-gates-go-red.test.ts", "tests/agent-prompt-parity.test.ts", "tests/lint-first-enforcement.test.ts", "tests/dft-seams-and-control-plane.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/implementation/wave-scheduler.ts", pattern: "validateWaveDisjointness" }` (`[NEW]`)
  - `{ file: "src/implementation/red-lock.ts", pattern: "verifyRedSnapshotLock" }` (`[NEW]`)
  - `{ file: "src/implementation/phase-integrity-lock.ts", pattern: "HARNESS_CONFIG_LOCK_PATTERNS" }` (`[NEW]`)
  - `{ file: "src/lint/harness-invariants.ts", pattern: "no-module-mutable-singleton" }` (`[NEW]`)
  - `{ file: "src/dft/contracts.ts", pattern: "TestabilityAndSeamsContract" }` (`[NEW]`)
  - `{ file: "src/fence.ts", pattern: "untrusted-context" }`
- `requireNotContains`:
  - `{ file: "agents/prototype-runner.md", pattern: "PROTOTYPE_COMPLETE" }`
  - `{ file: "src/prompts/upstream.ts", pattern: "buildQaPrompt" }` (`[NEW]`)
- **Wave 3 Gate Command (includes `[NEW]` suites):** `npx vitest run tests/wave-scheduler.test.ts tests/brief-sharder-and-fencing.test.ts tests/red-snapshot-lock.test.ts tests/phase-integrity-lock.test.ts tests/polyglot-gates-go-red.test.ts tests/agent-prompt-parity.test.ts tests/lint-first-enforcement.test.ts tests/dft-seams-and-control-plane.test.ts tests/red-oracle.test.ts tests/symbol-gate.test.ts tests/hollow-assertion-guard.test.ts tests/prompt-control-contracts.test.ts && npx tsc --noEmit`

---

### Phase 5 — `Wave 4A`: 5-Layer Execution-Proved Verification (`P5`)

- **Goal:** Decompose `src/stages/verify.ts` (1,428 LOC), delete ~300 LOC of dead legacy verification nodes, and upgrade Stage 10 into **Risk-Adaptive `Verify-DAG v2` (`V0..V5`)**: decouple budget-free `SensorGateResult` execution from `LlmBudget` + run `V0.2` `0`-token AST diff-hygiene (`src/verification/diff-hygiene.ts` `[NEW]`) & polyglot anti-cheat AST gate (`src/verification/anti-cheat-ast.ts` `[NEW]`: `no-internal-module-mock`, `no-e2e-runtime-self-patch`, `no-test-env-bifurcation-in-prod`, `no-hardcoded-mock-or-noop-wiring`, `no-swallowed-error-catch`) + `V0.3` `0`-token production-entrypoint reachability gate (`src/verification/reachability-gate.ts` `[NEW]`) *before* any LLM review, enforce `V1` Stage-10 assertion monotonicity + diff-hunk mutation adequacy (`src/verification/mutation-gate.ts` `[NEW]`), run `V2a` clean-context `spec-and-signatures-only` blind compositional/negative holdouts + shrunk EARS-PBT (`src/verification/blind-holdout.ts` `[NEW]`), run conditional `V2b` `/statechart` TLC/Lean4 + stateful PBT real-code trace replay (`src/verification/statechart-gate.ts` `[NEW]`), `V2c` `/blast-radius` executed safety scripts (`src/verification/blast-radius-gate.ts` `[NEW]`), and `V2d` hermetic same-engine `visual-parity` (`VisualParitySpec` & `ParityWitness`) / `benchmark-checklist` gates (`src/verification/parity-benchmark-gate.ts` `[NEW]`), drive `V3` `.super-dev/verify-profile.json` `[NEW]` / `.pi/skills/verify-<app>/SKILL.md` `[NEW]` with second-view persistence read-back, filter `V4` reviews through deterministic `RubFake` (`src/verification/rubfake-sieve.ts` `[NEW]`) + execution-gated `/interrogate`, and wire `V5` `ThreeWayFaultRoute` + live `judgeStage10Diagnosis` + `config.escalation` pause checkpoints minting `ProofEquivalenceWitness`-backed `VerificationProof` v2 (with `canReuseProof` & `reachability` witness).
- **Pillar & Defects Remediated:** `P5` · `D-04b`, `D-25`, `D-39`..`D-40`, `D-41b`, `D-42`, `D-44`, `ARCH-GAP-8` (`verify.ts:1193` build-first fix), `ARCH-GAP-10`, `ARCH-GAP-11` (`V0.2` polyglot anti-cheat AST & `V0.3` production-entrypoint reachability), `HACK-04`.
- **Requirements & ACs:** `REQ-34-020`..`REQ-34-024`, `REQ-34-032`, `REQ-34-033`, `REQ-34-041`..`REQ-34-042`, `REQ-34-044` · `AC-20`..`AC-24`, `AC-32`, `AC-33`, `AC-41`..`AC-42`, `AC-44`.
- **Scenario refs:** `SCENARIO-020`, `SCENARIO-021`, `SCENARIO-022`, `SCENARIO-023`, `SCENARIO-024`, `SCENARIO-036`, `SCENARIO-037`, `SCENARIO-039` (`8` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** (`TASK-4.1` ‖ `TASK-4.2` ‖ `TASK-4.3` ‖ `TASK-4.4` ‖ `TASK-4.10` ‖ `TASK-4.11` ‖ `TASK-4.12`) -> `TASK-4.5`.
- **Key Modified / Created Files:**
  - Create: `src/verification/proof.ts` `[NEW]`, `src/verification/interrogate.ts` `[NEW]`, `src/verification/verify-profile.ts` `[NEW]`, `src/verification/convergence.ts` `[NEW]`, `src/verification/diff-hygiene.ts` `[NEW]`, `src/verification/anti-cheat-ast.ts` `[NEW]`, `src/verification/reachability-gate.ts` `[NEW]`, `src/verification/mutation-gate.ts` `[NEW]`, `src/verification/blind-holdout.ts` `[NEW]`, `src/verification/statechart-gate.ts` `[NEW]`, `src/verification/blast-radius-gate.ts` `[NEW]`, `src/verification/parity-benchmark-gate.ts` `[NEW]`, `src/verification/rubfake-sieve.ts` `[NEW]`, `tests/verification-proof-sensors.test.ts` `[NEW]`, `tests/interrogate-repro-gate.test.ts` `[NEW]`, `tests/verify-profile-polyglot.test.ts` `[NEW]`, `tests/mutation-and-blind-holdout.test.ts` `[NEW]`, `tests/statechart-blast-and-rubfake.test.ts` `[NEW]`, `tests/anti-cheat-and-reachability.test.ts` `[NEW]`.
  - Modify: `src/stages/verify.ts`, `src/stages/lifecycle.ts`, `src/nodes.ts`, `src/helpers.ts`, `src/review-findings.ts`, `src/render/schemas.ts`, `src/extension.ts`, `src/escalation.ts`, `agents/adversarial-reviewer.md`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-020", "SCENARIO-021", "SCENARIO-022", "SCENARIO-023", "SCENARIO-024", "SCENARIO-036", "SCENARIO-037", "SCENARIO-039"]`
- `requireFiles`: `["src/verification/proof.ts", "src/verification/interrogate.ts", "src/verification/verify-profile.ts", "src/verification/diff-hygiene.ts", "src/verification/anti-cheat-ast.ts", "src/verification/reachability-gate.ts", "src/verification/mutation-gate.ts", "src/verification/blind-holdout.ts", "src/verification/statechart-gate.ts", "src/verification/blast-radius-gate.ts", "src/verification/parity-benchmark-gate.ts", "src/verification/rubfake-sieve.ts", "tests/verification-proof-sensors.test.ts", "tests/interrogate-repro-gate.test.ts", "tests/verify-profile-polyglot.test.ts", "tests/mutation-and-blind-holdout.test.ts", "tests/statechart-blast-and-rubfake.test.ts", "tests/anti-cheat-and-reachability.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/verification/proof.ts", pattern: "mintVerificationProof" }` (`[NEW]`)
  - `{ file: "src/verification/interrogate.ts", pattern: "reproCommand" }` (`[NEW]`)
  - `{ file: "src/verification/reachability-gate.ts", pattern: "runEntrypointReachabilityGate" }` (`[NEW]`)
  - `{ file: "src/verification/blind-holdout.ts", pattern: "runBlindHoldoutAndPbtGate" }` (`[NEW]`)
  - `{ file: "src/verification/rubfake-sieve.ts", pattern: "applyRubFakeSieve" }` (`[NEW]`)
  - `{ file: "src/helpers.ts", pattern: "reviewFindingHighSeverity" }`
- `requireNotContains`:
  - `{ file: "src/stages/verify.ts", pattern: "export const reviewStageNode" }`
  - `{ file: "src/stages/verify.ts", pattern: "export const integrationLoopNode" }`
- **Wave 4A Gate Command (includes `[NEW]` suites):** `npx vitest run tests/verification-proof-sensors.test.ts tests/interrogate-repro-gate.test.ts tests/verify-profile-polyglot.test.ts tests/mutation-and-blind-holdout.test.ts tests/statechart-blast-and-rubfake.test.ts tests/anti-cheat-and-reachability.test.ts tests/verify.test.ts tests/lifecycle.test.ts tests/escalation.test.ts && npx tsc --noEmit`

---

### Phase 6 — `Wave 4B`: Proof-Carrying `local-ci` Engine & Govern/Evals Layer (`P6`, `P7`)

- **Goal:** Deliver 100% hermetic polymorphic 5-surface local CI via `src/ci/` `[NEW]` (`src/ci/{types,detect,web-compose-adapter,mobile-emulator-adapter,desktop-native-adapter,cli-and-library-adapters,local-ci}.ts` `[NEW]`: composable `AppSurfaceKind` `"web-service" | "mobile-app" | "desktop-app" | "cli-tui" | "library-sdk"` planning, Docker/Podman `!override` `.super-dev/runs/<runId>/compose.ephemeral.yml` `[NEW]` + 4 `--wait` trap guards + `gvproxy`/PGID `Doctor` + ARIA web driving, headless Android `-read-only` 4-gate boot / iOS `simctl clone` + `bootstatus -b`, zero-focus-stealing Mach IPC `AXUIElement` `kAXPressAction` + `screencapture -x -o -l <CGWindowID>` / Linux `xvfb-run` / Windows `FlaUI.UIA3`, PTY CLI & `npm pack` library smoke, `<untrusted-context source="local-ci-logs">` forensics, `LOCAL_CI_EXIT_CODES` `0, 2..7`, `LocalCiReadyProof` embedding `ProofEquivalenceWitness`, guaranteed teardown, and `canReuseProof` Case A/B proof reuse), alongside the local-only zero-dependency CAS `.zst` Flight Recorder & `node:sqlite` `index.sqlite` `[NEW]` store (`0` remote servers/uploads; `src/flight-recorder/{cas-blob-store,span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]`: `FlightRecorderPrivacyConfig` defaulting to `DEFAULT_CAPTURE_MODE = "full"` writing secret-masked `0600` `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]` payloads including pre-rollback `git diff` patches, `allowUnmaskedSecrets: true`-gated `"full-raw"` downgrading to `"full"` when omitted/`false`, and explicit `"metadata-only"` privacy opt-out bypassing `putCasBlob` (`blobRelPath: null`, `compressedBytes: 0`) via `resolveEffectiveCaptureMode` & `/super-dev logs mode <full|full-raw|metadata-only>` / `setFlightRecorderCaptureMode`, 4-layer OTel `gen_ai.*` `spans.jsonl` `[NEW]`, WAL + FTS5 `index.sqlite` `[NEW]`, routine `14d` hot / `180d` cold `~/.super-dev/archives/<YYYY-MM>/<runId>.flight.zst` `[NEW]` archival with bounded `pinnedBlobRetentionDays: 365` failure-blob cap & preserved routine SQLite rows vs explicit operator `purgeFlightRecorderData` (`/super-dev logs purge` over discriminated 5-scope `FlightRecorderPurgeRequestSchema` `run | repo | blob | age | all` + `InvalidPurgeSelectorError` / `PinnedBlobProtectedError` under exclusive `~/.super-dev/.flight-recorder.lock` `[NEW]` + `PRAGMA secure_delete = ON;` + `DELETE` across all `FLIGHT_RECORDER_SQLITE_TABLES` & `diagnostics_fts` `'rebuild'` + `.zst`/`.flight.zst` `[NEW]` removal + `PRAGMA wal_checkpoint(TRUNCATE); VACUUM; PRAGMA wal_checkpoint(TRUNCATE);` verifying `walBytesAfterPurge === 0` on `~/.super-dev/index.sqlite-wal` `[NEW]`) per `RUL-34-06`, `<repoSlug>`-partitioned `~/.super-dev/projects/<repoSlug>/learned.json` `[NEW]` vs `~/.super-dev/global-learned.json` `[NEW]`, and `/super-dev inspect` / `/super-dev insights` + local-by-default `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` `[NEW]` / AST-scrubbed `scrubFixtureToSyntheticSkeleton` + `confirmSourceTreeExport: true` (`RefusedUnscrubbedRepoExport`) Trace-to-Eval Harvester), `/correct` 2-hit recurring mistake promotion (`src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`), `/no-prose` 3-arm blinded prompt ablation (`src/evals/ablation.ts` `[NEW]`), per-call model/token/cost telemetry, single-execution race-free `updateStats(runDir)`, blinded `src/evals/` `[NEW]` postmortem evals, valid `tsconfig.build.json` `[NEW]` build emission, and final SemVer + `docs/ARCHITECTURE.md` release sync.
- **Pillars & Defects Remediated:** `P6`, `P7` · `D-27b`, `D-43a`, `D-43b`, `ARCH-GAP-5`, `ARCH-GAP-6`, `ARCH-GAP-7` (5-surface `local-ci`, `/correct` 2-hit rule promoter & `/no-prose` blinded ablation), `ARCH-GAP-12` (`DEFAULT_CAPTURE_MODE = "full"` secret-masked CAS `.zst` Flight Recorder with `allowUnmaskedSecrets`-gated `"full-raw"` & `"metadata-only"` opt-out via `/super-dev logs mode`, `node:sqlite` `index.sqlite` `[NEW]`, `.flight.zst` `[NEW]` tiered retention + `365d` `pinnedBlobRetentionDays`, 5-scope `purgeFlightRecorderData` under `~/.super-dev/.flight-recorder.lock` `[NEW]` + FTS5 `'rebuild'` + dual `wal_checkpoint(TRUNCATE)` / `VACUUM` `0`-byte WAL proof, `<repoSlug>`-partitioned `learned.json` `[NEW]`, & local-by-default / AST-scrubbed Trace-to-Eval Harvester), `RUL-34-06`.
- **Requirements & ACs:** `REQ-34-025`..`REQ-34-027`, `REQ-34-030`, `REQ-34-032`..`REQ-34-035`, `REQ-34-037`, `REQ-34-045` · `AC-25`..`AC-27`, `AC-30`, `AC-32`..`AC-35`, `AC-37`, `AC-45`.
- **Scenario refs:** `SCENARIO-025`, `SCENARIO-026`, `SCENARIO-029`, `SCENARIO-030`, `SCENARIO-032`, `SCENARIO-040` (`6` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-4.6` -> `TASK-4.7` ‖ `TASK-4.8` ‖ `TASK-4.9` ‖ `TASK-4.13`.
- **Key Modified / Created Files:**
  - Create: `src/ci/types.ts` `[NEW]`, `src/ci/detect.ts` `[NEW]`, `src/ci/web-compose-adapter.ts` `[NEW]`, `src/ci/mobile-emulator-adapter.ts` `[NEW]`, `src/ci/desktop-native-adapter.ts` `[NEW]`, `src/ci/cli-and-library-adapters.ts` `[NEW]`, `src/ci/local-ci.ts` `[NEW]`, `.super-dev/local-ci.json` `[NEW]`, `src/flight-recorder/cas-blob-store.ts` `[NEW]`, `src/flight-recorder/span-recorder.ts` `[NEW]`, `src/flight-recorder/sqlite-index.ts` `[NEW]`, `src/flight-recorder/retention-archiver.ts` `[NEW]`, `src/flight-recorder/inspect-and-harvest.ts` `[NEW]`, `src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`, `src/evals/runner.ts` `[NEW]`, `src/evals/ablation.ts` `[NEW]`, `src/evals/fixtures/postmortems.json` `[NEW]`, `tsconfig.build.json` `[NEW]`, `tests/local-ci-web-and-detect.test.ts` `[NEW]`, `tests/local-ci-mobile-and-desktop.test.ts` `[NEW]`, `tests/govern-telemetry-and-evals.test.ts` `[NEW]`, `tests/rule-promoter-and-ablation.test.ts` `[NEW]`, `tests/flight-recorder-and-sqlite-index.test.ts` `[NEW]`.
  - Modify: `src/session-agent.ts`, `src/pi-spawn.ts`, `src/nodes.ts`, `src/render/cleanup.ts`, `src/render/reflection.ts`, `src/render/learned.ts`, `src/render/super-dev-dir.ts`, `src/extension.ts`, `src/stages/writers.ts`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-025", "SCENARIO-026", "SCENARIO-029", "SCENARIO-030", "SCENARIO-032", "SCENARIO-040"]`
- `requireFiles`: `["src/ci/types.ts", "src/ci/detect.ts", "src/ci/web-compose-adapter.ts", "src/ci/mobile-emulator-adapter.ts", "src/ci/desktop-native-adapter.ts", "src/ci/cli-and-library-adapters.ts", "src/ci/local-ci.ts", "src/flight-recorder/cas-blob-store.ts", "src/flight-recorder/span-recorder.ts", "src/flight-recorder/sqlite-index.ts", "src/flight-recorder/retention-archiver.ts", "src/flight-recorder/inspect-and-harvest.ts", "src/lint/rule-promoter.ts", "src/evals/runner.ts", "src/evals/ablation.ts", "tsconfig.build.json", "tests/local-ci-web-and-detect.test.ts", "tests/local-ci-mobile-and-desktop.test.ts", "tests/govern-telemetry-and-evals.test.ts", "tests/rule-promoter-and-ablation.test.ts", "tests/flight-recorder-and-sqlite-index.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/ci/types.ts", pattern: "LOCAL_CI_EXIT_CODES" }` (`[NEW]`)
  - `{ file: "src/ci/web-compose-adapter.ts", pattern: "--remove-orphans" }` (`[NEW]`)
  - `{ file: "src/ci/desktop-native-adapter.ts", pattern: "kAXPressAction" }` (`[NEW]`)
  - `{ file: "src/flight-recorder/sqlite-index.ts", pattern: "node:sqlite" }` (`[NEW]`)
  - `{ file: "src/lint/rule-promoter.ts", pattern: "RuleEnforcementEntry" }` (`[NEW]`)
  - `{ file: "src/render/cleanup.ts", pattern: "updateStats\\(runDir: string\\)" }`
- `requireNotContains`:
  - `{ file: "src/render/reflection.ts", pattern: "updateStats\\(\\)" }`
- **Wave 4B & Final Release Gate Command (includes `[NEW]` suites):** `npx vitest run tests/local-ci-web-and-detect.test.ts tests/local-ci-mobile-and-desktop.test.ts tests/govern-telemetry-and-evals.test.ts tests/rule-promoter-and-ablation.test.ts tests/flight-recorder-and-sqlite-index.test.ts tests/version.test.ts tests/arch-doc.test.ts && npm run build && npx tsc --noEmit && npm test`

---

## 3. Migration, Backward Compatibility & Rollback Strategy

1. **Incremental Landability Per Phase:** Every phase (`Wave 0` -> `Wave 1` -> `Wave 2A` -> `Wave 2B` -> `Wave 3` -> `Wave 4A` -> `Wave 4B`) compiles cleanly, passes 100% of existing + newly added Vitest suites, bumps `src/version.ts` + `package.json` + `package-lock.json` (`0.2.10` .. `0.2.16`), and regenerates `docs/ARCHITECTURE.md` via `npm run arch:doc`. If any phase introduces an unexpected regression in dogfooding, `git revert` cleanly rolls back that phase without corrupting prior phase fixes.
2. **Safe Delivery & State Defaults (`RUL-34-01` .. `RUL-34-06`):**
   - `localCiMode` defaults to polymorphic `"auto"` (`RUL-34-02`), composing `WebComposeAdapter`, `MobileEmulatorAdapter`, `DesktopNativeAdapter`, `CliPtyAdapter`, and `LibraryPackageAdapter` (`docker compose` -> `podman compose` -> `podman-compose`, `DEVELOPER_DIR` recovery, compile/unit separation), escalating cleanly with `RUNTIME_INFRA_UNAVAILABLE` (exit `7`) if a required container daemon, mobile AVD/SimRuntime, or macOS TCC/Aqua session is unavailable, and invoking zero remote GitHub Actions or `gh pr` endpoints (`Non-Goal 3`).
   - `RunContext.resolveStateFile` supports both worktree-embedded `<specDir>/` and externalized `~/.super-dev/state/<repo>-<hash>/<specId>/` (`RUL-34-03`), preventing collisions between repo checkouts and global Pi installations, while `.super-dev/invariants.json` `[NEW]` IS a committed repo-local Decision Tombstone file when opted in (unlike ephemeral `.super-dev/runs/` `[NEW]`).
   - `GitCheckpointLedger` (`rewindWorktreeToStageCheckpoint`) archives and `fsyncSync`-flushes all four discarded Stage 9/10 working-copy states (`<specDir>/replan-archive/replan-<N>.committed.patch` `[NEW]`, `<specDir>/replan-archive/replan-<N>.staged.patch` `[NEW]`, `<specDir>/replan-archive/replan-<N>.unstaged.patch` `[NEW]`, `<specDir>/replan-archive/replan-<N>.untracked.tar.zst` `[NEW]`, plus combined `<specDir>/replan-archive/replan-<N>.patch` `[NEW]`, snapshotting non-empty blobs into CAS via `putCasBlob`) before running `git reset --hard <preStageHeadOid>` (`RUL-34-04`), guaranteeing zero unrecoverable work loss.
   - Spec 34's own specification directory (`docs/specifications/34-next-gen-agentic-sdlc/00..08`) retains the 9-file legacy layout so `v0.2.9`'s existing `src/doc-validators.ts` gates validate it directly today (`RUL-34-05`), while `pi-super-dev` v2 runs emit canonical `spec-spine.json` `[NEW]` + 3-view (`01-contract.md` `[NEW]`, `02-design.md` `[NEW]`, `03-tasks.md` `[NEW]` / `SPEC.md` `[NEW]`) artifacts.
   - `FlightRecorderPrivacyConfig` (`0` remote servers/uploads; configurable anytime via `/super-dev logs mode <full|full-raw|metadata-only>` / `setFlightRecorderCaptureMode` in `.super-dev/config.json` `[NEW]` or `~/.super-dev/config.json`) defaults to `captureMode: "full"` (`DEFAULT_CAPTURE_MODE = "full"`, persisting 100% full untruncated prompts, assistant/thinking turns, `tool_execution_end` args/stdout/stderr/exitCodes, gate tracebacks, and pre-rollback `git diff` patches as `0600` content-addressed `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]` with credentials/secrets masked as `[REDACTED]` before SHA-256 hashing; `"full-raw"` persists unmasked `0600` `.zst` blobs only when `allowUnmaskedSecrets: true` is set and otherwise safely downgrades to `"full"` in `resolveEffectiveCaptureMode`; and explicit `"metadata-only"` privacy opt-out bypasses `putCasBlob` with `blobRelPath: null`, `compressedBytes: 0` so zero payload blobs touch CAS disk): routine automatic `archiveAndPruneFlightRecorder` sweeps maintain `14d` unpacked hot `spans.jsonl` `[NEW]`, `180d` cold `~/.super-dev/archives/<YYYY-MM>/<runId>.flight.zst` `[NEW]` bundles, a bounded `pinnedBlobRetentionDays: 365` retention cap on pinned failed-gate/eval blobs, and preserved routine `~/.super-dev/index.sqlite` `[NEW]` telemetry rows, whereas explicit operator `purgeFlightRecorderData` (`/super-dev logs purge` over the discriminated 5-scope `FlightRecorderPurgeRequestSchema` `run | repo | blob | age | all` rejecting `{}` and mixed selectors via `InvalidPurgeSelectorError` and enforcing per-scope `includePinned` defaults + `PinnedBlobProtectedError`) acquires exclusive `~/.super-dev/.flight-recorder.lock` `[NEW]`, executes `PRAGMA secure_delete = ON;`, transactionally `DELETE`s matching rows across all `FLIGHT_RECORDER_SQLITE_TABLES`, nulls `blobSha` refs on `"blob"` scope, rebuilds `diagnostics_fts` (`VALUES('rebuild')`), unpins & unlinks orphaned `.zst` blobs, removes/rewrites `.flight.zst` `[NEW]` archives, and executes `PRAGMA wal_checkpoint(TRUNCATE); VACUUM; PRAGMA wal_checkpoint(TRUNCATE);` verifying `walBytesAfterPurge === 0` (`~/.super-dev/index.sqlite-wal` `[NEW]` `0` bytes) — while `harvestFailedRunToEvalFixture` writes to repo-external `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` `[NEW]` (`0600`, outside git) by default and requires BOTH `confirmSourceTreeExport: true` AND `scrubFixtureToSyntheticSkeleton` (`RefusedUnscrubbedRepoExport`) before writing to tracked `src/evals/fixtures/postmortems.json` `[NEW]` (`RUL-34-06`).
   - No `.github/workflows/` files are created or modified in `pi-super-dev` or any target repository (`Non-Goal 3` in `01-requirements.md`).
