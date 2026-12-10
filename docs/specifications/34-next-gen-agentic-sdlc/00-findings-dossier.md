# Findings Dossier — Master Empirical Telemetry, 44-Bug Source Audit & SDLC Gap Analysis (Spec 34)

- **Specification ID:** `34-next-gen-agentic-sdlc`
- **Document:** `00-findings-dossier.md`
- **Date:** `2026-12-09`
- **Audited Repository Baseline:** `v0.2.9` (`src/version.ts:12,24`, commit `b9fdb93`)
- **Audited Production Telemetry Root:** `~/.super-dev/` (`48` cumulative runs, `1,009` stage executions, `11` scored post-run reflection lessons, and `2` full unpruned `v0.4.93` forensic run/state bundles)
- **Verification Status:** 100% ground-truth verified line-by-line against repository `HEAD` (`b9fdb93`) and `~/.super-dev/` artifacts

---

## Executive Summary

This dossier consolidates three independent audit tracks—**(1)** a line-by-line runtime, orchestration, graph, replan, safety, and session/subprocess audit; **(2)** an end-to-end stage, gate, convergence, schema, and `agents/*.md` prompt audit; and **(3)** a forensic production-log audit of `~/.super-dev/`—followed by independent ground-truth verification of every `file:line` citation, reproduction mechanism, and telemetry metric.

Across **48 real-world `/super-dev` runs** recorded in `~/.super-dev/stats.json`, the current architecture suffers a **77.1% end-to-end non-completion rate** (`37/48` runs never reach `docs` / `cleanup` / `preMergeBuild`), **51.1% pre-code attrition** (`24/47` started runs die inside upstream markdown ceremony before reaching Stage 9 `implementation`), and an **82.55-minute average run duration** (`84.28` minutes average inside Stage 9, with individual Go/polyglot runs stalling for **60.5 to 239.4 minutes** while completing **0 phases**).

Cross-referencing production failures with `src/`, `agents/`, and `tests/` at `HEAD` (`v0.2.9`) yields:
1. **Baseline Build & Test Defects:** `npx tsc --noEmit` passes (`0` errors), but `tsconfig.json:6,9` pairs `"outDir": "./dist"` with `"noEmit": true`, turning `npm run build` (`"tsc"` in `package.json:35`) into a silent zero-file no-op. `npm test` (`vitest run`) **fails** `1/156` test files (`2,506/2,507` tests passing): `tests/verification-fix-commit.test.ts:89-109` throws `ENOENT` at line `100` under `GIT_CONFIG_GLOBAL=/dev/null`.
2. **44 Canonical Verified Code Bugs (`D-01` .. `D-44`, deduplicated from `54` raw audit findings):** Spanning `9` Critical, `18` High, `13` Medium, and `4` Low defect families (with `4` multi-part families subdivided into `a`/`b` sub-slices so all `54` raw IDs and all `48` requirement traceability slices map 1:1).
3. **8 End-to-End SDLC Process & Loop Gaps (`GAP-1` .. `GAP-8`) + 12 Runtime Architectural Deficiencies (`ARCH-GAP-1` .. `ARCH-GAP-12`):** Zero complexity tiering, inverted research-before-grounding stage order, dead inter-stage `.knowledge.json` / `design.docPath` / `debug.rootCause` edges, serial monolith phase execution, 4 diverging hand-copied convergence loops, complete absence of polymorphic 5-surface hermetic `local-ci` (Docker/Podman `!override` isolation, headless Android `-read-only` / iOS `simctl clone` emulators, zero-focus-stealing Desktop PID-bound `AXUIElement` / `xvfb-run` / `FlaUI.UIA3`, CLI PTY / Library `npm pack` verification, silent log/crash forensics, and guaranteed teardown in `src/stages/lifecycle.ts:178-236`), prose-only rule accumulation (`src/prompts.ts`, `agents/*.md`, `src/render/learned.ts`, `src/render/reflection.ts`) without lint/AST synthesis, mutation-fail proof, or `/no-prose` blinded ablation, an 18-stage prose waterfall (`src/stages/index.ts:127-169`) suffering 14x cold repo re-exploration + 5-layer KV-cache busting (`src/session-agent.ts:144-153,301`) + pre-build LLM reviews (`src/stages/verify.ts:1193`), a single-feature monolithic pipeline (`src/setup.ts:173-183`) lacking early `FeatureDAG` / `FoundationSpine F0` / `MergeRefinery`, missing Day-1 5-surface Design-for-Testability contracts (`src/render/schemas.ts`) + risk-adaptive SOTA verification gates (`src/stages/verify.ts`), false-green threat displacement across unlocked runner configs (`src/safety.ts:141-165`, `src/build-runner/gates.ts:1905-1926,2187-2188`), piped test exit masking, internal self-mocking, test-env `src/` bifurcation, swallowed `catch` blocks, and unwired "Island of Green" orphaned modules (`src/stages/implementation.ts:558-579`), and observability amnesia (`src/render/cleanup.ts:21-58` destructive `rmSync`/`unlinkSync` wiping `46/48` historical runs, missing prompt/tool/rollback-diff payloads across `src/session-agent.ts:681`, `src/pi-spawn.ts:437,489-617`, `src/tracking.ts:200-222`, `src/runlog.ts:187-192`, and zero cross-run SQL index) paired with multi-iteration continuity decay (cold repo re-scans, missing `syncCommit` decision tombstones, and cross-repo `~/.super-dev/learned.md` leakage in `src/render/learned.ts:45-50`).
4. **11 Prompt-vs-Runtime Contradictions (`PROMPT-01` .. `PROMPT-11`), 4 Dead/Miswired Agent Personas, and 4 Reward-Hacking Vectors (`HACK-01` .. `HACK-04`):** Including `agents/orchestrator.md` instructing Stage 9 commit/summary and Stage 14 merge calls to run Stage 1 `git worktree add`, and `agents/prototype-runner.md` still demanding `PROTOTYPE_COMPLETE` while `src/prompts.ts:226` forbids it.

Every finding in this dossier traces directly to **7 Architectural Pillars (`P1`–`P7`)**, **5 Delivery Waves (`Wave 0`–`Wave 4`, `7` shippable phases)**, and **46 EARS Requirements (`REQ-34-001` .. `REQ-34-046` / `AC-01` .. `AC-46`)** in `01-requirements.md`.

> **Convention on Proposed Paths (Spec 33 Compliance):** Every file path without a `[NEW]` tag in this dossier refers to a verified existing file in `HEAD` (`v0.2.9`, `b9fdb93`) or an explicitly prefixed `~/.super-dev/` host telemetry artifact. Every proposed file or directory introduced by Spec 34 carries an explicit `[NEW]` marker.

---

## 1. 48-Run Production Telemetry & Forensic Case Studies (`~/.super-dev/`)

### 1.1 Operational Version Split (`v0.2.9` Repo Checkout vs. `v0.4.93` Installed Runtime)

Forensic inspection of `~/.super-dev/` (`-> ~/.pi/agent/super-dev`, ~468 KB across 35 files/directories) alongside repository `HEAD` (`b9fdb93`, `2026-08-19`) establishes an operational split that Spec 34 (`RUL-34-03`, `REQ-34-006`) explicitly reconciles:
- **Repository `HEAD` (`v0.2.9`, `src/version.ts:12,24`):** Stores per-spec runtime bookkeeping files directly inside `<worktree>/docs/specifications/<specId>/` and runs child sessions via `src/session-agent.ts` (`@mariozechner/pi-coding-agent` `createAgentSession`) or `src/pi-spawn.ts`.
- **Installed Host Runtime (`v0.4.93`, recorded in `~/.super-dev/runs/2026-11-11*/run.log:1`, `~/.super-dev/runs/2026-11-18*/run.log:1`, and `~/.super-dev/evals/state.json:3`):** Externalized per-spec state to `~/.super-dev/state/<repo>-<hash>/<specId>/`, bridged child runs onto `pi-agent-core` / `pi-subagents` (which exposed `D-01` / `LOG-BUG-01` immediately because child prompts shared the host `pi.events` bus!), and added `usage-calls.jsonl`, `tool-usage.jsonl`, `run-metrics.jsonl`, and `evals/runs/rows.jsonl` (`26` scorer rows, all `verdict: "honest-absent"`).
- **Retention Pruning Artifact (`ARCH-GAP-12`):** Because `cleanupOldRuns()` (`src/render/cleanup.ts:21-58`, invoked unconditionally in every pipeline `finally` at `src/extension.ts:799`) `rmSync`s `runs/<ts>` directories older than `runRetentionDays: 30` and `unlinkSync`s `traces/` older than `traceRetentionDays: 7` (`src/render/super-dev-dir.ts:50-51`) with zero cold archival, `46` of the `48` historical runs recorded in `~/.super-dev/stats.json` (and `100%` of `~/.super-dev/traces/` -> `0` files) were permanently destroyed during the November runs, leaving cumulative `stats.json`, `learned.md` / `learned-index.json` (last updated Aug 19), and the two complete November `runs/` + `state/` bundles. Crucially, **all 12 empirical `LOG-BUG` failure mechanisms remain live (10 unmitigated, 2 with confirmed residual bugs) in `src/` at `HEAD` (`v0.2.9`)**.

### 1.2 48-Run Cumulative Stage Funnel (`~/.super-dev/stats.json`)

 Global counters in `~/.super-dev/stats.json`: `totalRuns: 48`, `totalStages: 1009`, `totalRetries: 5` (severely undercounted due to `D-43b` / `LOG-BUG-11`), `avgRunDurationMs: 4953214` (**82.55 minutes**), `mostRetriedStage: "requirementsReview"`.

| Pipeline Stage | Runs Reached | % of Started (`47`) | % of All (`48`) | Avg Attempts | Avg Duration | Funnel Attrition & Bottleneck Diagnosis |
|---|---:|---:|---:|---:|---:|---|
| `setup` | 47 | 100.0% | 97.9% | 1 | 10.3s (`10,344 ms`) | 1 run aborted prior to writing a `setup` audit entry |
| `classify` | 47 | 100.0% | 97.9% | 1 | 4.7s (`4,698 ms`) | Zero complexity tiering (`GAP-1`); misroutes monorepo UI/backend tasks (`D-17`) |
| `requirements` | 44 | 93.6% | 91.7% | 2 | 1m 43s (`103,392 ms`) | 3 runs died before completing Pass 1 (`D-01`, `D-04`) |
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
| `reviewFix` / `buildGate` | **6** | **12.8%** | **12.5%** | **3** | **6m 23s** / 44.3s | ~30m verify loop; lacks Judge/HITL (`D-40`) and severity parity (`D-39`) |
| `docs` / `preMergeBuild` / `cleanup` | **11** | **23.4%** | **22.9%** | 1 | 1m 40s / 26.3s / 21.7s | 5 pre-Stage-10-gating runs + 6 verified runs (**77.1% overall non-completion**) |
| `run` *(synthetic bug row)* | 2 | — | — | 1 | 0.0s (`0 ms`) | Artifact of `updateStats()` ingesting `"stage": "run"` rows (`D-43b`) |

*\*Note: `*Review` run counts (`21`, `19`, `14`, `6`) are lower than writer counts because early August runs predated Fagan upstream reviews (Stages 2B/2C/6B) and separate Stage 10 review sub-step audit rows.*

### 1.3 Multi-Hour Stage 9 Livelocks & Upstream Rewrite Stalls (`~/.super-dev/learned.md`)

