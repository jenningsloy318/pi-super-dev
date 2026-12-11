# Design & Target Architecture: Next-Generation Agentic SDLC (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `05-architecture.md`
- **Date:** `2026-12-11`
- **Designer:** `super-dev:architecture-designer`
- **Baseline Version:** `v0.4.93` (`src/version.ts:12,24`, `origin/main` `75bd54e` / `HEAD` `e53d57b`: `194` non-test `src/**/*.ts` modules, `309` `.test.ts` suites, `34` `agents/*.md` [`31` registered + `3` dead] + `5` `agents/lang/*.md`)
- **Target Release Sequence:** `0.4.94 -> 0.4.95 -> 0.4.96 -> 0.4.97 -> 0.4.98 -> 0.4.99 -> 0.5.1` (`AGENTS.md:89-93` `1..99` patch rollover across `7` shippable phases)

> **Spec 33 Grounding Rule:** Every file path without `[NEW]` in this architecture document refers to a verified file present in repository `HEAD` (`v0.4.93`, `e53d57b`) or an explicitly labeled `docs/references/pstack/` / `docs/requirement/sdlc/` reference file. Every proposed module, manifest, config, or runtime artifact introduced by Spec 34 carries an explicit `[NEW]` marker (**exact `59` `[NEW]` `src/**/*.ts` modules**, expanded with zero brace globs in §9.1).

---

## Summary & Design North Star

`pi-super-dev` (`v0.4.93`) fails or stalls on **77.1% of real-world runs** (`37/48` in `~/.super-dev/stats.json`) — while destructively `rmSync`-erasing **95.8% (`46/48`) of historical run logs** (`src/render/cleanup.ts:21-58`) — because even after `v0.3.x..v0.4.93`'s internal module splits, it still executes a **rigid 18-stage serial prose waterfall** (`src/stages/index.ts:160-224`) with **14–17× cold repo re-explorations**, **6× duplicate prose restatements**, **KV-cache prefix invalidation**, **7 process-global mutable singletons**, **single-feature monolithic worktrees**, **missing Day-1 application testability hooks**, **visible-test-only verification**, **zero hermetic 5-surface local CI**, and **observability amnesia + Iteration $1 \to 30$ continuity decay**.

> **Design North Star:** **Architectural clarity, high signal-to-noise ratio, and zero context rot come FIRST — 80%+ token and dollar cost reduction (`76–86%`) is the natural mathematical outcome of clean orthogonal boundaries, explore-once codebase grounding, single-source `spec-spine.json` `[NEW]` contracts, and 4-layer KV-cache prefix alignment, NEVER arbitrary truncation or reasoning downgrades.**
>
> **Bootstrap & Bridge Compatibility (`RUL-34-05`, `V-P1-05`):** Spec 34's own proposal package (`00-findings-dossier.md`..`08-task-list.md`) uses the 9-file legacy layout for `v0.4.93` `src/doc-validators.ts` compatibility, while `src/specs/spine-bridge.ts` `[NEW]` (`hydratePipelineStateFromSpine` + `renderSpineViews`) bridges v2 `<specDir>/spec-spine.json` `[NEW]`, `BugfixPin`, and `QuickSpec` seamlessly into both the 3-view human Markdown outputs (`01-contract.md` `[NEW]`, `02-design.md` `[NEW]`, `03-tasks.md` `[NEW]`) and all existing stage/gate readers (`src/stages/implementation/run-prepare.ts`, `src/helpers.ts`, `src/review/contract-validators.ts`, `src/convergence-ledger.ts`, `src/stages/verify/steps.ts`, `src/stages/writers.ts`).

Spec 34 composes cleanly onto `v0.4.93`'s shipped subsystems (`src/stages/implementation/`, `src/stages/verify/`, `src/stages/checkpoint-rollback.ts`, `src/harness-paths.ts`, `src/state/state-root.ts`, `src/routing/`, `src/review/`, `src/convergence-economy/`, `src/evolution/eval-layer/`) across **6 Orthogonal Macro-Stages (`S1`–`S6`) + Outer Epic Lanes (`E0`/`E1`)**, **7 Architectural Pillars (`P1`–`P7`)**, and **5 Delivery Waves (`Wave 0`–`Wave 4`, 7 shippable phases)**:

1. **Hierarchy of Enforcement (`pstack` `/correct` & `/no-prose`):** *Architecture -> Branded Types (`LocalCiReadyProof`, `VerificationProof`, `StageOutcome<T>`) -> Common-Ancestor Leaf Schemas (`src/contracts/spec34-leaf-schemas.ts` `[NEW]`) -> Mutation-Proved Lint/AST, Continuity Tombstones & Computational Sensors (`phase-integrity-lock`, `lint-synthesizer`, `harness-invariants`, `invariants-ledger`, `diff-hygiene`, `anti-cheat-ast`, `reachability-gate`, `mutation-gate`, `blind-holdout`, `statechart-gate`, `blast-radius-gate`, `rubfake-sieve`, `local-ci`) -> Behavior Tests -> Blinded-Ablation Prose Survivors Last (`src/evolution/eval-layer/ablation.ts` `[NEW]`)*.
2. **Mechanical Enforcement & Clean-Room Separation (`P4`):** Prompts are advisory; invariants hold via `PreToolUse` + post-turn `verifyPhaseIntegrityPostTurn` SHA-256/porcelain gates, self-contained `src/child-guards/safety-guard.ts`, and `.super-dev/runs/<runId>/holdout-cleanroom/` `[NEW]` isolation (`bash` hard-blocked on `blind-verifier` and `*-reviewer` registrations).
3. **Fail-Closed Work Evidence vs. Fail-Open Checker Faults (`P5`):** Deterministic build/test/anti-cheat/reachability failures on the work fail closed (`NOT_VERIFIED`), whereas unavailable or crashing optional checkers (`V1.2`/`V2a`/`V2b`/`V2d`, optional `typescript` peer API) degrade honestly to `CHECKER_DEGRADED` without punishing valid work.
4. **Zero Process-Global Run State & Enumerated Concurrency/Loop Bounds (`P3`, `P8`):** Every workflow and parallel feature lane executes inside an isolated `RunContext` (`src/context/run-context.ts` `[NEW]`), governed by explicit `P3` failure-path and `P8` composite loop-bound proofs (§8).
5. **Untrusted Data Containment (`P1`, `P2`):** External web pages, `.knowledge.json`, user notes, `learned.json` lessons, and `local-ci` logs cross prompt boundaries exclusively inside `<untrusted-context>` fences (`src/fence.ts`, `REQ-34-033`) and cross CLI boundaries via `shell: false` `execFile`/`spawn` argument arrays + positive runner allowlists.

---

## 1. Pillar 1 (`P1`) — `RunContext` Isolation, Common-Ancestor Schemas, `StageOutcome<T>` & Unified Delegation Boundary

**Remediates:** `D-01`..`D-06`, `D-09`, `D-11`, `D-16`, `D-20`, `D-22`, `D-24`, `D-26`, `D-27a`, `D-41a` (`REQ-34-001`..`REQ-34-006`; preserves fixed `D-07`, `D-08`, `D-13`).

