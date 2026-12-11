# Technical Specification — Next-Generation Agentic SDLC Remediation & Architecture Evolution (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `06-specification.md`
- **Date:** `2026-12-11`
- **Baseline Version:** `v0.4.93` (`src/version.ts:12`, `package.json:3`, commit `75bd54e` / `e53d57b`: `194` non-test `src/**/*.ts` modules + `16` colocated `src/**/*.test.ts` suites = `210` files under `src/`, `293` `tests/**/*.test.ts` suites = `309` total Vitest suites with `308/309` passing at baseline and `tests/verification-fix-commit.test.ts:100` failing due to `D-09`, `34` `agents/*.md` manifests [`31` registered in `src/agents/register-agents.ts:108-147` + `3` dead unregistered `qa-agent.md`, `build-cleaner.md`, `handoff-writer.md` -> `35/35` registered after `Wave 3`] + `5` `agents/lang/*.md` overlays)
- **7-Phase SemVer Sequence (`AGENTS.md:89-93` `1..99` Patch Rollover):** `0.4.94` (`Wave 0`) -> `0.4.95` (`Wave 1`) -> `0.4.96` (`Wave 2A`) -> `0.4.97` (`Wave 2B`) -> `0.4.98` (`Wave 3`) -> `0.4.99` (`Wave 4A`) -> `0.5.1` (`Wave 4B` — patch `99` rolls over to minor `5`, patch `1`; never `0.4.100` or `0.5.0`)
- **Upstream Normative Inputs:**
  - `docs/specifications/34-next-gen-agentic-sdlc/00-findings-dossier.md` (`D-01`..`D-44`, `GAP-1`..`GAP-8`, `ARCH-GAP-1`..`ARCH-GAP-12`, `PROMPT-01`..`PROMPT-11`, `HACK-01`..`HACK-04`)
  - `docs/specifications/34-next-gen-agentic-sdlc/01-requirements.md` (`REQ-34-001`..`REQ-34-046`, `AC-01`..`AC-46`, `RUL-34-01`..`RUL-34-06`)
  - `docs/specifications/34-next-gen-agentic-sdlc/02-bdd-scenarios.md` (`SCENARIO-001`..`SCENARIO-041` / `BDD-34-001`..`BDD-34-041`)
- **Companion Deliverables:**
  - `docs/specifications/34-next-gen-agentic-sdlc/07-implementation-plan.md` (5-Wave / 7-Phase rollout DAG & verification gates)
  - `docs/specifications/34-next-gen-agentic-sdlc/08-task-list.md` (Atomic tasks `TASK-0.1`..`TASK-4.13` across `37` tasks with disjoint intra-phase `ownsFiles`, zero cross-wave forward imports, and TDD targets)

> **Spec 33 Grounding Rule:** Every path without `[NEW]` in this specification is a verified file present in repository `HEAD` (`v0.4.93`, `75bd54e` / `e53d57b`). Every proposed module, directory, config, skill, or test file to be created during Waves 0–4 carries an explicit `[NEW]` marker (`59` canonical `[NEW]` `src/**/*.ts` modules, `tsconfig.build.json` `[NEW]`, `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`, and `4` `[NEW]` `agents/*.md` manifests).

---

## Summary

Spec 34 specifies the exact TypeScript interfaces, `"typebox"` (`1.1.38`) runtime schemas, deterministic state machines, `P2` external-text/CLI parser grammar tables, `P3` concurrency failure-path matrices, `P5` checker-failure non-punishment contracts, `P8` composite loop-termination bounds, polymorphic `local-ci` adapters, and agent prompt boundaries required to evolve `pi-super-dev` (`v0.4.93`) across **7 Architectural Pillars (`P1`–`P7`)**, **6 Orthogonal Macro-Stages (`S1`–`S6`)**, and **5 Delivery Waves (`Wave 0`–`Wave 4`, `7` independently landable phases)**:

1. **`P1` (`Wave 0`–`Wave 1`):** Encapsulate all mutable per-run state in `RunContext` (`src/context/run-context.ts` `[NEW]`), centralize shared leaf TypeBox schemas and witness contracts at common-ancestor scope in `src/contracts/spec34-leaf-schemas.ts` `[NEW]` (`P6`, `0` internal imports), replace silent `writerTask` `return result.control ?? {}` (`src/nodes.ts:904`) fallbacks with discriminated `StageOutcome<T>` (`src/contracts/stage-outcome.ts` `[NEW]`), accept `[]` across all array-typed control keys in `missingControlKeys` (`src/control.ts:272-295`), guard `adjudicateInputEvent` (`src/extension/event-handlers.ts:31-62`) by `rootSessionId` while isolating `pi-agent-core` child sessions (`noExtensions: true` + `{ source: "extension" }` in `src/agents/pi-agent-core-backend.ts:289-338,394`), register new runtime/report basenames in `HARNESS_FILE_ROLES` (`src/harness-paths.ts:82-159`) + `stateFileFor` (`src/state/state-root.ts:163-198`) and `.super-dev/runs/` excludes (`src/setup/env-files.ts:94-122`, `src/runtime-state-git.ts:73-200`), isolate `.env` into immutable `envOverrides`, and enforce `realpathSync` + pre-dirty restore across `src/child-guards/safety-guard.ts:52-155` and `src/workflow/source-boundary.ts:146` (`AC-01`..`AC-06`).
2. **`P2` (`Wave 2A` & `Wave 2B`):** Collapse the multi-stage prose waterfall into **6 Orthogonal Macro-Stages (`S1: Ground & Route`, `S2: Specify Contract`, `S3: Architect & Plan Waves`, `S4: Execute`, `S5: Verify & Local-CI`, `S6: Land & Distill`)** backed by single-source `SpecSpine` (`src/specs/spec-spine.ts` `[NEW]`), `SpecArtifactBridge` (`src/specs/spine-bridge.ts` `[NEW]` bridging `spec-spine.json` `[NEW]` / `BugfixPin` / `QuickSpec` into legacy 9-file stage readers), and 4-Layer `PrefixCachePromptLayout` (`src/prompts/cache-layout.ts` `[NEW]`); route every task *after* explore-once `RepoContextPack` grounding into `ComplexityTier` (`"investigation" | "fast-fix" | "lite-feature" | "full-sdlc"` in `src/router/playbook-router.ts` `[NEW]`, running read-only Tier 0 `S1` before `setup` allocates worktrees); and decompose multi-capability epics at `E0` (`epic-dag.json`) into `FoundationSpine F0` + `FeatureDAG` (`src/dag/feature-dag.ts` `[NEW]`) + deadlock-free `HostResourceGovernor` (`src/dag/resource-governor.ts` `[NEW]`) + post-`SIGKILL` `OrphanReaper` (`src/dag/orphan-reaper.ts` `[NEW]`, `~/.super-dev/active-leases.json` `[NEW]`) + Bors-style `MergeRefinery` (`src/dag/merge-refinery.ts` `[NEW]`) (`AC-07`..`AC-10`, `AC-31`, `AC-38`..`AC-39`).
3. **`P3` (`Wave 2A` & `Wave 2B`):** Execute explore-once `RepoContextPack` + `TestabilityAudit` (`src/grounding/context-pack.ts` `[NEW]`) and conditional `debug` *before* routing/research/design/spec, sustain Iteration `1..N` continuity via `(relPath, gitBlobSha)`-keyed `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` `[NEW]` (`src/continuity/repo-map-cache.ts` `[NEW]`, `{ timeout: 5_000 }`), single-writer `syncCommit`-pinned `.super-dev/invariants.json` `[NEW]` Decision Tombstones (`src/continuity/invariants-ledger.ts` `[NEW]`), and `.pi/skills/verify-<app>/features/*.md` `[NEW]` regression journey upkeep (`src/continuity/feature-map-upkeep.ts` `[NEW]`), fix `.knowledge.json` `"assessment"` and `design?.docPath` wiring (`src/render/knowledge.ts:99-111`, `src/prompts.ts:351,356`), resolve ambiguities via interactive Q&A or `RulingsLedger`, and archive `ADDED / MODIFIED / REMOVED` `DeltaSpec` blocks (`src/specs/delta-spec.ts` `[NEW]`) into `docs/specs/<domain>/spec.md` `[NEW]` (`AC-11`..`AC-14`, `AC-38`, `AC-46`).
4. **`P4` (`Wave 3`):** Integrate Stage-9 enhancements into `v0.4.93`'s house-grammar `src/stages/implementation/` modules (`src/stages/implementation/{wave-scheduler,brief-sharder,phase-runner,lint-synthesizer,phase-integrity-lock}.ts` `[NEW]` + existing `red-snapshot.ts` + `KNOWN_PARTS` in `tests/implementation-source-surface.test.ts:20-64`), enforce single-threaded `Wave 0` Testability & Contract Spine locks (`src/dft/contracts.ts` `[NEW]` with discriminated `TestControlPlaneSpecSchema`), synthesize target-repo lints with mutation-fail proof (`lint-synthesizer.ts` `[NEW]`) and self-hosting harness invariants (`src/lint/harness-invariants.ts` `[NEW]`), shard briefs with `<untrusted-context>` fences (`src/fence.ts`), enforce real-time `PreToolUse` + synchronous post-turn `verifyPhaseIntegrityPostTurn` + bounded `rebaselinePhaseIntegrityLock` (`MAX_PHASE_REBASELINES = 2`, seen-digest check) + `P2`-enumerated `parseCollectedTestIds` (`phase-integrity-lock.ts` `[NEW]`), harden `deliverable.ts` / `bootstrap.ts`, and reconcile the `35`-agent roster (`src/agents/register-agents.ts:108-147`) and `src/prompts/{index,upstream,implementation,verification,ci}.ts` `[NEW]` (`AC-15`..`AC-19`, `AC-33`, `AC-36`, `AC-40`, `AC-43`).
5. **`P5` (`Wave 4A`):** Upgrade Stage 10 (`src/stages/verify/{index,nodes,steps,evidence,boundary}.ts`) into **Risk-Adaptive `Verify-DAG v2` (`V0..V5`)**: budget-free `SensorGateResult` (`src/verification/sensors.ts` `[NEW]`), `V0.2` `0`-token AST diff-hygiene (`src/verification/diff-hygiene.ts` `[NEW]`) & polyglot anti-cheat AST gate (`src/verification/anti-cheat-ast.ts` `[NEW]`), `V0.3` `0`-token production-entrypoint reachability gate (`src/verification/reachability-gate.ts` `[NEW]` seeded with framework & `F0` globs), `V1` assertion monotonicity + diff-hunk mutation (`src/verification/mutation-gate.ts` `[NEW]`), `V2a` `.super-dev/runs/<runId>/holdout-cleanroom/` `[NEW]` blind holdouts + EARS-PBT (`src/verification/blind-holdout.ts` `[NEW]`), `V2b` outside-worktree `/statechart` (`src/verification/statechart-gate.ts` `[NEW]`), `V2c` `/blast-radius` (`src/verification/blast-radius-gate.ts` `[NEW]`), `V2d` same-engine `visual-parity` & `benchmark-checklist` (`src/verification/parity-benchmark-gate.ts` `[NEW]`), `V3` `verify-<app>` (`src/verification/verify-profile.ts` `[NEW]`), `V4` `RubFake` (`src/verification/rubfake-sieve.ts` `[NEW]`) + allowlisted `shell: false` `/interrogate` (`src/verification/interrogate.ts` `[NEW]`), and `V5` `ThreeWayFaultRoute` + `P5` `CHECKER_DEGRADED` non-punishment minting `VerificationProof` v2 (`src/verification/proof.ts` `[NEW]`) (`AC-20`..`AC-24`, `AC-32`, `AC-41`..`AC-42`, `AC-44`).
6. **`P6` (`Wave 2B` & `Wave 4B`):** Add polymorphic 5-surface proof-carrying `src/ci/{types,detect,web-compose-adapter,mobile-emulator-adapter,desktop-native-adapter,cli-and-library-adapters,local-ci}.ts` `[NEW]` across `"web-service" | "mobile-app" | "desktop-app" | "cli-tui" | "library-sdk"`, `LOCAL_CI_EXIT_CODES` `{0, 2, 3, 4, 5, 6, 7, 64}`, `P2` Docker-NDJSON vs Podman-JSON `ps`/`port` parsers, cross-OS process/port/filesystem helpers, `NOT_APPLICABLE` `lci2BootMigrateDoctor` support for `LibraryPackageAdapter`, guaranteed teardown, and `canReuseProof` Case A/B proof reuse (`AC-25`..`AC-27`).
7. **`P7` (`Wave 1` & `Wave 4B`):** Unify all loops onto `ConvergenceEngine` (`src/convergence/{premise-check,engine}.ts` `[NEW]`) with Qwen3.8 thinking-starvation detection, fold 4-state `GitCheckpointLedger` archival directly into `src/stages/checkpoint-rollback.ts` wired onto `RouteBackSignal` (`src/routing/walker.ts:261-306`), promote `>= 2`-hit recurring mistakes via `/correct` (`src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`), fold `/no-prose` 3-arm blinded ablation (`src/evolution/eval-layer/ablation.ts` `[NEW]`) and postmortem replay (`src/evolution/eval-layer/postmortem-replay.ts` `[NEW]`, `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`) into `v0.4.93`'s `src/evolution/eval-layer/`, capture spans across `src/agents/delegation-backend.ts`, `src/agents/pi-agent-core-backend.ts`, and relative-import-free `src/child-guards/telemetry-guard.ts` `[NEW]` into the `0600` CAS `.zst` + `node:sqlite` Flight Recorder (`src/flight-recorder/{cas-blob-store,span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]`), route all operator CLI subcommands synchronously (`0` LLM calls) via `ParsedSuperDevCommand` (`src/extension/tool-args.ts`), and emit clean builds via `tsconfig.build.json` `[NEW]` (`AC-28`..`AC-30`, `AC-34`..`AC-35`, `AC-37`, `AC-45`..`AC-46`).

---

## 1. Pillar 1 (`P1`) — `RunContext`, `StageOutcome<T>`, Common-Ancestor Leaf Schemas & Safety Contracts

**Covers:** `REQ-34-001`..`REQ-34-006` · `AC-01`..`AC-06`, `AC-32`..`AC-34` · `SCENARIO-001`..`SCENARIO-006` · Defects `D-01`..`D-06`, `D-09`, `D-11`, `D-16`, `D-20`, `D-22`, `D-24`, `D-26`, `D-27a`, `D-41a` (`D-07`, `D-08`, `D-13` verified FIXED in `v0.4.93`).

### 1.1 Per-Run `RunContext` (`src/context/run-context.ts` `[NEW]`) & Session/Backend Isolation

All remaining process-global mutable run singletons (`activeRun` & `inFlight` in `src/extension.ts:66,72`, `heldRunLockPath` in `src/setup/run-lock.ts:20`, `activeTracker` in `src/tracking.ts:630`, `currentRunDir` in `src/render/super-dev-dir.ts:276`, `seqCache` in `src/runlog.ts:158`, and `signatureCalls`/`runCalls` in `src/stages/judge.ts:168-169`) SHALL be encapsulated in an explicit per-invocation `RunContext` threaded through `StageContext.runCtx`:

```ts
// src/context/run-context.ts [NEW]
import type { ChangeTracker } from "../tracking.ts";

export type StateRootMode = "spec-dir" | "external";

export interface OwnerLockToken {
  readonly pid: number;
  readonly processStartEpochMs: number;
  readonly ownerToken: string; // UUIDv4 — prevents same-PID in-process sibling lanes from stealing each other's lock!
  readonly acquiredAtEpochMs: number;
}

export interface LlmBudget {
  readonly maxAgents: number;
  used(): number;
  remaining(): number;
  /** Peek without consuming; used ONLY by kind === "agent" nodes. */
  canSpend(): boolean;
  /** Atomic reservation; returns false when used >= maxAgents. */
  trySpend(): boolean;
}

export interface JudgeBudgetState {
  readonly maxCallsPerRun: number;
  readonly maxCallsPerSignature: number;
  runCalls: number;
  readonly signatureCalls: Map<string, number>;
}

export interface RunContext {
  readonly runId: string;                              // UUIDv4 (never specIdentifier)
  readonly hostProcessStartEpochMs: number;            // Paired with process.pid for orphan-lease & lock liveness
  readonly rootSessionId: string | null;               // Host Pi session ID for adjudicateInputEvent guard
  readonly runDir: string;                             // Immutable ~/.super-dev/runs/<ts>-<id>
  readonly stateRootMode: StateRootMode;               // RUL-34-03 path resolver delegating to stateFileFor
  readonly envOverrides: ReadonlyMap<string, string>;  // Parsed .env (never mutates host process.env)
  readonly llmBudget: LlmBudget;
  readonly judgeBudget: JudgeBudgetState;
  readonly seqCounters: Map<string, number>;           // Per-ledger-file monotonic seq
  readonly heldLockPaths: Map<string, OwnerLockToken>; // Released deterministically by ownerToken in finally
  readonly abortController: AbortController;           // Linked to parent options.signal
  activeTracker: ChangeTracker | null;
  statsUpdated: boolean;                               // Ensures updateStats(runDir) runs <= 1x
  resolveStateFile(specDir: string, filename: string): string;
}
```

- **Parent Signal Linking & Deterministic `parallel()` (`src/nodes.ts:60-87,402-485`, `src/workflow.ts` — Fixes `D-24`, `AC-06`):**
  - `createRunContext` binds `options.signal` via `AbortSignal.any([options.signal, abortController.signal])` (cleaning listeners in `finally`).
  - `runConcurrent` (`src/nodes.ts:60-87`) pre-allocates `const results: NodeResult[] = Array.from({ length: items.length }, () => ({ status: "cancelled" }));` and writes by input index `results[idx] = outcome` (zero sparse `undefined` holes and deterministic input-index ordering in `parallel()` and `ctx.parallel`).
- **Live `v0.4.93` `D-01` Session-Scoped Input Guard & `pi-agent-core` Child Isolation (`src/extension/event-handlers.ts:31-62`, `src/extension/run-state.ts`, `src/agents/pi-agent-core-backend.ts:289-338,394` — Fixes `D-01`, `AC-01`, `SCENARIO-001`):**
  - `ActiveRun` (`src/extension/run-state.ts`) records `readonly rootSessionId: string | null` from `ctx.sessionManager?.getSessionId?.() ?? null`.
  - `adjudicateInputEvent(activeRun, event, eventSessionId)` (`src/extension/event-handlers.ts:31-62`) returns `{ action: "continue" }` whenever `event?.source !== "interactive"` OR `(activeRun.rootSessionId !== null && eventSessionId !== undefined && eventSessionId !== activeRun.rootSessionId)`.
  - `src/agents/pi-agent-core-backend.ts:289-338,394` sets `noExtensions: true` on child `DefaultResourceLoader` options (loading only explicit guard extensions) AND passes `{ source: "extension" }` on every `session.prompt(effectivePrompt, { source: "extension" })` call so `@earendil-works/pi-coding-agent` never defaults `options?.source` to `"interactive"` and never hijacks child turns into `.user-notes.json`.
  - Note: `D-13` (`typeof note === "string" ? note : note.text` at `src/workflow/agent-call-assembly.ts:82`) was fixed in `v0.3.56` and is pinned by regression tests in `tests/workflow-user-steer.test.ts`.

### 1.2 Discriminated `StageOutcome<T>` (`src/contracts/stage-outcome.ts` `[NEW]`), `RouteBackSignal` & Stream Resilience

```ts
// src/contracts/stage-outcome.ts [NEW]
import type { ControlObj } from "../types.ts";

export type NodeKind = "agent" | "sensor" | "composite";

export type StageFailureKind =
  | "agent-error"
  | "non-retryable-provider"
  | "control-missing"
  | "schema-invalid"
  | "sensor-failed"
  | "boundary-violation"
  | "budget-exhausted";

export type StageOutcome<T = ControlObj> =
  | { readonly status: "ok"; readonly value: T; readonly artifactPaths?: readonly string[] }
  | { readonly status: "skipped"; readonly reason: string }
  | { readonly status: "cancelled"; readonly reason?: string }
  | { readonly status: "paused"; readonly checkpointPath: string; readonly reason: string }
  | {
      readonly status: "failed";
      readonly failureKind: StageFailureKind;
      readonly retryable: boolean;
      readonly error: string;
    };
```

- **Strict `writerTask` & `renderAndWrite` Contract (`src/nodes.ts:904`, `src/render/render.ts:546-604` — Fixes `D-04a` residual, `AC-02`, `SCENARIO-002`):**
  1. If `result.error` is non-empty, `writerTask` returns `{ status: "failed", failureKind: isNonRetryableAgentError(result.error) ? "non-retryable-provider" : "agent-error", retryable: !isNonRetryableAgentError(result.error), error: result.error }`.
  2. If `!result.control`, `writerTask` (`src/nodes.ts:904`) returns `{ status: "failed", failureKind: "control-missing", retryable: true, error: "${spec.id}: agent produced no control object" }` — replacing `return result.control ?? {};` so missing controls never pass as `status: "ok"`.
  3. If `STAGE_MODELS[spec.id]` is registered and `renderAndWrite(...)` returns `null`, `writerTask` returns `{ status: "failed", failureKind: "schema-invalid", retryable: true, error: "${spec.id}: control failed TypeBox schema validation" }` without mutating `state[spec.id]`, preventing `readSpecDoc` (`src/doc-validators.ts:389-415`) from pairing stale Round-1 `.md` files with failed Round-2 controls.
  4. In reviewer steps (`src/stages/artifact-convergence/rounds.ts`, `src/stages/spec-convergence.ts`), when `reviewResult.status === "failed"` and `stageResult.status === "ok"`, the engine retries **only the reviewer** up to 2 times (`P5`) before invalidating writer output.
