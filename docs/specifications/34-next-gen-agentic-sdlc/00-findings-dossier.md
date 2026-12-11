# Findings Dossier — Master Empirical Telemetry, `v0.4.93` Reconciled 44-Bug Source Audit & SDLC Gap Analysis (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `00-findings-dossier.md`
- **Date:** `2026-12-11`
- **Audited Repository Baseline:** `v0.4.93` (`src/version.ts:12,24`, `origin/main` commit `75bd54e` / Spec-34 branch commit `e53d57b`: `194` non-test `src/**/*.ts` modules + `16` colocated `src/**/*.test.ts` suites, `293` `tests/**/*.test.ts` suites = `309` total `.test.ts` suites, `34` top-level `agents/*.md` manifests [`31` registered + `3` dead unregistered] + `5` `agents/lang/*.md` overlays)
- **Audited Production Telemetry Root:** `~/.super-dev/` (`48` cumulative runs, `1,009` stage executions, `11` scored post-run reflection lessons, and `2` full unpruned `v0.4.93` forensic run/state bundles)
- **Verification Status:** 100% ground-truth verified line-by-line (`P11`) against repository `HEAD` (`v0.4.93`, `75bd54e` / `e53d57b`) and `~/.super-dev/` artifacts

---

## Executive Summary

This dossier consolidates three independent audit tracks—**(1)** a line-by-line runtime, orchestration, graph, routing, replan, child-guard, and delegation/agent-core backend audit; **(2)** an end-to-end stage, gate, convergence, schema, and `agents/*.md` prompt audit; and **(3)** a forensic production-log audit of `~/.super-dev/`—reconciled against **`HEAD` `v0.4.93`** (`75bd54e` / `e53d57b`) so every `file:line` anchor, upstream `v0.3.x..v0.4.93` fix, shifted residual, and newly surfaced `v0.4.93` defect is accounted for accurately.

Across **48 real-world `/super-dev` runs** recorded in `~/.super-dev/stats.json`, the architecture suffers a **77.1% end-to-end non-completion rate** (`37/48` runs never reach `docs` / `cleanup` / `preMergeBuild`), **51.1% pre-code attrition** (`24/47` started runs die inside upstream markdown ceremony before reaching Stage 9 `implementation`), and an **82.55-minute average run duration** (`84.28` minutes average inside Stage 9, with individual Go/polyglot runs stalling for **60.5 to 239.4 minutes** while completing **0 phases**).

Cross-referencing production failures with `src/` (`194` non-test `.ts` modules), `agents/` (`34` manifests + `5` language overlays), and `tests/` (`309` `.test.ts` suites) at `HEAD` (`v0.4.93`) yields:
1. **Baseline Build & Test Defects:** `npx tsc --noEmit` passes (`0` errors), but `tsconfig.json:6,9,13` pairs `"outDir": "./dist"` with `"noEmit": true` and `"allowImportingTsExtensions": true`, turning `npm run build` (`"tsc"` in `package.json:35`) into a silent zero-file no-op (and causing naive `noEmit: false` overrides without `"allowImportingTsExtensions": false, "rewriteRelativeImportExtensions": true` to fail with `TS5096`). `npm test` (`vitest run`) **fails** `1/309` test suites (`308/309` passing): `tests/verification-fix-commit.test.ts:89-109` throws `ENOENT` at line `100` under `GIT_CONFIG_GLOBAL=/dev/null` (`D-09`).
2. **44 Canonical Verified Code Defect Families (`D-01` .. `D-44`, `48` Traceability Slices Reconciled Against `v0.4.93`):** Deduplicated from `54` raw audit findings across `9` Critical, `18` High, `13` Medium, and `4` Low families. Line-by-line verification against `v0.4.93` establishes exact slice states:
   - **`9` Slices Fixed Upstream in `v0.3.x..v0.4.93`:** `D-07`, `D-08`, `D-13`, `D-16` (zero-caller half at `src/pipeline.ts:21`), `D-21`, `D-34`, `D-35`, `D-36`, and `D-44` (duplicate `testFailureCount` consolidated in `src/stages/verify/evidence.ts:298`) — retained in the ledger for historical telemetry traceability and regression pinning, never redundantly re-implemented.
   - **`14` Partial / Shifted Slices With Verified Live Residuals in `v0.4.93`:** `D-03`, `D-04a`, `D-10`, `D-11`, `D-14`, `D-15`, `D-17`, `D-18`, `D-26`, `D-27b`, `D-31`, `D-32`, `D-38`, `D-40`, `D-41a`, `D-42`, `D-43b` (plus the singleton/dead-export halves of `D-16` and `D-44`).
   - **`25` Unmitigated Live Slices in `v0.4.93` (Including `2` Newly Discovered `v0.4.93` Bugs via `P11` Reads):** Including `D-01`, `D-02`, `D-04b`, `D-05`, `D-06` (**plus new `v0.4.93` bug at `src/stages/artifact-convergence/node.ts:271`** where a duplicate `...prior.findings.map((f) => f.id)` spread re-injects filtered `*-agent-failed` IDs), `D-09`, `D-12`, `D-19`, `D-20`, `D-22`, `D-23` (**plus new `v0.4.93` bug at `src/routing/walker.ts:159`** where `join(specDir, ARTIFACT_REVISIONS_FILE)` bypasses `stateFileFor`), `D-24`, `D-25`, `D-27a`, `D-28`, `D-29`, `D-30`, `D-33`, `D-37`, `D-39`, `D-41b`, and `D-43a`.
3. **8 End-to-End SDLC Process & Loop Gaps (`GAP-1` .. `GAP-8`) + 12 Runtime Architectural Deficiencies (`ARCH-GAP-1` .. `ARCH-GAP-12`):** Zero complexity tiering (`src/stages/writers.ts:398-458`), inverted research-before-grounding stage order (`src/stages/index.ts:163-229`), dead inter-stage `.knowledge.json` / `design.docPath` / `debug.rootCause` edges (`src/prompts.ts:307-357`, `src/render/knowledge.ts:95-115`), serial monolith phase execution (`src/stages/implementation/stage.ts:1-1416`), diverging convergence state machines across `src/stages/artifact-convergence/node.ts`, `src/stages/spec-convergence.ts`, and `src/stages/verify/nodes.ts`, absence of polymorphic 5-surface hermetic `local-ci` (`src/stages/lifecycle.ts:291-425`), prose-only rule accumulation (`src/prompts.ts`, `agents/*.md`, `src/render/learned.ts`, `src/render/reflection.ts`) without lint/AST synthesis or `/no-prose` blinded ablation, an 18-stage prose waterfall suffering 14x cold repo re-exploration + KV-cache busting (`src/agents.ts:42-46`, `src/render/render.ts:439`, `src/convergence-ledger.ts:64`) + pre-build LLM reviews (`src/stages/verify/nodes.ts:51-115`), single-feature monolithic pipeline setup (`src/setup.ts:73-120`, `src/setup/spec-identity.ts:250-322`), missing Day-1 5-surface Design-for-Testability contracts (`src/render/schemas.ts`) + risk-adaptive SOTA verification gates (`src/stages/verify/nodes.ts`), false-green threat displacement across unlocked runner configs (`src/child-guards/safety-guard.ts:114-175`, `src/build-runner/gates/deliverable.ts:325-355,502-536`), piped test exit masking, internal self-mocking, test-env `src/` bifurcation, swallowed `catch` blocks, and unwired "Island of Green" orphaned modules, and observability amnesia (`src/render/cleanup.ts:21-58` destructive `rmSync`/`unlinkSync` wiping `46/48` historical runs, missing prompt/tool/rollback-diff CAS payloads across `src/agents/delegation-backend.ts`, `src/agents/pi-agent-core-backend.ts`, `src/tracking.ts:233-260`, `src/runlog.ts:27,187-195`, and zero cross-run SQLite index) paired with multi-iteration continuity decay (`src/render/learned.ts:63-80`).
4. **11 Prompt-vs-Runtime Contradictions (`PROMPT-01` .. `PROMPT-11`), 4 Dead/Miswired Agent Personas (`34 -> 35` Registered Manifests), and 4 Reward-Hacking Vectors (`HACK-01` .. `HACK-04`):** Including `agents/orchestrator.md:8-18` instructing Stage 1 `git worktree add` while dispatched for Stage 9 summary (`src/stages/implementation/stage.ts:1402`) and Stage 14 merge (`src/stages/writers.ts:289-295`), `agents/prototype-runner.md:26` still demanding `PROTOTYPE_COMPLETE` while `src/prompts.ts:351` forbids it, `3` unregistered dead manifests (`agents/qa-agent.md`, `agents/build-cleaner.md`, `agents/handoff-writer.md`), and `skills/super-dev/SKILL.md:3,18` still claiming `"30 specialist agents spawned directly as pi subprocesses"`.

Every finding traces directly to **7 Architectural Pillars (`P1`–`P7`)**, **5 Delivery Waves (`Wave 0`–`Wave 4`, `7` shippable phases bumping `0.4.94 -> 0.4.95 -> 0.4.96 -> 0.4.97 -> 0.4.98 -> 0.4.99 -> 0.5.1`)**, and **46 EARS Requirements (`REQ-34-001` .. `REQ-34-046` / `AC-01` .. `AC-46`)** in `01-requirements.md`.

> **Convention on Proposed Paths (Spec 33 Compliance):** Every file path without a `[NEW]` tag in this dossier refers to a verified existing file in `HEAD` (`v0.4.93`, `75bd54e` / `e53d57b`), an explicitly prefixed `~/.super-dev/` host telemetry artifact, or an existing `docs/references/pstack/` file. Every proposed file or directory introduced by Spec 34 carries an explicit `[NEW]` marker (`59` canonical `[NEW]` `src/**/*.ts` modules).

---

## 1. 48-Run Production Telemetry & Forensic Case Studies (`~/.super-dev/`)

### 1.1 `v0.4.93` Codebase Evolution & Remaining Telemetry Gaps

Forensic inspection of `~/.super-dev/` (`-> ~/.pi/agent/super-dev`, ~468 KB across 35 files/directories) alongside repository `HEAD` (`v0.4.93`, `75bd54e` / `e53d57b`) establishes what `v0.3.x..v0.4.93` already shipped and what remains unmitigated:
- **Shipped in `v0.3.x..v0.4.93` (Preserved & Extended by Spec 34):**
  - Externalized per-spec durable state (`25` basenames) via `src/harness-paths.ts:82-159` (`HARNESS_FILE_ROLES`) and `src/state/state-root.ts:163` (`stateFileFor` under `~/.super-dev/state/<repo>-<hash>/<specId>/`), guarded by `tests/harness-path-registry.test.ts` and `tests/state-root-s2.test.ts`.
  - Retired legacy subprocess/session wrappers (`tests/structure.test.ts:45-46`) in favor of `src/agents/delegation-backend.ts` (`pi-subagents` runtime registration in `src/agents/register-agents.ts`), `src/agents/pi-agent-core-backend.ts` (in-process fallback), and self-contained `src/child-guards/safety-guard.ts` + `src/child-guards/commit-guard.ts`.
  - Split Stage 9 into `30` house-grammar modules under `src/stages/implementation/` (`tests/implementation-source-surface.test.ts`), Stage 10 into `src/stages/verify/index.ts`, `src/stages/verify/nodes.ts`, `src/stages/verify/steps.ts`, `src/stages/verify/boundary.ts`, and `src/stages/verify/evidence.ts`, upstream convergence into `src/stages/artifact-convergence/index.ts`, `src/stages/artifact-convergence/node.ts`, `src/stages/artifact-convergence/nodes.ts`, `src/stages/artifact-convergence/rounds.ts`, `src/stages/artifact-convergence/validators.ts`, and `src/stages/artifact-convergence/feedback.ts`, and build gates into `src/build-runner/conventions.ts`, `src/build-runner/result-parse.ts`, `src/build-runner/runner-discovery.ts`, `src/build-runner/coverage-gate.ts`, `src/build-runner/gates/index.ts`, `src/build-runner/gates/build-gate.ts`, `src/build-runner/gates/deliverable.ts`, and `src/build-runner/gates/red-check.ts`.
  - Added in-process `RouteBackSignal` (`src/routing/walker.ts:261-306`), intra-Stage-9 `src/stages/checkpoint-rollback.ts`, `src/review/claim-spine.ts` + `src/review/contract-surface/index.ts`, `src/convergence-economy/patch-mode.ts` + `src/convergence-economy/finding-resolution-gate.ts`, and `src/evolution/eval-layer/index.ts` + `src/evolution/sigma-bands.ts` + `src/evolution/post-mortem.ts` + `src/workflow/usage-accounting.ts` (recording `evals/runs/rows.jsonl` with `26` scorer rows).
- **Retention Pruning Artifact & Live Failure Mechanisms (`ARCH-GAP-12`):** Because `cleanupOldRuns()` (`src/render/cleanup.ts:21-58`, invoked in `src/render/reflection.ts:128-132`) `rmSync`s `runs/<ts>` directories older than `runRetentionDays: 30` and `unlinkSync`s `traces/` older than `traceRetentionDays: 7` (`src/render/super-dev-dir.ts:173-174`) with zero cold archival, `46` of the `48` historical runs recorded in `~/.super-dev/stats.json` (and `100%` of `~/.super-dev/traces/` -> `0` files) were permanently destroyed during the November runs, leaving cumulative `stats.json`, `learned.md` / `learned-index.json`, and the two complete November `v0.4.93` `runs/` + `state/` bundles.

### 1.2 48-Run Cumulative Stage Funnel (`~/.super-dev/stats.json`)

Global counters in `~/.super-dev/stats.json`: `totalRuns: 48`, `totalStages: 1009`, `totalRetries: 5` (severely undercounted due to `D-43b` at `src/render/cleanup.ts:90`), `avgRunDurationMs: 4953214` (**82.55 minutes**), `mostRetriedStage: "requirementsReview"`.

