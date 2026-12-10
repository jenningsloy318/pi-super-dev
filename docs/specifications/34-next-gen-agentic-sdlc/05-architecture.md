# Design & Target Architecture: Next-Generation Agentic SDLC (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `05-architecture.md`
- **Date:** `2026-12-09`
- **Designer:** `super-dev:architecture-designer`
- **Baseline Version:** `v0.2.9` (`src/version.ts:12,24`, commit `b9fdb93`)

> **Spec 33 Grounding Rule:** Every file path without `[NEW]` in this architecture document refers to a verified file present in repository `HEAD` (`v0.2.9`, `b9fdb93`) or an explicitly labeled `docs/references/pstack/` reference file. Every proposed module, skill, or directory introduced by Spec 34 carries an explicit `[NEW]` marker (`58` total `[NEW]` `src/*.ts` modules).

---

## Summary & Design North Star

`pi-super-dev` (`v0.2.9`) fails or stalls on **77.1% of real-world runs** (`37/48` in `~/.super-dev/stats.json`) — while destructively `rmSync`-erasing **95.8% (`46/48`) of historical run logs** — because it couples a **rigid 18-stage (`23`-runtime-node) prose waterfall** with **14–17× cold repo re-explorations**, **6× duplicate prose restatements**, **5-layer KV-cache prefix busting**, **7 process-global mutable singletons**, **single-feature monolithic pipelines**, **missing Day-1 application testability hooks**, **visible-test-only prose verification**, **zero hermetic 5-surface local CI**, and **observability amnesia + Iteration $1 \to 30$ continuity decay**.

> **Design North Star:** **Architectural clarity, high signal-to-noise ratio, and zero context rot come FIRST — 80%+ token and dollar cost reduction (`76–86%`) is the natural mathematical outcome of clean orthogonal boundaries, explore-once codebase grounding, single-source `spec-spine.json` `[NEW]` contracts, and 4-layer KV-cache prefix alignment, NEVER arbitrary truncation or reasoning downgrades.**
>
> **Bootstrap Compatibility Note (`RUL-34-05`):** Spec 34's own proposal package (`00-findings-dossier.md`..`08-task-list.md`) uses the 9-file legacy layout for `v0.2.9` `src/doc-validators.ts` compatibility while specifying the canonical 3-view `spec-spine.json` `[NEW]` (`01-contract.md` `[NEW]`, `02-design.md` `[NEW]`, `03-tasks.md` `[NEW]`) for `pi-super-dev` v2 runs!

Spec 34 redesigns the system around **`Agent = Model + Deterministic Harness`** across **6 Orthogonal Macro-Stages (`S1`–`S6`) + Outer Epic Lanes (`E0`/`E1`)**, **7 Architectural Pillars (`P1`–`P7`)**, and **5 Delivery Waves (`Wave 0`–`Wave 4`, 7 shippable phases)**:

1. **Hierarchy of Enforcement (`pstack` `/correct` & `/no-prose`):** *Architecture -> Branded Types (`LocalCiReadyProof`, `VerificationProof`, `StageOutcome<T>`) -> Mutation-Proved Lint/AST, Continuity Tombstones & Computational Sensors (`phase-integrity-lock`, `lint-synthesizer`, `harness-invariants`, `invariants-ledger`, `diff-hygiene`, `anti-cheat-ast`, `reachability-gate`, `mutation-gate`, `blind-holdout`, `statechart-gate`, `blast-radius-gate`, `rubfake-sieve`, `local-ci`) -> Behavior Tests -> Blinded-Ablation Prose Survivors Last (`ablation.ts` `[NEW]`)*.
2. **Author-Verifier & Clean-Room Separation:** No stage accepts an LLM self-report without deterministic re-derivation (`REQ-34-032`), and `V2a` blind holdout verifiers operate under hard `spec-and-signatures-only` read isolation with zero holdout test source leaked back to fixers (`REQ-34-041`).
3. **Tri-Valued Epistemic Honesty:** Every computational, statistical, and runtime gate evaluates to `VERIFIED`, `NOT_VERIFIED`, or `INCONCLUSIVE` (plus `NOT_APPLICABLE` when untriggered); `INCONCLUSIVE` never silently coerces to green.
4. **Zero Process-Global Run State:** Every workflow and parallel feature lane executes inside an isolated `RunContext` (`src/context/run-context.ts` `[NEW]`).
5. **Untrusted Data Containment:** External web pages, repository knowledge, user notes, learned lessons, and container/device `local-ci` logs cross prompt boundaries exclusively inside `<untrusted-context>` fences (`src/fence.ts`, `REQ-34-033`) and cross CLI boundaries via shell-free `execFile`/`spawn` argument arrays.

---

## 1. Pillar 1 (`P1`) — `RunContext` Isolation, `StageOutcome<T>` & Unified Backend Boundary

**Remediates:** `D-01`..`D-09`, `D-11`, `D-13`, `D-16`, `D-20`, `D-22`, `D-24`, `D-26`, `D-27a`, `D-41a` (`REQ-34-001`..`REQ-34-006`).

```
BEFORE (v0.2.9 — Process-Global Singletons, Hijacked Input Bus & Silent {} Swallowing)
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ Host Pi Process Globals: activeRun · inFlight · heldRunLockPath · activeTracker          │
│                          currentRunDir · seqCache · judge.{runCalls,signatureCalls}      │
│                          process.env[k] = v (mutated in-process by setup.ts:37!)         │
└───────────────┬───────────────────────────────────────────┬──────────────────────────────┘
                │ pi.events.on("input") (NO sessionId check!)│ writerTask() / task()
                ▼                                           ▼
  Child session.prompt() & TUI echoes hijacked  result.error / renderAndWrite()===null
  into .user-notes.json -> O(2^n) bloat!        swallowed as status:"ok", value:{}!

AFTER (Spec 34 — Scoped RunContext, Discriminated StageOutcome<T> & Parity Backends)
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ RunContext (src/context/run-context.ts [NEW])                                            │
│  • runId (UUIDv4) · rootSessionId · runDir (immutable) · stateRootMode ("spec-dir"|"ext")│
│  • envOverrides: ReadonlyMap<string,string> (pure; host process.env NEVER mutated)       │
│  • llmBudget (agent-only) · judgeBudget · seqCounters · heldLockPaths · activeTracker    │
│  • abortController linked via AbortSignal.any([options.signal, localAbort.signal])       │
└───────────────┬─────────────────────────────┬────────────────────────────┬───────────────┘
                ▼                             ▼                            ▼
  Session-ID & Anti-Echo Guard   StageOutcome<T> & ReplanAbort    Parity Agent Execution
  (src/extension.ts)             (src/nodes.ts, src/workflow.ts)  (session-agent.ts & pi-spawn.ts)
  • Captures ONLY interactive    • status: "ok" | "failed" |      • Hard tool_call safety via
    rootSessionId inputs           "skipped" | "paused" |           realpathSync + extraWriteRoots
  • Unwraps note.text verbatim     "cancelled" (fast-fail 401/403)  (src/safety-extension-entry.ts [NEW])
```

- **`StageOutcome<T>` & Stream Fault Separation (`src/nodes.ts`, `src/workflow.ts`, `src/render/render.ts`):** `writerTask` fails closed when `result.error` is non-empty, `result.control` is null, or `renderAndWrite` returns `null` (`AC-02`); `"REPLAN — ..."` throws return `status: "replan"`; dropped SSE/Responses streams match `TRANSIENT_RE` without polluting `.convergence-ledger.json` (`AC-04`).
- **Complete Bookkeeping Exclusion (`src/setup.ts`, `src/helpers.ts`):** `ensureWorktreeGitExcludes` writes `.run-lock`, `.env*`, and all `HARNESS_BOOKKEEPING_FILES` patterns to `.git/info/exclude` unconditionally on fresh, reused, and `skipWorktree` checkouts (`AC-05`).

---

## 2. Pillar 2 (`P2`) — 6 Orthogonal Macro-Stages (`S1`–`S6`), `spec-spine.json` & 4-Layer KV-Cache Alignment

**Remediates:** `D-17`, `D-30`, `D-32`, `GAP-1`, `ARCH-GAP-1`, `ARCH-GAP-8` (`REQ-34-007`..`REQ-34-010`, `REQ-34-031`, `REQ-34-038`).

### 2.1 Comparative Topology: 18-Stage Waterfall vs. 6 Orthogonal Macro-Stages (`S1`–`S6`)