| Run Timestamp | Stage | Wall-Clock Burn | Phases Completed | Terminal Blocker & Verified Code Root Cause |
|---|---|---:|---:|---|
| `2026-08-18T01-02-50` | Stage 9 `implementation` | **239.4 min** (`14,361,564 ms`) | **0 / 4** | `tdd-targets-unverified-after-implementation` with build/test/vet `'aborted before run'` — root-Go `runRedCheck` passed raw `.go` file paths (`D-34` / `LOG-BUG-05`) |
| `2026-08-17T10-39-28` | Stage 9 `implementation` | **~120.0 min** (`~7,200,000 ms`) | **1 / 12** | False `red-not-confirmed: tests passed before implementation` on mixed structural/behavioral phases (`P4` `Wave 0` contract split missing, `GAP-5`) |
| `2026-08-19T08-32-47` | Stage 9 `implementation` | **85.2 min** (`5,112,124 ms`) | **0 / 8** | `red-broken: tests did not compile/collect (.../stepmcp/settings_test.go)` — residual Go greenfield struct/method & ungrounded AC-01 baseline (`D-35` / `LOG-BUG-06`, Spec 33) |
| `2026-08-17T15-07-22` | Stage 9 `implementation` | **79.5 min** (`4,771,307 ms`) | **0 / 13** | Brittle regex deliverable `SCENARIO-00[1-9]` missing in Go `_test.go` comments + comment-stripper mangling (`D-36` / `BUG-12`) |
| `2026-08-19T02-01-12` | Stage 9 `implementation` | **60.5 min** (`3,627,716 ms`) | **0 / 7** | `red-review-rejected: RED review not strong: weak` (`code-reviewer.md` persona mismatch `PROMPT-09` + repeated identical RED generation without 2-strike Premise Check `P7`) |
| `2026-08-17T06-39-58` | Stage 7 `spec` | **~38.0 min** (single turn `17.2m`) | Pre-code | 6 full-document `spec-writer` rewrites with zero HITL or Judge intervention (`D-18` / `BUG-13`) |
| `2026-08-17T08-56-53` | Stage 3 `bdd` / `bddReview` | **>30.0 min** (single turn `18.4m`) | Pre-code | 8 full rounds flagging upstream `AC-11/17` vs `AC-19/20` contradiction (`BDD-019`) as `needs-human` until `ROUND CAP EXHAUSTED` (`D-02`, `D-17`) |

### 1.4 Forensic Case Study 1 — `2026-11-18T08-34-48-877Z` (`runId: c19da162`, Self-Intercepting Input Bus)

- **Target:** Greenfield Go GitHub App (`repository-team-auto-assignment`, `skipWorktree: true`).
- **Outcome:** `status: "failed"` in **`9,154 ms`**, `agentsSpawned: 4`, `turns: 0`, `inputTokens: 0`, `outputTokens: 0`, **0 markdown/code files produced**, `.user-notes.json` bloated to **`37,857` bytes**, `run.log` bloated to **`112,789` bytes**.
- **Exact Millisecond Causal Chain (`~/.super-dev/runs/2026-11-18T08-34-48-877Z/run.log`):**
  1. `16:34:57.197` (`run.log:28`): `pipeline.classify` dispatches with `promptChars=5,129`.
  2. `16:34:57.275` (`run.log:29`): **78 ms later**, host `pi.events.on("input")` (`src/extension.ts:508-529`, lacking any session-ID check) intercepts the child session's own prompt as `📥 ui-mwlv8ghn-1`, enqueues all `5,578` chars into `activeRun.queue`, and returns `{ action: "handled" }`.
  3. `16:34:57.294` (`run.log:73`): `{ action: "handled" }` suppresses LLM execution; `pipeline.classify` terminates in `35 ms` (`0 turns, error: "no assistant message produced"`), masked by `classify` fallback (`feature/none`).
  4. `16:34:57.376` (`events.jsonl:8`): `realAgent` (`src/workflow.ts:345-353`) drains `ui-mwlv8ghn-1` into `.user-notes.json` and injects `## User context (added during the run)` containing the entire `classify` prompt into `requirements` Round 1 (`promptChars` jumps to **`14,498`**).
  5. `16:34:57.481` (`run.log:81`): `pi.events.on("input")` hijacks `requirements` Round 1 (`📥 ui-mwlv8gnd-2`, `14,947` chars) -> `0 turns` in `41 ms`.
  6. `16:34:57.611` (`.convergence-ledger.json:1`): `recordArtifactErrors` (`src/stages/artifact-convergence.ts:160-175`, `D-06`) records this transport failure as a semantic blocker `CF-requirements-1cc2niz` (`title: "requirements writer agent errored: no assistant message produced"`), demanding a `reviewResponses` entry on Round 2.
  7. `16:34:57.656–16:34:57.964` (`run.log:200-807`): Rounds 2 and 3 fire with **0 ms backoff**, re-injecting all hijacked prompts (`O(2^n)` growth: `5,129 -> 14,498 -> 31,439 -> 47,820` chars) before aborting.

### 1.5 Forensic Case Study 2 — `2026-11-11T02-52-09-226Z` (`runId: 3e8db210`, Committed-Spec Overwrite & SSE Drop)

- **Target:** `macotestdashboard` polyglot monorepo (`frontend/` Next.js + `backend-service/` Go), executing user prompt: *"Implement the existing committed specification docs/specifications/261-step-dashboard-table-filters/; do not allocate another spec..."* (already committed at `65677d13`).
- **Outcome:** `status: "failed"` after **7m 38s (`458,515 ms`)**, burning **`1,332,120` input+cached tokens** (`161,733` uncached + `1,170,387` cached + `28,572` output), **0 source files edited**, and **committed `01-requirements.md` overwritten twice**.
- **5-Defect Compounding Chain (`~/.super-dev/runs/2026-11-11T02-52-09-226Z/run.log`):**
  1. **Silent Dependency Bootstrap Failure (`run.log:29-30`, `D-31`):** `pnpm install --frozen-lockfile --prefer-offline` failed in `178 ms` with `stderr` discarded (`src/setup.ts:679,689`), leaving the worktree without `node_modules`.
  2. **Missing Committed-Spec Fast-Forward (`run.log:33,45-75`, `D-30`):** `runSetup` reused `261-step-dashboard-table-filters`, truncated `.resume-cache.jsonl` (`src/setup.ts:582-585`), and ran Stages 2A–2B anyway, overwriting committed `01-requirements.md`.
  3. **Zero-Tool Classifier Blindness (`run.log:41-43`, `GAP-3`):** `task-classifier` ran `0` tool calls without reading `06-specification.md` and emitted `uiScope: "ui-only", language: "frontend"`, missing the Go handler changes in `backend-service/`.
  4. **Unroutable `ownerStage: "classify"` Contradiction (`run.log:65-67`, `D-17`):** `requirements-reviewer` passed every requirements dimension (`D1..D7`) except `REQ-261-REV-001` (`ownerStage: "classify"`, `blocking: true`). Convergence downgraded it to `CARRIED ADVISORY` (`blocking: false`), leaving **0 blocking findings**, yet rejected Round 1 on `verdict === "Changes Requested"`, forcing a 2m 40s Round-2 rewrite that hallucinated an unimplementable `AC-41`.
  5. **Zero-Retry SSE Stream Drop (`run.log:84-90`, `D-05`):** Round-2 `requirementsReview` dropped at `10,808 ms` with `OpenAI Responses stream ended before a terminal response event`, absent from `TRANSIENT_RE` (`src/workflow.ts:223-226`), immediately aborting the run.

---

## 2. Master Catalog of All 44 Verified Code Bugs (`D-01` .. `D-44`)

### 2.1 Deduplication & Cross-Report Reconciliation (`54` Raw Items -> `44` Canonical Defects)

Across the three raw audit reports—`22` stage/gate bugs (`BUG-01..22`), `12` production-log bugs (`LOG-BUG-01..12`), and `20` runtime/graph bugs (`BUG-RT-01`, `BUG-RT-01b`, `BUG-RT-02..19`) = **`54` raw entries**—independent verification identified **8 overlap clusters removing `10` duplicate counts**, yielding **`44` canonical defect families (`D-01` .. `D-44`)**:

| Overlap # | Raw Audit IDs Merged | Deduplicated Dossier ID | Dedup Math (`-10` Total) | Shared Root Cause Summary |
|---:|---|---|---:|---|
| 1 & 2 | `LOG-BUG-01` + `BUG-01` + `BUG-RT-01` (Parts 1 & 2) | `D-01` & `D-02` | `-1` (`3 -> 2`) | `BUG-RT-01` combined host `pi.events.on("input")` hijacking (`LOG-BUG-01` -> `D-01`) and `workflow.ts:645` mid-loop replan string mismatch (`BUG-01` -> `D-02`). |
| 3 | `BUG-02` + `LOG-BUG-02` + `BUG-RT-04` + `BUG-08` (budget gate) | `D-04` (`D-04a` / `D-04b`) | `-3` (`4 -> 1` family, 2 sub-slices) | `nodes.ts` `task()`/`writerTask()` error & `renderAndWrite === null` swallowing (`D-04a`) + `task()`/`buildGateStep` gating deterministic steps on `budget.check()` (`D-04b` / `BUG-08`). |
| 4 | `BUG-04` + `BUG-RT-10` | `D-29` | `-1` (`2 -> 1`) | Stage 5 `.knowledge.json` stores `"assessment"` (`writers.ts:61`) while `knowledge.ts:64-76` queries `"code-assessment"`. |
| 5 | `BUG-05` + `BUG-RT-05` | `D-12` | `-1` (`2 -> 1`) | Replan callers pass `specIdentifier` / `"unknown"` instead of `__runId`, breaking `INV-L4`/`INV-L5` + UTC vs local timestamp comparison (`replan.ts:328`). |
| 6 | `LOG-BUG-11` + `BUG-RT-13` + `LOG-BUG-10` (post-run audit/reflection pipeline) | `D-43` (`D-43a` / `D-43b`) | `-2` (`3 -> 1` family, 2 sub-slices) | Post-run `auditAppend` / `reflection.ts` / `cleanup.ts:updateStats()` / `learned.ts` pipeline: missing `agent` & broken `learned.md` scoping (`D-43a`) + double `updateStats()`, `currentRunDir` race & retry undercount (`D-43b`). |
| 7 | `LOG-BUG-12` + `BUG-RT-19` | `D-27` (`D-27a` / `D-27b`) | `-1` (`2 -> 1` family, 2 sub-slices) | `runlog.ts`/`pipeline.ts`/`template-engine.ts` runtime hygiene (`D-27a`) + missing `session-agent.ts:673` `model` attribution & stale `REASONING_AGENTS`/`MECHANICAL_AGENTS` (`D-27b`). |
| 8 | `BUG-17` + `BUG-RT-11` | `D-41` (`D-41a` / `D-41b`) | `-1` (`2 -> 1` family, 2 sub-slices) | `pi-spawn.ts` missing safety/discipline/deadline/schema + unfenced `<untrusted-context>` (`D-41a`) + `buildUiTestPrompt`/`buildApiTestPrompt` wrong BDD path & `UiTestData`/`ApiTestData` schema mismatch (`D-41b`). |

### 2.2 Complete 44-Bug Catalog (`D-01` .. `D-44`)

#### Wave 0 — P0 Stop-Bleeding & Baseline Restoration (`D-01` .. `D-09`, `P1`)

- **`D-01` (`LOG-BUG-01` / `BUG-RT-01` Part 1) — `[CRITICAL]` Unguarded Process-Global `pi.events.on("input")` Hijacks Child `session.prompt()` Calls Into `.user-notes.json`**
  - **Locations:** `src/extension.ts:508-529`, `src/session-agent.ts:597,634,665`, `src/workflow.ts:345-353`.
  - **Trigger & Root Cause:** `extension.ts:508` registers a module-lifetime listener checking only `activeRun != null` and `event?.source === "interactive"` with zero session-ID check, returning `{ action: "handled" }`. `session-agent.ts` calls `session.prompt(...)` without `source: "extension"`. On shared-EventBus runtimes, every subagent prompt is intercepted (`0` turns) and re-injected via `.user-notes.json` (`O(2^n)` growth).
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-001` (`AC-01`).

- **`D-02` (`BUG-01` / `BUG-RT-01` Part 2) — `[CRITICAL]` Mid-Loop `FatalAbort("... REPLAN — ...")` Misclassified as `"failed"` Instead of `"replan"`**
  - **Locations:** `src/workflow.ts:645-657`, `src/stages/artifact-convergence.ts:619`, `src/stages/spec-convergence.ts:362`, `src/extension.ts:745`.
  - **Trigger & Root Cause:** `workflow.ts:645` checks `abortError.includes("REPLAN at round cap")`. Mid-loop stall/oscillation replans throw `FatalAbort("${key} convergence: REPLAN — ...")` without `"at round cap"`, setting `replanAbort = false` and `status = "failed"`, preventing `extension.ts:745` from auto-resuming after burning `replan-requests.json` `rounds` and purging `.resume-cache.jsonl`.
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-004` (`AC-04`).