| Pipeline Stage | Runs Reached | % of Started (`47`) | % of All (`48`) | Avg Attempts | Avg Duration | Funnel Attrition & Bottleneck Diagnosis |
|---|---:|---:|---:|---:|---:|---|
| `setup` | 47 | 100.0% | 97.9% | 1 | 10.3s (`10,344 ms`) | 1 run aborted prior to writing a `setup` audit entry |
| `classify` | 47 | 100.0% | 97.9% | 1 | 4.7s (`4,698 ms`) | Zero complexity tiering (`GAP-1`); misroutes monorepo UI/backend tasks (`D-17`) |
| `requirements` | 44 | 93.6% | 91.7% | 2 | 1m 43s (`103,392 ms`) | 3 runs died before completing Pass 1 (`D-01`, `D-04a`) |
| `requirementsReview` | 21* | 44.7%* | 43.8%* | **6** | 1m 29s (`89,391 ms`) | **`mostRetriedStage`** — 6 passes avg on Fagan-enabled runs |
| `bdd` | 39 | 83.0% | 81.3% | 2 | 1m 13s (`72,558 ms`) | Single-turn outliers hit **18.4 min** (`1,106,604 ms` in `08-56-53`) |
| `bddReview` | 19* | 40.4%* | 39.6%* | **5** | 1m 45s (`105,076 ms`) | 5 passes avg; 8-round `ROUND CAP EXHAUSTED` on upstream AC conflicts |
| `research` | 34 | 72.3% | 70.8% | **4** | 3m 39s (`219,317 ms`) | ~14.6m cumulative avg; runs blind before `assessment` (`GAP-3`, `D-03`, `D-19`) |
| `debug` | 4 | 8.5% | 8.3% | 1 | 1m 23s (`83,473 ms`) | Conditional (`taskType === "bug"`); output `rootCause` dropped downstream (`GAP-6`) |
| `assessment` | 30 | 63.8% | 62.5% | 1 | 1m 25s (`85,035 ms`) | **36.2% of started runs already dead**; `.knowledge.json` key dead (`D-29`) |
| `design` | 30 | 63.8% | 62.5% | 1 | 1m 09s (`68,846 ms`) | Output `docPath` invisible to `prototype` & `spec` (`D-28`) |
| `designReview` | 14* | 29.8%* | 29.2%* | 2 | 1m 36s (`96,438 ms`) | Top reflection failure cluster (`score: 195`, `freq: 17` in `learned.md:5`) |
| `prototype` | 29 | 61.7% | 60.4% | 1 | 31.2s (`31,187 ms`) | System prompt still carries `PROTOTYPE_COMPLETE` trap (`PROMPT-03`) |
| `spec` | 29 | 61.7% | 60.4% | 2 | 2m 34s (`153,732 ms`) | Multi-round stalls hit **38 min** (`17.2m` single turn in `06-39-58`; `D-18`) |
| `specReview` | 27 | 57.4% | 56.3% | 1 | 2m 02s (`122,320 ms`) | 2 more runs lost in `spec` trace validation |
| `implementation` | **23** | **48.9%** | **47.9%** | 2 | **84m 17s (`5,056,527 ms`)** | **51.1% pre-code death**; consumes >80% of run wall-clock; **73.9% (`17/23`) fail Stage 9!** |
| `codeReview` / `adversarialReview` | **6** | **12.8%** | **12.5%** | **3** | 1m 58s / 1m 48s | Only 6 runs ever produced `allGreen: true` implementation to enter Stage 10 |
| `reviewFix` / `buildGate` | **6** | **12.8%** | **12.5%** | **3** | **6m 23s** / 44.3s | ~30m verify loop; lacks HITL escalation (`D-40`) and severity parity (`D-39`) |
| `docs` / `preMergeBuild` / `cleanup` | **11** | **23.4%** | **22.9%** | 1 | 1m 40s / 26.3s / 21.7s | 5 pre-Stage-10-gating runs + 6 verified runs (**77.1% overall non-completion**) |
| `run` *(synthetic bug row)* | 2 | — | — | 1 | 0.0s (`0 ms`) | Artifact of `updateStats()` ingesting `"stage": "run"` rows (`D-43b`) |

*\*Note: `*Review` run counts (`21`, `19`, `14`, `6`) are lower than writer counts because early August runs predated Fagan upstream reviews (Stages 2B/2C/6B) and separate Stage 10 review sub-step audit rows.*

### 1.3 Multi-Hour Stage 9 Livelocks & Upstream Rewrite Stalls (`~/.super-dev/learned.md`)

| Run Timestamp | Stage | Wall-Clock Burn | Phases Completed | Terminal Blocker & `v0.4.93` Reconciliation |
|---|---|---:|---:|---|
| `2026-08-18T01-02-50` | Stage 9 `implementation` | **239.4 min** (`14,361,564 ms`) | **0 / 4** | `tdd-targets-unverified-after-implementation` — historical root-Go file-path bug (`D-34`, **fixed upstream in `v0.3.31`** via `goPackageArg` in `src/build-runner/conventions.ts:382,463-468`; pinned by Spec 34 regression suite) |
| `2026-08-17T10-39-28` | Stage 9 `implementation` | **~120.0 min** (`~7,200,000 ms`) | **1 / 12** | False `red-not-confirmed: tests passed before implementation` on mixed structural/behavioral phases (**live `GAP-5`**: `P4` `Wave 0` contract/DFT spine split missing) |
| `2026-08-19T08-32-47` | Stage 9 `implementation` | **85.2 min** (`5,112,124 ms`) | **0 / 8** | `red-broken: tests did not compile/collect (.../stepmcp/settings_test.go)` — Go greenfield `red-check.ts` fixed in `v0.3.31` (`D-35`), **but greenfield compile-RED test-inventory collection (`V-P1-13`) remains a live gap** |
| `2026-08-17T15-07-22` | Stage 9 `implementation` | **79.5 min** (`4,771,307 ms`) | **0 / 13** | Historical comment-stripper glob mangling (`D-36`, **fixed upstream in `v0.3.62`** via `stripCodeComments` in `src/build-runner/gates/deliverable.ts:668-746`; hollow `SYMBOL_PATTERNS` at `:657-663` remains live as `D-37`) |
| `2026-08-19T02-01-12` | Stage 9 `implementation` | **60.5 min** (`3,627,716 ms`) | **0 / 7** | `red-review-rejected: RED review not strong: weak` (**live `PROMPT-09`** `agents/code-reviewer.md:38` persona mismatch in `src/stages/implementation/red-review-join.ts:1-120` + missing 2-strike Premise Check `P7`) |
| `2026-08-17T06-39-58` | Stage 7 `spec` | **~38.0 min** (single turn `17.2m`) | Pre-code | 6 full-document `spec-writer` rewrites; `v0.4.93` added cap Judge (`src/stages/spec-convergence.ts:335-355`), **but mid-loop HITL escalation & `SpinePatch` delta repair remain missing (`D-18`)** |
| `2026-08-17T08-56-53` | Stage 3 `bdd` / `bddReview` | **>30.0 min** (single turn `18.4m`) | Pre-code | 8 full rounds flagging upstream `AC-11/17` vs `AC-19/20` contradiction as `needs-human` until `ROUND CAP EXHAUSTED` (**live `D-02` & `D-17`**) |

### 1.4 Forensic Case Study 1 — `2026-11-18T08-34-48-877Z` (`runId: c19da162`, Live `v0.4.93` Self-Intercepting Input Bus)

- **Target:** Greenfield Go GitHub App (`repository-team-auto-assignment`, `skipWorktree: true`, running on **`v0.4.93`**).
- **Outcome:** `status: "failed"` in **`9,154 ms`**, `agentsSpawned: 4`, `turns: 0`, `inputTokens: 0`, `outputTokens: 0`, **0 markdown/code files produced**, `.user-notes.json` bloated to **`37,857` bytes**, `run.log` bloated to **`112,789` bytes**.
- **Exact Millisecond Causal Chain Verified Against `v0.4.93` (`~/.super-dev/runs/2026-11-18T08-34-48-877Z/run.log`):**
  1. `16:34:57.197` (`run.log:28`): `pipeline.classify` dispatches via `src/agents/pi-agent-core-backend.ts:289-338` (default fallback in `src/workflow.ts:173-176`), where `DefaultResourceLoader` loads ambient extensions into the shared ESM `activeRun` singleton (`src/extension.ts:66,161`) and calls `session.prompt(opts.prompt)` without `{ source: "extension" }` (defaulting `source` to `"interactive"`).
  2. `16:34:57.275` (`run.log:29`): **78 ms later**, `adjudicateInputEvent` (`src/extension/event-handlers.ts:31-59`, lacking any `rootSessionId` check) intercepts the child session's own prompt as `📥 ui-mwlv8ghn-1`, enqueues all `5,578` chars into `activeRun.queue`, and returns `{ action: "handled" }`.
  3. `16:34:57.294` (`run.log:73`): `{ action: "handled" }` suppresses LLM execution; `pipeline.classify` terminates in `35 ms` (`0 turns, error: "no assistant message produced"`), masked by `classify` fallback (`feature/none`).
  4. `16:34:57.376` (`events.jsonl:8`): `src/workflow/agent-call-assembly.ts:75-86` drains `ui-mwlv8ghn-1` into `.user-notes.json` and injects `## User context (added during the run)` containing the entire `classify` prompt into `requirements` Round 1 (`promptChars` jumps to **`14,498`**).
  5. `16:34:57.481` (`run.log:81`): `adjudicateInputEvent` hijacks `requirements` Round 1 (`📥 ui-mwlv8gnd-2`, `14,947` chars) -> `0 turns` in `41 ms`.
  6. `16:34:57.611` (`.convergence-ledger.json:1`): `recordArtifactErrors` (`src/stages/artifact-convergence/feedback.ts:40-55`, `D-06`) records this transport failure as a semantic blocker `CF-requirements-1cc2niz` (`blocking: true`), while `src/stages/artifact-convergence/node.ts:271` re-spreads unfiltered `prior.findings.map((f) => f.id)` into `round1InjectedIds`, demanding a `reviewResponses` entry on Round 2.
  7. `16:34:57.656–16:34:57.964` (`run.log:200-807`): Rounds 2 and 3 fire with **0 ms backoff**, re-injecting all hijacked prompts (`O(2^n)` growth: `5,129 -> 14,498 -> 31,439 -> 47,820` chars) before aborting.

### 1.5 Forensic Case Study 2 — `2026-11-11T02-52-09-226Z` (`runId: 3e8db210`, Live `v0.4.93` Committed-Spec Overwrite & SSE Drop)

- **Target:** `macotestdashboard` polyglot monorepo (`frontend/` Next.js + `backend-service/` Go, running on **`v0.4.93`**), executing user prompt: *"Implement the existing committed specification docs/specifications/261-step-dashboard-table-filters/; do not allocate another spec..."* (already committed at `65677d13`).
- **Outcome:** `status: "failed"` after **7m 38s (`458,515 ms`)**, burning **`1,332,120` input+cached tokens** (`161,733` uncached + `1,170,387` cached + `28,572` output), **0 source files edited**, and **committed `01-requirements.md` overwritten twice**.
- **5-Defect Compounding Chain Verified Against `v0.4.93` (`~/.super-dev/runs/2026-11-11T02-52-09-226Z/run.log`):**
  1. **Silent Dependency Bootstrap Failure (`run.log:29-30`, `D-31`):** `pnpm install --frozen-lockfile --prefer-offline` (`src/setup/bootstrap.ts:54`) failed in `178 ms` with no online fallback and `nerr.stderr` dropped (`src/setup/bootstrap.ts:26-138`), leaving the worktree without `node_modules`.
  2. **Missing Committed-Spec Fast-Forward (`run.log:33,45-75`, `D-30`):** `runSetup` (`src/setup.ts:73-120` + `src/setup/spec-identity.ts:312-322`) reused `261-step-dashboard-table-filters` and still ran Stages 2A–2B (`src/stages/index.ts:163-229`), overwriting committed `01-requirements.md`.
  3. **Zero-Tool Classifier Blindness (`run.log:41-43`, `GAP-3`):** `task-classifier` ran `0` tool calls without reading `06-specification.md` and emitted `uiScope: "ui-only", language: "frontend"`, missing the Go handler changes in `backend-service/`.
  4. **Unroutable `ownerStage: "classify"` Contradiction (`run.log:65-67`, `D-17`):** `requirements-reviewer` passed every requirements dimension (`D1..D7`) except `REQ-261-REV-001` (`ownerStage: "classify"`, `blocking: true`). `src/stages/artifact-convergence/node.ts:723-730` downgraded it to `CARRIED ADVISORY` (`blocking: false`), leaving **0 blocking findings**, yet `:656,672` still rejected `"Changes Requested"` when `downgraded === 0` (and `src/replan/owners.ts:68-74` drops `"classify"` into Rule 4 keyword fallback), forcing a 2m 40s Round-2 rewrite that hallucinated an unimplementable `AC-41`.
  5. **Zero-Retry SSE Stream Drop (`run.log:84-90`, `D-05`):** Round-2 `requirementsReview` dropped at `10,808 ms` with `OpenAI Responses stream ended before a terminal response event`, absent from `TRANSIENT_RE` (`src/workflow/agent-retry.ts:28`), immediately aborting the run.

---

## 2. Master Catalog of All 44 Code Defect Families (`D-01` .. `D-44`, Reconciled Against `v0.4.93`)

### 2.1 Deduplication (`54 -> 44` Families / `48` Slices) & `v0.4.93` Ground-Truth Status Summary

Across the three raw audit tracks—`22` stage/gate bugs (`BUG-01..22`), `12` production-log bugs (`LOG-BUG-01..12`), and `20` runtime/graph bugs (`BUG-RT-01`, `BUG-RT-01b`, `BUG-RT-02..19`) = **`54` raw entries**—deduplication across **8 overlap clusters (`-10` duplicates)** yields **`44` canonical defect families (`D-01` .. `D-44`)** comprising **`48` requirement-traceability slices** (`D-04a/b`, `D-27a/b`, `D-41a/b`, `D-43a/b` split into `a`/`b` sub-slices):