```
BEFORE (v0.2.9 — 18 Nominal Stages / 23 Runtime Nodes, Ungrounded Classify & 4 Fagan Prose Loops)
setup(+LLM slug) ─► classify(blind!) ─► req⇄rev(6x) ─► bdd⇄rev(5x) ─► research(4x) ─► [debug]
  ─► assessment(too late!) ─► design⇄rev ─► prototype(post-design!) ─► spec⇄rev(writes 3 dup MDs!)
  ─► impl(+LLM commit/summary) ─► verify(3 LLM reviews BEFORE buildGate!) ─► docs ─► preMergeBuild
  ─► cleanup ─► merge(LLM!) ─► mergeVerify ─► reflection (51.1% die pre-code; 77.1% non-completion!)

AFTER (Spec 34 — 6 Orthogonal Macro-Stages S1..S6: Ground-Before-Route + Single-Source spec-spine.json [NEW])
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ S1: GROUND & ROUTE (src/grounding/context-pack.ts [NEW] + src/router/playbook-router.ts [NEW])          │
│  • S1.0 (0-tok): Reuse & Committed-Spec Fast-Forward Check (AC-10) + deterministic slugifyTask          │
│  • S1.1: Warm <200ms (relPath, gitBlobSha) repo-map.sqlite [NEW] + touched invariants.json [NEW]        │
│          tombstones -> RepoContextPack ({reuseAsIs, modifyExisting, createNew, retireDead} + DFT Audit) │
│  • S1.2: Grounded Route { ComplexityTier, PlaybookRoute, uiScope, RiskTriggerId[] }                     │
└────┬────────────────────┬─────────────────────────┬───────────────────────────┬─────────────────────────┘
     │ Tier 0:            │ Committed Valid Spec?   │ Tier 1: "fast-fix"        │ Tier 2 / Tier 3
     │ "investigation"    │ (01..34 or spec-spine)  │ (4 active stages + S6)    │ ("lite-feature"/"full-sdlc")
     ▼                    │                         ▼                           ▼
 [Cited Answer & Exit]    │                ┌──────────────────┐      ┌────────────────────────────────────┐
 (1 stage, 0 writes)      │                │ S2: BugfixPin    │      │ S2: SPECIFY CONTRACT               │
                          │                │ Current/Expected/│      │ • Inline ADDED/MODIFIED/REMOVED    │
                          │                │ Unchanged (1p)   │      │   EARS + BDD + observableSurface   │
                          │                └────────┬─────────┘      │ • 1-shot HITL or RulingsLedger     │
                          │                         │                └─────────────────┬──────────────────┘
                          │                         │ (escalateTier ──► S3)            │ (Tier 2 fuses S2+S3
                          │                         │                                  │  into 1 Quick-Spec!)
                          │                         │                                  ▼
                          │                         │                ┌────────────────────────────────────┐
                          │                         │                │ S3: ARCHITECT & PLAN WAVES         │
                          │                         │                │ • S3.1 [cond. parallel]: Grounded  │
                          │                         │                │   Research (R-EXT-DEPS) || /tmp    │
                          │                         │                │   Throwaway Spike (R-EMPIRICAL-FORK)│
                          │                         │                │ • S3.2: ADRs + DFT Seams + Wave0   │
                          │                         │                │   Lints + ID-only TaskWavePlan     │
                          │                         │                │ • S3.3: 0-tok analyzeSpecSpine()   │
                          │                         │                │   ──► 1 Cross-Vendor SpecGateReview│
                          │                         │                │   (SpinePatch JSON delta repair!)  │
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
│ S6: LAND & DISTILL (0 LLM Tokens Default: DeltaSpec Merge + advanceInvariantSyncCommits + <50ms         │
│     canReuseProof Survival + Deterministic `git merge --no-ff` + index.sqlite [NEW] / .flight.zst)      │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Strictly Discriminated Full-Coverage `SpinePatch` (`src/specs/spec-spine.ts` `[NEW]`, `AC-38`, `SCENARIO-033`):** `SpinePatch` (`SpinePatchSchema` with `additionalProperties: false` and `operations` `minItems: 1`) uses a strictly discriminated `SpinePatchOperationSchema` (`Type.Union` of per-`(section, op)` `Type.Object(..., { additionalProperties: false })` variants with zero optional payload fields) across **100% of mutable `SpecSpine` sections**—collection sections `requirements`, `scenarios`, `rulingsLedger`, `deltaSpecs`, `designModules`, `wave0LintRules`, and `waves` (`op: "upsert"` requiring `items` `minItems: 1` and forbidding `removeIds`/`value`; `op: "remove"` requiring `removeIds` `minItems: 1` and forbidding `items`/`value`), `testabilityContract` (`op: "replace"` requiring full `value`; `op: "merge-seams"` requiring `minProperties: 1` `value`), and optional `featureDag` (`op: "replace"` requiring full `value`)—enforced at compile time by `AssertFullSpinePatchCoverage`, deterministically rejecting in `applySpinePatch` any payload failing `Value.Check(SpinePatchSchema, patch)`, duplicate/conflicting `(section, id)` operations (`ConflictingSpinePatchError`), or unknown `removeIds` (`UnknownTargetIdError`), and re-validated post-patch at `0` LLM tokens by `analyzeSpecSpine()`.

### 2.2 Comparative Context Layout: 5-Layer KV-Cache Busting vs. 4-Layer `"Mask, Don't Remove"` Prefix Alignment

```
BEFORE (v0.2.9 — ~15-30% Cross-Stage Cache Hit Rate)
  [Mutated Tools per Role] + [29 Distinct agents/*.md + Dynamic learned.md]
  + [Task] + [Volatile Retry Feedback w/ ms Timestamps ABOVE Static Blocks!] + [TUI Echo User Notes]

AFTER (Spec 34 — src/prompts/cache-layout.ts [NEW]: 82-88% Cache Hit Rate, Zero Arbitrary Truncation)
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ LAYER 0: IMMUTABLE HARNESS KERNEL (Byte-Identical Across ALL Roles & Stages)                            │
│  • Unmutated sorted tool catalog `[bash, edit, find, grep, ls, read, write, ...]` ("Mask, Don't Remove" │
│    — `source-read-only` & `spec-and-signatures-only` enforced via `createSafetyExtensionFactory` hooks) │
│  • Unified System Kernel (`src/prompts/kernel.ts` [NEW], zero per-role text or timestamps)              │
├───────────────────────────────────────────────────────────────────────────────── [CACHE BREAKPOINT #1] ─┤
│ LAYER 1: FROZEN RUN CONTEXT (Static After S1 Across Entire Run)                                         │
│  • Fenced User Task + Frozen `RepoContextPack` + Snapshot `AGENTS.md` (canonical JSON, zero timestamps) │
├───────────────────────────────────────────────────────────────────────────────── [CACHE BREAKPOINT #2] ─┤
│ LAYER 2: FROZEN CANONICAL SPINE (Static Across All S4 Waves & S5 Verify Calls)                          │
│  • Accepted `<specDir>/spec-spine.json` [NEW] (`src/specs/spec-spine.ts` [NEW], zero `generatedAt` ts)  │
├───────────────────────────────────────────────────────────────────────────────── [CACHE BREAKPOINT #3] ─┤
│ LAYER 3: DYNAMIC STAGE / SLICE TAIL (Only Uncached Segment!)                                            │
│  • Concise Role Mandate + Exact Phase/Diff Projection (full relevant code + `git diff` for S5 reviews)  │
│  • Timestamp-Stripped Retry Delta + Filtered `<untrusted-context>` User Steer Notes                     │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pillar 3 (`P3`) — Grounding-First Continuity Engine, Dual-Tree `DeltaSpec` & Early Multi-Feature `FeatureDAG` (`E0`/`E1`)

**Remediates:** `D-28`, `D-29`, `D-33`, `GAP-2`..`GAP-4`, `GAP-6`..`GAP-7`, `ARCH-GAP-9`, `ARCH-GAP-12` (Part 2) (`REQ-34-011`..`REQ-34-014`, `REQ-34-039`, `REQ-34-046`).

### 3.1 Multi-Iteration Continuity Engine, Dual-Tree `DeltaSpec` & Knowledge Wiring (`src/continuity/{repo-map-cache,invariants-ledger,feature-map-upkeep}.ts` `[NEW]`, `src/grounding/repo-grounder.ts` `[NEW]`, `src/specs/delta-spec.ts` `[NEW]`)
- `S1` loads warm `(relPath, gitBlobSha)` `GitBlobKeyedSymbolEntry` graphs from `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` `[NEW]` (`loadOrUpdateRepoMapCache`, `<200ms` rebuild on Iteration $N+1$ when unchanged files retain identical blob SHAs, `AC-46`) and executes `repo-grounder.ts` `[NEW]` + `debug` *before* `research`/`design`/`spec`, aligning `.knowledge.json["assessment"]` (`D-29`), threading `design.docPath` (`D-28`) and `debug.rootCause` (`GAP-6`), and resolving ambiguities via interactive HITL or `RulingsLedger` (`REQ-34-014`).
- Across Iteration $1 \to N$, `invariants-ledger.ts` `[NEW]` enforces `.super-dev/invariants.json` `[NEW]` `DecisionTombstoneInvariant` records (`detectTouchedTombstoneInvariants` surfacing invariants whenever `guardedPaths` change since `syncCommit`, `advanceInvariantSyncCommits` advancing `syncCommit` on green verification), `feature-map-upkeep.ts` `[NEW]` (`auditFeatureMapDrift`) keeps `.pi/skills/verify-<app>/features/*.md` `[NEW]` cumulative regression journeys synced so Iteration $N+1$ verifies prior iterations' critical flows, and `delta-spec.ts` `[NEW]` merges `ADDED / MODIFIED / REMOVED` `DeltaSpec` blocks into `docs/specs/<domain>/spec.md` `[NEW]` during `S6` (`REQ-34-013`, `REQ-34-046`).

### 3.2 Comparative Multi-Feature Architecture: Monolithic Epic vs. Outer `E0` `FeatureDAG` + `E1` `MergeRefinery`

```
BEFORE (Stage-9-Only Late Parallelism — Context Saturation & All-or-Nothing Replan Wipeout)
  4-Feature Prompt ─► ONE Giant Spec (40+ scenarios, truncation thrash!) ─► Wave 0..K ─► ONE Verify Loop
  (If Feature 2 hits a Stage-10 premise replan, GitCheckpointLedger resets Features 1, 3 & 4 to zero!)

AFTER (Spec 34 — src/dag/{feature-dag,resource-governor,merge-refinery}.ts [NEW])
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ E0: EPIC DECOMPOSE & FOUNDATION SPINE `F0` (`src/dag/feature-dag.ts` [NEW])                             │
│  1. Classifies pairwise CouplingKind: `none | hub-registration | shared-contract | runtime-behavior`    │
│  2. Lifts `hub-registration` (routers, Prisma `prisma/models/` [NEW], nav globs, DI, i18n, barrels,     │
│     lockfiles, or pre-allocated compiling stub seams) + `shared-contract` + mutation-proved Wave-0      │
│     `no-cross-feature-internal-import` lint into `FoundationSpine F0` (`separate-before-serializing`)   │
│  3. Enforces `validateFeatureDag` Invariants `G1..G6` (acyclicity, edge honesty, width W(G) > 1,        │
│     disjoint `ownsFiles` under `docs/specifications/NN-<epic>/features/F<k>-<slug>/` [NEW], coverage)   │
│  4. Commits verified `F0` @ `sha_F0` + shared store / APFS CoW `cp -Rc` dependency bootstrap            │
└───────┬────────────────────────────────────────────┬────────────────────────────────────────────┬───────┘
        ▼ (`F1` Worktree, `git worktree lock`)       ▼ (`F2` Worktree, `git worktree lock`)       ▼ (`F3` dependsOn `F1`)
┌───────────────────────────────┐            ┌───────────────────────────────┐            [Queued until `F1` lands]
│ Isolated RunContext #1        │            │ Isolated RunContext #2        │
│ Governed by HostResourceGov   │            │ Governed by HostResourceGov   │
│ Runs per-feature `S2..S5`     │            │ Runs per-feature `S2..S5`     │
│ • `faultScope: "lane-local"`  │            │ • `faultScope: "lane-local"`  │
│   rewinds ONLY `F1` worktree! │            │   rewinds ONLY `F2` worktree! │
└───────────────┬───────────────┘            └───────────────┬───────────────┘
                └──────────────────────┬─────────────────────┘
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ E1: BORS-STYLE BATCH-THEN-BISECT `MergeRefinery` (`src/dag/merge-refinery.ts` [NEW])                    │
│  • `<10ms` in-memory `git merge-tree --write-tree` conflict pre-check + `ownsFiles`/bookkeeping audit   │
│  • `canReuseProof` (`ProofEquivalenceWitness` Case B) survival + Batch `[F1, F2]` `runBuildGate`/`local-ci`│
│  • Green batch -> advance epic ref, prune feature worktrees, unblock `F3`; Red batch -> O(log k) bisect │
│    landing healthy prefix immediately and returning ONLY culprit lane to its isolated worktree!         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Pillar 4 (`P4`) — Stage-by-Stage 5-Surface Design-for-Testability (`DFT`), `Wave 0` Spine & `PhaseIntegrityLock` TDD

**Remediates:** `D-31`, `D-34`..`D-38`, `D-41a`, `GAP-5`, `ARCH-GAP-7`, `ARCH-GAP-10` (Part 1), `ARCH-GAP-11` (Part 1), `PROMPT-01`..`11`, `HACK-01`..`04` (`REQ-34-015`..`019`, `REQ-34-036`, `REQ-34-040`, `REQ-34-043`).

### 4.1 Comparative Architecture: Post-Hoc Stage-10 Harness Collision vs. Day-1 5-Surface DFT Spine & `PhaseIntegrityLock`

```
BEFORE (Post-Hoc Harness Collision & Unlocked Runner Configs at Stage 9/10)
  Code built with raw `Date.now()`, `requestSingleInstanceLock()`, `NSOpenPanel`, missing `testTagsAsResourceId`
  or `Semantics(identifier:)`, `/healthz` racing DB migrations, post-hoc-only test locks, unlocked `conftest.py`
  / `vitest.config.*` / `package.json#scripts.test`, and `npm test | tail` exit masking ──► False greens or hangs!

AFTER (Spec 34 — src/dft/contracts.ts [NEW] + src/implementation/{wave-scheduler,lint-synthesizer,red-lock,phase-integrity-lock}.ts [NEW])
  [S1: TestabilityAudit] ──► [S2: observableSurface + 2nd-View Persistence Read-Back]
                         ──► [S3: TestabilityAndSeamsContract (checked at 0 tokens by analyzeSpecSpine())]
                         ──► [S4 Wave 0: Single-Threaded Testability & Lint Synthesis Spine Lock]
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ S4 WAVE 0: TESTABILITY, CONTRACT & LINT SYNTHESIS SPINE (`wave-scheduler.ts` [NEW])                     │
│  1. Functional Core / Imperative Shell types + `ProviderSeams` (`Clock`, `IdGenerator`, `RandomSource`) │
│  2. Dual-Adapter Hexagonal Ports (`Prod*` + stateful `Fake*`) + Shared `*.contract.test.*` (<50ms pass!)│
│  3. Triple-Gated Control Plane (`/__test__/{reset,seed,auth,clock,outbox}` & `<userDataDir>/control.sock`│
│     [NEW] `app-ctl` — build flag + `SUPERDEV_TEST_CONTROL_PLANE=1` loopback + prod-env startup panic;   │
│     Anti-Shortcut Law: arranges preconditions & reads outboxes ONLY, never injects target symptom!)     │
│  4. Day-1 5-Surface Controllability Hooks:                                                              │
│     • Web: split `/healthz` vs `/readyz` (`pendingMigrations: 0`, `runId`), `createApp(deps)`, ARIA     │
│     • Mobile: debug `LaunchTestConfig` (`Intent`/`SIMCTL_CHILD_*`), `BiometricPort`, Compose root       │
│       `testTagsAsResourceId=true`, SwiftUI `.accessibilityIdentifier`, Flutter `Semantics(identifier:)` │
│     • Desktop: `--user-data-dir` + `--allow-multi-instance`, `DesktopSystemPort`, `AXManualAccessibility`│
│     • CLI/TUI: strict `stdout` data vs `stderr` logs, `--json`, `NO_COLOR`, `--yes`, `--state-dir`, TUI │
│     • Library/SDK: 0 import side effects, `<pkg>/testing` subpath, clean-room `npm pack` consumer smoke │
│  5. Target-Repo `lint-synthesizer.ts` [NEW] (Mutation Proof Gate: fails negative, passes positive;      │
│     deletes superseded prose from `<specDir>/briefs/${slice.id}-brief.md` [NEW]) + `harness-invariants` │
└───────────────────┬─────────────────────────────────────────────────────────┬───────────────────────────┘
                    ▼ (Wave 1..K Disjoint Sub-Worktree 1)                     ▼ (Wave 1..K Sub-Worktree 2)
  Sharded `task-N-brief.md` [NEW] + `<untrusted-context>`    Sharded `task-N-brief.md` [NEW] + `<untrusted-context>`
  • Fast <50ms RED vs `Fake*` + Go `./pkg` + Two-Edit        • `PreToolUse` `PhaseIntegrityLock` (`phase-integrity-
    `red-test-reviewer` -> `RedSnapshotLock` + Baseline IDs    lock.ts` [NEW]): freezes RED/E2E, `HARNESS_CONFIG_LOCK_
  • GREEN under real-time `PhaseIntegrityLock` (`ownsFiles`    PATTERNS` & `ownsFiles` (`challenge-test` prompt +
    + runner-config freeze + `pipefail` shell guard)           Judge/HITL `rebaselinePhaseIntegrityLock`), blocks
  • `verifyTestInventorySuperset` (`post ⊇ activeBaseline`)    `|| true` & un-`pipefail`ed `| tail` pipes, and asserts
    + Wave-0 Lints -> 0-tok Deterministic Commit               `postCollectedTestIds ⊇ activeBaseline` -> Wave Merge
```

- **Judge-Approved `rebaselinePhaseIntegrityLock` & `IntegrityBaselineRevision` (`src/implementation/phase-integrity-lock.ts` `[NEW]`, `REQ-34-017`, `REQ-34-043`, `AC-17`, `AC-43`, `SCENARIO-017`, `SCENARIO-038`):** Reconciles honest specification/test defect fixes (`control.testDefects`) with `RedSnapshotLock` and `verifyTestInventorySuperset` without opening an unguarded tampering hole. Triggered **only** when `runJudge` (`challenge-test` / `re-author-tests` backed by byte-verified `SpecSpine` `evidence` quotes) or explicit operator HITL approves `control.testDefects`, `rebaselinePhaseIntegrityLock` opens a scoped `"tdd-reauthor"` window unlocking **only** the Judge/HITL-cited test file(s) (`HARNESS_CONFIG_LOCK_PATTERNS` stay locked), re-verifies the full RED oracle (`runRedCheck` + `assertionPresenceGaps` + `red-test-reviewer` Two-Edit + `no-internal-module-mock`), appends an immutable `IntegrityBaselineRevision` (`{ revision, previousBaselineSha256, authorizationSpanId, approvedBy: "judge" | "human", citedEvidence, approvedRemovedOrRenamedTestIds, addedTestIds, timestamp }`) to `PhaseIntegrityLock.revisionHistory` and `spans.jsonl` `[NEW]`, and updates `activeBaselineCollectedTestIds = (priorIds \ approvedRemovedOrRenamedTestIds) ∪ addedTestIds`. Any test ID disappearance not covered by `IntegrityBaselineRevision.approvedRemovedOrRenamedTestIds` still fails `verifyTestInventorySuperset` closed.

### 4.2 Self-Hosting Harness Invariant Linter (`src/lint/harness-invariants.ts` `[NEW]`)
Enforces all 7 AST/scanner `HarnessInvariantRuleId` rules on `pi-super-dev` `src/` itself (proved to fail on `D-01..D-44` & legacy-import fixtures, `AC-36`): `no-module-mutable-singleton`, `no-host-process-env-mutation`, `no-budget-gated-sensor`, `no-unexcluded-git-add-all`, `no-unfenced-context-injection`, `no-kill-by-process-name`, and `no-legacy-sinclair-typebox-import` (banning legacy `@sinclair/typebox` imports across `src/` and `tests/` and naming `import { Type, type Static, type TSchema } from "typebox"` / `"typebox/value"` per `package.json:58,64` & `src/render/schemas.ts:11`).

---

## 5. Pillar 5 (`P5`) — Risk-Adaptive `Verify-DAG v2` (`V0`–`V5`) Execution-Proved Verification

**Remediates:** `D-04b`, `D-25`, `D-39`..`D-42`, `D-44`, `ARCH-GAP-3`, `ARCH-GAP-10` (Parts 2–3), `ARCH-GAP-11` (Part 2) (`REQ-34-020`..`024`, `REQ-34-032`, `REQ-34-041`..`042`, `REQ-34-044`).

```
                       S4 Committed Worktree @ headOid (with preStage9HeadOid baseline)
                                                    │
     ┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
     │ V0: Budget-Free Sensors, Anti-Cheat AST & Entrypoint Reachability (0 LLM Tokens, <15s)      │
     │  • V0.1 (`proof.ts` [NEW]): Clears stale `buildGate`; runs `sensorTask()` build/type/lints  │
     │  • V0.2 (`diff-hygiene.ts` [NEW] + `anti-cheat-ast.ts` [NEW]): Blocks suppressions/stubs/   │
     │         slop AND enforces all 5 `AntiCheatRuleId` checks (`no-internal-module-mock`,        │
     │         `no-e2e-runtime-self-patch`, `no-test-env-bifurcation-in-prod`,                     │
     │         `no-hardcoded-mock-or-noop-wiring`, `no-swallowed-error-catch`)                     │
     │  • V0.3 (`reachability-gate.ts` [NEW]): `runEntrypointReachabilityGate` (`knip --production`│
     │         diff-ratchet / `dependency-cruiser` `no-orphans` / `go deadcode -test=false` /      │
     │         `cargo check --bins --lib -D dead_code` / entrypoint BFS — rejects test-only        │
     │         "Island of Green" orphaned `src/` modules/symbols!)                                 │
     └──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                                    ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V1: Test Integrity, Inventory Superset & Diff-Hunk Mutation (`mutation-gate.ts` [NEW], <25s)│
     │  • V1.1: `RedSnapshotLock` + `verifyTestInventorySuperset` (`post ⊇ activeBaseline`) +       │
     │          AST Assertion-Strength Monotonicity + `SCENARIO` Map                               │
     │  • V1.2: Diff-Hunk Mutation (`Stryker file:L1-L2` / `cargo-mutants --in-diff` / `mutmut` /  │
     │          polyglot AST mutator) + `ACH` Equivalent-Mutant Filter (`survivedNonEquivalent==0`)│
     └──────┬───────────────────────────┬───────────────────────────┬───────────────────────┬──────┘
            ▼ [V2a: Blind Holdout/PBT]  ▼ [V2b: Statechart (R-STATE)]▼ [V2c: Blast (R-BLAST)]▼ [V2d: Parity/Perf]
┌──────────────────────────┐ ┌─────────────────────────┐ ┌──────────────────────┐ ┌───────────────────────────┐
│ `blind-holdout.ts` [NEW] │ │`statechart-gate.ts`[NEW]│ │`blast-radius-gate.ts`│ │`parity-benchmark-gate.ts` │
│ • `spec-and-signatures-  │ │• `syncCommit` check +   │ │ [NEW]                │ │ [NEW]                     │
│   only` hard safety guard│ │  Stateful PBT (`fc.     │ │• 3-hop caller/wire/  │ │• `R-PARITY`: same-engine  │
│ • Ephemeral Compositional│ │  modelRun`/`rapid`)     │ │  DB/lib sweep        │ │  `<=2/255` `<=0.05%` `0`  │
│   + Negative + EARS-PBT  │ │• TLC `-workers 1 -fp 0` │ │• States 1-2 safety   │ │  `>=4x4`px + anti-stub    │
│ • Shrunk minimal feedback│ │  peel-off + `regionsLie`│ │  facts & EXECUTES    │ │• `R-PERF`: >=5 interleaved│
│   with ZERO holdout test │ │  + Lean4 `collectAxioms`│ │  Level-4/5 script!   │ │  A/B runs + limiter + 0   │
│   source leaked to fixer!│ │  + Real-Code Replay!    │ │                      │ │  err (`INCONCLUSIVE` gate)│
└───────────┬──────────────┘ └────────────┬────────────┘ └──────────┬───────────┘ └─────────────┬─────────────┘
            └─────────────────────────────┴────────────┬────────────┴───────────────────────────┘
                                                       ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V3: Polymorphic Runtime Surface, Contract Parity & Prod-404 Probe (`verify-profile.ts` [NEW]│
     │     + `src/ci/local-ci.ts` [NEW]) — Runs `Prod*` `*.contract.test.*` parity, verifies       │
     │     `/__test__/*` returns 404 without test gate, drives `features/*.md` [NEW] + 2nd-view!   │
     └─────────────────────────────────────────────────┬───────────────────────────────────────────┘
                                                       ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V4: High-Recall Cross-Vendor Review -> 0-Tok `RubFake` Sieve -> Execution-Gated /interrogate│
     │  • `rubfake-sieve.ts` [NEW] drops missing files, <12-char/unmatched byte quotes, V0-covered │
     │    noise, & out-of-blast-radius nitpicks (`deferredFindings`)                               │
     │  • `interrogate.ts` [NEW] re-runs `reproCommand` in detached read-only clone (`[]` passes!) │
     └─────────────────────────────────────────────────┬───────────────────────────────────────────┘
                                                       ▼
     ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
     │ V5: 3-Way Fault Router (`convergence.ts` [NEW] + Judge + Escalation-Aware HITL)             │
     │  • Routes `"implementation-fault"` vs `"probe-or-generator-defect"` vs                      │
     │    `"upstream-spec-fault"` (`GitCheckpointLedger`) vs `"environment-infra-fault"` (`Exit 7`)│
     │  • Mints `ProofEquivalenceWitness`-stamped `VerificationProof v2`!                                  │
     └─────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Hermetic Same-Engine `VisualParitySpec` & `ParityWitness` (`V2d`, `src/verification/parity-benchmark-gate.ts` `[NEW]`, `AC-42`, `SCENARIO-037`):** Baseline (`preStageHeadOid`) and candidate (`candidateHeadOid`) screenshots are rendered **back-to-back in the same local run & identical browser/OS engine** with pinned `viewport`, `deviceScaleFactor: 1`, `colorScheme`, `locale: "en-US"`, `timezoneId: "UTC"`, `prefers-reduced-motion: reduce`, deterministic injected CSS disabling animations/transitions/caret-blink/scrollbars, `document.fonts.ready`, and frozen `Providers` clock / `maskSelectors`, enforcing RGBA dimension parity, per-channel anti-aliasing delta tolerance `perChannelDelta <= 2` (`/ 255`), `maxDiffPixelRatio <= 0.0005` (`0.05%`), and **`0` contiguous diff cluster `>= 4x4` px** (`maxContiguousDiffClusterPx: 0`, with `strictZeroPixelDiff: true` opt-in for pinned container images), plus live anti-stub ARIA/layout/interaction verification.
- **Unified `ProofEquivalenceWitness` & `canReuseProof` (`src/verification/proof.ts` `[NEW]`, `src/ci/types.ts` `[NEW]`, `src/dag/merge-refinery.ts` `[NEW]`, `AC-20`, `AC-27`, `AC-38`, `SCENARIO-026`):** Both `VerificationProof` and `LocalCiReadyProof` record `{ baseOid, headOid, fullPatchId, codeAndBuildTreeFingerprint }` at mint time (`fullPatchId`: `git diff --binary <baseOid>..<headOid> | git patch-id --stable`; `codeAndBuildTreeFingerprint`: SHA-256 over sorted `(relPath, blobOid, mode)` from `git ls-tree -r <headOid>` excluding ONLY `PURE_DOC_PATH_ALLOWLIST`: `^docs/(?:specifications|specs)/.*\.md$`, `^CHANGELOG\.md$`, `^README\.md$`, and `syncCommit`-only `.super-dev/invariants.json` `[NEW]`). `canReuseProof(proof, candidateBaseOid, candidateHeadOid)` succeeds iff `candidateHeadOid === proof.headOid`, OR **Case A (Docs-Only Commit, `candidateBaseOid === proof.baseOid`)** where all changed paths in `<proof.headOid>..<candidateHeadOid>` match `PURE_DOC_PATH_ALLOWLIST` AND `computeCodeAndBuildTreeFingerprint(candidateHeadOid) === proof.codeAndBuildTreeFingerprint`, OR **Case B (Clean Rebase / Stack Advance, `candidateBaseOid !== proof.baseOid`)** where `computeFullPatchId(candidateBaseOid, candidateHeadOid) === proof.fullPatchId` AND all trunk paths changed in `<proof.baseOid>..<candidateBaseOid>` are disjoint from branch touched files, 3-hop callers, AND `BUILD_AND_RUNTIME_INVALIDATION_PATHS` (lockfiles, package manifests, compiler/test configs, Dockerfiles/Compose files, DB migrations, `agents/**`, `skills/**`—any edit to those inputs invalidates reuse).

---

## 6. Pillar 6 (`P6`) — Polymorphic 5-Surface Proof-Carrying Local CI Engine (`src/ci/` `[NEW]`)

**Remediates:** `ARCH-GAP-6`, `GAP-7` (`REQ-34-025`..`REQ-34-027`, `REQ-34-033`; 100% local on the host machine, **zero** `.github/workflows/` edits and **zero** remote `gh pr` calls).

```
Verified Worktree @ headOid ──► detectAppSurfaces(repoRoot) (src/ci/detect.ts [NEW] -> LocalCiAdapterPlan[])
  ├── WebComposeAdapter (`web-compose-adapter.ts` [NEW]): `docker-compose` -> `podman-compose-v2` ->
  │     `podman-compose-py`; `.super-dev/runs/<runId>/compose.ephemeral.yml` [NEW] (`!override` `:0`, `!reset`);
  │     defeats 4 `--wait` traps (`-h 127.0.0.1` Postgres, 1-shot ExitCode==0, RestartCount==0, OOMKilled==false);
  │     macOS `gvproxy` `ps --format json` vs `-pgid`+`--strictPort`; `agent-browser --session` `@eN` ARIA
  ├── MobileEmulatorAdapter (`mobile-emulator-adapter.ts` [NEW]): Compile/Unit (`DEVELOPER_DIR`) vs Runtime
  │     (`Exit 7` if missing); Android even port `5554..5584` `-read-only` + 4-gate boot + 0x anims + `adb`;
  │     iOS APFS CoW `simctl clone` + `simctl bootstatus -b` + Maestro / `@mobilenext/mobile-mcp` / XCTest
  ├── DesktopNativeAdapter (`desktop-native-adapter.ts` [NEW]): `--user-data-dir` + `--allow-multi-instance`;
  │     macOS TCC/Aqua preflight + PID-bound `AXUIElementCreateApplication` `kAXPressAction` (`-25204` & >=2.0s
  │     HID-idle guards) + `screencapture -x -o -l <CGWindowID>` / `ScreenCaptureKit` (bans `CGWindowListCreateImage`)
  │     + Tauri v2 `AXWebArea`; Linux `dbus-run-session -- xvfb-run` + AT-SPI2 (bans `ydotool`); Windows `FlaUI.UIA3`
  └── CliPtyAdapter & LibraryPackageAdapter (`cli-and-library-adapters.ts` [NEW]): PTY/tmux + `npm pack`/`cargo package`
        │
        ▼ (`src/ci/local-ci.ts` [NEW] + `src/ci/types.ts` [NEW])
  ANSI-Sanitized `<untrusted-context source="local-ci-logs">` Forensics -> `LocalCiNdjsonEvent` + Exit `0/2..7`
  (`Exit 0` mints `LocalCiReadyProof`) -> `finally` Teardown (`down -v --remove-orphans -t 10`, `emu kill`,
  `simctl delete`, `-pgid` ONLY — NEVER `pkill`/`killall`) + `<specDir>/evidence/` [NEW] Survival + `canReuseProof` Reuse
```

---

## 7. Pillar 7 (`P7`) — Unified `ConvergenceEngine`, `GitCheckpointLedger`, Zero-Dep CAS `.zst` Flight Recorder + `node:sqlite`, `/correct` + `/no-prose` & Govern Layer

**Remediates:** `D-10`, `D-12`, `D-14`..`D-15`, `D-17`..`D-19`, `D-21`, `D-23`, `D-27b`, `D-43a`..`D-43b`, `GAP-8`, `ARCH-GAP-4`, `ARCH-GAP-5`, `ARCH-GAP-7`, `ARCH-GAP-12` (`REQ-34-028`..`REQ-34-030`, `REQ-34-037`, `REQ-34-045`..`REQ-34-046`).

### 7.1 Zero-Dep CAS `.zst` Flight Recorder + `node:sqlite` `index.sqlite` & Multi-Iteration Continuity Topology

```
BEFORE (v0.2.9 — 46/48 Runs rmSync'd, 0 Traces, Wiped Rollback Diffs & Iteration 1..30 Silo Drift)
  session-agent (dumpTrace off!) + pi-spawn (--no-session drops NDJSON!) + rollbackWorktreeTo (wipes diff!)
  ──► 64KB-truncated events.jsonl ──► cleanupOldRuns() rmSync/unlinkSync (95.8% data loss; 0 SQL index!)
  Iteration 1..30: Cold S1 re-scan + 0 syncCommit tombstones + global learned.md leaking repo DTOs!

AFTER (Spec 34 — Option B: 100% Node Stdlib node:sqlite + node:zlib.zstdCompressSync, 0 New npm Deps)
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ HALF 1: ZERO-DEPENDENCY CAS FLIGHT RECORDER (`src/flight-recorder/*.ts` [NEW], `~/.super-dev/`)         │
│  [session-agent.ts + pi-spawn.ts + gates.ts + tracking.ts rollbackWorktreeTo]                           │
│   ├── Local-Only `0600` SHA-256 CAS (`cas-blob-store.ts` [NEW], `FlightRecorderPrivacyConfig`):         │
│   │   `DEFAULT_CAPTURE_MODE = "full"` (secret-masked) · `"full-raw"` (`allowUnmaskedSecrets: true`)     │
│   │   · `"metadata-only"` opt-out (0 CAS blobs! `/super-dev logs mode`, 0 remote servers/uploads)       │
│   │   ──► `~/.super-dev/blobs/<aa>/<sha256>.zst` [NEW] (`10:1–20:1` dedup + PRE-ROLLBACK `git diff`)    │
│   ├── 4-Layer OTel `gen_ai.*` Spans (`span-recorder.ts` [NEW]): `workflow.run -> stage.run ->           │
│   │   agent.invoke -> chat/tool.execute/gate.check` (`spanId`/`parentSpanId`, `agentPromptSha256`,      │
│   │   `configHash`, `cacheReadTokens`, `reasoningTokens`, `ttftMs`, `toolCalls/inferenceCalls` ratio)   │
│   │   ──► `~/.super-dev/runs/<runId>/spans.jsonl` [NEW]                                                 │
│   ├── Synchronous WAL + FTS5 SQLite Fold (`sqlite-index.ts` [NEW]): `~/.super-dev/index.sqlite` [NEW]   │
│   │   (`runs`, `spans`, `tool_calls`, `gate_checks`, `convergence_findings`, `run_facets` — <15ms SQL)  │
│   └── Retention, Hard Purge & Harvester (`retention-archiver.ts` [NEW], `inspect-and-harvest.ts` [NEW]):│
│       • Routine `archiveAndPruneFlightRecorder`: `14d` hot · `180d` cold                                │
│         `~/.super-dev/archives/<YYYY-MM>/<runId>.flight.zst` [NEW] (`pinnedBlobRetentionDays: 365`)     │
│       • Explicit `/super-dev logs purge` (`purgeFlightRecorderData` · 5-scope discriminated schema):    │
│         `~/.super-dev/.flight-recorder.lock` [NEW] + `secure_delete=ON` + `DELETE` + FTS5 `'rebuild'`   │
│         + `wal_checkpoint(TRUNCATE) -> VACUUM -> wal_checkpoint(TRUNCATE)`                              │
│         (`~/.super-dev/index.sqlite-wal` [NEW] == `0` bytes; zero byte residue on disk!)                │
│       • `harvestFailedRunToEvalFixture`: default `0600`                                                 │
│         `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` [NEW] (outside git); tracked  │
│         `src/evals/fixtures/postmortems.json` [NEW] requires `scrubFixtureToSyntheticSkeleton` + confirm!│
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ HALF 2: MULTI-ITERATION CONTINUITY ENGINE (`src/continuity/*.ts` [NEW], Iteration 1 ──► Iteration N+1)  │
│  1. `repo-map-cache.ts` [NEW]: `(relPath, gitBlobSha)`                                                  │
│     `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` [NEW] (`<200ms` warm `S1` rebuild on same SHAs)  │
│  2. `invariants-ledger.ts` [NEW]: `.super-dev/invariants.json` [NEW] `DecisionTombstoneInvariant`       │
│     (`syncCommit` + `guardedPaths` surfaced into `S1`/`S4`/`S5`; `syncCommit` advances on green `S5`)   │
│  3. `feature-map-upkeep.ts` [NEW]: `.pi/skills/verify-<app>/features/*.md` [NEW] cumulative regression  │
│  4. `<repoSlug>`-Partitioned Facets: `~/.super-dev/projects/<repoSlug>/learned.json` [NEW] vs           │
│     `~/.super-dev/global-learned.json` [NEW] (`freq >= 2` ──► `rule-promoter.ts` [NEW] `/correct`!)     │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Unified 5-Pattern `ConvergenceEngine` & 2-Strike Premise Check (`src/convergence/engine.ts` `[NEW]`):** Noise-normalized signatures catch *exact repeat*, *period-2/3 A↔B ping-pong*, *zero-diff monologue*, *exploration sprawl*, and *truncation thrash*; Strike 2 halts blind Fix #3, runs `Attack the Premise` + `runJudge`, and dispatches authorized retries to a **fresh subagent** on an escalated/cross-vendor model tier (`AC-28`).
- **`GitCheckpointLedger` 4-State Rollback Archival (`src/replan/git-checkpoint-ledger.ts` `[NEW]`, `RUL-34-04`, `AC-29`, `AC-39`, `SCENARIO-028`):** Before `git reset --hard <preStageHeadOid>`, `rewindWorktreeToStageCheckpoint` captures ALL FOUR working-copy states (excluding `CANONICAL_BOOKKEEPING_PATTERNS`, preserved `.env*`, and `<specDir>/`), `fsyncSync`s and verifies readability on disk, and snapshots non-empty archive blobs into CAS (`putCasBlob`)—(a) **Committed**: `git -c core.quotepath=false diff --binary <preStageHeadOid>..HEAD` -> `<specDir>/replan-archive/replan-<N>.committed.patch` `[NEW]` (`committedPatchRelPath`), (b) **Staged**: `git -c core.quotepath=false diff --binary --cached HEAD` -> `<specDir>/replan-archive/replan-<N>.staged.patch` `[NEW]` (`stagedPatchRelPath`), (c) **Unstaged tracked**: `git -c core.quotepath=false diff --binary` -> `<specDir>/replan-archive/replan-<N>.unstaged.patch` `[NEW]` (`unstagedPatchRelPath`), and (d) **Untracked**: `git -c core.quotepath=false ls-files --others --exclude-standard -z` -> `<specDir>/replan-archive/replan-<N>.untracked.tar.zst` `[NEW]` (`untrackedBundleRelPath`, preserving binary files & file modes) plus cumulative net `<specDir>/replan-archive/replan-<N>.patch` `[NEW]` (`patchRelPath`)—before resetting/cleaning the worktree (scoped per feature worktree when `faultScope === "lane-local"`).
- **Local-Only Zero-Dep CAS `.zst` Flight Recorder (`DEFAULT_CAPTURE_MODE = "full"`), 5-Scope Zero-WAL-Residue `purgeFlightRecorderData` Hard Deletion & AST-Scrubbed Trace-to-Eval Harvester (`src/flight-recorder/{cas-blob-store,span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]`, `RUL-34-06`, `AC-45`, `SCENARIO-040`):** Built strictly on Node.js stdlib (`node:sqlite` `DatabaseSync`, `node:zlib.zstdCompressSync`, `node:crypto` SHA-256 — `0` new npm deps) as local developer-tool operational telemetry (`0` remote servers/uploads, `0600` local `~/.super-dev/` storage analogous to `git reflog` / shell history, configurable anytime via `/super-dev logs mode <full|full-raw|metadata-only>` [`setFlightRecorderCaptureMode`] or `.super-dev/config.json` `[NEW]` / `~/.super-dev/config.json` [`src/render/super-dev-dir.ts:64`]): (1) `FlightRecorderPrivacyConfig` (`FlightRecorderPrivacyConfigSchema`, `additionalProperties: false`) enforces **`DEFAULT_CAPTURE_MODE = "full"`** (`FlightRecorderCaptureMode`: `"full" | "full-raw" | "metadata-only"`), where default `"full"` masks **only** credentials/secrets (`.env` `envOverrides`, `Authorization: Bearer/Basic` headers, PEM private keys, and API tokens `sk-*`, `ghp_*`, `github_pat_*`, `AIza*`, `xox[baprs]-*`) with `[REDACTED]` before SHA-256 hashing and persists 100% full untruncated prompts, assistant/thinking turns, `tool_execution_end` args/stdout/stderr/exitCodes across both `session-agent.ts` and `pi-spawn.ts`, full gate tracebacks, and pre-rollback `git diff` patches captured before `rollbackWorktreeTo`'s `git reset --hard` into `0600` `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]` while folding 4-layer OTel `gen_ai.*` `spans.jsonl` `[NEW]` into `<15ms` `~/.super-dev/index.sqlite` `[NEW]`; `"full-raw"` disables regex/secret masking (`secretsRedacted: 0`) only when `allowUnmaskedSecrets: true` (otherwise `resolveEffectiveCaptureMode` safely downgrades `"full-raw"` to `"full"`); and explicit opt-out `"metadata-only"` bypasses `putCasBlob` (`blobRelPath: null`, `compressedBytes: 0`), writing **zero** prompts, assistant/thinking traces, tool args/outputs, gate tracebacks, or rollback diffs to CAS disk (recording only non-content structural span metrics—durations, exit codes, token counts, model IDs, and pass/fail booleans); (2) routine `archiveAndPruneFlightRecorder` keeps `14d` hot / `180d` cold `.flight.zst` archives, bounds pinned failed-gate/eval blobs via `pinnedBlobRetentionDays` (default `365d`), and preserves `index.sqlite` `[NEW]` rows during routine sweeps, while explicit operator `purgeFlightRecorderData` (`/super-dev logs purge` validated by the 5-variant discriminated `FlightRecorderPurgeRequestSchema` [`additionalProperties: false`, rejecting `{}` & mixed selectors with `InvalidPurgeSelectorError`: `scope: "run"` -> `includePinned` default `true`; `scope: "repo"` -> `includePinned` default `true` without `olderThanDays` and `false` with `olderThanDays`; `scope: "blob"` -> `includePinned` default `true`, throwing `PinnedBlobProtectedError` if `includePinned: false` on a pinned blob & nulling `blobSha` refs when purged; `scope: "age"` -> `includePinned` default `false`; `scope: "all"` -> `confirmPurgeAll: true`, `includePinned` default `true`]) executes the 5-step zero-residue sequence: (i) exclusive `~/.super-dev/.flight-recorder.lock` `[NEW]`, (ii) `PRAGMA secure_delete = ON;`, (iii) transactional `BEGIN IMMEDIATE ... COMMIT` `DELETE` across all `FLIGHT_RECORDER_SQLITE_TABLES` + `INSERT INTO diagnostics_fts(diagnostics_fts) VALUES('rebuild');` + CAS refcount `.zst` unlink & `~/.super-dev/archives/<YYYY-MM>/<runId>.flight.zst` `[NEW]` rewrite/unlink, (iv) `PRAGMA wal_checkpoint(TRUNCATE);` -> `VACUUM;` -> `PRAGMA wal_checkpoint(TRUNCATE);`, and (v) disk assertion `walBytesAfterPurge === 0` (`~/.super-dev/index.sqlite-wal` `[NEW]` `0` bytes/absent and zero purged byte residue in `~/.super-dev/index.sqlite` `[NEW]`, `~/.super-dev/index.sqlite-wal` `[NEW]`, and `~/.super-dev/index.sqlite-shm` `[NEW]`); and (3) `harvestFailedRunToEvalFixture` exports by default to repo-external `0600` `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` `[NEW]` (outside git) and gates tracked `src/evals/fixtures/postmortems.json` `[NEW]` behind BOTH `scrubFixtureToSyntheticSkeleton` (`fn_1`/`Type_A`/`"STR_1"` AST scrubbing, throwing `RefusedUnscrubbedRepoExport` if any non-`pi-super-dev` repo symbol/literal remains) AND `confirmSourceTreeExport: true`.
- **Lint-First `/correct` Promoter, `/no-prose` 3-Arm Ablation & `<repoSlug>`-Scoped Govern Telemetry (`src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`, `src/evals/{runner,ablation}.ts` `[NEW]`):** Blocks `enforcerKind: "prose"` on `>= 2`-hit `mechanicallyEnforceable: true` mistake classes (promoting to `architecture | type | lint | test` proved on a past mistake and deleting superseded prose), partitions learned facets into `~/.super-dev/projects/<repoSlug>/learned.json` `[NEW]` vs `~/.super-dev/global-learned.json` `[NEW]` (`AC-46`), audits surviving judgment prose via 3-arm blinded ablation (`Condition A/B/C`, `>= 3` isolated replicates), runs `updateStats(runDir)` at most once race-free, and records `provider/model`, `cacheReadTokens`/`cacheHitRatio`, and `costUsd` (`AC-30`, `AC-37`).

---

## 8. Module Ownership Map (`58` `[NEW]` `src/*.ts` Modules) & Architecture Decision Records (`ADR-34-01` .. `ADR-34-14`)

### 8.1 Target Subsystem Module Map

| Subsystem | Primary Modules (`58` `[NEW]` `src/*.ts` Modules Explicitly Registered) | Owned State / Proof Artifact |
|---|---|---|
| **Run Isolation & Safety (`P1`)** | `src/context/run-context.ts` `[NEW]`, `src/safety-extension-entry.ts` `[NEW]`, `src/safety.ts`, `src/control.ts`, `src/nodes.ts`, `src/workflow.ts` | `RunContext`, `StageOutcome<T>`, `ReplanAbort` |
| **6-Stage Spine, Router & Cache (`P2`)** | `src/router/playbook-router.ts` `[NEW]`, `src/grounding/context-pack.ts` `[NEW]`, `src/specs/spec-spine.ts` `[NEW]`, `src/prompts/cache-layout.ts` `[NEW]`, `src/stages/setup.ts`, `src/stages/index.ts` | `MacroStageId`, `RepoContextPack`, `RiskTriggerId`, `SpecSpine`, `SpinePatch`, `SpinePatchSchema`, `SpinePatchOperation`, `SpinePatchOperationSchema`, `AssertFullSpinePatchCoverage`, `ConflictingSpinePatchError`, `UnknownTargetIdError`, `applySpinePatch`, `PrefixCachePromptLayout` |
| **Grounding, Continuity, DeltaSpec & `FeatureDAG` (`P3`)** | `src/continuity/{repo-map-cache,invariants-ledger,feature-map-upkeep}.ts` `[NEW]`, `src/grounding/repo-grounder.ts` `[NEW]`, `src/specs/delta-spec.ts` `[NEW]`, `src/dag/feature-dag.ts` `[NEW]`, `src/dag/resource-governor.ts` `[NEW]`, `src/dag/merge-refinery.ts` `[NEW]`, `src/doc-validators.ts` | `GitBlobKeyedSymbolEntry`, `DecisionTombstoneInvariant`, `FeatureJourneyEntry`, `GroundingLedger`, `DeltaSpec`, `FoundationSpine`, `FeatureDAG`, `HostResourceGovernor`, `MergeRefinery` |
| **5-Surface DFT, Wave TDD & Lints (`P4`)** | `src/dft/contracts.ts` `[NEW]`, `src/implementation/{wave-scheduler,lint-synthesizer,brief-sharder,red-lock,phase-integrity-lock,phase-runner}.ts` `[NEW]`, `src/lint/harness-invariants.ts` `[NEW]`, `src/prompts/{index,kernel,upstream,implementation,verification,shipping}.ts` `[NEW]`, `src/build-runner/gates.ts`, `agents/red-test-reviewer.md` `[NEW]` | `TestabilityAndSeamsContract`, `TaskWavePlan`, `Wave0LintRuleSpec`, `HarnessInvariantRuleId`, `RedSnapshotLock`, `PhaseIntegrityLock`, `IntegrityBaselineRevision`, `rebaselinePhaseIntegrityLock` |
| **Risk-Adaptive `Verify-DAG v2` (`P5`)** | `src/verification/{proof,diff-hygiene,anti-cheat-ast,reachability-gate,mutation-gate,blind-holdout,statechart-gate,blast-radius-gate,parity-benchmark-gate,verify-profile,interrogate,rubfake-sieve,convergence}.ts` `[NEW]`, `src/stages/verify.ts`, `src/stages/lifecycle.ts` | `AntiCheatViolation`, `EntrypointReachabilityResult`, `DiffMutationWitness`, `BlindHoldoutPbtWitness`, `StatechartModelWitness`, `VisualParitySpec`, `ParityWitness`, `ThreeWayFaultRoute`, `ProofEquivalenceWitness`, `canReuseProof`, `VerificationProof` |
| **Hermetic 5-Surface Local CI (`P6`)** | `src/ci/{types,detect,web-compose-adapter,mobile-emulator-adapter,desktop-native-adapter,cli-and-library-adapters,local-ci}.ts` `[NEW]`, `.super-dev/local-ci.json` `[NEW]` | `AppSurfaceKind`, `ContainerRuntimeKind`, `LocalCiAdapterPlan`, `LocalCiNdjsonEvent`, `ProofEquivalenceWitness`, `LocalCiReadyProof` |
| **Convergence, Replan, Flight Recorder, `/correct` & Govern (`P7`)** | `src/convergence/engine.ts` `[NEW]`, `src/replan/git-checkpoint-ledger.ts` `[NEW]`, `src/flight-recorder/{cas-blob-store,span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]`, `src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`, `src/evals/{runner,ablation}.ts` `[NEW]`, `src/render/{cleanup,learned,reflection}.ts` | `GitCheckpointLedger`, `ReplanWorktreeArchiveEntry`, `rewindWorktreeToStageCheckpoint`, `DEFAULT_CAPTURE_MODE`, `FlightRecorderCaptureMode`, `FlightRecorderCaptureModeSchema`, `FlightRecorderPrivacyConfig`, `FlightRecorderPrivacyConfigSchema`, `resolveEffectiveCaptureMode`, `setFlightRecorderCaptureMode`, `CasBlobRef`, `SpanRecord`, `FlightRecorderSqliteIndex`, `FlightRecorderPurgeRequestSchema`, `resolvePurgeIncludePinned`, `InvalidPurgeSelectorError`, `PinnedBlobProtectedError`, `purgeFlightRecorderData`, `scrubFixtureToSyntheticSkeleton`, `RefusedUnscrubbedRepoExport`, `RuleEnforcementEntry`, `ProseSentenceClass`, `TokenUsage` |

### 8.2 Key Architecture Decision Records (`ADR-34-01` .. `ADR-34-14`)

- **`ADR-34-01` (Per-Invocation `RunContext` Over Module Globals):** Rejected `AsyncLocalStorage` hidden globals in favor of explicit `StageContext.runCtx` threading so concurrent `FeatureDAG` lanes and unit tests construct isolated contexts in 1 line.
- **`ADR-34-02` (Tiered Playbook DAG Over Separate Slash Commands):** Kept `/super-dev` as the single front door while routing via grounded `ComplexityTier` × `PlaybookRoute` (`Tier 0..3`) + upward `escalateTier`.
- **`ADR-34-03` (Dual-Tree `DeltaSpec` Over Replacing `docs/specifications/`):** Preserved numbered `docs/specifications/NN-<slug>/` change packages while merging approved `ADDED/MODIFIED/REMOVED` blocks into `docs/specs/<domain>/spec.md` `[NEW]` (`RUL-34-01`).
- **`ADR-34-04` (Wave-0 + Disjoint `ownsFiles` Sub-Worktrees Over Free-Form Swarms):** Prohibited concurrent writes to overlapping files; shared contracts land single-threaded in `Wave 0` and parallel waves require disjoint `ownsFiles`.
- **`ADR-34-05` (SHA-256 `RedSnapshotLock` + Dedicated `red-test-reviewer.md` `[NEW]`):** Separated RED test review (with Two-Edit behavioral rubric) from `agents/code-reviewer.md` and cryptographically locked accepted RED files during GREEN (reconciled with Judge/HITL-approved `rebaselinePhaseIntegrityLock` `IntegrityBaselineRevision` on verified `control.testDefects`).
- **`ADR-34-06` (Execution-Gated `/interrogate` Over Prose Consensus Voting):** Adopted `pstack`'s re-executed `reproCommand` gate so speculative reviewer hallucinations are deterministically demoted.
- **`ADR-34-07` (Hermetic Polymorphic 5-Surface `local-ci` With Branded `LocalCiReadyProof` Over Remote Cloud CI):** Rejected remote GitHub Actions / `gh pr checks` polling in favor of 100% local `LocalCiAdapterPlan[]` orchestration across Web, Mobile, Desktop, CLI, and Library surfaces (`RUL-34-02`).
- **`ADR-34-08` (4-State Archive-Before-Reset `GitCheckpointLedger`):** Capture, `fsyncSync`, disk-verify, and CAS-snapshot (`putCasBlob`) committed, staged, unstaged tracked, and untracked (`.tar.zst`) worktree states under `<specDir>/replan-archive/` `[NEW]` before `git reset --hard <preStageHeadOid>` (`RUL-34-04`).
- **`ADR-34-09` (Lint-First `/correct` Promotion, Mutation-Fail Proof Gate & `/no-prose` Blinded Ablation Over Append-Only Prompt Rules):** Adopted `pstack`'s `/correct` and `/no-prose` enforcement hierarchy, proving every rule fails on a negative/historical fixture before deleting superseded prose and running 3-arm blinded ablation (`REQ-34-036..037`).
- **`ADR-34-10` (6 Orthogonal Macro-Stages `S1`–`S6`, Single-Source `spec-spine.json` `[NEW]` Strictly Discriminated `SpinePatchOperationSchema` & `"Mask, Don't Remove"` 4-Layer KV-Cache Alignment Over 18-Stage Prose Waterfalls):** Rejected `v0.2.9`'s 18-stage (`23`-node) waterfall and 6-file prose restatement (`ARCH-GAP-8`) in favor of `S1..S6` (`context-pack.ts` `[NEW]`, `spec-spine.ts` `[NEW]`, `cache-layout.ts` `[NEW]`), running `0`-token `analyzeSpecSpine()` before 1 unified `SpecGateReview` with `AssertFullSpinePatchCoverage`-checked, strictly discriminated `SpinePatchOperationSchema` (`additionalProperties: false`, non-empty `items` vs `removeIds` / `value`, `ConflictingSpinePatchError`, `UnknownTargetIdError`) delta repair across all 9 mutable `SpecSpine` sections, keeping sorted tool schemas unmutated across roles (`"Mask, Don't Remove"`), purging mid-prompt timestamps, and maintaining legacy 9-file validator support for `01..34` (`RUL-34-05`, `REQ-34-038`).
- **`ADR-34-11` (Early Multi-Feature `FeatureDAG`, `FoundationSpine F0` Hub Decoupling & Bors-Style Batch-then-Bisect `MergeRefinery` Over Stage-9-Only Waves):** Rejected funneling multi-feature epics through one monolithic spec and one global `GitCheckpointLedger` (`ARCH-GAP-9`) in favor of post-`S1` `FeatureDAG` (`G1..G6`), `FoundationSpine F0` hub/shared-contract decoupling (`separate-before-serializing-shared-state` + `no-cross-feature-internal-import`), `HostResourceGovernor`-throttled worktree lanes, in-memory `git merge-tree --write-tree` + `canReuseProof` (`ProofEquivalenceWitness` Case B) Batch-then-Bisect `MergeRefinery`, and `faultScope: "lane-local"` replan isolation (`REQ-34-039`).
- **`ADR-34-12` (Day-1 5-Surface Design-for-Testability Spine & Risk-Adaptive `Verify-DAG v2` Over Visible-Test-Only Prose Review):** Rejected post-hoc Stage-10 harness discovery and coder-visible-only test proxy reliance (`ARCH-GAP-10`, `SpecBench`, `ImpossibleBench`) in favor of stage-by-stage `TestabilityAndSeamsContract` (`dft/contracts.ts` `[NEW]`: Functional Core, `Providers`, `Prod* + Fake*` `*.contract.test.*`, triple-gated `/__test__/*` & `app-ctl` with Anti-Shortcut Law + prod-404 probe) paired with `Verify-DAG v2` (`V0` `diff-hygiene`, `V1` diff-hunk `mutation-gate`, `V2a` clean-room `blind-holdout`/EARS-PBT, `V2b` `statechart-gate`, `V2c` `blast-radius-gate`, `V2d` `parity-benchmark-gate`, and `V4` `rubfake-sieve` + `ThreeWayFaultRoute`, `REQ-34-040..042`).
- **`ADR-34-13` (3-Layer Zero-Token Anti-False-Green Defense — Real-Time `PreToolUse` `PhaseIntegrityLock` + Judge-Approved `rebaselinePhaseIntegrityLock`, Polyglot `V0.2` Anti-Cheat AST & `V0.3` Entrypoint Reachability Over Post-Hoc File Hashing Alone):** Rejected relying solely on post-hoc `RedSnapshotLock` file hashing (`ARCH-GAP-11`, `BenchJack` `arXiv:2605.12673`, `ennajari/Snitch` `arXiv:2608.29460`, `claude-code#319`/`#104504`/`#110483`, `webpro-nl/knip`), which leaves runner configs unlocked, permits `| tail` exit masking, locks broken internal self-mocks into tests, allows `NODE_ENV === "test"` / `VITEST` / `PYTEST_CURRENT_TEST` / `testing.Testing()` branches in `src/` to deceive `V2a` inside test runners, hides crashes behind swallowed `catch` blocks, and passes unwired "Island of Green" modules. Adopted a 3-layer `0`-token defense: (1) `src/implementation/phase-integrity-lock.ts` `[NEW]` (`PreToolUse` `checkPhaseIntegrityToolCall` blocking locked RED/E2E tests, `HARNESS_CONFIG_LOCK_PATTERNS`, and out-of-`ownsFiles` edits with an explicit `challenge-test` escape prompt + Judge/HITL-approved `rebaselinePhaseIntegrityLock` recording `IntegrityBaselineRevision` in `revisionHistory` & `spans.jsonl` `[NEW]` while keeping `HARNESS_CONFIG_LOCK_PATTERNS` locked + blocking `|| true` and un-`pipefail`ed test pipes + enforcing `verifyTestInventorySuperset` over `activeBaselineCollectedTestIds`), (2) `src/verification/anti-cheat-ast.ts` `[NEW]` (`V0.2` `runAntiCheatAstGate` enforcing all 5 `AntiCheatRuleId` rules with replacement-naming diagnostics), and (3) `src/verification/reachability-gate.ts` `[NEW]` (`V0.3` `runEntrypointReachabilityGate` failing closed whenever any new/modified `src/` module or symbol is reachable only from test files, `REQ-34-017`, `REQ-34-043..044`).
- **`ADR-34-14` (Local-Only Zero-Dependency Node Stdlib CAS `.zst` Flight Recorder [`DEFAULT_CAPTURE_MODE = "full"`], 5-Scope Zero-WAL-Residue `purgeFlightRecorderData` Hard Deletion, AST-Scrubbed Eval Harvester & Multi-Iteration Continuity Engine Over Destructive `rmSync` JSONL or External OTLP/Dolt Daemons):** Rejected both Option A (raw JSONL + `jq` `O(N)` scans leaving cross-run SQL forensics and Iteration $1 \to 30$ invariant/verification drift unsolved) and Option C (external Arize Phoenix/Langfuse OTLP servers + external `duckdb`/`bd`/`openspec` CLIs adding daemon/binary drag across operator machines) in favor of Option B (`ARCH-GAP-12`, `RUL-34-06`, `REQ-34-045..046`). Built 100% on Node.js stdlib (`node:sqlite` `DatabaseSync` WAL + FTS5, `node:zlib.zstdCompressSync`, `node:crypto` SHA-256 — `0` new npm dependencies) as local developer-tool operational telemetry (`0` remote servers/uploads, `0600` local `~/.super-dev/` storage analogous to `git reflog` / shell history, configurable anytime via `/super-dev logs mode <full|full-raw|metadata-only>` [`setFlightRecorderCaptureMode`] or `.super-dev/config.json` `[NEW]` / `~/.super-dev/config.json`), `src/flight-recorder/{cas-blob-store,span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]` enforces `FlightRecorderPrivacyConfig` with **`DEFAULT_CAPTURE_MODE = "full"`** (`FlightRecorderCaptureMode`: `"full" | "full-raw" | "metadata-only"`, where default `"full"` masks **only** `.env`/Bearer-Basic/PEM/`sk-*`/`ghp_*`/`github_pat_*`/`AIza*`/`xox[baprs]-*` credentials with `[REDACTED]` before SHA-256 hashing and persists 100% full untruncated prompts, assistant/thinking turns, `tool_execution_end` args/stdout/stderr/exitCodes, gate tracebacks, and pre-rollback `git diff` patches captured before `rollbackWorktreeTo`'s `git reset --hard` into `0600` `~/.super-dev/blobs/<aa>/<sha256>.zst` `[NEW]`; `"full-raw"` disables regex/secret masking only when `allowUnmaskedSecrets: true`, otherwise `resolveEffectiveCaptureMode` safely downgrades `"full-raw"` to `"full"`; and explicit opt-out `"metadata-only"` bypasses `putCasBlob` with `blobRelPath: null`, `compressedBytes: 0` so zero prompt/thinking/tool/gate/diff blobs touch CAS disk), folds 4-layer OTel `gen_ai.*` `spans.jsonl` `[NEW]` into `<15ms` `~/.super-dev/index.sqlite` `[NEW]`, pairs routine `archiveAndPruneFlightRecorder` (`14d` hot / `180d` cold `~/.super-dev/archives/<YYYY-MM>/<runId>.flight.zst` `[NEW]`, bounded `pinnedBlobRetentionDays: 365`, routine `index.sqlite` `[NEW]` preservation) with explicit operator `purgeFlightRecorderData` (`/super-dev logs purge` validated by 5-scope discriminated `FlightRecorderPurgeRequestSchema` [`scope: "run" | "repo" | "blob" | "age" | "all"`, `additionalProperties: false`, `InvalidPurgeSelectorError`, `PinnedBlobProtectedError`] under exclusive `~/.super-dev/.flight-recorder.lock` `[NEW]`: `PRAGMA secure_delete = ON;` -> transactional `DELETE` across all `FLIGHT_RECORDER_SQLITE_TABLES` + `INSERT INTO diagnostics_fts(diagnostics_fts) VALUES('rebuild');` + CAS refcount `.zst` unlink & `.flight.zst` `[NEW]` rewrite/unlink -> `PRAGMA wal_checkpoint(TRUNCATE); VACUUM; PRAGMA wal_checkpoint(TRUNCATE);` -> `walBytesAfterPurge === 0` `0`-byte `~/.super-dev/index.sqlite-wal` `[NEW]` & zero byte residue across `~/.super-dev/index.sqlite` `[NEW]`, `~/.super-dev/index.sqlite-wal` `[NEW]`, and `~/.super-dev/index.sqlite-shm` `[NEW]`), and powers `/super-dev inspect` + local-by-default `harvestFailedRunToEvalFixture` (`~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` `[NEW]` `0600`, gating tracked `src/evals/fixtures/postmortems.json` `[NEW]` behind BOTH `scrubFixtureToSyntheticSkeleton` `fn_1`/`Type_A`/`"STR_1"` AST scrubbing throwing `RefusedUnscrubbedRepoExport` AND `confirmSourceTreeExport: true`); paired with `src/continuity/{repo-map-cache,invariants-ledger,feature-map-upkeep}.ts` `[NEW]` (`<200ms` `(relPath, gitBlobSha)` `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` `[NEW]`, `.super-dev/invariants.json` `[NEW]` `syncCommit` Decision Tombstones, `.pi/skills/verify-<app>/features/*.md` `[NEW]` cumulative regression upkeep, and `<repoSlug>`-partitioned `~/.super-dev/projects/<repoSlug>/learned.json` `[NEW]` vs `~/.super-dev/global-learned.json` `[NEW]`).

## Numeric Constants

- **Has numeric constants requiring validation**: `false` (all operational thresholds—2-strike Premise Check, `>= 2`-hit `/correct` promotion, `>= 3` isolated `/no-prose` ablation replicates, `>= 5` interleaved `benchmark-checklist` A/B runs, 80% soft-deadline wrap-up, `14d` hot / `180d` cold `.flight.zst` & `pinnedBlobRetentionDays: 365` retention (`RUL-34-06`), `HostResourceGovernor` pool caps, and `local-ci` timeouts—are deterministic policy parameters configurable via `RunOptions` / `config.json` / `.super-dev/local-ci.json` `[NEW]`, while `S3.1b` `prototype` is generalized to pre-design `R-EMPIRICAL-FORK` spikes in `/tmp/superdev-spike-<runId>/` `[NEW]`).