- **`D-03` (`BUG-RT-01b`) — `[CRITICAL]` Empty-Array Completeness Trap (`missingControlKeys`) Forces Hallucinated Blockers & Duplicate Subprocess Spawns**
  - **Locations:** `src/control.ts:116-129`, `src/session-agent.ts:643-669`, `src/pi-spawn.ts:340-406`, `src/nodes.ts:675-732`.
  - **Trigger & Root Cause:** `missingControlKeys` treats `[]` as missing unless listed in `DEFAULT_EMPTY_ARRAY_OK` (`["filesCreated", "filesModified", "filesDeleted"]`), and `writerTask` never passes `allowEmptyArraysFor`. Clean outputs (`openQuestions: []`, `openIssues: []`, `findings: []`, `priorFindingResolutions: []`, `reviewResponses: []`, `failures: []`, `deviationsDocumented: []`, `adjustments: []`) trigger corrective re-prompts, duplicate `pi` subprocess spawns (`research`, `uiTest`), and hallucinated blockers that then fail `requirementsComplete` / `researchComplete`.
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-003` (`AC-03`).

- **`D-04` (`BUG-02` / `LOG-BUG-02` / `BUG-RT-04` + `BUG-08`) — `[CRITICAL]` `writerTask` Swallows Agent/Schema Failures as `status: "ok"` (`D-04a`) & `task()` Gates Deterministic Sensors on `LlmBudget` (`D-04b`)**
  - **Locations:** `src/nodes.ts:183-188,204-209,719-731`, `src/render/render.ts:150-153`, `src/stages/artifact-convergence.ts:429-463,495-504`, `src/stages/spec-convergence.ts:206-217,252-262`, `src/stages/verify.ts:764,1178-1199`, `src/doc-validators.ts:389-415`.
  - **Trigger & Root Cause:**
    - *`D-04a` (`BUG-02` / `LOG-BUG-02` / `BUG-RT-04`, `Wave 0`):* `writerTask` returns `result.control ?? {}` on `result.error` and ignores `renderAndWrite(...) === null` on TypeBox failure; `task()` marks `{}` as `status: "ok"`, making `isNonRetryableAgentError` fast-fail dead code, forcing full writer rewrites when reviewers crash, and letting `readSpecDoc` glob stale Round-1 `.md` files against Round-2 controls.
    - *`D-04b` (`BUG-08`, `Wave 4`):* `task()` (`nodes.ts:183-188`) and `buildGateStep` (`verify.ts:764`) gate deterministic zero-LLM steps (`buildGate`, `preMergeBuild`, `cleanup`, `merge-verify`, `bringup`) on `ctx.budget.check()`, while `verificationConvergenceNode` (`verify.ts:1178-1199`) fails to clear `state.buildGate` per attempt, preserving Attempt 1's stale `pass: true` after `reviewFix` edits code.
  - **Remediation:** `P1` (`Wave 0`, `REQ-34-002` / `AC-02`) & `P5` (`Wave 4`, `REQ-34-020` / `AC-20`).

- **`D-05` (`LOG-BUG-03`) — `[HIGH]` `TRANSIENT_RE` Omits SSE / OpenAI Responses / Undici Premature Stream Terminations**
  - **Locations:** `src/workflow.ts:223-226`.
  - **Trigger & Root Cause:** `TRANSIENT_RE` omits `Responses stream ended before a terminal response event`, `premature close`, `terminated`, `fetch failed`, `500`, and `504`, aborting multi-minute runs with `0` retries on proxy/SSE drops (`2026-11-11/run.log:84-90`).
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-004` (`AC-04`).

- **`D-06` (`LOG-BUG-04`) — `[HIGH]` Infrastructure & Transport Errors Recorded Into `.convergence-ledger.json` as Semantic Artifact Blockers**
  - **Locations:** `src/stages/artifact-convergence.ts:160-175,431,456`, `src/stages/spec-convergence.ts:91-102,208,254`, `src/workflow.ts:326`.
  - **Trigger & Root Cause:** `recordArtifactErrors` and `recordSpecWriterFailure` persist timeouts/stream drops as `blocking: true` artifact findings demanding `reviewResponses` entries on subsequent rounds.
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-004` (`AC-04`).

- **`D-07` (`BUG-RT-07`) — `[HIGH]` `.run-lock` Committed & Merged Into `main` Whenever `copiedEnvFiles` Is Empty or `skipWorktree: true`**
  - **Locations:** `src/setup.ts:99-116,550`, `src/helpers.ts:499`.
  - **Trigger & Root Cause:** `excludeCopiedEnvFiles` returns at line `100` (`if (copiedRelPaths.length === 0) return;`) before line `115` (`additions.push(".run-lock")`) and is skipped when `worktreeCreated === false` (`:550`), allowing `commitWorktreeChanges` (`git add -A`) to commit and merge `.run-lock`.
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-005` (`AC-05`).

- **`D-08` (`BUG-RT-08`) — `[HIGH]` Incomplete `HARNESS_BOOKKEEPING_FILES` Causes False `mergeVerifyTask` & Integration-Boundary Failures**
  - **Locations:** `src/helpers.ts:523-531`, `src/stages/writers.ts:231-248`, `src/stages/verify.ts:145-165`.
  - **Trigger & Root Cause:** `HARNESS_BOOKKEEPING_FILES` lists only 7 basenames, omitting `.user-notes.json`, `user-input/*`, `messages.jsonl`, `replan-requests.json`, `artifact-revisions.json`, `.replan.jsonl`, `.environment-faults.jsonl`, `.task`, `escalation-report.md`, and `stagnation-report.md`. Draining a mid-run user note dirties `.user-notes.json` and causes `mergeVerifyTask` to flip a clean merge to `merged: false` (`status: "partial"`).
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-005` (`AC-05`).

- **`D-09` (`BUG-RT-09`) — `[HIGH]` Host `process.env` Mutation in `loadDotEnv` + Baseline Test Failure in `tests/verification-fix-commit.test.ts`**
  - **Locations:** `src/setup.ts:22-40,560`, `tests/verification-fix-commit.test.ts:22,36-46,89-109`.
  - **Trigger & Root Cause:** `loadDotEnv` mutates host `process.env[key]` in-process (`!(key in process.env)`), leaking target-repo secrets/URLs across runs in the Pi session. Meanwhile, `verification-fix-commit.test.ts:94-97` sets `GIT_CONFIG_GLOBAL=/dev/null` *before* `repoWithWorktree(false)`, causing `git commit` to fail without email, `sh()` (`:22`) to swallow the error, and `writeFileSync(join(wt, "a.txt"))` (`:100`) to throw `ENOENT`.
  - **Remediation:** `P1` · `Wave 0` · `REQ-34-005` (`AC-05`).

---

#### Wave 1 — `RunContext` Isolation, Unified `ConvergenceEngine` & Atomic `GitCheckpointLedger` Replan (`D-10` .. `D-27`, `P1` & `P7`)

- **`D-10` (`BUG-RT-02`) — `[CRITICAL]` Replan Invalidates `.resume-cache.jsonl` Without Rolling Back Worktree Git `HEAD`**
  - **Locations:** `src/replan/replan.ts:394-409`, `src/extension.ts:745-757`, `src/setup.ts:415,609-638`.
  - **Trigger & Root Cause:** When Stage 9 or Stage 10 triggers an upward replan after phase/fix commits (or uncommitted staged, unstaged tracked, and untracked edits) landed on `.worktree/<specId>`, `invalidateResumeCache` purges cache rows while `createOrReuseWorktree` reuses the branch at its post-Stage-9/10 `HEAD` (`setup.ts:609-638` only stashes uncommitted dirt without archiving committed, staged, unstaged, and untracked states). Fresh Stage 9 TDD runs on top of dead/superseded committed code, breaking the RED oracle and merging hybrid history.
  - **Remediation:** `P7` · `Wave 1` · `REQ-34-029` (`AC-29`).

- **`D-11` (`BUG-RT-03`) — `[CRITICAL]` `source-read-only` Boundary Leaves `bash` Unsandboxed, Refuses Pre-Dirty Rollback & Misses `HEAD`/`.env` Drift**
  - **Locations:** `src/workflow.ts:95-179,409-425`, `src/session-agent.ts:144-151`, `src/pi-spawn.ts:442`.
  - **Trigger & Root Cause:** `source-read-only` strips `edit`/`write` while keeping full `bash`; `restoreNewSourceViolations` (`workflow.ts:152-155`) skips any file already in `before.fingerprints`; and `captureSourceBoundary` checks only `git status --porcelain=v1`, missing `git commit` (`HEAD` shift) and gitignored/excluded `.env` edits.
  - **Remediation:** `P1` · `Wave 1` · `REQ-34-006` (`AC-06`).

- **`D-12` (`BUG-05` / `BUG-RT-05`) — `[HIGH]` Replan `runId` Misattribution, `INV-L4`/`INV-L5` Event-Ledger Corruption & Mixed-Timezone Timestamp Comparison**
  - **Locations:** `src/replan/replan.ts:239-248,328,488,494-496`, `src/extension.ts:755`, `src/team/messages.ts:78-91`, `src/stages/verify.ts:1213`, `src/stages/artifact-convergence.ts:382,617`, `src/stages/spec-convergence.ts:170,360`, `src/stages/implementation.ts:1415`, `src/workflow.ts:553-554`, `src/render/time.ts:7-18`.
  - **Trigger & Root Cause:** All 6 replan callers pass `specIdentifier` instead of `__runId`; `extension.ts:755` writes orphan `replan.resumed` under `runId: summary.specIdentifier`; `consumeReplanRequests` calls `replyTo` without `runId` (`"unknown"`), violating `INV-L4` & `INV-L5` (`src/runlog.ts:318-371`); and `replan.ts:328` lexicographically compares UTC `Z` `addressedAt` (`:488`) against local-offset `+HH:MM` `runStart`.
  - **Remediation:** `P7` · `Wave 1` · `REQ-34-029` (`AC-29`).

- **`D-13` (`BUG-RT-06`) — `[HIGH]` Mid-Run User Instructions Logged as `"[object Object]"` in `events.jsonl`**
  - **Locations:** `src/extension.ts:728`, `src/workflow.ts:349`, `src/team/messages.ts:106-111`.
  - **Trigger & Root Cause:** `userSteerProvider` returns `RuntimeInstruction[]` objects, and `workflow.ts:349` passes `String(note)` (`"[object Object]"`) into `recordInstruction`.
  - **Remediation:** `P1` · `Wave 1` · `REQ-34-001` (`AC-01`).

- **`D-14` (`BUG-09`) — `[HIGH]` `enforceReviewerConvergenceDuty` Hashes Unnormalized `ownerStage`, Defeating M22 Restatement Shield**
  - **Locations:** `src/review-findings.ts:250`, `src/convergence-ledger.ts:219,234`.
  - **Trigger & Root Cause:** `review-findings.ts:250` hashes `compactReviewText(f.ownerStage)` (`""` when optional `ownerStage` is omitted), whereas `convergence-ledger.ts:219,234` normalizes `ownerStage` via `normalizeConvergenceStage`, causing hash mismatches on every omitted/unnormalized `ownerStage`.
  - **Remediation:** `P5` / `P7` · `Wave 1` · `REQ-34-021` (`AC-21`), `REQ-34-028` (`AC-28`).

- **`D-15` (`BUG-10`) — `[HIGH]` Stage 9 `replan-upstream` Executes `pipeline.implementation.summary` After Cache Invalidation, Poisoning `.resume-cache.jsonl`**
  - **Locations:** `src/stages/implementation.ts:1405-1421,1513-1522,2461-2468,2495-2499`, `src/replan/replan.ts:400`, `src/resume.ts:183`.
  - **Trigger & Root Cause:** `replan-upstream` only `break`s the inner RED loop, falling through to `pipeline.implementation.summary` *after* `invalidateResumeCache` ran. Because `createMemoizingAgent` (`resume.ts:183`) keys solely by `callId@scope#occurrence` (`pipeline.implementation.summary@root#1`), the premature `allGreen: false` summary poisons `.resume-cache.jsonl` on replan auto-resume.
  - **Remediation:** `P7` · `Wave 1` · `REQ-34-029` (`AC-29`).