```
BEFORE (v0.4.93 — 7 Module Singletons, Hijacked pi-agent-core Input Bus & {} Error Swallowing)
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ Host Process Globals: activeRun · inFlight (extension.ts:66,72) · heldRunLockPath (:20)  │
│                       activeTracker (:630) · currentRunDir (:276) · seqCache (:158)      │
│                       judge.{signatureCalls,runCalls} (:168) · process.env (env-files:18)│
└───────────────┬───────────────────────────────────────────┬──────────────────────────────┘
                │ event-handlers.ts:31 (NO rootSessionId!)  │ nodes.ts:904 writerTask()
                ▼                                           ▼
  pi-agent-core-backend.ts:337,394 prompts      result.error / renderAndWrite()===null
  hijacked into .user-notes.json -> O(2^n)!     swallowed via `return result.control ?? {}`!

AFTER (Spec 34 — RunContext, Zero-Cycle Leaf Schemas, StageOutcome<T> & Live v0.4.93 Guards)
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ Common-Ancestor Leaf Contracts: src/contracts/spec34-leaf-schemas.ts [NEW] ("typebox"-only│
│  0 internal imports -> 0 cross-wave forward imports & 0 task cycles across Waves 1..4B!) │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ RunContext (src/context/run-context.ts [NEW])                                            │
│  • runId (UUIDv4) · rootSessionId · runDir (immutable) · stateRootMode ("spec-dir"|"ext")│
│  • envOverrides: ReadonlyMap<string,string> (pure; host process.env NEVER mutated)       │
│  • llmBudget (agent-only) · judgeBudget · seqCounters · heldLockPaths · activeTracker    │
│  • abortController linked via AbortSignal.any([options.signal, localAbort.signal])       │
└───────────────┬─────────────────────────────┬────────────────────────────┬───────────────┘
                ▼                             ▼                            ▼
  Session-ID & Source Guard      StageOutcome<T> & RouteBackSignal   Delegation + Agent-Core Parity
  (event-handlers.ts +           (src/contracts/stage-outcome.ts     (delegation-backend.ts +
   pi-agent-core-backend.ts)      [NEW], nodes.ts, routing/walker.ts) pi-agent-core-backend.ts +
  • `{ source: "extension" }`    • status: "ok" | "failed" |          safety-guard.ts +
    + `noExtensions: true`         "skipped" | "paused" |             telemetry-guard.ts [NEW])
  • Captures ONLY interactive      "cancelled" | "replan"            • 100% relative-import-free
    rootSessionId inputs         • Replaces run-status.ts:82 substr    `realpathSync` + extraWriteRoots
```

- **Single-Source Path & State Registration (`src/harness-paths.ts:82-159`, `src/state/state-root.ts:163`, `src/setup/env-files.ts:94-122`, `V-P1-07`):** Never adds local basename sets to `src/helpers.ts`; registers `.pause-checkpoint.json`, `checkpoint-ledger.jsonl`, `epic-dag.json`, `verification-proof.json`, `local-ci-proof.json`, and `spec-spine.json` in `HARNESS_FILE_ROLES` + `stateFileFor`, fixes `src/routing/walker.ts:159` to call `stateFileFor(specDir, ARTIFACT_REVISIONS_FILE)`, and excludes `.super-dev/runs/` in `excludeCopiedEnvFiles` + `ensureRuntimeStateUntracked`.

---

## 2. Pillar 2 (`P2`) — 6 Orthogonal Macro-Stages (`S1`–`S6`), `SpecArtifactBridge` & 4-Layer KV-Cache Alignment

**Remediates:** `D-17`, `D-30`, `D-32`, `GAP-1`, `ARCH-GAP-1`, `ARCH-GAP-8` (`REQ-34-007`..`REQ-34-010`, `REQ-34-031`, `REQ-34-038`).

### 2.1 Comparative Topology: `v0.4.93` 18-Stage Waterfall vs. Bridged 6 Macro-Stages (`S1`–`S6`)

