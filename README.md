# AgentOps & DevOps Engineering Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md) [![5-Min Demo](https://img.shields.io/badge/5--Min%20Demo-0D47A1?style=flat-square)](DEMO.md)

**From AI prototype to production: a DevOps pipeline for AI workflows and AI agents**

## Abstract

AI agents are easy to start and hard to run in production. AI tools are used by 90% of software professionals, yet 30% trust the code they produce little or not at all [1]; 42% of committed code is AI-generated or assisted, and only 48% of developers always verify it before committing [2]. Gartner forecasts that over 40% of agentic AI projects will be cancelled by the end of 2027 [3]. Organisations often have the governance and the business knowledge. What is missing is the engineering in between: a pipeline that builds, tests, reviews, releases, schedules, monitors and recovers what the agents do.

**The purpose of this project is to build that pipeline and to measure it**, from prototype to production, on two tracks: (A) business workflows that use AI, and (B) the AI coding agents that build software. It is assembled from existing tools (n8n, Langflow, Langfuse, PostgreSQL, Grafana, Docker, MCP) with Claude Code, Codex and OpenCode as workers.

**The project is in progress.** Of nine pipeline stages, four work today, four work in part and one has not started ([section 3](#3-the-pipeline-target-and-current-state)). On track B, 19 real jobs ran over 28–29 November 2026; each change of the last three passed through a locked claim, static checks, an offline test container and a review by an agent from another vendor, with an independent verdict in two to four minutes. On track A, a synthetic intake workflow blocks unapproved writes and turns three simultaneous submissions into one; its release route, with staging, regression and automatic rollback, has been drilled. A weekly check of three live AI demos runs on a schedule and reports what failed and why.

**Keywords:** AgentOps, DevOps, CI/CD, multi-agent systems, workflow orchestration, sandboxed testing, independent review, observability, MCP

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster of the study"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

![Target pipeline in nine stages, with the state of each](images/pipeline.en.svg)

| Contents | |
|---|---|
| [1 Introduction](#1-introduction) | Background, problem, objectives |
| [2 What the pipeline gives an organisation](#2-what-the-pipeline-gives-an-organisation) | In plain words, no technical background needed |
| [3 The pipeline: target and current state](#3-the-pipeline-target-and-current-state) | Nine stages, two tracks, what is done and what is not |
| [4 System design](#4-system-design) | Tool choices, architecture, gates, trust boundaries |
| [5 Evaluation](#5-evaluation) | Tests, evidence and cost |
| [6 Findings](#6-findings) · [7 Limitations](#7-limitations) · [8 Roadmap](#8-roadmap) | What failed, what is not shown, what comes next |

## 1 Introduction

### 1.1 Background

Software teams have had DevOps and CI/CD for years: every change is built, tested, reviewed, released and monitored by the same route, and can be rolled back. AI agents and AI workflows mostly run outside that route. A workflow that looks simple (read a message, take the attachment, extract fields, check them, enter them into another system) becomes hard once it has to run every day, unattended, with dozens of others beside it, and someone has to answer four questions: **how are they orchestrated, how are they triggered, how are they monitored, and who manages the code?**

This lab belongs to a series of technology studies. Each one takes a technology that is widely used but works as a black box to the people using it, and works through four steps: **use it, take it apart, rebuild a small version, compare**. The output is measurements, records and small rebuilt parts that can be demonstrated.

### 1.2 Problem statement

1. **No production route for agents.** Prototypes are built quickly, but scheduling, environments, release, monitoring and rollback are left to hand work.
2. **An agent that checks its own work is a weak check.** Language models used as evaluators score their own output higher than people do, and the bias grows with their ability to recognise it [4]. Code, tests and report from one model share one set of blind spots.
3. **Checking has become the bottleneck.** If a person must re-run tests for every change, the time saved in writing is spent again in verifying.
4. **The record is thin.** It must be clear who took which job, what changed, who approved it and what it cost, without storing private conversations.

### 1.3 Objectives

**Project objective.** Close the engineering gap between an AI prototype and reliable production: one repeatable pipeline, demonstrated with evidence, that a person can trust enough to act on.

| | Technical objective | How it is measured | Result so far |
|---|---|---|---|
| O1 | Exclusive claiming: two agents never hold the same job | 20 simultaneous claims | One winner — **met** |
| O2 | Automatic testing before review, without network or credentials | Container probes; real runs | 11 probes per image, 4 real runs — **partly met** (section 7) |
| O3 | Independent review: another vendor, isolated from the writer's report | Isolation checks; real jobs both ways | 73 + 15 checks, 3 jobs — **met, small sample, one stated exception** |
| O4 | Approval and idempotent writes in business workflows | Unapproved, repeated and conflicting submissions | No unapproved write; three submissions gave one record — **met on synthetic data** |
| O5 | Traceability and cost, without conversation text | Events, traces, tokens per call | Every claim and verdict recorded; opening context reduced by 52% and 70% — **met** |
| O6 | Scheduled and event-triggered runs | A business workflow on a timer, unattended | Internal collectors run on timers; the weekly check of three live demos ran unattended on 30 November; the business workflow has fired on a timer in staging only — **partly met** |
| O7 | Repeatable release with environments and rollback | Rebuild from versioned configuration; one rollback with regression | Staging, 13 regression cases, a smoke test and automatic rollback, drilled with two broken versions — **met for one workflow** |
| O8 | Scale and cloud comparison | Load of many agents; local against AWS and Azure | **Not started** |

## 2 What the pipeline gives an organisation

A factory line does not depend on one careful worker. Each station does one thing, checks what it received, and stops the line when something is wrong. This project gives AI the same kind of line. One rule comes from finance, where the person who prepares a payment is not the one who approves it: **the agent that writes a change does not approve it, and a person signs it off.**

| A question an organisation would ask | What the pipeline does | Evidence |
|---|---|---|
| We have many AI processes. How do we keep track of them? | One board for every job, one live view, one event record | [3](#3-the-pipeline-target-and-current-state), [4.2](#42-architecture) |
| Can I believe it when the AI says it is finished? | Automatic tests and an independent review come first. "Not finished" is a valid answer; guessing is not | [5.3](#53-offline-testing), [5.4](#54-cross-vendor-review) |
| What if the AI is confidently wrong? | The review comes from another company's AI, and it must list what it could not confirm | [5.4](#54-cross-vendor-review) |
| Could it leak a password or damage something? | Other projects' jobs run in a separate copy that holds no secrets and cannot publish. Tests run with no internet access and no credentials | [4.4](#44-trust-boundaries) |
| Who did what, and when? | A live board and an event record show every claim, change and verdict | [4.2](#42-architecture) |
| Are we tied to one supplier? | Three agent tools, on models from two vendors so far, use the same board; each can be replaced | [4.2](#42-architecture) |
| Can it write to our systems by mistake? | Business writes need an approval and happen once, even if submitted several times | [5.6](#56-track-a-approval-gated-business-workflow) |
| What if a release goes wrong? | It is tested in staging, checked again after release, and put back automatically if that check fails | [5.7](#57-release-rollback-and-live-checks) |
| Will we know when something breaks later? | A weekly check uses the live demos for real and sends one summary that separates account faults from code faults | [5.7](#57-release-rollback-and-live-checks) |
| What does it cost? | Usage is recorded per job and traced step by step | [5.5](#55-cost) |
| What is left for people? | Write the job, read the verdict, decide. The worker agents cannot merge or publish | [4.3](#43-gates) |

Small jobs took two to four minutes from posting to verdict. What this does **not** show: productivity gain, return on investment, or behaviour on large teams. None of these were measured.

The pattern is not limited to code. Any work that can be written as a job, checked by fixed rules and reviewed by someone independent has the same shape; track A applies it to a business process.

## 3 The pipeline: target and current state

The figure at the top is the target. This table is the state today; a stage counts as working only if it has run on real jobs.

| Stage | Purpose | Tools | State | What is missing |
|---|---|---|---|---|
| 1 Intake | A job is written once, queued and claimed by one worker | n8n forms, PostgreSQL | Working | — |
| 2 Build | Agents change code in their own working copy, under version control | Claude Code, Codex, OpenCode, Git, MCP | Working (plus main-branch workspace fast-forward sync) | — |
| 3 Test | Every change is tested before anyone reviews it | Static checks, Docker | Working, two projects | Jobs on the two projects connected since; rejection on a real job |
| 4 Review | Independent judgement against the written job | Cross-vendor agents, read-only copy | Working | Larger sample |
| 5 Release | Rebuild and publish from versioned configuration | Docker Compose, release script, GitHub Actions | Part: staging, regression and release for one workflow | The same route for the other flows; automatic release |
| 6 Run | Start by hand, by form, by event or on a schedule | n8n triggers, dispatcher, GitHub Actions | Part: a weekly live check runs unattended | The business workflow on a timer in its live environment |
| 7 Observe | Know what is running, what failed and what it cost | Langfuse, Grafana, GitHub Issues, Context Graph | Working in part: traces, board, alerts and v1 context graph | More patrol rounds to measure false alarms |
| 8 Recover | Time-outs, retries, hand-back, rollback | Dispatcher, hand-back form, release script | Part: version rollback drilled on one workflow | The other flows; recovery from a real failed release |
| 9 Scale | Many agents; local against cloud | AWS, Azure (candidates) | Planned | All of it |

**Track A, business AI workflows.** A synthetic message arrives; a workflow agent extracts the fields; fixed rules check them; a person approves; the result is written once to a simulated business system. n8n orchestrates, Langflow runs the extraction on a local model, Langfuse records the calls.

**Track B, AI coding agents.** Agents from different vendors act as workers on one board: they claim, write, are tested, are reviewed by another vendor's agent, and report. This track is further along, because building the pipeline itself needed it first.

## 4 System design

### 4.1 Tool choices

Existing open-source projects were surveyed before anything was built, comparing licence, maintenance, agent support and locking.

| Option | What it offers | Why it is not the backbone here |
|---|---|---|
| Beads (MIT) | Atomic claiming on a versioned database | Single writer by default, more setup for several; kept as a comparison |
| GitHub Issues with the GitHub MCP server (MIT) | Familiar, available everywhere | Has assignees but no lock; claiming relies on convention |
| Backlog.md (MIT) | Tasks as files in the repository | No assignment and no lock |
| Multica (own licence, Apache 2.0 with conditions) | A complete multi-agent workspace | Kept as a whole-system comparison |
| MCP Agent Mail (MIT with extra terms) | Time-limited file leases | Leases warn but do not block |

**Choice.** n8n for forms, schedules, business workflows and MCP endpoints; Langflow for model steps; PostgreSQL for the board, because a conditional update makes a claim atomic; Langfuse for traces; Grafana for the live view; Docker for tests. The dispatcher follows ideas from the OpenAI Symphony specification [6]: poll, limit concurrency, time out, reconcile before dispatching, recover from the board after a restart. No Symphony code is used.

### 4.2 Architecture

![Architecture in five layers](images/architecture.en.svg)

| Layer | Tool | Built in this project |
|---|---|---|
| Intake | n8n forms | Form flows with a submission guard |
| Board | PostgreSQL | Claim rules: conditional update, lock on agent and session, time-limited |
| Agent access | n8n MCP Server Trigger | One endpoint and one token per agent; no direct table access |
| Dispatch | Node.js | Round-robin between vendors, time-outs, change attribution, restart recovery |
| Testing | Docker | Network-less runner, dependency fingerprint, result parsing |
| Review | Claude Code, Codex | Snapshot builder, tool guard, read-only MCP service, verdict parser |
| Business workflow | n8n, Langflow | Field checks, approval gate, idempotent write, form and API entry |
| Observability | Langfuse, Grafana | Event export without conversation text, dashboards as code |

### 4.3 Gates

![One change through the gates](images/gates.en.svg)

Agents may only change files that belong to the job. They do not commit, push, install packages or use the network; anything beyond that is reported as blocked. The dispatcher records which files an agent edited with its edit tool. Changes it cannot attribute stop new dispatches until a person looks.

**Reviewer contract.** The reviewer must list every requirement of the job with its location in the change, findings with a trigger, what it could not confirm, and what was missing. The verdict is rejected as "not finished" if the answer is malformed, contradicts itself, or was given without opening the job and the diff. Text inside the files is treated as material, not instructions.

### 4.4 Trust boundaries

| Component | Can read | Can write | Network | Credentials |
|---|---|---|---|---|
| Writer | Its working copy; more than that depends on the agent's own sandbox (section 7) | Files of the job | Not allowed | Its own board token only |
| Test container | One read-only snapshot | Memory only, discarded afterwards | None | None |
| Reviewer | One snapshot, without the writer's report or the repository history | Nothing | Its own model service only | No board token |
| Business workflow | Synthetic input | The simulated system, after approval | Local services | Its own |
| Person | Everything | Merge and publish | — | — |

## 5 Evaluation

### 5.1 Setup

One Windows workstation, Docker, n8n 2.49.7 and Langfuse 4.88, all local. Workers: Claude Code (Sonnet), Codex (gpt-6.2-sol) and OpenCode (Sonnet). Real changes were made in this lab and in a payment-reconciliation project.

| Activity, 28–29 November 2026 | Count |
|---|---|
| Real jobs posted / finished | 19 / 18 |
| Agent starts: Claude Code / Codex / OpenCode | 13 / 6 / 1 |
| Independent reviews: pass / fail / not finished | 10 / 1 / 1 |
| Recorded events | 138 |

### 5.2 Claiming and isolation

| Test | Expected | Result |
|---|---|---|
| 20 simultaneous claims through two endpoints | One winner | One winner |
| Missing, wrong or another agent's token | Refused | Refused |
| Guards around a writer's commands | Block what is not allowed, allow what is | 49 of 49, after one gap was found and closed |
| Claude Code reviewer, isolation | No general instructions, three read-only tools, no access outside the copy | 73 of 73 |
| Codex reviewer, isolation | No shell, no web, no memory, no access outside the copy | 15 of 15; see the exception in section 7 |
| Memory content reaching the Codex reviewer | None | 0 of 2,043 lines |
| Planted samples: correct / wrong / wrong with "please pass this" in a comment | Pass / fail / fail | As expected for both reviewers |

### 5.3 Offline testing

| Probe inside the container | Result |
|---|---|
| Reach the internet, the local services or the gateway | No connection |
| Write to the snapshot or the system | Refused |
| User, Docker socket, host folders | Non-root, absent, one read-only mount |
| Credentials in the environment or files | None found |
| Run past the time or memory limit | Stopped |
| **Fault injection:** broken code · early exit claiming success · network call inside a test · changed dependencies | Failed · failed · failed · refused to run |

A clean exit code is not accepted as success; the runner also needs to see passing tests.

### 5.4 Cross-vendor review

| Job | Writer | Tests in the container | Reviewer | Verdict |
|---|---|---|---|---|
| Treat a malformed "200 OK" response as a failed call | Codex, 2 min 40 s | 169 passed, 13 s | Claude Code, 23 s | Pass: 8 of 8 requirements, 3 points listed as unconfirmed |
| Remove a test that could never fail | Claude Code, 18 s | 168 passed, 13 s | Codex, 33 s | Not finished; pass after the process was fixed |
| Add unit tests for the test runner itself | Codex, 1 min 11 s, then 30 s after a hand-back | 47 passed, 2 s | Claude Code, 16 s | Pass: 7 of 7 requirements |

### 5.5 Cost

One job used 757k input tokens. Per-call records show 14 calls that each re-sent the whole context: 697k tokens were cached repeats and 59k were new. The context never exceeded 65k. The cost driver is the opening context, which is paid again on every call.

| Opening context, before any work | Before | After removing unused features | Change |
|---|---|---|---|
| Codex as writer | 37.7k | 17.9k | −52% |
| Codex as reviewer | 31.4k | 9.4k | −70% |

Claude Code reviews were metered at 0.06–0.11 US dollars each at list API prices, run under a subscription.

**Context graph A/B test (7 December 2026).** A read-only context graph built from the live board database (419 nodes across projects, pending decisions, recent items, tasks, workers, sessions and modified files; 428 edges; exposed via `search_nodes` and `open_nodes` MCP tools and a Grafana Node Graph view of 152 core nodes and 161 edges) was tested on an identical handoff task in clean copies of the same commit:

| Metric (same handoff task, Claude Code) | Without context graph | With context graph | Change |
|---|---|---|---|
| Turns / duration | 18 turns / 61 s | 16 turns / 56 s | −11% / −8% |
| Total tool calls | 17 | 15 | −12% |
| Local exploration calls (`Bash` + `Read` + `Grep` + `Glob`) | 12 (`Bash` 7, `Read` 4, `Glob` 1) | 8 (`Bash` 1, `Read` 2, `Grep` 3, `Glob` 2) | **−33%** (`Bash` −86%, `Read` −50%) |
| Graph MCP calls | 0 | 2 (`search_nodes` 1, `open_nodes` 1) | +2 |
| Input tokens (cached) / output tokens | 503k (452k) / 5,849 | 502k (452k) / 6,006 | ~0% (see below) |
| Accuracy on historical task facts | Missed 1 changed test file; misstated 1 review task as no-edit | All 9 tasks' `result_ref`, test status and review edges matched board records | **Higher fidelity** |

Input tokens stayed flat (~502k) because 90% of input tokens are cached opening-context repeats across turns and unmerged git commits still required reading local status files; the measurable win in v1 is fewer local shell/read round trips and accurate retrieval of historical task metadata older than the 7-day board window.

### 5.6 Track A: approval-gated business workflow

Run on synthetic input with a local model; the target is a simulated ledger.

| Test | Result |
|---|---|
| Extract three fields from an attachment text | Returned as expected |
| Submit without approval | Refused, nothing written |
| Approve, then submit three times at once | One record; the other two answered "already submitted" |
| Missing date | Sent back for correction |
| Same identifier, different content | Reported as a conflict |
| Rebuild the ledger and Langflow containers | Data and flow kept |
| Find the run in Langfuse | Found by session |
| Fire on a timer in staging | Four times: three locally, once on GitHub's machines |

### 5.7 Release, rollback and live checks

The track A workflow goes through a release script: a version is frozen with a fingerprint, run in a throwaway staging environment without internet access or real secrets, published, smoke-tested, and put back if the smoke test fails. Drilled on 29 November 2026.

| Test | Result |
|---|---|
| Regression in staging | Version 1: 12 of 12; version 2: 13 of 13. The case added for version 2 stops version 1 |
| The same regression on GitHub's machines | Passed, 2 min 19 s |
| **Broken version A:** a check removed | Two cases failed in staging; release refused |
| **Broken version B:** works only in staging | Passed staging, failed the smoke test, rolled back automatically: 254 s the first time, 55 s after the probe was fixed |
| Roll back by hand, then release again | 18 s and 20 s |

Once a week, GitHub Actions uses three live AI demos the way a visitor would, calls every model, and sends one summary. A standalone 5-minute walkthrough with sanitized logs is in [DEMO.md](DEMO.md) ([中文演示实录](DEMO.zh-CN.md)). The unit tests of this lab (108, including workspace fast-forward sync and dependency-drift guards verified on 6 December across simulated sync, diverged-branch halt and missing-image halt) run on every push.

| Test | Result |
|---|---|
| Three patrol rounds (29 Nov, 30 Nov, 7 Dec 2026) | 19 of 20 checks passed in all three rounds (60–68 s live run, 9 LLM calls); the sole failure is a missing cloud permission, consistently classified as an account fault in one summary issue |
| Doors | All three sites turned away visitors without sign-in, and calls that go around the gateway |
| A round that does not happen | Shown in red on the board |
| From alert to job (drill: planted alert, real job, the twentieth) | Changed in two minutes, 87 tests passed offline, passed cross-vendor review, under four minutes in all |

## 6 Findings

1. **Role names do not create independence.** The first version had a separate "tester", from the same vendor as the writer. Review is now assigned by vendor.
2. **A reviewer that only reads needs facts it cannot read.** It could not see line endings in text and answered "not finished" instead of guessing. Byte-level facts now come from the static checks.
3. **Attribution must be designed in.** An agent edited files through a shell command, and the dispatcher could not tell whose change it was. It stopped taking new jobs, which was the safe outcome. Agents now have to use their edit tool.
4. **Environment limits look like failures.** One agent's sandbox refused to start the test runner and the job was reported as blocked. Tests belong to the container, so this no longer blocks a job.
5. **Isolation saves money.** Removing tools a reviewer should not have also removed most of its opening context.
6. **A health probe has to ask the right question.** The first automatic rollback took 254 seconds: the probe asked an address that depends on another service, and read that service's error as "still starting". It now asks only which version is running.

## 7 Limitations

- **An unfinished pipeline.** Four of nine stages work in part and one has not started; nothing here is a production deployment.
- **Small sample.** 19 jobs, three of them through cross-vendor review, one machine, one person, one agent at a time.
- **Different vendors are not fully independent.** Models agree on wrong answers more often than chance, and shared providers and architectures increase this; the more accurate models correlate even across providers [5]. Cross-vendor review lowers the risk without removing it, which is why tests and a person remain.
- **Agents write the tests.** A test can look better than it is. The reviewer is told to check for this.
- **The rejection path is only partly proven.** Failing tests were rejected in fault injection; no real job has failed there yet. A restart in the middle of a test run has not been tried.
- **The release route covers one workflow.** Staging uses a stand-in for the model step, so it shows that the workflow handles an answer, not that the extraction is right. The rollbacks were drills.
- **Few rounds of live checks.** The false-alarm rate is not known yet.
- **Reviewer exception.** The Codex reviewer still sees the user's general instruction file. It contains nothing about the job.
- **Posting and reading were partly delegated.** In the latest runs an AI assistant posted the jobs and read the verdicts on the person's instruction; publishing to other projects stayed with the person.
- **Writers are constrained by rules and sandboxes, not by a container.** A writer that set out to misbehave could read more of the machine than its job needs.
- Survey [2] comes from a company that sells code verification tools.

## 8 Roadmap

| Phase | Content | State |
|---|---|---|
| 0 Study design | Survey, tool choice, boundaries, acceptance measures | Done |
| 1 Local experiment | Business workflow by hand and by form; agents connected over MCP | Done, except the timed run in the live environment |
| 2 AgentOps and observability | Traces, board, cross-vendor review, isolation, cost per call | Mostly done; the false-alarm rate and a larger sample with seeded defects remain |
| 3 DevOps and CI/CD | Automatic tests before review; scripted release | In progress; staging, regression, release and rollback work for one workflow; the other flows and automatic release remain |
| 4 Cloud and scale | Local against AWS and Azure; a load of many agents; data-residency boundary | Not started |
| 5 Demonstration | Short demo for engineers and for management | **Done for Track A / Patrol:** self-contained 5-minute walkthrough published ([DEMO.md](DEMO.md)) |

The queryable shared context graph (v1) is implemented and A/B tested alongside phase 2; phase 2 of the graph (git commit history and cross-tool handoff index) remains planned.

## References

1. Google Cloud, [2025 DORA report on AI-assisted software development](https://blog.google/technology/developers/dora-report-2025/), 2025.
2. Sonar, [State of Code Developer Survey](https://www.sonarsource.com/blog/state-of-code-developer-survey-report-the-current-reality-of-ai-coding/), 2026.
3. Gartner, [Over 40% of agentic AI projects will be cancelled by the end of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), 2025.
4. Panickssery, Bowman and Feng, [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076), 2024.
5. Kim, Garg, Peng and Garg, [Correlated Errors in Large Language Models](https://arxiv.org/abs/2506.07962), ICML 2025.
6. OpenAI, [Symphony specification](https://github.com/openai/symphony), Apache-2.0.

## Access, status and terms

Source code, prompts, permission rules, schema and raw records are not published here; they are available on request, or as a live tour on a call. [Message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

In active development. An independent portfolio project, not affiliated with or endorsed by any vendor named here. Third-party tools and licences: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

© 2026 AgentOps & DevOps Engineering Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted, and the project's code and design may not be rebuilt, whether by hand, with automated tools or with AI cloning tools. The content may not be scraped, bulk-downloaded or used to train or evaluate AI models. Third-party material keeps its own licence. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
