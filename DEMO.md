# 5-Minute Walkthrough: Automated Live Patrol, Staged Release & Auto-Rollback

> **Self-contained public walkthrough** — no local Docker stack or private credentials required.  
> All timings and counts below come from recorded staging drills (29 November 2026) and three consecutive live patrol rounds (29 November, 30 November, and 7 December 2026). Release scripts, event logs, check lists and triage rules are not published here; they are available on request (see the [README](README.md#access-status-and-terms)).

---

## Minute 0:00–1:00 — Problem

Business AI workflows often live inside a visual editor's database with no version lock, no staging gate, and no rollback path. In Track A (an approval-gated intake workflow), each version is frozen before release, and promotion is refused for any version that has not passed staging.

---

## Minute 1:00–2:15 — Throwaway Staging, Timer Verification & Drill A

Each release candidate runs first in an isolated, throwaway staging environment.

1. **Regression:** v1 `12 / 12`; v2 `13 / 13`, locally and in GitHub Actions (`2 min 19 s`).
2. **Scheduled trigger:** an unattended timed run, verified **4 times** (3 locally, 1 on GitHub Actions).
3. **Drill A (a deliberately broken version):** staging caught **2 failures**; forcing promotion was refused because it had not passed staging.

---

## Minute 2:15–3:30 — Drill B: Post-Release Auto-Rollback (254 s → 55 s)

- **Injected fault:** a version that passes staging (`13 / 13`) but fails only in the target environment.
- **Round 1 (`254 s`):** the smoke test failed and the version was rolled back automatically, but the readiness probe waited too long.
- **Round 2 (`55 s`):** after the probe was fixed, failure was detected in `37 s`, and automatic rollback restored `v2` with `5 / 5` smoke checks passing in `18 s`.
- **Manual rollback and re-release:** `18 s` / `20 s`.

---

## Minute 3:30–4:30 — Weekly Live Patrol (3 Demos, 20 Checks)

Once a week, GitHub Actions runs an unattended patrol against three live AI demos from outside the system, including real LLM responses, not just HTTP `200`.

| Round | Trigger | Total Checks | Outcome |
|---|---|---|---|
| 29 Nov 2026 | Manual | 19 / 20 (`68 s`) | 1 account fault |
| 30 Nov 2026 | Scheduled (cron) | 19 / 20 (`1 m 38 s`) | 1 account fault, tracked in 1 summary issue |
| 7 Dec 2026 | Scheduled (cron) | 19 / 20 (`60 s`, 9 LLM calls) | 1 account fault |

---

## Minute 4:30–5:00 — Triage Boundary & Alert-to-Fix Loop

The patrol sorts failures so that coding agents are never dispatched onto credential or security incidents; account faults are marked for a person to act.

- **Planted alert drill (29 Nov 2026, job #20):** fixed by Codex in ~2 minutes, passed `87` offline container tests, and passed Claude Code cross-vendor review in under 4 minutes total.
- Nothing is auto-merged or auto-deployed.

---

## Boundaries & What This Walkthrough Does Not Prove

- **Staging uses a fake model stub:** Proves workflow wiring, validation, retries, and rollback mechanics—not model accuracy.
- **Rollbacks were controlled drills:** Production auto-rollback on an unplanned failure has not yet occurred organically.
- **Single-workflow release scope:** Only the Track A business workflow uses the release route so far.
- **Small patrol sample:** Three rounds are not enough to declare a final false-positive rate.
