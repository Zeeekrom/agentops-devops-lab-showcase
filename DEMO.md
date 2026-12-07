# 5-Minute Walkthrough: Automated Live Patrol, Staged Release & Auto-Rollback

> **Self-contained public walkthrough** — no local Docker stack or private credentials required.  
> All timings, counts, and event traces below come from recorded staging drills (29 November 2026) and three consecutive live patrol rounds (29 November, 30 November, and 7 December 2026), with internal hosts, domains, and account identifiers redacted.

---

## Walkthrough Overview (5 Minutes)

```mermaid
flowchart LR
    B["0:00-1:00<br/>Build & Freeze<br/>(SHA-256 + Placeholder)"] --> S["1:00-2:15<br/>Throwaway Staging<br/>(Offline + Fake Secrets + Timer)"]
    S -->|"Fail"| R1["Refuse Release<br/>(Drill A: 29-33 s)"]
    S -->|"Pass (13/13)"| P["2:15-3:30<br/>Promote & Smoke Test<br/>(Live Check)"]
    P -->|"Smoke Fails"| RB["Auto-Rollback<br/>(Drill B: 55 s)"]
    P -->|"Pass (5/5)"| W["3:30-4:30<br/>Weekly Live Patrol<br/>(19/20 + Single Issue)"]
    W -->|"Code vs Account Triage"| A["4:30-5:00<br/>Board Alert -> Fix -> Offline Test -> Review"]
```

---

## Minute 0:00–1:00 — Problem & Versioned Workflow Artifact

Business AI workflows often live inside a visual editor's database with no version lock, no staging gate, and no rollback path. In Track A (an approval-gated intake → local-model extraction → deterministic validation → idempotent ledger workflow):

1. **Code-generated definition:** The workflow JSON is generated deterministically from code and frozen with a `SHA-256` checksum before release.
2. **Environment separation:** Environment-specific IDs (such as the local model flow ID) are stored as a placeholder (`__MODEL_FLOW_ID__`) in the frozen artifact and injected only at deploy time.
3. **Immutable gate:** Promoting a version refuses any file whose checksum does not match the frozen manifest, or that has not passed staging on the same machine.

---

## Minute 1:00–2:15 — Throwaway Staging, Timer Verification & Drill A

Each release candidate spins up an isolated, throwaway staging compose stack (no internet access, synthetic secrets, stand-in model endpoint) and destroys all staging volumes when done.

1. **Deterministic regression suite:**
   - **v1:** `12 / 12` checks passed (`85 s` and `86 s`). Adding v2's retry case ("transient HTTP 500 on first extraction, succeed on retry") correctly fails v1 (`12 passed, 1 failed`).
   - **v2:** `13 / 13` checks passed locally (`88 s`) and in GitHub Actions (`2 min 19 s`).
2. **Real scheduled trigger proof:** Staging rewrites the daily 09:00 schedule node to every 1 minute (the only permitted staging mutation) and waits for an unattended cron execution (`scheduled-YYYYMMDD-HHMM`), verified **4 times** (3 locally, 1 on GitHub Actions).
3. **Drill A (Missing Validation Rule — Caught in Staging):**
   - **Injected fault:** Removed the invalid-date check from v2 (`drill-a`).
   - **Result:** Staging caught **2 failures** (missing date; impossible date `Feb 30`, `29–33 s`). Attempting to force-promote `drill-a` was refused because it had not passed staging.

<details>
<summary>Sanitized Staging & Release Event Log (29 November 2026, 17 recorded runs)</summary>

| # | Action | Version | From | Result | Checks | Duration | Notes |
|---|---|---|---|---|---|---|---|
| 1 | `stage` | `v1` | — | `ok` | 12 / 12 | 85 s | Timer fired (`scheduled-20261129-1416`) |
| 2 | `stage` | `v1` | — | `failed` | 12 / 13 | 29 s | Rejected by v2 retry case (HTTP 500) |
| 3 | `stage` | `v2` | — | `ok` | 13 / 13 | 88 s | Timer fired (`scheduled-20261129-1419`) |
| 4 | `stage` | `v1` | — | `failed` | 12 / 13 | 25 s | Re-verified v1 caught by new test |
| 5 | `stage` | `v1` | — | `ok` | 12 / 12 | 86 s | Timer fired (`scheduled-20261129-1421`) |
| 6–7 | `stage` (Drill A) | `drill-a` | `v2` | `failed` | 11 / 13 | 33 s / 29 s | Missing-date & `Feb 30` cases failed; promote refused |
| 8 | `promote` | `v1` | — | `ok` | 5 / 5 smoke | 20 s | Clean baseline publish |
| 9 | `promote` | `v2` | `v1` | `ok` | 5 / 5 smoke | 19 s | Promoted to v2 |
| 10 | `stage` (Drill B) | `drill-b` | `v2` | `ok` | 13 / 13 | 32 s | Staging-only ledger hostname passed staging |
| 11–12 | `promote` + `auto-rollback` | `drill-b` → `v2` | `v2` | `failed` → `ok` | 5 / 5 smoke | 234 s + 20 s (**254 s**) | Initial probe waited on unreachable ledger |
| 13–14 | `rollback` + `promote` | `v1` → `v2` | `v2` | `ok` | 5 / 5 smoke | 18 s / 20 s | Manual rollback & re-release verified |
| 15–17 | `stage` + `promote` + `auto-rollback` | `drill-b` → `v2` | `v2` | `failed` → `ok` | 5 / 5 smoke | 37 s + 18 s (**55 s**) | Fixed probe asks only version; **78% faster recovery** |