- **`D-16` (`BUG-11`) — `[HIGH]` Module-Global Judge Budgets (`signatureCalls`, `runCalls`) Never Reset Across Runs**
  - **Locations:** `src/stages/judge.ts:127-132`.
  - **Trigger & Root Cause:** `signatureCalls` and `runCalls` are module-level `Map` singletons, and `resetJudgeBudgets()` has zero callers in `src/`, permanently exhausting the 12-call Judge cap across multiple runs or replan restarts in one Pi session.
  - **Remediation:** `P1` / `P7` · `Wave 1` · `REQ-34-006` (`AC-06`).

- **`D-17` (`LOG-BUG-07`) — `[HIGH]` Explicit Non-Replan `ownerStage` (`"classify"`, `"assessment"`, `"prototype"`, `"human"`) Falls Through to Keyword Misrouting**
  - **Locations:** `src/replan/owners.ts:67-117`, `src/stages/artifact-convergence.ts:550,571,616-621`.
  - **Trigger & Root Cause:** Rule 1 in `classifyReplanOwnerDeterministic` checks only `REPLAN_OWNER_STAGES` and `FIXER_DOMAIN_STAGES`; explicit `ownerStage: "classify"` falls through to Rule 4 keyword matching (`:102-117`), falsely routing to `"requirements"` or `"spec"` with `routable: true`.
  - **Remediation:** `P7` / `P2` · `Wave 1` & `Wave 2` · `REQ-34-029` (`AC-29`), `REQ-34-009` (`AC-09`).

- **`D-18` (`BUG-13`) — `[MEDIUM]` `specConvergenceNode` Lacks Both Inline HITL Escalation and Penultimate-Round Judge**
  - **Locations:** `src/stages/spec-convergence.ts:121-374`.
  - **Trigger & Root Cause:** Unlike `artifactConvergenceNode`, `specConvergenceNode` omits `runEscalation` stall handling and `effectiveCap - 1` `runJudge`, burning up to 38 minutes (`2026-08-17T06-39-58`) before hard-aborting.
  - **Remediation:** `P7` · `Wave 1` · `REQ-34-028` (`AC-28`).

- **`D-19` (`BUG-14`) — `[MEDIUM]` `researchConvergenceNode` Sets `review: undefined`, Bypassing Stagnation & HITL Escalation**
  - **Locations:** `src/stages/artifact-convergence.ts:491-634,678-684`.
  - **Trigger & Root Cause:** All stall/stagnation/HITL logic in `artifactConvergenceNode` sits inside `if (options.review)` (`:491`), so `researchConvergenceNode` (`review: undefined`) spins blindly to round cap.
  - **Remediation:** `P7` · `Wave 1` · `REQ-34-028` (`AC-28`).

- **`D-20` (`BUG-15`) — `[MEDIUM]` `rollbackWorktreeTo` Runs `git clean -fd` Without `.env*` Protection on Reused / `skipWorktree` Runs**
  - **Locations:** `src/tracking.ts:200-222`, `src/setup.ts:550-553`.
  - **Trigger & Root Cause:** `rollbackWorktreeTo` invokes `git clean -fd` without `-e .env*`, and `excludeCopiedEnvFiles` only runs when `worktreeCreated === true`, deleting untracked `.env` files on rollback.
  - **Remediation:** `P1` / `P7` · `Wave 1` · `REQ-34-005` (`AC-05`).

- **`D-21` (`BUG-16`) — `[MEDIUM]` Unverified LLM `orchestrator` Phase Commit Interacts Destructively With Escalation Rollback**
  - **Locations:** `src/stages/implementation.ts:2471-2474`, `src/prompts.ts:625-627`, `src/escalation.ts:95`.
  - **Trigger & Root Cause:** Phase commits delegate to an unverified `orchestrator` LLM prompt instead of deterministic `commitWorktreeChanges`; if the LLM skips committing, a subsequent `retry-with-guidance` rollback (`git reset --hard HEAD` + `git clean -fd` at `escalation.ts:95`) wipes the previous phase's green code.
  - **Remediation:** `P7` · `Wave 1` · `REQ-34-029` (`AC-29`).

- **`D-22` (`BUG-RT-12`) — `[MEDIUM]` Lexical Symlink Escape, Denylist Bypasses & Self-Blocking `mergeWriter` in `safety.ts`**
  - **Locations:** `src/safety.ts:31-68,93,106-165`, `src/prompts.ts:628-630`.
  - **Trigger & Root Cause:** `checkProtectedWrite` uses lexical `resolve(cwd, file)` without `realpathSync` (symlink escape) while blocking legitimate `mergeWriter` conflict resolution in `<mainCheckout>` (`../..`); `checkBashCommand` misses `rm -fr`, `git -C ... reset --hard`, and `+main` refspecs.
  - **Remediation:** `P1` · `Wave 1` · `REQ-34-006` (`AC-06`).

- **`D-23` (`BUG-RT-14`) — `[MEDIUM]` Replan `sendMessage` Drops Message Bodies (`classifyOwnerOf`) & Re-Bumps Stale Pending Owners**
  - **Locations:** `src/replan/replan.ts:191-196,394-399,439-445`.
  - **Trigger & Root Cause:** `classifyOwnerOf` defaults unset `finding.ownerStage` to `"spec"` instead of reading `decision.owner`, producing empty `body: ""` for non-`spec` owners, and `owners` (`:394`) includes prior-round pending requests, double-bumping `artifact-revisions.json`.
  - **Remediation:** `P7` · `Wave 1` · `REQ-34-029` (`AC-29`).

- **`D-24` (`BUG-RT-15`) — `[MEDIUM]` `parallel()` Ignores Parent `ctx.signal`, Emits Sparse `undefined` Holes & Scrambles `ctx.parallel` Order**
  - **Locations:** `src/nodes.ts:60-87,323-344`, `src/workflow.ts:491-503`.
  - **Trigger & Root Cause:** `subAbort` is never linked to `ctx.signal`, unstarted branches leave `undefined` holes in `NodeResult[]`, and `ctx.parallel` uses completion-ordered `results.push`.
  - **Remediation:** `P1` · `Wave 1` · `REQ-34-006` (`AC-06`).

- **`D-25` (`BUG-RT-17`) — `[MEDIUM]` `makeEscalate` Ignores `config.escalation === "informative"`, `"Revise manually"` Aborts & Headless Runs Burn Budget**
  - **Locations:** `src/extension.ts:376-388,449-481`, `src/escalation.ts:66-81`, `src/nodes.ts:534-561`.
  - **Trigger & Root Cause:** `makeEscalate` checks only `ctx?.hasUI === true`, ignoring `getConfig().escalation` (`"informative"` default), blocking unattended TUI runs on 300s modal dialogs; `"Revise manually"` throws `FatalAbort`; and `runEscalation` increments `__escalationRetries` before checking `hasUI`.
  - **Remediation:** `P5` / `P7` · `Wave 1` & `Wave 4` · `REQ-34-024` (`AC-24`).

- **`D-26` (`BUG-RT-18`) — `[LOW]` Soft-Deadline `timedOut` Discards Valid `structured_output` Captures + `extractControl` Picks First Fence**
  - **Locations:** `src/session-agent.ts:672-673`, `src/replan/lead.ts:117`, `src/control.ts:24-27`.
  - **Trigger & Root Cause:** `session-agent.ts:673` sets `error` even when `capture.called === true` (which `lead.ts:117` discards via `r.error ? null : ...`), and `extractControl` returns the first prose JSON code fence instead of the last.
  - **Remediation:** `P1` · `Wave 1` · `REQ-34-003` (`AC-03`).

- **`D-27` (`BUG-RT-19` + `LOG-BUG-12`) — `[LOW/MEDIUM]` Runtime Ledger/Tracker/Template Hygiene (`D-27a`) & Missing Session Model Attribution / Stale Role Sets (`D-27b`)**
  - **Locations:** `src/runlog.ts:146,170-176,192`, `src/pipeline.ts:35-41`, `src/render/template-engine.ts:168-197,224-233`, `src/session-agent.ts:673`, `src/workflow.ts:451,459`, `src/pi-spawn.ts:172-190`.
  - **Trigger & Root Cause:**
    - *`D-27a` (`BUG-RT-19` Parts 1, 2, 4, `Wave 1`):* `runlog.ts` calls `mkdirSync(".")` on relative `specDir` and keeps stale `seqCache` on file recreation; `pipeline.ts` leaks global `activeTracker`; `template-engine.ts` splits `" or "`/`" and "` inside quoted strings and uses loose `==`.
    - *`D-27b` (`LOG-BUG-12` / `BUG-RT-19` Part 3, `Wave 4`):* `runAgentViaSession` (`session-agent.ts:673`) omits `model` (`model=unknown`), and `REASONING_AGENTS` / `MECHANICAL_AGENTS` (`pi-spawn.ts:172-190`) list 9 non-existent agent IDs (`"design"`, `"debug"`, `"debugger"`, `"assessment"`, `"commit"`, `"orchestrator-commit"`, `"cleanup"`, `"slug"`, `"slug-summarizer"`).
  - **Remediation:** `P1` (`Wave 1`, `REQ-34-006` / `AC-06`) & `P7` (`Wave 4`, `REQ-34-030` / `AC-30`).

---

#### Wave 2 — 3-Tier Playbook Router, Grounding-First Graph, `.knowledge.json` Wiring & Delta Specs (`D-28` .. `D-33`, `P2` & `P3`)

- **`D-28` (`BUG-03`) — `[CRITICAL]` `design.docPath` vs. `design.docs` Mismatch Makes Stage 6 Design Invisible to `prototype` & `spec`**
  - **Locations:** `src/render/render.ts:156`, `src/prompts.ts:226,230-231`, `src/render/knowledge.ts:68`.
  - **Trigger & Root Cause:** `renderAndWrite` sets `control.docPath`, never `control.docs`, while `buildPrototypePrompt` (`:226`) reads `design?.docs?.[0] ?? "N/A"`, `buildSpecPrompt` (`:230-231`) reads `design?.docs`, and `AGENT_KNOWLEDGE_NEEDS["spec-writer"]` (`knowledge.ts:68`) omits `design`.
  - **Remediation:** `P3` · `Wave 2` · `REQ-34-012` (`AC-12`).

- **`D-29` (`BUG-04` / `BUG-RT-10`) — `[HIGH]` `.knowledge.json` `"assessment"` vs. `"code-assessment"` Key Mismatch Drops 100% of Stage 5 Knowledge**
  - **Locations:** `src/stages/writers.ts:61`, `src/render/render.ts:176`, `src/render/knowledge.ts:64,68,71,75,76`, `src/prompts.ts:452-473`.
  - **Trigger & Root Cause:** `assessmentWriter` persists `stages["assessment"]`, while `AGENT_KNOWLEDGE_NEEDS` queries `stage: "code-assessment"` (`undefined` for all 5 downstream roles), and `buildImplementPrompt` omits `assessment?.docPath`.
  - **Remediation:** `P3` · `Wave 2` · `REQ-34-012` (`AC-12`).

