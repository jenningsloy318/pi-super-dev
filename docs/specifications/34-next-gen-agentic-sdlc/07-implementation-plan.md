# Implementation Plan — Next-Generation Agentic SDLC Remediation & Architecture Evolution (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `07-implementation-plan.md`
- **Date:** `2026-12-11`
- **Authoritative Technical Design:** `docs/specifications/34-next-gen-agentic-sdlc/06-specification.md`
- **Companion Atomic Tasks:** `docs/specifications/34-next-gen-agentic-sdlc/08-task-list.md` (`TASK-0.1` .. `TASK-4.13`, `37` tasks)
- **Entry Condition:** Repository `HEAD` at `v0.4.93` (`75bd54e` / `e53d57b`; `194` non-test `src/**/*.ts` modules + `16` colocated `src/**/*.test.ts` suites = `210` files under `src/`, `293` `tests/**/*.test.ts` suites = `309` total `.test.ts` suites, `34` `agents/*.md` manifests + `5` `agents/lang/*.md` overlays); `npx tsc --noEmit` clean (`0` errors); `308/309` baseline Vitest suites passing (`tests/verification-fix-commit.test.ts:100` restored in `TASK-0.5` as the first Wave 0 baseline check).
- **Exit Condition:** All 5 Delivery Waves (`Wave 0` .. `Wave 4`, structured into **7 independently shippable phases** with `[5, 3, 6, 5, 8, 8, 6] = 41` scenarios — every phase `<= 8`) landed cleanly in topological order (`0.4.94 -> 0.4.95 -> 0.4.96 -> 0.4.97 -> 0.4.98 -> 0.4.99 -> 0.5.1` per `AGENTS.md:89-93` `1..99` patch rollover); `41/41` BDD scenarios (`SCENARIO-001` .. `SCENARIO-041`) and `46/46` acceptance criteria (`AC-01` .. `AC-46`) verified green; `59/59` `[NEW]` `src/**/*.ts` modules wired into live host execution (`0` orphaned "Islands of Green"); `35/35` `agents/*.md` manifests registered (`toBe(35)`); `0` process-global mutable run singletons; and `src/version.ts`, `package.json`, `package-lock.json`, `tests/version.test.ts`, and `docs/ARCHITECTURE.md` (`npm run arch:doc`) synchronized at every phase-closing commit.

> **Spec 33 Grounding Rule:** Every path without `[NEW]` in this plan is a verified file in `HEAD` (`v0.4.93`, `75bd54e` / `e53d57b`). Every proposed file or directory introduced by Spec 34 carries an explicit `[NEW]` marker.

---