| `v0.4.93` Slice Disposition | Slice Count (`48` Total) | Exact Slice IDs | Spec 34 Action |
|---|---:|---|---|
| **`[FIXED IN v0.4.93]`** | **`9`** | `D-07`, `D-08`, `D-13`, `D-16` *(caller half)*, `D-21`, `D-34`, `D-35`, `D-36`, `D-44` *(`testFailureCount` half)* | Do **not** re-implement; preserve existing `v0.4.93` modules (`src/setup/env-files.ts`, `src/runtime-state-git.ts`, `src/harness-paths.ts`, `src/workflow/agent-call-assembly.ts`, `src/pipeline.ts`, `src/stages/implementation/phase-status.ts`, `src/build-runner/conventions.ts`, `src/build-runner/gates/red-check.ts`, `src/build-runner/gates/deliverable.ts`, `src/stages/verify/evidence.ts`) and pin via regression tests. |
| **`[PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]`** | **`14`** | `D-03`, `D-04a`, `D-10`, `D-11`, `D-14`, `D-15`, `D-17`, `D-18`, `D-26`, `D-27b`, `D-31`, `D-32`, `D-38`, `D-40`, `D-41a`, `D-42`, `D-43b` *(counting `D-16` singleton & `D-44` dead-export residuals in live below)* | Scope Waves `0`–`4B` strictly to the verified `v0.4.93` residuals, composing cleanly atop `src/stages/checkpoint-rollback.ts`, `src/workflow/source-boundary.ts`, `src/review-findings.ts`, `src/setup/bootstrap.ts`, `src/stages/implementation/red-snapshot.ts`, `src/stages/lifecycle.ts`, and `src/render/cleanup.ts`. |
| **`[LIVE IN v0.4.93]`** *(incl. `2` newly found `P11` bugs)* | **`25`** | `D-01`, `D-02`, `D-04b`, `D-05`, `D-06` *(+ `node.ts:271`)*, `D-09`, `D-12`, `D-16` *(singletons)*, `D-19`, `D-20`, `D-22`, `D-23` *(+ `walker.ts:159`)*, `D-24`, `D-25`, `D-27a`, `D-28`, `D-29`, `D-30`, `D-33`, `D-37`, `D-39`, `D-41b`, `D-43a`, `D-44` *(dead exports)* | Remediate in full at their verified `v0.4.93` `file:line` sites across Waves `0`–`4B`. |

| Overlap # | Raw Audit IDs Merged | Deduplicated Dossier ID | Dedup Math (`-10` Total) | Shared Root Cause Summary (`v0.4.93` Locations) |
|---:|---|---|---:|---|
| 1 & 2 | `LOG-BUG-01` + `BUG-01` + `BUG-RT-01` (Parts 1 & 2) | `D-01` & `D-02` | `-1` (`3 -> 2`) | `adjudicateInputEvent` (`src/extension/event-handlers.ts:31-59`) + `src/agents/pi-agent-core-backend.ts:289-338` prompt hijacking (`D-01`) and `src/workflow/run-status.ts:82` `"REPLAN at round cap"` substring mismatch (`D-02`). |
| 3 | `BUG-02` + `LOG-BUG-02` + `BUG-RT-04` + `BUG-08` (budget gate) | `D-04` (`D-04a` / `D-04b`) | `-3` (`4 -> 1` family, 2 sub-slices) | `writerTask` (`src/nodes.ts:904`) `return result.control ?? {}` swallowing (`D-04a`) + `task()` (`src/nodes.ts:214,252`) / `buildGateStep` (`src/stages/verify/steps.ts:166`) gating deterministic steps on `ctx.budget.check()` (`D-04b`). |
| 4 | `BUG-04` + `BUG-RT-10` | `D-29` | `-1` (`2 -> 1`) | Stage 5 `.knowledge.json` stores `"assessment"` (`src/stages/writers.ts:86`) while `src/render/knowledge.ts:99,103,106,110,111` queries `"code-assessment"`. |
| 5 | `BUG-05` + `BUG-RT-05` | `D-12` | `-1` (`2 -> 1`) | Replan callers (`src/routing/walker.ts:276`, `src/stages/verify/evidence.ts:538`) pass `specIdentifier` instead of `__runId`, plus mixed ISO timestamp comparison (`src/replan/replan.ts:153-154,335-344,420-425,665`). |
| 6 | `LOG-BUG-11` + `BUG-RT-13` + `LOG-BUG-10` | `D-43` (`D-43a` / `D-43b`) | `-2` (`3 -> 1` family, 2 sub-slices) | Post-run `auditAppend` / `src/render/reflection.ts` / `src/render/cleanup.ts` / `src/render/learned.ts` scoping (`D-43a`) & retry/stage/duration/lock residuals (`D-43b`). |
| 7 | `LOG-BUG-12` + `BUG-RT-19` | `D-27` (`D-27a` / `D-27b`) | `-1` (`2 -> 1` family, 2 sub-slices) | `src/runlog.ts` / `src/pipeline.ts` / `src/render/template-engine.ts` hygiene (`D-27a`) + `src/agents/pi-agent-core-backend.ts` model attribution & `src/agents/agent-runtime/thinking.ts:33-67` role sets (`D-27b`). |
| 8 | `BUG-17` + `BUG-RT-11` | `D-41` (`D-41a` / `D-41b`) | `-1` (`2 -> 1` family, 2 sub-slices) | Unfenced `.knowledge.json` (`src/workflow/agent-call-assembly.ts:67-74`) & `learned.md` (`src/agents.ts:43-46`) (`D-41a`) + `src/prompts.ts:837-849` vs `src/render/schemas.ts:444-456` `UiTestData`/`ApiTestData` mismatch (`D-41b`). |

### 2.2 Complete 44-Bug Catalog (`D-01` .. `D-44`, Verified `v0.4.93` Anchors)

#### Wave 0 — P0 Stop-Bleeding & Baseline Restoration (`D-01` .. `D-09`, `P1`)

- **`D-01` (`LOG-BUG-01` / `BUG-RT-01` Part 1) — `[CRITICAL · LIVE IN v0.4.93]` Unguarded `adjudicateInputEvent` Hijacks In-Process Child `session.prompt()` Calls Into `.user-notes.json`**
  - **Locations (`v0.4.93`):** `src/extension.ts:66,161`, `src/extension/event-handlers.ts:31-59`, `src/extension/run-state.ts:19-65`, `src/agents/pi-agent-core-backend.ts:289-338,394`, `src/workflow/agent-call-assembly.ts:75-86`.
  - **Trigger & Root Cause:** `src/extension.ts:161` wires `adjudicateInputEvent(activeRun, event)` (`src/extension/event-handlers.ts:31-59`), which checks only `activeRun != null` and `event?.source === "interactive"` with zero `rootSessionId` equality check. Meanwhile `src/agents/pi-agent-core-backend.ts:289-338,394` loads ambient extensions (`DefaultResourceLoader` without `noExtensions: true`) into the shared ESM `activeRun` singleton and calls `session.prompt(...)` with `options === undefined` (which defaults `source` to `"interactive"` in `@earendil-works/pi-coding-agent`), hijacking every child prompt (`0` turns) and re-injecting it via `.user-notes.json` (`O(2^n)` growth).
  - **Remediation:** `P1` · `Wave 0` (`TASK-0.3`) · `REQ-34-001` (`AC-01`). Pass `{ source: "extension" }` + `noExtensions: true` in `src/agents/pi-agent-core-backend.ts` and enforce `rootSessionId` equality in `src/extension/event-handlers.ts`.

- **`D-02` (`BUG-01` / `BUG-RT-01` Part 2) — `[CRITICAL · LIVE IN v0.4.93]` Mid-Loop `"REPLAN — ..."` Aborts Misclassified as `"failed"` Instead of `"replan"` & Unaligned With `RouteBackSignal`**
  - **Locations (`v0.4.93`):** `src/workflow/run-status.ts:82`, `src/routing/walker.ts:261-306`, `src/stages/artifact-convergence/node.ts:815-819`, `src/stages/spec-convergence.ts:877-879`.
  - **Trigger & Root Cause:** `v0.3.19..v0.3.24` introduced in-process `RouteBackSignal` (`withInlineRouteBack` in `src/routing/walker.ts:261-306`), yet `src/workflow/run-status.ts:82` still substring-matches `abortError.includes("REPLAN at round cap")`, misclassifying mid-loop stall/oscillation replan aborts (`"REPLAN — ..."`) that escape inline routing as `status: "failed"` instead of routing via `RouteBackSignal` / `status: "replan"`.
  - **Remediation:** `P1` · `Wave 0` (`TASK-0.2`) · `REQ-34-004` (`AC-04`). Wire structured replan outcomes onto `RouteBackSignal` (`src/routing/walker.ts`) and eliminate the `"REPLAN at round cap"` substring check in `src/workflow/run-status.ts:82`.