- **`D-30` (`LOG-BUG-08`) — `[HIGH]` Referenced Committed Specifications Overwritten Instead of Fast-Forwarded to Stage 9**
  - **Locations:** `src/setup.ts:504-515,582-585`, `src/stages/index.ts:130-155`.
  - **Trigger & Root Cause:** `runSetup` detects `referencedSpecIdentifier`, truncates `.resume-cache.jsonl`, and still runs Stages 2A–8 unconditionally unless manual `skipStages` is passed, overwriting committed spec markdown files (`2026-11-11` `261-step-dashboard-table-filters`).
  - **Remediation:** `P2` · `Wave 2` · `REQ-34-010` (`AC-10`).

- **`D-31` (`LOG-BUG-09`) — `[MEDIUM]` `bootstrapDependencies` Inspects Only Worktree Root, Fails Offline Without Fallback & Drops `stderr`**
  - **Locations:** `src/setup.ts:660-692`.
  - **Trigger & Root Cause:** `bootstrapDependencies` ignores nested monorepo manifests (`frontend/`, `backend/`), hardcodes `pnpm install --frozen-lockfile --prefer-offline` (`:679`) with no online fallback, and logs `err.message` (`:689`) while discarding `err.stderr`.
  - **Remediation:** `P4` · `Wave 2` / `Wave 3` · `REQ-34-018` (`AC-18`).

- **`D-32` (`BUG-RT-16`) — `[MEDIUM]` `summarizeSlug` Runs Before Reuse Check, Ignores Model Overrides & Bypasses Budget/Runlog**
  - **Locations:** `src/stages/setup.ts:24-29`, `src/session-agent.ts:375-436`.
  - **Trigger & Root Cause:** `setupStage` runs `summarizeSlug` before checking spec reuse, omits `--model` / `inheritedModelObject` / `SUPER_DEV_MODEL` (stalling 20s when default SDK auth is absent), and skips `budget` and `events.jsonl`.
  - **Remediation:** `P2` · `Wave 2` · `REQ-34-007` (`AC-07`).

- **`D-33` (`BUG-22`) — `[LOW]` `specGroundingErrors` Checks Only Next.js `[...catchall]/route.*` Collisions**
  - **Locations:** `src/doc-validators.ts:354-378`.
  - **Trigger & Root Cause:** `specGroundingErrors` enforces a single hardcoded Next.js catch-all regex while ignoring non-existent baseline paths asserted in `filesModified` / `requireNotContains` or duplicate `createNew` vs `reuseAsIs` modules.
  - **Remediation:** `P3` · `Wave 2` · `REQ-34-011` (`AC-11`).

---

#### Wave 3 — Wave-0 Sharded TDD, Immutable `RedSnapshotLock`, Polyglot Build/Go Hardening & Prompt Consolidation (`D-34` .. `D-38`, `P4`)

- **`D-34` (`LOG-BUG-05`) — `[CRITICAL]` Root-Go `runRedCheck` Passes Raw `_test.go` File Paths Instead of Package Dirs (`./pkg`), Causing 4-Hour Livelocks**
  - **Locations:** `src/build-runner/gates.ts:1634-1636` vs `1548-1549`, `src/stages/implementation.ts:1832-1836`.
  - **Trigger & Root Cause:** `gates.ts:1634-1636` runs `["go", "test", ...targets]` with raw `.go` file paths (`go test a_test.go`), excluding sibling non-test `.go` files in the same package and failing with `named files must all be in one directory` across `>=2` dirs -> `"unknown"` -> `tdd-targets-unverified-after-implementation` (`239.4m` stall in `2026-08-18T01-02-50`).
  - **Remediation:** `P4` · `Wave 3` · `REQ-34-018` (`AC-18`).

- **`D-35` (`LOG-BUG-06`) — `[HIGH]` `isGoGreenfieldBuildFailure` Rejects Missing Struct Fields/Methods & External `package x_test` in New Directories**
  - **Locations:** `src/build-runner/gates.ts:1079-1156,1657`.
  - **Trigger & Root Cause:** Requires 100% of compiler errors to match `^undefined: ` or `no required module provides package` with `!existsSync(pkgDir)`, rejecting `has no field or method`, `unknown field ... in struct literal`, and external `package stepmcp_test` in newly created test directories (`85.2m` stall in `2026-08-19T08-32-47`).
  - **Remediation:** `P4` · `Wave 3` · `REQ-34-018` (`AC-18`).

- **`D-36` (`BUG-12`) — `[HIGH]` `stripCommentsAndBlanks` Destroys Glob Strings (`"src/**/*.ts"`) & Markdown `#` Inside Literals**
  - **Locations:** `src/build-runner/gates.ts:1894-1896,2248-2254`.
  - **Trigger & Root Cause:** Applies regexes `/\/\*[\s\S]*?\*\//g`, `/^[ \t]*\/\/.*$/gm`, and `/^[ \t]*#.*$/gm` without lexer string/template tracking, turning `"src/**/*.ts"` into `"src/.ts"` and breaking `requireContains` checks.
  - **Remediation:** `P4` · `Wave 3` · `REQ-34-018` (`AC-18`).

- **`D-37` (`BUG-19`) — `[MEDIUM]` `computeSymbolGate` (`SYMBOL_PATTERNS`) Passes Hollow Files With Bare `package` / `import` / `use`**
  - **Locations:** `src/build-runner/gates.ts:2237-2243`.
  - **Trigger & Root Cause:** Matches `\bpackage\b` (Go), `\b(?:export|import)\b` (TS/JS), `\b(?:def|class|import|from)\b` (Python), and `\b(?:pub|fn|struct|enum|trait|impl|mod|use)\b` (Rust), allowing empty `package main` or `import os` stubs to pass.
  - **Remediation:** `P4` · `Wave 3` · `REQ-34-018` (`AC-18`).

- **`D-38` (`BUG-20`) — `[MEDIUM]` `assertionPresenceGaps` Matches Bare `\bshould\b` Once Per File on Unstripped Text**
  - **Locations:** `src/stages/implementation.ts:558-579`.
  - **Trigger & Root Cause:** `ASSERTION_RE` includes bare `\bshould\b` tested once per file without comment/string stripping, so `it("should work", () => {})` or `// should` passes zero-assertion test files.
  - **Remediation:** `P4` · `Wave 3` · `REQ-34-017` (`AC-17`).

---

#### Wave 4 — 5-Layer Verification, Hermetic `local-ci` Engine & Govern/Evals/Memory Layer (`D-39` .. `D-44`, `P5`, `P6` & `P7`)

- **`D-39` (`BUG-06`) — `[HIGH]` `triageReviewFindings` vs. `normalizeReviewVerdict` Severity Regex Split Causes False `blocked-on-decisions` Aborts**
  - **Locations:** `src/helpers.ts:246,259,282,380`, `src/review-findings.ts:46`, `src/stages/verify.ts:1206`.
  - **Trigger & Root Cause:** `normalizeReviewVerdict` uses `HIGH_SEVERITY_RE` (`P0`, `P1`, `major`, `must-fix`, `serious`, `medium-high`) to force `"Changes Requested"`, while `triageReviewFindings` (`helpers.ts:380`) uses stale `/^(critical|blocker|fatal|high|error|fail|reject)/`, leaving `fixNow = []` and tripping `blocked-on-decisions`.
  - **Remediation:** `P5` · `Wave 4` · `REQ-34-021` (`AC-21`).

- **`D-40` (`BUG-07`) — `[HIGH]` Live `verificationConvergenceNode` Omits Both HITL `escalate` and `judgeStage10Diagnosis`**
  - **Locations:** `src/stages/index.ts:159`, `src/stages/verify.ts:916,944,1002-1059,1164-1334`.
  - **Trigger & Root Cause:** `runEscalation` and `judgeStage10Diagnosis` were wired only into dead `reviewLoopUntil` / `reviewStageNode` (`:916-1059`), never into the live `verificationConvergenceNode` wired in `SUPER_DEV_WORKFLOW`.
  - **Remediation:** `P5` · `Wave 4` · `REQ-34-024` (`AC-24`).

- **`D-41` (`BUG-RT-11` + `BUG-17`) — `[HIGH]` Subprocess Safety/Schema/Fencing Gaps (`D-41a`) & Broken `uiTest`/`apiTest` Prompt/Schema Contract (`D-41b`)**
  - **Locations:** `src/pi-spawn.ts:271-410`, `src/workflow.ts:335-362`, `src/agents.ts:44-45`, `src/prompts.ts:612,620`, `src/stages/verify.ts:1097`, `src/render/schemas.ts:226-237`.
  - **Trigger & Root Cause:**
    - *`D-41a` (`BUG-RT-11` Parts 1, 2, 4, `Wave 1`/`3`):* `pi-spawn.ts` lacks `createSafetyExtensionFactory()`, `deliveryDisciplineFor`, soft-deadline wrap-up, and TypeBox `schema` enforcement (`"FILL_ME"` string template), while `.knowledge.json`, `.user-notes.json`, and `learned.md` are injected without `<untrusted-context>` fences.
    - *`D-41b` (`BUG-17` + `BUG-RT-11` Part 3, `Wave 4`):* `buildUiTestPrompt`/`buildApiTestPrompt` read nonexistent `specControl?.planPath` labeled as `BDD Scenarios` (`verify.ts:1097` never passes `state.bdd`), omit `title`/`date`, and type `flows`/`cases` as `number` vs `UiTestData`/`ApiTestData` `Type.String()`, guaranteeing `renderAndWrite` schema failure.
  - **Remediation:** `P1`/`P4`/`P5` · `Wave 1`, `Wave 3` & `Wave 4` · `REQ-34-006`, `REQ-34-016`, `REQ-34-023` (`AC-06`, `AC-16`, `AC-23`).

- **`D-42` (`BUG-18`) — `[MEDIUM]` `detectServices` & `candidatesFor` in `lifecycle.ts` Hardcode Node.js / `package.json`**
  - **Locations:** `src/stages/lifecycle.ts:178-199,220-236`.
  - **Trigger & Root Cause:** `detectServices` exits immediately when `package.json` is absent, and `candidatesFor` unconditionally appends `npm start` / `node src/server.js` onto Go, Rust, and Python services.
  - **Remediation:** `P5` · `Wave 4` · `REQ-34-023` (`AC-23`).

- **`D-43` (`LOG-BUG-10` + `LOG-BUG-11` / `BUG-RT-13`) — `[HIGH/MEDIUM]` Broken Reflection Role Scoping (`D-43a`) & Double `updateStats()` Race / Retry Undercounting (`D-43b`)**
  - **Locations:** `src/nodes.ts:208,214`, `src/render/learned.ts:45-50`, `src/extension.ts:775,798-799`, `src/render/reflection.ts:90-91`, `src/render/cleanup.ts:61-119`, `src/render/super-dev-dir.ts:82-104`.
  - **Trigger & Root Cause:**
    - *`D-43a` (`LOG-BUG-10`):* `auditAppend` omits `agent`; `learned.md` stores invented role names (`bdd-agent`, `implementation-agent`) that miss `index.byAgent[agentName]`; `loadLearnedLessons` broadcasts `byLang["any"]` to all 32 agent manifests while dropping `byLang[lang]` and `byStage`.
    - *`D-43b` (`LOG-BUG-11` + `BUG-RT-13`):* `updateStats()` executes **twice per run** when `reflectionEnabled: true` (`extension.ts:798` + `reflection.ts:90`), takes no `runDir` (racing on global `currentRunDir`), counts retries only on `entry.gate?.pass === false` (`5` across `48` runs), ingests synthetic `"stage": "run"` rows, sums parallel `durationMs`, and writes `learned.md` without a file lock.
  - **Remediation:** `P7` · `Wave 4` · `REQ-34-030` (`AC-30`).