</details>

---

## Minute 2:15–3:30 — Drill B: Post-Release Auto-Rollback (254 s → 55 s)

```mermaid
sequenceDiagram
    participant R as Release Script
    participant S as Staging Stack
    participant L as Live Workflow Engine
    participant P as Version Probe
    R->>S: Stage drill-b (staging-only URL)
    S-->>R: 13/13 passed (32 s)
    R->>L: Import & publish drill-b, restart
    R->>P: Poll live health & smoke test
    P-->>R: Smoke failed (4 HTTP 500 errors, 37 s)
    R->>L: Auto-rollback to v2 & restart
    L-->>R: Rollback smoke 5/5 passed (18 s, 55 s total)
```

- **Injected fault:** `drill-b` replaced the live ledger endpoint with a staging-only hostname (`ledger-stage`). Staging passed `13 / 13` (`32 s`), simulating a bug that only surfaces in the target environment.
- **What broke in Round 1 (`254 s`):** The readiness probe hit the business submission endpoint, which waited on the unreachable ledger and returned `500`—misinterpreted as "service still starting".
- **Fix & Round 2 (`55 s`):** Changed the probe to query only the workflow's own version endpoint. Failure was detected in `37 s`, and automatic rollback restored `v2` with `5 / 5` smoke checks passing in `18 s`.

---

## Minute 3:30–4:30 — Weekly Live Patrol (3 Demos, 20 Checks)

Every Monday, GitHub Actions runs an unattended patrol against three live AI demos from outside the system, checking access gates, cold-start health, model manifests, and real LLM responses (including output guardrails, not just HTTP `200`).

| Round | Trigger | Total Checks | Outcome | Key Finding |
|---|---|---|---|---|
| 29 Nov 2026 | Manual (full tokens) | 19 / 20 (`68 s`) | 1 account fault | Demo A Model 2 returned `403` permission error (had worked on 21 Nov) |
| 30 Nov 2026 | Scheduled (cron) | 19 / 20 (`1 m 38 s`) | 1 account fault | Same fault tracked in 1 summary issue (no duplicate issue spam) |
| 7 Dec 2026 | Scheduled (cron) | 19 / 20 (`60 s`, 9 LLM calls) | 1 account fault | Demo A `6/7`, Demo B `6/6`, Demo C `7/7`; cold starts `28.2 s / 17.7 s / 17.3 s`; origin bypasses `403` |

<details>
<summary>Sanitized Per-Check Breakdown (7 December 2026 Scheduled Run)</summary>

- **Demo A (`6 / 7`):** Origin health + cold start `28.2 s` ✅ · Direct origin bypass rejected (`403`, `0.4 s`) ✅ · Unauthenticated redirect to login (`0.1 s`) ✅ · Model manifest (`1.1 s`) ✅ · Model 1 real call (`8.7 s`, 1,045 in / 148 out) ✅ · Model 2 real call (`0.5 s`, retried once, HTTP `403` IAM/Marketplace permission) ❌ · Model 3 real call (`2.8 s`, 1,046 in / 139 out) ✅.
- **Demo B (`6 / 6`):** Origin health + cold start `17.7 s` ✅ · Origin bypass `403` (`0.6 s`) ✅ · Login redirect (`0.1 s`) ✅ · Scenario manifest (`1.0 s`) ✅ · Alert narration guardrail `PASS` (`3.5 s`) ✅ · Vision triage (`2.0 s`, `RouteToHuman`) ✅.
- **Demo C (`7 / 7`):** Origin health + cold start `17.3 s` ✅ · Origin bypass `403` (`0.7 s`) ✅ · Login redirect (`0.1 s`) ✅ · Model manifest (`1.2 s`) ✅ · 3 model real calls (`13.6 s` / `11.4 s` / `15.8 s`, multi-step retrieval + non-empty verified answers) ✅.

</details>

---

## Minute 4:30–5:00 — Triage Boundary & Alert-to-Fix Loop

The patrol classifies failures into four buckets so coding agents are never dispatched onto credential or security incidents:

| Category | Example | Automated Action |
|---|---|---|
| `security` (门没锁) | Missing login gate or open origin | Blocked from auto-fix; stop & fix exposure |
| `account` (账号/权限) | Demo A Model 2 HTTP `403` | Marked **"person must act"**; dispatch refused by DB check |
| `down` (服务挂了) | Origin 5xx / timeout | Retried once; recheck button available |
| `code` (代码/内容问题) | Guardrail bypass or malformed `200` | Eligible for 1-click dispatch to workspace copy → offline container test → cross-vendor review |

- **Planted alert drill (29 Nov 2026, job #20):** Dispatched from the alert panel, fixed by Codex in ~2 minutes (truncating table error details to 120 chars while keeping full JSON intact), passed `87` offline container tests, and passed Claude Code cross-vendor review in under 4 minutes total.
- **False-alarm review schedule:** Three rounds completed (29 Nov, 30 Nov, 7 Dec); automated dispatch for repeated `code` alerts waits until 14–21 December after evaluating false-alarm rates, and **never** auto-merges or auto-deploys.

---

## Boundaries & What This Walkthrough Does Not Prove

- **Staging uses a fake model stub:** Proves workflow wiring, validation, retries, and rollback mechanics—not model accuracy.
- **Rollbacks were controlled drills:** Production auto-rollback on an unplanned failure has not yet occurred organically.
- **Single-workflow release scope:** Only the Track A business workflow uses the versioned `build → stage → promote → rollback` pipeline so far.
- **Small patrol sample:** Three rounds are not enough to declare a final false-positive rate.