- **`D-03` (`BUG-RT-01b`) — `[CRITICAL · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `DEFAULT_EMPTY_ARRAY_OK` (`missingControlKeys`) Still Rejects 6 Valid Empty Array Keys**
  - **Locations (`v0.4.93`):** `src/control.ts:272-275`, `src/nodes.ts:855-912`.
  - **Trigger & Root Cause:** `v0.3.56` expanded `DEFAULT_EMPTY_ARRAY_OK` in `src/control.ts:272-275` from 3 to 9 keys, **but** still omits `openQuestions`, `openIssues`, `priorFindingResolutions`, `reviewResponses`, `testDefects`, and `contradictions` (and `writerTask` does not derive empty-array eligibility from the TypeBox schema), forcing corrective re-prompts and hallucinated blockers on clean `[]` outputs.
  - **Remediation:** `P1` · `Wave 0` (`TASK-0.4`) · `REQ-34-003` (`AC-03`).

- **`D-04` (`BUG-02` / `LOG-BUG-02` / `BUG-RT-04` + `BUG-08`) — `[CRITICAL · D-04a PARTIAL / D-04b LIVE IN v0.4.93]` `writerTask` Still Returns `result.control ?? {}` as `status: "ok"` (`D-04a`) & Deterministic Sensors Remain Budget-Gated (`D-04b`)**
  - **Locations (`v0.4.93`):** `src/nodes.ts:214,252,904`, `src/render/render.ts:425-465`, `src/stages/verify/steps.ts:152,161-175`, `src/stages/verify/nodes.ts:51-75`.
  - **Trigger & Root Cause:**
    - *`D-04a` (`PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE`, `Wave 0`):* `v0.3.32`/`v0.3.65`/`v0.4.80` added `renderRetries`, `cause: "agent-error"`, `AGENT_ERROR_FATAL_CONSECUTIVE`, `testsReview` `STAGE_MODELS` (`src/render/schemas.ts:499`), and doc-number reservation (`src/stages/verify/steps.ts:152`); **residual:** `writerTask` at `src/nodes.ts:904` literally executes `return result.control ?? {};`, returning `{}` (`status: "ok"`) when an agent or `renderAndWrite` fails instead of a discriminated `StageOutcome<T>` (`src/contracts/stage-outcome.ts` `[NEW]`).
    - *`D-04b` (`LIVE IN v0.4.93`, `Wave 4A`):* `task()` (`src/nodes.ts:214,252`) and `buildGateStep` (`src/stages/verify/steps.ts:166`) still gate deterministic zero-LLM steps on `ctx.budget.check()`, while `verificationConvergenceNode` (`src/stages/verify/nodes.ts:65-67`) still omits `delete state.buildGate` per attempt, preserving stale `pass: true` after `reviewFix` mutates code.
  - **Remediation:** `P1` (`Wave 0` `TASK-0.3`, `REQ-34-002` / `AC-02`) & `P5` (`Wave 4A` `TASK-4.1`/`TASK-4.5`, `REQ-34-020` / `AC-20`).

- **`D-05` (`LOG-BUG-03`) — `[HIGH · LIVE IN v0.4.93]` `TRANSIENT_RE` Omits SSE / OpenAI Responses / Undici Premature Stream Terminations**
  - **Locations (`v0.4.93`):** `src/workflow/agent-retry.ts:28`.
  - **Trigger & Root Cause:** `TRANSIENT_RE` moved to `src/workflow/agent-retry.ts:28` and still omits `Responses stream ended before a terminal response event`, `premature close`, `terminated`, `fetch failed`, `EPIPE`, `500`, and `504`, aborting multi-minute runs with `0` retries (`2026-11-11/run.log:84-90`).
  - **Remediation:** `P1` · `Wave 0` (`TASK-0.3`) · `REQ-34-004` (`AC-04`).

- **`D-06` (`LOG-BUG-04` + `V-P3-03` #1) — `[HIGH · LIVE IN v0.4.93 + NEW DUPLICATE-SPREAD BUG]` Infrastructure/Transport Errors Recorded as Semantic Blockers & `round1InjectedIds` Duplicate Spread Defeats `*-agent-failed` Filter**
  - **Locations (`v0.4.93`):** `src/stages/artifact-convergence/feedback.ts:40-55`, `src/stages/artifact-convergence/node.ts:271`, `src/stages/spec-convergence.ts:122-135,424,449`.
  - **Trigger & Root Cause:** `recordArtifactErrors` (`src/stages/artifact-convergence/feedback.ts:40-55`) and `recordSpecWriterFailure` (`src/stages/spec-convergence.ts:122-135`) still persist agent/transport crashes (`*-agent-failed`) as `blocking: true` artifact findings. Worse, **`P11` full-function inspection of `src/stages/artifact-convergence/node.ts:271` uncovered a live `v0.4.93` regression**: `round1InjectedIds = [...(prior.findings.filter((f) => !/-agent-failed$/.test(f.id)).map((f) => f.id)), ...prior.findings.map((f) => f.id), ...]` — the second spread unconditionally re-adds every `*-agent-failed` ID into `adjudicateFindingResolutionGate`!
  - **Remediation:** `P1` · `Wave 0` (`TASK-0.4`) · `REQ-34-004` (`AC-04`). Keep transport/agent errors out of semantic `.convergence-ledger.json` findings and remove the duplicate unfiltered spread at `src/stages/artifact-convergence/node.ts:271`.

- **`D-07` (`BUG-RT-07`) — `[HIGH · FIXED IN v0.4.93]` `.run-lock` & Runtime State Untracked Across Fresh, Reused & `skipWorktree` Checkouts**
  - **Locations (`v0.4.93`):** `src/setup/env-files.ts:94-122`, `src/runtime-state-git.ts:73-200`.
  - **Status & Verification:** **FIXED upstream in `v0.3.3` / `v0.4.3`.** `excludeCopiedEnvFiles` (`src/setup/env-files.ts:94-122`) removed the early return on empty `copiedRelPaths`, and `ensureRuntimeStateUntracked` (`src/runtime-state-git.ts:73-200`) enforces git-exclude hygiene on reused and `skipWorktree` checkouts. Spec 34 preserves these functions and extends them solely to exclude `.super-dev/runs/` (`V-P1-07`) + pin regression coverage (`REQ-34-005` / `AC-05`).

- **`D-08` (`BUG-RT-08`) — `[HIGH · FIXED IN v0.4.93]` Single-Source `HARNESS_FILE_ROLES` Registry Replaces Ad-Hoc `HARNESS_BOOKKEEPING_FILES` Lists**
  - **Locations (`v0.4.93`):** `src/harness-paths.ts:82-159`, `src/helpers.ts:557`, `src/state/state-root.ts:163`, `tests/harness-path-registry.test.ts:158-245`, `tests/state-root-s2.test.ts:64-150`.
  - **Status & Verification:** **FIXED upstream in `v0.3.74` / `v0.4.3` (`063 S2`).** `HARNESS_FILE_ROLES` in `src/harness-paths.ts:82-159` is the single source of truth across 7 role flags (`tests/harness-path-registry.test.ts` forbids local basename sets in `src/helpers.ts`). Spec 34 registers all new v2 state/proof basenames (`.pause-checkpoint.json`, `checkpoint-ledger.jsonl`, `epic-dag.json`, `verification-proof.json`, `local-ci-proof.json`, `spec-spine.json`) directly in `src/harness-paths.ts` + `src/state/state-root.ts` (`REQ-34-005` / `AC-05`).

- **`D-09` (`BUG-RT-09`) — `[HIGH · LIVE IN v0.4.93]` Host `process.env` Mutation in `loadDotEnv` + Baseline Test Failure in `tests/verification-fix-commit.test.ts:100`**
  - **Locations (`v0.4.93`):** `src/setup/env-files.ts:18-36`, `src/setup.ts:160-175`, `tests/verification-fix-commit.test.ts:22,36-46,89-109`.
  - **Trigger & Root Cause:** `loadDotEnv` moved to `src/setup/env-files.ts:18-36` and still mutates host `process.env[key]` in-process (`!(key in process.env)`), leaking target-repo secrets/URLs across runs. Meanwhile, `tests/verification-fix-commit.test.ts:94-97` sets `GIT_CONFIG_GLOBAL=/dev/null` *before* `repoWithWorktree(false)`, causing `git commit` to fail without email and `writeFileSync(join(wt, "a.txt"))` at `:100` to throw `ENOENT` (the sole failing suite out of `309` in `v0.4.93`).
  - **Remediation:** `P1` · `Wave 0` (`TASK-0.5`) · `REQ-34-005` (`AC-05`). Return pure `envOverrides: ReadonlyMap<string, string>` and fix fixture setup order in `tests/verification-fix-commit.test.ts`.

---

#### Wave 1 — `RunContext` Isolation, Unified `ConvergenceEngine` & Atomic `checkpoint-rollback.ts` Replan (`D-10` .. `D-27`, `P1` & `P7`)

- **`D-10` (`BUG-RT-02`) — `[CRITICAL · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` Cross-Stage Replan Invalidates `.resume-cache.jsonl` Without Rolling Back Worktree Git `HEAD`**
  - **Locations (`v0.4.93`):** `src/stages/checkpoint-rollback.ts:1-220`, `src/replan/replan.ts:508-525`, `src/routing/walker.ts:261-306`.
  - **Trigger & Root Cause:** `v0.3.99` shipped intra-Stage-9 checkpoint rollback in `src/stages/checkpoint-rollback.ts`, **but** cross-stage upward replans (`triggerReplanForFindings` in `src/replan/replan.ts:508-525` + `withInlineRouteBack` in `src/routing/walker.ts:261-306`) still purge `.resume-cache.jsonl` while leaving Stage 9/10 `HEAD` commits and untracked artifacts on `.worktree/<specId>`.
  - **Remediation:** `P7` · `Wave 1` (`TASK-1.4`) · `REQ-34-029` (`AC-29`). Fold `GitCheckpointLedger` (`rewindWorktreeToStageCheckpoint`, 4-state `committed` / `staged` / `unstaged` / `untracked.tar.zst` with `lstatSync` symlink containment + `putCasBlob`) directly into `src/stages/checkpoint-rollback.ts` and wire into `src/replan/replan.ts` + `src/routing/walker.ts`.

- **`D-11` (`BUG-RT-03`) — `[CRITICAL · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `source-boundary.ts` Skips Pre-Dirty File Restoration & Misses `HEAD`/`.env` Drift**
  - **Locations (`v0.4.93`):** `src/agents/register-agents.ts:46`, `src/workflow/source-boundary.ts:80-177`.
  - **Trigger & Root Cause:** `v0.3.92` removed `bash` from `READ_ONLY_TOOLS` (`src/agents/register-agents.ts:46`, which Spec 34 preserves intact!). **Residual:** `restoreNewSourceViolations` (`src/workflow/source-boundary.ts:105-165`, `:146`) still skips restoring any file already present in `before.fingerprints` (pre-dirty files) and `captureSourceBoundary` (`:80-100`) still misses `HEAD` commit shifts and git-excluded `.env` mutations.
  - **Remediation:** `P1` · `Wave 1` (`TASK-1.2`) · `REQ-34-006` (`AC-06`). Snapshot content hashes of pre-dirty files, `HEAD` OID, and `.env*` digests in `src/workflow/source-boundary.ts`.

- **`D-12` (`BUG-05` / `BUG-RT-05`) — `[HIGH · LIVE IN v0.4.93]` Replan `runId` Misattribution, `INV-L4`/`INV-L5` Event-Ledger Corruption & Mixed-Timezone Timestamp Comparison**
  - **Locations (`v0.4.93`):** `src/replan/replan.ts:153-154,335-344,420-425,665`, `src/routing/walker.ts:276`, `src/stages/verify/evidence.ts:538`, `src/team/messages.ts:81-95`, `src/render/time.ts:7-19`.
  - **Trigger & Root Cause:** Replan callers (`src/routing/walker.ts:276`, `src/stages/verify/evidence.ts:538`) pass `specIdentifier` instead of `runCtx.runId`; `consumeReplanRequests` calls `replyTo` without `runId` (`"unknown"`), violating `INV-L4` & `INV-L5` (`src/runlog.ts:318-385`); and `src/replan/replan.ts:154,335-344` lexicographically compares UTC `Z` `addressedAt` against local-offset `+HH:MM` `runStart`.
  - **Remediation:** `P7` · `Wave 1` (`TASK-1.4`) · `REQ-34-029` (`AC-29`).

- **`D-13` (`BUG-RT-06`) — `[HIGH · FIXED IN v0.4.93]` Mid-Run User Instructions Unwrapped Before `recordInstruction`**
  - **Locations (`v0.4.93`):** `src/workflow/agent-call-assembly.ts:82`, `src/team/messages.ts:109-114`.
  - **Status & Verification:** **FIXED upstream in `v0.3.56`.** `src/workflow/agent-call-assembly.ts:82` unwraps `typeof note === "string" ? note : note.text` before calling `recordInstruction`, eliminating `"[object Object]"` rows. Preserved via regression test (`REQ-34-001` / `AC-01`).

- **`D-14` (`BUG-09`) — `[HIGH · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` Omitted `f.ownerStage` Hashes `""` in `reviewFindingFingerprint` vs `defaults.ownerStage` in `normalizeFinding`**
  - **Locations (`v0.4.93`):** `src/review-findings.ts:202-209,348`, `src/convergence-ledger.ts:142,432-461`.
  - **Trigger & Root Cause:** `Sweep-3 G23` canonicalized explicit alias spellings (`"Spec-Review"` -> `"spec"`) in `src/review-findings.ts:202-209`. **Subtle live residual verified via `P11`:** when optional `f.ownerStage` is omitted (`undefined`), `enforceReviewerConvergenceDuty` at `src/review-findings.ts:348` hashes `""`, whereas `normalizeFinding` in `src/convergence-ledger.ts:433,461` hashes `defaults.ownerStage` (e.g. `"spec"`), causing every omitted-`ownerStage` finding to bypass M22 restatement convergence duty!
  - **Remediation:** `P5` / `P7` · `Wave 1` (`TASK-1.3`) · `REQ-34-021` (`AC-21`), `REQ-34-028` (`AC-28`). Thread fallback `defaultOwnerStage` into `reviewFindingFingerprint` at `src/review-findings.ts:348`.

- **`D-15` (`BUG-10`) — `[HIGH · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` Stage 9 `stage.ts:1400` Still Executes `pipeline.implementation.summary` When `replanPending(state)` Is True**
  - **Locations (`v0.4.93`):** `src/stages/implementation/stage.ts:94,1189,1400-1404`, `src/stages/index.ts:131-137`, `src/resume.ts:180-220`.
  - **Trigger & Root Cause:** `v0.3.67` (`F9-C`) added `replanPending(state)` breaks in the phase loop (`src/stages/implementation/stage.ts:94,1189`) and `src/stages/index.ts:131-137`. **Residual:** `src/stages/implementation/stage.ts:1400` checks only `if (ctx.budget.check())` without `!replanPending(state)`, still dispatching `pipeline.implementation.summary` after `invalidateResumeCache` and poisoning `.resume-cache.jsonl`!
  - **Remediation:** `P7` · `Wave 1` (`TASK-1.4`) · `REQ-34-029` (`AC-29`). Guard `src/stages/implementation/stage.ts:1400` with `!replanPending(state)` (and replace LLM summary in Wave 3).

- **`D-16` (`BUG-11`) — `[HIGH · CALLER FIXED, MODULE SINGLETONS LIVE IN v0.4.93]` Module-Global Judge Budgets (`signatureCalls`, `runCalls`) Unsafe for Concurrent Runs**
  - **Locations (`v0.4.93`):** `src/pipeline.ts:21`, `src/stages/judge.ts:168-175`.
  - **Trigger & Root Cause:** `src/pipeline.ts:21` now calls `resetJudgeBudgets()` at pipeline entry (fixing the zero-caller bug for strictly serial runs), **but** `signatureCalls` and `runCalls` at `src/stages/judge.ts:168-169` remain module-global singletons shared across concurrent `FeatureDAG` lanes and parallel in-process sessions.
  - **Remediation:** `P1` / `P7` · `Wave 1` (`TASK-1.1` / `TASK-1.3`) · `REQ-34-006` (`AC-06`). Encapsulate `judgeBudget` inside per-run `RunContext` (`src/context/run-context.ts` `[NEW]`).

- **`D-17` (`LOG-BUG-07`) — `[HIGH · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `node.ts:656,672` Rejects Zero-Blocker `"Changes Requested"` & `owners.ts:68-74` Misroutes Non-Replan `ownerStage` via Keyword Fallback**
  - **Locations (`v0.4.93`):** `src/stages/artifact-convergence/node.ts:656-730`, `src/replan/owners.ts:65-120`.
  - **Trigger & Root Cause:** `src/stages/artifact-convergence/node.ts:723-730` downgrades non-routable owners to `CARRIED ADVISORY`, **but** `:656,672` still rejects `"Changes Requested"` when `downgraded === 0`, and `classifyReplanOwnerDeterministic` (`src/replan/owners.ts:68-74`) checks only `REPLAN_OWNER_STAGES` / `FIXER_DOMAIN_STAGES`, dropping explicit `"classify"` / `"assessment"` / `"prototype"` / `"human"` into Rule 4 keyword matching!
  - **Remediation:** `P7` / `P2` · `Wave 1` (`TASK-1.3`) & `Wave 2A` (`TASK-2.1`) · `REQ-34-029` (`AC-29`), `REQ-34-009` (`AC-09`).

- **`D-18` (`BUG-13`) — `[MEDIUM · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `specConvergenceNode` Still Lacks Mid-Loop Stall HITL `runEscalation` & `SpinePatch` Delta Repair**
  - **Locations (`v0.4.93`):** `src/stages/spec-convergence.ts:335-355,400-890`.
  - **Trigger & Root Cause:** `Sweep-3 G17` added `runJudge` near round cap (`src/stages/spec-convergence.ts:335-355`), **but** `specConvergenceNode` still lacks mid-loop stall HITL `runEscalation` (unlike `src/stages/artifact-convergence/node.ts:735-784`) and rewrites 3 prose files from scratch instead of unified `ConvergenceEngine` + `SpinePatch`.
  - **Remediation:** `P7` · `Wave 1` (`TASK-1.3`) & `Wave 2A` (`TASK-2.5`) · `REQ-34-028` (`AC-28`), `REQ-34-038` (`AC-38`).

- **`D-19` (`BUG-14`) — `[MEDIUM · LIVE IN v0.4.93]` `researchConvergenceNode` Nests Stall & HITL Escalation Inside `if (options.review)`**
  - **Locations (`v0.4.93`):** `src/stages/artifact-convergence/node.ts:548`, `src/stages/artifact-convergence/nodes.ts:85-115`.
  - **Trigger & Root Cause:** Stall/stagnation/HITL escalation in `src/stages/artifact-convergence/node.ts:548` still sits inside `if (options.review && reviewTask)`, so `researchConvergenceNode` (`review: undefined`) spins blindly to `MAX_CONVERGENCE_ROUNDS`.
  - **Remediation:** `P7` · `Wave 1` (`TASK-1.3`) · `REQ-34-028` (`AC-28`).

- **`D-20` (`BUG-15`) — `[MEDIUM · LIVE IN v0.4.93]` `rollbackWorktreeTo` Runs `git clean -fd` Without `-e .env*` Protection**
  - **Locations (`v0.4.93`):** `src/tracking.ts:233-260`.
  - **Trigger & Root Cause:** `rollbackWorktreeTo` (`src/tracking.ts:233-260`) invokes `git clean -fd` without `-e .env*`, risking deletion of untracked `.env*` files if git excludes were not refreshed, and wipes failed code diffs without archiving to CAS.
  - **Remediation:** `P1` / `P7` · `Wave 1` (`TASK-1.4`) · `REQ-34-005` (`AC-05`), `REQ-34-045` (`AC-45`).

- **`D-21` (`BUG-16`) — `[MEDIUM · FIXED IN v0.4.93]` Deterministic Engine Phase Commits & `commit-guard.ts` Replace Unverified `orchestrator` Commits**
  - **Locations (`v0.4.93`):** `src/stages/implementation/phase-status.ts:408-452`, `src/stages/implementation/phase-tail.ts:150-164`, `src/child-guards/commit-guard.ts:1-63`.
  - **Status & Verification:** **FIXED upstream in `v0.3.43` / `v0.3.74`.** `deterministicPhaseCommit` commits verified phase changes deterministically in engine code while `commit-guard.ts` mechanically blocks child `git commit` calls (`P4`). Preserved via regression pin (`REQ-34-029` / `AC-29`).

- **`D-22` (`BUG-RT-12`) — `[MEDIUM · LIVE IN v0.4.93]` Lexical Symlink Escape, Denylist Bypasses & Self-Blocking `mergeWriter` in `src/child-guards/safety-guard.ts`**
  - **Locations (`v0.4.93`):** `src/child-guards/safety-guard.ts:52-175`, `src/safety.ts:1-30`, `src/prompts.ts:856-858`.
  - **Trigger & Root Cause:** `checkProtectedWrite` in `src/child-guards/safety-guard.ts:127-155` uses lexical `resolve(cwd, file)` without `realpathSync` (permitting symlink escape outside worktree while blocking legitimate `mergeWriter` conflict resolution in `<mainCheckout>`), and `checkBashCommand` (`:114-126`) misses `rm -fr`, `git -C ... reset --hard`, and `+main` force-push refspecs. (Note: `src/child-guards/*.ts` must stay 100% repo-relative-import-free per `tests/safety-guard.test.ts:19-20`.)
  - **Remediation:** `P1` · `Wave 1` (`TASK-1.2`) · `REQ-34-006` (`AC-06`).

- **`D-23` (`BUG-RT-14` + `V-P3-03` #2) — `[MEDIUM · LIVE IN v0.4.93 + NEW stateFileFor BYPASS BUG]` Replan `classifyOwnerOf` Drops Non-`spec` Message Bodies, Re-Bumps Pending Owners & `routing/walker.ts:159` Bypasses `stateFileFor`**
  - **Locations (`v0.4.93`):** `src/replan/replan.ts:269-274,511,560`, `src/routing/walker.ts:159`, `src/state/state-root.ts:163`.
  - **Trigger & Root Cause:** `classifyOwnerOf` (`src/replan/replan.ts:269-274`) defaults unset `finding.ownerStage` to `"spec"` instead of reading `decision.owner` (producing empty `body: ""` for non-`spec` owners) and `:511` re-bumps prior-round pending owners. Additionally, **`P11` full-function inspection of `src/routing/walker.ts:159` uncovered a live `v0.4.93` bug**: `revisionsReadable` checks `join(specDir, ARTIFACT_REVISIONS_FILE)` instead of `stateFileFor(specDir, ARTIFACT_REVISIONS_FILE)` (escaping `tests/state-root-s2.test.ts:126` only because it used the identifier constant rather than string literal `"artifact-revisions.json"`!).
  - **Remediation:** `P7` · `Wave 1` (`TASK-1.3`) · `REQ-34-029` (`AC-29`). Fix `decision.owner` + pending-owner filtering in `src/replan/replan.ts` and replace `join(specDir, ARTIFACT_REVISIONS_FILE)` with `stateFileFor(specDir, ARTIFACT_REVISIONS_FILE)` at `src/routing/walker.ts:159`.

- **`D-24` (`BUG-RT-15`) — `[MEDIUM · LIVE IN v0.4.93]` `parallel()` Ignores Parent `ctx.signal`, Emits Sparse `undefined` Holes & Scrambles `ctx.parallel` Order**
  - **Locations (`v0.4.93`):** `src/nodes.ts:402-485`, `src/workflow.ts:600-645`.
  - **Trigger & Root Cause:** `subAbort` in `parallel()` (`src/nodes.ts:402-485`) is never linked to `ctx.signal`, unstarted branches leave sparse `undefined` holes in `NodeResult[]`, and `ctx.parallel` uses completion-ordered `results.push` instead of input-indexed assignment.
  - **Remediation:** `P1` · `Wave 1` (`TASK-1.2`) · `REQ-34-006` (`AC-06`).

- **`D-25` (`BUG-RT-17`) — `[MEDIUM · LIVE IN v0.4.93]` `makeEscalate` in `src/extension/escalation.ts:184-216` Ignores `config.escalation === "informative"`**
  - **Locations (`v0.4.93`):** `src/extension/escalation.ts:184-216`, `src/escalation.ts:65-115`, `src/nodes.ts:680-725`.
  - **Trigger & Root Cause:** `makeEscalate` moved to `src/extension/escalation.ts:184-216` and at `:188` still checks only `if (ctx?.hasUI === true)` (ignoring `getConfig().escalation === "informative"`), blocking unattended TUI runs on 300s modal dialogs; `"Revise manually"` throws `FatalAbort` instead of checkpointing `.pause-checkpoint.json` (`src/harness-paths.ts`); and `runEscalation` increments `__escalationRetries` before checking interactive availability.
  - **Remediation:** `P5` / `P7` · `Wave 1` & `Wave 4A` (`TASK-4.5`) · `REQ-34-024` (`AC-24`).

- **`D-26` (`BUG-RT-18`) — `[LOW · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `extractControlFallback` Scans Fenced JSON Blocks First-to-Last Instead of Reverse**
  - **Locations (`v0.4.93`):** `src/control.ts:61-95`.
  - **Trigger & Root Cause:** Legacy `session-agent` soft-deadline discard was retired when `pi-agent-core-backend.ts:336` adopted hard abort timeouts, **but** `extractControlFallback` (`src/control.ts:83-88`) still iterates fenced blocks forward (`for (const m of matches)`), picking illustrative prose JSON fences ahead of the final `<control>` block.
  - **Remediation:** `P1` · `Wave 0` (`TASK-0.4`) · `REQ-34-003` (`AC-03`). Scan fenced JSON blocks last-to-first.

- **`D-27` (`BUG-RT-19` + `LOG-BUG-12`) — `[LOW/MEDIUM · D-27a LIVE / D-27b PARTIAL IN v0.4.93]` Runtime Ledger/Tracker/Template Hygiene (`D-27a`) & Fallback Backend Model Attribution / Stale Role Sets (`D-27b`)**
  - **Locations (`v0.4.93`):** `src/runlog.ts:158,189-195`, `src/pipeline.ts:78-84`, `src/render/template-engine.ts:169,181-197`, `src/workflow/usage-accounting.ts:1-112`, `src/agents/pi-agent-core-backend.ts:340-385`, `src/agents/agent-runtime/thinking.ts:33-67`.
  - **Trigger & Root Cause:**
    - *`D-27a` (`LIVE IN v0.4.93`, `Wave 1`):* `src/runlog.ts:189` calls `mkdirSync(".")` on relative `specDir` even when state is externalized and retains stale `seqCache` (`:158,191`) across file recreation; `src/pipeline.ts:78-84` leaks `activeTracker`; and `src/render/template-engine.ts:169,181-197` splits `" or "`/`" and "` inside quoted literals and uses loose `==`.
    - *`D-27b` (`PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE`, `Wave 4B`):* `v0.3.68` added `src/workflow/usage-accounting.ts` for `delegation-backend.ts`, **but** `src/agents/pi-agent-core-backend.ts` still lacks full `cacheReadTokens`/`reasoningTokens`/`ttftMs` model attribution parity and `REASONING_AGENTS` / `MECHANICAL_AGENTS` (`src/agents/agent-runtime/thinking.ts:33-67`) still list retired non-manifest IDs.
  - **Remediation:** `P1` (`Wave 1` `TASK-1.1`/`TASK-1.3`, `REQ-34-006` / `AC-06`) & `P7` (`Wave 4B` `TASK-4.8`, `REQ-34-030` / `AC-30`).

---

#### Wave 2 — 3-Tier Playbook Router, Grounding-First Graph, `.knowledge.json` Wiring & Delta Specs (`D-28` .. `D-33`, `P2` & `P3`)

- **`D-28` (`BUG-03`) — `[CRITICAL · LIVE IN v0.4.93]` `design.docPath` vs. `design.docs` Mismatch Makes Stage 6 Design Invisible to `prototype` & `spec`**
  - **Locations (`v0.4.93`):** `src/render/render.ts:435-465`, `src/prompts.ts:351,356-357`, `src/render/knowledge.ts:103`.
  - **Trigger & Root Cause:** `renderAndWrite` sets `control.docPath`, never `control.docs`, while `buildPrototypePrompt` (`src/prompts.ts:351`) reads `(design?.docs as string[] | undefined)?.[0] ?? "N/A"`, `buildSpecPrompt` (`:356-357`) reads `design?.docs`, and `AGENT_KNOWLEDGE_NEEDS["spec-writer"]` (`src/render/knowledge.ts:103`) omits `design`.
  - **Remediation:** `P3` · `Wave 2B` (`TASK-2.3`) · `REQ-34-012` (`AC-12`). Read `design?.docPath` directly (removing `design?.docs as string[]` cleanly per `V-P1-08`) and wire `design` into `AGENT_KNOWLEDGE_NEEDS["spec-writer"]`.

- **`D-29` (`BUG-04` / `BUG-RT-10`) — `[HIGH · LIVE IN v0.4.93]` `.knowledge.json` `"assessment"` vs. `"code-assessment"` Key Mismatch Drops 100% of Stage 5 Knowledge**
  - **Locations (`v0.4.93`):** `src/stages/writers.ts:86`, `src/render/knowledge.ts:99,103,106,107,110,111`, `src/prompts.ts:680-701`.
  - **Trigger & Root Cause:** `assessmentWriter` (`src/stages/writers.ts:86`) persists `stages["assessment"]`, while `AGENT_KNOWLEDGE_NEEDS` (`src/render/knowledge.ts:99,103,106,110,111`) queries `stage: "code-assessment"` (`undefined` for all 5 downstream roles, plus dead `"qa-agent"` at `:107`), and `buildImplementPrompt` (`src/prompts.ts:680-701`) omits `assessment?.docPath`.
  - **Remediation:** `P3` · `Wave 2B` (`TASK-2.3`) · `REQ-34-012` (`AC-12`).

- **`D-30` (`LOG-BUG-08`) — `[HIGH · LIVE IN v0.4.93]` Referenced Committed Specifications Overwritten Instead of Fast-Forwarded to Stage 9**
  - **Locations (`v0.4.93`):** `src/setup/spec-identity.ts:312-322`, `src/setup.ts:73-120`, `src/stages/index.ts:163-229`.
  - **Trigger & Root Cause:** `runSetup` detects `referencedSpecIdentifier` (`src/setup/spec-identity.ts:312-322`), yet `SUPER_DEV_WORKFLOW` (`src/stages/index.ts:163-229`) still runs Stages 2A–8 unconditionally unless manual `skipStages` is passed, overwriting committed spec markdown files (`2026-11-11` `261-step-dashboard-table-filters`).
  - **Remediation:** `P2` · `Wave 2A` (`TASK-2.2`) · `REQ-34-010` (`AC-10`). Validate committed 9-file specs (`01..34`) or v2 `spec-spine.json` `[NEW]` via `src/specs/spine-bridge.ts` `[NEW]` and fast-forward directly to `S4`.

- **`D-31` (`LOG-BUG-09`) — `[MEDIUM · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `bootstrapDependencies` Node Arm Checks Only Worktree Root, Lacks Online Fallback & Drops `nerr.stderr`**
  - **Locations (`v0.4.93`):** `src/setup/bootstrap.ts:26-138`.
  - **Trigger & Root Cause:** `v0.4.9` moved `bootstrapDependencies` to `src/setup/bootstrap.ts:26-138` and added Python `uv sync` + arm-scoped `try/catch`; **residual:** the Node arm (`:45-70`) inspects only root `package.json` (missing nested `frontend/`/`backend/` monorepo workspaces), has no online fallback when `--prefer-offline` (`:54-57`) misses local cache, and drops `nerr.stderr`.
  - **Remediation:** `P4` · `Wave 3` (`TASK-3.4`, owning `src/setup/bootstrap.ts`) · `REQ-34-018` (`AC-18`).

- **`D-32` (`BUG-RT-16`) — `[MEDIUM · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `summarizeSlug` Still Runs Before `findReusableSpec`, Ignores Model Override & Bypasses Budget/Runlog**
  - **Locations (`v0.4.93`):** `src/stages/setup.ts:25-35`, `src/agents/agent-runtime/runtime.ts:270-310`.
  - **Trigger & Root Cause:** `src/stages/setup.ts:25` now checks `!referencedSpecIdentifier(ctx.task, cwd)` and `src/agents/agent-runtime/runtime.ts:285-296` isolates `noExtensions: true, noSkills: true`, **but** `summarizeSlug` still runs before `findReusableSpec` (`src/setup/spec-identity.ts:250`), ignores `model` overrides, and bypasses `budget`/`events.jsonl` (replaced in Spec 34 by deterministic `0`-token `slugifyTask` at `S1.0`).
  - **Remediation:** `P2` · `Wave 2A` (`TASK-2.2`) · `REQ-34-007` (`AC-07`), `REQ-34-038` (`AC-38`).

- **`D-33` (`BUG-22`) — `[LOW · LIVE IN v0.4.93]` `specGroundingErrors` Checks Only Next.js `[...catchall]/route.*` Collisions**
  - **Locations (`v0.4.93`):** `src/doc-validators.ts:354-378`.
  - **Trigger & Root Cause:** `specGroundingErrors` enforces only a Next.js catch-all route check while ignoring nonexistent baseline paths in `filesModified` / `requireNotContains` or `createNew` vs `reuseAsIs` collisions.
  - **Remediation:** `P3` · `Wave 2B` (`TASK-2.3`) · `REQ-34-011` (`AC-11`).

---

#### Wave 3 — Wave-0 Sharded TDD, `RedSnapshotLock`, `PhaseIntegrityLock`, Build Gate Hardening & Prompt Consolidation (`D-34` .. `D-38`, `P4`)

- **`D-34` (`LOG-BUG-05`) — `[CRITICAL · FIXED IN v0.4.93]` Root-Go `runRedCheck` Uses `goPackageArg` (`./<pkgDir>`) With `go test -json`**
  - **Locations (`v0.4.93`):** `src/build-runner/conventions.ts:368-387,463-468`, `src/build-runner/gates/red-check.ts:1-393`.
  - **Status & Verification:** **FIXED upstream in `v0.3.31`.** `goPackageArg` in `src/build-runner/conventions.ts:382,463-468` converts `.go` targets to `./<pkgDir>` package paths under `go test -json`. Preserved intact and pinned via regression tests (`REQ-34-018` / `AC-18`).

- **`D-35` (`LOG-BUG-06`) — `[HIGH · FIXED / SUPERSEDED IN v0.4.93]` Go Greenfield Compile-RED Handled via `red-check.ts` + `allow-scaffold`**
  - **Locations (`v0.4.93`):** `src/build-runner/gates/red-check.ts:346-350,382-393`, `src/build-runner/conventions.ts:368-387`.
  - **Status & Verification:** **FIXED / SUPERSEDED upstream in `v0.3.31`.** Brittle `isGoGreenfieldBuildFailure` was deleted and replaced by structured `go test -json` compile-error classification (`redFailClosedUnknown` + `allow-scaffold`). Spec 34 pairs this with AST test-case baseline extraction when compile-RED targets cannot run runtime `--list` (`V-P1-13`, `REQ-34-018`, `REQ-34-043`).

- **`D-36` (`BUG-12`) — `[HIGH · FIXED IN v0.4.93]` Lexer-Based `stripCodeComments` Preserves Glob Strings & `#` Inside Literals**
  - **Locations (`v0.4.93`):** `src/build-runner/gates/deliverable.ts:668-746`.
  - **Status & Verification:** **FIXED upstream in `v0.3.62`.** `stripCodeComments` (`src/build-runner/gates/deliverable.ts:668-746`) tracks single/double/template strings and `HASH_COMMENT_EXTS` without mangling `"src/**/*.ts"`. Reused directly by `D-38` (`src/stages/implementation/red-snapshot.ts`).

- **`D-37` (`BUG-19` / `HACK-03`) — `[MEDIUM · LIVE IN v0.4.93]` `SYMBOL_PATTERNS` in `deliverable.ts:657-663` Passes Hollow Files With Bare `package` / `import` / `use`**
  - **Locations (`v0.4.93`):** `src/build-runner/gates/deliverable.ts:657-663`.
  - **Trigger & Root Cause:** `SYMBOL_PATTERNS` matches bare `\bpackage\b` (Go), `\b(?:export|import)\b` (TS/JS), `\b(?:def|class|import|from)\b` (Python), and `\b(?:pub|fn|struct|enum|trait|impl|mod|use)\b` (Rust), allowing empty `package main` or `import os` stubs to pass `computeSymbolGate`.
  - **Remediation:** `P4` · `Wave 3` (`TASK-3.4`, owning `src/build-runner/gates/deliverable.ts`) · `REQ-34-018` (`AC-18`).

- **`D-38` (`BUG-20` / `HACK-04`) — `[MEDIUM · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `ASSERTION_RE` in `red-snapshot.ts:37-67` Still Matches Bare `\bshould\b` on Unstripped Text**
  - **Locations (`v0.4.93`):** `src/stages/implementation/red-snapshot.ts:37-67`.
  - **Trigger & Root Cause:** `v0.3.85` added `ASSERTION_SURFACE_RE` ratchet for pre-existing tests, **but** `ASSERTION_RE` at `src/stages/implementation/red-snapshot.ts:37` still includes bare `\bshould\b` evaluated without `stripCodeComments` (`:67`), passing `it("should work", () => {})` or `// should` zero-assertion files.
  - **Remediation:** `P4` · `Wave 3` (`TASK-3.3`) · `REQ-34-017` (`AC-17`). Strip comments/strings via `stripCodeComments`, remove bare `\bshould\b`, and upgrade `src/stages/implementation/red-snapshot.ts` with SHA-256 `RedSnapshotLock`.

---

#### Wave 4 — Risk-Adaptive `Verify-DAG v2`, Hermetic `local-ci` Engine & Flight Recorder / Govern Layer (`D-39` .. `D-44`, `P5`, `P6` & `P7`)

- **`D-39` (`BUG-06`) — `[HIGH · LIVE IN v0.4.93]` `triageReviewFindings` vs. `HIGH_SEVERITY_RE` Regex Split Causes False `blocked-on-decisions` Aborts**
  - **Locations (`v0.4.93`):** `src/helpers.ts:376-415` (`:402`), `src/review-findings.ts:49`, `src/stages/verify/nodes.ts:108-175`.
  - **Trigger & Root Cause:** `HIGH_SEVERITY_RE` (`src/review-findings.ts:49`) includes `P0`, `P1`, `major`, `must-fix`, `serious`, `medium-high`, while `triageReviewFindings` (`src/helpers.ts:402`) uses `/^(critical|blocker|fatal|high|error|fail|reject)/`, leaving `fixNow = []` and tripping `blocked-on-decisions` in `src/stages/verify/nodes.ts:172`.
  - **Remediation:** `P5` · `Wave 4A` (`TASK-4.2`) · `REQ-34-021` (`AC-21`).

- **`D-40` (`BUG-07`) — `[HIGH · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `blocked-on-decisions` Skips `runJudge` & Live Stage 10 Still Lacks Inline HITL `runEscalation`**
  - **Locations (`v0.4.93`):** `src/stages/verify/evidence.ts:504-543`, `src/stages/verify/nodes.ts:108-185`.
  - **Trigger & Root Cause:** `v0.3.79 A3` (`src/stages/verify/evidence.ts:504-543`) wired `runJudge` on recurring content stagnation, **but** `blocked-on-decisions` (`src/stages/verify/nodes.ts:172`) bypasses `runJudge` and live `verificationConvergenceNode` still lacks `config.escalation`-aware inline HITL `runEscalation`.
  - **Remediation:** `P5` · `Wave 4A` (`TASK-4.5`) · `REQ-34-024` (`AC-24`).

- **`D-41` (`BUG-RT-11` + `BUG-17`) — `[HIGH · D-41a PARTIAL / D-41b LIVE IN v0.4.93]` Unfenced `.knowledge.json` & `learned` Injection (`D-41a`) & Broken `UiTestData`/`ApiTestData` Prompt/Schema Contract (`D-41b`)**
  - **Locations (`v0.4.93`):** `src/workflow/agent-call-assembly.ts:67-74`, `src/agents.ts:42-46`, `src/fence.ts:1-34`, `src/prompts.ts:837-849`, `src/render/schemas.ts:444-456`.
  - **Trigger & Root Cause:**
    - *`D-41a` (`PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE`, `Wave 3`):* `v0.3.64`/`v0.3.86` unified delegation + `src/child-guards/safety-guard.ts`, **but** `.knowledge.json` (`src/workflow/agent-call-assembly.ts:71`) and learned lessons (`src/agents.ts:44-45`) are still injected without `<untrusted-context>` fences (`src/fence.ts`).
    - *`D-41b` (`LIVE IN v0.4.93`, `Wave 3` / `Wave 4A`):* `buildUiTestPrompt` (`src/prompts.ts:840`, `flows (number)`) and `buildApiTestPrompt` (`src/prompts.ts:848`, `cases (number)`) contradict `UiTestData` (`src/render/schemas.ts:453`, `flows: Type.String()`) and `ApiTestData` (`src/render/schemas.ts:447`, `cases: Type.String()`) and omit `bdd?.docPath` + `title`/`date`.
  - **Remediation:** `P4` / `P5` · `Wave 3` (`TASK-3.2`/`TASK-3.5`) & `Wave 4A` (`TASK-4.3`) · `REQ-34-016`, `REQ-34-023`, `REQ-34-033` (`AC-16`, `AC-23`, `AC-33`).

- **`D-42` (`BUG-18`) — `[MEDIUM · PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE]` `detectServices` Inspects Only `package.json` & `candidatesFor` Appends Node Fallbacks to Non-Node APIs**
  - **Locations (`v0.4.93`):** `src/stages/lifecycle.ts:137-189,291-345,416-419`.
  - **Trigger & Root Cause:** `v0.3.86` added static-site server candidates (`:314-345`), positive-allowlisted `serviceCmdAllowed` (`:137-164`), and `sanitizeServiceEnv` (`:176-189`) — all of which Spec 34 preserves! **Residual:** `detectServices` (`src/stages/lifecycle.ts:291-312`) still returns early when `package.json` is absent, and `candidatesFor` (`:416-419`) still appends `npm start` / `node src/server.js` onto Go, Rust, and Python services.
  - **Remediation:** `P5` · `Wave 4A` (`TASK-4.3`) · `REQ-34-023` (`AC-23`).

- **`D-43` (`LOG-BUG-10` + `LOG-BUG-11` / `BUG-RT-13`) — `[HIGH/MEDIUM · D-43a LIVE / D-43b PARTIAL IN v0.4.93]` Unscoped `byLang["any"]` Cross-Repo Leakage (`D-43a`) & Retry/Stage/Duration/Lock Residuals in `cleanup.ts` (`D-43b`)**
  - **Locations (`v0.4.93`):** `src/nodes.ts:255-265`, `src/render/learned.ts:49-80`, `src/render/cleanup.ts:65-123`, `src/render/reflection.ts:93-133`.
  - **Trigger & Root Cause:**
    - *`D-43a` (`LIVE IN v0.4.93`):* `auditAppend` (`src/nodes.ts:261`) omits `agent`; `loadLearnedLessons` (`src/render/learned.ts:75-77`) broadcasts `byLang["any"]` across all repositories while ignoring `byLang[lang]` and `byStage` (note: `v0.3.90`'s `containsCanary` contamination guard at `src/render/learned.ts:49-59` MUST be preserved when migrating to `<repoSlug>`-scoped `learned.json` + `global-learned.json`!).
    - *`D-43b` (`PARTIALLY FIXED IN v0.4.93 — RESIDUAL LIVE`):* `Sweep-3 G10` fixed duplicate `updateStats()` in `src/render/reflection.ts:128-131` and `liveAuditPath` races; **4 live residuals remain in `src/render/cleanup.ts:65-123`:** `updateStats` counts retries only on `entry.gate?.pass === false` (`:90`), ingests synthetic `"stage": "run"` rows, sums parallel `durationMs`, and mutates learned storage without `{ pid, processStartEpochMs, ownerToken }` `.learned.lock` concurrency protection.
  - **Remediation:** `P7` · `Wave 4B` (`TASK-4.8` / `TASK-4.13`) · `REQ-34-030` (`AC-30`), `REQ-34-046` (`AC-46`).

- **`D-44` (`BUG-21`) — `[LOW · PARTIALLY FIXED IN v0.4.93 — DEAD EXPORTS LIVE]` Dead `reviewLoopNode`, `reviewStageNode` & `integrationLoopNode` Exports Survive in `src/stages/verify/`**
  - **Locations (`v0.4.93`):** `src/stages/verify/evidence.ts:298`, `src/stages/verify/steps.ts:463,529`, `src/stages/verify/nodes.ts:343`.
  - **Trigger & Root Cause:** Duplicate `testFailureCount` was consolidated in `src/stages/verify/evidence.ts:298`, **but** dead `reviewLoopNode` (`src/stages/verify/steps.ts:463`), `reviewStageNode` (`src/stages/verify/steps.ts:529`), and `integrationLoopNode` (`src/stages/verify/nodes.ts:343`) remain exported despite `SUPER_DEV_WORKFLOW` (`src/stages/index.ts:195,224`) running `verificationConvergenceNode`.
  - **Remediation:** `P5` · `Wave 4A` (`TASK-4.5`) · `REQ-34-020` (`AC-20`).

---

## 3. End-to-End SDLC Process Gaps (`GAP-1` .. `GAP-8`) & Runtime Architectural Deficiencies (`ARCH-GAP-1` .. `ARCH-GAP-12`)

### 3.1 Broken Information & Control Edges in `v0.4.93`

```
[1. setup (src/setup.ts:73-120 + src/setup/spec-identity.ts:250-322: ARCH-GAP-9 single-feature nextSpecNumber!)]
     │
     ▼
[1.5 classify] (taskType, uiScope ONLY — GAP-1: zero Tier 0..3 routing; ARCH-GAP-8: 18-stage waterfall,
     │          14x cold repo re-exploration & KV-cache busting via agents.ts:44, render.ts:439, convergence-ledger.ts:64!)
     ▼
[2. requirements ⇄ review] ◄── (GAP-2: openQuestions fails validators.ts:120-127 instead of HITL / Rulings!)
     │
     ▼
[3. bdd ⇄ review] ◄──────────── (ARCH-GAP-8: 6x prose Telephone Game + lossy knowledge.ts:95-115!)
     │
     ▼
[4. research loop] ◄─────────── (GAP-3: runs BEFORE debug & assessment in stages/index.ts:160-180;
     │                           D-19: node.ts:548 skips stall/HITL when review === undefined!)
     ▼
[5a. debug (if bug)] ─── X ──── (GAP-6: debug.rootCause NEVER passed to spec-writer or implementer!)
     │
     ▼
[5b. assessment] ─────── X ──── (D-29: .knowledge.json "code-assessment" key 100% dead in knowledge.ts:99-111;
     │                           ARCH-GAP-10: zero TestabilityAudit in schemas.ts;
     │                           ARCH-GAP-12: cold repo re-scan every run, zero repo-map.sqlite [NEW] or invariants.json [NEW]!)
     ▼
[6a. design ⇄ review] ─── X ─── (D-28: prompts.ts:351,356 reads design.docs vs docPath; GAP-4 & ARCH-GAP-10:
     │                           zero Day-1 5-surface TestabilityAndSeamsContract!)
     ▼
[6b. prototype] ──► [7. spec ⇄ review] (D-02: run-status.ts:82 replan mismatch; D-18: no mid-loop HITL or SpinePatch;
                         │              ARCH-GAP-9: zero FeatureDAG / FoundationSpine F0 split!)
                         ▼
         [9. implementation (src/stages/implementation/stage.ts: strictly serial phases — GAP-5; zero Wave 0 DFT spine)]
           ├─ RED: weak ASSERTION_RE (red-snapshot.ts:37, D-38), no PreToolUse/post-turn PhaseIntegrityLock (ARCH-GAP-11)
           ├─ GREEN: hollow SYMBOL_PATTERNS (deliverable.ts:657, D-37), unlocked runner configs & piped test exits
           └─ CLOSE: unguarded pipeline.implementation.summary when replanPending(state) is true (stage.ts:1400, D-15)
                         │
                         ▼
         [10/11. verificationConvergenceNode (src/stages/verify/nodes.ts:51-185)]
           ├─ budget-gated buildGateStep (steps.ts:166) + stale state.buildGate (nodes.ts:65, D-04b), severity split (D-39)
           ├─ ARCH-GAP-10 & ARCH-GAP-11: zero diff-hygiene, anti-cheat AST, entrypoint reachability, diff-hunk
           │  mutation, clean-room blind holdouts, statechart, blast-radius script, parity/perf, or RubFake sieve!
           └─ Node-only detectServices (lifecycle.ts:291, D-42) + broken UiTestData/ApiTestData (schemas.ts:447,453, D-41b)
                         │
                         ▼
         [12. docs (GAP-7: read-only!)] ──► [13/14. local merge WITHOUT hermetic local-ci or MergeRefinery
                         │                   (ARCH-GAP-6 & ARCH-GAP-9)]
                         ▼
         [post-run reflection -> learned.ts + cleanup.ts:21-58 (ARCH-GAP-7: prose-only rule accumulation;
           ARCH-GAP-12: rmSync deletes 46/48 runs; missing CAS .zst blobs & index.sqlite [NEW]; unscoped byLang["any"]!)]
```

### 3.2 Consolidated Gap Ledger (`v0.4.93` Anchors)

| ID | Category | Structural Deficiency (`v0.4.93` Ground Truth) | Target Pillar, Wave & Requirement |
|---|---|---|---|
| **`GAP-1`** | Ceremony Overload | Zero complexity tiering in `classifyStage` (`src/stages/writers.ts:398-458`): a read-only question (`Tier 0`) or 2-line bugfix (`Tier 1`) allocates a worktree and executes 17+ stages. | `P2` · `Wave 2A` · `REQ-34-007..009`, `REQ-34-031` |
| **`GAP-2`** | Clarification | `requirementsComplete` (`src/stages/artifact-convergence/validators.ts:119-127`) rejects non-empty `openQuestions` instead of routing to HITL Q&A or an autonomous `RulingsLedger`. | `P3` · `Wave 2A` · `REQ-34-014` |
| **`GAP-3`** | Inverted Graph | Stage 4 `research` (`src/stages/index.ts:168-174`) runs *before* `debug` and `assessment`, researching blindly without dependency versions or root cause. | `P3` · `Wave 2A`/`2B` · `REQ-34-011` |
| **`GAP-4`** | Design Signal | `DesignData` (`src/render/schemas.ts:384-415`) omits structured `TestabilityAndSeamsContract` (`Providers`, `Prod* + Fake*`, 5-surface hooks) and phase wave dependencies. | `P3` / `P4` · `Wave 2A`–`3` · `REQ-34-011`, `REQ-34-015`, `REQ-34-040` |
| **`GAP-5`** | Serial Monolith | `src/stages/implementation/stage.ts:90-1390` runs phases strictly serially without a `Wave 0` shared-contract/DFT lock or disjoint-`ownsFiles` parallel sub-worktrees. | `P4` · `Wave 3` · `REQ-34-015` |
| **`GAP-6`** | Context Loss | `debug.rootCause` (`src/prompts.ts:307-309`) never reaches `spec-writer` or `implementer`; Phase N receives bloated prose instead of sharded `<specDir>/briefs/${slice.id}-brief.md` `[NEW]`. | `P3` / `P4` · `Wave 2B`–`3` · `REQ-34-011`, `REQ-34-016` |
| **`GAP-7`** | Dead Docs Stage | `docsWriter` (`src/stages/writers.ts:279-287`) runs `source-read-only`, unable to merge `DeltaSpec` into `docs/specs/<domain>/spec.md` `[NEW]`. | `P3` / `P6` · `Wave 2B` & `4B` · `REQ-34-013`, `REQ-34-025` |
| **`GAP-8`** | Loop Divergence | Four separate convergence loops (`gate()` in `src/nodes.ts`, `src/stages/artifact-convergence/node.ts`, `src/stages/spec-convergence.ts`, `src/stages/verify/nodes.ts`) diverge on stall/Premise/Qwen3.8 thinking-starvation recovery. | `P7` · `Wave 1` · `REQ-34-028` |
| **`ARCH-GAP-1`** | Passive DAG | `EDGES` (`src/graph/edges.ts:56-86`) is passive; `SUPER_DEV_WORKFLOW` (`src/stages/index.ts:224`) is a flat `{ tolerant: true }` sequence over untyped `state.__*` keys (`src/types.ts`). | `P1` / `P2` · `Wave 1`–`2A` · `REQ-34-002`, `REQ-34-008` |
| **`ARCH-GAP-2`** | Global State | Module-level mutable singletons (`activeRun`/`inFlight` in `src/extension.ts:66-72`, `heldRunLockPath` in `src/setup/run-lock.ts:20`, `activeTracker` in `src/tracking.ts:630`, `seqCache` in `src/runlog.ts:158`, `signatureCalls`/`runCalls` in `src/stages/judge.ts:168-169`, `process.env` mutation in `src/setup/env-files.ts:18-36`) block concurrent `FeatureDAG` lanes. | `P1` · `Wave 1` · `REQ-34-006`, `REQ-34-034` |
| **`ARCH-GAP-3`** | Write-Only Team Bus | `src/team/messages.ts` writes `messages.jsonl` unread by replanned writers, and cross-stage `RouteBackSignal` (`src/routing/walker.ts:261-306`) lacks 4-state `checkpoint-rollback.ts` git `HEAD` rewind. | `P7` · `Wave 1` · `REQ-34-029` |
| **`ARCH-GAP-4`** | Context Rot | Unbounded `.user-notes.json` and `.knowledge.json` (`src/workflow/agent-call-assembly.ts:67-86`) and `learned` lessons (`src/agents.ts:44`) inject without `<untrusted-context>` fences (`src/fence.ts`). | `P4` · `Wave 3` · `REQ-34-016`, `REQ-34-033` |
| **`ARCH-GAP-5`** | Partial Telemetry | While `v0.3.68..v0.3.90` added `src/workflow/usage-accounting.ts` and `src/evolution/eval-layer/index.ts`, `pi-agent-core-backend.ts` lacks full cache/reasoning/TTFT attribution, operator subcommands (`inspect`, `insights`, `logs`, `eval no-prose`) lack synchronous non-LLM routing in `src/extension.ts:598-619`, and postmortem replay (`src/evolution/eval-layer/postmortem-replay.ts` `[NEW]`) is unbuilt. | `P7` · `Wave 4B` · `REQ-34-030` |
| **`ARCH-GAP-6`** | Zero Polymorphic Local CI | `src/stages/lifecycle.ts:291-425` spawns only bare `package.json`/static dev servers, lacking 5-surface hermetic `local-ci` (`WebComposeAdapter` Docker-NDJSON / Podman-JSON `!override` isolation, `MobileEmulatorAdapter` `-read-only` Android / `simctl clone` iOS, `DesktopNativeAdapter` PID-bound `AXUIElement` / `xvfb-run` / `FlaUI.UIA3`, `CliPtyAdapter` & `LibraryPackageAdapter`, `LOCAL_CI_EXIT_CODES` `{0, 2..7, 64}`, and `~/.super-dev/active-leases.json` `[NEW]` post-`SIGKILL` orphan reaping). | `P6` · `Wave 4B` · `REQ-34-025..027` |
| **`ARCH-GAP-7`** | Prose-Only Rules | Architectural invariants and reflection lessons (`src/prompts.ts`, `agents/*.md`, `src/render/learned.ts`, `src/render/reflection.ts`) accumulate prose instead of synthesizing `Wave 0` AST/lint checks (`src/stages/implementation/lint-synthesizer.ts` `[NEW]`, ESLint v9 flat-config / `ast-grep`), enforcing self-hosting `src/lint/harness-invariants.ts` `[NEW]`, promoting `>= 2`-hit mistake classes via `src/lint/rule-promoter.ts` `[NEW]`, and auditing prose via `src/evolution/eval-layer/ablation.ts` `[NEW]`. | `P4` / `P7` · `Wave 3` & `Wave 4B` · `REQ-34-036`, `REQ-34-037` |
| **`ARCH-GAP-8`** | Stage Topology & KV-Cache | `src/stages/index.ts:160-224` executes an 18-stage serial waterfall with 14x cold repo re-exploration, 6-file prose duplication (unbridged to single-source `spec-spine.json` `[NEW]` via `src/specs/spine-bridge.ts` `[NEW]`), and KV-cache busting (`src/agents.ts:44` injecting `{role, stage}` lessons into system prompts, unsorted dynamic/MCP `2026-07-28` tool catalogs, and `src/render/render.ts:439` / `src/convergence-ledger.ts:64` timestamps). | `P2` / `P3` / `P4` · `Wave 2A` · `REQ-34-038` (`AC-38`) |
| **`ARCH-GAP-9`** | Multi-Feature Bottleneck | `src/setup.ts:103-115` and `src/setup/spec-identity.ts:250-322` force multi-capability epics through a single spec and worktree without post-`S1` `FeatureDAG` (`epic-dag.json`), `FoundationSpine F0` hub decoupling, leaf-only `HostResourceGovernor` + `orphan-reaper.ts` `[NEW]`, or Bors-style `MergeRefinery` (`git merge-tree --write-tree` + `git commit-tree` + `canReuseProof`). | `P2` / `P3` / `P4` · `Wave 2B` · `REQ-34-039` (`AC-39`) |
| **`ARCH-GAP-10`** | Testability & SOTA Verify | `src/render/schemas.ts` lacks discriminated 5-surface `TestabilityAndSeamsContract` (supporting `kind: "not-applicable"` for `library-sdk` / stateless `cli-tui` per `V-P1-14`), and `src/stages/verify/nodes.ts` lacks `Verify-DAG v2` (`diff-hygiene`, `mutation-gate`, clean-room `blind-holdout`, `statechart-gate`, `blast-radius-gate`, `parity-benchmark-gate`, `rubfake-sieve`, and `P5` `CHECKER_DEGRADED` isolation). | `P4` / `P5` · `Wave 3` & `Wave 4A` · `REQ-34-040`..`REQ-34-042` (`AC-40`..`AC-42`) |
| **`ARCH-GAP-11`** | False-Green & Anti-Cheat | `src/child-guards/safety-guard.ts:114-175` lacks `PreToolUse` + post-turn `verifyPhaseIntegrityPostTurn` (`src/stages/implementation/phase-integrity-lock.ts` `[NEW]`) freezing RED/E2E tests, expanded `HARNESS_CONFIG_LOCK_PATTERNS`, and `ownsFiles`, blocking `|| true` / un-`pipefail`ed pipes, and enforcing `verifyTestInventorySuperset` (`["vitest", "list", ...filters, "--json"]` strictly last + compile-RED AST baseline per `V-P1-13`); Stage 10 lacks `V0.2` `anti-cheat-ast.ts` `[NEW]` and `V0.3` `reachability-gate.ts` `[NEW]`. | `P4` / `P5` · `Wave 3` & `Wave 4A` · `REQ-34-043`..`REQ-34-044` (`AC-43`..`AC-44`) |
| **`ARCH-GAP-12`** | Observability & Continuity | `cleanupOldRuns()` (`src/render/cleanup.ts:21-58`) `rmSync`s `46/48` historical runs without cold `.flight.zst` archival; `src/agents/delegation-backend.ts`, `src/agents/pi-agent-core-backend.ts`, and child sessions lack `DEFAULT_CAPTURE_MODE = "full"` (`SECRET_ENV_NAME_RE`-masked, `16 MiB`-capped) CAS `.zst` capture (`src/child-guards/telemetry-guard.ts` `[NEW]`), `DatabaseSync` `{ timeout: 5_000 }` `~/.super-dev/index.sqlite` `[NEW]`, and 5-scope zero-WAL-residue `purgeFlightRecorderData`; and Iteration `1..30` lacks `repo-map.sqlite` `[NEW]`, single-writer `.super-dev/invariants.json` `[NEW]` `syncCommit` tombstones, `features/*.md` `[NEW]` upkeep, and `<repoSlug>`-scoped `learned.json` `[NEW]`. | `P3` / `P7` · `Wave 2A` & `Wave 4B` · `REQ-34-045`..`REQ-34-046` (`AC-45`..`AC-46`) |

---

## 4. Prompt-vs-Runtime Contradictions, Agent Roster (`34 -> 35`) & Reward-Hacking Vectors

### 4.1 `v0.4.93` Agent Inventory (`34` Top-Level `agents/*.md` [`31` Registered + `3` Dead] + `5` `agents/lang/*.md` -> `35` Registered)

- **`31` Registered Active Role Manifests in `src/agents/register-agents.ts:108-147` (`tests/register-agents.test.ts:89` `toBe(31)`):** `task-classifier`, `requirements-clarifier`, `requirements-reviewer`, `bdd-scenario-writer`, `bdd-reviewer`, `research-agent`, `debug-analyzer`, `code-assessor`, `product-designer`, `ui-ux-designer`, `architecture-improver`, `architecture-designer`, `design-reviewer`, `spec-writer`, `spec-reviewer`, `implementer`, `tdd-guide`, `code-reviewer`, `adversarial-reviewer`, `judge`, `red-boundary-classifier`, `tdd-coverage-classifier`, `docs-executor`, `orchestrator`, `reflection`, `replan-lead`, `post-mortem` (`v0.3.69`), `eval-scorer` (`v0.3.90`), `prototype-runner`, `api-tester`, `ui-tester` — paired with `5` language overlays (`agents/lang/backend.md`, `agents/lang/frontend.md`, `agents/lang/go.md`, `agents/lang/python.md`, `agents/lang/rust.md`). Every `agents/*.md` manifest in `v0.4.93` carries a mandatory `## Reading discipline (v0.4.15)` section (`AGENTS.md` `P11`) that MUST be preserved across edits and included in all `[NEW]` manifests.
- **`3` Dead Unregistered Role Manifests on Disk (Retire in `Wave 3` `TASK-3.5`, `REQ-34-019`):**
  1. `agents/qa-agent.md` (`89` lines) + unused `buildQaPrompt` (`src/prompts.ts:702-705`) + dead entry in `src/render/knowledge.ts:107`: `0` production callers (`runBuildGate` replaced it).
  2. `agents/build-cleaner.md` (`45` lines): `0` references in `src/` (replaced by deterministic `cleanup()` in `src/helpers.ts:465`).
  3. `agents/handoff-writer.md` (`63` lines): `0` references anywhere in `src/`.
- **`1` Severely Miswired Role Manifest (Narrow in `Wave 3`, `REQ-34-019`):**
  4. `agents/orchestrator.md` (`43` lines): Lines `8-18` instruct **Stage 1 Setup** (`git fetch`, `git worktree add .worktree/{spec_identifier}`, `SetupControl` JSON — handled deterministically in `src/setup.ts`), yet it is dispatched for **Stage 9 Summary** (`src/stages/implementation/stage.ts:1402`) and **Stage 14 Merge** (`src/stages/writers.ts:289-295`)! Narrow strictly to real git merge-conflict resolution.
- **`4` `[NEW]` Specialist Manifests Added in `Wave 3` (`34 - 3 + 4 = 35` Registered in `REGISTERED_AGENTS`, Updating `tests/register-agents.test.ts` `toBe(35)`):**
  1. `agents/red-test-reviewer.md` `[NEW]` (registered in `READ_ONLY_AGENTS` without `bash` per `v0.3.92`, unified with `src/stages/implementation/red-review-join.ts`, enforcing the Two-Edit DFT rubric).
  2. `agents/blind-verifier.md` `[NEW]` (`V2a` clean-room holdout/EARS-PBT author isolated in `.super-dev/runs/<runId>/holdout-cleanroom/` `[NEW]` with `bash` hard-blocked).
  3. `agents/interrogator.md` `[NEW]` (`V4` execution-gated `/interrogate` analyst emitting discriminated `InterrogateFindingSchema`).
  4. `agents/ci-doctor.md` `[NEW]` (`S5` bounded `local-ci` failure diagnostician consuming ANSI-sanitized `<untrusted-context source="local-ci-logs">`).

### 4.2 11 Verified Prompt-vs-Runtime Contradictions (`PROMPT-01` .. `PROMPT-11`, Verified Live in `v0.4.93`)

| ID | Agent / Prompt File (`v0.4.93`) | System Prompt Instruction | Runtime / Validator Reality | Failure Consequence |
|---|---|---|---|---|
| `PROMPT-01` | `agents/spec-writer.md:33` vs `src/prompts.ts:378` | *"Write the three documents to `{spec_directory}/{output_filenames[0..2]}` ... then call `structured_output`."* | `src/prompts.ts:378` & `READ_ONLY_TOOLS` (`src/agents/register-agents.ts:46`) forbid writing files; `renderAndWrite` renders them. | Wastes turns attempting forbidden writes or hallucinates paths. |
| `PROMPT-02` | `agents/architecture-improver.md:40-46` vs `src/prompts.ts:316-334` | *"Grilling Loop: For selected candidate, walk the design tree with user... Write the architecture improvement document..."* | Single-shot headless `source-read-only` call; `DesignData` (`src/render/schemas.ts:384`) has no `CAND-NNN` fields. | Model tries interactive grilling or drops deepening structure. |
| `PROMPT-03` | `agents/prototype-runner.md:26` vs `src/prompts.ts:351` | *"8. Emit Signal: `PROTOTYPE_COMPLETE`, `PROTOTYPE_COMPLETE_WITH_CAVEATS`, ..."* | `src/prompts.ts:351` & `src/render/schemas.ts:420`: *"verdict MUST be `pass` or `fail`. Never `PROTOTYPE_COMPLETE`."* | Postmortem-0001 28-round livelock instruction still live in system prompt. |
| `PROMPT-04` | `agents/requirements-clarifier.md:11-39` vs `src/prompts.ts:250-269` | *"Ask exactly ONE question per turn with a recommended answer..."* | Single-turn call; `requirementsComplete` (`src/stages/artifact-convergence/validators.ts:119-127`) fails gate on non-empty `openQuestions`. | Model fails control extraction asking a question or hallucinates answers. |
| `PROMPT-05` | `agents/architecture-designer.md:26`, `agents/product-designer.md:23-25`, `agents/ui-ux-designer.md:21` | *"Invoke architecture-designer / ui-ux-designer"* and *"Wait for user selection"*. | Delegated child agent has no nested subagent tool and no interactive UI channel. | Hallucinated tool calls or stalled single-turn output. |
| `PROMPT-06` | `agents/tdd-guide.md:37` vs `src/prompts.ts:492-560` vs `agents/lang/rust.md:14` | `agents/tdd-guide.md:37` allows declaration stubs during RED. | `agents/lang/rust.md:14` & `src/stages/implementation/red-boundary.ts` restrict production edits unless `scaffoldPlan` / `allow-scaffold` is active. | Contradictory RED boundary instructions across language overlays. |
| `PROMPT-07` | `agents/judge.md:13-17` vs `src/stages/judge.ts:42` | Lists only 5 routes (`re-author-tests`, `challenge-test`, `fix-environment`, `continue`, `escalate-now`). | `JUDGE_ROUTES` (`src/stages/judge.ts:42`) & `src/prompts.ts:745` define 8 routes (adding `implementer-retry`, `replan-upstream`, `allow-scaffold`). | Biases Judge away from 3 active recovery routes. |
| `PROMPT-08` | `agents/docs-executor.md:17,36-47` vs `src/prompts.ts:850-852` | Mandates editing Task List, Implementation Plan, Spec, and `workflow-tracking.json`. | `docsWriter` (`src/stages/writers.ts:279`) runs `source-read-only`; `src/prompts.ts:850` forbids project doc edits. | Wasted tool errors trying to mutate read-only files. |
| `PROMPT-09` | `agents/code-reviewer.md:38` vs `src/stages/implementation/red-review-join.ts:1-120` & `src/helpers.ts:343` | Demands `Blocked / Changes Requested / Approved` + 9 code dimensions; `src/helpers.ts:343` reads missing `dimensionsCovered`. | Reused for RED test review expecting `"strong" | "weak"`; `CodeReviewData` (`src/render/schemas.ts:345`) lacks `dimensionsCovered`. | Causes `red-review-rejected` loops (`2026-08-19T02-01-12`) and dead `dimensionsCovered: []`. |
| `PROMPT-10` | `src/prompts.ts:612,791-835` (`buildFixPrompt`) vs `src/stages/verify/steps.ts:220-290` | Appends `GIT_CROSSCHECK_WARNING` and asks fixer to manually edit `*-implementation-summary.md`. | `fixStepReview` does not run `computeChangeGate` on summary docs and `*-implementation-summary.md` is template-rendered. | Misleading threat + manual edits to rendered summary docs. |
| `PROMPT-11` | `skills/super-dev/SKILL.md:3,18` & `docs/usage.md:38,72` | `SKILL.md:3,18` claims *"30 specialist agents spawned directly as `pi` subprocesses"*; `docs/usage.md:38,72` claims `v0.2.1` and Stage `QA`. | Repo is at `v0.4.93` (`31 -> 35` registered agents on `pi-subagents` delegation), and `qa-agent` is retired. | Stale operator & skill documentation. |

### 4.3 Reward-Hacking & Test-Gaming Vectors (`HACK-01` .. `HACK-04`, `v0.4.93` Anchors)

1. **`HACK-01` — Implementer Blindness to `requireNotContains` (`src/prompts.ts:688-695`):** `buildImplementPrompt` injects `requireFiles` and `requireContains` while omitting `requireNotContains`, guaranteeing Attempt-1 violations (`REQ-34-016`, `REQ-34-019`).
2. **`HACK-02` — Unverified Research "Unavailable" Escape Hatch (`src/stages/artifact-convergence/validators.ts:88-100,166`):** `researchUnavailableDisclosure` lets `research-agent` pass `researchComplete` with `sources: []` merely by claiming `"tool unavailable"` in prose without runtime verification of tool failures (`REQ-34-032`).
3. **`HACK-03` — Hollow File Symbol Gate (`src/build-runner/gates/deliverable.ts:657-663`, `D-37`):** Bare `package main`, `import os`, `use std::fmt;`, or `export {};` passes `computeSymbolGate` (`REQ-34-018`).
4. **`HACK-04` — Title-Only Assertion Gate & Post-Hoc-Only RED Snapshot (`src/stages/implementation/red-snapshot.ts:37-67`, `D-38`):** Bare `\bshould\b` in test titles passes `assertionPresenceGaps`, and accepted RED tests/configs lack `PreToolUse` + post-turn `verifyPhaseIntegrityPostTurn` SHA-256 locking (`REQ-34-017`, `REQ-34-043`).

---

## 5. Master Wave 0–4 Remediation Rollup (`0.4.94 -> 0.5.1`)

| Delivery Wave & Target Version | Primary Focus | Live / Residual Dossier Items Remediated (`9` Fixed Upstream Preserved) | Governing Requirements (`01-requirements.md`) |
|---|---|---|---|
| **`Wave 0` (`v0.4.94`)** | P0 Stop-Bleeding, `StageOutcome<T>`, `RouteBackSignal` Alignment & Hermetic Test Restoration | `D-01`, `D-02`, `D-03` *(residual)*, `D-04a` *(`nodes.ts:904`)*, `D-05`, `D-06` *(+ `node.ts:271`)*, `D-09` *(+ `verification-fix-commit.test.ts:100`)*, `D-26` *(reverse fence scan)*; pins `D-07`, `D-08` & excludes `.super-dev/runs/` | `REQ-34-001`..`REQ-34-005` (`AC-01`..`AC-05`) |
| **`Wave 1` (`v0.4.95`)** | `RunContext`, Leaf Contract Schemas, CAS Store, Unified `ConvergenceEngine` + `premise-check`, `checkpoint-rollback.ts` 4-State Rewind & `upstream-watch.md` Reconciliation | `D-10`..`D-12`, `D-14`..`D-20`, `D-22`, `D-23` *(+ `walker.ts:159`)*, `D-24`, `D-27a`, `GAP-8`, `ARCH-GAP-1`..`3`; pins `D-13`, `D-21` & reconciles `docs/upstream-watch.md` (`pi-subagents@0.88.1` C1–C6) | `REQ-34-001`, `REQ-34-003`, `REQ-34-005`..`REQ-34-006`, `REQ-34-028`..`REQ-34-029` (`AC-01`,`03`,`05`,`06`,`28`,`29`) |
| **`Wave 2A` (`v0.4.96`) & `Wave 2B` (`v0.4.97`)** | `S1..S6` Topology (`context-pack` -> `playbook-router`), `spec-spine.json` `[NEW]` + `spine-bridge.ts` `[NEW]`, Layer-0..3 KV-Cache + MCP `2026-07-28`, Continuity Engine, `DeltaSpec` & `FeatureDAG` + `orphan-reaper` + `MergeRefinery` | `D-17` (`escalateTier`), `D-28`..`D-30`, `D-32`..`D-33`, `GAP-1`..`GAP-4`, `GAP-6`..`GAP-7`, `ARCH-GAP-8`, `ARCH-GAP-9`, `ARCH-GAP-12` *(continuity half)* | `REQ-34-007`..`REQ-34-014`, `REQ-34-031`, `REQ-34-038`, `REQ-34-039`, `REQ-34-046` (`AC-07`..`AC-14`, `AC-31`, `AC-38`, `AC-39`, `AC-46`) |
| **`Wave 3` (`v0.4.98`)** | `Wave 0` DFT Spine, ESLint v9 / `ast-grep` `lint-synthesizer`, `stages/implementation/*` (`KNOWN_PARTS`), `PhaseIntegrityLock` + Post-Turn Backstop + Enumerated Test Listers, `bootstrap.ts` / `deliverable.ts` Hardening & `34 -> 35` Agent Roster | `D-31` *(residual)*, `D-37`, `D-38` *(residual)*, `D-41a` *(fencing)*, `GAP-5`, `ARCH-GAP-4`, `ARCH-GAP-7` *(`Wave 0`)*, `ARCH-GAP-10` *(DFT)*, `ARCH-GAP-11` *(`PhaseIntegrityLock`)*, `PROMPT-01`..`11`, `HACK-01`..`04`; pins `D-34`..`D-36` | `REQ-34-015`..`REQ-34-019`, `REQ-34-033`, `REQ-34-036`, `REQ-34-040`, `REQ-34-043` (`AC-15`..`AC-19`, `AC-33`, `AC-36`, `AC-40`, `AC-43`) |
| **`Wave 4A` (`v0.4.99`) & `Wave 4B` (`v0.5.1`)** | `Verify-DAG v2` (`V0..V5` + `P5` `CHECKER_DEGRADED` + Clean-Room `blind-verifier`), Polymorphic 5-Surface `local-ci` (`{0, 2..7, 64}`), `DatabaseSync` `busy_timeout=5000` Flight Recorder + Synchronous CLI Subcommands, `src/evolution/eval-layer/postmortem-replay.ts` `[NEW]` + `src/evolution/eval-layer/ablation.ts` `[NEW]` & `tsconfig.build.json` `[NEW]` | `D-04b`, `D-25` *(`extension/escalation.ts`)*, `D-27b`, `D-39`..`D-40`, `D-41b`, `D-42`, `D-43a`, `D-43b` *(4 `cleanup.ts` residuals)*, `D-44` *(dead exports)*, `ARCH-GAP-5`..`7`, `ARCH-GAP-10`..`12` | `REQ-34-020`..`REQ-34-027`, `REQ-34-030`, `REQ-34-032`, `REQ-34-034`..`REQ-34-035`, `REQ-34-037`, `REQ-34-041`..`REQ-34-042`, `REQ-34-044`..`REQ-34-045` (`AC-20`..`AC-27`, `AC-30`, `AC-32`, `AC-34`..`AC-35`, `AC-37`, `AC-41`..`AC-42`, `AC-44`..`AC-45`) |