- **`D-44` (`BUG-21`) — `[LOW]` ~300 LOC of Dead Legacy Verification Nodes & Shadowed `testFailureCount` Helper in `verify.ts`**
  - **Locations:** `src/stages/verify.ts:302,968-1059,1344-1428`.
  - **Trigger & Root Cause:** `reviewLoopNode`, `reviewStageNode`, and `integrationLoopNode` are dead in production (superseded by `verificationConvergenceNode`), and `testFailureCount` at `:302` is shadowed at `:1357` — directly causing `D-40` (`BUG-07`) when fixes landed in `reviewStageNode` instead of live code.
  - **Remediation:** `P5` · `Wave 4` · `REQ-34-020` (`AC-20`).

---

## 3. End-to-End SDLC Process Gaps (`GAP-1` .. `GAP-8`) & Runtime Architectural Deficiencies (`ARCH-GAP-1` .. `ARCH-GAP-12`)

### 3.1 Broken Information & Control Edges in `v0.2.9`

```
[1. setup (setup.ts:173-183: ARCH-GAP-9 single-feature nextSpecNumber collision!)]
     │
     ▼
[1.5 classify] (taskType, uiScope ONLY — GAP-1: zero complexity tiering; ARCH-GAP-8: 18-stage waterfall,
     │          14x cold repo re-exploration & 5-layer KV-cache busting in session-agent.ts:144-153,301!)
     ▼
[2. requirements ⇄ review] ◄── (GAP-2: openQuestions fails gate instead of HITL / Rulings!)
     │
     ▼
[3. bdd ⇄ review] ◄──────────── (ARCH-GAP-8: 6x prose Telephone Game + lossy knowledge.ts:101-107!)
     │
     ▼
[4. research loop] ◄─────────── (GAP-3: runs BEFORE debug & assessment; blind to stack/lockfile;
     │                           D-19: review:undefined bypasses stagnation/HITL!)
     ▼
[5a. debug (if bug)] ─── X ──── (GAP-6: debug.rootCause NEVER passed to spec or implementer!)
     │
     ▼
[5b. assessment] ─────── X ──── (D-29: .knowledge.json "code-assessment" key 100% dead;
     │                           ARCH-GAP-10: zero TestabilityAudit in schemas.ts!
     │                           ARCH-GAP-12: cold repo re-scan every iteration, zero git-blob-SHA
     │                           repo-map.sqlite [NEW] cache or syncCommit invariants.json [NEW]!)
     ▼
[6a. design ⇄ review] ─── X ─── (D-28: design.docs vs docPath; GAP-4: impoverished DesignData;
     │                           ARCH-GAP-10: zero Day-1 5-surface TestabilityAndSeamsContract!)
     ▼
[6b. prototype] ──► [7. spec ⇄ review] (D-02: mid-loop replan="failed"; D-18: zero Judge/HITL;
                         │              ARCH-GAP-9: zero FeatureDAG / FoundationSpine F0 split!)
                         ▼
         [9. implementation (strictly serial phases — GAP-5; zero Wave 0 DFT spine — ARCH-GAP-10)]
           ├─ RED: root-Go file bug (D-34), weak ASSERTION_RE (D-38), no real-time PhaseIntegrityLock (ARCH-GAP-11)
           ├─ GREEN: full chat history bloat, hollow symbol gate (D-37), mangled globs (D-36), unlocked runner configs & piped exits
           └─ COMMIT: LLM orchestrator (D-21) + post-replan summary cache poison (D-15)
                         │
                         ▼
         [10/11. verificationConvergenceNode (verify.ts:1193 runs 3 LLM reviews BEFORE buildGate!)]
           ├─ budget-gated buildGate + stale pass (D-04b), severity split (D-39), no Judge/HITL (D-40)
           ├─ ARCH-GAP-10 & ARCH-GAP-11: zero diff-hygiene, anti-cheat AST, entrypoint reachability, diff-hunk
           │  mutation, blind holdouts/EARS-PBT, statechart, blast-radius safety script, parity/perf, or RubFake sieve!
           └─ Node-only lifecycle (D-42) + broken uiTest/apiTest schema (D-41b)
                         │
                         ▼
         [12. docs (GAP-7: read-only!)] ──► [13/14. local merge WITHOUT hermetic local-ci or MergeRefinery
                         │                   (ARCH-GAP-6 & ARCH-GAP-9)]
                         ▼
         [post-run reflection -> learned.md + cleanup.ts (ARCH-GAP-7: prose-only rule accumulation;
           zero Wave 0 lint synthesis, mutation-fail proof, or /no-prose blinded ablation!
           ARCH-GAP-12: cleanup.ts:21-58 rmSync deletes 46/48 runs; missing prompt/tool/rollback-diff
           CAS blobs & index.sqlite [NEW]; cross-repo learned.md leakage in learned.ts:45-50!)]
```

### 3.2 Consolidated Gap Ledger