## 1. Macro Wave Dependency DAG & Phase Barrier Topology

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Phase 1 — Wave 0 (`v0.4.94`): P0 Stop-Bleeding & Hermetic Baseline Restoration (P1)    │
│   [TASK-0.1 Session/Backend Input Guard] ‖ [TASK-0.2 StageOutcome -> TASK-0.4 RouteBack│
│    & Stream/Ledger] ‖ [TASK-0.3 Empty-Array & Last-Fence]                              │
│   ‖ [TASK-0.5 HARNESS_FILE_ROLES, stateFileFor, .super-dev/runs/, Pure .env & 0.4.94]  │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ (Barrier 0: 309/309 existing + Wave 0 green, tsc 0 errors)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Phase 2 — Wave 1 (`v0.4.95`): RunContext, Leaf Schemas, Convergence & Rollback (P1,P7) │
│   Step 1A: [TASK-1.1 RunContext + spec34-leaf-schemas.ts + cas-blob-store.ts]          │
│     ├──► [TASK-1.2 safety-guard.ts + source-boundary.ts + upstream-watch.md C1-C6]     │
│     └──► [TASK-1.3 PremiseCheck + ConvergenceEngine + walker.ts:159]                   │
│            └──► [TASK-1.4 checkpoint-rollback.ts 4-State Replan + 0.4.95]              │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ (Barrier 1: Zero cross-wave forward imports locked)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Phase 3A — Wave 2A (`v0.4.96`): S1..S6 Spine, SpineBridge, KV-Cache & Tier 0..3 Router │
│   [TASK-2.7 Continuity: repo-map.sqlite + invariants-ledger + feature-map-upkeep]      │
│     └──► [TASK-2.5 RepoContextPack + SpecSpine + SpineBridge + PrefixCachePromptLayout]│
│            └──► [TASK-2.1 Tier 0..3 PlaybookRouter, BugfixPin & QuickSpec]             │
│                   └──► [TASK-2.2 Live S1..S6 Host Wiring, Fast-Forward & 0.4.96]       │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ (Barrier 2A: Grounding-before-routing + SpineBridge live)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Phase 3B — Wave 2B (`v0.4.97`): Grounding/Knowledge, DeltaSpec, Proof/CI Types & DAG   │
│   [TASK-2.3 Knowledge "assessment" + design.docPath + specGroundingErrors]             │
│   ‖ [TASK-2.4 DeltaSpec + ci/types.ts + verification/proof.ts]                         │
│        └──► [TASK-2.6 FeatureDAG + Governor + OrphanReaper + MergeRefinery + 0.4.97]   │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ (Barrier 2B: ProofEquivalenceWitness + ci/types.ts + DAG live)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Phase 4 — Wave 3 (`v0.4.98`): Stage-9 House-Grammar, Lint/DFT Spine, Lock & 35 Agents  │
│   [TASK-3.6 LintSynthesizer + HarnessInvariants] ──► [TASK-3.7 5-Surface DFT Contracts]│
│     ├──► [TASK-3.1 WaveScheduler + PhaseRunner]   ──► [TASK-3.2 BriefSharder & Fencing]│
│   [TASK-3.8 PhaseIntegrityLock + Post-Turn + P2 Lister] ‖ [TASK-3.4 Gates & Bootstrap] │
│     └──► [TASK-3.3 Stage-9 Host Integration + red-snapshot.ts + KNOWN_PARTS]           │
│            └──► [TASK-3.5 prompts/* Split + 35 Registered Agents + SKILL.md + 0.4.98]  │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ (Barrier 3: Stage-9 house-grammar + 35/35 agents green)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Phase 5 — Wave 4A (`v0.4.99`): 5-Layer Execution-Proved Verify-DAG v2 & P5 Guards (P5) │
│   [TASK-4.1 sensors.ts] ‖ [TASK-4.2 Triage & Duty] ‖ [TASK-4.3 Allowlisted interrogate]│
│   ‖ [TASK-4.4 verify-profile + Polyglot lifecycle] ‖ [TASK-4.10 DiffHygiene/Mut/Holdout│
│   ‖ [TASK-4.11 Statechart/Blast/Parity/RubFake] ‖ [TASK-4.12 AntiCheat & Reachability] │
│     └──► [TASK-4.5 verify/{nodes,steps,evidence} Wiring + escalation.ts + 0.4.99]      │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ (Barrier 4A: Verify-DAG v2 live, patch ceiling 99 reached)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Phase 6 — Wave 4B (`v0.5.1` Rollover): 5-Surface local-ci, Flight Recorder & Evals     │
│   [TASK-4.6 Detect + WebCompose + CLI/Lib] ──► [TASK-4.7 Mobile + Desktop + local-ci]  │
│   [TASK-4.9 RulePromoter + eval-layer/ablation] ──► [TASK-4.13 Span/SQLite/Purge/Harv] │
│     └──► [TASK-4.8 telemetry-guard + eval-layer/postmortem-replay + CLI Subcommands    │
│           + tsconfig.build.json + SemVer Rollover 0.5.1]                               │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

> **Concurrency & Wave Ordering Note:** Within each individual phase (`Wave 0` .. `Wave 4B`), tasks carry **100% pairwise disjoint `ownsFiles`** (`ownsFiles(A) ∩ ownsFiles(B) = ∅` across all task pairs in the same phase), enabling safe intra-phase parallel execution wherever `Depends on` allows, while the 7 phases themselves land sequentially across strict `npx tsc --noEmit` + `npx vitest run` SemVer barriers (`0.4.94 -> 0.4.95 -> 0.4.96 -> 0.4.97 -> 0.4.98 -> 0.4.99 -> 0.5.1`).

---

## 2. Detailed Wave & Phase Specifications

To satisfy `phaseIndependenceErrors` and `phaseTestDeliverableErrors` in `src/doc-validators.ts:276-337` (`<= 8` mapped scenarios per phase and mandatory `requireScenarios` contracts), the 5 Waves map to **7 independently landable phases** (`Wave 0`, `Wave 1`, `Wave 2A`, `Wave 2B`, `Wave 3`, `Wave 4A`, `Wave 4B`) with scenario distribution `[5, 3, 6, 5, 8, 8, 6] = 41` scenarios (`SCENARIO-001` .. `SCENARIO-041`, every phase `<= 8`).

---

### Phase 1 — `Wave 0`: P0 Stop-Bleeding & Hermetic Baseline Restoration (`P1`)

- **Target Version:** `0.4.94` (`src/version.ts`, `package.json`, `package-lock.json`, `tests/version.test.ts`, `docs/ARCHITECTURE.md`).
- **Goal:** Eliminate the highest-frequency live `v0.4.93` failure mechanisms: `D-01` child-session prompt self-hijack in `src/extension/event-handlers.ts:31-62` & `src/agents/pi-agent-core-backend.ts:289-338,394`, `D-04a` silent `writerTask` `return result.control ?? {}` (`src/nodes.ts:904`), `D-03`/`D-26` empty-array re-prompts & prose-fence shadowing (`src/control.ts:83-88,272-295`), `D-02` `"REPLAN at round cap"` substring fragility (`src/workflow/run-status.ts:82`), `D-05` SSE `TRANSIENT_RE` gaps (`src/workflow/agent-retry.ts:28`), `D-06` + `V-P3-03` #1 `*-agent-failed` convergence-ledger poisoning (`src/stages/artifact-convergence/node.ts:271`, `feedback.ts:40-55`), `HARNESS_FILE_ROLES` / `stateFileFor` / `.super-dev/runs/` git-exclude registration (`src/harness-paths.ts`, `src/state/state-root.ts`, `src/setup/env-files.ts`, `src/runtime-state-git.ts`), pure `.env` `parseDotEnvToMap` (`D-09`), optional `peerDependencies.typescript` + `devDependencies` floor bump (`"@types/node": "^22.19.0"`, `"typescript": "^5.7.0"`), and the `1/309` baseline failure at `tests/verification-fix-commit.test.ts:100`.
- **Pillar & Defects Remediated:** `P1` · `D-01`..`D-03`, `D-04a` residual, `D-05`..`D-06`, `D-09`, `D-20`, `D-26` (`D-07`, `D-08`, `D-13` verified FIXED in `v0.4.93`).
- **Requirements & ACs:** `REQ-34-001`..`REQ-34-005`, `REQ-34-032`, `REQ-34-034`, `REQ-34-035` · `AC-01`..`AC-05`, `AC-32`, `AC-34`, `AC-35`.
- **Scenario refs:** `SCENARIO-001`, `SCENARIO-002`, `SCENARIO-003`, `SCENARIO-004`, `SCENARIO-005` (`5` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-0.1`, `TASK-0.2` -> `TASK-0.4`, `TASK-0.3`, `TASK-0.5` (`0` intra-phase `ownsFiles` overlaps).
- **Key Modified / Created Files:**
  - Create: `src/contracts/stage-outcome.ts` `[NEW]`, `tests/wave0-stop-bleeding.test.ts` `[NEW]`.
  - Modify: `src/extension/event-handlers.ts`, `src/extension/run-state.ts`, `src/agents/pi-agent-core-backend.ts`, `src/types.ts`, `src/nodes.ts`, `src/render/render.ts`, `src/control.ts`, `src/replan/lead.ts`, `src/workflow/run-status.ts`, `src/workflow/agent-retry.ts`, `src/stages/artifact-convergence/node.ts`, `src/stages/artifact-convergence/feedback.ts`, `src/stages/spec-convergence.ts`, `src/convergence-ledger.ts`, `src/harness-paths.ts`, `src/state/state-root.ts`, `src/setup/env-files.ts`, `src/runtime-state-git.ts`, `src/tracking.ts`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`, `tests/verification-fix-commit.test.ts`, `tests/harness-path-registry.test.ts`, `tests/state-root-s2.test.ts`, `tests/version.test.ts`, `tests/arch-doc.test.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-001", "SCENARIO-002", "SCENARIO-003", "SCENARIO-004", "SCENARIO-005"]`
- `requireFiles`: `["src/contracts/stage-outcome.ts", "tests/wave0-stop-bleeding.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/contracts/stage-outcome.ts", pattern: "StageOutcome" }` (`[NEW]`)
  - `{ file: "src/control.ts", pattern: "CANONICAL_EMPTY_ARRAY_OK_KEYS" }`
  - `{ file: "src/harness-paths.ts", pattern: "checkpoint-ledger\\.jsonl" }`
- `requireNotContains`:
  - `{ file: "src/workflow/run-status.ts", pattern: "includes\\(\"REPLAN at round cap\"\\)" }`
  - `{ file: "src/nodes.ts", pattern: "return result\\.control \\?\\? \\{\\}" }`
- **Wave 0 Gate Command (targets `[NEW]` Wave 0 suite + existing suites):** `GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_SYSTEM=/dev/null npx vitest run tests/verification-fix-commit.test.ts tests/wave0-stop-bleeding.test.ts tests/harness-path-registry.test.ts tests/state-root-s2.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit && npx vitest run`

---

### Phase 2 — `Wave 1`: `RunContext`, Leaf Schemas, Unified `ConvergenceEngine` & Checkpoint Rollback (`P1`, `P7`)

- **Target Version:** `0.4.95`.
- **Goal:** Eliminate all remaining process-global mutable singletons via `RunContext` (`src/context/run-context.ts` `[NEW]`), land common-ancestor `src/contracts/spec34-leaf-schemas.ts` `[NEW]` (`0` internal imports) and `src/flight-recorder/cas-blob-store.ts` `[NEW]` (`16 MiB` cap, `SECRET_ENV_NAME_RE` literal `replaceAll`, `.tmp-<uuid>.zst -> renameSync` + `10m` grace) in `TASK-1.1` so zero cross-wave forward imports exist, harden `source-read-only` pre-dirty restoration (`src/workflow/source-boundary.ts:146`) + relative-import-free `src/child-guards/safety-guard.ts:52-155` (`realpathSync`) + `docs/upstream-watch.md` `pi-subagents@0.88.1` `C1`–`C6` reconciliation, unify the convergence loops onto `src/convergence/{premise-check,engine}.ts` `[NEW]` (with Qwen3.8 thinking-starvation mitigation & `src/routing/walker.ts:159` `stateFileFor` fix), and fold 4-state `GitCheckpointLedger` archival (`committed`, `staged`, `unstaged`, and `lstatSync`-contained `32/128 MiB` `.untracked.tar.zst` + combined `.patch` + `putCasBlob`) directly into `src/stages/checkpoint-rollback.ts`.
- **Pillars & Defects Remediated:** `P1`, `P7` · `D-10`..`D-12`, `D-14`..`D-19`, `D-22`..`D-24`, `D-27a`, `V-P3-03` #2, `V-P3-04` (`D-21` verified FIXED in `v0.4.93`).
- **Requirements & ACs:** `REQ-34-006`, `REQ-34-028`..`REQ-34-029`, `REQ-34-033`..`REQ-34-035`, `REQ-34-045` · `AC-06`, `AC-28`, `AC-29`, `AC-33`..`AC-35`, `AC-45`.
- **Scenario refs:** `SCENARIO-006`, `SCENARIO-027`, `SCENARIO-028` (`3` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-1.1` -> (`TASK-1.2` ‖ (`TASK-1.3` -> `TASK-1.4`)).
- **Key Modified / Created Files:**
  - Create: `src/context/run-context.ts` `[NEW]`, `src/contracts/spec34-leaf-schemas.ts` `[NEW]`, `src/flight-recorder/cas-blob-store.ts` `[NEW]`, `src/convergence/premise-check.ts` `[NEW]`, `src/convergence/engine.ts` `[NEW]`, `tests/run-context-isolation.test.ts` `[NEW]`, `tests/convergence-engine.test.ts` `[NEW]`, `tests/git-checkpoint-ledger.test.ts` `[NEW]`.
  - Modify: `src/stages/judge.ts`, `src/runlog.ts`, `src/pipeline.ts`, `src/resume.ts`, `src/render/template-engine.ts`, `src/nodes.ts`, `src/workflow.ts`, `src/child-guards/safety-guard.ts`, `src/safety.ts`, `src/workflow/source-boundary.ts`, `docs/upstream-watch.md`, `src/stages/artifact-convergence/node.ts`, `src/stages/artifact-convergence/rounds.ts`, `src/stages/spec-convergence.ts`, `src/routing/walker.ts`, `src/stages/checkpoint-rollback.ts`, `src/replan/replan.ts`, `src/replan/owners.ts`, `src/team/messages.ts`, `src/stages/implementation/stage.ts`, `src/stages/verify/evidence.ts`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`, `tests/version.test.ts`, `tests/arch-doc.test.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-006", "SCENARIO-027", "SCENARIO-028"]`
- `requireFiles`: `["src/context/run-context.ts", "src/contracts/spec34-leaf-schemas.ts", "src/flight-recorder/cas-blob-store.ts", "src/convergence/premise-check.ts", "src/convergence/engine.ts", "tests/run-context-isolation.test.ts", "tests/convergence-engine.test.ts", "tests/git-checkpoint-ledger.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/convergence/engine.ts", pattern: "period-2-3-oscillation" }` (`[NEW]`)
  - `{ file: "src/stages/checkpoint-rollback.ts", pattern: "rewindWorktreeToStageCheckpoint" }`
  - `{ file: "src/child-guards/safety-guard.ts", pattern: "realpathSync" }`
- `requireNotContains`:
  - `{ file: "src/stages/judge.ts", pattern: "let runCalls = 0" }`
- **Wave 1 Gate Command (includes `[NEW]` suites):** `npx vitest run tests/run-context-isolation.test.ts tests/convergence-engine.test.ts tests/git-checkpoint-ledger.test.ts tests/checkpoint-rollback-058.test.ts tests/replan-restart.test.ts tests/replan-owners.test.ts tests/source-readonly-boundary.test.ts tests/safety-guard.test.ts tests/safety.test.ts tests/commit-guard.test.ts tests/runlog-invariants.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

### Phase 3A — `Wave 2A`: 6-Stage SOTA Topology (`S1..S6`), `SpecSpine`, `SpineBridge`, 4-Layer KV-Cache & 4-Tier Playbook Router (`P2`, `P3`)

- **Target Version:** `0.4.96`.
- **Goal:** Land the Multi-Iteration Continuity Engine (`src/continuity/{repo-map-cache,invariants-ledger,feature-map-upkeep}.ts` `[NEW]` with `{ timeout: 5_000 }` `DatabaseSync`) and explore-once `RepoContextPack` (`src/grounding/context-pack.ts` `[NEW]`) **before** `PlaybookRouter` (`src/router/playbook-router.ts` `[NEW]` covering Tier 0 `"investigation"` pre-worktree `S1`, Tier 1 `BugfixPinSchema`, Tier 2 `QuickSpecSchema`, and Tier 3 `full-sdlc`); build `SpecSpine` (`src/specs/spec-spine.ts` `[NEW]`, `MAX_SPINE_PATCH_ATTEMPTS = 2`), `SpecArtifactBridge` (`src/specs/spine-bridge.ts` `[NEW]`: `hydratePipelineStateFromSpine` + `renderSpineViews`), and 4-Layer `PrefixCachePromptLayout` (`src/prompts/cache-layout.ts` `[NEW]`: Layer-3 lessons, `canonicalizeRunToolRegistry` MCP `2026-07-28` + MRTR `input_required`, preserving `READ_ONLY_TOOLS` without `bash` on `pi-subagents` `*-reviewer` registrations); and wire all of Wave 2A into live `src/stages/index.ts`, `src/setup/spec-identity.ts`, `src/stages/implementation/run-prepare.ts`, `src/helpers.ts`, `src/review/contract-validators.ts`, `src/convergence-ledger.ts`, `src/stages/verify/steps.ts`, `src/stages/writers.ts`, and `src/graph/edges.ts`.
- **Pillars & Defects Remediated:** `P2`, `P3`, `P7` · `D-17` (`escalateTier`), `D-30`, `D-32`, `GAP-1`..`GAP-4`, `ARCH-GAP-1`, `ARCH-GAP-8`, `ARCH-GAP-12`.
- **Requirements & ACs:** `REQ-34-007`..`REQ-34-010`, `REQ-34-031`, `REQ-34-032`, `REQ-34-035`, `REQ-34-038`, `REQ-34-046` · `AC-07`..`AC-10`, `AC-31`, `AC-32`, `AC-35`, `AC-38`, `AC-46`.
- **Scenario refs:** `SCENARIO-007`, `SCENARIO-008`, `SCENARIO-009`, `SCENARIO-010`, `SCENARIO-033`, `SCENARIO-041` (`6` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-2.7` -> `TASK-2.5` -> `TASK-2.1` -> `TASK-2.2`.
- **Key Modified / Created Files:**
  - Create: `src/continuity/repo-map-cache.ts` `[NEW]`, `src/continuity/invariants-ledger.ts` `[NEW]`, `src/continuity/feature-map-upkeep.ts` `[NEW]`, `src/grounding/context-pack.ts` `[NEW]`, `src/specs/spec-spine.ts` `[NEW]`, `src/specs/spine-bridge.ts` `[NEW]`, `src/prompts/cache-layout.ts` `[NEW]`, `src/router/playbook-router.ts` `[NEW]`, `.super-dev/invariants.json` `[NEW]` (committed repo invariant ledger when opted in), `tests/multi-iteration-continuity.test.ts` `[NEW]`, `tests/spec-spine-and-cache-layout.test.ts` `[NEW]`, `tests/playbook-router.test.ts` `[NEW]`, `tests/tier-escalation-and-fastforward.test.ts` `[NEW]`.
  - Modify: `src/stages/setup.ts`, `src/agents/agent-runtime/runtime.ts`, `src/stages/index.ts`, `src/setup.ts`, `src/setup/spec-identity.ts`, `src/stages/implementation/run-prepare.ts`, `src/helpers.ts`, `src/review/contract-validators.ts`, `src/convergence-ledger.ts`, `src/stages/verify/steps.ts`, `src/stages/writers.ts`, `src/graph/edges.ts`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`, `tests/graph-edges.test.ts`, `tests/version.test.ts`, `tests/arch-doc.test.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-007", "SCENARIO-008", "SCENARIO-009", "SCENARIO-010", "SCENARIO-033", "SCENARIO-041"]`
- `requireFiles`: `["src/continuity/repo-map-cache.ts", "src/continuity/invariants-ledger.ts", "src/continuity/feature-map-upkeep.ts", "src/grounding/context-pack.ts", "src/specs/spec-spine.ts", "src/specs/spine-bridge.ts", "src/prompts/cache-layout.ts", "src/router/playbook-router.ts", "tests/multi-iteration-continuity.test.ts", "tests/spec-spine-and-cache-layout.test.ts", "tests/playbook-router.test.ts", "tests/tier-escalation-and-fastforward.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/router/playbook-router.ts", pattern: "BugfixPinSchema" }` (`[NEW]`)
  - `{ file: "src/specs/spec-spine.ts", pattern: "analyzeSpecSpine" }` (`[NEW]`)
  - `{ file: "src/specs/spine-bridge.ts", pattern: "hydratePipelineStateFromSpine" }` (`[NEW]`)
  - `{ file: "src/prompts/cache-layout.ts", pattern: "canonicalizeRunToolRegistry" }` (`[NEW]`)
  - `{ file: "src/continuity/invariants-ledger.ts", pattern: "DecisionTombstoneInvariant" }` (`[NEW]`)
- `requireNotContains`:
  - `{ file: "src/stages/setup.ts", pattern: "summarizeSlug\\(ctx\\.task" }`
- **Wave 2A Gate Command (includes `[NEW]` suites):** `npx vitest run tests/multi-iteration-continuity.test.ts tests/spec-spine-and-cache-layout.test.ts tests/playbook-router.test.ts tests/tier-escalation-and-fastforward.test.ts tests/classify-stage.test.ts tests/setup.test.ts tests/graph-edges.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

### Phase 3B — `Wave 2B`: Grounding-First Graph, Dual-Tree `DeltaSpec`, Proof/CI Contracts & Early `FeatureDAG` + `MergeRefinery` (`P2`, `P3`)

- **Target Version:** `0.4.97`.
- **Goal:** Repair `.knowledge.json` `"assessment"` and `design?.docPath` wiring (`src/render/knowledge.ts:99-111`, `src/prompts.ts:351,356` with zero `design?.docs as string[]`), expand `specGroundingErrors` (`src/doc-validators.ts:354-378` with optional lazy `peerDependencies.typescript`), land `DeltaSpec` (`src/specs/delta-spec.ts` `[NEW]`), `src/ci/types.ts` `[NEW]` (`StageContext` import, `LOCAL_CI_EXIT_CODES` `{0, 2, 3, 4, 5, 6, 7, 64}`, `NOT_APPLICABLE` `lci2BootMigrateDoctor`), and `src/verification/proof.ts` `[NEW]` (`VerificationProof` + `canReuseProof` with normalized `invariants.json`) **before** `MergeRefinery`, and wire `FeatureDAG` (`epic-dag.json`), deadlock-free `HostResourceGovernor`, post-`SIGKILL` `OrphanReaper` (`~/.super-dev/active-leases.json` `[NEW]`), and `MergeRefinery` (`git commit-tree` + single-writer `invariants.json`/`features/*.md`/`docs/specs/`) into `src/stages/index.ts` and `src/stages/writers.ts`.
- **Pillars & Defects Remediated:** `P2`, `P3` · `D-28`..`D-29`, `D-33`, `GAP-2`..`GAP-7`, `ARCH-GAP-9`.
- **Requirements & ACs:** `REQ-34-011`..`REQ-34-014`, `REQ-34-020`, `REQ-34-025`, `REQ-34-034`..`REQ-34-035`, `REQ-34-039` · `AC-11`..`AC-14`, `AC-20`, `AC-25`, `AC-34`..`AC-35`, `AC-39`.
- **Scenario refs:** `SCENARIO-011`, `SCENARIO-012`, `SCENARIO-013`, `SCENARIO-014`, `SCENARIO-034` (`5` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** `TASK-2.3` ‖ (`TASK-2.4` -> `TASK-2.6`).
- **Key Modified / Created Files:**
  - Create: `src/specs/delta-spec.ts` `[NEW]`, `src/ci/types.ts` `[NEW]`, `src/verification/proof.ts` `[NEW]`, `src/dag/feature-dag.ts` `[NEW]`, `src/dag/resource-governor.ts` `[NEW]`, `src/dag/orphan-reaper.ts` `[NEW]`, `src/dag/merge-refinery.ts` `[NEW]`, `tests/grounding-and-knowledge.test.ts` `[NEW]`, `tests/delta-spec-archive.test.ts` `[NEW]`, `tests/feature-dag-and-refinery.test.ts` `[NEW]`.
  - Modify: `src/render/knowledge.ts`, `src/prompts.ts`, `src/doc-validators.ts`, `src/render/schemas.ts`, `src/stages/index.ts`, `src/stages/writers.ts`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`, `tests/version.test.ts`, `tests/arch-doc.test.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-011", "SCENARIO-012", "SCENARIO-013", "SCENARIO-014", "SCENARIO-034"]`
- `requireFiles`: `["src/specs/delta-spec.ts", "src/ci/types.ts", "src/verification/proof.ts", "src/dag/feature-dag.ts", "src/dag/resource-governor.ts", "src/dag/orphan-reaper.ts", "src/dag/merge-refinery.ts", "tests/grounding-and-knowledge.test.ts", "tests/delta-spec-archive.test.ts", "tests/feature-dag-and-refinery.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/render/knowledge.ts", pattern: "stage: \"assessment\"" }`
  - `{ file: "src/specs/delta-spec.ts", pattern: "applyDeltaSpecsToLivingTree" }` (`[NEW]`)
  - `{ file: "src/ci/types.ts", pattern: "LOCAL_CI_EXIT_CODES" }` (`[NEW]`)
  - `{ file: "src/verification/proof.ts", pattern: "mintVerificationProof" }` (`[NEW]`)
  - `{ file: "src/dag/orphan-reaper.ts", pattern: "reapDeadHostResourceLeases" }` (`[NEW]`)
  - `{ file: "src/dag/merge-refinery.ts", pattern: "MergeRefinery" }` (`[NEW]`)
- `requireNotContains`:
  - `{ file: "src/render/knowledge.ts", pattern: "stage: \"code-assessment\"" }`
  - `{ file: "src/prompts.ts", pattern: "design\\?\\.docs as string\\[\\]" }`
- **Wave 2B Gate Command (includes `[NEW]` suites):** `npx vitest run tests/grounding-and-knowledge.test.ts tests/delta-spec-archive.test.ts tests/feature-dag-and-refinery.test.ts tests/spec-grounding.test.ts tests/doc-validators.test.ts tests/prompts.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

### Phase 4 — `Wave 3`: Stage-9 House-Grammar TDD, `Wave 0` Lint/DFT Spine, `PhaseIntegrityLock`, Polyglot Gates & `35`-Agent Roster (`P4`)

- **Target Version:** `0.4.98`.
- **Goal:** Land Stage-9 enhancements inside `src/stages/implementation/` (`wave-scheduler.ts`, `brief-sharder.ts`, `phase-runner.ts`, `lint-synthesizer.ts`, `phase-integrity-lock.ts` `[NEW]` + extending `red-snapshot.ts` + updating `KNOWN_PARTS` `30 -> 35` in `tests/implementation-source-surface.test.ts`); enforce `Wave 0` `TestabilityAndSeamsContract` (`src/dft/contracts.ts` `[NEW]` with discriminated `TestControlPlaneSpecSchema`), ESLint v9 flat-config / `"ast-grep"` / `"structural-script"` `Wave 0` lints, and 7 `HarnessInvariants` (`src/lint/harness-invariants.ts` `[NEW]`); wire real-time `PreToolUse` + synchronous post-turn `verifyPhaseIntegrityPostTurn` + bounded `rebaselinePhaseIntegrityLock` (`MAX_PHASE_REBASELINES = 2`, seen-digest check) + `P2` `parseCollectedTestIds` (`["vitest", "list", ...filters, "--json"]` strictly last + compile-RED AST promotion); harden `deliverable.ts:657-663` (`SYMBOL_PATTERNS`) and `src/setup/bootstrap.ts:26-138`; split `src/prompts/{index,upstream,implementation,verification,ci}.ts` `[NEW]` (keeping `export function build*Prompt` wrappers in `src/prompts.ts`); retire the 3 dead unregistered `agents/*.md` files and register the 4 `[NEW]` specialists (`35/35` in `src/agents/register-agents.ts` + `src/stages/implementation/red-review-join.ts`, preserving `READ_ONLY_TOOLS` and `P11` `## Reading discipline`).
- **Pillar & Defects Remediated:** `P4` · `D-31`, `D-37`, `D-38`, `D-41a` (`<untrusted-context>`), `GAP-5`, `ARCH-GAP-7`, `ARCH-GAP-10`, `ARCH-GAP-11`, `PROMPT-01`..`PROMPT-11`, `HACK-01`, `HACK-03`, `HACK-04` (`D-34`..`D-36` verified FIXED in `v0.4.93`).
- **Requirements & ACs:** `REQ-34-015`..`REQ-34-019`, `REQ-34-032`..`REQ-34-036`, `REQ-34-040`, `REQ-34-043` · `AC-15`..`AC-19`, `AC-32`..`AC-36`, `AC-40`, `AC-43`.
- **Scenario refs:** `SCENARIO-015`, `SCENARIO-016`, `SCENARIO-017`, `SCENARIO-018`, `SCENARIO-019`, `SCENARIO-031`, `SCENARIO-035`, `SCENARIO-038` (`8` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** (`TASK-3.6` -> `TASK-3.7` -> `TASK-3.1`) ‖ `TASK-3.2` ‖ `TASK-3.8` ‖ `TASK-3.4` -> `TASK-3.3` -> `TASK-3.5`.
- **Key Modified / Created / Deleted Files:**
  - Create: `src/stages/implementation/wave-scheduler.ts` `[NEW]`, `src/stages/implementation/brief-sharder.ts` `[NEW]`, `src/stages/implementation/phase-runner.ts` `[NEW]`, `src/stages/implementation/lint-synthesizer.ts` `[NEW]`, `src/stages/implementation/phase-integrity-lock.ts` `[NEW]`, `src/lint/harness-invariants.ts` `[NEW]`, `src/dft/contracts.ts` `[NEW]`, `src/prompts/index.ts` `[NEW]`, `src/prompts/upstream.ts` `[NEW]`, `src/prompts/implementation.ts` `[NEW]`, `src/prompts/verification.ts` `[NEW]`, `src/prompts/ci.ts` `[NEW]`, `agents/red-test-reviewer.md` `[NEW]`, `agents/blind-verifier.md` `[NEW]`, `agents/interrogator.md` `[NEW]`, `agents/ci-doctor.md` `[NEW]`, `tests/wave-scheduler.test.ts` `[NEW]`, `tests/brief-sharder-and-fencing.test.ts` `[NEW]`, `tests/red-snapshot-lock.test.ts` `[NEW]`, `tests/phase-integrity-lock.test.ts` `[NEW]`, `tests/polyglot-gates-go-red.test.ts` `[NEW]`, `tests/agent-prompt-parity.test.ts` `[NEW]`, `tests/lint-first-enforcement.test.ts` `[NEW]`, `tests/dft-seams-and-control-plane.test.ts` `[NEW]`.
  - Modify: `src/stages/implementation/red-snapshot.ts`, `src/stages/implementation/stage.ts`, `src/stages/implementation/gate-suite.ts`, `src/stages/implementation/implementer-prompt.ts`, `src/stages/implementation/phase-reentry.ts`, `src/stages/implementation/red-review-join.ts`, `src/child-guards/safety-guard.ts`, `src/prompts.ts`, `src/fence.ts`, `src/workflow/agent-call-assembly.ts`, `src/agents.ts`, `src/agents/register-agents.ts`, `src/build-runner/gates/deliverable.ts`, `src/build-runner/gates/red-check.ts`, `src/build-runner/conventions.ts`, `src/setup/bootstrap.ts`, `src/team/raci.ts`, `agents/orchestrator.md`, `agents/spec-writer.md`, `agents/architecture-improver.md`, `agents/prototype-runner.md`, `agents/requirements-clarifier.md`, `agents/architecture-designer.md`, `agents/product-designer.md`, `agents/ui-ux-designer.md`, `agents/tdd-guide.md`, `agents/judge.md`, `agents/docs-executor.md`, `agents/code-reviewer.md`, `agents/lang/rust.md`, `skills/super-dev/SKILL.md`, `docs/usage.md`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`, `tests/implementation-source-surface.test.ts`, `tests/register-agents.test.ts`, `tests/prompt-control-contracts.test.ts`, `tests/team-raci.test.ts`, `tests/safety-guard.test.ts`, `tests/version.test.ts`, `tests/arch-doc.test.ts`.
  - Delete: `agents/qa-agent.md`, `agents/build-cleaner.md`, `agents/handoff-writer.md`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-015", "SCENARIO-016", "SCENARIO-017", "SCENARIO-018", "SCENARIO-019", "SCENARIO-031", "SCENARIO-035", "SCENARIO-038"]`
- `requireFiles`: `["src/stages/implementation/wave-scheduler.ts", "src/stages/implementation/brief-sharder.ts", "src/stages/implementation/phase-runner.ts", "src/stages/implementation/lint-synthesizer.ts", "src/stages/implementation/phase-integrity-lock.ts", "src/lint/harness-invariants.ts", "src/dft/contracts.ts", "src/prompts/index.ts", "src/prompts/upstream.ts", "src/prompts/implementation.ts", "src/prompts/verification.ts", "src/prompts/ci.ts", "agents/red-test-reviewer.md", "agents/blind-verifier.md", "agents/interrogator.md", "agents/ci-doctor.md", "tests/wave-scheduler.test.ts", "tests/brief-sharder-and-fencing.test.ts", "tests/red-snapshot-lock.test.ts", "tests/phase-integrity-lock.test.ts", "tests/polyglot-gates-go-red.test.ts", "tests/agent-prompt-parity.test.ts", "tests/lint-first-enforcement.test.ts", "tests/dft-seams-and-control-plane.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/stages/implementation/wave-scheduler.ts", pattern: "validateWaveDisjointness" }` (`[NEW]`)
  - `{ file: "src/stages/implementation/red-snapshot.ts", pattern: "verifyRedSnapshotLock" }`
  - `{ file: "src/stages/implementation/phase-integrity-lock.ts", pattern: "verifyPhaseIntegrityPostTurn" }` (`[NEW]`)
  - `{ file: "src/lint/harness-invariants.ts", pattern: "no-module-mutable-singleton" }` (`[NEW]`)
  - `{ file: "src/dft/contracts.ts", pattern: "TestabilityAndSeamsContract" }` (`[NEW]`)
  - `{ file: "src/fence.ts", pattern: "untrusted-context" }`
- `requireNotContains`:
  - `{ file: "agents/prototype-runner.md", pattern: "PROTOTYPE_COMPLETE" }`
  - `{ file: "src/prompts.ts", pattern: "buildQaPrompt" }`
  - `{ file: "src/prompts/upstream.ts", pattern: "buildQaPrompt" }` (`[NEW]`)
  - `{ file: "src/prompts/upstream.ts", pattern: "design\\?\\.docs as string\\[\\]" }` (`[NEW]`)
- **Wave 3 Gate Command (includes `[NEW]` suites):** `npx vitest run tests/wave-scheduler.test.ts tests/brief-sharder-and-fencing.test.ts tests/red-snapshot-lock.test.ts tests/phase-integrity-lock.test.ts tests/polyglot-gates-go-red.test.ts tests/agent-prompt-parity.test.ts tests/lint-first-enforcement.test.ts tests/dft-seams-and-control-plane.test.ts tests/implementation-source-surface.test.ts tests/register-agents.test.ts tests/prompt-control-contracts.test.ts tests/team-raci.test.ts tests/red-oracle.test.ts tests/symbol-gate.test.ts tests/hollow-assertion-guard.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

### Phase 5 — `Wave 4A`: 5-Layer Execution-Proved `Verify-DAG v2` & `P5` Non-Punishment (`P5`)

- **Target Version:** `0.4.99` (final patch value `99` before `0.5.1` rollover).
- **Goal:** Upgrade `src/stages/verify/{index,nodes,steps,evidence,boundary}.ts` (deleting dead `reviewLoopNode`/`reviewStageNode` in `verify/steps.ts:463,529` and `integrationLoopNode` in `verify/nodes.ts:343`) into **Risk-Adaptive `Verify-DAG v2` (`V0..V5`)**: budget-free `sensorTask` (`src/verification/sensors.ts` `[NEW]`), `V0.2` `0`-token `diff-hygiene.ts` `[NEW]` (`expiresOn` + external-contract comment keep-list) & polyglot `anti-cheat-ast.ts` `[NEW]`, `V0.3` `reachability-gate.ts` `[NEW]` (framework + `F0` globs + `ENOENT` fallback), `V1` `mutation-gate.ts` `[NEW]` (`mutmut` v2/v3 + Vitest Stryker flags + `P5` `CHECKER_DEGRADED`), `V2a` `.super-dev/runs/<runId>/holdout-cleanroom/` `[NEW]` `blind-holdout.ts` `[NEW]` (`bash` hard-blocked), `V2b` outside-worktree `statechart-gate.ts` `[NEW]` (`500`/`100k` caps), `V2c` `blast-radius-gate.ts` `[NEW]`, `V2d` `parity-benchmark-gate.ts` `[NEW]`, `V3` `verify-profile.ts` `[NEW]` + polyglot `lifecycle.ts:291-312,416-419`, `V4` `rubfake-sieve.ts` `[NEW]` + discriminated `shell: false` allowlisted `interrogate.ts` `[NEW]`, and `V5` `ThreeWayFaultRoute` (`MAX_PROBE_REFINEMENTS = 2`) + `src/extension/escalation.ts:184-216` `.pause-checkpoint.json` checkpoints.
- **Pillar & Defects Remediated:** `P5` · `D-04b`, `D-14` residual, `D-25`, `D-39`..`D-40`, `D-41b`, `D-42`, `D-44`, `ARCH-GAP-8`, `ARCH-GAP-10`, `ARCH-GAP-11`, `HACK-02`, `HACK-04`.
- **Requirements & ACs:** `REQ-34-020`..`REQ-34-024`, `REQ-34-032`..`REQ-34-035`, `REQ-34-041`..`REQ-34-042`, `REQ-34-044` · `AC-20`..`AC-24`, `AC-32`..`AC-35`, `AC-41`..`AC-42`, `AC-44`.
- **Scenario refs:** `SCENARIO-020`, `SCENARIO-021`, `SCENARIO-022`, `SCENARIO-023`, `SCENARIO-024`, `SCENARIO-036`, `SCENARIO-037`, `SCENARIO-039` (`8` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** (`TASK-4.1` ‖ `TASK-4.2` ‖ `TASK-4.3` ‖ `TASK-4.4` ‖ `TASK-4.10` ‖ `TASK-4.11` ‖ `TASK-4.12`) -> `TASK-4.5`.
- **Key Modified / Created Files:**
  - Create: `src/verification/sensors.ts` `[NEW]`, `src/verification/interrogate.ts` `[NEW]`, `src/verification/verify-profile.ts` `[NEW]`, `src/verification/diff-hygiene.ts` `[NEW]`, `src/verification/anti-cheat-ast.ts` `[NEW]`, `src/verification/reachability-gate.ts` `[NEW]`, `src/verification/mutation-gate.ts` `[NEW]`, `src/verification/blind-holdout.ts` `[NEW]`, `src/verification/statechart-gate.ts` `[NEW]`, `src/verification/blast-radius-gate.ts` `[NEW]`, `src/verification/parity-benchmark-gate.ts` `[NEW]`, `src/verification/rubfake-sieve.ts` `[NEW]`, `tests/verification-proof-sensors.test.ts` `[NEW]`, `tests/interrogate-repro-gate.test.ts` `[NEW]`, `tests/verify-profile-polyglot.test.ts` `[NEW]`, `tests/mutation-and-blind-holdout.test.ts` `[NEW]`, `tests/statechart-blast-and-rubfake.test.ts` `[NEW]`, `tests/anti-cheat-and-reachability.test.ts` `[NEW]`.
  - Modify: `src/nodes.ts`, `src/helpers.ts`, `src/review-findings.ts`, `agents/adversarial-reviewer.md`, `src/stages/lifecycle.ts`, `src/render/schemas.ts`, `src/stages/verify/index.ts`, `src/stages/verify/nodes.ts`, `src/stages/verify/steps.ts`, `src/stages/verify/evidence.ts`, `src/stages/verify/boundary.ts`, `src/extension/escalation.ts`, `src/escalation.ts`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`, `tests/version.test.ts`, `tests/arch-doc.test.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-020", "SCENARIO-021", "SCENARIO-022", "SCENARIO-023", "SCENARIO-024", "SCENARIO-036", "SCENARIO-037", "SCENARIO-039"]`
- `requireFiles`: `["src/verification/sensors.ts", "src/verification/interrogate.ts", "src/verification/verify-profile.ts", "src/verification/diff-hygiene.ts", "src/verification/anti-cheat-ast.ts", "src/verification/reachability-gate.ts", "src/verification/mutation-gate.ts", "src/verification/blind-holdout.ts", "src/verification/statechart-gate.ts", "src/verification/blast-radius-gate.ts", "src/verification/parity-benchmark-gate.ts", "src/verification/rubfake-sieve.ts", "tests/verification-proof-sensors.test.ts", "tests/interrogate-repro-gate.test.ts", "tests/verify-profile-polyglot.test.ts", "tests/mutation-and-blind-holdout.test.ts", "tests/statechart-blast-and-rubfake.test.ts", "tests/anti-cheat-and-reachability.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/verification/sensors.ts", pattern: "sensorTask" }` (`[NEW]`)
  - `{ file: "src/verification/interrogate.ts", pattern: "reproArgv" }` (`[NEW]`)
  - `{ file: "src/verification/reachability-gate.ts", pattern: "runEntrypointReachabilityGate" }` (`[NEW]`)
  - `{ file: "src/verification/blind-holdout.ts", pattern: "runBlindHoldoutAndPbtGate" }` (`[NEW]`)
  - `{ file: "src/verification/rubfake-sieve.ts", pattern: "applyRubFakeSieve" }` (`[NEW]`)
  - `{ file: "src/helpers.ts", pattern: "reviewFindingHighSeverity" }`
- `requireNotContains`:
  - `{ file: "src/stages/verify/steps.ts", pattern: "export const reviewStageNode" }`
  - `{ file: "src/stages/verify/nodes.ts", pattern: "export const integrationLoopNode" }`
- **Wave 4A Gate Command (includes `[NEW]` suites):** `npx vitest run tests/verification-proof-sensors.test.ts tests/interrogate-repro-gate.test.ts tests/verify-profile-polyglot.test.ts tests/mutation-and-blind-holdout.test.ts tests/statechart-blast-and-rubfake.test.ts tests/anti-cheat-and-reachability.test.ts tests/verify.test.ts tests/verify-loop-gating.test.ts tests/lifecycle.test.ts tests/escalation.test.ts tests/extension-escalation.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc --noEmit`

---

### Phase 6 — `Wave 4B`: Proof-Carrying 5-Surface `local-ci` Engine, CAS Flight Recorder, CLI Subcommands & `eval-layer` (`P6`, `P7`)

- **Target Version:** **`0.5.1`** (`AGENTS.md:89-93` patch `99` rolls over to minor `5`, patch `1` — NEVER `0.4.100` or `0.5.0`).
- **Goal:** Deliver 100% hermetic polymorphic 5-surface local CI (`src/ci/{detect,web-compose-adapter,mobile-emulator-adapter,desktop-native-adapter,cli-and-library-adapters,local-ci}.ts` `[NEW]` building on `src/ci/types.ts` `[NEW]`: `P2` Docker-NDJSON vs Podman-JSON `ps`/`port`, cross-OS `-pgid`/Job Object/`lsof`/`ss`/`netstat`, `NOT_APPLICABLE` `lci2BootMigrateDoctor` on `LibraryPackageAdapter`, `LOCAL_CI_EXIT_CODES` `{0, 2, 3, 4, 5, 6, 7, 64}`, guaranteed teardown, and `canReuseProof` Case A/B); complete the `node:sqlite` (`{ timeout: 5_000 }`) Flight Recorder (`src/flight-recorder/{span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]` + `src/child-guards/telemetry-guard.ts` `[NEW]`, `{ pid, processStartEpochMs, ownerToken }` locks, pre-purge handle close + `walBytesAfterPurge === 0`, `<repoSlug>`-partitioned `learned.json` `[NEW]` + `global-learned.json` `[NEW]` preserving `containsCanary`, `RefusedUnscrubbedRepoExport` harvester); fold `/correct` `RulePromoter` (`src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`), `/no-prose` 3-arm blinded ablation (`src/evolution/eval-layer/ablation.ts` `[NEW]` with `crashedOrTimedOutReplicates` & `judgeLengthCorrelation`), and `postmortem-replay.ts` `[NEW]` (`src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`) into `src/evolution/eval-layer/` & `src/render/reflection.ts`; wire synchronous `0`-LLM `ParsedSuperDevCommand` routing in `src/extension/tool-args.ts` & `src/extension.ts`; emit clean `./dist` via `tsconfig.build.json` `[NEW]` (`"allowImportingTsExtensions": false, "rewriteRelativeImportExtensions": true, "rootDir": "./src"`); and execute final `0.5.1` release sync.
- **Pillars & Defects Remediated:** `P6`, `P7` · `D-27b`, `D-43a`, `D-43b` residuals, `ARCH-GAP-5`, `ARCH-GAP-6`, `ARCH-GAP-7`, `ARCH-GAP-12`, `RUL-34-02`, `RUL-34-06`.
- **Requirements & ACs:** `REQ-34-025`..`REQ-34-027`, `REQ-34-030`, `REQ-34-032`..`REQ-34-035`, `REQ-34-037`, `REQ-34-045` · `AC-25`..`AC-27`, `AC-30`, `AC-32`..`AC-35`, `AC-37`, `AC-45`.
- **Scenario refs:** `SCENARIO-025`, `SCENARIO-026`, `SCENARIO-029`, `SCENARIO-030`, `SCENARIO-032`, `SCENARIO-040` (`6` scenarios — within `<= 8` phase limit).
- **Tasks (`08-task-list.md`):** (`TASK-4.6` -> `TASK-4.7`) ‖ (`TASK-4.9` -> `TASK-4.13`) -> `TASK-4.8`.
- **Key Modified / Created Files:**
  - Create: `src/ci/detect.ts` `[NEW]`, `src/ci/web-compose-adapter.ts` `[NEW]`, `src/ci/mobile-emulator-adapter.ts` `[NEW]`, `src/ci/desktop-native-adapter.ts` `[NEW]`, `src/ci/cli-and-library-adapters.ts` `[NEW]`, `src/ci/local-ci.ts` `[NEW]`, `.super-dev/local-ci.json` `[NEW]`, `src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`, `src/evolution/eval-layer/ablation.ts` `[NEW]`, `src/flight-recorder/span-recorder.ts` `[NEW]`, `src/flight-recorder/sqlite-index.ts` `[NEW]`, `src/flight-recorder/retention-archiver.ts` `[NEW]`, `src/flight-recorder/inspect-and-harvest.ts` `[NEW]`, `src/child-guards/telemetry-guard.ts` `[NEW]`, `src/evolution/eval-layer/postmortem-replay.ts` `[NEW]`, `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`, `tsconfig.build.json` `[NEW]`, `tests/local-ci-web-and-detect.test.ts` `[NEW]`, `tests/local-ci-mobile-and-desktop.test.ts` `[NEW]`, `tests/rule-promoter-and-ablation.test.ts` `[NEW]`, `tests/flight-recorder-and-sqlite-index.test.ts` `[NEW]`, `tests/govern-telemetry-and-evals.test.ts` `[NEW]`.
  - Modify: `src/stages/writers.ts`, `src/evolution/eval-layer/index.ts`, `src/evolution/sigma-bands.ts`, `src/agents/delegation-backend.ts`, `src/agents/pi-agent-core-backend.ts`, `src/agents/agent-runtime/thinking.ts`, `src/workflow/usage-accounting.ts`, `src/workflow.ts`, `src/nodes.ts`, `src/render/cleanup.ts`, `src/render/reflection.ts`, `src/render/learned.ts`, `src/render/super-dev-dir.ts`, `src/extension/tool-args.ts`, `src/extension.ts`, `src/version.ts`, `package.json`, `package-lock.json`, `docs/ARCHITECTURE.md`, `tests/eval-layer.test.ts`, `tests/structure.test.ts`, `tests/self-improving.test.ts`, `tests/version.test.ts`, `tests/arch-doc.test.ts`.

#### Test deliverables (enforced contract)
- `requireScenarios`: `["SCENARIO-025", "SCENARIO-026", "SCENARIO-029", "SCENARIO-030", "SCENARIO-032", "SCENARIO-040"]`
- `requireFiles`: `["src/ci/detect.ts", "src/ci/web-compose-adapter.ts", "src/ci/mobile-emulator-adapter.ts", "src/ci/desktop-native-adapter.ts", "src/ci/cli-and-library-adapters.ts", "src/ci/local-ci.ts", "src/lint/rule-promoter.ts", "src/evolution/eval-layer/ablation.ts", "src/flight-recorder/span-recorder.ts", "src/flight-recorder/sqlite-index.ts", "src/flight-recorder/retention-archiver.ts", "src/flight-recorder/inspect-and-harvest.ts", "src/child-guards/telemetry-guard.ts", "src/evolution/eval-layer/postmortem-replay.ts", "src/evolution/eval-layer/fixtures/postmortems.json", "tsconfig.build.json", "tests/local-ci-web-and-detect.test.ts", "tests/local-ci-mobile-and-desktop.test.ts", "tests/rule-promoter-and-ablation.test.ts", "tests/flight-recorder-and-sqlite-index.test.ts", "tests/govern-telemetry-and-evals.test.ts"]` (all `[NEW]`)
- `requireContains`:
  - `{ file: "src/ci/web-compose-adapter.ts", pattern: "parseComposePsJsonOutput" }` (`[NEW]`)
  - `{ file: "src/ci/desktop-native-adapter.ts", pattern: "kAXPressAction" }` (`[NEW]`)
  - `{ file: "src/flight-recorder/sqlite-index.ts", pattern: "SQLITE_BUSY_TIMEOUT_MS" }` (`[NEW]`)
  - `{ file: "src/lint/rule-promoter.ts", pattern: "RuleEnforcementEntry" }` (`[NEW]`)
  - `{ file: "src/extension/tool-args.ts", pattern: "ParsedSuperDevCommand" }`
  - `{ file: "src/render/cleanup.ts", pattern: "updateStats\\(runDir: string\\)" }`
- `requireNotContains`:
  - `{ file: "src/render/cleanup.ts", pattern: "entry\\.gate\\?\\.pass === false" }`
- **Wave 4B & Final Release Gate Command (includes `[NEW]` suites):** `npx vitest run tests/local-ci-web-and-detect.test.ts tests/local-ci-mobile-and-desktop.test.ts tests/rule-promoter-and-ablation.test.ts tests/flight-recorder-and-sqlite-index.test.ts tests/govern-telemetry-and-evals.test.ts tests/eval-layer.test.ts tests/structure.test.ts tests/version.test.ts tests/arch-doc.test.ts && npx tsc -p tsconfig.build.json && npx tsc --noEmit && npm test`

---

## 3. Migration, Backward Compatibility & Rollback Strategy

1. **Incremental Landability & `1..99` SemVer Rollover (`AGENTS.md:89-93`):** Every phase (`Wave 0` `0.4.94` -> `Wave 1` `0.4.95` -> `Wave 2A` `0.4.96` -> `Wave 2B` `0.4.97` -> `Wave 3` `0.4.98` -> `Wave 4A` `0.4.99` -> `Wave 4B` **`0.5.1`**) compiles cleanly under `npx tsc --noEmit`, passes 100% of existing + newly added Vitest suites, updates `src/version.ts`, `package.json`, `package-lock.json` (`version` + `packages[""].version`), and `tests/version.test.ts`, and regenerates `docs/ARCHITECTURE.md` via `npm run arch:doc`. If any phase introduces an unexpected regression, `git revert` cleanly rolls back that phase without corrupting prior phase fixes.
2. **Safe Delivery & State Defaults (`RUL-34-01` .. `RUL-34-06`):**
   - `localCiMode` defaults to polymorphic `"auto"` (`RUL-34-02`), composing `WebComposeAdapter`, `MobileEmulatorAdapter`, `DesktopNativeAdapter`, `CliPtyAdapter`, and `LibraryPackageAdapter` (sweeping dead-owner leases via `OrphanReaper` at preflight and escalating cleanly with `RUNTIME_INFRA_UNAVAILABLE` exit `7` when required host infra is absent).
   - `RunContext.resolveStateFile` delegates to `stateFileFor` (`src/state/state-root.ts:163-182`, `RUL-34-03`), supporting both externalized `~/.super-dev/state/<project-key>/<spec-id>/` and fail-closed in-spec fallback while keeping `.super-dev/invariants.json` `[NEW]` as an opt-in committed Decision Tombstone file (written exclusively at single-writer `MergeRefinery`/`S6`, unlike ephemeral `.super-dev/runs/` `[NEW]`).
   - Cross-stage 4-state `rewindWorktreeToStageCheckpoint` (folded into `src/stages/checkpoint-rollback.ts`, `RUL-34-04`) archives and `fsyncSync`-flushes all four discarded Stage 9/10 working-copy states (`<specDir>/replan-archive/replan-<N>.committed.patch` `[NEW]`, `<specDir>/replan-archive/replan-<N>.staged.patch` `[NEW]`, `<specDir>/replan-archive/replan-<N>.unstaged.patch` `[NEW]`, `lstatSync`-validated `32/128 MiB` `<specDir>/replan-archive/replan-<N>.untracked.tar.zst` `[NEW]`, and `<specDir>/replan-archive/replan-<N>.patch` `[NEW]`, snapshotting non-empty blobs into CAS via `putCasBlob`) before running `git reset --hard <preStageHeadOid>`.
   - Spec 34's own specification directory (`docs/specifications/34-next-gen-agentic-sdlc/00..08`) retains the 9-file layout so `v0.4.93`'s `src/doc-validators.ts` gates validate it directly today (`RUL-34-05`), while `pi-super-dev` v2 runs emit canonical `spec-spine.json` `[NEW]` + deterministic 3-view (`01-contract.md` `[NEW]`, `02-design.md` `[NEW]`, `03-tasks.md` `[NEW]`) artifacts bridged into legacy stage readers via `src/specs/spine-bridge.ts` `[NEW]`.
   - `FlightRecorderPrivacyConfig` (`0` remote servers/uploads; switched synchronously via `/super-dev logs mode <full|full-raw|metadata-only>`) defaults to `DEFAULT_CAPTURE_MODE = "full"` (`16 MiB`-capped `0600` `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]` with `SECRET_ENV_NAME_RE` literal `replaceAll` masking, `allowUnmaskedSecrets`-gated `"full-raw"`, and zero-blob `"metadata-only"` opt-out), paired with `DatabaseSync` `{ timeout: 5_000 }`, `{ pid, processStartEpochMs, ownerToken }` locks, pre-purge handle close + `walBytesAfterPurge === 0` `purgeFlightRecorderData`, and AST-scrubbed `harvestFailedRunToEvalFixture` (`src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`, `RUL-34-06`).
   - Zero target-repository `.github/workflows` files (if any; `pi-super-dev` itself ships zero GitHub Actions) are created or modified (`Non-Goal 3` in `01-requirements.md`).