```
BEFORE (v0.4.93 — 18 Nominal Stages, Worktree Created Before Tier-0 Check & Ungrounded Classify)
setup(+summarizeSlug) ─► classify(blind!) ─► req⇄rev(6x) ─► bdd⇄rev(5x) ─► research(4x) ─► [debug]
  ─► assessment(too late!) ─► design⇄rev ─► prototype(post-design!) ─► spec⇄rev(writes 3 dup MDs!)
  ─► impl(+LLM summary) ─► verify ─► docs ─► preMergeBuild ─► cleanup ─► merge(LLM!) ─► mergeVerify

AFTER (Spec 34 — Ground-Before-Route S1..S6 + src/specs/spine-bridge.ts [NEW] Dual-Topology Bridge)
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ S1: GROUND & ROUTE (Read-Only Before Worktree Allocation! V-P1-04, V-P1-05, V-P1-10)                    │
│  • S1.0 (0-tok): `orphan-reaper.ts` [NEW] sweep + Committed-Spec Fast-Forward (`01..34` or `spec-spine`)│
│  • S1.1: Warm <200ms `repo-map-cache.ts` [NEW] + `invariants-ledger.ts` [NEW] -> `context-pack.ts` [NEW]│
│  • S1.2: `playbook-router.ts` [NEW] (*after* `RepoContextPack`!) -> `{ ComplexityTier, PlaybookRoute }` │
└────┬────────────────────┬─────────────────────────┬───────────────────────────┬─────────────────────────┘
     │ Tier 0:            │ Committed Valid Spec?   │ Tier 1: "fast-fix"        │ Tier 2 / Tier 3
     │ "investigation"    │ (`spine-bridge.ts` [NEW]│ (Allocates worktree NOW;  │ ("lite-feature"/"full-sdlc"
     ▼ (`isReadOnly=true`)│  hydrates `state.spec`) │  4 active stages + S6)    │  allocates worktree/epic)
 [Cited Answer & Exit]    │                         ▼                           ▼
 (0 worktrees, 0 writes!) │                ┌──────────────────┐      ┌────────────────────────────────────┐
                          │                │ S2: BugfixPin    │      │ S2: SPECIFY CONTRACT               │
                          │                │ (`BugfixPinSchema│      │ • Inline ADDED/MODIFIED/REMOVED    │
                          │                │  ` -> bridged!)  │      │   EARS + BDD + observableSurface   │
                          │                └────────┬─────────┘      │ • 1-shot HITL or RulingsLedger     │
                          │                         │                └─────────────────┬──────────────────┘
                          │                         │ (`escalateTier` ──► S3)          │ (Tier 2 fuses S2+S3
                          │                         │                                  │  `QuickSpecSchema`!)
                          │                         │                                  ▼
                          │                         │                ┌────────────────────────────────────┐
                          │                         │                │ S3: ARCHITECT & PLAN WAVES         │
                          │                         │                │ • S3.1 [cond. parallel]: Grounded  │
                          │                         │                │   Research (R-EXT-DEPS) || /tmp    │
                          │                         │                │   Throwaway Spike (R-EMPIRICAL-FORK)│
                          │                         │                │ • S3.2: ADRs + DFT Seams + Wave0   │
                          │                         │                │   Lints + ID-only TaskWavePlan     │
                          │                         │                │ • S3.3: 0-tok `analyzeSpecSpine()` │
                          │                         │                │   ──► 1 Cross-Vendor SpecGateReview│
                          │                         │                │   (`SpinePatch` max 2 attempts!)   │
                          │                         │                │ • `spine-bridge.ts` [NEW] renders  │
                          │                         │                │   `01-contract/02-design/03-tasks` │
                          │                         │                └─────────────────┬──────────────────┘
                          └─────────────────────────┴──────────────────────────────────┤
                                                                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ S4: EXECUTE (Wave-0 DFT/Type/Lint Spine Lock ──► Parallel Disjoint Sub-Worktree Locked TDD + 0-tok Git) │
└───────────────────────────────────────────────────────────┬─────────────────────────────────────────────┘
                                                            ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ S5: VERIFY & LOCAL-CI (Build-First Risk-Adaptive Verify-DAG v2 [V0..V5] + Polymorphic 5-Surface CI)     │
└───────────────────────────────────────────────────────────┬─────────────────────────────────────────────┘
                                                            ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ S6: LAND & DISTILL (0 LLM Tokens Default: Single-Writer DeltaSpec + Invariant Sync + <50ms              │
│     canReuseProof Survival + Deterministic `git merge --no-ff` + index.sqlite [NEW] / .flight.zst)      │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 4-Layer KV-Cache Alignment, Layer-3 Lessons, MCP `2026-07-28` Sorting & `READ_ONLY_TOOLS` Contract (`V-P1-12`, `V-P2-02`)

```
src/prompts/cache-layout.ts [NEW]: 82-88% Cross-Stage Cache Hit Rate, Zero Layer-1 Self-Invalidation
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ LAYER 0: IMMUTABLE HARNESS KERNEL (Byte-Identical Per Backend Mode Across the Entire Run)               │
│  • `canonicalizeRunToolRegistry`: lexicographically sorts active + dynamic + MCP `2026-07-28`           │
│    `tools/list` catalogs ONCE per run (routing MCP MRTR `resultType: "input_required"` via escalation). │
│  • Backend-Safe Tool Policy (`V-P1-12`):                                                                │
│    - On `pi-agent-core` (host tools present): full sorted catalog with `"Mask, Don't Remove"` hooks.    │
│    - On `pi-subagents` `*-reviewer` & `READ_ONLY_AGENTS`: preserves `v0.3.92` `READ_ONLY_TOOLS`         │
│      (`["read", "grep", "find", "ls"]` — NEVER declaring `"bash"`, preventing bash-less host crashes!). │
│  • Static System Kernel (`cache-layout.ts` [NEW], zero per-role text, zero lessons, zero timestamps).   │
├───────────────────────────────────────────────────────────────────────────────── [CACHE BREAKPOINT #1] ─┤
│ LAYER 1: FROZEN RUN CONTEXT (100% Static After S1 Across All Roles & Stages — ZERO Lessons Here!)       │
│  • Fenced User Task + Frozen `RepoContextPack` + Snapshot `AGENTS.md` (canonical JSON, zero timestamps) │
├───────────────────────────────────────────────────────────────────────────────── [CACHE BREAKPOINT #2] ─┤
│ LAYER 2: FROZEN CANONICAL SPINE (Static Across All S4 Waves & S5 Verify Calls)                          │
│  • Accepted `<specDir>/spec-spine.json` [NEW] (`src/specs/spec-spine.ts` [NEW], zero `generatedAt` ts)  │
├───────────────────────────────────────────────────────────────────────────────── [CACHE BREAKPOINT #3] ─┤
│ LAYER 3: DYNAMIC STAGE / SLICE TAIL (Only Uncached Segment!)                                            │
│  • Concise Role Mandate + `<untrusted-context>` `{role, stage, lang}` `learned.json` [NEW] Lessons      │
│  • Exact Phase/Diff Projection (`git diff` for S5) + Timestamp-Stripped Retry Delta + User Steer Notes  │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pillar 3 (`P3`) — Continuity Engine, Single-Writer `DeltaSpec` & Outer `FeatureDAG` + `MergeRefinery` (`E0`/`E1`)

**Remediates:** `D-28`, `D-29`, `D-33`, `GAP-2`..`GAP-4`, `GAP-6`..`GAP-7`, `ARCH-GAP-9`, `ARCH-GAP-12` (Part 2) (`REQ-34-011`..`REQ-34-014`, `REQ-34-039`, `REQ-34-046`).

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ E0: EPIC DECOMPOSE, `epic-dag.json` & FOUNDATION SPINE `F0` (`src/dag/feature-dag.ts` [NEW])            │
│  1. Classifies pairwise CouplingKind (`none | hub-registration | shared-contract | runtime-behavior`)   │
│  2. Lifts `hub-registration` + `shared-contract` + `decouplingSeams` globs (`import.meta.glob`) +       │
│     `no-cross-feature-internal-import` Wave-0 lint into `FoundationSpine F0`; persists `epic-dag.json`  │
│  3. Enforces `validateFeatureDag` Invariants `G1..G6` (acyclicity, width W(G) > 1, disjoint `ownsFiles`)│
│  4. Commits verified `F0` @ `sha_F0` + OS-branched CoW bootstrap (`cp -Rc` darwin / `--reflink=auto`)   │
└───────┬────────────────────────────────────────────┬────────────────────────────────────────────┬───────┘
        ▼ (`F1` Worktree, `git worktree lock`)       ▼ (`F2` Worktree, `git worktree lock`)       ▼ (`F3` dependsOn `F1`)
┌───────────────────────────────┐            ┌───────────────────────────────┐            [Queued until `F1` lands]
│ Isolated RunContext #1        │            │ Isolated RunContext #2        │
│ • Leaf-only `HostResourceGov` │            │ • Leaf-only `HostResourceGov` │
│   + `active-leases.json` [NEW]│            │   + `active-leases.json` [NEW]│
│ • Runs `S2..S5` WITHOUT       │            │ • Runs `S2..S5` WITHOUT       │
│   mutating `invariants.json`  │            │   mutating `invariants.json`  │
│   or `features/*.md`!         │            │   or `features/*.md`!         │
│ • `faultScope: "lane-local"`  │            │ • `faultScope: "lane-local"`  │
└───────────────┬───────────────┘            └───────────────┬───────────────┘
                └──────────────────────┬─────────────────────┘
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ E1: BORS-STYLE BATCH-THEN-BISECT `MergeRefinery` (`src/dag/merge-refinery.ts` [NEW])                    │
│  • Step 1: Git >= 2.38 `git merge-tree --write-tree` (exit `1` = conflict, exit `>= 2` = infra error)   │
│  • Step 2: Materializes `git commit-tree <mergedTreeOid> -p <epicHead> -p <laneHeadOid>` BEFORE         │
│            evaluating `canReuseProof` (`ProofEquivalenceWitness` Case B, `V-P2-03`!)                    │
│  • Step 3: Batch `[F1, F2]` `runBuildGate` / `local-ci`; O(log k) bisect on failure (`max 2` lane tries;│
│            if `faultScope === "foundation-spine"` after `landedFeatureIds.length > 0`, applies additive │
│            `F0_v2` commit bounded by `MAX_FOUNDATION_SPINE_REPLANS = 1`, `V-P1-11`!)                    │
│  • Step 4 (Single-Writer Continuity): Applies `DeltaSpec` (`docs/specs/<domain>/spec.md` [NEW]),        │
│            updates `features/*.md` [NEW], and advances `.super-dev/invariants.json` [NEW] `syncCommit`! │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Pillar 4 (`P4`) — Discriminated 5-Surface DFT, `stages/implementation/*` & Dual-Layer `PhaseIntegrityLock`

**Remediates:** `D-31`, `D-37`, `D-38`, `D-41a`, `GAP-5`, `ARCH-GAP-7`, `ARCH-GAP-10` (Part 1), `ARCH-GAP-11` (Part 1), `PROMPT-01`..`11`, `HACK-01`..`04` (`REQ-34-015`..`019`, `REQ-34-036`, `REQ-34-040`, `REQ-34-043`; preserves fixed `D-34`..`D-36`).

- **Discriminated `TestControlPlaneSpecSchema` (`src/contracts/spec34-leaf-schemas.ts` `[NEW]` & `src/dft/contracts.ts` `[NEW]`, `V-P1-14`):** Modeled as a discriminated `Type.Union` between `ActiveTestControlPlaneSchema` (requiring triple-gated `buildTimeFlag`, `SUPERDEV_TEST_CONTROL_PLANE=1` loopback, startup prod-panic guard, Anti-Shortcut Law, and `prodProbeReturns404OrRefused: true`) and `{ kind: "not-applicable", reason: string }` for `"library-sdk"` and stateless `"cli-tui"` targets (such as `pi-super-dev` itself).
- **`Wave 0` Lint Synthesis (`src/stages/implementation/lint-synthesizer.ts` `[NEW]`, `V-P3-02`):** Uses ESLint v9 flat-config plugins for JS/TS and defaults synthesized single-repo rules on Go/Rust/Python to `"ast-grep"` or `"structural-script"` (reserving `"clippy"`/`"golangci"` for built-in compiler/linter flags), requiring a `negativeFixture` fail + `positiveFixture` pass Mutation Proof before pruning superseded prose from `<specDir>/briefs/${slice.id}-brief.md` `[NEW]`.
- **Dual-Layer `PhaseIntegrityLock` & Enumerated Test Listers (`src/stages/implementation/phase-integrity-lock.ts` `[NEW]`, `V-P1-12`, `V-P1-13`, `V-P2-09`):**
  1. **`PreToolUse` Guard (`checkPhaseIntegrityToolCall` in `src/child-guards/safety-guard.ts`):** Freezes accepted RED/E2E tests, expanded `HARNESS_CONFIG_LOCK_PATTERNS` (Vitest/Jest/Playwright/Cypress, `conftest.py`, `pytest.ini`, `pyproject.toml`, ESLint/Biome/golangci/clippy/`ast-grep`/Stryker/`knip`/`.dependency-cruiser`, `Makefile`, `tsconfig*.json`, `.pi/skills/**`), and out-of-`ownsFiles` paths, and tokenizes shell commands (`P2` quote/`$()`/`set -eo pipefail` grammar) to block `|| true` and un-`pipefail`ed `| tail` / `| head` / `| grep` test pipes.
  2. **Synchronous Post-Turn Backstop (`verifyPhaseIntegrityPostTurn(lock, worktreePath)`):** Executed before `deterministicPhaseCommit`, re-hashing `frozenTestFiles` + `frozenHarnessConfigs` + `frozenManifestTestSections`, rejecting any newly created `HARNESS_CONFIG_LOCK_PATTERNS` file in any subdirectory, and asserting `porcelain ⊆ allowedWriteFiles` (`P4` defense against `python3`/`node -e`/`git apply` shell escapes).
  3. **Bounded `rebaselinePhaseIntegrityLock` (`MAX_PHASE_REBASELINES = 2`, Seen-Digest Cycle Rejection, `MAX_TDD_REAUTHOR_TRIES = 2`):** Unlocks only Judge/HITL-cited test files while keeping `HARNESS_CONFIG_LOCK_PATTERNS` locked and recording `IntegrityBaselineRevision`.
  4. **Enumerated `parseCollectedTestIds` (`P2`, `V-P1-13`):** Places `--json` strictly last (`["vitest", "list", ...filters, "--json"]`) so `vitest` never overwrites `<file>` on disk; uses AST/JSON test-case extraction for Jest; strips volatile summary/timing lines on `pytest` (`::` lines), `go` (drop `^ok`/`^\?`), and `cargo` (`--format=terse` `: test$`) paired with AST skip-annotation scanning; bypasses `testListCache`; and seeds compile-RED greenfield baselines via AST test-case extraction + `RedSnapshotLock`, promoting to runtime IDs (`runtimeCount >= astCount`) on first compiling GREEN pass.

---

## 5. Pillar 5 (`P5`) — Risk-Adaptive `Verify-DAG v2` (`V0`–`V5`), Clean-Room `V2a` & `P5` Checker Isolation

**Remediates:** `D-04b`, `D-25`, `D-39`..`D-42`, `D-44`, `ARCH-GAP-3`, `ARCH-GAP-10` (Parts 2–3), `ARCH-GAP-11` (Part 2) (`REQ-34-020`..`024`, `REQ-34-032`, `REQ-34-041`..`042`, `REQ-34-044`).

```
                       S4 Committed Worktree @ headOid (with preStage9HeadOid baseline)
                                                    │
     ┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
     │ V0: Budget-Free Sensors, Anti-Cheat AST & Entrypoint Reachability (0 LLM Tokens, <15s)      │
     │  • V0.1 (`sensors.ts` [NEW]): Clears stale `state.buildGate`; runs `buildGate`/`deliverable`│
     │  • V0.2 (`diff-hygiene.ts` [NEW] + `anti-cheat-ast.ts` [NEW]): Enforces `expiresOn` & 5     │
     │         `AntiCheatRuleId` rules (preserving external-contract/safety & `P8` bound comments) │
     │  • V0.3 (`reachability-gate.ts` [NEW]): Seeded with framework convention globs +            │
     │         `FoundationSpine.decouplingSeams` globs (`ENOENT` -> built-in `ast-import-bfs`!)    │
     └──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                                    ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V1: Test Integrity, Inventory Superset & Diff-Hunk Mutation (`mutation-gate.ts` [NEW], <25s)│
     │  • V1.1: `RedSnapshotLock` + `verifyTestInventorySuperset` + Assertion Monotonicity         │
     │  • V1.2: `Stryker` (no `perTest` on Vitest) / `cargo-mutants --in-diff` / `mutmut` v2|v3    │
     │          + `ACH` filter (absent/crashing tool -> `CHECKER_DEGRADED` + `ast-fallback`, `P5`!)│
     └──────┬───────────────────────────┬───────────────────────────┬───────────────────────┬──────┘
            ▼ [V2a: Blind Holdout/PBT]  ▼ [V2b: Statechart (R-STATE)]▼ [V2c: Blast (R-BLAST)]▼ [V2d: Parity/Perf]
┌──────────────────────────┐ ┌─────────────────────────┐ ┌──────────────────────┐ ┌───────────────────────────┐
│ `blind-holdout.ts` [NEW] │ │`statechart-gate.ts`[NEW]│ │`blast-radius-gate.ts`│ │`parity-benchmark-gate.ts` │
│ • Physical clean-room    │ │• Outside-worktree temp  │ │ [NEW]                │ │ [NEW]                     │
│   `.super-dev/runs/<id>/ │ │  dir (`lake setup-file`)│ │• 3-hop caller/wire/  │ │• `R-PARITY`: same-engine  │
│   holdout-cleanroom/`    │ │• `500`-state / `100k`   │ │  DB/lib sweep +      │ │  `<=2/255` `<=0.05%` `0`  │
│   [NEW] (`spec-spine` +  │ │  TLC caps + trace replay│ │  executed Level-4/5  │ │  `>=4x4`px + anti-stub    │
│   stubs ONLY, NO `bash`!)│ │• Absent -> DEGRADED (P5)│ │  safety script       │ │• `R-PERF`: >=5 A/B runs   │
└───────────┬──────────────┘ └────────────┬────────────┘ └──────────┬───────────┘ └─────────────┬─────────────┘
            └─────────────────────────────┴────────────┬────────────┴───────────────────────────┘
                                                       ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V3: Polymorphic Runtime Surface, Contract Parity & Conditional Prod-404 Probe               │
     │     (`verify-profile.ts` [NEW] + `src/ci/local-ci.ts` [NEW]; skips prod-404 when `not-app`) │
     └─────────────────────────────────────────────────┬───────────────────────────────────────────┘
                                                       ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V4: Cross-Vendor Review -> 0-Tok `RubFake` Sieve -> Allowlisted `shell: false` /interrogate │
     │  • `interrogate.ts` [NEW]: discriminated `proofKind`, positive runner allowlist + sanitized │
     └─────────────────────────────────────────────────┬───────────────────────────────────────────┘
                                                       ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V5: 3-Way Fault Router (`stages/verify/nodes.ts` + `MAX_PROBE_REFINEMENTS = 2` + HITL)      │
     │  • Mints `ProofEquivalenceWitness`-stamped `VerificationProof v2` (`proof.ts` [NEW])!       │
     └─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Pillar 6 (`P6`) — Polymorphic 5-Surface Proof-Carrying Local CI Engine (`src/ci/` `[NEW]`)

**Remediates:** `ARCH-GAP-6`, `GAP-7` (`REQ-34-025`..`REQ-34-027`, `REQ-34-033`; 100% local on the host machine — `pi-super-dev` ships zero GitHub Actions workflows, never creates/edits `.github/workflows`, and makes zero remote `gh pr` calls; any `.github/workflows` read is strictly read-only surface hints in target repositories if present).

```
Verified Worktree @ headOid ──► orphan-reaper.ts [NEW] preflight ──► detectAppSurfaces(repoRoot) (detect.ts [NEW])
  ├── WebComposeAdapter (`web-compose-adapter.ts` [NEW]): `.super-dev/runs/<runId>/compose.ephemeral.yml` [NEW]
  │     (`!override` `:0`, `!reset`); 4 `--wait` trap guards; `P2` Docker-NDJSON vs Podman-JSON `ps`/`port`
  │     parser; cross-OS port check (`lsof` -> `ss -tlnp` -> `netstat -ano`); `agent-browser --session` ARIA
  ├── MobileEmulatorAdapter (`mobile-emulator-adapter.ts` [NEW]): Compile/Unit (`DEVELOPER_DIR`) vs Runtime
  │     (`Exit 7` if missing); Android even port `5554..5584` `-read-only` 4-gate; iOS `simctl clone` + `bootstatus -b`
  ├── DesktopNativeAdapter (`desktop-native-adapter.ts` [NEW]): `--user-data-dir` + `--allow-multi-instance`;
  │     macOS PID-bound `AXUIElementCreateApplication` + `screencapture -x -o -l`; Linux `xvfb-run` + AT-SPI2;
  │     Windows `FlaUI.UIA3`
  └── CliPtyAdapter & LibraryPackageAdapter (`cli-and-library-adapters.ts` [NEW]): PTY/tmux + `npm pack`/`cargo package`
        (`LibraryPackageAdapter` stamps `lci2BootMigrateDoctor: { status: "NOT_APPLICABLE", reason }`, `V-P1-14`)
        │
        ▼ (`src/ci/local-ci.ts` [NEW] + `src/ci/types.ts` [NEW])
  ANSI-Sanitized `<untrusted-context source="local-ci-logs">` Forensics -> `LocalCiNdjsonEvent` +
  `LOCAL_CI_EXIT_CODES` `{0, 2, 3, 4, 5, 6, 7, 64}` (`Exit 0` mints `LocalCiReadyProof`; `Exit 64` CLI usage error) ->
  `finally` + `active-leases.json` [NEW] Teardown (`down -v --remove-orphans -t 10`, `emu kill`, `simctl delete`,
  POSIX `-pgid` / Windows Job-Object `taskkill /PID <pid> /T /F` — NEVER `pkill`/`killall`) + `canReuseProof` Reuse
```

---

## 7. Pillar 7 (`P7`) — `ConvergenceEngine`, Folded `checkpoint-rollback.ts`, Flight Recorder & `evolution/eval-layer/*`

**Remediates:** `D-10`, `D-12`, `D-14`..`D-15`, `D-17`..`D-19`, `D-23`, `D-27b`, `D-43a`..`D-43b`, `GAP-8`, `ARCH-GAP-4`, `ARCH-GAP-5`, `ARCH-GAP-7`, `ARCH-GAP-12` (`REQ-34-028`..`REQ-34-030`, `REQ-34-037`, `REQ-34-045`..`REQ-34-046`; preserves fixed `D-21`).

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ HALF 1: CONCURRENCY-SAFE STDLIB CAS FLIGHT RECORDER (`src/flight-recorder/*.ts` [NEW], `~/.super-dev/`) │
│  [delegation-backend.ts + pi-agent-core-backend.ts + child-guards/telemetry-guard.ts [NEW] +            │
│   workflow.ts + nodes.ts + tracking.ts rollbackWorktreeTo + stages/checkpoint-rollback.ts]              │
│   ├── Local-Only `0600` SHA-256 CAS (`cas-blob-store.ts` [NEW], Wave 1):                                │
│   │   • `DEFAULT_CAPTURE_MODE = "full"`: masks `SECRET_ENV_NAME_RE` / `>= 8`-char `.env` values via     │
│   │     literal `replaceAll` + Bearer/PEM/API tokens; `16 MiB` (`8 MiB` head + `8 MiB` tail) inline cap │
│   │   • Atomic `.tmp-<uuid>.zst -> renameSync` + 10-min `mtimeMs` unreferenced-blob grace window        │
│   │   • `"full-raw"` (`allowUnmaskedSecrets: true`) · `"metadata-only"` (`0` CAS blobs!)                │
│   ├── 4-Layer OTel `gen_ai.*` Spans (`span-recorder.ts` [NEW]): `~/.super-dev/runs/<runId>/spans.jsonl` │
│   ├── `DatabaseSync` `{ timeout: 5_000 }` WAL+FTS5 Index (`sqlite-index.ts` [NEW]):                     │
│   │   `PRAGMA busy_timeout = 5000; PRAGMA synchronous = NORMAL;` -> `~/.super-dev/index.sqlite` [NEW]   │
│   └── Retention, Zero-WAL Purge & Harvester (`retention-archiver.ts` [NEW], `inspect-and-harvest.ts` [NEW])│
│       • Closes in-process `DatabaseSync` handles & checks active reader leases BEFORE acquiring         │
│         `{ pid, processStartEpochMs, ownerToken }` `.flight-recorder.lock` -> `PRAGMA secure_delete=ON` │
│         -> `DELETE` + FTS5 `'rebuild'` -> `wal_checkpoint(TRUNCATE) -> VACUUM -> wal_checkpoint(TRUNC)` │
│         -> asserts `walBytesAfterPurge === 0`!                                                          │
│       • Synchronous `0`-LLM CLI router (`src/extension/tool-args.ts` + `src/extension.ts`):             │
│         `/super-dev inspect`, `insights`, `logs mode`, `logs purge`, `resume`, `eval no-prose`          │
│       • Feeds `src/evolution/eval-layer/postmortem-replay.ts` [NEW] & `ablation.ts` [NEW]               │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ HALF 2: MULTI-ITERATION CONTINUITY ENGINE (`src/continuity/*.ts` [NEW], Iteration 1 ──► Iteration N+1)  │
│  1. `repo-map-cache.ts` [NEW]: `DatabaseSync` `{ timeout: 5_000 }` `(relPath, gitBlobSha)` `<200ms` S1  │
│  2. `invariants-ledger.ts` [NEW]: Single-writer `.super-dev/invariants.json` [NEW] + normalized hash    │
│  3. `feature-map-upkeep.ts` [NEW]: Single-writer `.pi/skills/verify-<app>/features/*.md` [NEW]          │
│  4. `<repoSlug>`-Partitioned `learned.json` [NEW] + `global-learned.json` [NEW] (preserving             │
│     `learned.ts:49-59` `containsCanary` + one-time `learned.md` import + `.learned.lock` -> `/correct`) │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Qwen3.8 Thinking-Budget Starvation Recovery (`src/convergence/engine.ts` `[NEW]`, `V-P2-09`):** Detects when `reasoningTokens >= 0.8 * maxOutputTokens` truncates output before `<control>` (`docs/requirement/sdlc/qwen3.8-27b-local-deployment.md:752-763`) and doubles `maxOutputTokens` headroom (or clamps excessive `thinkingLevel` once at model ceiling) before counting a convergence strike.
- **Folded 4-State `checkpoint-rollback.ts` (`src/stages/checkpoint-rollback.ts`, `V-P2-01`, `V-P2-06`, `V-P2-08`):** Unifies intra-Stage-9 rollback with `rewindWorktreeToStageCheckpoint`, using `lstatSync` to reject escaping symlinks and unignored build-cache directories (`node_modules/`, `target/`, `.next/`, `dist/`, `build/`) with `32 MiB` file / `128 MiB` archive caps on `.untracked.tar.zst`, wrapping parent-directory `fsyncSync` in a `process.platform !== "win32"` best-effort `try/catch`, and snapshotting archives to CAS via `putCasBlob`.

---

## 8. Binding `AGENTS.md` Engineering Methodology Proofs (`P3`, `P8` & `P5`)

### 8.1 `P3` Concurrency Failure-Path Table (`V-P1-09`, `V-P1-10`, `V-P2-05`)

Every concurrent promise, shared SQLite/JSON/CAS writer, and host lease in Spec 34 obeys the failure-path contract below, with a dedicated unit/integration test per row:

| Concurrent Surface | Writers / Holders | Reject / Abandon / `SIGKILL` Path | Shared-Resource Contention & Lock Mechanism | Loop / Wait Bound |
|---|---|---|---|---|
| **1. `FeatureDAG` Parallel Feature Lanes (`S2..S5`)** | Up to `HostResourceGovernor` lane workers in locked `.worktree/<epic>/features/F<k>/` checkouts | Sibling fatal infra error or user `AbortSignal` aborts linked child `RunContext.abortController` (`AbortSignal.any`); `lane-local` replan rewinds ONLY culprit lane worktree | Zero shared worktree files; `.super-dev/invariants.json` `[NEW]`, `features/*.md` `[NEW]`, and `docs/specs/<domain>/spec.md` `[NEW]` are **read-only** in lanes and written **exclusively** by single-writer `MergeRefinery` / `S6` (`V-P2-05`) | `MAX_REFINERY_ATTEMPTS_PER_LANE = 2`; `MAX_FOUNDATION_SPINE_REPLANS = 1` (additive `F0_v2`) |
| **2. `WaveScheduler` Disjoint Sub-Worktrees (`S4 Wave 1..K`)** | Parallel slice runners after `validateWaveDisjointness` | Rejected slice aborts unstarted wave siblings cleanly (`parallel()` dense `NodeResult[]`, `D-24`), archives diff to CAS, and discards temporary sub-worktree | Disjoint `ownsFiles` enforced both at `PreToolUse` and post-turn `verifyPhaseIntegrityPostTurn` (`porcelain ⊆ allowedWriteFiles`); wave merge runs single-threaded on parent feature branch | `ConvergenceEngine` slice cap (`<= 4` rounds incl. 1 Premise escalation) |
| **3. `HostResourceGovernor` & `orphan-reaper.ts` `[NEW]`** | Leaf LLM calls, builds, Compose stacks, emulators, simulators | `finally` releases lease and removes entry from `~/.super-dev/active-leases.json` `[NEW]`; on `SIGKILL`/OOM, next `S1.0` / `local-ci` preflight sweeps dead `(hostPid, hostProcessStartEpochMs)` leases (`V-P1-10`) | **`agentSlots` acquired ONLY around leaf agent calls** (never held across nested `runJudge` / `ACH` / `build` / `CI` calls — zero Coffman hold-and-wait!); multi-resource plans acquire all-at-once in canonical order `mobileEmulator -> compose -> heavyBuild -> agent`; `< minFreeDiskBytes` after temp prune exits immediately with `EXIT 7` |Bounded lease wait (`leaseAcquireTimeoutMs`, default `300_000 ms`) -> `EXIT 7` |
| **4. SQLite Databases (`index.sqlite` `[NEW]` & `repo-map.sqlite` `[NEW]`)** | Concurrent in-process lanes & cross-process Pi sessions | Rolled-back `BEGIN IMMEDIATE` transaction leaves WAL consistent; `purgeFlightRecorderData` closes in-process handles and aborts with `ActiveReaderLeaseError` if live sibling run holds a reader lease before `wal_checkpoint(TRUNCATE)` | Every `new DatabaseSync(path, { timeout: 5_000 })` sets `PRAGMA journal_mode = WAL; PRAGMA busy_timeout = 5000; PRAGMA synchronous = NORMAL;` (`PRAGMA secure_delete = ON` scoped strictly to `purgeFlightRecorderData`) | `5,000 ms` SQLite C-level busy backoff + 3 jittered retries |
| **5. File Locks (`.flight-recorder.lock`, `.learned.lock`, `.rule-table.lock`, `.run-lock`) & CAS `.zst` Blobs** | Same-PID async lanes & cross-PID processes | `try / finally` removes lock only when `holder.ownerToken === myOwnerToken`; stale locks stolen **only** when `(holder.pid, holder.processStartEpochMs)` is proven dead by OS process table (NEVER stealing same-PID sibling locks!) | Lock payload `{ pid, processStartEpochMs, ownerToken: UUIDv4, acquiredAtMs }`; CAS blobs written to `.tmp-<uuid>.zst` -> `fsyncSync` -> atomic `renameSync`, with 10-min `mtimeMs` grace window protecting in-flight blobs from archiver/purge (`V-P1-09`) | Bounded async backoff (`maxWaitMs = 10_000`, `25..200 ms` jitter) |

### 8.2 `P8` Composite Loop-Bound Matrix & Budget Termination Proof (`V-P1-11`)

Every retry, re-author, probe-refinement, and merge-queue loop has an explicit deterministic ceiling and seen-signature / seen-digest cycle detector:

| Loop Surface | Controlling Constant / History Set | Hard Bound | Terminal Action on Bound Exhaustion |
|---|---|---|---|
| **Tier Promotion (`S1..S3`)** | `PlaybookRouter` upward-only `ComplexityTier` lattice (`1 -> 2 -> 3`) | `<= 2` promotions | Cannot promote past `Tier 3` (`full-sdlc`); cyclic tier transitions impossible |
| **`S3.3` `SpinePatch` Repair** | `MAX_SPINE_PATCH_ATTEMPTS` + finding-fingerprint set | `2` attempts | Escalates to `runJudge` / `config.escalation`-aware HITL |
| **`S4` `rebaselinePhaseIntegrityLock`** | `MAX_PHASE_REBASELINES = 2` + `seenTestTreeDigests: Set<string>` + inner `MAX_TDD_REAUTHOR_TRIES = 2` | `2` rebaselines × `2` RED tries | Rejects `Test A -> Test B -> Test A` digest cycles immediately; routes to HITL / `replan-upstream` |
| **`ConvergenceEngine` (`S2..S5`)** | 5-pattern stuck detector + 2-strike `premise-check.ts` `[NEW]` (`reasoningTokens` headroom adjust at most `1×`) | `2` strikes + `1` fresh-agent retry | Triggers `ThreeWayFaultRoute` / `RouteBackSignal` or HITL checkpoint |
| **`S5` Checker Probe Refinement** | `MAX_PROBE_REFINEMENTS = 2` (tracked on dedicated `checkerRefinements`, excluded from `zero-diff-monologue`) | `2` refinements | Degrades faulty checker to `{ status: "CHECKER_DEGRADED", reason }` (`P5`) — never loops or fails valid work |
| **`E1` `MergeRefinery` & `F0` Replan** | `MAX_REFINERY_ATTEMPTS_PER_LANE = 2` + `MAX_FOUNDATION_SPINE_REPLANS = 1` (additive `F0_v2`) | `2` lane re-queues; `1` `F0_v2` pass | Quarantines failing lane with `escalation-report.md` while healthy sibling prefix lands |
| **Global `RunContext.llmBudget`** | Monotonic `llmCallsUsed <= maxAgents` (`default 200`) + `wallFuse` | Hard global ceiling | Pre-call fuse aborts LLM dispatch cleanly while `0`-LLM `sensorTask()` / archival still complete (`D-04b`) |

**Composite Termination Proof:** Because upward tier promotions (`<= 2`), `F0_v2` spine replans (`<= 1`), cross-stage `RouteBackSignal` rounds (`MAX_REPLAN_ROUNDS = 3` per `src/routing/walker.ts`), per-lane `MergeRefinery` attempts (`<= 2`), and per-stage `ConvergenceEngine` / `rebaseline` / `probe` counters are each strictly finite over acyclic lattices or monotonic counters—and every LLM call deducts `1` from the single monotonic `RunContext.llmBudget`—total LLM invocations across all nested loops are strictly bounded by $\min(\text{product of finite local bounds}, \text{RunContext.llmBudget.maxAgents})$.

### 8.3 `P5` Checker-Failure vs. Work-Evidence Adjudication Table (`V-P1-11`, `V-P2-04`, `V-P2-07`)

| Gate / Sensor | Evidence That Work Is Bad (**Fail-Closed `NOT_VERIFIED`**) | Checker / Tooling Fault (**Fail-Open `CHECKER_DEGRADED`, Honest `P10` Log**) |
|---|---|---|
| **`V0.1` Build / Test / Type / Wave-0 Lints** | Non-zero compiler, typechecker, test, or mutation-proved Wave-0 lint exit on target code | Environment fault (`ENOSPACE`, registry down) classified as `EXIT 7 RUNTIME_INFRA_UNAVAILABLE` (never recorded as semantic code finding) |
| **`V0.2` / `V0.3` AST Hygiene, Anti-Cheat & Reachability** | Confirmed AST rule violation or unreachable new `src/` module under `knip` / `deadcode` / `ast-import-bfs` | Optional `typescript` peer package or `knip`/`deadcode` CLI absent (`ENOENT`) -> falls back to built-in lexical/AST import BFS scanner and logs `(ran: ast-import-bfs, degraded: knip ENOENT)` |
| **`V1.2` Diff-Hunk Mutation (`mutation-gate.ts` `[NEW]`)** | Non-equivalent mutant survives against test suite (`survivedNonEquivalent > 0`) | `Stryker` / `cargo-mutants` / `mutmut` missing, times out, or crashes -> degrades to built-in `ast-fallback` / `{ status: "CHECKER_DEGRADED", reason }` |
| **`V2a` Clean-Room Holdout (`blind-holdout.ts` `[NEW]`)** | Compiled holdout / EARS-PBT probe fails against production code with shrunk counterexample | `blind-verifier` LLM timeout, schema error, or uncompilable holdout syntax after `MAX_PROBE_REFINEMENTS = 2` -> `{ status: "CHECKER_DEGRADED", reason }` |
| **`V2b` / `V2d` `statechart` & `parity-benchmark`** | Real-code counterexample trace reproduces invariant breach or visual/perf regression exceeds threshold | `Apalache`/`TLC`/`Lean 4` absent, chart exceeds `500`/`100k` state cap, or host load jitter invalidates perf run -> `{ status: "CHECKER_DEGRADED", reason }` |

---

## 9. Module Ownership Map (`59` `[NEW]` `src/**/*.ts` Modules) & Architecture Decision Records (`ADR-34-01` .. `ADR-34-14`)

### 9.1 Target Subsystem Module Map (`Exact 59 [NEW] src/**/*.ts Modules — Zero Brace Globs`)

| Subsystem | Primary Modules (`59` `[NEW]` `src/**/*.ts` Explicitly Listed + Key `v0.4.93` Host Modules) | Owned State / Proof Artifact |
|---|---|---|
| **Run Isolation, Leaf Schemas & Safety (`P1`)** | `src/context/run-context.ts` `[NEW]`, `src/contracts/stage-outcome.ts` `[NEW]`, `src/contracts/spec34-leaf-schemas.ts` `[NEW]`, `src/child-guards/safety-guard.ts`, `src/extension/event-handlers.ts`, `src/agents/pi-agent-core-backend.ts`, `src/agents/delegation-backend.ts`, `src/harness-paths.ts`, `src/state/state-root.ts`, `src/control.ts`, `src/nodes.ts`, `src/workflow.ts` | `RunContext`, `StageOutcome<T>`, `RouteBackSignal`, `HARNESS_FILE_ROLES` |
| **6-Stage Spine, Bridge, Router & Cache (`P2`)** | `src/grounding/context-pack.ts` `[NEW]`, `src/router/playbook-router.ts` `[NEW]`, `src/specs/spec-spine.ts` `[NEW]`, `src/specs/spine-bridge.ts` `[NEW]`, `src/prompts/cache-layout.ts` `[NEW]`, `src/stages/setup.ts`, `src/stages/index.ts` | `MacroStageId`, `RepoContextPack`, `SpecSpine`, `BugfixPinSchema`, `QuickSpecSchema`, `SpinePatch`, `SpecArtifactBridge`, `PrefixCachePromptLayout` |
| **Continuity, `DeltaSpec` & `FeatureDAG` (`P3`)** | `src/continuity/repo-map-cache.ts` `[NEW]`, `src/continuity/invariants-ledger.ts` `[NEW]`, `src/continuity/feature-map-upkeep.ts` `[NEW]`, `src/specs/delta-spec.ts` `[NEW]`, `src/dag/feature-dag.ts` `[NEW]`, `src/dag/resource-governor.ts` `[NEW]`, `src/dag/orphan-reaper.ts` `[NEW]`, `src/dag/merge-refinery.ts` `[NEW]`, `src/doc-validators.ts` | `GitBlobKeyedSymbolEntry`, `DecisionTombstoneInvariant`, `FeatureJourneyEntry`, `DeltaSpec`, `FoundationSpine`, `FeatureDAG` (`epic-dag.json`), `HostResourceGovernor`, `~/.super-dev/active-leases.json` `[NEW]`, `MergeRefinery` |
| **5-Surface DFT, Stage-9 Waves & Lints (`P4`)** | `src/dft/contracts.ts` `[NEW]`, `src/stages/implementation/wave-scheduler.ts` `[NEW]`, `src/stages/implementation/brief-sharder.ts` `[NEW]`, `src/stages/implementation/phase-runner.ts` `[NEW]`, `src/stages/implementation/lint-synthesizer.ts` `[NEW]`, `src/stages/implementation/phase-integrity-lock.ts` `[NEW]`, `src/stages/implementation/red-snapshot.ts`, `src/stages/implementation/red-review-join.ts`, `src/stages/implementation/stage.ts`, `src/lint/harness-invariants.ts` `[NEW]`, `src/prompts/upstream.ts` `[NEW]`, `src/prompts/implementation.ts` `[NEW]`, `src/prompts/verification.ts` `[NEW]`, `src/prompts/ci.ts` `[NEW]`, `src/prompts/index.ts` `[NEW]`, `src/prompts.ts`, `src/build-runner/gates/deliverable.ts`, `agents/red-test-reviewer.md` `[NEW]` | `TestabilityAndSeamsContract`, discriminated `TestControlPlaneSpecSchema`, `Wave0LintRuleSpec`, `HarnessInvariantRuleId`, `RedSnapshotLock`, `PhaseIntegrityLock`, `verifyPhaseIntegrityPostTurn`, `IntegrityBaselineRevision` |
| **Risk-Adaptive `Verify-DAG v2` (`P5`)** | `src/verification/sensors.ts` `[NEW]`, `src/verification/proof.ts` `[NEW]`, `src/verification/verify-profile.ts` `[NEW]`, `src/verification/interrogate.ts` `[NEW]`, `src/verification/diff-hygiene.ts` `[NEW]`, `src/verification/mutation-gate.ts` `[NEW]`, `src/verification/blind-holdout.ts` `[NEW]`, `src/verification/statechart-gate.ts` `[NEW]`, `src/verification/blast-radius-gate.ts` `[NEW]`, `src/verification/parity-benchmark-gate.ts` `[NEW]`, `src/verification/rubfake-sieve.ts` `[NEW]`, `src/verification/anti-cheat-ast.ts` `[NEW]`, `src/verification/reachability-gate.ts` `[NEW]`, `src/stages/verify/nodes.ts`, `src/stages/verify/steps.ts`, `src/stages/lifecycle.ts`, `agents/blind-verifier.md` `[NEW]`, `agents/interrogator.md` `[NEW]` | `AntiCheatViolation`, `EntrypointReachabilityResult`, `MutationGateWitness`, `BlindHoldoutWitness` (`.super-dev/runs/<runId>/holdout-cleanroom/` `[NEW]`), `StatechartWitness`, `BlastRadiusWitness`, `ParityBenchmarkWitness`, `ProofEquivalenceWitness`, `canReuseProof`, `VerificationProof` |
| **Hermetic 5-Surface Local CI (`P6`)** | `src/ci/types.ts` `[NEW]`, `src/ci/detect.ts` `[NEW]`, `src/ci/web-compose-adapter.ts` `[NEW]`, `src/ci/mobile-emulator-adapter.ts` `[NEW]`, `src/ci/desktop-native-adapter.ts` `[NEW]`, `src/ci/cli-and-library-adapters.ts` `[NEW]`, `src/ci/local-ci.ts` `[NEW]`, `agents/ci-doctor.md` `[NEW]`, `.super-dev/local-ci.json` `[NEW]` | `AppSurfaceKind`, `LOCAL_CI_EXIT_CODES` (`{0, 2..7, 64}`), `LocalCiAdapterPlan`, `LocalCiNdjsonEvent`, `LocalCiReadyProof` |
| **Convergence, Rollback, Flight Recorder & Evals (`P7`)** | `src/convergence/engine.ts` `[NEW]`, `src/convergence/premise-check.ts` `[NEW]`, `src/stages/checkpoint-rollback.ts`, `src/child-guards/telemetry-guard.ts` `[NEW]`, `src/flight-recorder/cas-blob-store.ts` `[NEW]`, `src/flight-recorder/span-recorder.ts` `[NEW]`, `src/flight-recorder/sqlite-index.ts` `[NEW]`, `src/flight-recorder/retention-archiver.ts` `[NEW]`, `src/flight-recorder/inspect-and-harvest.ts` `[NEW]`, `src/lint/rule-promoter.ts` `[NEW]`, `src/evolution/eval-layer/postmortem-replay.ts` `[NEW]`, `src/evolution/eval-layer/ablation.ts` `[NEW]`, `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`, `tsconfig.build.json` `[NEW]`, `src/extension/tool-args.ts`, `src/extension.ts`, `src/render/cleanup.ts`, `src/render/learned.ts`, `src/render/reflection.ts` | `rewindWorktreeToStageCheckpoint`, `DEFAULT_CAPTURE_MODE`, `FlightRecorderPrivacyConfig`, `CasBlobRef`, `SpanRecord`, `~/.super-dev/index.sqlite` `[NEW]`, `purgeFlightRecorderData`, `ParsedSuperDevCommand`, `RuleEnforcementEntry`, `AblationScorecard` |

### 9.2 Key Architecture Decision Records (`ADR-34-01` .. `ADR-34-14`)

- **`ADR-34-01` (Per-Invocation `RunContext` & Common-Ancestor `spec34-leaf-schemas.ts` `[NEW]` Over Globals or Cyclic Imports):** Rejected `AsyncLocalStorage` hidden globals and cross-wave schema imports in favor of explicit `StageContext.runCtx` (`src/context/run-context.ts` `[NEW]`) and a zero-internal-import `"typebox"`-only leaf contract module (`src/contracts/spec34-leaf-schemas.ts` `[NEW]`, `P6`, `V-P1-03`).
- **`ADR-34-02` (Grounded Tiered Playbook DAG & Synchronous Operator Subcommands Under `/super-dev`):** Kept `/super-dev` as the single front door while executing operator subcommands (`inspect`, `insights`, `logs mode`, `logs purge`, `resume`, `eval no-prose`) synchronously with `0` LLM calls (`src/extension/tool-args.ts`, `V-P1-06`) and running `RepoContextPack` *before* `PlaybookRouter` (`Tier 0` `investigation` exiting before worktree allocation, `V-P1-04`, `V-P1-05`).
- **`ADR-34-03` (Dual-Tree `DeltaSpec` & Single-Writer `MergeRefinery`/`S6` Continuity):** Preserved numbered `docs/specifications/NN-<slug>/` change packages while deferring `docs/specs/<domain>/spec.md` `[NEW]`, `.super-dev/invariants.json` `[NEW]`, and `features/*.md` `[NEW]` mutations exclusively to single-writer `MergeRefinery` / `S6` (`RUL-34-01`, `V-P2-05`).
- **`ADR-34-04` (House-Grammar `src/stages/implementation/*` Integration & Disjoint `ownsFiles` Sub-Worktrees):** Placed all `5` `[NEW]` Stage-9 modules inside `v0.4.93`'s `src/stages/implementation/` (`35` `KNOWN_PARTS`) rather than a shadow top-level directory (`V-P1-07`), landing shared contracts in `Wave 0` and requiring disjoint `ownsFiles` in parallel waves.
- **`ADR-34-05` (Extended `red-snapshot.ts` SHA-256 `RedSnapshotLock` + Registered `red-test-reviewer.md` `[NEW]`):** Folded `RedSnapshotLock` + `stripCodeComments` directly into `src/stages/implementation/red-snapshot.ts` (`V-P2-01`) and registered `agents/red-test-reviewer.md` `[NEW]` in `REGISTERED_AGENTS` / `READ_ONLY_AGENTS` (`35` total manifests, `V-P1-04`).
- **`ADR-34-06` (Discriminated `shell: false` Allowlisted `/interrogate` Over Prose Consensus or Denylists):** Discriminated `InterrogateFindingSchema` by `proofKind` (`"repro-command" | "byte-verified-invariant"`) and executed `reproArgv` with `shell: false` against positive-allowlisted project runners + `sanitizeServiceEnv` (`V-P1-12`, `REQ-34-022`).
- **`ADR-34-07` (Hermetic Polymorphic 5-Surface `local-ci` With `{0, 2..7, 64}` Exit ABI & `orphan-reaper.ts` `[NEW]`):** Standardized `LOCAL_CI_EXIT_CODES` `{0, 2, 3, 4, 5, 6, 7, 64}`, allowed `{ status: "NOT_APPLICABLE" }` on `lci2BootMigrateDoctor` for `LibraryPackageAdapter` (`V-P1-14`), enumerated Docker-NDJSON vs Podman-JSON grammars (`V-P2-07`), and persisted `~/.super-dev/active-leases.json` `[NEW]` swept post-`SIGKILL` (`V-P1-10`).
- **`ADR-34-08` (Folded 4-State `src/stages/checkpoint-rollback.ts` Wired Onto `RouteBackSignal`):** Unified cross-stage 4-state archival (`lstatSync`-filtered `32/128 MiB` `.untracked.tar.zst` + `putCasBlob`) directly into `v0.4.93`'s `src/stages/checkpoint-rollback.ts` and `src/routing/walker.ts` (`RouteBackSignal`, `V-P1-07`, `V-P2-01`, `V-P2-06`).
- **`ADR-34-09` (ESLint v9 / `ast-grep` Lint Synthesis, `/correct` Promoter & `evolution/eval-layer/ablation.ts` `[NEW]`):** Defaulted non-JS custom rules to `"ast-grep"` / `"structural-script"`, locked `.super-dev/rule-table.json` `[NEW]` via `.rule-table.lock`, and folded 3-arm blinded `/no-prose` ablation (`crashedOrTimedOutReplicates` + `judgeLengthCorrelation`) into `src/evolution/eval-layer/ablation.ts` `[NEW]` (`V-P2-01`, `V-P2-09`, `V-P3-02`).
- **`ADR-34-10` (6 Macro-Stages `S1`–`S6`, `spine-bridge.ts` `[NEW]`, Layer-3 Lessons & Backend-Safe Tool Prefix Caching):** Bridged `spec-spine.json` `[NEW]` to legacy readers via `src/specs/spine-bridge.ts` `[NEW]`, moved `{role, stage}` `learned.json` lessons out of `Layer 1` into `Layer 3` (`V-P2-02`), sorted dynamic + MCP `2026-07-28` tools once per run, and preserved `READ_ONLY_TOOLS` (no `bash`) on `pi-subagents` reviewers (`V-P1-12`).
- **`ADR-34-11` (Post-`S1` `epic-dag.json`, Leaf-Only `HostResourceGovernor` & `git commit-tree` `MergeRefinery`):** Persisted `FeatureDAG` at `E0`, acquired `agentSlots` only on leaf calls in canonical vector order (`V-P1-10`), and materialized `git commit-tree` commits in `MergeRefinery` before `canReuseProof` (`V-P2-03`).
- **`ADR-34-12` (Discriminated 5-Surface DFT, Clean-Room `holdout-cleanroom` & `P5` `CHECKER_DEGRADED` Isolation):** Supported `kind: "not-applicable"` control planes for libraries/CLIs (`V-P1-14`), isolated `V2a` `blind-verifier` in `.super-dev/runs/<runId>/holdout-cleanroom/` `[NEW]` without `bash` (`V-P1-12`), and degraded faulty optional checkers to `CHECKER_DEGRADED` rather than punishing valid work (`P5`, `V-P1-11`).
- **`ADR-34-13` (Dual-Layer `PreToolUse` + Post-Turn `verifyPhaseIntegrityPostTurn`, Enumerated `--json`-Last Test Listers & Seeded `reachability-gate`):** Paired `PreToolUse` shell/write guards with post-turn SHA-256/porcelain verification (`V-P1-12`), placed `--json` strictly last on `vitest list` + AST compile-RED baselines (`V-P1-13`), and seeded `reachability-gate.ts` `[NEW]` with framework + `F0` decoupling globs (`V-P2-07`).
- **`ADR-34-14` (Concurrency-Safe Stdlib CAS `.zst` Flight Recorder [`DatabaseSync` `busy_timeout = 5000`], Zero-WAL-Residue Purge & Folded `evolution/eval-layer/`):** Opened all `DatabaseSync` handles with `{ timeout: 5_000 }`, used `{ pid, processStartEpochMs, ownerToken }` locks, capped inline `putCasBlob` at `16 MiB` with `SECRET_ENV_NAME_RE` `.env` masking, closed handles before `wal_checkpoint(TRUNCATE)` purge (`V-P1-09`, `V-P2-06`), and folded postmortem replay into `src/evolution/eval-layer/postmortem-replay.ts` `[NEW]`.

## Numeric Constants

- **Has numeric constants requiring validation**: `false` (all operational thresholds—2-strike Premise Check, `MAX_PHASE_REBASELINES = 2`, `MAX_TDD_REAUTHOR_TRIES = 2`, `MAX_PROBE_REFINEMENTS = 2`, `MAX_REFINERY_ATTEMPTS_PER_LANE = 2`, `MAX_FOUNDATION_SPINE_REPLANS = 1`, `MAX_SPINE_PATCH_ATTEMPTS = 2`, `DatabaseSync` `timeout: 5_000`, `16 MiB` CAS inline cap, `32/128 MiB` untracked archive caps, `500`/`100,000` `statechart` caps, `>= 2`-hit `/correct` promotion, `>= 3` `/no-prose` replicates, `>= 5` A/B benchmark runs, and `14d`/`180d`/`365d` retention—are deterministic safety/policy bounds configurable via `RunOptions` / `config.json` / `.super-dev/local-ci.json` `[NEW]`, while `S3.1b` `prototype` handles pre-design `R-EMPIRICAL-FORK` spikes in `/tmp/superdev-spike-<runId>/` `[NEW]`).