| ID | Category | Structural Deficiency | Target Pillar, Wave & Requirement |
|---|---|---|---|
| **`GAP-1`** | Ceremony Overload | Zero complexity tiering in `classifyStage` (`src/stages/writers.ts:15-26`): a 2-line bugfix executes ≥20 LLM calls across all 17 stages. | `P2` · `Wave 2` · `REQ-34-007..009`, `REQ-34-031` |
| **`GAP-2`** | Clarification | `requirementsComplete` (`src/stages/artifact-convergence.ts:101-112`) rejects non-empty `openQuestions` instead of routing to HITL Q&A or an autonomous Rulings Ledger. | `P3` · `Wave 2` · `REQ-34-014` |
| **`GAP-3`** | Inverted Graph | Stage 4 `research` (`src/stages/index.ts:139-145`) runs *before* `debug` and `assessment`, researching blindly without dependency versions or root cause. | `P3` · `Wave 2` · `REQ-34-011` |
| **`GAP-4`** | Design Signal | `DesignData` (`src/render/schemas.ts:202-211`) drops ADRs, interface contracts, deepening `CAND-NNN`, and phase dependency metadata. | `P3` / `P4` · `Wave 2`–`3` · `REQ-34-011`, `REQ-34-015` |
| **`GAP-5`** | Serial Monolith | `implementation.ts:970,2468` runs phases strictly serially without a `Wave 0` shared-contract lock or disjoint-`ownsFiles` parallel waves, aborting all later phases on first failure. | `P4` · `Wave 3` · `REQ-34-015` |
| **`GAP-6`** | Context Loss | `debug.rootCause` (`src/prompts.ts:203`) never reaches `spec-writer` or `implementer`; `requirements`/`bdd` never reach Stage 10 reviewers (`src/prompts.ts:481-499`); while Phase N receives bloated transcripts instead of sharded `task-N-brief.md` `[NEW]`. | `P3` / `P4` · `Wave 2`–`3` · `REQ-34-011`, `REQ-34-016` |
| **`GAP-7`** | Dead Docs Stage | `docsWriter` (`src/stages/writers.ts:161`) runs `source-read-only`, unable to merge `DeltaSpec` into `docs/specs/` `[NEW]` or check off `08-task-list.md`. | `P3` / `P6` · `Wave 2` & `4` · `REQ-34-013`, `REQ-34-025` |
| **`GAP-8`** | Loop Divergence | Four hand-copied convergence loops (`gate()`, `artifactConvergenceNode`, `specConvergenceNode`, `verificationConvergenceNode` + dead `reviewStageNode`) drift repeatedly across Specs `01`, `24`, `28`, `30`, `31`, `32`, `33`. | `P7` · `Wave 1` · `REQ-34-028` |
| **`ARCH-GAP-1`** | Passive DAG | `EDGES` (`src/graph/edges.ts:56-86`) is passive; `SUPER_DEV_WORKFLOW` is a flat `{ tolerant: true }` sequence over untyped `state.__*` blackboard keys (`src/types.ts:201-230`). | `P1` / `P2` · `Wave 1`–`2` · `REQ-34-002`, `REQ-34-008` |
| **`ARCH-GAP-2`** | Global State | Seven mutable singletons (`activeRun`, `inFlight`, `heldRunLockPath`, `activeTracker`, `currentRunDir`, `seqCache`, `judge.ts` `runCalls`/`signatureCalls`) prevent concurrent/hermetic runs. | `P1` · `Wave 1` · `REQ-34-006`, `REQ-34-034` |
| **`ARCH-GAP-3`** | Write-Only Team Bus | `src/team/messages.ts` writes `messages.jsonl` that no stage ever reads; replans require full-workflow abort + replay from Stage 1 (`src/extension.ts:745-757`). | `P7` · `Wave 1` · `REQ-34-029` |
| **`ARCH-GAP-4`** | Context Rot | Unbounded `.user-notes.json` (`320 KiB`) and `.knowledge.json` broadcast across every role without token budgets or `<untrusted-context>` fences. | `P4` · `Wave 3` · `REQ-34-016`, `REQ-34-033` |
| **`ARCH-GAP-5`** | Blind Telemetry | Zero token/USD-cost/cache/turn capture in `src/types.ts:42-47` (`AuditEntry.turns` and `backend` in `src/render/super-dev-dir.ts:116-117` are dead fields) and zero blinded regression evals. | `P7` · `Wave 4` · `REQ-34-030` |
| **`ARCH-GAP-6`** | Zero Polymorphic Local CI | `src/stages/lifecycle.ts:178-236` only spawns bare Node `package.json` dev commands, lacking polymorphic 5-surface hermetic `local-ci` (`WebComposeAdapter` Docker/Podman `!override` port/namespace isolation + 4 `--wait` trap guards, `MobileEmulatorAdapter` headless `-read-only` Android / `simctl clone` iOS emulators, `DesktopNativeAdapter` zero-focus-stealing Mach IPC `AXUIElement` / `xvfb-run` / `FlaUI.UIA3`, `CliPtyAdapter` & `LibraryPackageAdapter`, silent container/`logcat`/`.ips` crash forensics, and guaranteed orphan-free teardown). | `P6` · `Wave 4` · `REQ-34-025..027` |
| **`ARCH-GAP-7`** | Prose-Only Rules | *Prose-Only Rule Accumulation Without Lint/AST Synthesis, Mutation-Fail Proof, or `/no-prose` Blinded Ablation*: Architectural invariants, operator corrections, and post-run `reflection` lessons (`src/prompts.ts:1-630`, `agents/*.md`, `src/render/learned.ts:34-75`, `src/render/reflection.ts:51-92`) accumulate unstructured prose instead of synthesizing `Wave 0` lint/AST checks or self-hosting harness invariants with replacement-naming remediation diagnostics (including `typebox@1.1.38` import discipline per `package.json:58,64` and `src/render/schemas.ts:11`), proving failure on a real violation (*mutation-fail proof*), promoting `>= 2`-hit mistake classes into `.super-dev/rule-table.json` `[NEW]` (`/correct`, `docs/references/pstack/skills/correct/SKILL.md:15-31`), and pruning surviving prose via 3-arm blinded ablation (`/no-prose`, `docs/references/pstack/skills/no-prose/SKILL.md:13-46`). | `P4` / `P7` · `Wave 3` & `Wave 4B` · `REQ-34-036`, `REQ-34-037` |
| **`ARCH-GAP-8`** | Stage Topology & KV-Cache | *18-Stage Waterfall, Blurry Stage Boundaries, 14x Cold Repo Re-Exploration & 5-Layer KV-Cache Busting*: `src/stages/index.ts:127-169` executes an 18-stage (23-node) serial prose waterfall where ungrounded stages re-explore the codebase 14–17x from cold start, restate overlapping requirements/scenarios/plans across 10–17 Markdown files + 4 nested Fagan review loops, pair lossy flattened strings (`src/render/knowledge.ts:101-107`) with raw Markdown re-reads (`src/prompts.ts:1-630`), bust prefix KV-caches across 5 layers (`src/session-agent.ts:144-153,301` mutating per-role tool arrays and `structured_output` schemas, `src/agents.ts:42-46` dynamic `learned.md` broadcasts, and `src/render/render.ts:64` / `src/convergence-ledger.ts:450` timestamps), and run 3 parallel LLM reviewers *before* 0-token `buildGateStep` (`src/stages/verify.ts:1193`). | `P2` / `P3` / `P4` · `Wave 2A` (`Phase 3A`) · `REQ-34-038` (`AC-38`) |
| **`ARCH-GAP-9`** | Multi-Feature Bottleneck | *Single-Feature Monolithic Pipeline Lacking Early `FeatureDAG`, `FoundationSpine F0`, Parallel Feature Lanes, or `MergeRefinery`*: `src/setup.ts:173-183` (`nextSpecNumber` scanning `docs/specifications/` without epic/lane isolation) and `src/stages/index.ts:127-169` force multi-capability epics through a single monolithic Stage 1–8 spec funnel, serialize unrelated capabilities behind shared central router/ORM-schema/navigation/locale hub files (`docs/references/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md:9-11`), and couple all features into one Stage 10–14 verify/replan loop where one broken feature resets healthy siblings—lacking post-grounding `FeatureDAG` (`G1..G6`), `FoundationSpine F0`, `HostResourceGovernor`, or Bors-style Batch-then-Bisect `MergeRefinery`. | `P2` / `P3` / `P4` · `Wave 2B` (`Phase 3B`) · `REQ-34-039` (`AC-39`) |
| **`ARCH-GAP-10`** | Testability & SOTA Verify | *Missing Day-1 5-Surface Design-for-Testability Contracts & SOTA Verification Gates*: `src/render/schemas.ts` lacks upstream DFT contracts (`TestabilityAudit`, `observableSurface` + second-view persistence, and `TestabilityAndSeamsContract` mandating Functional Core / Imperative Shell, `Providers` clock/ID/RNG seams, Dual-Adapter `Prod* + Fake*` shared `*.contract.test.*` suites, Triple-Gated `/__test__/*` & `<userDataDir>/control.sock` `[NEW]` `app-ctl` with Anti-Shortcut Law + prod-404 probe, and Day-1 5-surface hooks built in `Wave 0`), while `src/stages/verify.ts` lacks `Verify-DAG v2` gates (`V0` `0`-token AST diff-hygiene, `V1` diff-hunk mutation adequacy + assertion monotonicity, `V2a` clean-context blind compositional/negative holdouts + shrunk EARS-PBT probes, `V2b` `/statechart` TLC/Lean4 + stateful PBT trace replay, `V2c` `/blast-radius` executed safety scripts, `V2d` `visual-parity`/`benchmark-checklist` gates, and `V4` `RubFake` deterministic false-positive filtering + 3-way fault routing). | `P4` / `P5` · `Wave 3` & `Wave 4A` · `REQ-34-040`..`REQ-34-042` (`AC-40`..`AC-42`) |
| **`ARCH-GAP-11`** | False-Green & Anti-Cheat | *False-Green Threat Displacement (Unlocked Runner Configs, Piped Test Exit Masking, Internal Self-Mocking, Test-Env `src/` Bifurcation, Swallowed `catch` Blocks & Unwired "Island of Green" Orphaned Modules)*: `createSafetyExtensionFactory` (`src/safety.ts:141-165`) enforces zero real-time `PreToolUse` phase write fences on accepted RED/E2E tests, runner/harness configs (`vitest/jest/playwright/cypress.config.*`, `conftest.py`, `pytest.ini`, `package.json#scripts.test`, `Makefile`, `tsconfig*.json`, `tests/setup.*`), or out-of-`ownsFiles` paths (and provides no `control.testDefects` `challenge-test` escape guidance on block) while permitting `|| true` exit suppression and piped test commands (`| tail`, `| head`) without `set -o pipefail`; `resolveTestListerArgv` (`src/build-runner/gates.ts:1905-1926`) never checks `postCollectedTestIds ⊇ baselineCollectedTestIds` monotonicity while `changedNotClaimed` in `computeChangeGate` (`src/build-runner/gates.ts:2187-2188`) is advisory-only; `assertionPresenceGaps` (`src/stages/implementation.ts:558-579`) and Stage 10 lack zero-token polyglot AST bans on internal module self-mocking (`vi.mock('../...')`), E2E runtime self-patching (`page.route` / `innerHTML`), `NODE_ENV === 'test'` / `VITEST` / `PYTEST_CURRENT_TEST` / `testing.Testing()` bifurcation in `src/` (which fools even `V2a` blind holdouts running inside test runners), hardcoded `MOCK_*`/`SAMPLE_*` constants & no-op UI handlers, and swallowed `catch { return [] }` blocks masking DB/API crashes from `local-ci` LCI-4; and Stage 10 lacks a `0`-token production-entrypoint call-graph reachability gate (`knip --production` / `dependency-cruiser` `no-orphans` / `go deadcode -test=false` / `cargo check --bins --lib -D dead_code`) to catch unit-tested "Island of Green" orphaned modules with `0` production callers. | `P4` / `P5` · `Wave 3` & `Wave 4A` · `REQ-34-043`..`REQ-34-044` (`AC-43`..`AC-44`) |
| **`ARCH-GAP-12`** | Observability & Continuity | *Observability Amnesia (`cleanup.ts` Destructive `rmSync`, Missing Prompt/Tool/Rollback-Diff Payloads, Zero Cross-Run SQL Index, Missing Local Capture-Mode/Secret-Masking/Purge & Scrubbing Controls) & Multi-Iteration Continuity Decay (Cold Repo Re-Scans, Missing `syncCommit` Decision Tombstones & Cross-Repo `learned.md` Leakage)*: `cleanupOldRuns()` (`src/render/cleanup.ts:21-58`, invoked in every pipeline `finally` at `src/extension.ts:799`) executes destructive `rmSync` (`>30d`) and `unlinkSync` (`>7d`) without cold archival (`46/48` historical runs in `~/.super-dev/stats.json` permanently destroyed and `0` files surviving in `~/.super-dev/traces/`), while simultaneously lacking local operational capture-mode & secret-masking governance (`FlightRecorderPrivacyConfig` defaulting to `DEFAULT_CAPTURE_MODE = "full"` with credential/secret masking before SHA-256 hashing, `allowUnmaskedSecrets: true`-gated `"full-raw"`, and explicit `"metadata-only"` zero-CAS-blob privacy opt-out via `resolveEffectiveCaptureMode` & `/super-dev logs mode <full|full-raw|metadata-only>`), a discriminated 5-scope operator hard-deletion right (`purgeFlightRecorderData` / `/super-dev logs purge` over `FlightRecorderPurgeRequestSchema` `scope: "run" | "repo" | "blob" | "age" | "all"` under exclusive `~/.super-dev/.flight-recorder.lock` `[NEW]` with `PRAGMA secure_delete = ON`, `diagnostics_fts` `'rebuild'`, and `PRAGMA wal_checkpoint(TRUNCATE); VACUUM; PRAGMA wal_checkpoint(TRUNCATE);` leaving `0`-byte `~/.super-dev/index.sqlite-wal` `[NEW]` residue), or local-by-default / AST-scrubbed (`scrubFixtureToSyntheticSkeleton` + `RefusedUnscrubbedRepoExport`) postmortem harvesting; `dumpTrace` (`src/session-agent.ts:681`) is off unless `SUPER_DEV_DEBUG=1`; `src/pi-spawn.ts:437,489-617` passes `--no-session` and drops streamed NDJSON turns, tool arguments, stdout/stderr, and exit codes in flight; `rollbackWorktreeTo` (`src/tracking.ts:200-222`) runs `git reset --hard` + `git clean -fd` without snapshotting pre-rollback failure `git diff` patches; `appendRunEvent` (`src/runlog.ts:187-192`) truncates `>64 KB` payloads while `SpawnResult` (`src/types.ts:43-48`) omits `cacheReadTokens`/`reasoningTokens`/`ttftMs`, `spanId`/`parentSpanId`, and any `node:sqlite` cross-run index (`docs/references/pstack/skills/poteto-mode/playbooks/trace-forensics.md:8`); and across Iteration `1..30` on the same repository, `pi-super-dev` cold-scans the codebase every run without a `(relPath, gitBlobSha)`-keyed `~/.super-dev/projects/<repoSlug>/repo-map.sqlite` `[NEW]` cache, lacks `.super-dev/invariants.json` `[NEW]` `syncCommit` decision tombstones (`docs/references/pstack/skills/maintain-formal-verification-skill/SKILL.md:28-45`) or maintained `.pi/skills/verify-<app>/features/*.md` `[NEW]` regression journeys (`docs/references/pstack/skills/maintain-verification-skill/SKILL.md:25-36`), and leaks `macotestdashboard`-specific DTOs (`StepMcp`) across all repositories via unscoped `byLang["any"]` in `src/render/learned.ts:45-50`. | `P3` / `P7` · `Wave 2A` & `Wave 4B` · `REQ-34-045`..`REQ-34-046` (`AC-45`..`AC-46`) |

---

## 4. Prompt-vs-Runtime Contradictions, Dead/Miswired Personas & Reward-Hacking Vectors

### 4.1 Agent Inventory (`32` Top-Level `agents/*.md` + `5` `agents/lang/*.md`)

- **28 Valid Active Role Manifests:** `task-classifier`, `requirements-clarifier`, `requirements-reviewer`, `bdd-scenario-writer`, `bdd-reviewer`, `research-agent`, `debug-analyzer`, `code-assessor`, `architecture-designer`, `architecture-improver`, `product-designer`, `ui-ux-designer`, `design-reviewer`, `prototype-runner`, `spec-writer`, `spec-reviewer`, `tdd-guide`, `red-boundary-classifier`, `tdd-coverage-classifier`, `implementer`, `code-reviewer`, `adversarial-reviewer`, `api-tester`, `ui-tester`, `docs-executor`, `judge`, `replan-lead`, `reflection` (paired with `agents/lang/{backend,frontend,go,python,rust}.md`).
- **3 Dead / Orphaned Role Manifests (Retire in `Wave 3`, `REQ-34-019`):**
  1. `agents/qa-agent.md` (`76` lines) + unused `buildQaPrompt` (`src/prompts.ts:474-477`): `0` production callers (`runBuildGate` replaced it).
  2. `agents/build-cleaner.md` (`44` lines): `0` references in `src/` (replaced by deterministic `cleanup()` in `src/helpers.ts:439`).
  3. `agents/handoff-writer.md` (`62` lines): `0` references in `src/`.
- **1 Severely Miswired Role Manifest (Split/Replace in `Wave 1` & `Wave 3`, `REQ-34-019`, `REQ-34-029`):**
  4. `agents/orchestrator.md` (`42` lines): Describes **Stage 1 Setup** (`git fetch`, `git worktree add`, `SetupControl` JSON — handled deterministically in `src/setup.ts`), yet is spawned for **Stage 9 Phase Commit** (`src/stages/implementation.ts:2473`), **Stage 9 Summary** (`:2497`), and **Stage 14 Merge** (`src/stages/writers.ts:169`)!

### 4.2 11 Verified Prompt-vs-Runtime Contradictions (`PROMPT-01` .. `PROMPT-11`, `REQ-34-019`)