- **`RouteBackSignal` Replan Classification, `TRANSIENT_RE` & `D-06` Infrastructure Filtering (`src/routing/router.ts:139-152`, `src/routing/walker.ts:261-306`, `src/workflow/run-status.ts:82`, `src/workflow/agent-retry.ts:28`, `src/stages/artifact-convergence/node.ts:271`, `src/stages/artifact-convergence/feedback.ts:40-55`, `src/stages/spec-convergence.ts:122-135` — Fixes `D-02`, `D-05`, `D-06`, `V-P3-03` #1, `AC-04`, `SCENARIO-004`):**
  - Instead of reviving retired convergence-loop process restarts, upward replan exits route through `v0.4.93`'s `RouteBackSignal` (`src/routing/router.ts:139-152`, `withInlineRouteBack` in `src/routing/walker.ts:261-306`). When an unhandled `RouteBackSignal` or replan cap surfaces to `deriveRunStatus` (`src/workflow/run-status.ts:82`), classification checks `isRouteBackSignal(err)` / structured `replanAbort === true` rather than substring-matching `abortError.includes("REPLAN at round cap")`.
  - `TRANSIENT_RE` (`src/workflow/agent-retry.ts:28`) expands to match `/responses stream ended before a terminal response event|premature close|terminated|fetch failed|epipe|socket hang up|econnreset|etimedout|\b(?:429|500|502|503|504|529)\b/i`.
  - Transport/provider failures (`*-agent-failed`) are recorded in `events.jsonl` and `.environment-faults.jsonl` with `blocking: false` — **never** as `blocking: true` semantic findings in `.convergence-ledger.json` (`src/stages/artifact-convergence/feedback.ts:40-55`, `src/stages/spec-convergence.ts:122-135`). Additionally, `src/stages/artifact-convergence/node.ts:271` deletes the duplicate unfiltered `...prior.findings.map((f) => f.id)` spread that was re-injecting `*-agent-failed` IDs right after filtering them out (`V-P3-03` #1).

### 1.3 Common-Ancestor Leaf Contract Schemas (`src/contracts/spec34-leaf-schemas.ts` `[NEW]` — `P6`, Zero Cross-Wave Imports)

Per `AGENTS.md` `P6` (*"shared values live at common-ancestor scope"*), `src/contracts/spec34-leaf-schemas.ts` `[NEW]` lands in **Wave 1 (`TASK-1.1`)** importing **exclusively from `"typebox"`** (`0` repo-internal imports). Domain modules in Waves `2A`–`4B` import and re-export these leaf schemas and witness interfaces so **zero** cross-wave forward imports and **zero** task dependency cycles exist anywhere in `src/`:

```ts
// src/contracts/spec34-leaf-schemas.ts [NEW]
import { Type, type Static } from "typebox";

export const ComplexityTierSchema = Type.Union([
  Type.Literal("investigation"), // Tier 0: read-only S1 cited answer, 0 worktrees/commits
  Type.Literal("fast-fix"),      // Tier 1: <= 3 files, bug/refactor
  Type.Literal("lite-feature"),  // Tier 2: fused S2+S3 QuickSpec
  Type.Literal("full-sdlc"),     // Tier 3: full S1..S6 rigor
]);
export type ComplexityTier = Static<typeof ComplexityTierSchema>;

export const PlaybookRouteSchema = Type.Union([
  Type.Literal("investigation"),
  Type.Literal("bug-fix"),
  Type.Literal("refactor"),
  Type.Literal("lite-feature"),
  Type.Literal("full-architecture"),
]);
export type PlaybookRoute = Static<typeof PlaybookRouteSchema>;

export const AppSurfaceKindSchema = Type.Union([
  Type.Literal("web-service"),
  Type.Literal("mobile-app"),
  Type.Literal("desktop-app"),
  Type.Literal("cli-tui"),
  Type.Literal("library-sdk"),
]);
export type AppSurfaceKind = Static<typeof AppSurfaceKindSchema>;

export const RiskTriggerIdSchema = Type.Union([
  Type.Literal("R-EXT-DEPS"),
  Type.Literal("R-EMPIRICAL-FORK"),
  Type.Literal("R-STATE"),
  Type.Literal("R-BLAST"),
  Type.Literal("R-PARITY"),
  Type.Literal("R-PERF"),
]);
export type RiskTriggerId = Static<typeof RiskTriggerIdSchema>;

export const UpstreamReplanTargetSchema = Type.Union([
  Type.Literal("S1"),
  Type.Literal("S2"),
  Type.Literal("S3"),
  Type.Literal("classify"),
  Type.Literal("assessment"),
  Type.Literal("requirements"),
  Type.Literal("bdd"),
  Type.Literal("research"),
  Type.Literal("design"),
  Type.Literal("prototype"),
  Type.Literal("lite-spec"),
  Type.Literal("spec"),
]);
export type UpstreamReplanTarget = Static<typeof UpstreamReplanTargetSchema>;

export const DeltaSpecOperationSchema = Type.Object({
  domain: Type.String({ pattern: "^[a-z0-9][a-z0-9-]*$" }),
  added: Type.Array(Type.Object({ id: Type.String(), title: Type.String(), body: Type.String() }, { additionalProperties: false })),
  modified: Type.Array(Type.Object({ id: Type.String(), title: Type.String(), body: Type.String() }, { additionalProperties: false })),
  removed: Type.Array(Type.Object({ id: Type.String(), reason: Type.String() }, { additionalProperties: false })),
}, { additionalProperties: false });
export type DeltaSpecOperation = Static<typeof DeltaSpecOperationSchema>;

export const RulingEntrySchema = Type.Object({
  id: Type.String({ pattern: "^RUL-\\d{2,}$" }),
  question: Type.String(),
  ruling: Type.String(),
  rationale: Type.String(),
  costIfWrong: Type.Union([Type.Literal("low"), Type.Literal("medium"), Type.Literal("high")]),
}, { additionalProperties: false });
export type RulingEntry = Static<typeof RulingEntrySchema>;

export const CouplingKindSchema = Type.Union([
  Type.Literal("none"),
  Type.Literal("hub-registration"),
  Type.Literal("shared-contract"),
  Type.Literal("runtime-behavior"),
  Type.Literal("informational"),
]);
export type CouplingKind = Static<typeof CouplingKindSchema>;

export const FoundationSpineSchema = Type.Object({
  id: Type.Union([Type.Literal("F0"), Type.Literal("F0_v2")]),
  summary: Type.String({ minLength: 10 }),
  sharedContracts: Type.Array(Type.String()),
  decouplingSeams: Type.Array(Type.Object({
    hubKind: Type.Union([
      Type.Literal("router"),
      Type.Literal("orm-schema"),
      Type.Literal("ui-navigation"),
      Type.Literal("di-registry"),
      Type.Literal("i18n-catalog"),
      Type.Literal("barrel-export"),
      Type.Literal("lockfile-deps"),
    ]),
    mechanism: Type.String(),
    discoveryGlobs: Type.Optional(Type.Array(Type.String())), // Seeded into V0.3 reachability-gate roots!
    filesTouched: Type.Array(Type.String()),
  }, { additionalProperties: false })),
  boundaryLintRuleIds: Type.Array(Type.String(), { minItems: 1 }),
  verificationHarnessFiles: Type.Array(Type.String()),
  ownsFiles: Type.Array(Type.String(), { minItems: 1 }),
}, { additionalProperties: false });
export type FoundationSpine = Static<typeof FoundationSpineSchema>;

export const FeatureNodeSchema = Type.Object({
  id: Type.String({ pattern: "^F[1-9]\\d*$" }),
  slug: Type.String({ pattern: "^[a-z0-9][a-z0-9-]*$" }),
  title: Type.String({ minLength: 4 }),
  tier: ComplexityTierSchema,
  specShardDir: Type.String({ minLength: 1 }),
  ownsFiles: Type.Array(Type.String(), { minItems: 1 }),
  consumesContracts: Type.Array(Type.String()),
  dependsOn: Type.Array(Type.String()),
  surfaces: Type.Array(AppSurfaceKindSchema),
  estimatedWeight: Type.Integer({ minimum: 1, maximum: 5 }),
}, { additionalProperties: false });
export type FeatureNode = Static<typeof FeatureNodeSchema>;

export const FeatureDAGSchema = Type.Object({
  epicId: Type.String(),
  epicSlug: Type.String(),
  throughputCheckpoint: Type.Object({
    blockingFirstSteps: Type.String({ minLength: 8 }),
    independentWorkstreams: Type.String({ minLength: 8 }),
    sharedMutableStatePlan: Type.String({ minLength: 8 }),
    smallestSafeDecomposition: Type.String({ minLength: 8 }),
  }, { additionalProperties: false }),
  spine: FoundationSpineSchema,
  features: Type.Array(FeatureNodeSchema, { minItems: 1 }),
  pairwiseCoupling: Type.Array(Type.Object({
    fromFeature: Type.String(),
    toFeature: Type.String(),
    couplingKind: CouplingKindSchema,
    evidence: Type.String({ minLength: 8 }),
    resolution: Type.String({ minLength: 8 }),
  }, { additionalProperties: false })),
}, { additionalProperties: false });
export const FeatureDagSchema = FeatureDAGSchema;
export type FeatureDAG = Static<typeof FeatureDAGSchema>;

export const LeafPhaseDeliverablesSchema = Type.Object({
  requireFiles: Type.Optional(Type.Array(Type.String())),
  requireContains: Type.Optional(Type.Array(Type.Object({
    file: Type.String(),
    pattern: Type.String(),
  }, { additionalProperties: false }))),
  requireNotContains: Type.Optional(Type.Array(Type.Object({
    file: Type.String(),
    pattern: Type.String(),
  }, { additionalProperties: false }))),
  requireScenarios: Type.Optional(Type.Array(Type.String())),
  requireTests: Type.Optional(Type.Array(Type.String())),
}, { additionalProperties: false });
export type LeafPhaseDeliverables = Static<typeof LeafPhaseDeliverablesSchema>;

export const WaveTaskSliceSchema = Type.Object({
  id: Type.String({ pattern: "^TASK-\\d+\\.\\d+$" }),
  wave: Type.Integer({ minimum: 0 }),
  name: Type.String(),
  description: Type.String(),
  ownsFiles: Type.Array(Type.String(), { minItems: 1 }),
  readOnlyContracts: Type.Optional(Type.Array(Type.String())),
  dependsOn: Type.Array(Type.String()),
  scenarioRefs: Type.Array(Type.String()),
  deliverables: LeafPhaseDeliverablesSchema,
}, { additionalProperties: false });
export type WaveTaskSlice = Static<typeof WaveTaskSliceSchema>;

export const LintEngineKindSchema = Type.Union([
  Type.Literal("eslint"),            // ESLint v9 flat-config plugin (never removed --rulesdir!)
  Type.Literal("biome"),
  Type.Literal("ast-grep"),          // Default custom AST engine for Go/Rust/Python/polyglot
  Type.Literal("golangci"),          // Built-in golangci-lint analyzer flags only
  Type.Literal("clippy"),            // Built-in cargo clippy lint flags only
  Type.Literal("structural-script"), // Default portable Node/Python AST/regex script
]);
export type LintEngineKind = Static<typeof LintEngineKindSchema>;

export const Wave0LintRuleSpecSchema = Type.Object({
  ruleId: Type.String({ pattern: "^[a-z0-9][a-z0-9-]*$" }),
  engine: LintEngineKindSchema,
  ruleFilePath: Type.String({ minLength: 1 }),
  remediationMessage: Type.String({ minLength: 16 }),
  replacementSymbolOrPath: Type.String({ minLength: 2 }),
  replacesProseClaim: Type.String({ minLength: 8 }),
  negativeFixture: Type.Object({ filename: Type.String(), content: Type.String({ minLength: 1 }) }, { additionalProperties: false }),
  positiveFixture: Type.Object({ filename: Type.String(), content: Type.String({ minLength: 1 }) }, { additionalProperties: false }),
  incrementalRatchet: Type.Optional(Type.Boolean()),
}, { additionalProperties: false });
export type Wave0LintRuleSpec = Static<typeof Wave0LintRuleSpecSchema>;

export const EnforcerKindSchema = Type.Union([
  Type.Literal("architecture"),
  Type.Literal("type"),
  Type.Literal("lint"),
  Type.Literal("test"),
  Type.Literal("prose"),
]);
export type EnforcerKind = Static<typeof EnforcerKindSchema>;

export const RuleEnforcementEntrySchema = Type.Object({
  ruleId: Type.String({ pattern: "^[a-z0-9][a-z0-9-]*$" }),
  mistakeClass: Type.String({ minLength: 4 }),
  hitCount: Type.Integer({ minimum: 1 }),
  mechanicallyEnforceable: Type.Boolean(),
  enforcerKind: EnforcerKindSchema,
  enforcerPath: Type.String({ minLength: 1 }),
  remediationHint: Type.String({ minLength: 12 }),
  verifiedOnPastMistake: Type.Boolean(),
  inlineExceptionPolicy: Type.Optional(Type.Object({
    reason: Type.String({ minLength: 8 }),
    expiresOn: Type.String({ pattern: "^\\d{4}-\\d{2}-\\d{2}$" }),
    approvedBy: Type.String({ minLength: 2 }),
  }, { additionalProperties: false })),
}, { additionalProperties: false });
export type RuleEnforcementEntry = Static<typeof RuleEnforcementEntrySchema>;

export interface RuleEnforcementTableFile {
  readonly version: 1;
  readonly entries: readonly RuleEnforcementEntry[];
}

export const ProviderSeamsSchema = Type.Object({
  clockInjected: Type.Boolean(),
  idGeneratorInjected: Type.Boolean(),
  randomSourceInjected: Type.Boolean(),
  providerInterfacePath: Type.String({ minLength: 1 }),
}, { additionalProperties: false });
export type ProviderSeams = Static<typeof ProviderSeamsSchema>;

export const DualAdapterPortSpecSchema = Type.Object({
  portName: Type.String({ minLength: 3 }),
  dependencyCategory: Type.Union([
    Type.Literal("local-substitutable"),
    Type.Literal("remote-owned"),
    Type.Literal("true-external"),
  ]),
  prodAdapterPath: Type.String({ minLength: 1 }),
  fakeAdapterPath: Type.String({ minLength: 1 }),
  sharedContractSuitePath: Type.String({ minLength: 1 }),
}, { additionalProperties: false });
export type DualAdapterPortSpec = Static<typeof DualAdapterPortSpecSchema>;

/**
 * Discriminated union (`V-P1-14`): pure `"library-sdk"` and stateless `"cli-tui"` targets
 * use `{ kind: "not-applicable", reason }` without unsatisfiable `tripleGate` or `prodProbeReturns404OrRefused` fields!
 */
export const ActiveTestControlPlaneSchema = Type.Object({
  kind: Type.Union([
    Type.Literal("http-loopback"),
    Type.Literal("unix-control-sock"),
    Type.Literal("launch-test-config"),
  ]),
  endpointOrSocketPath: Type.String({ minLength: 1 }),
  tripleGate: Type.Object({
    buildTimeFlag: Type.String({ minLength: 2 }),
    loopbackOptInEnvVar: Type.Literal("SUPERDEV_TEST_CONTROL_PLANE"),
    startupProdPanicGuard: Type.Literal(true),
  }, { additionalProperties: false }),
  arrangeAndInspectOnly: Type.Literal(true),
  prodProbeReturns404OrRefused: Type.Literal(true),
}, { additionalProperties: false });

export const NotApplicableTestControlPlaneSchema = Type.Object({
  kind: Type.Literal("not-applicable"),
  reason: Type.String({ minLength: 8 }),
}, { additionalProperties: false });

export const TestControlPlaneSpecSchema = Type.Union([
  ActiveTestControlPlaneSchema,
  NotApplicableTestControlPlaneSchema,
]);
export type TestControlPlaneSpec = Static<typeof TestControlPlaneSpecSchema>;

export const FiveSurfaceDftHooksSchema = Type.Object({
  webService: Type.Optional(Type.Object({
    livenessPath: Type.Literal("/healthz"),
    readinessPath: Type.Literal("/readyz"),
    createAppFactoryPath: Type.String(),
    ariaRoleFirstAndBusyAttr: Type.Literal(true),
  }, { additionalProperties: false })),
  mobileApp: Type.Optional(Type.Object({
    launchTestConfigPath: Type.String(),
    composeTestTagsAsResourceId: Type.Optional(Type.Literal(true)),
    swiftUiAccessibilityIdNoCombine: Type.Optional(Type.Literal(true)),
    reactNativeTestIdUnblockedWrapper: Type.Optional(Type.Literal(true)),
    flutterSemanticsIdentifierAndEnsureSemantics: Type.Optional(Type.Literal(true)),
  }, { additionalProperties: false })),
  desktopApp: Type.Optional(Type.Object({
    userDataDirFlag: Type.Literal("--user-data-dir"),
    allowMultiInstanceFlag: Type.Literal("--allow-multi-instance"),
    desktopSystemPortPath: Type.String(),
    controlSocketSubpath: Type.Literal("control.sock"),
  }, { additionalProperties: false })),
  cliTui: Type.Optional(Type.Object({
    stdoutDataStderrLogsSplit: Type.Literal(true),
    supportedFlags: Type.Array(Type.String()),
    tuiHeadlessSeam: Type.Optional(Type.String()),
  }, { additionalProperties: false })),
  librarySdk: Type.Optional(Type.Object({
    zeroImportSideEffects: Type.Literal(true),
    testingSubpathExport: Type.String(),
    cleanRoomPackSmokeCommand: Type.String(),
  }, { additionalProperties: false })),
}, { additionalProperties: false });
export type FiveSurfaceDftHooks = Static<typeof FiveSurfaceDftHooksSchema>;

export const TestabilityAndSeamsContractSchema = Type.Object({
  functionalCorePaths: Type.Array(Type.String()),
  providerSeams: ProviderSeamsSchema,
  dualAdapterPorts: Type.Array(DualAdapterPortSpecSchema),
  controlPlane: TestControlPlaneSpecSchema,
  surfaceHooks: FiveSurfaceDftHooksSchema,
  secondViewPersistenceRequired: Type.Boolean(),
  wave0DftLintRuleIds: Type.Array(Type.String()),
  verifySkillPath: Type.Optional(Type.String()),
}, { additionalProperties: false });
export type TestabilityAndSeamsContract = Static<typeof TestabilityAndSeamsContractSchema>;

// ─── Leaf VerificationProof & Sensor Witness Interfaces (P5 CHECKER_DEGRADED aware) ───

export type EpistemicVerdict =
  | "VERIFIED"
  | "NOT_VERIFIED"
  | "INCONCLUSIVE"
  | "CHECKER_DEGRADED"
  | "NOT_APPLICABLE";

export interface ProofEquivalenceWitness {
  readonly baseOid: string;
  readonly headOid: string;
  readonly fullPatchId: string;
  readonly codeAndBuildTreeFingerprint: string;
}

export type SensorGateId =
  | "buildGate"
  | "diffHygiene"
  | "antiCheatAst"
  | "reachabilityGate"
  | "deliverableGate"
  | "changeGate"
  | "mutationGate"
  | "preMergeBuild"
  | "cleanup"
  | "mergeVerify"
  | "localCi";

export interface SensorGateResult<T = unknown> {
  readonly gateId: SensorGateId;
  readonly headOid: string;
  readonly pass: boolean;
  readonly durationMs: number;
  readonly details: T;
  readonly errors: readonly string[];
}

export interface DiffHygieneViolation {
  readonly file: string;
  readonly line: number;
  readonly kind:
    | "unauthorized-suppression"
    | "expired-inline-exception"
    | "unimplemented-stub"
    | "debug-leftover"
    | "commented-out-code";
  readonly excerpt: string;
  readonly remediation: string;
}

export interface DiffHygieneWitness {
  readonly headOid: string;
  readonly pass: boolean;
  readonly violations: readonly DiffHygieneViolation[];
}
export type DiffHygieneReport = DiffHygieneWitness;

export const AntiCheatRuleIdSchema = Type.Union([
  Type.Literal("no-internal-module-mock"),
  Type.Literal("no-e2e-runtime-self-patch"),
  Type.Literal("no-test-env-bifurcation-in-prod"),
  Type.Literal("no-hardcoded-mock-or-noop-wiring"),
  Type.Literal("no-swallowed-error-catch"),
]);
export type AntiCheatRuleId = Static<typeof AntiCheatRuleIdSchema>;

export const AntiCheatViolationSchema = Type.Object({
  ruleId: AntiCheatRuleIdSchema,
  file: Type.String({ minLength: 1 }),
  line: Type.Integer({ minimum: 1 }),
  language: Type.Union([
    Type.Literal("ts-js"),
    Type.Literal("python"),
    Type.Literal("go"),
    Type.Literal("rust"),
  ]),
  excerpt: Type.String({ minLength: 1 }),
  replacementTarget: Type.String({ minLength: 2 }),
  remediationMessage: Type.String({ minLength: 16 }),
}, { additionalProperties: false });
export type AntiCheatViolation = Static<typeof AntiCheatViolationSchema>;

export interface AntiCheatWitness {
  readonly headOid: string;
  readonly pass: boolean;
  readonly violations: readonly AntiCheatViolation[];
}
export type AntiCheatAstReport = AntiCheatWitness;

export type ReachabilityEngineKind =
  | "knip-production"
  | "dependency-cruiser"
  | "go-deadcode"
  | "cargo-dead-code"
  | "python-import-bfs"
  | "ast-import-bfs";

export interface EntrypointReachabilityResult {
  readonly headOid: string;
  readonly pass: boolean;
  readonly engine: ReachabilityEngineKind;
  readonly productionEntrypoints: readonly string[];
  readonly orphanedProdFiles: readonly string[];
  readonly testOnlyReachableSymbols: ReadonlyArray<{
    readonly file: string;
    readonly symbol: string;
    readonly importedOnlyByTests: readonly string[];
    readonly remediationMessage: string;
  }>;
}

export type MutationGateWitness =
  | {
      readonly status: "VERIFIED" | "NOT_APPLICABLE";
      readonly headOid: string;
      readonly runner: "stryker" | "cargo-mutants" | "mutmut-v2" | "mutmut-v3" | "ast-fallback";
      readonly assertionMonotonicityPass: true;
      readonly totalMutantsInDiff: number;
      readonly killedMutants: number;
      readonly equivalentFiltered: number;
      readonly survivedNonEquivalent: 0;
    }
  | {
      /** P5 non-punishment: V1.1 assertionMonotonicityPass is STILL mandatory true, while broken/timed-out V1.2 external mutation runner degrades honestly! */
      readonly status: "CHECKER_DEGRADED";
      readonly headOid: string;
      readonly assertionMonotonicityPass: true;
      readonly reason: string;
    };
export type DiffMutationWitness = MutationGateWitness;

export interface SanitizedHoldoutFailure {
  readonly violatedId: string;
  readonly probeCategory: "compositional" | "negative-rejection" | "dodgy-diff-jit" | "ears-pbt";
  readonly behavioralSummary: string;
  readonly shrunkMinimalInput?: string;
}

export type BlindHoldoutWitness =
  | {
      readonly status: "VERIFIED" | "NOT_APPLICABLE";
      readonly headOid: string;
      readonly verifierIsolatedFromImpl: true;
      readonly cleanroomDir: string;
      readonly compositionalProbesPassed: number;
      readonly negativeRejectionProbesPassed: number;
      readonly pbtPropertiesPassed: number;
      readonly pbtSeed: string;
    }
  | {
      readonly status: "CHECKER_DEGRADED";
      readonly headOid: string;
      readonly reason: string;
    };
export type BlindHoldoutPbtWitness = BlindHoldoutWitness;

export type StatechartWitness =
  | {
      readonly status: "VERIFIED" | "NOT_APPLICABLE";
      readonly headOid: string;
      readonly mode: "stateful-pbt" | "tla-tlc" | "lean4" | "stateful-pbt+tla-tlc";
      readonly distinctStatesExplored?: number;
      readonly invariantsChecked: readonly string[];
      readonly syncCommitVerified: boolean;
      readonly mutationSensitivityProved: true;
      readonly realCodeTraceReplayVerified: true;
      readonly artifactPaths: readonly string[];
    }
  | {
      readonly status: "CHECKER_DEGRADED";
      readonly headOid: string;
      readonly reason: string;
    };
export type StatechartModelWitness = StatechartWitness;

export interface BlastRadiusWitness {
  readonly status: "VERIFIED" | "NOT_APPLICABLE";
  readonly headOid: string;
  readonly safetyFacts: ReadonlyArray<{
    readonly claim: string;
    readonly epistemicLevel: 4 | 5;
    readonly proofCommand: string;
    readonly observedExitCode: 0;
  }>;
}

export interface VisualParitySpec {
  readonly viewport: { readonly width: number; readonly height: number };
  readonly deviceScaleFactor: 1;
  readonly colorScheme: "light" | "dark";
  readonly locale: "en-US";
  readonly timezoneId: "UTC";
  readonly reducedMotion: "reduce";
  readonly injectDeterministicCssReset: true;
  readonly awaitFontsReady: true;
  readonly frozenClockIso?: string;
  readonly maskSelectors: readonly string[];
  readonly perChannelDeltaTolerance: 2;
  readonly maxDiffPixelRatio: 0.0005;
  readonly minFailingClusterSidePx: 4;
  readonly strictZeroPixelDiff?: boolean;
}

export interface ParityWitness {
  readonly status: "VERIFIED";
  readonly baselineHeadOid: string;
  readonly candidateHeadOid: string;
  readonly rendererEngineFingerprint: string;
  readonly spec: VisualParitySpec;
  readonly dimensionsMatched: true;
  readonly observedPerChannelMaxDelta: number;
  readonly observedDiffPixelRatio: number;
  readonly maxContiguousDiffClusterPx: 0;
  readonly antiStubChecks: {
    readonly ariaTreeNonEmpty: true;
    readonly layoutBoundingBoxesNonZero: true;
    readonly interactiveChecksPassed: number;
  };
}

export interface ParityBenchmarkWitness {
  readonly visualParity:
    | ParityWitness
    | { readonly status: "NOT_APPLICABLE" }
    | { readonly status: "CHECKER_DEGRADED"; readonly reason: string };
  readonly benchmarkChecklist:
    | {
        readonly status: "VERIFIED";
        readonly alternatingRunsPerSide: number;
        readonly baselineMedianMs: number;
        readonly candidateMedianMs: number;
        readonly profilerLimiter: string;
        readonly errorCount: 0;
        readonly workCompletedVerified: true;
      }
    | { readonly status: "NOT_APPLICABLE" }
    | { readonly status: "CHECKER_DEGRADED"; readonly reason: string };
}
export type ParityAndBenchmarkWitness = ParityBenchmarkWitness;
```

### 1.4 Empty-Array Completeness, `HARNESS_FILE_ROLES` / `stateFileFor` & Self-Contained Child Guards

- **Schema-Derived `CANONICAL_EMPTY_ARRAY_OK_KEYS` & Last-Fence Scan (`src/control.ts:83-88,272-295`, `src/replan/lead.ts:117` — Fixes `D-03`, `D-26`, `AC-03`, `SCENARIO-003`):**
  - `v0.3.56` expanded `DEFAULT_EMPTY_ARRAY_OK` (`src/control.ts:272-275`) to 9 keys; Spec 34 adds `CANONICAL_EMPTY_ARRAY_OK_KEYS` covering the remaining 6 omitted keys (`openQuestions`, `openIssues`, `priorFindingResolutions`, `reviewResponses`, `testDefects`, `contradictions`) PLUS TypeBox `TObject` `Array` property reflection (`prop["~kind"] === "Array"` from `"typebox"`, per `src/render/schemas.ts:11`).
  - `extractControl` (`src/control.ts:83-88`) iterates `[...text.matchAll(FENCED_JSON_RE)]` **in reverse** (last fenced block first) so illustrative prose fences never shadow the trailing `<control>` block, and `src/replan/lead.ts:117` preserves valid `capture.called === true` decisions when cleanup times out.
- **Single-Source `HARNESS_FILE_ROLES`, `063 S2` External State Root & `.super-dev/runs/` Excludes (`src/harness-paths.ts:82-159`, `src/state/state-root.ts:163-198`, `src/setup/env-files.ts:18-36,94-122`, `src/runtime-state-git.ts:73-200`, `src/tracking.ts:233-260` — Fixes `D-09`, `D-20`, `V-P1-07`, `AC-05`, `SCENARIO-005`):**
  - `D-07` and `D-08` were fixed in `v0.3.74`/`v0.4.3`: **NO** local basename set (`CANONICAL_BOOKKEEPING_PATTERNS`) may ever be added to `src/helpers.ts` (enforced by `tests/harness-path-registry.test.ts:158-245`). Instead, all new Spec 34 runtime/evidence basenames (`.pause-checkpoint.json`, `checkpoint-ledger.jsonl`, `epic-dag.json`, `verification-proof.json`, `local-ci-proof.json`) are registered in `HARNESS_FILE_ROLES` (`src/harness-paths.ts:82-159` with `stateExternal: true, neverGitTracked: true, specDirBookkeeping: true`) and resolved exclusively through `stateFileFor(specDir, basename)` (`src/state/state-root.ts:163-182`, pinned by `tests/state-root-s2.test.ts:64-150`), while `spec-spine.json` `[NEW]` is registered as an in-spec authored contract artifact (`redBoundarySpecScoped: true`).
  - `excludeCopiedEnvFiles` (`src/setup/env-files.ts:94-122`) and `ensureRuntimeStateUntracked` (`src/runtime-state-git.ts:73-200`) add `.super-dev/runs/` (`compose.ephemeral.yml` `[NEW]`, `holdout-cleanroom/` `[NEW]`) to `$(git rev-parse --git-common-dir)/info/exclude` without blanket-ignoring committed `.super-dev/invariants.json` `[NEW]`, `.super-dev/local-ci.json` `[NEW]`, `.super-dev/verify-profile.json` `[NEW]`, or `.super-dev/rule-table.json` `[NEW]`.
  - `parseDotEnvToMap(worktreePath): ReadonlyMap<string, string>` replaces `loadDotEnv` (`src/setup/env-files.ts:18-36`), eliminating host `process.env` mutation; `tests/verification-fix-commit.test.ts:89-109` seeds explicit repo-local `git config user.email` / `user.name` inside `repoWithWorktree` before clearing `GIT_CONFIG_GLOBAL=/dev/null`; and `rollbackWorktreeTo` (`src/tracking.ts:233-260`) passes `-e .env -e '.env.*'` on `git clean -fd`.
- **`source-read-only` Restoration, Relative-Import-Free `child-guards/` & `upstream-watch.md` Reconciliation (`src/workflow/source-boundary.ts:146`, `src/child-guards/safety-guard.ts:18-155`, `docs/upstream-watch.md:21` — Fixes `D-11` residual, `D-22`, `V-P1-07`, `V-P3-04`, `AC-06`):**
  - `src/workflow/source-boundary.ts:146` snapshots raw bytes + SHA-256 of pre-dirty tracked files (`before.fingerprints`), `headOid`, and `.env*` digests before read-only turns, restoring mutated pre-dirty files byte-for-byte on violation.
  - `src/child-guards/safety-guard.ts:52-155` adds `realpathSync` symlink containment, blocks `rm -fr`, `git -C ... reset --hard`, and `+main` force-refspecs, and supports `allowedExtraRoots` for `mergeWriter` while remaining **100% free of repo-relative imports** (`tests/safety-guard.test.ts:19-20` `jiti` rule — sharing lock state via `globalThis[Symbol.for("pi-super-dev.phaseIntegrityLock")]` / JSON file path in `SUPER_DEV_PHASE_LOCK_PATH` read via `node:fs`).
  - `TASK-1.2` reconciles `docs/upstream-watch.md:21` from `pi-subagents@0.70.1` to installed `0.88.1` across contracts `C1`–`C6`.

---

## 2. Pillar 2 (`P2`) — 4-Tier Playbook Router (`Tier 0..3`), 6-Stage `SpecSpine`, `SpecArtifactBridge` & Early `FeatureDAG`

**Covers:** `REQ-34-007`..`REQ-34-010`, `REQ-34-031`, `REQ-34-038`..`REQ-34-039` · `AC-07`..`AC-10`, `AC-31`, `AC-38`..`AC-39` · `SCENARIO-007`..`SCENARIO-010`, `SCENARIO-033`..`SCENARIO-034` · Defects & Gaps `D-17`, `D-30`, `D-32`, `GAP-1`, `ARCH-GAP-1`, `ARCH-GAP-8`, `ARCH-GAP-9`.

### 2.1 `ClassificationData`, `BugfixPinSchema`, `QuickSpecSchema` & `TierEscalationSignal` (`src/router/playbook-router.ts` `[NEW]`)

Resolving `V-P1-04` and `V-P1-05`, `RepoContextPack` (`src/grounding/context-pack.ts` `[NEW]`) + `loadOrUpdateRepoMapCache` (`src/continuity/repo-map-cache.ts` `[NEW]`) execute **before** `PlaybookRouter`, `ComplexityTierSchema` includes Tier 0 `"investigation"` (`isReadOnlyInvestigation: true`) running **before** `setup` allocates a worktree or spec directory, and both Tier 1 `BugfixPinSchema` and Tier 2 `QuickSpecSchema` carry complete `"typebox"` schemas:

```ts
// src/router/playbook-router.ts [NEW]
import { Type, type Static } from "typebox";
import {
  ComplexityTierSchema,
  PlaybookRouteSchema,
  RiskTriggerIdSchema,
  TestabilityAndSeamsContractSchema,
  Wave0LintRuleSpecSchema,
  WaveTaskSliceSchema,
  type ComplexityTier,
  type PlaybookRoute,
} from "../contracts/spec34-leaf-schemas.ts";
import type { RepoContextPack } from "../grounding/context-pack.ts";

export { ComplexityTierSchema, PlaybookRouteSchema, type ComplexityTier, type PlaybookRoute };

export const ClassificationDataSchema = Type.Object({
  taskType: Type.Union([
    Type.Literal("bug"),
    Type.Literal("feature"),
    Type.Literal("refactor"),
    Type.Literal("investigation"),
  ]),
  uiScope: Type.Union([Type.Literal("none"), Type.Literal("ui-only"), Type.Literal("ui+arch")]),
  complexityTier: ComplexityTierSchema,
  playbookRoute: PlaybookRouteSchema,
  isReadOnlyInvestigation: Type.Boolean(), // True iff complexityTier === "investigation" (Tier 0)
  estimatedFilesTouched: Type.Integer({ minimum: 0 }),
  crossesSchemaOrApiBoundary: Type.Boolean(),
  needsExternalResearch: Type.Boolean(),
  activeRiskTriggers: Type.Array(RiskTriggerIdSchema),
  rationale: Type.String({ minLength: 10 }),
}, { additionalProperties: false });
export type ClassificationData = Static<typeof ClassificationDataSchema>;

/** Tier 1 (`fast-fix`) S2 contract: Current / Expected / Unchanged behavioral pin (`REQ-34-008`, `V-P1-05`). */
export const BugfixPinSchema = Type.Object({
  specId: Type.String({ minLength: 1 }),
  currentBrokenBehavior: Type.String({ minLength: 12 }),
  expectedBehavior: Type.String({ minLength: 12 }),
  unchangedInvariants: Type.Array(Type.String({ minLength: 8 }), { minItems: 1 }),
  rootCauseFile: Type.String({ minLength: 1 }),
  reproTestTarget: Type.String({ minLength: 1 }),
  ownsFiles: Type.Array(Type.String({ minLength: 1 }), { minItems: 1, maxItems: 3 }),
  scenarioId: Type.String({ pattern: "^SCENARIO-\\d{3}$" }),
  acId: Type.String({ pattern: "^AC-\\d{2,}$" }),
}, { additionalProperties: false });
export type BugfixPin = Static<typeof BugfixPinSchema>;
export type BugfixContractData = BugfixPin;

/** Tier 2 (`lite-feature`) fused S2+S3 contract (`QuickSpec`, `REQ-34-008`, `REQ-34-038`, `V-P1-05`). */
export const QuickSpecSchema = Type.Object({
  specId: Type.String({ minLength: 1 }),
  summary: Type.String({ minLength: 16 }),
  requirements: Type.Array(Type.Object({
    id: Type.String({ pattern: "^REQ-\\d+-\\d{3}$" }),
    acId: Type.String({ pattern: "^AC-\\d{2,}$" }),
    earsClause: Type.String({ minLength: 16 }),
  }, { additionalProperties: false }), { minItems: 1 }),
  scenarios: Type.Array(Type.Object({
    id: Type.String({ pattern: "^SCENARIO-\\d{3}$" }),
    acRefs: Type.Array(Type.String({ pattern: "^AC-\\d{2,}$" }), { minItems: 1 }),
    given: Type.String(),
    when: Type.String(),
    then: Type.String(),
    secondViewPersistenceReadBack: Type.Optional(Type.String()),
  }, { additionalProperties: false }), { minItems: 1 }),
  testabilityContract: TestabilityAndSeamsContractSchema,
  wave0LintRules: Type.Array(Wave0LintRuleSpecSchema),
  waves: Type.Array(WaveTaskSliceSchema, { minItems: 1 }),
}, { additionalProperties: false });
export type QuickSpec = Static<typeof QuickSpecSchema>;
export type LiteSpecData = QuickSpec;

export const TierEscalationSignalSchema = Type.Object({
  targetTier: ComplexityTierSchema,
  uiScope: Type.Optional(Type.Union([Type.Literal("none"), Type.Literal("ui-only"), Type.Literal("ui+arch")])),
  reason: Type.String({ minLength: 8 }),
}, { additionalProperties: false });
export type TierEscalationSignal = Static<typeof TierEscalationSignalSchema>;

export declare function routePlaybookFromContextPack(
  task: string,
  contextPack: RepoContextPack,
): ClassificationData;
```

### 2.2 Grounding-First Tier Execution Graphs, Mid-Run Promotion & Committed-Spec Fast-Forward

| Tier (`ComplexityTier`) | Entry Criteria (Derived *After* `S1` `RepoContextPack`) | Executed Macro-Stage Sequence (`src/stages/index.ts`) | Pre-Verify Agent Budget |
|---|---|---|---|
| **Tier 0 (`investigation`)** | `isReadOnlyInvestigation === true` (`taskType === "investigation"`, `estimatedFilesTouched === 0`) | `S1` (`repo-map.sqlite` + read-only `RepoContextPack` + cited `file:line` answer — **runs BEFORE `setup` allocates any worktree, branch, or `docs/specifications/` directory!**) | **`1` LLM call**, `0` worktrees/commits (`SCENARIO-033`) |
| **Tier 1 (`fast-fix`)** | `estimatedFilesTouched <= 3`, `!crossesSchemaOrApiBoundary`, `taskType` in `{"bug", "refactor"}` | `S1` (`RepoContextPack` + `setup` worktree + [`debug` if `bug`]) -> `S2` (`BugfixPin`) -> `S4` (`1` TDD slice via `spine-bridge.ts`) -> `S5` (`Verify-DAG v2` + `local-ci`) -> `0`-tok `S6` | **`<= 5` LLM calls** (`AC-31`, `SCENARIO-007`) |
| **Tier 2 (`lite-feature`)** | Single-domain feature or 4–8 files within repo patterns (`!needsExternalResearch`) | `S1` (`RepoContextPack` + `setup` worktree) -> `S2+S3` fused (`QuickSpec` + `0`-tok `analyzeSpecSpine` + `1` `SpecGateReview`) -> `S4` -> `S5` -> `0`-tok `S6` | `~5–8` LLM calls (`SCENARIO-008`, `SCENARIO-033`) |
| **Tier 3 (`full-sdlc`)** | Cross-cutting architecture, new auth/DB/API schema, or `estimatedFilesTouched > 8` | `S1` (`RepoContextPack` + `setup` worktree + [`E0` `FeatureDAG` if multi-capability]) -> `S2` -> `S3` ([`research` ‖ `spike`] + `SpecSpine` + `analyzeSpecSpine` + `1` `SpecGateReview`) -> `S4` (`Wave 0..K`) -> `S5` -> `0`-tok `S6` | Full SDD rigor (`SCENARIO-008`, `SCENARIO-033`) |

- **Reuse-Before-Slug Ordering (`src/stages/setup.ts:25`, `src/agents/agent-runtime/runtime.ts:268-310` — Fixes `D-32` residual, `AC-07`):** `setupStage` evaluates `referencedSpecIdentifier(ctx.task, cwd)` and `findReusableSpec(cwd, ctx.task)` **before** `summarizeSlug` (or deterministic `slugifyTask`), threading `RunContext.llmBudget`, model overrides, and `events.jsonl` telemetry whenever `summarizeSlug` runs.
- **Dynamic `escalateTier` Promotion (`src/router/playbook-router.ts` `[NEW]`, `src/stages/index.ts` — Fixes `D-17`, `AC-09`, `SCENARIO-009`):** Monotonic promotion (`investigation -> fast-fix -> lite-feature -> full-sdlc`, capped at `<= 2` promotions per run per `P8`) mutates `state.classify`, preserves `RepoContextPack` and `.knowledge.json` grounding, and schedules newly unlocked `S2`/`S3` stages before `S4`.
- **Committed-Spec Fast-Forward (`src/setup/spec-identity.ts:312-322`, `src/stages/index.ts:160-195` — Fixes `D-30`, `AC-10`, `SCENARIO-010`):** When `referencedSpecIdentifier` binds to a git-tracked `docs/specifications/NN-<slug>/` directory passing legacy 9-file gates (`gateRequirements`, `gateBdd`, `gateSpecTrace` in `src/helpers.ts:113-207`) OR v2 `spec-spine.json` `[NEW]` (`analyzeSpecSpine`), `setup` sets `state.setup.fastForwardToImplementation = true`, hydrates `PipelineState` via `hydratePipelineStateFromSpine` (`src/specs/spine-bridge.ts` `[NEW]`) without calling `renderAndWrite`, and jumps directly to `S4` (`implementation`).

### 2.3 `RepoContextPack`, `SpecSpine`, `SpecArtifactBridge` & 4-Layer KV-Cache Layout (`REQ-34-038`, `AC-38`, `SCENARIO-033`)

```ts
// src/grounding/context-pack.ts [NEW]
import { Type, type Static } from "typebox";
import {
  AppSurfaceKindSchema,
  ComplexityTierSchema,
  PlaybookRouteSchema,
  RiskTriggerIdSchema,
  type RiskTriggerId,
} from "../contracts/spec34-leaf-schemas.ts";
import { loadOrUpdateRepoMapCache } from "../continuity/repo-map-cache.ts";

export { RiskTriggerIdSchema, type RiskTriggerId };
export { loadOrUpdateRepoMapCache };

export const SurfaceHookAuditSchema = Type.Object({
  surface: AppSurfaceKindSchema,
  multiInstanceIsolation: Type.Union([Type.Literal("present"), Type.Literal("missing")]),
  readinessDoctorProbe: Type.Union([Type.Literal("present"), Type.Literal("missing")]),
  semanticSelectorsEnabled: Type.Union([Type.Literal("present"), Type.Literal("missing"), Type.Literal("not-applicable")]),
  osModalOrExternalSeams: Type.Union([Type.Literal("present"), Type.Literal("missing"), Type.Literal("not-applicable")]),
  evidencePaths: Type.Array(Type.String()),
  requiredWave0Scaffolds: Type.Array(Type.String()),
}, { additionalProperties: false });

export const TestabilityAuditSchema = Type.Object({
  harnessabilityGrade: Type.Union([Type.Literal("high"), Type.Literal("medium"), Type.Literal("low")]),
  clockAndIdInjected: Type.Boolean(),
  existingFakeAdapters: Type.Array(Type.String()),
  existingVerifySkillPath: Type.Optional(Type.String()),
  surfaceAudits: Type.Array(SurfaceHookAuditSchema),
}, { additionalProperties: false });
export type TestabilityAudit = Static<typeof TestabilityAuditSchema>;

export const RepoContextPackSchema = Type.Object({
  schemaVersion: Type.Literal(1),
  baseHeadOid: Type.String({ minLength: 7 }), // Canonical deterministic keys; ZERO volatile ISO timestamps!
  routing: Type.Object({
    complexityTier: ComplexityTierSchema,
    playbookRoute: PlaybookRouteSchema,
    isReadOnlyInvestigation: Type.Boolean(),
    activeRiskTriggers: Type.Array(RiskTriggerIdSchema),
  }, { additionalProperties: false }),
  stackLockfiles: Type.Array(Type.Object({
    path: Type.String(),
    ecosystem: Type.String(),
    keyVersions: Type.Record(Type.String(), Type.String()),
  }, { additionalProperties: false })),
  verifiedBaselines: Type.Array(Type.String()),
  reuseInventory: Type.Object({
    reuseAsIs: Type.Array(Type.String()),
    modifyExisting: Type.Array(Type.String()),
    createNew: Type.Array(Type.String()),
    retireDead: Type.Array(Type.String()),
  }, { additionalProperties: false }),
  testabilityAudit: TestabilityAuditSchema,
  relevantFileSlices: Type.Array(Type.Object({
    path: Type.String(),
    exportedSignatures: Type.Array(Type.String()),
  }, { additionalProperties: false })),
  touchedTombstoneIds: Type.Array(Type.String()),
  bugRootCause: Type.Optional(Type.Object({
    reproCommand: Type.String(),
    observedFailureExcerpt: Type.String(),
    rootCauseFile: Type.String(),
    rootCauseSummary: Type.String(),
  }, { additionalProperties: false })),
}, { additionalProperties: false });
export type RepoContextPack = Static<typeof RepoContextPackSchema>;
```

```ts
// src/specs/spec-spine.ts [NEW]
import { Type, type Static } from "typebox";
import { Value } from "typebox/value";
import type { RepoContextPack } from "../grounding/context-pack.ts";
import {
  DeltaSpecOperationSchema,
  FeatureDagSchema,
  RulingEntrySchema,
  TestabilityAndSeamsContractSchema,
  Wave0LintRuleSpecSchema,
  WaveTaskSliceSchema,
} from "../contracts/spec34-leaf-schemas.ts";

export { Value };

export const MAX_SPINE_PATCH_ATTEMPTS = 2 as const;

export const MacroStageIdSchema = Type.Union([
  Type.Literal("S1"),
  Type.Literal("S2"),
  Type.Literal("S3"),
  Type.Literal("S4"),
  Type.Literal("S5"),
  Type.Literal("S6"),
]);
export type MacroStageId = Static<typeof MacroStageIdSchema>;

export const SpecRequirementItemSchema = Type.Object({
  id: Type.String({ pattern: "^REQ-\\d+-\\d{3}$" }),
  acId: Type.String({ pattern: "^AC-\\d{2,}$" }),
  earsClause: Type.String({ minLength: 16 }),
  observableSurface: Type.Union([
    Type.Literal("domain-pure"),
    Type.Literal("api-http"),
    Type.Literal("web-dom"),
    Type.Literal("mobile-ax"),
    Type.Literal("desktop-ax"),
    Type.Literal("cli-pty"),
    Type.Literal("sdk-pack"),
    Type.Literal("outbox-event"),
  ]),
}, { additionalProperties: false });
export type SpecRequirementItem = Static<typeof SpecRequirementItemSchema>;

export const SpecScenarioItemSchema = Type.Object({
  id: Type.String({ pattern: "^SCENARIO-\\d{3}$" }),
  acRefs: Type.Array(Type.String({ pattern: "^AC-\\d{2,}$" }), { minItems: 1 }),
  preconditionLever: Type.Union([
    Type.Literal("seed-api"),
    Type.Literal("fake-port"),
    Type.Literal("launch-config"),
    Type.Literal("cli-flag"),
    Type.Literal("ui-flow"),
  ]),
  given: Type.String(),
  when: Type.String(),
  then: Type.String(),
  secondViewPersistenceReadBack: Type.Optional(Type.String()),
}, { additionalProperties: false });
export type SpecScenarioItem = Static<typeof SpecScenarioItemSchema>;

export const SpecDesignModuleItemSchema = Type.Object({
  name: Type.String(),
  targetPath: Type.String(),
  action: Type.Union([Type.Literal("create"), Type.Literal("modify"), Type.Literal("delete")]),
  contractSignatures: Type.String(),
}, { additionalProperties: false });
export type SpecDesignModuleItem = Static<typeof SpecDesignModuleItemSchema>;

export const SpecSpineSchema = Type.Object({
  schemaVersion: Type.Literal(1),
  specId: Type.String(),
  activeMacroStages: Type.Array(MacroStageIdSchema, { minItems: 1, maxItems: 6 }),
  requirements: Type.Array(SpecRequirementItemSchema),
  scenarios: Type.Array(SpecScenarioItemSchema),
  rulingsLedger: Type.Array(RulingEntrySchema),
  deltaSpecs: Type.Array(DeltaSpecOperationSchema),
  designModules: Type.Array(SpecDesignModuleItemSchema),
  testabilityContract: TestabilityAndSeamsContractSchema,
  wave0LintRules: Type.Array(Wave0LintRuleSpecSchema),
  waves: Type.Array(WaveTaskSliceSchema, { minItems: 1 }),
  featureDag: Type.Optional(FeatureDagSchema),
}, { additionalProperties: false });
export type SpecSpine = Static<typeof SpecSpineSchema>;

export const SpinePatchOperationSchema = Type.Union([
  Type.Object({ section: Type.Literal("requirements"), op: Type.Literal("upsert"), items: Type.Array(SpecRequirementItemSchema, { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("requirements"), op: Type.Literal("remove"), removeIds: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("scenarios"), op: Type.Literal("upsert"), items: Type.Array(SpecScenarioItemSchema, { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("scenarios"), op: Type.Literal("remove"), removeIds: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("rulingsLedger"), op: Type.Literal("upsert"), items: Type.Array(RulingEntrySchema, { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("rulingsLedger"), op: Type.Literal("remove"), removeIds: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("deltaSpecs"), op: Type.Literal("upsert"), items: Type.Array(DeltaSpecOperationSchema, { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("deltaSpecs"), op: Type.Literal("remove"), removeIds: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("designModules"), op: Type.Literal("upsert"), items: Type.Array(SpecDesignModuleItemSchema, { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("designModules"), op: Type.Literal("remove"), removeIds: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("testabilityContract"), op: Type.Literal("replace"), value: TestabilityAndSeamsContractSchema }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("testabilityContract"), op: Type.Literal("merge-seams"), value: Type.Partial(TestabilityAndSeamsContractSchema, { minProperties: 1, additionalProperties: false }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("wave0LintRules"), op: Type.Literal("upsert"), items: Type.Array(Wave0LintRuleSpecSchema, { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("wave0LintRules"), op: Type.Literal("remove"), removeIds: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("waves"), op: Type.Literal("upsert"), items: Type.Array(WaveTaskSliceSchema, { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("waves"), op: Type.Literal("remove"), removeIds: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }) }, { additionalProperties: false }),
  Type.Object({ section: Type.Literal("featureDag"), op: Type.Literal("replace"), value: FeatureDagSchema }, { additionalProperties: false }),
]);
export type SpinePatchOperation = Static<typeof SpinePatchOperationSchema>;
export type SpinePatchTargetSection = SpinePatchOperation["section"];
export type SpecSpineMutableSections = Omit<SpecSpine, "schemaVersion" | "specId" | "activeMacroStages">;

export type AssertFullSpinePatchCoverage =
  Exclude<keyof SpecSpineMutableSections, SpinePatchTargetSection> extends never ? true : never;
const _assertFullSpinePatchCoverage: AssertFullSpinePatchCoverage = true;
void _assertFullSpinePatchCoverage;

export const SpinePatchSchema = Type.Object({
  operations: Type.Array(SpinePatchOperationSchema, { minItems: 1 }),
  findingResolutions: Type.Optional(Type.Array(Type.Object({
    findingId: Type.String({ minLength: 1 }),
    resolution: Type.String({ minLength: 8 }),
  }, { additionalProperties: false }))),
}, { additionalProperties: false });
export type SpinePatch = Static<typeof SpinePatchSchema>;

export class ConflictingSpinePatchError extends Error {
  readonly section: SpinePatchTargetSection;
  readonly targetId: string;
  constructor(section: SpinePatchTargetSection, targetId: string, message?: string) {
    super(message ?? `Conflicting SpinePatch operations for (${section}, ${targetId})`);
    this.name = "ConflictingSpinePatchError";
    this.section = section;
    this.targetId = targetId;
  }
}

export class UnknownTargetIdError extends Error {
  readonly section: SpinePatchTargetSection;
  readonly targetId: string;
  constructor(section: SpinePatchTargetSection, targetId: string, message?: string) {
    super(message ?? `Unknown SpinePatch removeIds target (${section}, ${targetId})`);
    this.name = "UnknownTargetIdError";
    this.section = section;
    this.targetId = targetId;
  }
}

export declare function analyzeSpecSpine(
  spine: SpecSpine,
  contextPack: RepoContextPack,
  worktreePath: string,
): readonly string[];

export declare function applySpinePatch(
  spine: SpecSpine,
  patch: SpinePatch,
  contextPack: RepoContextPack,
  worktreePath: string,
): { readonly ok: true; readonly spine: SpecSpine } | { readonly ok: false; readonly errors: readonly string[] };
```

#### 2.3.1 `SpecArtifactBridge` (`src/specs/spine-bridge.ts` `[NEW]` — Fixes `V-P1-05`)

To prevent `S1..S6` `spec-spine.json` `[NEW]`, Tier 1 `BugfixPin`, and Tier 2 `QuickSpec` runs from breaking `v0.4.93`'s legacy 9-file stage consumers (`src/stages/implementation/run-prepare.ts:39-46,84-101`, `src/helpers.ts:113-207`, `src/review/contract-validators.ts:528`, `src/convergence-ledger.ts:356-357`, `src/stages/verify/steps.ts:164`, `src/stages/writers.ts:53-86`), `src/specs/spine-bridge.ts` `[NEW]` bridges both topologies deterministically:

```ts
// src/specs/spine-bridge.ts [NEW]
import type { PipelineState } from "../types.ts";
import type { SpecSpine } from "./spec-spine.ts";
import type { LeafPhaseDeliverables } from "../contracts/spec34-leaf-schemas.ts";

export interface RenderedSpineViews {
  readonly contractViewPath: string; // <specDir>/01-contract.md [NEW]
  readonly designViewPath: string;   // <specDir>/02-design.md [NEW]
  readonly tasksViewPath: string;    // <specDir>/03-tasks.md [NEW]
}

export interface HydratedSpinePhase {
  readonly name: string;
  readonly description: string;
  readonly scenarioRefs: readonly string[];
  readonly deliverables: LeafPhaseDeliverables;
}

/**
 * Deterministically renders `<specDir>/01-contract.md` [NEW], `<specDir>/02-design.md` [NEW],
 * and `<specDir>/03-tasks.md` [NEW] from `spec-spine.json` [NEW] (0 LLM tokens).
 */
export declare function renderSpineViews(specDir: string, spine: SpecSpine): RenderedSpineViews;

/**
 * Maps `SpecSpine` / Tier-1 `BugfixPin` / Tier-2 `QuickSpec` into `PipelineState` (`state.requirements`,
 * `state.bdd`, `state.design`, `state.spec.phases`, `state.spec.tasks`, plus Gate-W `PinOwnershipEntry`
 * projections) so `normalizePhases(state.spec?.phases)` (`src/stages/implementation/run-prepare.ts:39-46`),
 * `gateRequirements`/`gateBdd`/`gateSpecTrace` (`src/helpers.ts:113-207`), `contract-validators.ts:528`,
 * `convergence-ledger.ts:356-357`, `verify/steps.ts:164`, and `writers.ts:53-86` work seamlessly across
 * BOTH v2 `spec-spine.json` [NEW] runs and legacy 9-file specs (such as Spec 34 itself, `RUL-34-05`).
 */
export declare function hydratePipelineStateFromSpine(
  specDir: string,
  spineOrPin: SpecSpine | { readonly kind: "bugfix-pin"; readonly pin: Record<string, unknown> } | { readonly kind: "quick-spec"; readonly quickSpec: Record<string, unknown> },
  state: PipelineState,
): readonly HydratedSpinePhase[];
```

#### 2.3.2 4-Layer `PrefixCachePromptLayout`, MCP `2026-07-28` Tool Registry & `v0.3.92` `pi-subagents` Reviewer Safety (`src/prompts/cache-layout.ts` `[NEW]` — Fixes `V-P1-12`, `V-P2-02`)

```ts
// src/prompts/cache-layout.ts [NEW]
export const BASE_CORE_TOOL_NAMES = [
  "bash",
  "edit",
  "find",
  "grep",
  "ls",
  "read",
  "structured_output",
  "write",
] as const;

export const CANONICAL_SORTED_TOOL_NAMES = BASE_CORE_TOOL_NAMES;

export interface McpMrtrInputRequiredPayload {
  readonly resultType: "input_required";
  readonly toolName: string;
  readonly prompt: string;
  readonly schema?: Readonly<Record<string, unknown>>;
}

/**
 * Canonicalizes active core + extension + MCP `2026-07-28` `tools/list` definitions ONCE at run start
 * in strict UTF-8 code-point lexicographic order (preserving token-0 KV-cache hits across dynamic MCP servers).
 * Backend tool-contract rule (`V-P1-12`, `src/agents/register-agents.ts:33-46`):
 * - On `pi-subagents` delegation, `*-reviewer` registrations MUST preserve `READ_ONLY_TOOLS` (`["read", "grep", "find", "ls"]`
 *   WITHOUT `"bash"`) so bash-less hosts never trigger the `v0.3.92` review-lane tool-contract fatal abort!
 * - `"Mask, Don't Remove"` applies ONLY on `pi-agent-core` sessions where the host runtime provides the full tool set,
 *   enforcing read/write masks inside `safety-guard.ts`.
 * - MCP `2026-07-28` Multi-Round Tool Request (`MRTR`) `resultType: "input_required"` responses route deterministically
 *   through `config.escalation` (`interactive` prompt vs `informative` structured escalation report — never hanging child turns).
 */
export declare function canonicalizeRunToolRegistry(opts: {
  readonly backend: "pi-subagents" | "pi-agent-core";
  readonly agentRole: string;
  readonly isReadOnlyRole: boolean;
  readonly hostAvailableTools: readonly string[];
  readonly mcpToolsListNames?: readonly string[];
}): readonly string[];

export interface PrefixCachePromptLayout {
  /**
   * Layer 0 (100% static across ALL stages & roles — Cache Breakpoint #1):
   * - Deterministically sorted run tool schemas (`canonicalizeRunToolRegistry`).
   * - Shared static `KERNEL_SYSTEM_PROMPT` (~1.5 KiB, zero per-role or learned.json mutations).
   */
  readonly layer0StaticKernel: {
    readonly systemPrompt: string;
    readonly sortedToolNames: readonly string[];
    readonly cacheControl: "ephemeral";
  };
  /**
   * Layer 1 (Static across entire run after S1 — Cache Breakpoint #2):
   * - Fenced original user task + canonical JSON `RepoContextPack` + snapshot `AGENTS.md`.
   * - STRICTLY ZERO `{role, stage}`-scoped lessons here (`V-P2-02` fix: prevents invalidating Breakpoints #2 & #3!).
   */
  readonly layer1FrozenContextPack: {
    readonly canonicalContent: string;
    readonly prefixSha256: string;
    readonly cacheControl: "ephemeral";
  };
  /**
   * Layer 2 (Static across S4 Execute & S5 Verify — Cache Breakpoint #3):
   * - Canonical JSON `spec-spine.json` [NEW] (omitted during S1..S3 authoring).
   */
  readonly layer2FrozenSpecSpine?: {
    readonly canonicalContent: string;
    readonly prefixSha256: string;
    readonly cacheControl: "ephemeral";
  };
  /**
   * Layer 3 (Dynamic uncached tail — ONLY slice paid at uncached input price):
   * - Concise 25-45 line role mandate + `<untrusted-context source="learned-json">` `{role, stage, language}`-scoped
   *   `learned.json` [NEW] / `global-learned.json` [NEW] lessons (`V-P2-02`) + exact stage/slice/diff projection +
   *   timestamp-stripped retry delta + `<untrusted-context source="user-notes">` notes.
   */
  readonly layer3DynamicStageTail: string;
}
```

### 2.4 Early Multi-Feature `FeatureDAG`, Deadlock-Free `HostResourceGovernor`, Post-`SIGKILL` `OrphanReaper` & `MergeRefinery` (`REQ-34-039`, `AC-39`, `SCENARIO-034`)

When `S1` detects `>= 2` distinct user-facing capabilities, Stage `E0` persists the epic graph via `stateFileFor(specDir, "epic-dag.json")` (`V-P2-03` — before per-feature `S2`/`S3` shards execute, while also mirroring onto `SpecSpine.featureDag` when `S3` runs):

```ts
// src/dag/feature-dag.ts [NEW]
import {
  CouplingKindSchema,
  FeatureDAGSchema,
  FeatureDagSchema,
  FeatureNodeSchema,
  FoundationSpineSchema,
  type CouplingKind,
  type FeatureDAG,
  type FeatureNode,
  type FoundationSpine,
} from "../contracts/spec34-leaf-schemas.ts";

export {
  CouplingKindSchema,
  FeatureDAGSchema,
  FeatureDagSchema,
  FeatureNodeSchema,
  FoundationSpineSchema,
  type CouplingKind,
  type FeatureDAG,
  type FeatureNode,
  type FoundationSpine,
};

/**
 * Enforces all 6 deterministic FeatureDAG invariants G1..G6:
 * - G1: Strict acyclicity over FeatureNode.dependsOn (Kahn/Tarjan SCC === 0 cycles).
 * - G2: Referential integrity & edge honesty (forbids dependsOn when couplingKind is "hub-registration" or "shared-contract").
 * - G3: Anti-monolith width W(G) = |V| / criticalPathLength(G) > 1 whenever >= 2 capabilities have non-runtime-behavior coupling.
 * - G4: Pairwise disjoint ownsFiles across all potentially concurrent feature pairs (Fi || Fj) + root lockfile & `.super-dev/invariants.json` exclusion (`V-P2-05`).
 * - G5: Surjective capability coverage across F0 ∪ {F1..Fn}.
 * - G6: Non-vacuous 4-field throughputCheckpoint consistent with features.length.
 */
export declare function validateFeatureDag(
  dag: FeatureDAG,
  candidateCapabilitiesCount: number,
): readonly string[];
```

```ts
// src/dag/resource-governor.ts [NEW]
export interface ResourceLeaseWeights {
  readonly mobileEmulatorSlots: number; // Canonical acquisition order #1
  readonly composeStackSlots: number;   // Canonical acquisition order #2
  readonly heavyBuildSlots: number;     // Canonical acquisition order #3
  readonly agentSlots: number;          // Canonical acquisition order #4 (LEAF LLM CALLS ONLY — never held across nested runJudge / build / CI calls! Fixes V-P1-10 Coffman hold-and-wait deadlock)
}

export interface HostResourceGovernor {
  readonly caps: {
    readonly maxParallelFeatureLanes: number;      // Default: min(4, cpuCores / 2)
    readonly maxGlobalConcurrentAgents: number;    // Default: 6 (acquired strictly around single leaf LLM turns)
    readonly maxConcurrentHeavyBuilds: number;     // Default: 3
    readonly maxConcurrentComposeStacks: number;   // Default: 2
    readonly maxConcurrentMobileEmulators: number; // Default: 1 (2 when free RAM >= 24 GiB)
    readonly minFreeDiskBytes: number;             // Default: 5 GiB
  };
  /**
   * Acquires multi-resource vectors atomically in strict canonical order
   * (`mobileEmulatorSlots -> composeStackSlots -> heavyBuildSlots -> agentSlots`).
   * If free disk `< minFreeDiskBytes`, runs temp pruning once and fails immediately with
   * `EXIT 7 RUNTIME_INFRA_UNAVAILABLE` (`DiskPressureError`) if still `< minFreeDiskBytes` — NEVER hanging (`V-P1-10`).
   */
  acquireLease(laneId: string, weights: ResourceLeaseWeights, signal?: AbortSignal): Promise<() => void>;
  /**
   * Cross-OS CoW workspace dependency bootstrap (`V-P2-08`):
   * - `darwin`: `cp -Rc` (APFS clonefile CoW)
   * - `linux`: `cp -R --reflink=auto` (Btrfs/XFS reflink, never GNU `cp -c` SELinux flag!)
   * - `win32` / fallback: shared pnpm/npm store hardlink/junction fallback.
   */
  cloneFoundationDepsToWorktree(f0WorktreePath: string, laneWorktreePath: string): Promise<void>;
}
```

```ts
// src/dag/orphan-reaper.ts [NEW]
import { Type, type Static } from "typebox";

export const ActiveResourceLeaseEntrySchema = Type.Object({
  leaseId: Type.String({ minLength: 8 }),
  runId: Type.String({ minLength: 8 }),
  hostPid: Type.Integer({ minimum: 1 }),
  hostProcessStartEpochMs: Type.Integer({ minimum: 0 }),
  resourceKind: Type.Union([
    Type.Literal("compose-stack"),
    Type.Literal("ios-simulator-clone"),
    Type.Literal("android-emulator"),
    Type.Literal("host-daemon-pgid"),
    Type.Literal("locked-sub-worktree"),
  ]),
  targetId: Type.String({ minLength: 1 }), // e.g. compose namespace, simctl UDID, "emulator-5554", pgid, or worktreePath
  createdAtEpochMs: Type.Integer({ minimum: 0 }),
}, { additionalProperties: false });
export type ActiveResourceLeaseEntry = Static<typeof ActiveResourceLeaseEntrySchema>;

export interface OrphanReapSummary {
  readonly reapedLeaseIds: readonly string[];
  readonly composeStacksDowned: number;
  readonly simulatorsDeleted: number;
  readonly emulatorsKilled: number;
  readonly pgidsTerminated: number;
  readonly worktreesUnlockedAndPruned: number;
}

/**
 * Post-`SIGKILL` / power-loss startup & preflight orphan reaper (`V-P1-10`, `~/.super-dev/active-leases.json` [NEW]):
 * Invoked at `S1.0` and `local-ci` preflight. Checks `(hostPid, hostProcessStartEpochMs)` against OS process
 * start time (defeating PID recycling); for every dead-owner lease, executes `<provider> -p <ns> down -v --remove-orphans`,
 * `xcrun simctl delete <udid>`, `adb -s <serial> emu kill`, verified `-pgid` / Windows Job Object teardown, and
 * `git worktree unlock` + `git worktree prune` on clean abandoned sub-worktrees.
 */
export declare function reapDeadHostResourceLeases(superDevDir: string): Promise<OrphanReapSummary>;
export declare function registerActiveResourceLease(superDevDir: string, entry: ActiveResourceLeaseEntry): void;
export declare function releaseActiveResourceLease(superDevDir: string, leaseId: string): void;
```

```ts
// src/dag/merge-refinery.ts [NEW]
import type { LocalCiReadyProof } from "../ci/types.ts";
import { canReuseProof, type VerificationProof } from "../verification/proof.ts";

export { canReuseProof };

export const MAX_REFINERY_ATTEMPTS_PER_LANE = 2 as const;
export const MAX_FOUNDATION_SPINE_REPLANS = 1 as const;

export type LaneFaultScope = "lane-local" | "foundation-spine";

export interface CompletedFeatureLane {
  readonly featureId: string;
  readonly forkBaseOid: string;
  readonly laneHeadOid: string;
  readonly worktreePath: string;
  readonly refineryAttempt: number; // Bounded by MAX_REFINERY_ATTEMPTS_PER_LANE = 2 (`P8`, `V-P1-11`)
  readonly verificationProof: VerificationProof;
  readonly localCiProof?: LocalCiReadyProof;
}

export interface MergeRefineryBatchResult {
  readonly landedFeatureIds: readonly string[];
  readonly newEpicHeadOid: string;
  readonly rebasedPatchIdsPreserved: boolean;
  readonly bisectedCulprit?: {
    readonly featureId: string;
    readonly faultScope: LaneFaultScope;
    readonly additiveSpineAmendmentId?: "F0_v2"; // Used when faultScope === "foundation-spine" && landedFeatureIds.length > 0 (`V-P1-11`)
    readonly failureSummary: string;
  };
}

export interface MergeRefinery {
  /**
   * Bors-style Batch-then-Bisect local merge queue onto `refs/heads/epic/<epicId>` (`V-P1-11`, `V-P2-03`, `V-P2-05`, `V-P2-08`):
   * 1. Preflights Git `>= 2.38` and audits diff against `HARNESS_FILE_ROLES`, lane `ownsFiles`, and deferred single-writer files.
   * 2. Runs `<10ms` in-memory `git merge-tree --write-tree <epicHead> <laneHeadOid>` — treating ONLY exit `1` as merge conflict
   *    and exit `>= 2` as infrastructure/CLI error (`V-P2-08`).
   * 2.5. Materializes a candidate commit OID via `git commit-tree <mergedTreeOid> -p <epicHead> -p <laneHeadOid> -m "refinery-probe"`
   *      BEFORE invoking `canReuseProof(lane.verificationProof, epicHead, candidateCommitOid, opts)` (`V-P2-03` tree-to-commit fix!).
   * 3. Runs batch `runBuildGate` + union `local-ci` (skipped only when batch size === 1 and `canReuseProof` is `true` for both proofs);
   *    on failure, binary-bisects O(log k) to land healthy lanes immediately, caps per-lane re-queues at `MAX_REFINERY_ATTEMPTS_PER_LANE = 2`,
   *    and when `faultScope === "foundation-spine"` after `landedFeatureIds.length > 0`, synthesizes an additive `F0_v2` commit on top of
   *    `epic/<epicId>` (`MAX_FOUNDATION_SPINE_REPLANS = 1`) rather than rewinding already-landed sibling lanes.
   * 4. Single-writer close-out (`V-P2-05`): updates `.super-dev/invariants.json` (`advanceInvariantSyncCommits`),
   *    `.pi/skills/verify-<app>/features/*.md` (`auditFeatureMapDrift`), and `docs/specs/<domain>/spec.md` (`applyDeltaSpecsToLivingTree`)
   *    exclusively here / at `S6` — NEVER inside parallel `F1..Fn` worktree lanes!
   */
  drainReadyLanes(epicBranch: string, lanes: readonly CompletedFeatureLane[]): Promise<MergeRefineryBatchResult>;
}
```

---

## 3. Pillar 3 (`P3`) — Grounding-First Graph, `.knowledge.json` Wiring, `DeltaSpec` & Multi-Iteration Continuity Engine

**Covers:** `REQ-34-011`..`REQ-34-014`, `REQ-34-046` · `AC-11`..`AC-14`, `AC-46` · `SCENARIO-011`..`SCENARIO-014`, `SCENARIO-041` · Defects & Gaps `D-28`, `D-29`, `D-33`, `GAP-2`..`GAP-4`, `GAP-6`..`GAP-7`, `ARCH-GAP-12`.

### 3.1 Enriched `CodeAssessmentData`, Optional `"typescript"` Peer Resolution & `.knowledge.json` / `design?.docPath` Wiring

```ts
// src/render/schemas.ts (enriched CodeAssessmentData excerpt — self-contained TypeBox contract)
import { Type, type Static } from "typebox";
import { AppSurfaceKindSchema } from "../contracts/spec34-leaf-schemas.ts";
import { TierEscalationSignalSchema } from "../router/playbook-router.ts";

export const EnrichedCodeAssessmentDataSchema = Type.Object({
  title: Type.String(),
  date: Type.String(),
  summary: Type.String(),
  stackLockfiles: Type.Array(Type.Object({
    path: Type.String(),
    ecosystem: Type.String(),
    keyVersions: Type.Record(Type.String(), Type.String()),
  }, { additionalProperties: false })),
  patterns: Type.Array(Type.Object({ name: Type.String(), example: Type.String(), consistency: Type.String() })),
  verifiedBaselines: Type.Array(Type.String()),
  reuseInventory: Type.Object({
    reuseAsIs: Type.Array(Type.String()),
    modifyExisting: Type.Array(Type.String()),
    createNew: Type.Array(Type.String()),
    retireDead: Type.Array(Type.String()),
  }, { additionalProperties: false }),
  filesAssessed: Type.Array(Type.String()),
  recommendations: Type.Array(Type.String()),
  detectedSurfaces: Type.Optional(Type.Array(AppSurfaceKindSchema)),
  services: Type.Optional(Type.Object({
    api: Type.Optional(Type.Object({ cmd: Type.String(), portEnv: Type.String(), readyPath: Type.String() })),
    ui: Type.Optional(Type.Object({ cmd: Type.String(), portEnv: Type.String(), readyPath: Type.String() })),
  })),
  escalateTier: Type.Optional(TierEscalationSignalSchema),
});
export type EnrichedCodeAssessmentData = Static<typeof EnrichedCodeAssessmentDataSchema>;
```

- **Optional `peerDependencies.typescript` & Lazy Compiler Resolution (`package.json:62-78` — Fixes `V-P2-04`, `V-P3-01`):**
  - Because `tests/structure.test.ts:22-25` forbids `package.json#dependencies` and installed `~/.pi/agent/npm/node_modules/` omits `devDependencies`, `package.json` declares `"typescript": ">=5.7.0"` in `peerDependencies` with `"peerDependenciesMeta": { "typescript": { "optional": true } }` (and bumps `devDependencies` to `"@types/node": "^22.19.0"` and `"typescript": "^5.7.0"`).
  - Every AST consumer (`context-pack.ts`, `repo-map-cache.ts`, `diff-hygiene.ts`, `anti-cheat-ast.ts`, `reachability-gate.ts`, `inspect-and-harvest.ts`) resolves TypeScript lazily via `createRequire(join(worktreePath, "package.json"))("typescript")` -> `await import("typescript")` -> `P5` deterministic lexical-scanner fallback with an honest `P10` diagnostic line when absent (zero top-level `import ts from "typescript"`!).
- **Grounding Validator Expansion (`src/doc-validators.ts:354-378` — Fixes `D-33`, `AC-11`, `SCENARIO-011`):** `specGroundingErrors(worktreePath, specContent, specControl, grounding)` checks: (a) every path in `modifyExisting` or `requireNotContains` exists in `worktreePath` unless also declared in `createNew`/`requireFiles`; (b) `createNew ∩ reuseAsIs === ∅`; and (c) Next.js/Express/Go/FastAPI specific routes are not shadowed by catch-all routes.
- **`.knowledge.json` & `design?.docPath` Wiring (`src/render/knowledge.ts:99-111`, `src/prompts.ts:351,356` — Fixes `D-28`, `D-29`, `V-P1-08`, `AC-12`, `SCENARIO-012`):**
  - Replace all five `stage: "code-assessment"` entries in `AGENT_KNOWLEDGE_NEEDS` (`src/render/knowledge.ts:99,103,106,110,111`) with `stage: "assessment"`, remove dead `"qa-agent"` at `:107`, and add `{ stage: "design", path: "modules", label: "Design Modules" }` and `{ stage: "debug", path: "rootCause", label: "Verified Root Cause" }`.
  - In `src/prompts.ts:351` (`buildPrototypePrompt`) and `src/prompts.ts:356` (`buildSpecPrompt` — carried forward into `src/prompts/upstream.ts` `[NEW]`), resolve `const designDoc = typeof design?.docPath === "string" && design.docPath.trim() ? design.docPath : "N/A";` (**completely removing** `design?.docs as string[]` so `07-implementation-plan.md`'s `requireNotContains` gate passes cleanly across both `src/prompts.ts` and `src/prompts/upstream.ts` `[NEW]` per `V-P1-08`!), and pass `- Code Assessment: ${assessment?.docPath}` + `- Debug Analysis: ${debug?.docPath}` into `buildImplementPrompt`.

### 3.2 Dual-Tree `DeltaSpec` (`src/specs/delta-spec.ts` `[NEW]`) & Enumerated `P2` Markdown Grammar

```ts
// src/specs/delta-spec.ts [NEW]
import {
  DeltaSpecOperationSchema,
  RulingEntrySchema,
  type DeltaSpecOperation,
  type RulingEntry,
} from "../contracts/spec34-leaf-schemas.ts";

export { DeltaSpecOperationSchema, RulingEntrySchema, type DeltaSpecOperation, type RulingEntry };

export declare function applyDeltaSpecsToLivingTree(
  worktreePath: string,
  deltaSpecs: readonly DeltaSpecOperation[],
): readonly string[];
```

- **Enumerated `P2` `DeltaSpec` Living-Tree Heading & Fence Grammar (`V-P2-07`, `AC-13`, `SCENARIO-013`, `RUL-34-01`):**
  1. Living domain specs reside at `docs/specs/<domain>/spec.md` `[NEW]`; requirement sections match canonical ATX headings `/^##\s+\[(REQ-[A-Z0-9-]+)\]\s+(.+)$/` **outside** CommonMark backtick/tilde code fences (reusing `FENCE_OPEN_RE` pairing from `src/doc-validators.ts:82,110-132` so `## [REQ-...]` examples inside ```` ```markdown ```` blocks are never misparsed as section boundaries!).
  2. `ADDED` appends a new section (failing closed if `id` already exists); `MODIFIED` replaces `[headingStart .. nextLevel2HeadingOrEof)` for an existing `id` (failing closed if absent); `REMOVED` deletes the section and appends a tombstone row under `## Retired Requirements` (`| <id> | <reason> |`). Executed exclusively at single-writer `MergeRefinery` / `S6` (`V-P2-05`).
- **Clarification vs. Rulings (`AC-14`, `SCENARIO-014`):** When `openQuestions.length > 0`, `artifactConvergenceNode` invokes batched interactive Q&A once if `ctx.hasUI && config.escalation === "interactive"`; in headless/`"informative"` mode, `requirements-clarifier` records reversible assumptions in `rulingsLedger: RulingEntry[]` (`openQuestions: []`) so `requirementsComplete` converges in 1–2 passes.

### 3.3 Multi-Iteration Continuity Engine (`src/continuity/` `[NEW]` — `REQ-34-046`, `AC-46`, `SCENARIO-041`)

```ts
// src/continuity/repo-map-cache.ts [NEW]
import { Type, type Static } from "typebox";

export const GitBlobKeyedSymbolEntrySchema = Type.Object({
  relPath: Type.String({ minLength: 1 }),
  gitBlobSha: Type.String({ minLength: 7 }),
  language: Type.Union([
    Type.Literal("ts-js"),
    Type.Literal("python"),
    Type.Literal("go"),
    Type.Literal("rust"),
    Type.Literal("other"),
  ]),
  exportedSymbols: Type.Array(Type.String()),
  importedPaths: Type.Array(Type.String()),
  updatedAtEpochMs: Type.Integer({ minimum: 0 }),
}, { additionalProperties: false });
export type GitBlobKeyedSymbolEntry = Static<typeof GitBlobKeyedSymbolEntrySchema>;

export interface RepoMapCacheRefreshResult {
  readonly repoSlug: string;
  readonly dbPath: string; // ~/.super-dev/projects/<repoSlug>/repo-map.sqlite [NEW]
  readonly headOid: string;
  readonly totalFiles: number;
  readonly cacheHits: number;
  readonly reparsedFiles: number;
  readonly evictedFiles: number;
  readonly elapsedMs: number;
  readonly entries: readonly GitBlobKeyedSymbolEntry[];
}

/**
 * Backed by `new DatabaseSync(dbPath, { timeout: 5_000 })` (`PRAGMA journal_mode = WAL; PRAGMA busy_timeout = 5000; PRAGMA synchronous = NORMAL;`, `V-P1-09`)
 * at `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` [NEW], coordinated with `{ pid, processStartEpochMs, ownerToken }`
 * when refreshing across concurrent worktrees. Rebuilds S1's `RepoContextPack` in `<200ms` on warm Iteration N+1 runs.
 */
export declare function loadOrUpdateRepoMapCache(
  worktreePath: string,
  repoSlug: string,
  opts?: { readonly dbPath?: string },
): RepoMapCacheRefreshResult;
```

```ts
// src/continuity/invariants-ledger.ts [NEW]
import { Type, type Static } from "typebox";

export const DecisionTombstoneInvariantSchema = Type.Object({
  id: Type.String({ pattern: "^INV-\\d{3,}$" }),
  originSpec: Type.String({ minLength: 3 }),
  syncCommit: Type.String({ minLength: 7 }),
  guardedPaths: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }),
  rule: Type.String({ minLength: 12 }),
  doNotRevert: Type.Boolean(),
  enforcer: Type.String({ minLength: 3 }),
}, { additionalProperties: false });
export type DecisionTombstoneInvariant = Static<typeof DecisionTombstoneInvariantSchema>;

export const InvariantsLedgerFileSchema = Type.Object({
  version: Type.Literal(1),
  invariants: Type.Array(DecisionTombstoneInvariantSchema),
}, { additionalProperties: false });
export type InvariantsLedgerFile = Static<typeof InvariantsLedgerFileSchema>;

export interface TouchedTombstoneAlert {
  readonly invariant: DecisionTombstoneInvariant;
  readonly touchedPaths: readonly string[];
  readonly commitsSinceSync: readonly string[];
}

export declare function detectTouchedTombstoneInvariants(
  worktreePath: string,
  ledger: InvariantsLedgerFile,
  activeChangedPaths?: readonly string[],
): readonly TouchedTombstoneAlert[];

/**
 * Invoked EXCLUSIVELY by single-writer `MergeRefinery` / `S6` (`V-P2-05` — never inside parallel `FeatureDAG` lanes!).
 * Canonical normalization helper `normalizeInvariantsLedgerForFingerprint` sets every `syncCommit: ""` before SHA-256
 * hashing inside `computeCodeAndBuildTreeFingerprint` so substantive edits/deletions of `doNotRevert` rules ALWAYS invalidate
 * `canReuseProof` Case A & Case B, while `syncCommit`-only advances remain proof-equivalent!
 */
export declare function advanceInvariantSyncCommits(
  ledger: InvariantsLedgerFile,
  verifiedInvariantIds: readonly string[],
  verifiedHeadOid: string,
): InvariantsLedgerFile;

export declare function normalizeInvariantsLedgerForFingerprint(rawJson: string): string;
```

```ts
// src/continuity/feature-map-upkeep.ts [NEW]
import { Type, type Static } from "typebox";

export const FeatureJourneyEntrySchema = Type.Object({
  featureId: Type.String({ pattern: "^[a-z0-9][a-z0-9-]*$" }),
  featureDocPath: Type.String({ minLength: 1 }), // .pi/skills/verify-<app>/features/*.md [NEW]
  title: Type.String({ minLength: 4 }),
  entryPoints: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }),
  coveredPaths: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }),
  lastVerifiedCommit: Type.String({ minLength: 7 }),
  liveRecipeSummary: Type.String({ minLength: 8 }),
  prerequisites: Type.Array(Type.String()),
}, { additionalProperties: false });
export type FeatureJourneyEntry = Static<typeof FeatureJourneyEntrySchema>;

export interface FeatureMapDriftReport {
  readonly outcome: "clean" | "changed" | "blocked";
  readonly journeys: readonly FeatureJourneyEntry[];
  readonly driftedJourneys: readonly FeatureJourneyEntry[];
  readonly unmappedChangedSurfaces: readonly string[];
}

export declare function auditFeatureMapDrift(
  worktreePath: string,
  verifySkillDir: string,
  changedPaths: readonly string[],
): FeatureMapDriftReport;
```

---

## 4. Pillar 4 (`P4`) — `src/stages/implementation/` House-Grammar Integration, `Wave 0` Lint & DFT Spine, `PhaseIntegrityLock`, Polyglot Gates & `35`-Agent Roster

**Covers:** `REQ-34-015`..`REQ-34-019`, `REQ-34-033`, `REQ-34-036`, `REQ-34-040`, `REQ-34-043` · `AC-15`..`AC-19`, `AC-33`, `AC-36`, `AC-40`, `AC-43` · `SCENARIO-015`..`SCENARIO-019`, `SCENARIO-031`, `SCENARIO-035`, `SCENARIO-038` · Defects & Gaps `D-31`, `D-37`..`D-38`, `D-41a`, `GAP-5`, `ARCH-GAP-7`, `ARCH-GAP-10`, `ARCH-GAP-11`, `PROMPT-01`..`PROMPT-11`, `HACK-01`..`HACK-04` (`D-34`, `D-35`, `D-36` verified FIXED in `v0.4.93`).

### 4.1 `TaskWavePlan`, `PhaseRunner` & `KNOWN_PARTS` Registration (`src/stages/implementation/{wave-scheduler,phase-runner}.ts` `[NEW]`)

Keeping `v0.4.93`'s single-source implementation package structure intact, Stage-9 enhancements land as house-grammar sibling modules inside `src/stages/implementation/` (`src/stages/implementation/stage.ts:1-1416`), registering all 5 new parts (`wave-scheduler.ts`, `brief-sharder.ts`, `phase-runner.ts`, `lint-synthesizer.ts`, `phase-integrity-lock.ts` `[NEW]`) in `KNOWN_PARTS` (`tests/implementation-source-surface.test.ts:20-64`, `30 -> 35` entries):

```ts
// src/stages/implementation/wave-scheduler.ts [NEW]
import {
  WaveTaskSliceSchema,
  type WaveTaskSlice,
} from "../../contracts/spec34-leaf-schemas.ts";
import type { HostResourceGovernor } from "../../dag/resource-governor.ts";

export { WaveTaskSliceSchema, type WaveTaskSlice };

export interface TaskWavePlan {
  readonly waves: ReadonlyArray<{
    readonly waveIndex: number; // 0 = single-threaded shared contracts/schemas/barrels/lints
    readonly slices: readonly WaveTaskSlice[];
  }>;
}

export declare function validateWaveDisjointness(plan: TaskWavePlan): readonly string[];
export declare function executeParallelWaveSlices(
  worktreePath: string,
  plan: TaskWavePlan,
  governor: HostResourceGovernor,
): Promise<{ readonly pass: boolean; readonly mergedHeadOid: string; readonly errors: readonly string[] }>;
```

```ts
// src/stages/implementation/phase-runner.ts [NEW]
import type { StageContext } from "../../types.ts";
import type { WaveTaskSlice } from "./wave-scheduler.ts";
import type { PhaseIntegrityLock } from "./phase-integrity-lock.ts";

export const MAX_TDD_REAUTHOR_TRIES = 2 as const;

export interface SliceExecutionResult {
  readonly sliceId: string;
  readonly pass: boolean;
  readonly committedHeadOid?: string;
  readonly updatedLock: PhaseIntegrityLock;
  readonly errors: readonly string[];
}

export declare function runWaveSliceTddCycle(
  ctx: StageContext,
  slice: WaveTaskSlice,
  initialLock: PhaseIntegrityLock,
): Promise<SliceExecutionResult>;
```

- **Pre-Flight Disjointness Gate (`validateWaveDisjointness`, `AC-15`, `SCENARIO-015`):**
  1. `Wave 0` (`waveIndex === 0`) MUST have `slices.length === 1` (single-threaded contract/type/schema/lint lock) and pass deterministic compile/typecheck before `Wave 1` begins.
  2. For every `waveIndex >= 1` with `slices.length > 1`, `validateWaveDisjointness` rejects the plan if any two slices `A !== B` share a normalized path (`ownsFiles(A) ∩ ownsFiles(B) !== ∅`) or claim a lockfile (`package-lock.json`, `pnpm-lock.yaml`, `Cargo.lock`, `go.sum`, `uv.lock`).
  3. Concurrent slices execute in temporary linked git sub-worktrees (`git worktree add --detach` registered in `~/.super-dev/active-leases.json` `[NEW]` so `OrphanReaper` unlocks/prunes on `SIGKILL`) and merge deterministically at the `Wave N` barrier followed by `runBuildGate`.

### 4.2 Sharded `task-N-brief.md` (`src/stages/implementation/brief-sharder.ts` `[NEW]`) & `<untrusted-context>` Fencing

```ts
// src/stages/implementation/brief-sharder.ts [NEW]
import type { WaveTaskSlice } from "../../contracts/spec34-leaf-schemas.ts";
import { pruneSupersededBriefProse, type Wave0LintRuleSpec } from "./lint-synthesizer.ts";

export { pruneSupersededBriefProse };

export interface ShardedBriefArtifact {
  readonly briefPath: string; // <specDir>/briefs/${slice.id}-brief.md [NEW]
  readonly byteLength: number; // <= 12_288 bytes (12 KiB)
  readonly prunedProseClaims: readonly string[];
}

export declare function writeTaskBrief(opts: {
  readonly specDir: string;
  readonly slice: WaveTaskSlice;
  readonly scenarioBlocks: ReadonlyMap<string, string>;
  readonly activeWave0Lints: readonly Wave0LintRuleSpec[];
  readonly reuseInventorySummary: string;
  readonly rootCauseSummary?: string;
}): ShardedBriefArtifact;
```

- **Context Sharding & `<untrusted-context>` Fencing (`src/fence.ts:1-34`, `src/workflow/agent-call-assembly.ts:71`, `src/agents.ts:45` — Fixes `D-41a` residual, `HACK-01`, `AC-16`, `AC-33`, `SCENARIO-016`):**
  - `writeTaskBrief` renders `<specDir>/briefs/${slice.id}-brief.md` `[NEW]` (`<= 12 KiB`) containing `requireFiles`, `requireContains`, AND `requireNotContains` (`HACK-01`), verbatim mapped `SCENARIO-NNN` blocks, exported `Wave 0` contract signatures, and `pruneSupersededBriefProse` stripping any prose superseded by active `Wave 0` lints.
  - `fenceUntrustedContext(source, rawText)` (`src/fence.ts`) wraps `.knowledge.json` (`src/workflow/agent-call-assembly.ts:71`), `.user-notes.json`, `learned.json` (`src/agents.ts:45`), and `local-ci` log excerpts inside length-escalating `<untrusted-context source="...">` delimiters with ANSI/control-byte stripping (`[\x00-\x08\x0b\x0c\x0e-\x1f\x7f-\x9f]`).

### 4.3 Extended `RedSnapshotLock` & Comment/Title-Stripped `assertionPresenceGaps` (`src/stages/implementation/red-snapshot.ts:37-211`)

Instead of creating a duplicate `red-lock.ts`, Spec 34 extends `v0.4.93`'s `src/stages/implementation/red-snapshot.ts:37-211` directly:
- Adds `RedSnapshotLock` (`{ phaseId, lockedAtHeadOid, files: ReadonlyMap<string, { sha256: string; bytes: Buffer }> }`) and `verifyRedSnapshotLock` scanning post-turn test files for unauthorized SHA-256 drift or `.skip`/`.todo`/`.only`/`#[ignore]`/`t.Skip`/`pytest.mark.skip` annotations, restoring locked bytes automatically unless authorized via `rebaselinePhaseIntegrityLock` (§4.8).
- Replaces raw `ASSERTION_RE` (`src/stages/implementation/red-snapshot.ts:37`, which matched bare `\bshould\b` inside test titles!) by calling `stripCodeComments` (`src/build-runner/gates/deliverable.ts:668-746`) + stripping `it("...",` / `test("...",` / `describe("...",` registration title strings before counting assertions (`D-38`, `HACK-04`, `AC-17`, `SCENARIO-017`).

### 4.4 Polyglot Deliverable Gates & Workspace Lockfile Bootstrap (`src/build-runner/gates/deliverable.ts`, `src/setup/bootstrap.ts`)

`D-34` (`goPackageArg` in `src/build-runner/conventions.ts:368-387,463-468`), `D-35` (`redFailClosedUnknown` + `allow-scaffold` in `src/build-runner/gates/red-check.ts:346-393`), and `D-36` (`stripCodeComments` lexer in `src/build-runner/gates/deliverable.ts:668-746`) were fixed in `v0.3.31`–`v0.3.62` and are preserved + regression-pinned in `tests/polyglot-gates-go-red.test.ts` `[NEW]`. Wave 3 (`TASK-3.4`) resolves the two live `v0.4.93` residuals:
1. **Declaration-Only `SYMBOL_PATTERNS` (`src/build-runner/gates/deliverable.ts:657-663` — Fixes `D-37`, `HACK-03`, `AC-18`, `SCENARIO-018`):** Removes bare `package`, `import`, `from`, `use`, and empty `export {}` matches, requiring top-level/exported declarations across `go` (`/\b(?:func|type|var|const)\s+[A-Za-z_]/`), `python` (`/\b(?:async\s+def|def|class)\s+[A-Za-z_]|^[A-Za-z_]\w*\s*(?::[^=\n]+)?=\s*[^=\n]/m`), `rust` (`/\b(?:fn|struct|enum|impl|trait|const|static|macro_rules!|type)\s+[A-Za-z_<]/`), and `frontend`/`backend` (`/\b(?:function|class|interface|enum)\s+[A-Za-z_$]|\b(?:const|let|var|type)\s+[A-Za-z_${[]|=>/`).
2. **Monorepo Workspace Lockfile Bootstrap (`src/setup/bootstrap.ts:26-138` — Fixes `D-31` residual, `AC-18`, `SCENARIO-018`):** Scans root + workspace subdirectories (`frontend/`, `backend/`, `packages/*`, `apps/*`), keys `.super-dev-deps-key` on `SHA-256(manifest + "\0" + lockfile)`, retries `pnpm/npm/yarn install` online when `--prefer-offline` misses cache, and logs both `nerr.stdout` and `nerr.stderr`.

### 4.5 `35`-Agent Roster (`REGISTERED_AGENTS` `31 -> 35`), `P11` Reading Discipline & `src/prompts/` Split (`REQ-34-019`, `AC-19`, `SCENARIO-019`)

```ts
// src/prompts/upstream.ts [NEW]
import type { Classification, ControlObj, SetupControl } from "../types.ts";

export declare function buildBddPrompt(s: SetupControl, c: Classification | null, task: string, requirements: ControlObj | null): string;
export declare function buildResearchPrompt(s: SetupControl, c: Classification | null, task: string, requirements: ControlObj | null, bdd: ControlObj | null): string;
export declare function buildDebugPrompt(s: SetupControl, c: Classification | null, task: string, research: ControlObj | null): string;
export declare function buildAssessmentPrompt(s: SetupControl, c: Classification | null, task: string, debug: ControlObj | null): string;
export declare function buildDesignPrompt(s: SetupControl, c: Classification | null, task: string, assessment: ControlObj | null): string;
export declare function buildPrototypePrompt(s: SetupControl, c: Classification | null, task: string, design: ControlObj | null): string;
export declare function buildSpecPrompt(s: SetupControl, c: Classification | null, task: string, requirements: ControlObj | null, bdd: ControlObj | null, prototype: ControlObj | null, design: ControlObj | null): string;
```

```ts
// src/prompts/implementation.ts [NEW]
import type { Classification, ControlObj, SetupControl } from "../types.ts";

export declare function buildTddPrompt(s: SetupControl, c: Classification | null, phase: { readonly name: string }, bddControl: ControlObj | null): string;
export declare function buildRedReviewPrompt(s: SetupControl, c: Classification | null, phase: { readonly name: string }, testFiles: readonly string[]): string;
export declare function buildImplementPrompt(s: SetupControl, c: Classification | null, phase: { readonly name: string }, assessment?: ControlObj | null, debug?: ControlObj | null): string;
```

```ts
// src/prompts/verification.ts [NEW]
import type { Classification, ControlObj, SetupControl } from "../types.ts";

export declare function buildCodeReviewPrompt(s: SetupControl, c: Classification | null, specControl: ControlObj | null): string;
export declare function buildFixPrompt(s: SetupControl, c: Classification | null, findings: readonly unknown[], testFailures: readonly string[]): string;
export declare function buildUiTestPrompt(s: SetupControl, c: Classification | null, specControl: ControlObj | null, bddDocPath?: string): string;
export declare function buildApiTestPrompt(s: SetupControl, c: Classification | null, specControl: ControlObj | null, bddDocPath?: string): string;
export declare function buildBlindHoldoutPrompt(specSpineJson: string, exportedSignatures: readonly string[]): string;
export declare function buildInterrogatePrompt(diffText: string, specSpineJson: string): string;
```

```ts
// src/prompts/ci.ts [NEW]
import type { Classification, ControlObj, SetupControl } from "../types.ts";

export declare function buildCiDoctorPrompt(namespace: string, sanitizedForensics: string): string;
export declare function buildDocsPrompt(s: SetupControl, c: Classification | null, specControl: ControlObj | null): string;
export declare function buildMergeConflictPrompt(s: SetupControl, conflictedFiles: readonly string[]): string;
```

```ts
// src/prompts/index.ts [NEW]
export * from "./cache-layout.ts";
export * from "./upstream.ts";
export * from "./implementation.ts";
export * from "./verification.ts";
export * from "./ci.ts";
```

- **Preserving `src/prompts.ts` Tripwire Signatures (`tests/graph-edges.test.ts:56-77`, `V-P1-07`):** `src/prompts.ts` retains explicit `export function build*Prompt(...)` wrapper declarations forwarding to `src/prompts/{upstream,implementation,verification,ci}.ts` `[NEW]` while deleting dead `buildQaPrompt` (`src/prompts.ts:702`) and unused `buildCommitPrompt`.
- **Agent Roster `34 -> 35` (`31 -> 35` Registered in `src/agents/register-agents.ts:108-147`, `tests/register-agents.test.ts:89` -> `toBe(35)`):**
  1. **Delete `3` Dead Unregistered Manifests:** `agents/qa-agent.md`, `agents/build-cleaner.md`, `agents/handoff-writer.md`.
  2. **Add `4` `[NEW]` Registered Specialist Manifests:** `agents/red-test-reviewer.md` `[NEW]` (wired into `src/stages/implementation/red-review-join.ts`, registered in `READ_ONLY_AGENTS` with `READ_ONLY_TOOLS` — zero `bash`!), `agents/blind-verifier.md` `[NEW]` (`V2a` clean-room holdout author), `agents/interrogator.md` `[NEW]` (`V4` adversarial finding proposer, registered in `READ_ONLY_AGENTS`), and `agents/ci-doctor.md` `[NEW]` (`local-ci` diagnostic analyst, registered in `READ_ONLY_AGENTS`).
  3. **Preserve `P11` `## Reading discipline` (`AGENTS.md:39-43`, `V-P2-10`):** Every modified `agents/*.md` manifest (`orchestrator.md`, `spec-writer.md`, `architecture-improver.md`, `prototype-runner.md`, `requirements-clarifier.md`, `architecture-designer.md`, `product-designer.md`, `ui-ux-designer.md`, `tdd-guide.md`, `judge.md`, `docs-executor.md`, `code-reviewer.md`, `adversarial-reviewer.md`) AND every `[NEW]` `agents/*.md` manifest MUST include the `## Reading discipline` section; `skills/super-dev/SKILL.md:3-18` and `docs/usage.md` are updated to reflect `pi-subagents` delegation and the `35`-agent roster.

### 4.6 `Wave 0` Lint Synthesizer (ESLint v9 Flat-Config & Polyglot Defaults) & Self-Hosting `HarnessInvariants` (`src/stages/implementation/lint-synthesizer.ts` `[NEW]`, `src/lint/harness-invariants.ts` `[NEW]`)

```ts
// src/stages/implementation/lint-synthesizer.ts [NEW]
import {
  LintEngineKindSchema,
  Wave0LintRuleSpecSchema,
  type LintEngineKind,
  type Wave0LintRuleSpec,
} from "../../contracts/spec34-leaf-schemas.ts";

export { LintEngineKindSchema, Wave0LintRuleSpecSchema, type LintEngineKind, type Wave0LintRuleSpec };

export interface LintMutationProofResult {
  readonly ruleId: string;
  readonly failedOnNegativeFixture: boolean;
  readonly passedOnPositiveFixture: boolean;
  readonly namesReplacementInDiagnostic: boolean;
  readonly prunedBriefPaths: readonly string[];
}

/**
 * Toolchain-realistic `Wave 0` lint execution (`V-P3-02`, `AC-36`, `SCENARIO-031`):
 * - `"eslint"`: generates an ESLint v9 flat-config local plugin object (`plugins: { superdev: { rules } }`)
 *   invoked via `eslint --config <scratchFlatConfig.mjs>` (NEVER the removed ESLint v8 `--rulesdir` flag!).
 * - Go / Rust / Python custom single-file rules default to `"ast-grep"` (`sg scan --rule <rule.yml>`) or
 *   `"structural-script"`, reserving `"golangci"` and `"clippy"` for built-in linter flags.
 * - Fails closed unless the rule fails on `negativeFixture`, emits `replacementSymbolOrPath`, and passes on `positiveFixture`.
 */
export declare function verifyLintMutationProof(
  worktreePath: string,
  spec: Wave0LintRuleSpec,
): Promise<LintMutationProofResult>;

export declare function pruneSupersededBriefProse(
  briefMarkdown: string,
  provedSpecs: readonly Wave0LintRuleSpec[],
): { readonly content: string; readonly prunedClaims: readonly string[] };
```

```ts
// src/lint/harness-invariants.ts [NEW]
export type HarnessInvariantRuleId =
  | "no-module-mutable-singleton"
  | "no-host-process-env-mutation"
  | "no-budget-gated-sensor"
  | "no-unexcluded-git-add-all"
  | "no-unfenced-context-injection"
  | "no-kill-by-process-name"
  | "no-legacy-sinclair-typebox-import";

export interface HarnessInvariantViolation {
  readonly ruleId: HarnessInvariantRuleId;
  readonly file: string;
  readonly line: number;
  readonly remediationMessage: string;
}

export declare function scanHarnessInvariants(repoRoot: string): readonly HarnessInvariantViolation[];
```

| `HarnessInvariantRuleId` | Prohibited Pattern in `src/**/*.ts` | Mandatory Replacement-Naming `remediationMessage` (`v0.4.93` Grounded) |
|---|---|---|
| `no-module-mutable-singleton` | Module-scope mutable per-run state outside `src/context/run-context.ts` `[NEW]` | `"Move per-run mutable state onto StageContext.runCtx (src/context/run-context.ts); never declare module-level mutable run singletons."` |
| `no-host-process-env-mutation` | `process.env[k] = ...` or `delete process.env[k]` in `src/` | `"Read target .env via parseDotEnvToMap() (src/setup/env-files.ts) into RunContext.envOverrides; never mutate host process.env."` |
| `no-budget-gated-sensor` | Deterministic sensor nodes calling `budget.check()` / `llmBudget.trySpend()` instead of `sensorTask()` | `"Wrap deterministic zero-LLM gates in sensorTask() (src/verification/sensors.ts / src/nodes.ts); never gate sensors on LlmBudget."` |
| `no-unexcluded-git-add-all` | `git add -A` / `git add .` without `HARNESS_FILE_ROLES` (`src/harness-paths.ts`) + `ensureRuntimeStateUntracked` (`src/runtime-state-git.ts`) & `excludeCopiedEnvFiles` (`src/setup/env-files.ts`) | `"Register runtime basenames in HARNESS_FILE_ROLES (src/harness-paths.ts) and run ensureRuntimeStateUntracked() + excludeCopiedEnvFiles() before staging."` |
| `no-unfenced-context-injection` | Interpolating `.knowledge.json`, `.user-notes.json`, `learned.json`, or `local-ci` logs without `fenceUntrustedContext()` | `"Wrap persisted/external text in fenceUntrustedContext() (src/fence.ts) before prompt assembly."` |
| `no-kill-by-process-name` | `pkill`, `killall`, or `taskkill /IM` by process name in `src/` | `"Tear down owned services via -pgid / Job Object in stopService() or <provider> -p <namespace> down -v --remove-orphans (src/ci/web-compose-adapter.ts)." ` |
| `no-legacy-sinclair-typebox-import` | Static `import` or dynamic `import()` referencing legacy scoped `sinclair/typebox` in `src/` or `tests/` | `"Import TypeBox from \"typebox\" and \"typebox/value\" per package.json:66,75 and src/render/schemas.ts:11."` |

### 4.7 Stage-by-Stage 5-Surface `DFT` Contracts (`src/dft/contracts.ts` `[NEW]` — Discriminated `TestControlPlaneSpecSchema`)

```ts
// src/dft/contracts.ts [NEW]
import {
  ActiveTestControlPlaneSchema,
  DualAdapterPortSpecSchema,
  FiveSurfaceDftHooksSchema,
  NotApplicableTestControlPlaneSchema,
  ProviderSeamsSchema,
  TestControlPlaneSpecSchema,
  TestabilityAndSeamsContractSchema,
  type DualAdapterPortSpec,
  type FiveSurfaceDftHooks,
  type ProviderSeams,
  type TestControlPlaneSpec,
  type TestabilityAndSeamsContract,
} from "../contracts/spec34-leaf-schemas.ts";
import type { RepoContextPack } from "../grounding/context-pack.ts";

export {
  ActiveTestControlPlaneSchema,
  DualAdapterPortSpecSchema,
  FiveSurfaceDftHooksSchema,
  NotApplicableTestControlPlaneSchema,
  ProviderSeamsSchema,
  TestControlPlaneSpecSchema,
  TestabilityAndSeamsContractSchema,
  type DualAdapterPortSpec,
  type FiveSurfaceDftHooks,
  type ProviderSeams,
  type TestControlPlaneSpec,
  type TestabilityAndSeamsContract,
};

/**
 * Validates `TestabilityAndSeamsContract` against `RepoContextPack.testabilityAudit` (`AC-40`, `SCENARIO-035`, `V-P1-14`):
 * - When `contract.controlPlane.kind !== "not-applicable"`, enforces Triple-Gate (`buildTimeFlag`, `SUPERDEV_TEST_CONTROL_PLANE`,
 *   `startupProdPanicGuard: true`), `arrangeAndInspectOnly: true`, and `prodProbeReturns404OrRefused: true`.
 * - When `contract.controlPlane.kind === "not-applicable"` (stateless `"cli-tui"` or `"library-sdk"`), requires non-empty `reason`
 *   and skips HTTP/socket prod-404 probing cleanly!
 */
export declare function validateDftContract(
  contract: TestabilityAndSeamsContract,
  contextPack: RepoContextPack,
): readonly string[];
```

### 4.8 `PhaseIntegrityLock`, Synchronous Post-Turn Backstop, Bounded `rebaselinePhaseIntegrityLock` & Enumerated `P2` Shell / Test-Lister Grammars (`src/stages/implementation/phase-integrity-lock.ts` `[NEW]`)

```ts
// src/stages/implementation/phase-integrity-lock.ts [NEW]
import { Type, type Static } from "typebox";

export const MAX_PHASE_REBASELINES = 2 as const;

/**
 * Expanded `HARNESS_CONFIG_LOCK_PATTERNS` (`V-P2-09`): freezes test runners, linters, mutation configs,
 * reachability configs, `.super-dev/**`, and `.pi/skills/**` during `"tdd-green"`, `"tdd-reauthor"`, and `"verify-fix"`.
 */
export const HARNESS_CONFIG_LOCK_PATTERNS: readonly RegExp[] = [
  /(?:^|\/)(?:vitest|jest|playwright|cypress)\.config\.[cm]?[jt]sx?$/i,
  /(?:^|\/)(?:eslint\.config\.[cm]?[jt]s|\.eslintrc(?:\.[\w]+)?|biome\.jsonc?)$/i,
  /(?:^|\/)(?:\.golangci\.ya?ml|clippy\.toml|\.clippy\.toml|sgconfig\.ya?ml|\.ast-grep\.ya?ml)$/i,
  /(?:^|\/)(?:stryker\.conf\.[cm]?[jt]s|stryker\.config\.json|\.mutmut-config\.py|knip\.jsonc?|\.dependency-cruiser\.[cm]?js)$/i,
  /(?:^|\/)(?:pytest\.ini|tox\.ini|\.coveragerc|\.snitch\.toml|conftest\.py)$/i,
  /(?:^|\/)(?:test|tests|__tests__)\/(?:setup|preload|helpers\/setup)\.[cm]?[jt]sx?$/i,
  /(?:^|\/)Makefile$/i,
  /(?:^|\/)tsconfig(?:\.[\w.-]+)?\.json$/i,
  /(?:^|\/)\.super-dev(?:\/|$)/,
  /(?:^|\/)\.pi\/skills(?:\/|$)/,
];

export const PhaseIntegrityRoleSchema = Type.Union([
  Type.Literal("tdd-red"),
  Type.Literal("tdd-reauthor"),
  Type.Literal("tdd-green"),
  Type.Literal("verify-fix"),
]);
export type PhaseIntegrityRole = Static<typeof PhaseIntegrityRoleSchema>;

export type TestListerKind =
  | "vitest-json"
  | "jest-ast-or-json"
  | "pytest-collect"
  | "go-test-list"
  | "cargo-test-terse"
  | "compile-red-ast-seed";

export interface IntegrityBaselineRevision {
  readonly revision: number;
  readonly previousBaselineSha256: string;
  readonly newBaselineDigestSha256: string; // Checked against seenBaselineDigests to block Test A -> Test B -> Test A oscillation!
  readonly authorizationSpanId: string;
  readonly approvedBy: "judge" | "human";
  readonly citedEvidence: readonly string[];
  readonly approvedRemovedOrRenamedTestIds: readonly string[];
  readonly addedTestIds: readonly string[];
  readonly timestamp: string;
}

export interface PhaseIntegrityRebaselineAuth {
  readonly authorizationSpanId: string;
  readonly approvedBy: "judge" | "human";
  readonly route: "challenge-test" | "re-author-tests";
  readonly approvedTestFilePaths: ReadonlySet<string>;
  readonly citedEvidence: readonly string[];
  readonly approvedRemovedOrRenamedTestIds: ReadonlySet<string>;
  readonly redOracleVerified: true;
  readonly timestamp: string;
}

export interface PhaseIntegrityLock {
  readonly phaseId: string;
  readonly phaseRole: PhaseIntegrityRole;
  readonly allowedWriteFiles: ReadonlySet<string>;
  readonly reauthorAllowedTestFiles?: ReadonlySet<string>;
  readonly frozenTestFiles: ReadonlyMap<string, { readonly sha256: string; readonly bytes: Buffer }>;
  readonly frozenHarnessConfigs: ReadonlyMap<string, { readonly sha256: string; readonly bytes: Buffer }>;
  readonly frozenManifestTestSections: ReadonlyMap<string, string>;
  readonly baselineSourceMode: "runtime-collected" | "compile-red-ast";
  readonly baselineCollectedTestIds: ReadonlySet<string>;
  readonly seenBaselineDigests: ReadonlySet<string>;
  readonly revisionHistory: readonly IntegrityBaselineRevision[];
}

export type PhaseIntegrityBlockKind =
  | "locked-test-file"
  | "locked-harness-config"
  | "locked-manifest-test-script"
  | "outside-owns-files"
  | "shell-exit-masking";

export type PhaseIntegrityDecision =
  | { readonly blocked: false }
  | { readonly blocked: true; readonly kind: PhaseIntegrityBlockKind; readonly reason: string };

export interface PostTurnIntegrityAuditResult {
  readonly pass: boolean;
  readonly restoredPaths: readonly string[];
  readonly unauthorizedNewConfigFiles: readonly string[];
  readonly outsideOwnsFilesModified: readonly string[];
  readonly errors: readonly string[];
}

export interface TestInventorySupersetResult {
  readonly pass: boolean;
  readonly baselineCount: number;
  readonly postCount: number;
  readonly promotedFromAstBaseline: boolean;
  readonly skippedOrIgnoredDetected: readonly string[];
  readonly missingTestIds: readonly string[];
  readonly activeRevision: number;
}

export declare function checkPhaseIntegrityToolCall(
  lock: PhaseIntegrityLock,
  toolCall: { readonly toolName: string; readonly input: Readonly<Record<string, unknown>>; readonly cwd: string },
): PhaseIntegrityDecision;

/**
 * Mandatory post-turn mechanical backstop (`V-P1-12`, `P4`):
 * Executed synchronously after EVERY child turn and BEFORE `deterministicPhaseCommit` (`git add -A`).
 * Re-hashes `frozenTestFiles`, `frozenHarnessConfigs`, and `frozenManifestTestSections` (`package.json#scripts.test*`,
 * `pyproject.toml#[tool.pytest*]`/`[tool.mutmut]`, `Cargo.toml#[[test]]`), rejects newly created files matching
 * `HARNESS_CONFIG_LOCK_PATTERNS` (e.g. subdir `conftest.py`), and enforces `git status --porcelain=v1 -z ⊆ allowedWriteFiles`!
 */
export declare function verifyPhaseIntegrityPostTurn(
  lock: PhaseIntegrityLock,
  worktreePath: string,
): PostTurnIntegrityAuditResult;

/**
 * Bounded by `MAX_PHASE_REBASELINES = 2` (`revisionHistory.length < MAX_PHASE_REBASELINES`, aligned with
 * `MAX_CHALLENGE_REAUTHORS = 2` in `src/stages/implementation/phase-reentry.ts:188`, `V-P1-11`) AND
 * rejects any `newBaselineDigestSha256` already in `lock.seenBaselineDigests` (`P8` cycle guard).
 */
export declare function rebaselinePhaseIntegrityLock(
  lock: PhaseIntegrityLock,
  auth: PhaseIntegrityRebaselineAuth,
  newAcceptedRedFiles: ReadonlyMap<string, { readonly sha256: string; readonly bytes: Buffer }>,
  newCollectedTestIds: ReadonlySet<string>,
): PhaseIntegrityLock;

export declare function parseCollectedTestIds(
  listerKind: TestListerKind,
  stdoutOrSource: string,
): ReadonlySet<string>;

export declare function verifyTestInventorySuperset(
  lock: PhaseIntegrityLock,
  worktreePath: string,
): Promise<TestInventorySupersetResult>;
```

- **Enumerated `P2` Shell Command Tokenizer (`checkPhaseIntegrityToolCall`, `V-P2-07`):**
  - Single-pass POSIX/Windows shell lexer tracking `'single-quoted'`, `"double-quoted"` (`\"` escapes), `` `backtick` ``, and `$(...)` / `bash -c "..."` / `sh -c "..."` recursive subshells:
    1. Operators (`|`, `||`, `&&`, `;`, `>`, `>>`) inside `'...'` or `"..."` (e.g. `grep "a | tail"`) are **literal arguments**, NEVER control operators.
    2. `=>` and `->` are **never** parsed as `>` redirection; Windows drive colons (`C:\path`) are preserved.
    3. `set -o pipefail`, `set -eo pipefail`, `set -euo pipefail`, and `set -Eeuo pipefail` in an ancestor shell prefix satisfy `pipefail` for downstream `| tail` / `| head` / `| grep` / `| tee` pipelines; `|| true`, `; true`, and `; exit 0` after test runners are always rejected (`kind: "shell-exit-masking"`).
- **Enumerated `P2` Test-Lister Grammar & Greenfield Compile-RED Promotion Table (`parseCollectedTestIds`, `V-P1-13`):**
  - Always bypasses `testListCache` (`src/build-runner/gates/deliverable.ts:195,510`) and pairs runtime listing with AST skip-annotation scanning (`.skip`, `.todo`, `.only`, `xit`, `xdescribe`, `@pytest.mark.skip`, `@unittest.skip`, `t.Skip()`, `#[ignore]`):

| Toolchain (`TestListerKind`) | Exact Spawn `argv` (`shell: false`) | Accepted Output / AST Grammar | Rejected / Stripped Noise & Hazards |
|---|---|---|---|
| **`vitest-json`** | `["npx", "vitest", "list", ...fileFilters, "--json"]` (**`--json` MUST be strictly last** — `vitest list --json <file>` binds `<file>` as `--json`'s output path and overwrites `<file>` on disk!) | JSON `Array<{ file: string; name: string }>` -> `${relFile}::${name}` | Non-JSON banner lines before `[` |
| **`jest-ast-or-json`** | AST `describe`/`it`/`test` block extractor (or `["npx", "jest", "--json", "--testNamePattern=^$"]` — never file-only `jest --listTests`) | `${relFile}::${suiteAndTestName}` | File-only `--listTests` output (misses intra-file test deletions!) |
| **`pytest-collect`** | `["pytest", "--collect-only", "-q", "-o", "addopts="]` | Lines containing `::` (`path/test_x.py::TestCls::test_fn`) | Summary/timing trailers (`"42 tests collected in 0.12s"`, blank/warning lines) |
| **`go-test-list`** | `["go", "test", "./...", "-list", "."]` | Identifier lines `^(?:Test|Benchmark|Fuzz|Example)\w+` prefixed by package | `^ok\s+`, `^\?\s+`, build/warning lines, elapsed timings |
| **`cargo-test-terse`** | `["cargo", "test", "--", "--list", "--format=terse"]` | Lines ending strictly in `: test$` (`module::test_name: test`) | `: benchmark$`, `"N tests, M benchmarks"` summary trailers |
| **`compile-red-ast-seed`** | Invoked when greenfield RED fails compilation before target prod module exists (`vitest` exit `1`, `pytest` exit `2`, `go` exit `1/2`, `cargo` exit `101`) | AST test-case extraction (`baselineSourceMode: "compile-red-ast"`) paired with `RedSnapshotLock`; on first compiling GREEN pass, promotes to `"runtime-collected"` iff `runtimeCollectedIds.size >= astSeedCount`! | Never records `0` baseline IDs and never blocks greenfield compile-RED TDD |

---

## 5. Pillar 5 (`P5`) — Risk-Adaptive `Verify-DAG v2` (`V0`–`V5`) & `P5` Non-Punishment Contracts

**Covers:** `REQ-34-020`..`REQ-34-024`, `REQ-34-032`, `REQ-34-041`..`REQ-34-042`, `REQ-34-044` · `AC-20`..`AC-24`, `AC-32`, `AC-41`..`AC-42`, `AC-44` · `SCENARIO-020`..`SCENARIO-024`, `SCENARIO-036`..`SCENARIO-037`, `SCENARIO-039` · Defects & Gaps `D-04b`, `D-14`, `D-25`, `D-39`..`D-42`, `D-44`, `ARCH-GAP-8`, `ARCH-GAP-10`, `ARCH-GAP-11`.

Stage 10 integrates directly with `v0.4.93`'s `src/stages/verify/{index,nodes,steps,evidence,boundary}.ts` (deleting dead `reviewLoopNode` at `src/stages/verify/steps.ts:463`, `reviewStageNode` at `src/stages/verify/steps.ts:529`, and `integrationLoopNode` at `src/stages/verify/nodes.ts:343`, `D-44`) backed by **13 cohesive modules** under `src/verification/` `[NEW]`: `sensors.ts` `[NEW]`, `proof.ts` `[NEW]`, `verify-profile.ts` `[NEW]`, `interrogate.ts` `[NEW]`, `diff-hygiene.ts` `[NEW]`, `mutation-gate.ts` `[NEW]`, `blind-holdout.ts` `[NEW]`, `statechart-gate.ts` `[NEW]`, `blast-radius-gate.ts` `[NEW]`, `parity-benchmark-gate.ts` `[NEW]`, `rubfake-sieve.ts` `[NEW]`, `anti-cheat-ast.ts` `[NEW]`, and `reachability-gate.ts` `[NEW]`.

### 5.1 Budget-Free `sensors.ts`, `VerificationProof` v2 & `P5` `CHECKER_DEGRADED` Non-Punishment (`src/verification/{sensors,proof}.ts` `[NEW]`)

```ts
// src/verification/sensors.ts [NEW]
import type { Node, StageContext } from "../types.ts";
import type { SensorGateId, SensorGateResult } from "../contracts/spec34-leaf-schemas.ts";

export type { SensorGateId, SensorGateResult };

export interface SensorTaskSpec<T = unknown> {
  readonly id: SensorGateId;
  readonly run: (ctx: StageContext) => Promise<SensorGateResult<T>>;
}

/**
 * Deterministic `kind: "sensor"` node wrapper (`D-04b`, `AC-20`, `SCENARIO-020`):
 * Bypasses `ctx.budget.check()` and `ctx.runCtx.llmBudget.canSpend()` completely so `buildGate`,
 * `preMergeBuild`, `cleanup`, `mergeVerify`, and `localCi` execute even when `LlmBudget.remaining() === 0`.
 */
export declare function sensorTask<T = unknown>(spec: SensorTaskSpec<T>): Node;
```

```ts
// src/verification/proof.ts [NEW]
import type {
  AntiCheatWitness,
  BlastRadiusWitness,
  BlindHoldoutWitness,
  ComplexityTier,
  DiffHygieneWitness,
  EntrypointReachabilityResult,
  EpistemicVerdict,
  MutationGateWitness,
  ParityBenchmarkWitness,
  ProofEquivalenceWitness,
  RiskTriggerId,
  SensorGateResult,
  StatechartWitness,
  UpstreamReplanTarget,
} from "../contracts/spec34-leaf-schemas.ts";

export type {
  EpistemicVerdict,
  ProofEquivalenceWitness,
  SensorGateResult,
};

export const MAX_PROBE_REFINEMENTS = 2 as const;

declare const verificationProofBrand: unique symbol;

export const PURE_DOC_PATH_ALLOWLIST: readonly RegExp[] = [
  /^docs\/(?:specifications|specs)\/.*\.md$/,
  /^CHANGELOG\.md$/,
  /^README\.md$/,
  /^\.super-dev\/invariants\.json$/, // Verified via normalizeInvariantsLedgerForFingerprint (`syncCommit: ""`) inside computeCodeAndBuildTreeFingerprint (`V-P2-05`)!
];

export const BUILD_AND_RUNTIME_INVALIDATION_PATHS: readonly RegExp[] = [
  /(?:^|\/)(?:package-lock\.json|pnpm-lock\.yaml|yarn\.lock|bun\.lockb?|Cargo\.lock|go\.sum|poetry\.lock|uv\.lock|Gemfile\.lock)$/,
  /(?:^|\/)(?:package\.json|Cargo\.toml|go\.mod|pyproject\.toml|requirements[^/]*\.txt|build\.gradle(?:\.kts)?|settings\.gradle(?:\.kts)?|Podfile(?:\.lock)?|pubspec\.(?:yaml|lock)|Makefile|CMakeLists\.txt)$/,
  /(?:^|\/)(?:tsconfig(?:\.[\w.-]+)?\.json|(?:vitest|jest|playwright|cypress|eslint)\.config\.[cm]?[jt]sx?|biome\.jsonc?|\.golangci\.ya?ml|pytest\.ini|tox\.ini|conftest\.py)$/,
  /(?:^|\/)(?:Dockerfile(?:\.[\w.-]+)?|Containerfile(?:\.[\w.-]+)?|(?:docker-)?compose(?:\.[\w.-]+)?\.ya?ml|\.dockerignore)$/,
  /(?:^|\/)(?:migrations|prisma|drizzle|db)\/|\.sql$/i,
  /^(?:src|lib|app|cmd|pkg|internal|test|tests|__tests__|agents|skills|\.pi\/skills)\//,
  /^\.super-dev\/(?!invariants\.json$)/,
];

export declare function computeFullPatchId(worktreePath: string, baseOid: string, headOid: string): string;
export declare function computeCodeAndBuildTreeFingerprint(worktreePath: string, headOid: string): string;
export declare function canReuseProof(
  proof: ProofEquivalenceWitness,
  candidateBaseOid: string,
  candidateHeadOid: string,
  opts: {
    readonly worktreePath: string;
    readonly branchTouchedFiles?: ReadonlySet<string>;
    readonly threeHopCallerFiles?: ReadonlySet<string>;
  },
): boolean;

export type ThreeWayFaultRoute =
  | {
      readonly faultKind: "implementation-fault";
      readonly targetFiles: readonly string[];
      readonly sanitizedFindings: readonly string[];
    }
  | {
      /** Tracked on dedicated `probeRefinementCount <= MAX_PROBE_REFINEMENTS = 2` (excluded from ConvergenceEngine `zero-diff-monologue`, `V-P1-11`)! */
      readonly faultKind: "probe-or-generator-defect";
      readonly defectiveProbeId: string;
      readonly reason: string;
    }
  | {
      readonly faultKind: "upstream-spec-fault";
      readonly ownerStage: UpstreamReplanTarget;
      readonly faultScope: "lane-local" | "foundation-spine";
      readonly reason: string;
    }
  | {
      readonly faultKind: "environment-infra-fault";
      readonly exitCode: 6 | 7;
      readonly reason: string;
    };

export interface VerificationProof extends ProofEquivalenceWitness {
  readonly [verificationProofBrand]: "VerificationProof";
  readonly baseOid: string;
  readonly headOid: string;
  readonly fullPatchId: string;
  readonly codeAndBuildTreeFingerprint: string;
  readonly tier: ComplexityTier;
  readonly activeRiskTriggers: readonly RiskTriggerId[];
  readonly verifiedAt: string;
  readonly degradedCheckers: ReadonlyArray<{ readonly gateId: string; readonly reason: string }>;
  readonly v0BuildAndHygiene: {
    readonly build: SensorGateResult & { readonly pass: true };
    readonly deliverables: SensorGateResult & { readonly pass: true };
    readonly diffHygiene: DiffHygieneWitness & { readonly pass: true };
    readonly antiCheatAst: AntiCheatWitness & { readonly pass: true };
  };
  readonly reachability: EntrypointReachabilityResult & { readonly pass: true };
  readonly v1MutationAndLock: MutationGateWitness;
  readonly v2aBlindHoldoutPbt: BlindHoldoutWitness;
  readonly v2bStatechart: StatechartWitness;
  readonly v2cBlastRadius: BlastRadiusWitness;
  readonly v2dParityAndBenchmark: ParityBenchmarkWitness;
  readonly v3RuntimeSurface:
    | {
        readonly status: "VERIFIED";
        readonly headOid: string;
        readonly executedJourneys: number;
        readonly persistenceReadBacks: number;
        /** `true` when `TestControlPlaneSpec.kind !== "not-applicable"`, `"NOT_APPLICABLE"` on pure libraries/stateless CLIs (`V-P1-14`)! */
        readonly prodControlPlane404Verified: true | "NOT_APPLICABLE";
        readonly evidencePaths: readonly string[];
      }
    | { readonly status: "NOT_APPLICABLE"; readonly reason: string };
  readonly v4FilteredReview: {
    readonly reviewVerdict: "Approved";
    readonly rawCandidateCount: number;
    readonly rubFakeDroppedCount: number;
    readonly interrogate: { readonly blockingCount: 0; readonly executedCommands: number };
  };
}

/**
 * `AGENTS.md` `P5` Checker-Failure Non-Punishment Rule (`V-P1-11`):
 * - Deterministic evidence gates (`V0` build/deliverables/diffHygiene/antiCheatAst, `V0.3` reachability,
 *   `V1.1` assertionMonotonicityPass, `V2c` blastRadius, `V3` runtime surface, and reproduced `V4` `/interrogate` failures)
 *   are **FAIL-CLOSED**: any `"NOT_VERIFIED"` or mismatched `headOid` causes `mintVerificationProof` to return `null`.
 * - Optional external/LLM checkers (`V1.2` Stryker/`mutmut`/`cargo-mutants`, `V2a` `blind-verifier` spawn/compile fault,
 *   `V2b` missing TLC/Apalache/Lean4 binary or unreplayable trace after `MAX_PROBE_REFINEMENTS = 2`, `V2d` noisy host profiler)
 *   degrade to `{ status: "CHECKER_DEGRADED", reason }` recorded in `degradedCheckers` + `events.jsonl` (`P10`) WITHOUT
 *   punishing valid production code!
 */
export declare function mintVerificationProof(
  worktreeHeadOid: string,
  candidate: Omit<VerificationProof, typeof verificationProofBrand>,
): VerificationProof | null;
```

- **Normalized `.super-dev/invariants.json` `[NEW]` Hashing in `computeCodeAndBuildTreeFingerprint` (`V-P2-05`):** When hashing `git ls-tree -r <headOid>`, `computeCodeAndBuildTreeFingerprint` excludes `docs/specifications/*.md`, `docs/specs/*.md`, `CHANGELOG.md`, and `README.md`, and hashes `.super-dev/invariants.json` `[NEW]` through `normalizeInvariantsLedgerForFingerprint` (`syncCommit: ""`). Any substantive edit or deletion of a `doNotRevert: true` rule alters `codeAndBuildTreeFingerprint` and invalidates `canReuseProof` Case A & Case B immediately!

### 5.2 Unified Review Triage, Allowlisted `shell: false` `/interrogate`, `verify-<app>` & Stage 10 Judge/HITL

1. **Unified Severity Triage & `ownerStage` Duty Normalization (`src/helpers.ts:402`, `src/review-findings.ts:348` — Fixes `D-14` residual, `D-39`, `AC-21`, `SCENARIO-021`):**
   - `triageReviewFindings` (`src/helpers.ts:402`) delegates directly to `reviewFindingHighSeverity(o)` (`src/review-findings.ts:49`).
   - `reviewFindingFingerprint` (`src/review-findings.ts:348`) normalizes `f.ownerStage ?? defaults.ownerStage` via `normalizeConvergenceStage` so omitted-`ownerStage` restatements match `src/convergence-ledger.ts:433-461` and never bypass reviewer convergence duty.
2. **Discriminated, Allowlisted `shell: false` `/interrogate` Runner (`src/verification/interrogate.ts` `[NEW]` — Fixes `V-P1-03`, `V-P1-12`, `AC-22`, `SCENARIO-022`):**

```ts
// src/verification/interrogate.ts [NEW]
import { Type, type Static } from "typebox";

export const InterrogateReproCommandFindingSchema = Type.Object({
  id: Type.String({ minLength: 1 }),
  severity: Type.Union([Type.Literal("critical"), Type.Literal("high"), Type.Literal("medium"), Type.Literal("low")]),
  title: Type.String({ minLength: 4 }),
  detail: Type.String({ minLength: 8 }),
  file: Type.String({ minLength: 1 }),
  line: Type.Optional(Type.Integer({ minimum: 1 })),
  proofKind: Type.Literal("repro-command"),
  /** Positive runner allowlist (`vitest`, `jest`, `pytest`, `go`, `cargo`, `npm`, `pnpm`, `node --test`) executed with `shell: false`! */
  reproArgv: Type.Array(Type.String({ minLength: 1 }), { minItems: 2 }),
  expectedFailureExitCode: Type.Integer({ minimum: 1 }),
  expectedFailureSubstring: Type.String({ minLength: 4 }), // Rejects vacuous `false` / syntax-error exit 1!
  recommendation: Type.String({ minLength: 8 }),
}, { additionalProperties: false });

export const InterrogateInvariantFindingSchema = Type.Object({
  id: Type.String({ minLength: 1 }),
  severity: Type.Union([Type.Literal("critical"), Type.Literal("high"), Type.Literal("medium"), Type.Literal("low")]),
  title: Type.String({ minLength: 4 }),
  detail: Type.String({ minLength: 8 }),
  file: Type.String({ minLength: 1 }),
  line: Type.Integer({ minimum: 1 }),
  proofKind: Type.Literal("byte-verified-invariant"),
  invariantQuote: Type.String({ minLength: 12, maxLength: 240 }),
  violatedSpecId: Type.String({ minLength: 4 }),
  recommendation: Type.String({ minLength: 8 }),
}, { additionalProperties: false });

export const InterrogateFindingSchema = Type.Union([
  InterrogateReproCommandFindingSchema,
  InterrogateInvariantFindingSchema,
]);
export type InterrogateFinding = Static<typeof InterrogateFindingSchema>;

export type VerifiedInterrogateFinding = InterrogateFinding & {
  readonly verifiedByHarness: boolean;
  readonly observedExitCode?: number;
  readonly observedOutputExcerpt?: string;
};

/**
 * Executes `reproArgv` inside a detached read-only scratch worktree with `spawnSync(reproArgv[0], reproArgv.slice(1), { shell: false })`,
 * validating `reproArgv` against `v0.4.93`'s positive project-runner allowlist and scrubbing secrets from `envOverrides` via
 * `sanitizeServiceEnv` (`src/stages/lifecycle.ts:176-189`, `V-P1-12`!). Requires BOTH `observedExitCode !== 0` AND
 * `observedOutput.includes(expectedFailureSubstring)` to retain `blocking: true`.
 */
export declare function verifyInterrogateFindings(
  worktreePath: string,
  findings: readonly InterrogateFinding[],
  envOverrides?: ReadonlyMap<string, string>,
): Promise<readonly VerifiedInterrogateFinding[]>;
```

3. **Repo-Local `verify-<app>` Profile & Polyglot `lifecycle.ts` (`src/verification/verify-profile.ts` `[NEW]`, `src/stages/lifecycle.ts:291-312,416-419`, `src/render/schemas.ts:444-456` — Fixes `D-41b`, `D-42`, `AC-23`, `SCENARIO-023`):**

```ts
// src/verification/verify-profile.ts [NEW]
import { Type, type Static } from "typebox";

export const VerifyProfileConfigSchema = Type.Object({
  appName: Type.String({ minLength: 1 }),
  launchCommand: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }),
  doctorUrlOrCommand: Type.String({ minLength: 1 }),
  driveJourneys: Type.Array(Type.String({ minLength: 1 }), { minItems: 1 }),
  secondViewReadBackRequired: Type.Boolean(),
  evidenceDir: Type.String({ minLength: 1 }),
}, { additionalProperties: false });
export type VerifyProfileConfig = Static<typeof VerifyProfileConfigSchema>;

export declare function loadOrDiscoverVerifyProfile(worktreePath: string, specDir: string): VerifyProfileConfig | null;
```

   - `detectServices` (`src/stages/lifecycle.ts:291-312`) adds Python (`pyproject.toml`/`manage.py`), Go (`go.mod` + `cmd/*/main.go`), and Rust (`Cargo.toml`), gating Node fallbacks (`npm start`, `node src/server.js` at `src/stages/lifecycle.ts:416-419`) on `existsSync(join(worktree, "package.json"))` while preserving `serviceCmdAllowed` (`:137-164`) and `sanitizeServiceEnv` (`:176-189`).
   - `ApiTestData` (`src/render/schemas.ts:444`) and `UiTestData` (`:450`) widen `cases`/`flows` to `Type.Union([Type.Number(), Type.String()])`, and unused `TEMPLATES_DIR` (`src/render/schemas.ts:464`) is removed.
4. **Live Stage 10 Judge & `config.escalation` Checkpoints (`src/stages/verify/{nodes,steps,evidence}.ts`, `src/extension/escalation.ts:184-216`, `src/escalation.ts` — Fixes `D-25`, `D-40` residual, `AC-24`, `SCENARIO-024`):**
   - `src/stages/verify/nodes.ts:65-67` clears stale `delete state.buildGate; delete state.integration;` at attempt start, executes `V0` build/hygiene *before* LLM reviewers, and invokes `runJudge` on `blocked-on-decisions` (`:172`) as well as content stagnation (`src/stages/verify/evidence.ts:504-543`).
   - `makeEscalate` (`src/extension/escalation.ts:188`) checks `getConfig().escalation === "interactive" && ctx?.hasUI === true`. Selecting `"Pause for manual revision"` writes `stateFileFor(specDir, ".pause-checkpoint.json")` and returns `StageOutcome` `{ status: "paused" }`, resumable via `/super-dev resume`.

### 5.3 `Verify-DAG v2` Gates: `diff-hygiene`, `mutation-gate`, Clean-Room `blind-holdout`, `statechart`, `blast-radius`, `parity-benchmark`, `rubfake-sieve`, `anti-cheat-ast` & `reachability-gate`

```ts
// src/verification/diff-hygiene.ts [NEW]
import type {
  DiffHygieneViolation,
  DiffHygieneWitness,
  RuleEnforcementTableFile,
} from "../contracts/spec34-leaf-schemas.ts";

export type { DiffHygieneViolation, DiffHygieneWitness };

/**
 * `0`-token AST/scanner check over added diff lines (`V-P2-09`, `AC-41`, `SCENARIO-036`):
 * - Blocks unauthorized `@ts-ignore`, `@ts-expect-error` (outside `.test-d.ts` / negative type tests),
 *   `eslint-disable`, `biome-ignore`, `# type: ignore`, `#[allow(...)]`, `nolint`, leftover `debugger` /
 *   `todo!()` / `unimplemented!()` / `NotImplementedError` stubs, and commented-out code blocks.
 * - Enforces `RuleEnforcementEntry.inlineExceptionPolicy.expiresOn >= currentUtcDate` (`expired-inline-exception` if past!).
 * - Explicitly PERMITS external-dependency/protocol/hardware workaround comments (`pstack` `comment-sicko.md:14-22`)
 *   and `AGENTS.md` `P8` loop-bound / `P10` honesty comments!
 */
export declare function auditDiffHygiene(
  worktreePath: string,
  baseOid: string,
  opts?: { readonly ruleTable?: RuleEnforcementTableFile; readonly currentUtcDate?: string },
): Promise<DiffHygieneWitness>;
```

```ts
// src/verification/mutation-gate.ts [NEW]
import type { MutationGateWitness } from "../contracts/spec34-leaf-schemas.ts";

export type { MutationGateWitness };

/**
 * `V1.1` + `V1.2` Diff-Hunk Mutation Adequacy (`V-P1-11`, `V-P2-07`, `AC-41`, `SCENARIO-036`):
 * - `V1.1` (`assertionMonotonicityPass`) is deterministic and fail-closed.
 * - `V1.2` toolchain grammar:
 *   - Stryker: passes `--mutate <file:L1-L2>` WITHOUT `--coverageAnalysis perTest` when `@stryker-mutator/vitest-runner` is active (unsupported on Vitest!).
 *   - `cargo-mutants`: `cargo mutants --in-diff <diffFile>`.
 *   - `mutmut`: inspects `pyproject.toml#[tool.mutmut]` / `mutmut --version` to branch between `mutmut` v2 (`--paths-to-mutate`) and `mutmut` v3 (`paths_to_mutate` config + `mutmut run`).
 *   - `P5` fallback: if the external mutation runner is uninstalled, crashes, or times out, falls back to `ast-fallback` or `{ status: "CHECKER_DEGRADED", assertionMonotonicityPass: true, reason }`.
 */
export declare function runDiffHunkMutationGate(
  worktreePath: string,
  baseOid: string,
  preVerifyHeadOid: string,
): Promise<{ readonly pass: true; readonly witness: MutationGateWitness } | { readonly pass: false; readonly errors: readonly string[] }>;
```

```ts
// src/verification/blind-holdout.ts [NEW]
import type { BlindHoldoutWitness, SanitizedHoldoutFailure } from "../contracts/spec34-leaf-schemas.ts";

export type { BlindHoldoutWitness, SanitizedHoldoutFailure };

/**
 * `V2a` Physical Clean-Room Blind Holdout & EARS-PBT Gate (`V-P1-11`, `V-P1-12`, `AC-41`, `SCENARIO-036`):
 * 1. Materializes an isolated physical clean-room directory `.super-dev/runs/<runId>/holdout-cleanroom/` [NEW]
 *    containing ONLY `spec-spine.json` [NEW] and AST-extracted exported type/function signature `.d.ts`/stub files
 *    (ZERO production implementation bodies and ZERO coder test files!).
 * 2. Spawns `agents/blind-verifier.md` [NEW] rooted strictly inside `holdout-cleanroom/` [NEW] (`realpathSync`-confined,
 *    with `"bash"` hard-blocked in `safety-guard.ts` so `cat`/`git show` cannot escape into `worktreePath`!).
 * 3. Executes the generated probes against `worktreePath` in an ephemeral runner slice, deletes ephemeral probe files immediately,
 *    and returns `SanitizedHoldoutFailure[]` (if `blind-verifier` fails to spawn or emits uncompilable probes against valid signatures
 *    after `MAX_PROBE_REFINEMENTS = 2`, degrades to `{ status: "CHECKER_DEGRADED", reason }` per `P5`).
 */
export declare function runBlindHoldoutAndPbtGate(
  worktreePath: string,
  runDir: string,
  pbtSeed: string,
): Promise<
  | { readonly pass: true; readonly witness: BlindHoldoutWitness }
  | { readonly pass: false; readonly failures: readonly SanitizedHoldoutFailure[] }
>;
```

```ts
// src/verification/statechart-gate.ts [NEW]
import type { StatechartWitness } from "../contracts/spec34-leaf-schemas.ts";

export type { StatechartWitness };

export const STATECHART_MAX_CHART_STATES = 500 as const;
export const STATECHART_MAX_TLC_DISTINCT_STATES = 100_000 as const;

/**
 * `V2b` `/statechart` Gate (`V-P1-11`, `V-P2-09`, `AC-42`, `SCENARIO-037`):
 * - Executes TLA+/TLC (`-workers 1 -fp 0 -lncheck final`) and Lean 4 (`lake setup-file` / `collectAxioms`) strictly inside
 *   an outside-worktree `os.tmpdir()` scratch copy so build/olean artifacts never dirty `worktreePath` (`pstack` `statechart/SKILL.md:39,86,127`).
 * - Enforces `STATECHART_MAX_CHART_STATES = 500` and `STATECHART_MAX_TLC_DISTINCT_STATES = 100_000` state-explosion peel-off caps.
 * - Degrades cleanly to `{ status: "CHECKER_DEGRADED", reason }` (`P5`) when Java/TLC/Apalache/Lean 4 is absent on the host.
 */
export declare function runStatechartAndStatefulModelGate(
  worktreePath: string,
  specDir: string,
): Promise<
  | { readonly pass: true; readonly witness: StatechartWitness }
  | { readonly pass: false; readonly replayableInRealCode: boolean; readonly summary: string }
>;
```

```ts
// src/verification/blast-radius-gate.ts [NEW]
import type { BlastRadiusWitness } from "../contracts/spec34-leaf-schemas.ts";

export type { BlastRadiusWitness };

export declare function runBlastRadiusSafetyGate(
  worktreePath: string,
  baseOid: string,
): Promise<{ readonly pass: true; readonly witness: BlastRadiusWitness } | { readonly pass: false; readonly errors: readonly string[] }>;
```

```ts
// src/verification/parity-benchmark-gate.ts [NEW]
import type {
  ParityBenchmarkWitness,
  ParityWitness,
  VisualParitySpec,
} from "../contracts/spec34-leaf-schemas.ts";

export type { ParityBenchmarkWitness, ParityWitness, VisualParitySpec };

export declare function runParityAndBenchmarkGates(
  worktreePath: string,
  preStageHeadOid: string,
  candidateHeadOid: string,
  activeTriggers: readonly ("R-PARITY" | "R-PERF")[],
  visualSpec?: Partial<VisualParitySpec>,
): Promise<
  | { readonly verdict: "VERIFIED"; readonly witness: ParityBenchmarkWitness }
  | { readonly verdict: "NOT_VERIFIED" | "CHECKER_DEGRADED"; readonly errors: readonly string[] }
>;
```

```ts
// src/verification/rubfake-sieve.ts [NEW]
import type { InterrogateFinding } from "./interrogate.ts";

export type RawReviewCandidate = InterrogateFinding & {
  readonly category:
    | "type-or-lint"
    | "style-nit"
    | "behavioral-bug"
    | "security-or-data-loss"
    | "concurrency-or-state"
    | "stub-or-missing-wiring";
};

export interface RubFakeSieveResult {
  readonly keptCandidates: readonly RawReviewCandidate[];
  readonly droppedCount: number;
  readonly droppedReasons: ReadonlyArray<{
    readonly id: string;
    readonly reason:
      | "missing-file"
      | "unmatched-byte-quote"
      | "already-covered-by-v0-sensor"
      | "out-of-blast-radius-round2"
      | "duplicate-root-cause"
      | "refuted-in-ledger";
  }>;
}

/**
 * `P2` Citation Grammar (`V-P2-07`): parses POSIX (`src/nodes.ts:42`, `src/nodes.ts:42-58`), Windows drive-letter
 * (`C:\repo\src\nodes.ts:42` — splitting on the LAST `:line(-endLine)?` suffix, never the drive colon!), and
 * GitHub `#L42-L58` anchors before verifying file existence and exact whitespace-normalized substring presence.
 */
export declare function applyRubFakeSieve(
  worktreePath: string,
  candidates: readonly RawReviewCandidate[],
  opts: {
    readonly attempt: number;
    readonly inScopeFiles: ReadonlySet<string>;
    readonly refutedFingerprints: ReadonlySet<string>;
  },
): RubFakeSieveResult;
```

```ts
// src/verification/anti-cheat-ast.ts [NEW]
import {
  AntiCheatRuleIdSchema,
  AntiCheatViolationSchema,
  type AntiCheatRuleId,
  type AntiCheatViolation,
  type AntiCheatWitness,
} from "../contracts/spec34-leaf-schemas.ts";
import type { RepoContextPack } from "../grounding/context-pack.ts";

export {
  AntiCheatRuleIdSchema,
  AntiCheatViolationSchema,
  type AntiCheatRuleId,
  type AntiCheatViolation,
  type AntiCheatWitness,
};

export declare function runAntiCheatAstGate(
  worktreePath: string,
  baseOid: string,
  contextPack: RepoContextPack,
): Promise<AntiCheatWitness>;
```

```ts
// src/verification/reachability-gate.ts [NEW]
import type {
  AppSurfaceKind,
  EntrypointReachabilityResult,
  FoundationSpine,
  ReachabilityEngineKind,
} from "../contracts/spec34-leaf-schemas.ts";
import type { RepoContextPack } from "../grounding/context-pack.ts";

export type { EntrypointReachabilityResult, ReachabilityEngineKind };

/**
 * `V0.3` `0`-token diff-ratcheted production-entrypoint reachability gate (`V-P2-07`, `P5`, `AC-44`, `SCENARIO-039`):
 * - Seeds reachable entrypoint roots with BOTH explicit entrypoints (`package.json#exports`/`bin`/`pi.extensions`,
 *   `cmd/<app>/main.go`, `src/main.rs`/`src/lib.rs`, `__init__.py`) AND file-routed framework convention globs
 *   (Next.js `app/<route>/{page,layout,route}.tsx`, SvelteKit `src/routes/<route>/+page.svelte`, Remix/Astro/Expo routes)
 *   PLUS `FoundationSpine.decouplingSeams[i].discoveryGlobs` (`import.meta.glob` / plugin registries) so `F0`-decoupled
 *   feature lanes are NEVER false-flagged as orphans!
 * - `P5` `ENOENT` fallback: if external `knip` / `dependency-cruiser` / `deadcode` is not installed, falls back
 *   automatically to built-in `"ast-import-bfs"` (never failing closed on missing optional CLI binaries).
 */
export declare function runEntrypointReachabilityGate(
  worktreePath: string,
  baseOid: string,
  contextPack: RepoContextPack,
  surfaces: readonly AppSurfaceKind[],
  foundationSpine?: FoundationSpine,
): Promise<EntrypointReachabilityResult>;
```

---

## 6. Pillar 6 (`P6`) — Polymorphic 5-Surface Proof-Carrying Local CI Engine (`src/ci/` `[NEW]`)

**Covers:** `REQ-34-025`..`REQ-34-027`, `REQ-34-032`..`REQ-34-033` · `AC-25`..`AC-27`, `AC-32`..`AC-33` · `SCENARIO-025`..`SCENARIO-026` · Gap `ARCH-GAP-6`, `RUL-34-02`.

All CI in Spec 34 executes **100% locally and hermetically on the developer host** prior to local branch merge/completion — zero target-repository `.github/workflows/` edits (`pi-super-dev` itself ships zero GitHub Actions) and zero remote CI or `gh pr` polling.

### 6.1 Polymorphic Domain Types, `LocalCiAdapter`, `LocalCiReadyProof` & Exit-Code ABI (`src/ci/types.ts` `[NEW]`)

```ts
// src/ci/types.ts [NEW]
import type { StageContext } from "../types.ts";
import {
  AppSurfaceKindSchema,
  type AppSurfaceKind,
  type ProofEquivalenceWitness,
} from "../contracts/spec34-leaf-schemas.ts";

export { AppSurfaceKindSchema, type AppSurfaceKind };

declare const localCiNamespaceBrand: unique symbol;
declare const localCiReadyProofBrand: unique symbol;

export type LocalCiNamespace = string & { readonly [localCiNamespaceBrand]: "LocalCiNamespace" };
export type NonEmpty<T> = readonly [T, ...T[]];

export type ContainerRuntimeKind =
  | "docker-compose"
  | "podman-compose-v2"
  | "podman-compose-py";

export const LOCAL_CI_EXIT_CODES = {
  LOCAL_CI_GREEN: 0,
  STACK_BOOT_OR_MIGRATION_FAILED: 2,
  E2E_OR_SIDE_EFFECT_FAILED: 3,
  STATIC_BUILD_OR_LOG_PANIC: 4,
  TIMEOUT: 5,
  PORT_OR_ISOLATION_CONFLICT: 6,
  RUNTIME_INFRA_UNAVAILABLE: 7,
  CLI_USAGE_ERROR: 64,
} as const;
export type LocalCiExitCode = (typeof LOCAL_CI_EXIT_CODES)[keyof typeof LOCAL_CI_EXIT_CODES];

export interface LocalCiAdapterPlan {
  readonly surface: AppSurfaceKind;
  readonly adapterId:
    | "WebComposeAdapter"
    | "MobileEmulatorAdapter"
    | "DesktopNativeAdapter"
    | "CliPtyAdapter"
    | "LibraryPackageAdapter";
  readonly subRoot: string;
  readonly bridgeToUpstreamPorts?: boolean;
}

export interface LocalCiAdapter {
  readonly adapterId: LocalCiAdapterPlan["adapterId"];
  readonly surface: AppSurfaceKind;
  preflight(ctx: StageContext): Promise<{ readonly ok: true } | { readonly ok: false; readonly exitCode: 6 | 7; readonly reason: string }>;
  compileAndUnit(ctx: StageContext): Promise<{ readonly pass: boolean; readonly durationMs: number; readonly errors: readonly string[] }>;
  bootAndDoctor(ctx: StageContext): Promise<
    | { readonly status: "VERIFIED"; readonly pass: true; readonly ownedHandles: NonEmpty<string>; readonly exposedUrls: Readonly<Record<string, string>>; readonly errors: readonly [] }
    | { readonly status: "NOT_APPLICABLE"; readonly pass: true; readonly reason: string; readonly ownedHandles: readonly []; readonly exposedUrls: Readonly<Record<string, string>>; readonly errors: readonly [] }
    | { readonly status: "FAILED"; readonly pass: false; readonly ownedHandles: readonly string[]; readonly exposedUrls: Readonly<Record<string, string>>; readonly errors: readonly string[] }
  >;
  driveAndAssert(ctx: StageContext): Promise<{ readonly pass: boolean; readonly executedJourneys: number; readonly evidencePaths: readonly string[]; readonly errors: readonly string[] }>;
  collectForensics(ctx: StageContext): Promise<{ readonly clean: boolean; readonly sanitizedExcerpt: string; readonly fatalCount: number }>;
  teardown(ctx: StageContext): Promise<{ readonly orphansRemaining: number }>;
}

export interface LocalCiReadyProof extends ProofEquivalenceWitness {
  readonly [localCiReadyProofBrand]: "LocalCiReadyProof";
  readonly baseOid: string;
  readonly headOid: string;
  readonly fullPatchId: string;
  readonly codeAndBuildTreeFingerprint: string;
  readonly surfaces: NonEmpty<AppSurfaceKind>;
  readonly namespace: LocalCiNamespace;
  readonly verifiedAt: string;
  readonly stages: {
    readonly lci1StaticBuildUnit: { readonly pass: true; readonly durationMs: number };
    /** Discriminated (`V-P1-14`): `LibraryPackageAdapter` & stateless `CliPtyAdapter` emit `{ status: "NOT_APPLICABLE", reason }` with 0 daemons! */
    readonly lci2BootMigrateDoctor:
      | { readonly status: "VERIFIED"; readonly healthy: true; readonly ownedHandles: NonEmpty<string> }
      | { readonly status: "NOT_APPLICABLE"; readonly reason: string };
    readonly lci3LiveIntegrationE2e: { readonly pass: true; readonly executedJourneys: number; readonly evidencePaths: readonly string[] };
    readonly lci4LogForensics: { readonly clean: true; readonly fatalCount: 0 };
  };
  readonly teardown: {
    readonly orphansRemaining: 0;
    readonly evidenceSurvivedOnDisk: true;
  };
}

export interface LocalCiNdjsonEvent {
  readonly schemaVersion: 1;
  readonly sequence: number;
  readonly observedAt: string;
  readonly namespace: LocalCiNamespace;
  readonly surface?: AppSurfaceKind;
  readonly stage: "PREFLIGHT" | "LCI-1" | "LCI-2" | "LCI-3" | "LCI-4" | "TEARDOWN";
  readonly event: "START" | "DOCTOR_OK" | "STEP_PASS" | "BLOCKER" | "COMPLETE" | "TIMEOUT";
  readonly exitCode?: LocalCiExitCode;
  readonly summary: string;
}
```

### 6.2 5-Surface Adapter Modules, `P2` Docker/Podman Grammar Table & Cross-OS Process/Port Helpers (`src/ci/{detect,web-compose-adapter,mobile-emulator-adapter,desktop-native-adapter,cli-and-library-adapters,local-ci}.ts` `[NEW]`)

```ts
// src/ci/detect.ts [NEW]
import type { LocalCiAdapterPlan } from "./types.ts";

export declare function detectAppSurfaces(repoRoot: string): readonly LocalCiAdapterPlan[];
```

```ts
// src/ci/web-compose-adapter.ts [NEW]
import type { ContainerRuntimeKind, LocalCiAdapter } from "./types.ts";

export interface ParsedContainerPortBinding {
  readonly projectNamespace: string;
  readonly containerId: string;
  readonly serviceName: string;
  readonly state: string;
  readonly hostPorts: readonly number[];
}

export declare function parseComposePsJsonOutput(
  runtime: ContainerRuntimeKind,
  rawStdout: string,
): readonly ParsedContainerPortBinding[];

export declare function parseComposePortOutput(rawStdout: string): number | null;
export declare function createWebComposeAdapter(subRoot: string): LocalCiAdapter;
```

```ts
// src/ci/mobile-emulator-adapter.ts [NEW]
import type { LocalCiAdapter } from "./types.ts";

export declare function createMobileEmulatorAdapter(subRoot: string, bridgeToUpstreamPorts?: boolean): LocalCiAdapter;
```

```ts
// src/ci/desktop-native-adapter.ts [NEW]
import type { LocalCiAdapter } from "./types.ts";

export declare function createDesktopNativeAdapter(subRoot: string, bridgeToUpstreamPorts?: boolean): LocalCiAdapter;
```

```ts
// src/ci/cli-and-library-adapters.ts [NEW]
import type { LocalCiAdapter } from "./types.ts";

export declare function createCliPtyAdapter(subRoot: string): LocalCiAdapter;
export declare function createLibraryPackageAdapter(subRoot: string): LocalCiAdapter;
```

```ts
// src/ci/local-ci.ts [NEW]
import type { StageContext } from "../types.ts";
import type { LocalCiExitCode, LocalCiReadyProof } from "./types.ts";

export interface LocalCiRunResult {
  readonly exitCode: LocalCiExitCode;
  readonly proof: LocalCiReadyProof | null;
  readonly errors: readonly string[];
}

export declare function runPolymorphicLocalCi(ctx: StageContext): Promise<LocalCiRunResult>;
```

- **Enumerated `P2` Container CLI Output Grammar (`parseComposePsJsonOutput` & `parseComposePortOutput`, `V-P2-07`) & Cross-OS Port/Process Ownership (`V-P2-08`):**

| Runtime / OS Helper | Command Output Shape | Deterministic Parser / OS Branch |
|---|---|---|
| **Docker Compose v2/v5 `ps --format json`** | **NDJSON** (one JSON object per line, or JSON array on older minor builds) | Parses both JSON array (`raw.trim().startsWith("[")`) and NDJSON lines; extracts `Project`, `Service`, `State`, and `Publishers[*].PublishedPort` |
| **Podman / `podman-compose` `ps --format json`** | **Single JSON Array** (`[{ Id, State, Labels, Ports }]`) | Reads `Labels["io.podman.compose.project"] ?? Labels["com.docker.compose.project"]`, `Labels["io.podman.compose.service"]`, and `Ports[*].host_port` |
| **`<provider> -p <ns> port <svc> <port>`** | Docker: `"127.0.0.1:55001"` or `":::55001"` (multi-line IPv4+IPv6); Podman: bare `"55001"` or `"0.0.0.0:55001"` | Splits lines, matches `/^(?:.+:)?(\d{2,5})$/` on the first IPv4/bare line, validates `1 <= port <= 65535` |
| **Host Port-to-PID Ownership (`Doctor`)** | `darwin`: `lsof -nP -iTCP:<port> -sTCP:LISTEN -Fp`; `linux`: `lsof` -> fallback `ss -tlnp`; `win32`: `netstat -ano -p TCP` | Verifies owning `pgid` (`ps -o pgid=` on POSIX) or owned child PID tree (`win32`) + `SUPERDEV_RUN_ID` handshake |
| **Process-Tree Teardown (`finally` + `OrphanReaper`)** | POSIX (`darwin`/`linux`): `detached: true` -> `process.kill(-pgid, "SIGTERM")` -> `SIGKILL`; `win32`: Windows Job Object / `taskkill /PID <ownedChildPid> /T /F` (never `/IM <name>`!) | Registers every spawned lease in `~/.super-dev/active-leases.json` `[NEW]` (`V-P1-10`, `V-P2-08`) before boot and removes on verified `0`-orphan exit |

---

## 7. Pillar 7 (`P7`) — Unified `ConvergenceEngine`, Folded `checkpoint-rollback.ts`, CAS Flight Recorder, `src/evolution/eval-layer/` & CLI Subcommands

**Covers:** `REQ-34-028`..`REQ-34-030`, `REQ-34-034`..`REQ-34-035`, `REQ-34-037`, `REQ-34-045`..`REQ-34-046` · `AC-28`..`AC-30`, `AC-34`..`AC-35`, `AC-37`, `AC-45`..`AC-46` · `SCENARIO-027`..`SCENARIO-030`, `SCENARIO-032`, `SCENARIO-040`..`SCENARIO-041` · Defects & Gaps `D-10`, `D-12`, `D-14`..`D-19`, `D-23`, `D-27b`, `D-43a`, `D-43b`, `GAP-8`, `ARCH-GAP-3`, `ARCH-GAP-5`, `ARCH-GAP-7`, `ARCH-GAP-12`, `RUL-34-06` (`D-21` and duplicate `updateStats()` in `src/render/reflection.ts:128-132` verified FIXED in `v0.4.93`).

### 7.1 Unified 5-Pattern `ConvergenceEngine`, Qwen3.8 Thinking-Starvation Guard & `P8` Composite Loop-Bound Matrix (`src/convergence/{premise-check,engine}.ts` `[NEW]`)

Replaces the divergent retry loops across `src/nodes.ts`, `src/stages/artifact-convergence/node.ts`, `src/stages/spec-convergence.ts`, and `src/stages/verify/nodes.ts`, composing cleanly atop `v0.4.93`'s `src/convergence-economy/` (`patch-mode.ts`, `rejection-memory.ts`, `finding-resolution-gate.ts`):

```ts
// src/convergence/premise-check.ts [NEW]
import type { UpstreamReplanTarget } from "../contracts/spec34-leaf-schemas.ts";

export interface PremiseCheckDecision {
  readonly sharedPremise: string;
  readonly faultOwner: "implementation" | "test-defect" | "environment" | "upstream-artifact" | "human";
  /** Unified onto `UpstreamReplanTarget` across both `PremiseCheckDecision` and `ThreeWayFaultRoute` (`V-P2-03`)! */
  readonly upstreamStage?: UpstreamReplanTarget;
  readonly dispatchFreshSubagent: true;
  readonly escalateModelTier: boolean;
  readonly evidence: ReadonlyArray<{ readonly file: string; readonly quote: string }>;
}

export declare function runPremiseCheck(opts: {
  readonly stageId: string;
  readonly failedSignatures: readonly string[];
  readonly worktreePath: string;
}): Promise<PremiseCheckDecision>;
```

```ts
// src/convergence/engine.ts [NEW]
import type { PremiseCheckDecision } from "./premise-check.ts";

export type { PremiseCheckDecision };

export type StuckPattern =
  | "exact-repeat"
  | "period-2-3-oscillation"
  | "zero-diff-monologue"
  | "exploration-sprawl"
  | "truncation-thrash";

export interface TurnTokenStarvationSample {
  readonly reasoningTokens: number;
  readonly outputTokens: number;
  readonly maxOutputTokens: number;
  readonly hadValidControlBlock: boolean;
}

export interface ThinkingStarvationMitigation {
  readonly starvedByReasoningBudget: boolean;
  readonly nextMaxOutputTokens: number;
  readonly clampedThinkingLevel?: "low" | "medium";
}

export declare function normalizeFailureSignature(rawText: string): string;
export declare function detectStuckPattern(
  signatureHistory: readonly string[],
  treeOidHistory: readonly string[],
  opts?: { readonly isProbeRefinementPass?: boolean },
): StuckPattern | null;

/**
 * Qwen3.8 / reasoning-model thinking-budget starvation guard (`V-P2-09`, `docs/requirement/sdlc/qwen3.8-27b-local-deployment.md:752-763`):
 * When `!hadValidControlBlock && reasoningTokens >= 0.8 * maxOutputTokens`, doubles `maxOutputTokens` up to model ceiling
 * and clamps `thinkingLevel` (`"high"` -> `"medium"` -> `"low"`) BEFORE counting the turn as a `"truncation-thrash"` strike!
 */
export declare function evaluateThinkingStarvation(sample: TurnTokenStarvationSample): ThinkingStarvationMitigation;
```

- **Binding `P8` Loop Termination Matrix & Composite `LlmBudget` Proof (`V-P1-11`):**

| Loop / Re-Entry Surface | Hard Constant Bound | Cycle / Monotonicity Invariant | Worst-Case Cap |
|---|---|---|---|
| **Tier Escalation (`escalateTier`)** | `MAX_TIER_PROMOTIONS = 2` | Strictly monotonic Lattice (`fast-fix -> lite-feature -> full-sdlc`) | `<= 2` promotions / run |
| **`S3.3` `SpinePatch` Repair** | `MAX_SPINE_PATCH_ATTEMPTS = 2` | Normalized finding-signature `Set` (`exact-repeat` abort on Strike 2) | `<= 2` delta retries |
| **Stage-9 `rebaselinePhaseIntegrityLock`** | `MAX_PHASE_REBASELINES = 2` | `seenBaselineDigests` SHA-256 history rejects `Test A -> Test B -> Test A`; inner `"tdd-reauthor"` bounded by `MAX_TDD_REAUTHOR_TRIES = 2` | `<= 2` rebaselines × `2` RED tries / slice |
| **Stage-10 `probe-or-generator-defect`** | `MAX_PROBE_REFINEMENTS = 2` | Separate checker-health counter excluded from `zero-diff-monologue`; on cap exhaustion degrades optional checker to `CHECKER_DEGRADED` (`P5`) | `<= 2` probe refinements / gate |
| **`MergeRefinery` Lane Re-Queue & `F0` Replan** | `MAX_REFINERY_ATTEMPTS_PER_LANE = 2`, `MAX_FOUNDATION_SPINE_REPLANS = 1` | Additive `F0_v2` commit when `landedFeatureIds.length > 0` (never rewinds landed lanes) | `<= 2` queue attempts / lane, `<= 1` `F0_v2` |
| **Global Outer `RunContext.llmBudget`** | `maxAgents` (default `80`, epic `160`) | Atomic `llmBudget.trySpend()` across ALL `kind === "agent"` calls; sensors run `0`-token via `sensorTask` | Hard global ceiling `<= maxAgents` |

### 7.2 4-State `GitCheckpointLedger` Folded Into `src/stages/checkpoint-rollback.ts` & Accurate Routing (`V-P2-01`, `V-P2-06`, `V-P2-08`, `V-P3-03`)

To prevent competing rollback state machines, Spec 34 folds cross-stage 4-state `GitCheckpointLedger` archival directly into `v0.4.93`'s `src/stages/checkpoint-rollback.ts:1-220` alongside intra-Stage-9 `rollbackConvergenceReentry`:

```ts
// src/stages/checkpoint-rollback.ts (Spec 34 cross-stage 4-state GitCheckpointLedger extension)
import type { CasBlobRef, FlightRecorderPrivacyConfig } from "../flight-recorder/cas-blob-store.ts";

export const MAX_UNTRACKED_FILE_BYTES = 32 * 1024 * 1024;     // 32 MiB per untracked file (`V-P2-06`)
export const MAX_UNTRACKED_ARCHIVE_BYTES = 128 * 1024 * 1024; // 128 MiB total `.untracked.tar.zst` cap (`V-P2-06`)

export interface StageGitCheckpoint {
  readonly stageId: string;
  readonly runId: string;
  readonly preStageHeadOid: string;
  readonly recordedAtEpochMs: number;
}

export interface ReplanWorktreeArchiveEntry {
  readonly replanRound: number;
  readonly fromHeadOid: string;
  readonly resetToHeadOid: string;
  readonly committedPatchRelPath: string;
  readonly stagedPatchRelPath: string;
  readonly unstagedPatchRelPath: string;
  readonly untrackedBundleRelPath: string;
  readonly patchRelPath: string;
  readonly skippedOversizedOrSymlinkPaths: readonly string[];
  readonly casBlobRefs: readonly CasBlobRef[];
  readonly archivedAtEpochMs: number;
}

export declare function recordStageCheckpoint(
  worktreePath: string,
  specDir: string,
  stageId: string,
  runId: string,
): StageGitCheckpoint;

export declare function rewindWorktreeToStageCheckpoint(opts: {
  readonly worktreePath: string;
  readonly specDir: string;
  readonly superDevDir: string;
  readonly stageId: string;
  readonly replanRound: number;
  readonly skipWorktree?: boolean;
  readonly privacyConfig?: Partial<FlightRecorderPrivacyConfig>;
  readonly envOverrides?: ReadonlyMap<string, string>;
}): ReplanWorktreeArchiveEntry;
```

- **Symlink/Tar-Slip Containment, Build-Cache Caps & Cross-OS `fsyncSync` (`V-P2-06`, `V-P2-08`, `AC-29`, `SCENARIO-028`):**
  1. When packing `git -c core.quotepath=false ls-files --others --exclude-standard -z` into `<specDir>/replan-archive/replan-<N>.untracked.tar.zst` `[NEW]`, `rewindWorktreeToStageCheckpoint` inspects every candidate via `lstatSync` (**skipping symlinks** whose target escapes `realpathSync(worktreePath)`, unignored build-cache directories `node_modules/`, `target/`, `.next/`, `dist/`, `build/`, `.gradle/`, and files `> MAX_UNTRACKED_FILE_BYTES = 32 MiB`, capping archive output at `MAX_UNTRACKED_ARCHIVE_BYTES = 128 MiB`), and enforces `realpathSync` target containment on unpack (preventing Tar-Slip).
  2. Flushes archive files via `fsyncSync(fileFd)` and wraps parent-directory `fsyncSync(dirFd)` in a `process.platform !== "win32"` best-effort `try/catch` (`V-P2-08` — avoiding `EPERM`/`EISDIR`/`EINVAL` on Windows NTFS & Linux CIFS/FUSE), snapshots non-empty patches into CAS via `putCasBlob`, and persists ledger rows via `stateFileFor(specDir, "checkpoint-ledger.jsonl")`.
- **Stage 9 Summary Guard, `RouteBackSignal` & `routing/walker.ts:159` Fix (`Fixes D-12, D-15 residual, D-17, D-23, V-P3-03 #2`):**
  1. `src/stages/implementation/stage.ts:1400` changes `if (ctx.budget.check())` to `if (!replanPending(state) && ctx.budget.check())` so `pipeline.implementation.summary` never executes when a replan is armed (`D-15` residual; note `D-21` `deterministicPhaseCommit` is already live at `src/stages/implementation/phase-status.ts:408-452`).
  2. `src/routing/walker.ts:159` replaces `join(specDir, ARTIFACT_REVISIONS_FILE)` with `stateFileFor(specDir, ARTIFACT_REVISIONS_FILE)` (`V-P3-03` #2), and `src/routing/walker.ts:276` + `src/stages/verify/evidence.ts:538` pass `ctx.runCtx.runId` instead of `specIdentifier` (`D-12`).
  3. `src/replan/owners.ts:68-74` handles explicit `"classify"` (-> `escalateTier`), `"assessment"`, `"prototype"`, and `"human"` in Rule 1, and `src/replan/replan.ts:269-274,511,560` bumps strictly `decision.owner` (`D-17`, `D-23`).

### 7.3 Govern Telemetry (`telemetry-guard.ts` `[NEW]`), `/correct` `RulePromoter`, `src/evolution/eval-layer/` Fold & `tsconfig.build.json` `[NEW]`

```ts
// src/child-guards/telemetry-guard.ts [NEW]
// Self-contained Pi child extension (ZERO repo-relative imports per tests/safety-guard.test.ts:19-20 jiti rule!).
import { appendFileSync } from "node:fs";

export interface ChildToolTelemetryEvent {
  readonly runId: string;
  readonly parentSpanId: string;
  readonly toolName: string;
  readonly startedAtEpochMs: number;
  readonly endedAtEpochMs: number;
  readonly exitCode: number | null;
}

export default function createChildTelemetryGuardExtension(): (pi: {
  on(event: string, handler: (ev: Record<string, unknown>) => void): void;
}) => void {
  return (pi) => {
    const sinkPath = process.env.SUPER_DEV_CHILD_SPAN_SINK_PATH;
    if (!sinkPath) return;
    pi.on("tool_execution_end", (ev) => {
      try {
        appendFileSync(sinkPath, `${JSON.stringify(ev)}\n`, { mode: 0o600 });
      } catch {
        // P10/INV-L1: telemetry capture never aborts child execution
      }
    });
  };
}
```

- **Live `v0.4.93` Backend Telemetry Wiring (`src/agents/delegation-backend.ts`, `src/agents/pi-agent-core-backend.ts`, `src/agents/agent-runtime/thinking.ts`, `src/workflow/usage-accounting.ts`, `src/workflow.ts`, `src/nodes.ts` — Fixes `V-P1-02`, `V-P1-04`, `D-27b`, `D-43b`):**
  - Hooks `appendSpanRecord` into `src/workflow.ts` (`workflow.run` / `stage.run`), `src/nodes.ts` (`gate.check`), `src/agents/delegation-backend.ts` + `src/child-guards/telemetry-guard.ts` `[NEW]` (injected via `subagentOnlyExtensions` in `src/agents/register-agents.ts:297-317`), and `src/agents/pi-agent-core-backend.ts`, integrating cleanly with `src/workflow/usage-accounting.ts` and `src/evolution/{sigma-bands,usage-report,tool-usage}.ts`.
  - `src/render/cleanup.ts:65-123` (`D-43b` residuals; duplicate `updateStats()` in `src/render/reflection.ts:128-132` was already removed in `Sweep-3 G10`): updates `updateStats(runDir: string)` to remove `entry.gate?.pass === false` retry undercounting (`src/render/cleanup.ts:90`), skip `"stage": "run"` summary rows, compute wall-clock `runEndedAt - runStartedAt`, and delegate `cleanupOldRuns()` (`src/render/cleanup.ts:21-58`) to `archiveAndPruneFlightRecorder`.

```ts
// src/lint/rule-promoter.ts [NEW]
import {
  EnforcerKindSchema,
  RuleEnforcementEntrySchema,
  type EnforcerKind,
  type RuleEnforcementEntry,
  type RuleEnforcementTableFile,
} from "../contracts/spec34-leaf-schemas.ts";

export {
  EnforcerKindSchema,
  RuleEnforcementEntrySchema,
  type EnforcerKind,
  type RuleEnforcementEntry,
  type RuleEnforcementTableFile,
};

export const RULE_TABLE_LOCK_FILENAME = ".rule-table.lock" as const;

/**
 * Acquires `{ pid, processStartEpochMs, ownerToken }` on `<worktree>/.super-dev/.rule-table.lock` [NEW] (`V-P1-09`),
 * rejects `enforcerKind: "prose"` whenever `hitCount >= 2 && mechanicallyEnforceable`, proves `verifiedOnPastMistake: true`,
 * updates `.super-dev/rule-table.json` [NEW], and prunes superseded entries from `~/.super-dev/projects/<repoSlug>/learned.json` [NEW]
 * and `~/.super-dev/global-learned.json` [NEW] (`V-P2-02`, wired into `src/render/reflection.ts`).
 */
export declare function promoteRecurringMistakeClass(opts: {
  readonly worktreePath: string;
  readonly superDevDir: string;
  readonly repoSlug: string;
  readonly candidate: Omit<RuleEnforcementEntry, "verifiedOnPastMistake">;
  readonly pastMistakeSnippet: string;
  readonly remediatedSnippet: string;
}): Promise<RuleEnforcementEntry>;
```

```ts
// src/evolution/eval-layer/ablation.ts [NEW]
export type ProseSentenceClass =
  | "restates-code-or-types"
  | "mechanically-enforceable"
  | "irreducible-judgment";

export type AblationCondition =
  | "Condition A"
  | "Condition B"
  | "Condition C";

export interface PreRegisteredPruneRule {
  readonly minMedianScoreDelta: number;
  readonly maxAllowedProbeRegressions: 0;
  readonly replicatesPerCondition: number;
}

export interface AblationScorecard {
  readonly preRegisteredRule: PreRegisteredPruneRule;
  readonly bytesBefore: number;
  readonly bytesAfter: number;
  readonly conditions: Record<AblationCondition, {
    readonly medianScore: number;
    readonly replicateSpread: readonly [number, number];
    readonly probePassRate: number;
    /** Intention-to-treat accounting (`V-P2-09`, `pstack` `eval.md:22`): crashed/timed-out replicates scored, never silently dropped! */
    readonly crashedOrTimedOutReplicates: number;
  }>;
  /** Cross-vendor judge output-length verbosity correlation (`V-P2-09`, `pstack` `eval.md:13`). */
  readonly judgeLengthCorrelation: number;
  readonly unopenedDocsAndSkills: readonly string[];
  readonly contaminationDefects: readonly string[];
  readonly prunedPaths: readonly string[];
}

export declare function classifyProseSentence(sentence: string): ProseSentenceClass;
export declare function runNoProseAblation(repoRoot: string, rule?: Partial<PreRegisteredPruneRule>): Promise<AblationScorecard>;
```

```ts
// src/evolution/eval-layer/postmortem-replay.ts [NEW]
export interface PostmortemReplayCaseResult {
  readonly fixtureId: string;
  readonly pass: boolean;
  readonly expectedOutcome: string;
  readonly observedOutcome: string;
}

/**
 * Folded into `v0.4.93`'s `src/evolution/eval-layer/` (`V-P2-01`, preserving `VERDICT_CLOSURE` in
 * `tests/eval-layer.test.ts:137-200` and `makeCanary` / `containsCanary` in `src/render/learned.ts:49-59`).
 * Replays deterministic postmortem traces from `src/evolution/eval-layer/fixtures/postmortems.json` [NEW] with `0` LLM calls.
 */
export declare function runPostmortemReplaySuite(fixturesPath?: string): Promise<readonly PostmortemReplayCaseResult[]>;
```

- **Valid `tsconfig.build.json` `[NEW]` Configuration (`V-P2-08`, `V-P3-01` — Zero `TS5096` Error):**
  Because `tsconfig.json:9,13` sets `"noEmit": true` and `"allowImportingTsExtensions": true`, `tsconfig.build.json` `[NEW]` overrides `"allowImportingTsExtensions": false` and enables `"rewriteRelativeImportExtensions": true` (`typescript: "^5.7.0"`), compiling `./src` cleanly into `./dist` via `npm run build` (`tsc -p tsconfig.build.json`):

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "rootDir": "./src",
    "outDir": "./dist",
    "noEmit": false,
    "declaration": true,
    "allowImportingTsExtensions": false,
    "rewriteRelativeImportExtensions": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["src/**/*.test.ts", "tests/**"]
}
```

### 7.4 Local-Only CAS `.zst` Flight Recorder, `DatabaseSync` Concurrency Contracts & Synchronous Operator CLI Subcommands (`src/flight-recorder/` `[NEW]`, `src/extension/tool-args.ts`)

#### 7.4.1 `0600` CAS `.zst` Blob Store (`src/flight-recorder/cas-blob-store.ts` `[NEW]` — Wave 1 Foundation, `V-P1-03`, `V-P1-09`, `V-P2-06`)

```ts
// src/flight-recorder/cas-blob-store.ts [NEW]
import { Type, type Static } from "typebox";
import { Value } from "typebox/value";

export const DEFAULT_CAPTURE_MODE = "full" as const;
export const MAX_INLINE_CAS_PAYLOAD_BYTES = 16 * 1024 * 1024; // 16 MiB cap (`8 MiB` head + `8 MiB` tail + `truncated: true`, `V-P2-06`)
export const CAS_UNREFERENCED_GRACE_MS = 10 * 60 * 1000;      // 10-minute `mtimeMs` grace window (`V-P1-09`)

/** Key-name filter for `.env` masking (`V-P2-06`, aligned with `src/stages/lifecycle.ts:169`): prevents masking `"1"` or `"3000"` from `DEBUG=1` / `PORT=3000`! */
export const SECRET_ENV_NAME_RE = /(?:SECRET|TOKEN|PASSWORD|PASSWD|API_KEY|PRIVATE_KEY|ACCESS_KEY|AUTH|CREDENTIAL|COOKIE|SESSION|WEBHOOK|SIGNING|DSN|DATABASE_URL|REDIS_URL)/i;

export const FlightRecorderCaptureModeSchema = Type.Union([
  Type.Literal("full"),
  Type.Literal("full-raw"),
  Type.Literal("metadata-only"),
], { default: DEFAULT_CAPTURE_MODE });
export type FlightRecorderCaptureMode = Static<typeof FlightRecorderCaptureModeSchema>;

export const FlightRecorderPrivacyConfigSchema = Type.Object({
  captureMode: Type.Union([
    Type.Literal("full"),
    Type.Literal("full-raw"),
    Type.Literal("metadata-only"),
  ], { default: DEFAULT_CAPTURE_MODE }),
  allowUnmaskedSecrets: Type.Optional(Type.Boolean({ default: false })),
  pinnedBlobRetentionDays: Type.Integer({ minimum: 1, default: 365 }),
}, { additionalProperties: false });
export type FlightRecorderPrivacyConfig = Static<typeof FlightRecorderPrivacyConfigSchema>;

export function resolveEffectiveCaptureMode(
  config?: Partial<FlightRecorderPrivacyConfig> | null,
): FlightRecorderCaptureMode {
  if (!config || !config.captureMode || !Value.Check(FlightRecorderCaptureModeSchema, config.captureMode)) {
    return DEFAULT_CAPTURE_MODE;
  }
  if (config.captureMode === "metadata-only") {
    return "metadata-only";
  }
  if (config.captureMode === "full-raw") {
    return config.allowUnmaskedSecrets === true ? "full-raw" : "full";
  }
  return "full";
}

export function setFlightRecorderCaptureMode(
  config: Partial<FlightRecorderPrivacyConfig> | null | undefined,
  mode: FlightRecorderCaptureMode,
  opts?: { allowUnmaskedSecrets?: boolean },
): FlightRecorderPrivacyConfig {
  const normalizedMode: FlightRecorderCaptureMode = Value.Check(FlightRecorderCaptureModeSchema, mode)
    ? mode
    : DEFAULT_CAPTURE_MODE;
  const pinnedBlobRetentionDays =
    typeof config?.pinnedBlobRetentionDays === "number" &&
    Number.isInteger(config.pinnedBlobRetentionDays) &&
    config.pinnedBlobRetentionDays >= 1
      ? config.pinnedBlobRetentionDays
      : 365;
  return {
    captureMode: normalizedMode,
    allowUnmaskedSecrets:
      normalizedMode === "full-raw"
        ? (opts?.allowUnmaskedSecrets ?? config?.allowUnmaskedSecrets ?? false)
        : false,
    pinnedBlobRetentionDays,
  };
}

export const CasBlobKindSchema = Type.Union([
  Type.Literal("prompt"),
  Type.Literal("turn-transcript"),
  Type.Literal("control-json"),
  Type.Literal("tool-args"),
  Type.Literal("tool-output"),
  Type.Literal("gate-output"),
  Type.Literal("rollback-git-diff"),
]);
export type CasBlobKind = Static<typeof CasBlobKindSchema>;

export interface CasBlobRef {
  readonly sha256: string;
  readonly kind: CasBlobKind;
  readonly blobRelPath: string | null;
  readonly rawBytes: number;
  readonly compressedBytes: number;
  readonly secretsRedacted: number;
  readonly truncated: boolean;
}

/**
 * Atomic, OOM-safe CAS writer (`V-P1-09`, `V-P2-06`):
 * - Caps inline synchronous payloads at `MAX_INLINE_CAS_PAYLOAD_BYTES = 16 MiB` (`8 MiB` head + `8 MiB` tail + `truncated: true`).
 * - Under `"full"`, masks credential regexes (`Authorization: Bearer/Basic`, PEM keys, `sk-*`, `ghp_*`, `github_pat_*`, `AIza*`, `xox[baprs]-*`)
 *   plus `envOverrides` entries where `SECRET_ENV_NAME_RE.test(key) || value.length >= 8` using literal `String.prototype.replaceAll`
 *   (NEVER unescaped `new RegExp(val)`!).
 * - Writes compressed bytes to `~/.super-dev/blobs/<aa>/.tmp-<uuid>.zst` (`0o600`) -> `fsyncSync` -> atomic `renameSync` to
 *   `~/.super-dev/blobs/<aa>/<sha256>.zst` [NEW], protected from concurrent GC before `ingestSpan` by `CAS_UNREFERENCED_GRACE_MS` (`10m`).
 */
export declare function putCasBlob(
  superDevDir: string,
  kind: CasBlobKind,
  payload: string | Buffer,
  opts?: {
    readonly privacyConfig?: Partial<FlightRecorderPrivacyConfig>;
    readonly envOverrides?: ReadonlyMap<string, string>;
  },
): CasBlobRef;

export declare function getCasBlob(superDevDir: string, sha256: string): Buffer | null;
```

#### 7.4.2 4-Layer OTel `SpanRecord` & `node:sqlite` `DatabaseSync` Index (`src/flight-recorder/{span-recorder,sqlite-index}.ts` `[NEW]`)

```ts
// src/flight-recorder/span-recorder.ts [NEW]
import { Type, type Static } from "typebox";

export const SpanKindSchema = Type.Union([
  Type.Literal("workflow.run"),
  Type.Literal("stage.run"),
  Type.Literal("agent.invoke"),
  Type.Literal("chat.turn"),
  Type.Literal("tool.execute"),
  Type.Literal("gate.check"),
  Type.Literal("context.condensation"),
]);
export type SpanKind = Static<typeof SpanKindSchema>;

export const SpanRecordSchema = Type.Object({
  schemaVersion: Type.Literal(1),
  spanId: Type.String({ minLength: 8 }),
  parentSpanId: Type.Optional(Type.String({ minLength: 8 })),
  runId: Type.String({ minLength: 8 }),
  kind: SpanKindSchema,
  startedAtEpochMs: Type.Integer({ minimum: 0 }),
  endedAtEpochMs: Type.Integer({ minimum: 0 }),
  durationMs: Type.Integer({ minimum: 0 }),
  stageId: Type.Optional(Type.String()),
  attempt: Type.Optional(Type.Integer({ minimum: 1 })),
  agent: Type.Optional(Type.String()),
  agentPromptSha256: Type.Optional(Type.String({ minLength: 64, maxLength: 64 })),
  configHash: Type.Optional(Type.String({ minLength: 16 })),
  provider: Type.Optional(Type.String()),
  model: Type.Optional(Type.String()),
  backend: Type.Optional(Type.Union([Type.Literal("pi-subagents"), Type.Literal("pi-agent-core")])),
  inferenceCalls: Type.Optional(Type.Integer({ minimum: 0 })),
  toolCalls: Type.Optional(Type.Integer({ minimum: 0 })),
  toolToInferenceRatio: Type.Optional(Type.Number({ minimum: 0 })),
  inputTokens: Type.Optional(Type.Integer({ minimum: 0 })),
  outputTokens: Type.Optional(Type.Integer({ minimum: 0 })),
  cacheReadTokens: Type.Optional(Type.Integer({ minimum: 0 })),
  cacheWriteTokens: Type.Optional(Type.Integer({ minimum: 0 })),
  reasoningTokens: Type.Optional(Type.Integer({ minimum: 0 })),
  ttftMs: Type.Optional(Type.Integer({ minimum: 0 })),
  toolName: Type.Optional(Type.String()),
  exitCode: Type.Optional(Type.Integer()),
  pass: Type.Optional(Type.Boolean()),
  promptBlobSha: Type.Optional(Type.String()),
  transcriptBlobSha: Type.Optional(Type.String()),
  controlBlobSha: Type.Optional(Type.String()),
  argsBlobSha: Type.Optional(Type.String()),
  outputBlobSha: Type.Optional(Type.String()),
  rolledBackDiffBlobSha: Type.Optional(Type.String()),
  errorSummary: Type.Optional(Type.String()),
}, { additionalProperties: false });
export type SpanRecord = Static<typeof SpanRecordSchema>;

export declare function appendSpanRecord(runDir: string, record: SpanRecord): void;
```

```ts
// src/flight-recorder/sqlite-index.ts [NEW]
import { DatabaseSync } from "node:sqlite";
import type { SpanRecord } from "./span-recorder.ts";

export const FLIGHT_RECORDER_LOCK_FILENAME = ".flight-recorder.lock" as const;
export const LEARNED_LOCK_FILENAME = ".learned.lock" as const;
export const SQLITE_BUSY_TIMEOUT_MS = 5_000 as const;

export const FLIGHT_RECORDER_SQLITE_TABLES = [
  "runs",
  "spans",
  "tool_calls",
  "gate_checks",
  "convergence_findings",
  "run_facets",
] as const;

export interface RunFacetRecord {
  readonly runId: string;
  readonly repoSlug: string;
  readonly scope: "repo" | "global";
  readonly agent: string;
  readonly stageId: string;
  readonly fingerprint: string;
  readonly facetKind: "misunderstood-contract" | "wrong-seam" | "gate-failure" | "loop-thrash" | "false-green-blocked";
  readonly summary: string;
  readonly hitCount: number;
}

export interface FlightRecorderSqliteIndex {
  /**
   * Opened via `new DatabaseSync(sqlitePath, { timeout: SQLITE_BUSY_TIMEOUT_MS })` (`V-P1-09`!):
   * Sets `PRAGMA journal_mode = WAL; PRAGMA busy_timeout = 5000; PRAGMA synchronous = NORMAL;` on normal writers
   * (`PRAGMA secure_delete = ON;` is scoped specifically to `purgeFlightRecorderData` before `DELETE` + `VACUUM`).
   */
  readonly db: DatabaseSync;
  readonly sqlitePath: string;
  ingestSpan(record: SpanRecord): void;
  upsertRunSummary(run: {
    readonly runId: string;
    readonly repoSlug: string;
    readonly repoRoot: string;
    readonly specId: string;
    readonly baseHeadSha: string;
    readonly endHeadSha: string;
    readonly version: string;
    readonly configHash: string;
    readonly status: string;
    readonly startedAtEpochMs: number;
    readonly endedAtEpochMs: number;
  }): void;
  recordConvergenceFinding(row: {
    readonly runId: string;
    readonly stageId: string;
    readonly round: number;
    readonly fingerprint: string;
    readonly blocking: boolean;
    readonly summary: string;
  }): void;
  upsertRunFacet(facet: RunFacetRecord): void;
  close(): void;
}

export declare function openFlightRecorderIndex(sqlitePath: string): FlightRecorderSqliteIndex;
export declare function closeAllInProcessFlightRecorderHandles(sqlitePath?: string): void;
```

#### 7.4.3 Tiered Retention, Pre-Purge Handle Close + `purgeFlightRecorderData` & `learned.json` Migration (`src/flight-recorder/retention-archiver.ts` `[NEW]`)

```ts
// src/flight-recorder/retention-archiver.ts [NEW]
import { Type, type Static } from "typebox";
import { Value } from "typebox/value";
import type { FLIGHT_RECORDER_SQLITE_TABLES, FlightRecorderSqliteIndex, RunFacetRecord } from "./sqlite-index.ts";

export interface RetentionPolicyConfig {
  readonly hotRetentionDays: number;
  readonly coldRetentionDays: number;
  readonly pinnedBlobRetentionDays: number;
  readonly maxColdArchiveBytes: number;
}

export interface RetentionSweepSummary {
  readonly archivedRunIds: readonly string[];
  readonly prunedUnpinnedBlobs: number;
  readonly expiredPinnedBlobsPruned: number;
  readonly activePinnedBlobCount: number;
  readonly routineSqliteRowsDeleted: 0;
}

export const FlightRecorderPurgeRequestSchema = Type.Union([
  Type.Object({ scope: Type.Literal("run"), runId: Type.String({ minLength: 1 }), includePinned: Type.Optional(Type.Boolean()) }, { additionalProperties: false }),
  Type.Object({ scope: Type.Literal("repo"), repoSlug: Type.String({ minLength: 1 }), olderThanDays: Type.Optional(Type.Number({ minimum: 0 })), includePinned: Type.Optional(Type.Boolean()) }, { additionalProperties: false }),
  Type.Object({ scope: Type.Literal("blob"), blobSha256: Type.String({ pattern: "^[0-9a-f]{64}$" }), includePinned: Type.Optional(Type.Boolean()) }, { additionalProperties: false }),
  Type.Object({ scope: Type.Literal("age"), olderThanDays: Type.Number({ minimum: 0 }), includePinned: Type.Optional(Type.Boolean()) }, { additionalProperties: false }),
  Type.Object({ scope: Type.Literal("all"), confirmPurgeAll: Type.Literal(true), includePinned: Type.Optional(Type.Boolean()) }, { additionalProperties: false }),
]);
export type FlightRecorderPurgeRequest = Static<typeof FlightRecorderPurgeRequestSchema>;
export type FlightRecorderPurgeScope = FlightRecorderPurgeRequest["scope"];

export class InvalidPurgeSelectorError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "InvalidPurgeSelectorError";
  }
}

export class PinnedBlobProtectedError extends Error {
  readonly blobSha256: string;
  constructor(blobSha256: string, message?: string) {
    super(message ?? `Pinned CAS blob ${blobSha256} is protected when includePinned === false`);
    this.name = "PinnedBlobProtectedError";
    this.blobSha256 = blobSha256;
  }
}

export function resolvePurgeIncludePinned(req: FlightRecorderPurgeRequest): boolean {
  if (!Value.Check(FlightRecorderPurgeRequestSchema, req)) {
    throw new InvalidPurgeSelectorError("Invalid FlightRecorderPurgeRequest selector");
  }
  if (req.includePinned !== undefined) return req.includePinned;
  switch (req.scope) {
    case "run":
      return true;
    case "repo":
      return req.olderThanDays === undefined;
    case "blob":
      return true;
    case "age":
      return false;
    case "all":
      return true;
  }
}

export interface FlightRecorderPurgeResult {
  readonly scope: FlightRecorderPurgeScope;
  readonly effectiveIncludePinned: boolean;
  readonly purgedRunIds: readonly string[];
  readonly unpinnedBlobShas: readonly string[];
  readonly nulledBlobReferenceCount: number;
  readonly unlinkedBlobCount: number;
  readonly removedOrRewrittenArchives: readonly string[];
  readonly deletedSqliteRowsByTable: Readonly<Record<(typeof FLIGHT_RECORDER_SQLITE_TABLES)[number] | "diagnostics_fts", number>>;
  readonly secureDeleteAndVacuumExecuted: true;
  readonly walBytesAfterPurge: number;
}

export declare function archiveAndPruneFlightRecorder(
  superDevDir: string,
  index: FlightRecorderSqliteIndex,
  policy?: Partial<RetentionPolicyConfig>,
  nowEpochMs?: number,
): RetentionSweepSummary;

/**
 * Zero-WAL-residue purge sequence (`V-P1-09`, `RUL-34-06`, `SCENARIO-040`):
 * 1. Acquires `{ pid, processStartEpochMs, ownerToken }` on `~/.super-dev/.flight-recorder.lock` [NEW] (bounded backoff; never stealing live same-PID sibling tokens!),
 *    closes all other in-process `DatabaseSync` handles (`closeAllInProcessFlightRecorderHandles`), and verifies zero active run reader leases BEFORE mutating rows!
 * 2. Executes `PRAGMA secure_delete = ON;`, deletes matching rows across `FLIGHT_RECORDER_SQLITE_TABLES` + `diagnostics_fts` `'rebuild'`,
 *    unlinks orphaned `.zst` blobs (respecting `CAS_UNREFERENCED_GRACE_MS` = `0` ONLY for blobs exclusively owned by purged runs), and rewrites `.flight.zst` [NEW] archives.
 * 3. Runs `PRAGMA wal_checkpoint(TRUNCATE); VACUUM; PRAGMA wal_checkpoint(TRUNCATE);` and asserts `walBytesAfterPurge === 0`.
 */
export declare function purgeFlightRecorderData(
  superDevDir: string,
  index: FlightRecorderSqliteIndex,
  req: FlightRecorderPurgeRequest,
  nowEpochMs?: number,
): Promise<FlightRecorderPurgeResult>;

/**
 * Standardizes learned storage on `~/.super-dev/projects/<repoSlug>/learned.json` [NEW] + `~/.super-dev/global-learned.json` [NEW] (`V-P2-02`):
 * Acquires `{ pid, processStartEpochMs, ownerToken }` on `~/.super-dev/.learned.lock` [NEW], performs a one-time idempotent import of legacy
 * `~/.super-dev/learned.md` if present, preserves `v0.3.90`'s `containsCanary` eval-contamination firewall (`src/render/learned.ts:49-59`),
 * validates `agent` against the `35` registered `agents/*.md` manifests, and escalates `hitCount >= 2` facets to `promoteRecurringMistakeClass`.
 */
export declare function syncPartitionedLearnedFacets(
  superDevDir: string,
  repoSlug: string,
  facets: readonly RunFacetRecord[],
): Promise<{ readonly repoLearnedPath: string; readonly globalLearnedPath: string; readonly escalatedToCorrect: readonly string[] }>;
```

#### 7.4.4 Binding `P3` Concurrency Failure-Path Matrix (`AGENTS.md:30-31`, `V-P1-09`, `V-P1-10`, `V-P2-05`)

| Concurrent Surface | Promise Rejection / `AbortSignal` Path | Shared-Resource Conflict & Lock Protocol | Loop / Wait Bound | Required Per-Cell Test Suite |
|---|---|---|---|---|
| **1. `FeatureDAG` Parallel Lanes (`F1..Fn`)** | Sibling failure does NOT abort healthy lanes; parent `AbortSignal` aborts all lane child `AbortController`s & releases `HostResourceGovernor` leases in `finally` | Disjoint `ownsFiles` (`G4`); `.super-dev/invariants.json` `[NEW]`, `features/*.md`, and `docs/specs/*.md` deferred strictly to single-writer `MergeRefinery`/`S6` | `maxParallelFeatureLanes <= 4`; leaf-only `agentSlots <= 6` | `tests/feature-dag-and-refinery.test.ts` `[NEW]` |
| **2. `MergeRefinery` Speculative Batch & Bisect** | `git merge-tree` exit `>= 2` aborts batch as infra error; exit `1` isolates conflicting lane without touching `epic/<epicId>` | Single-threaded drain queue per `epic/<epicId>`; `git commit-tree` probe OID before `canReuseProof` | `MAX_REFINERY_ATTEMPTS_PER_LANE = 2`; `MAX_FOUNDATION_SPINE_REPLANS = 1` (`F0_v2`) | `tests/feature-dag-and-refinery.test.ts` `[NEW]` |
| **3. `WaveScheduler` Parallel Sub-Worktrees** | Slice rejection aborts sibling wave slices via linked `AbortSignal`, unlocks/prunes detached sub-worktrees, and preserves `Wave N-1` `HEAD` | Disjoint `ownsFiles` + lockfile ban (`validateWaveDisjointness`); sub-worktrees registered in `~/.super-dev/active-leases.json` `[NEW]` | `Wave 0` single-threaded; `<= maxGlobalConcurrentAgents` | `tests/wave-scheduler.test.ts` `[NEW]` |
| **4. `DatabaseSync` (`index.sqlite`, `repo-map.sqlite`), CAS & File Locks** | `SQLITE_BUSY` waits natively up to `5,000ms` (`{ timeout: 5_000 }`); writer error logs `P10` warning without crashing pipeline (`INV-L1`) | `{ pid, processStartEpochMs, ownerToken: UUIDv4 }` on `.flight-recorder.lock`, `.learned.lock`, `.rule-table.lock` (never stealing same-PID live tokens!); CAS `.tmp-<uuid>.zst -> renameSync` + `10m` grace; pre-purge handle close before `wal_checkpoint(TRUNCATE)` | Lock backoff `<= 10_000ms` (`50ms..250ms` jitter); `busy_timeout = 5000` | `tests/flight-recorder-and-sqlite-index.test.ts` `[NEW]` |

#### 7.4.5 `/super-dev` Operator Subcommand Flag Grammars & Synchronous `0`-LLM Routing (`src/flight-recorder/inspect-and-harvest.ts` `[NEW]`, `src/extension/tool-args.ts`, `src/extension.ts` — Fixes `V-P1-06`, `V-P3-02`)

```ts
// src/flight-recorder/inspect-and-harvest.ts [NEW]
import type { FlightRecorderSqliteIndex } from "./sqlite-index.ts";

export interface RunInspectSummary {
  readonly runId: string;
  readonly repoSlug: string;
  readonly status: string;
  readonly totalSpans: number;
  readonly failedGates: readonly string[];
  readonly rolledBackDiffBlobShas: readonly string[];
}

export interface RepoInsightsReport {
  readonly repoSlug: string;
  readonly totalRuns: number;
  readonly stageP50P95Ms: Readonly<Record<string, { readonly p50Ms: number; readonly p95Ms: number }>>;
  readonly overallCacheHitRatio: number;
  readonly sigmaBandAnomalies: readonly string[]; // Reconciled with src/evolution/sigma-bands.ts (`V-P2-01`)
  readonly highLoopRatioSpans: ReadonlyArray<{ readonly runId: string; readonly spanId: string; readonly agent: string; readonly toolToInferenceRatio: number }>;
  readonly topRecurringFingerprints: ReadonlyArray<{ readonly fingerprint: string; readonly hits: number; readonly summary: string }>;
}

export interface HarvestedPostmortemFixture {
  readonly fixtureId: string;
  readonly harvestedFromRunId: string;
  readonly stageId: string;
  readonly failureKind: string;
  readonly pinnedBlobShas: readonly string[];
  readonly sanitizedGateOutput: string;
  readonly sanitizedRolledBackDiff: string;
  readonly convergenceFindings: readonly string[];
  readonly syntheticSkeletonScrubbed: boolean;
}

export class RefusedUnscrubbedRepoExport extends Error {
  readonly residualTokens: readonly string[];
  constructor(message: string, residualTokens: readonly string[] = []) {
    super(message);
    this.name = "RefusedUnscrubbedRepoExport";
    this.residualTokens = residualTokens;
  }
}

export interface HarvestEvalFixtureOptions {
  readonly repoSlug: string;
  /**
   * Defaults to repo-external `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` [NEW] (`0600`, outside git).
   * Exporting into tracked `"src/evolution/eval-layer/fixtures/postmortems.json"` [NEW] requires BOTH
   * `confirmSourceTreeExport: true` AND clean `scrubFixtureToSyntheticSkeleton` (`RefusedUnscrubbedRepoExport` otherwise)!
   */
  readonly targetFixturesPath?: string;
  readonly confirmSourceTreeExport?: boolean;
  readonly targetRepoSymbolsAndLiterals?: ReadonlySet<string>;
}

export declare function inspectRecordedRun(index: FlightRecorderSqliteIndex, runId?: string): RunInspectSummary | null;
export declare function queryRepoInsights(index: FlightRecorderSqliteIndex, repoSlug: string, searchQuery?: string): RepoInsightsReport;
export declare function scrubFixtureToSyntheticSkeleton(rawFixture: HarvestedPostmortemFixture, targetRepoSymbolsAndLiterals: ReadonlySet<string>): HarvestedPostmortemFixture;
export declare function harvestFailedRunToEvalFixture(superDevDir: string, index: FlightRecorderSqliteIndex, runId: string, opts: HarvestEvalFixtureOptions): HarvestedPostmortemFixture;
```

```ts
// src/extension/tool-args.ts (Spec 34 discriminated operator subcommand grammar — Fixes V-P1-06)
import type { FlightRecorderCaptureMode } from "../flight-recorder/cas-blob-store.ts";
import type { FlightRecorderPurgeRequest } from "../flight-recorder/retention-archiver.ts";

export type ParsedSuperDevCommand =
  | { readonly kind: "run-task"; readonly task: string }
  | { readonly kind: "resume"; readonly resumeSpecId?: string }
  | {
      readonly kind: "inspect";
      readonly runId?: string;
      readonly harvest: boolean;
      readonly exportSourceTree: boolean;
      readonly confirmSourceTreeExport: boolean;
    }
  | {
      readonly kind: "insights";
      readonly repoSlug?: string;
      readonly searchQuery?: string;
    }
  | {
      readonly kind: "logs-mode";
      readonly mode: FlightRecorderCaptureMode;
      readonly allowUnmaskedSecrets: boolean;
    }
  | {
      readonly kind: "logs-purge";
      readonly request: FlightRecorderPurgeRequest;
    }
  | {
      readonly kind: "eval-no-prose";
      readonly replicates?: number;
    }
  | {
      readonly kind: "cli-usage-error";
      readonly exitCode: 64;
      readonly message: string;
    };

export declare function parseSuperDevSubcommand(rawArgs: unknown): ParsedSuperDevCommand;
```

- **Complete `/super-dev` Operator CLI Grammar & Synchronous `0`-LLM Execution (`src/extension.ts:598-619`, `src/extension/tool-args.ts` — Fixes `V-P1-06`, `V-P3-02`):**
  Every operator subcommand below is parsed by `parseSuperDevSubcommand` BEFORE `pi.sendUserMessage(buildSuperDevToolInstruction(task))` and executed **synchronously / directly in `src/extension.ts` with `0` host-LLM calls** (malformed flags return `kind: "cli-usage-error"`, exit `64` — NEVER falling through to the LLM as a coding prompt!):
  1. **`/super-dev inspect [<runId>] [--harvest] [--export-source-tree --confirm-source-tree-export]`**: Calls `inspectRecordedRun` (defaulting `<runId>` to latest recorded run for the active repo) or `harvestFailedRunToEvalFixture` when `--harvest` is passed (writing to `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` `[NEW]` unless BOTH `--export-source-tree` and `--confirm-source-tree-export` are supplied for `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`).
  2. **`/super-dev insights [<repoSlug>] [--search <ftsQuery>]`**: Calls `queryRepoInsights` over `~/.super-dev/index.sqlite` `[NEW]` (`diagnostics_fts`) + `src/evolution/sigma-bands.ts` and prints stage `p50`/`p95`, KV-cache hit ratio, high-loop-ratio spans, and top recurring fingerprints.
  3. **`/super-dev logs mode <full|full-raw|metadata-only> [--allow-unmasked-secrets]`**: Calls `setFlightRecorderCaptureMode` and persists to `.super-dev/config.json` `[NEW]` or `~/.super-dev/config.json` (omitting `--allow-unmasked-secrets` on `full-raw` safely downgrades effective capture to `"full"`).
  4. **`/super-dev logs purge (--run <runId> | --repo <repoSlug> [--older-than-days <N>] | --blob <sha256> | --older-than-days <N> | --all --confirm) [--include-pinned|--no-include-pinned]`**: Maps 1:1 onto the 5-scope `FlightRecorderPurgeRequestSchema` and invokes `purgeFlightRecorderData`.
  5. **`/super-dev resume [<specId>]`**: Invokes the pipeline directly with `{ resume: true, resumeSpecId }` (restoring `.pause-checkpoint.json` / `.resume-cache.jsonl` without LLM re-interpretation).
  6. **`/super-dev eval no-prose [--replicates <N>]`** (paired with `package.json` `"eval:no-prose"` script, outside `0`-LLM `npm test`): Invokes `runNoProseAblation`.

---

## 8. Testing Strategy & Normative Traceability Matrix

### 8.1 Multi-Layer Testing Strategy

Every wave of Spec 34 enforces strict TDD RED-first verification across four deterministic test tiers (`npx tsc --noEmit`, `npx tsc -p tsconfig.build.json`, and `npm test` via Vitest with Node 22's `ExperimentalWarning: SQLite` line filtered in CLI stderr assertions per `V-P3-01` — zero live LLM or network dependencies):

1. **Unit & TypeBox Contract Suites:** Pin `StageOutcome<T>`, `spec34-leaf-schemas.ts` `[NEW]` (`0` internal imports), `CANONICAL_EMPTY_ARRAY_OK_KEYS`, `RunContext` isolation, `MacroStageId` / `RepoContextPack` / `SpecSpine` (`SpinePatchOperationSchema` + `AssertFullSpinePatchCoverage` + `ConflictingSpinePatchError` / `UnknownTargetIdError` + `MAX_SPINE_PATCH_ATTEMPTS = 2`) / `SpecArtifactBridge` (`hydratePipelineStateFromSpine` + `renderSpineViews`) / `PrefixCachePromptLayout` (`canonicalizeRunToolRegistry`, Layer-3 lessons, `pi-subagents` `READ_ONLY_TOOLS`), `BugfixPinSchema` & `QuickSpecSchema`, `repo-map.sqlite` `{ timeout: 5_000 }`, single-writer `invariants-ledger.ts` (`normalizeInvariantsLedgerForFingerprint`), `FeatureDAG` (`G1..G6`, `epic-dag.json`), deadlock-free `HostResourceGovernor` + `OrphanReaper` (`~/.super-dev/active-leases.json` `[NEW]`), discriminated `TestControlPlaneSpecSchema`, `PhaseIntegrityLock` (`verifyPhaseIntegrityPostTurn` + `MAX_PHASE_REBASELINES = 2` + `P2` shell & `parseCollectedTestIds` grammars), `Verify-DAG v2` (`P5` `CHECKER_DEGRADED` non-punishment), `local-ci` (`LOCAL_CI_EXIT_CODES` `{0, 2, 3, 4, 5, 6, 7, 64}`, `NOT_APPLICABLE` `lci2BootMigrateDoctor`, `P2` Docker-NDJSON vs Podman-JSON), and `FlightRecorder` (`16 MiB` CAS cap, `SECRET_ENV_NAME_RE` literal `replaceAll`, `{ pid, processStartEpochMs, ownerToken }` locks, pre-purge handle close + `walBytesAfterPurge === 0`, `ParsedSuperDevCommand`).
2. **Hermetic Git & Worktree Integration Suites:** Exercise real temporary `git init` + `git worktree add` repositories (`GIT_CONFIG_GLOBAL=/dev/null`, Git `>= 2.38`) verifying `HARNESS_FILE_ROLES` / `stateFileFor` / `.super-dev/runs/` git excludes, `source-read-only` pre-dirty byte restoration, `checkpoint-rollback.ts` 4-state archival (`lstatSync` symlink containment, `32/128 MiB` `.untracked.tar.zst` caps, `fsyncSync`, `putCasBlob`), `MergeRefinery` `git merge-tree --write-tree` (exit `1` vs `>= 2`) + `git commit-tree` + `canReuseProof` Case B + `F0_v2` additive spine replan, and `LocalCiReadyProof` Case A/B reuse.
3. **Repo Tripwire & Self-Hosting Invariant Suites:** Preserve and update all `9` `v0.4.93` tripwire suites (`tests/version.test.ts`, `tests/arch-doc.test.ts`, `tests/structure.test.ts`, `tests/harness-path-registry.test.ts`, `tests/state-root-s2.test.ts`, `tests/implementation-source-surface.test.ts`, `tests/register-agents.test.ts`, `tests/graph-edges.test.ts` + `tests/team-raci.test.ts`, and `tests/eval-layer.test.ts` + `tests/prompt-control-contracts.test.ts`) alongside `src/lint/harness-invariants.ts` `[NEW]`.
4. **Blinded Postmortem Replay, Trace-to-Eval Harvester & `/no-prose` Ablation (`src/evolution/eval-layer/`):** Replay anonymized postmortems in `src/evolution/eval-layer/postmortem-replay.ts` `[NEW]` (`src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]`), validate `harvestFailedRunToEvalFixture` (`RefusedUnscrubbedRepoExport`), `/correct` `promoteRecurringMistakeClass` (`src/lint/rule-promoter.ts` `[NEW]`), and `/no-prose` `AblationScorecard` (`crashedOrTimedOutReplicates`, `judgeLengthCorrelation` in `src/evolution/eval-layer/ablation.ts` `[NEW]`).

### 8.2 Complete Bidirectional Traceability Matrix (`AC-01`..`AC-46` ↔ `SCENARIO-001`..`SCENARIO-041` ↔ `Wave 0`..`Wave 4B`)

- **`acceptanceCriteriaRefs`:** `AC-01`, `AC-02`, `AC-03`, `AC-04`, `AC-05`, `AC-06`, `AC-07`, `AC-08`, `AC-09`, `AC-10`, `AC-11`, `AC-12`, `AC-13`, `AC-14`, `AC-15`, `AC-16`, `AC-17`, `AC-18`, `AC-19`, `AC-20`, `AC-21`, `AC-22`, `AC-23`, `AC-24`, `AC-25`, `AC-26`, `AC-27`, `AC-28`, `AC-29`, `AC-30`, `AC-31`, `AC-32`, `AC-33`, `AC-34`, `AC-35`, `AC-36`, `AC-37`, `AC-38`, `AC-39`, `AC-40`, `AC-41`, `AC-42`, `AC-43`, `AC-44`, `AC-45`, `AC-46`.
- **`scenarioRefs`:** `SCENARIO-001`, `SCENARIO-002`, `SCENARIO-003`, `SCENARIO-004`, `SCENARIO-005`, `SCENARIO-006`, `SCENARIO-007`, `SCENARIO-008`, `SCENARIO-009`, `SCENARIO-010`, `SCENARIO-011`, `SCENARIO-012`, `SCENARIO-013`, `SCENARIO-014`, `SCENARIO-015`, `SCENARIO-016`, `SCENARIO-017`, `SCENARIO-018`, `SCENARIO-019`, `SCENARIO-020`, `SCENARIO-021`, `SCENARIO-022`, `SCENARIO-023`, `SCENARIO-024`, `SCENARIO-025`, `SCENARIO-026`, `SCENARIO-027`, `SCENARIO-028`, `SCENARIO-029`, `SCENARIO-030`, `SCENARIO-031`, `SCENARIO-032`, `SCENARIO-033`, `SCENARIO-034`, `SCENARIO-035`, `SCENARIO-036`, `SCENARIO-037`, `SCENARIO-038`, `SCENARIO-039`, `SCENARIO-040`, `SCENARIO-041`.

| Requirement & AC | BDD Scenario(s) | Dossier Defects / Gaps | Primary Specification Section & Target Modules | Delivery Wave |
|---|---|---|---|---|
| `REQ-34-001` · `AC-01` | `SCENARIO-001` (`BDD-34-001`) | `D-01`, `D-13` (fixed) | §1.1 `src/extension/event-handlers.ts`, `src/extension/run-state.ts`, `src/agents/pi-agent-core-backend.ts` | `Wave 0` |
| `REQ-34-002` · `AC-02` | `SCENARIO-002` (`BDD-34-002`) | `D-04a` residual | §1.2 `src/contracts/stage-outcome.ts` `[NEW]`, `src/nodes.ts`, `src/render/render.ts` | `Wave 0` |
| `REQ-34-003` · `AC-03` | `SCENARIO-003` (`BDD-34-003`) | `D-03`, `D-26` | §1.4 `src/control.ts`, `src/replan/lead.ts` | `Wave 0` |
| `REQ-34-004` · `AC-04` | `SCENARIO-004` (`BDD-34-004`) | `D-02`, `D-05`, `D-06` | §1.2 `src/workflow/run-status.ts`, `src/workflow/agent-retry.ts`, `src/stages/artifact-convergence/{node,feedback}.ts`, `src/stages/spec-convergence.ts` | `Wave 0` |
| `REQ-34-005` · `AC-05` | `SCENARIO-005` (`BDD-34-005`) | `D-09`, `D-20` (`D-07`,`D-08` fixed) | §1.4 `src/harness-paths.ts`, `src/state/state-root.ts`, `src/setup/env-files.ts`, `src/runtime-state-git.ts`, `src/tracking.ts`, `tests/verification-fix-commit.test.ts` | `Wave 0` |
| `REQ-34-006` · `AC-06` | `SCENARIO-006` (`BDD-34-006`) | `D-11`, `D-16`, `D-22`, `D-24`, `D-27a`, `ARCH-GAP-2` | §1.1, §1.3, §1.4 `src/context/run-context.ts` `[NEW]`, `src/contracts/spec34-leaf-schemas.ts` `[NEW]`, `src/child-guards/safety-guard.ts`, `src/workflow/source-boundary.ts` | `Wave 1` |
| `REQ-34-007` · `AC-07` | `SCENARIO-007`, `SCENARIO-008` | `D-32`, `GAP-1` | §2.1, §2.2 `src/router/playbook-router.ts` `[NEW]`, `src/stages/setup.ts`, `src/agents/agent-runtime/runtime.ts` | `Wave 2A` |
| `REQ-34-008` · `AC-08` | `SCENARIO-007`, `SCENARIO-008` | `GAP-1`, `ARCH-GAP-1` | §2.1, §2.2, §2.3.1 `src/stages/index.ts`, `src/router/playbook-router.ts` `[NEW]`, `src/specs/spine-bridge.ts` `[NEW]` | `Wave 2A` |
| `REQ-34-009` · `AC-09` | `SCENARIO-009` (`BDD-34-009`) | `D-17` | §2.2 `src/router/playbook-router.ts` `[NEW]`, `src/stages/index.ts` | `Wave 2A` |
| `REQ-34-010` · `AC-10` | `SCENARIO-010` (`BDD-34-010`) | `D-30` | §2.2, §2.3.1 `src/setup/spec-identity.ts`, `src/specs/spine-bridge.ts` `[NEW]`, `src/stages/index.ts` | `Wave 2A` |
| `REQ-34-011` · `AC-11` | `SCENARIO-011` (`BDD-34-011`) | `D-33`, `GAP-3`, `GAP-4`, `GAP-6` | §2.3, §3.1 `src/grounding/context-pack.ts` `[NEW]`, `src/doc-validators.ts` | `Wave 2A` / `Wave 2B` |
| `REQ-34-012` · `AC-12` | `SCENARIO-012` (`BDD-34-012`) | `D-28`, `D-29` | §3.1 `src/render/knowledge.ts`, `src/prompts.ts`, `src/render/schemas.ts` | `Wave 2B` |
| `REQ-34-013` · `AC-13` | `SCENARIO-013` (`BDD-34-013`) | `GAP-7` | §3.2 `src/specs/delta-spec.ts` `[NEW]`, `docs/specs/` `[NEW]` | `Wave 2B` |
| `REQ-34-014` · `AC-14` | `SCENARIO-014` (`BDD-34-014`) | `GAP-2` | §3.2 `src/contracts/spec34-leaf-schemas.ts` `[NEW]`, `src/stages/artifact-convergence/node.ts` | `Wave 2B` |
| `REQ-34-015` · `AC-15` | `SCENARIO-015` (`BDD-34-015`) | `GAP-5` | §4.1 `src/stages/implementation/wave-scheduler.ts` `[NEW]`, `src/stages/implementation/phase-runner.ts` `[NEW]`, `src/stages/implementation/stage.ts` | `Wave 3` |
| `REQ-34-016` · `AC-16` | `SCENARIO-016` (`BDD-34-016`) | `D-41a`, `GAP-6`, `ARCH-GAP-4`, `HACK-01` | §4.2 `src/stages/implementation/brief-sharder.ts` `[NEW]`, `src/fence.ts`, `src/workflow/agent-call-assembly.ts`, `src/agents.ts` | `Wave 3` |
| `REQ-34-017` · `AC-17` | `SCENARIO-017` (`BDD-34-017`) | `D-38`, `HACK-04` | §4.3, §4.8 `src/stages/implementation/red-snapshot.ts`, `src/stages/implementation/phase-integrity-lock.ts` `[NEW]` | `Wave 3` |
| `REQ-34-018` · `AC-18` | `SCENARIO-018` (`BDD-34-018`) | `D-31`, `D-37` (`D-34..36` fixed), `HACK-03` | §4.4 `src/build-runner/gates/deliverable.ts`, `src/build-runner/gates/red-check.ts`, `src/build-runner/conventions.ts`, `src/setup/bootstrap.ts` | `Wave 3` |
| `REQ-34-019` · `AC-19` | `SCENARIO-019` (`BDD-34-019`) | `PROMPT-01`..`11`, `34 -> 35` agents | §4.5 `src/agents/register-agents.ts`, `src/stages/implementation/red-review-join.ts`, `agents/{red-test-reviewer,blind-verifier,interrogator,ci-doctor}.md` `[NEW]`, `src/prompts/{index,upstream,implementation,verification,ci}.ts` `[NEW]` | `Wave 3` |
| `REQ-34-020` · `AC-20` | `SCENARIO-020` (`BDD-34-020`) | `D-04b`, `D-44` | §5.1 `src/verification/sensors.ts` `[NEW]`, `src/verification/proof.ts` `[NEW]`, `src/nodes.ts`, `src/stages/verify/{nodes,steps}.ts` | `Wave 2B` / `Wave 4A` |
| `REQ-34-021` · `AC-21` | `SCENARIO-021` (`BDD-34-021`) | `D-14`, `D-39` | §5.2 `src/helpers.ts`, `src/review-findings.ts` | `Wave 4A` |
| `REQ-34-022` · `AC-22` | `SCENARIO-022` (`BDD-34-022`) | `HACK-02`, speculative review | §5.2 `src/verification/interrogate.ts` `[NEW]`, `agents/adversarial-reviewer.md` | `Wave 4A` |
| `REQ-34-023` · `AC-23` | `SCENARIO-023` (`BDD-34-023`) | `D-41b`, `D-42` | §5.2 `src/verification/verify-profile.ts` `[NEW]`, `src/stages/lifecycle.ts`, `src/render/schemas.ts` | `Wave 4A` |
| `REQ-34-024` · `AC-24` | `SCENARIO-024` (`BDD-34-024`) | `D-25`, `D-40` | §5.2 `src/stages/verify/{nodes,steps,evidence}.ts`, `src/extension/escalation.ts`, `src/escalation.ts` | `Wave 4A` |
| `REQ-34-025` · `AC-25` | `SCENARIO-025` (`BDD-34-025`) | `ARCH-GAP-6`, `GAP-7` | §6.1, §6.2 `src/ci/{types,detect,web-compose-adapter,mobile-emulator-adapter,desktop-native-adapter,cli-and-library-adapters}.ts` `[NEW]` | `Wave 2B` / `Wave 4B` |
| `REQ-34-026` · `AC-26` | `SCENARIO-025` (`BDD-34-025`) | `ARCH-GAP-6` | §6.1, §6.2 `src/ci/{types,web-compose-adapter,mobile-emulator-adapter,desktop-native-adapter,local-ci}.ts` `[NEW]` | `Wave 4B` |
| `REQ-34-027` · `AC-27` | `SCENARIO-026` (`BDD-34-026`) | `ARCH-GAP-6` | §6.2 `src/ci/local-ci.ts` `[NEW]`, `src/dag/orphan-reaper.ts` `[NEW]`, `src/stages/writers.ts` | `Wave 4B` |
| `REQ-34-028` · `AC-28` | `SCENARIO-027` (`BDD-34-027`) | `D-18`, `D-19`, `GAP-8` | §7.1 `src/convergence/premise-check.ts` `[NEW]`, `src/convergence/engine.ts` `[NEW]` | `Wave 1` |
| `REQ-34-029` · `AC-29` | `SCENARIO-028` (`BDD-34-028`) | `D-10`, `D-12`, `D-15`, `D-17`, `D-23` (`D-21` fixed), `ARCH-GAP-3` | §7.2 `src/stages/checkpoint-rollback.ts`, `src/routing/walker.ts`, `src/replan/{replan,owners}.ts`, `src/stages/implementation/stage.ts` | `Wave 1` |
| `REQ-34-030` · `AC-30` | `SCENARIO-029`, `SCENARIO-030` | `D-27b`, `D-43a`, `D-43b`, `ARCH-GAP-5` | §7.3 `src/render/{cleanup,reflection,learned}.ts`, `src/evolution/eval-layer/postmortem-replay.ts` `[NEW]` | `Wave 4B` |
| `REQ-34-031` · `AC-31` | `SCENARIO-007` (`BDD-34-007`) | `GAP-1` | §2.2 `fast-fix` `<= 5` pre-verify calls | `Wave 2A` |
| `REQ-34-032` · `AC-32` | `SCENARIO-002`, `SCENARIO-017`, `SCENARIO-020`, `SCENARIO-022`, `SCENARIO-025`, `SCENARIO-031`, `SCENARIO-036`, `SCENARIO-037`, `SCENARIO-038`, `SCENARIO-039` | `HACK-02`..`04`, `ARCH-GAP-7`, `ARCH-GAP-10`, `ARCH-GAP-11` | §1.2, §4.3, §4.6, §4.8, §5.1, §5.2, §5.3, §6.1 deterministic re-derivation, anti-cheat AST, reachability & `P5` non-punishment | `Wave 0`–`4B` |
| `REQ-34-033` · `AC-33` | `SCENARIO-006`, `SCENARIO-016`, `SCENARIO-026`, `SCENARIO-036`, `SCENARIO-038` | `D-11`, `D-22`, `D-41a`, `ARCH-GAP-10`, `ARCH-GAP-11` | §1.4, §4.2, §4.8, §5.3, §6.2 `<untrusted-context>`, `realpathSync`, `verifyPhaseIntegrityPostTurn`, `holdout-cleanroom/` `[NEW]`, `-pgid`/Job Object | `Wave 1`–`4B` |
| `REQ-34-034` · `AC-34` | `SCENARIO-005`, `SCENARIO-006`, `SCENARIO-030` | `ARCH-GAP-2`, `TS5096` build | §1.1, §4.1, §5.1, §7.3 `59` `[NEW]` single-responsibility modules + `tsconfig.build.json` `[NEW]` | `Wave 0`–`4B` |
| `REQ-34-035` · `AC-35` | `SCENARIO-030` (`BDD-34-030`) | SemVer `0.4.94..0.5.1` & arch sync | §7.3 `src/version.ts`, `package.json`, `package-lock.json`, `tests/version.test.ts`, `docs/ARCHITECTURE.md` | `Wave 0`–`4B` |
| `REQ-34-036` · `AC-36` | `SCENARIO-031` (`BDD-34-031`) | `ARCH-GAP-7`, `D-01`..`D-44` | §4.6 `src/stages/implementation/lint-synthesizer.ts` `[NEW]`, `src/lint/harness-invariants.ts` `[NEW]` | `Wave 3` |
| `REQ-34-037` · `AC-37` | `SCENARIO-032` (`BDD-34-032`) | `ARCH-GAP-7`, `D-43a` | §7.3 `src/lint/rule-promoter.ts` `[NEW]`, `.super-dev/rule-table.json` `[NEW]`, `src/evolution/eval-layer/ablation.ts` `[NEW]` | `Wave 4B` |
| `REQ-34-038` · `AC-38` | `SCENARIO-033` (`BDD-34-033`) | `ARCH-GAP-8`, `GAP-1`..`4` | §2.3 `src/grounding/context-pack.ts` `[NEW]`, `src/specs/spec-spine.ts` `[NEW]`, `src/specs/spine-bridge.ts` `[NEW]`, `src/prompts/cache-layout.ts` `[NEW]` | `Wave 2A` |
| `REQ-34-039` · `AC-39` | `SCENARIO-034` (`BDD-34-034`) | `ARCH-GAP-9`, `GAP-5` | §2.4 `src/dag/{feature-dag,resource-governor,orphan-reaper,merge-refinery}.ts` `[NEW]` | `Wave 2B` |
| `REQ-34-040` · `AC-40` | `SCENARIO-035` (`BDD-34-035`) | `ARCH-GAP-10` | §4.7 `src/dft/contracts.ts` `[NEW]`, `agents/red-test-reviewer.md` `[NEW]` | `Wave 3` |
| `REQ-34-041` · `AC-41` | `SCENARIO-036` (`BDD-34-036`) | `ARCH-GAP-8`, `ARCH-GAP-10`, `HACK-04` | §5.3 `src/verification/{diff-hygiene,mutation-gate,blind-holdout}.ts` `[NEW]` | `Wave 4A` |
| `REQ-34-042` · `AC-42` | `SCENARIO-037` (`BDD-34-037`) | `ARCH-GAP-10` | §5.1, §5.3 `src/verification/{statechart-gate,blast-radius-gate,parity-benchmark-gate,rubfake-sieve,proof}.ts` `[NEW]` | `Wave 2B` / `Wave 4A` |
| `REQ-34-043` · `AC-43` | `SCENARIO-038` (`BDD-34-038`) | `ARCH-GAP-11`, `HACK-04` | §4.8 `src/stages/implementation/phase-integrity-lock.ts` `[NEW]`, `src/child-guards/safety-guard.ts` | `Wave 3` |
| `REQ-34-044` · `AC-44` | `SCENARIO-039` (`BDD-34-039`) | `ARCH-GAP-11` | §5.1, §5.3 `src/verification/{anti-cheat-ast,reachability-gate,proof}.ts` `[NEW]` | `Wave 2B` / `Wave 4A` |
| `REQ-34-045` · `AC-45` | `SCENARIO-040` (`BDD-34-040`) | `ARCH-GAP-12`, `RUL-34-06` | §7.3, §7.4 `src/flight-recorder/{cas-blob-store,span-recorder,sqlite-index,retention-archiver,inspect-and-harvest}.ts` `[NEW]`, `src/child-guards/telemetry-guard.ts` `[NEW]`, `src/extension/tool-args.ts`, `src/evolution/eval-layer/fixtures/postmortems.json` `[NEW]` | `Wave 1` / `Wave 4B` |
| `REQ-34-046` · `AC-46` | `SCENARIO-041` (`BDD-34-041`) | `ARCH-GAP-12` | §3.3, §7.4.3 `src/continuity/{repo-map-cache,invariants-ledger,feature-map-upkeep}.ts` `[NEW]`, `.super-dev/invariants.json` `[NEW]` | `Wave 2A` |