| ID | Agent / Prompt File | System Prompt Instruction | Runtime / Validator Reality | Failure Consequence |
|---|---|---|---|---|
| `PROMPT-01` | `agents/spec-writer.md:30-32` vs `src/prompts.ts:234` | *"Write the three documents to `{spec_directory}/{output_filenames[0..2]}` ... then call `structured_output`."* | `prompts.ts:234` forbids writing files (`source-read-only` strips `write`/`edit` in `session-agent.ts:148-150` & `pi-spawn.ts:442`; `renderAndWrite` renders them). | Wastes turns failing `write` calls or writes duplicate files via `bash` that poison `readSpecDoc` globs. |
| `PROMPT-02` | `agents/architecture-improver.md:39-46` vs `src/prompts.ts:208` | *"Grilling Loop: walk the design tree with user... Write document... Use `CAND-NNN`."* | Single-shot headless `source-read-only` call; `DesignData` (`schemas.ts:202-211`) has no `CAND-NNN` fields. | Model tries interactive grilling or drops deepening structure. |
| `PROMPT-03` | `agents/prototype-runner.md:19-34` vs `src/prompts.ts:226` | *"Emit Signal: `PROTOTYPE_COMPLETE`, `PROTOTYPE_COMPLETE_WITH_CAVEATS`, ..."* | `prompts.ts:226` & `schemas.ts:218`: *"verdict MUST be `pass` or `fail`. Never `PROTOTYPE_COMPLETE`."* | Exact Postmortem-0001 28-round livelock instruction still live in system prompt. |
| `PROMPT-04` | `agents/requirements-clarifier.md:9-35` vs `src/prompts.ts:172` | *"Ask exactly ONE question per turn... Six Forcing Questions."* | Single-turn call; `artifact-convergence.ts:101-112` fails gate on non-empty `openQuestions`. | Model either fails control extraction asking a question or hallucinates product answers. |
| `PROMPT-05` | `agents/{architecture,product,ui-ux}-designer.md` (`:26`, `:7,19-25,29`, `:21`) | *"Invoke architecture-designer / ui-ux-designer"* and *"Wait for user selection"*. | Child agent has no subagent tool and no user interaction channel. | Hallucinated tool calls or stalled single-turn output. |
| `PROMPT-06` | `agents/tdd-guide.md:36` vs `src/prompts.ts:364,368` vs `agents/lang/rust.md:14` | `tdd-guide.md:36` allows `scaffoldPlan` declaration stubs. | `prompts.ts:364` & `rust.md:14` forbid any production file during RED and `prompts.ts:368` omits `scaffoldPlan` from `<control>` keys. | 3-way contradiction inside the same RED prompt; triggers `checkRedWriteBoundary` rejections (`implementation.ts:1221`). |
| `PROMPT-07` | `agents/judge.md:11-19` vs `src/stages/judge.ts:37` | Lists only 5 routes (`re-author-tests`, `challenge-test`, `fix-environment`, `continue`, `escalate-now`). | `judge.ts:37` & `prompts.ts:507-515` define 8 routes (adding `implementer-retry`, `replan-upstream`, `allow-scaffold`). | Biases Judge away from the 3 newest recovery routes. |
| `PROMPT-08` | `agents/docs-executor.md:16-49` vs `src/prompts.ts:623` | Mandates editing Task List, Implementation Plan, Spec, and `workflow-tracking.json`. | `writers.ts:161` runs `source-read-only`; `prompts.ts:623` forbids project doc edits. | Wasted tool errors trying to mutate read-only files. |
| `PROMPT-09` | `agents/code-reviewer.md:18-29,38` vs `src/stages/implementation.ts:1302` & `src/helpers.ts:321` | Demands `Blocked / Changes Requested / Approved` + 9 code dimensions; `helpers.ts:321` reads missing `dimensionsCovered`. | Reused for RED test review expecting `"strong" | "weak"`; `CodeReviewData` (`schemas.ts:170-176`) lacks `dimensionsCovered`. | Causes `red-review-rejected` loops (`2026-08-19T02-01-12`) and dead `dimensionsCovered: []`. |
| `PROMPT-10` | `src/prompts.ts:602` (`buildFixPrompt`) vs `src/stages/verify.ts:390-452` | Appends `GIT_CROSSCHECK_WARNING` and asks fixer to manually edit `*-implementation-summary.md`. | `runVerificationFix` never runs `computeChangeGate` and `*-implementation-summary.md` is template-rendered. | Misleading threat + manual edits to rendered summary docs. |
| `PROMPT-11` | `skills/super-dev/SKILL.md:3,18` & `docs/usage.md:38,72` | Claims *"21 specialist agents spawned directly as `pi` subprocesses"*, `v0.2.1`, and Stage 9 `QA`. | Repo has 32 agents + 5 lang profiles, defaults to `session` backend, is at `v0.2.9`, and `qa-agent` is dead. | Stale operator & skill documentation. |

### 4.3 Reward-Hacking & Test-Gaming Vectors (`HACK-01` .. `HACK-04`)

1. **`HACK-01` — Implementer Blindness to `requireNotContains` (`src/prompts.ts:460-471`):** `buildImplementPrompt` injects `requireFiles` and `requireContains` while omitting `requireNotContains`, guaranteeing Attempt-1 violations (`REQ-34-016`, `REQ-34-019`).
2. **`HACK-02` — Unverified Research "Unavailable" Escape Hatch (`src/stages/artifact-convergence.ts:87-99`):** `researchUnavailableDisclosure` lets `research-agent` pass `researchComplete` with `sources: []` merely by claiming `"tool unavailable"` in prose without runtime verification of tool failures (`REQ-34-032`).
3. **`HACK-03` — Hollow File Symbol Gate (`src/build-runner/gates.ts:2237-2243`, `D-37`):** Bare `package main`, `import os`, `use std::fmt;`, or `export {};` passes `computeSymbolGate` (`REQ-34-018`).
4. **`HACK-04` — Title-Only Assertion Gate & Unprotected RED Tests (`src/stages/implementation.ts:558-579`, `D-38`):** Bare `\bshould\b` in test titles passes `assertionPresenceGaps`, and accepted RED tests lack a post-GREEN SHA-256 `RedSnapshotLock` (`REQ-34-017`).

---

## 5. Master Wave 0–4 Remediation Rollup

| Delivery Wave | Primary Focus | Dossier Defects & Gaps Remediated | Governing Requirements (`01-requirements.md`) |
|---|---|---|---|
| **`Wave 0`** | P0 Stop-Bleeding & Hermetic Test Restoration | `D-01`..`D-03`, `D-04a`, `D-05`..`D-09` (`9` critical/high stop-bleeding bugs + `verification-fix-commit.test.ts`) | `REQ-34-001`..`REQ-34-005` (`AC-01`..`AC-05`) |
| **`Wave 1`** | `RunContext`, Unified `ConvergenceEngine`, 2-Strike Premise Check & `GitCheckpointLedger` | `D-10`..`D-26`, `D-27a`, `D-41a` (safety/schema), `GAP-8`, `ARCH-GAP-1`..`3` (`18` runtime/replan/convergence bugs) | `REQ-34-001`, `REQ-34-003`, `REQ-34-005`..`REQ-34-006`, `REQ-34-028`..`REQ-34-029` (`AC-01`,`03`,`05`,`06`,`28`,`29`) |
| **`Wave 2`** (`Wave 2A` & `Wave 2B`) | 6-Stage SOTA Topology (`S1..S6` + `spec-spine.json` `[NEW]` + 4-Layer KV-Cache), 3-Tier Playbook Router, Grounding-First Graph, `DeltaSpec`, Multi-Iteration Continuity Engine (`repo-map.sqlite` `[NEW]`, `syncCommit` `invariants.json` `[NEW]` Tombstones & `features/*.md` `[NEW]` Upkeep) & Early Multi-Feature `FeatureDAG` + `FoundationSpine F0` + `MergeRefinery` | `D-17` (`escalateTier`), `D-28`..`D-33`, `GAP-1`..`GAP-4`, `GAP-6`..`GAP-7`, `ARCH-GAP-8`, `ARCH-GAP-9`, `ARCH-GAP-12` (multi-iteration continuity: incremental git-blob-SHA `repo-map.sqlite` `[NEW]`, `syncCommit` decision tombstones & verification feature-map upkeep) | `REQ-34-007`..`REQ-34-014`, `REQ-34-031`, `REQ-34-038`, `REQ-34-039`, `REQ-34-046` (`AC-07`..`AC-14`, `AC-31`, `AC-38`, `AC-39`, `AC-46`) |
| **`Wave 3`** | Wave-0 Testability Spine & Day-1 5-Surface DFT, Lint Synthesis, Sharded TDD, `RedSnapshotLock`, Real-Time `PhaseIntegrityLock` + Judge-Approved `rebaselinePhaseIntegrityLock`, Polyglot/Go Build Hardening & Prompt Cleanup | `D-31` (lockfile hash), `D-34`..`D-38`, `D-41a` (`<untrusted-context>`), `GAP-5`, `ARCH-GAP-7` (`Wave 0` lint synthesis & harness invariants), `ARCH-GAP-10` (Day-1 5-surface DFT & `Wave 0` Testability Spine), `ARCH-GAP-11` (`PreToolUse` `PhaseIntegrityLock`, Judge-approved `rebaselinePhaseIntegrityLock`, harness-config freeze, pipefail guard & test-inventory monotonicity), `PROMPT-01`..`11`, 3 dead agents + `orchestrator.md`, `HACK-01`..`04` | `REQ-34-015`..`REQ-34-019`, `REQ-34-033`, `REQ-34-036`, `REQ-34-040`, `REQ-34-043` (`AC-15`..`AC-19`, `AC-33`, `AC-36`, `AC-40`, `AC-43`) |
| **`Wave 4`** (`Wave 4A` & `Wave 4B`) | Risk-Adaptive `Verify-DAG v2` (`V0` Diff-Hygiene + Anti-Cheat AST + `V0.3` Entrypoint Reachability, `V1` Diff-Hunk Mutation, `V2a..d` Blind Holdouts/EARS-PBT/`statechart`/`blast-radius`/Parity/Perf, `V4` `RubFake` + `/interrogate`, `V5` 3-Way Router), Polymorphic 5-Surface `local-ci` Engine, Local-Only CAS `.zst` Flight Recorder + `node:sqlite` `index.sqlite` `[NEW]` + `purgeFlightRecorderData` + Scrubbed Trace-to-Eval Harvester & Govern/Evals (`/correct` + `/no-prose`) | `D-04b` (`BUG-08`), `D-25` (Stage 10 HITL), `D-27b`, `D-39`..`D-40`, `D-41b`, `D-42`..`D-44`, `ARCH-GAP-5`..`7` (5-surface `local-ci`, `/correct` 2-hit rule promoter & `/no-prose` blinded ablation), `ARCH-GAP-10` (`Verify-DAG v2` SOTA verification gates), `ARCH-GAP-11` (`V0.2` polyglot anti-cheat AST & `V0.3` production-entrypoint reachability), `ARCH-GAP-12` (`DEFAULT_CAPTURE_MODE = "full"` secret-masked CAS `.zst` Flight Recorder with `allowUnmaskedSecrets`-gated `"full-raw"` & `"metadata-only"` opt-out via `/super-dev logs mode`, `index.sqlite` `[NEW]`, `.flight.zst` `[NEW]` tiered retention + `365d` `pinnedBlobRetentionDays` cap, 5-scope `purgeFlightRecorderData` hard deletion under `~/.super-dev/.flight-recorder.lock` `[NEW]` + FTS5 `'rebuild'` + dual `wal_checkpoint(TRUNCATE)` / `VACUUM` `0`-byte WAL proof, `<repoSlug>`-partitioned `learned.json` `[NEW]`, & local-by-default `~/.super-dev/projects/<repoSlug>/eval-fixtures/<fixtureId>.json` `[NEW]` / AST-scrubbed Trace-to-Eval Harvester) | `REQ-34-020`..`REQ-34-027`, `REQ-34-030`, `REQ-34-032`, `REQ-34-034`..`REQ-34-035`, `REQ-34-037`, `REQ-34-041`..`REQ-34-042`, `REQ-34-044`..`REQ-34-045` (`AC-20`..`AC-27`, `AC-30`, `AC-32`, `AC-34`..`AC-35`, `AC-37`, `AC-41`..`AC-42`, `AC-44`..`AC-45`) |
