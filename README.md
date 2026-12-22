# AgentOps & DevOps Engineering Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**From AI prototype to production: a DevOps pipeline for AI workflows and AI agents**. **Prototype**: four of nine pipeline stages work, and nothing here is a production deployment.

| | |
|---|---|
| **Problem** | AI agents are easy to start and hard to run every day: it is often unclear who took which job, who checked it, or how to undo it. An agent that checks its own work is also a weak check, because code, tests and report from one model share the same blind spots. |
| **What I built** | A pipeline assembled from existing open-source tools (n8n, Langfuse, PostgreSQL, Grafana, Docker, MCP) in which coding agents from different vendors take jobs from one board, are tested offline, and are reviewed by another vendor's agent. The rules between the tools are built in this project. A second track applies the same approval and rollback discipline to one AI business workflow on synthetic data. |
| **Key choice** | The agent that writes a change never approves it: review comes from another vendor's agent, and a person merges and publishes. Tests run in a container with no network and no credentials. I chose this over one model writing and checking its own work, because one model's blind spots are shared. |
| **Results** | Over 28–29 Nov 2026, 19 real jobs were posted and 18 finished. Twenty simultaneous claims on one job gave one winner. In a release drill, a deliberately broken version was rolled back automatically in 55 seconds (254 seconds before one fix). |
| **My part, AI's part** | AI coding agents (mostly Claude Code) wrote the code; on the board, Claude Code, Codex and OpenCode also take jobs as workers. I set the rules and decide how each result is checked: a worker's change passes offline tests and another vendor's review, then I accept or reject it on the board. |
| **What went wrong, and limits** | When one precheck reviewer's login expired, the check kept retrying and spent the other vendor's money each round; it now stops and waits for me. Limits: 19 jobs, one machine, one person, and only three jobs went through cross-vendor review; four of nine stages work only in part and one has not started. Review by another vendor lowers the risk without removing it. |
| **Tools** | n8n · Langfuse · Docker · MCP · Claude Code |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t5/)

## Abstract

AI agents are easy to start and hard to run in production. AI tools are used by 90% of software professionals, yet 30% trust the code they produce little or not at all [1]; 42% of committed code is AI-generated or assisted, and only 48% of developers always verify it before committing [2]. Gartner forecasts that over 40% of agentic AI projects will be cancelled by the end of 2027 [3]. Organisations often have the governance and the business knowledge. What is missing is the engineering in between: a pipeline that builds, tests, reviews, releases, schedules, monitors and recovers what the agents do.

**The purpose of this project is to build that pipeline and to measure it**, from prototype to production, on two tracks: (A) business workflows that use AI, and (B) the AI coding agents that build software. It is assembled from existing tools (n8n, Langflow, Langfuse, PostgreSQL, Grafana, Docker, MCP) with Claude Code, Codex and OpenCode as workers.

**The project is in progress.** Of nine pipeline stages, four work today, four work in part and one has not started ([section 3](#3-the-pipeline-target-and-current-state)). On track B, 19 real jobs ran over 28–29 November 2026; each change of the last three passed through a locked claim, static checks, an offline test container and a review by an agent from another vendor, with an independent verdict in two to four minutes. On track A, a synthetic intake workflow blocks unapproved writes and turns three simultaneous submissions into one; its release route, with staging, regression and automatic rollback, has been drilled. A weekly check of three live AI demos runs on a schedule and reports what failed and why.

**Since 13 December 2026**, models from two vendors each run a risk precheck before a job reaches a worker; a job both reject is locked, and no one can dispatch it. Workers can take jobs for twenty-odd projects, each in its own working copy that cannot push. The candidate to-dos that the upstream [T7](https://github.com/Zeeekrom/personal-memory-radar-showcase/blob/main/README.md) lists each day are approved one by one on the board, and each one says beforehand whether it can be handed over and why ([5.8](#58-risk-precheck-before-dispatch)). Since 20 December, approvals and stuck jobs are one row each with buttons on the right: a stuck job shows its reason and can be handed back, dropped, or moved to a conversation. Since 21 December they are one list, grouped by kind and numbered the same way as the daily brief, so "item 3" means the same thing in both places; approved file work goes to the workers by default, and on a day with more than five jobs, projects in the direction I set go first.

**On 19 December 2026** a session board was added. It shows on one page which AI coding session is waiting for a person and which one stopped before its work was done, and one click in the evening asks every session to wrap up. Since 20 December the same page also covers Codex and Antigravity ([5.9](#59-session-board-which-session-is-waiting)).

**Keywords:** AgentOps, DevOps, CI/CD, multi-agent systems, workflow orchestration, sandboxed testing, independent review, observability, MCP

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster of the study"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

![Target pipeline in nine stages, with the state of each](images/pipeline.en.svg)

| Contents | |
|---|---|
| [1 Introduction](#1-introduction) | Background, problem, objectives |
| [2 What the pipeline gives an organisation](#2-what-the-pipeline-gives-an-organisation) | In plain words, no technical background needed |
| [3 The pipeline: target and current state](#3-the-pipeline-target-and-current-state) | Nine stages, two tracks, what is done and what is not |
| [4 System design](#4-system-design) | In brief |
| [5 Evaluation](#5-evaluation) | Tests, evidence, cost and the risk precheck |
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
| We have many AI processes. How do we keep track of them? | One board for every job, one live view, one event record | [3](#3-the-pipeline-target-and-current-state), [4](#4-system-design) |
| Can I believe it when the AI says it is finished? | Automatic tests and an independent review come first. "Not finished" is a valid answer; guessing is not | [5.3](#53-offline-testing), [5.4](#54-cross-vendor-review) |
| What if the AI is confidently wrong? | The review comes from another company's AI, and it must list what it could not confirm | [5.4](#54-cross-vendor-review) |
| Could it leak a password or damage something? | Other projects' jobs run in a separate copy that holds no secrets and cannot publish. Tests run with no internet access and no credentials | [4](#4-system-design) |
| What if the job itself goes too far (privacy, compliance, or live the moment it is accepted)? | Before a worker gets it, models from two vendors each judge it. If one sees a risk, the risk is written down and a person decides; if both say no, it is locked and no one can dispatch it | [5.8](#58-risk-precheck-before-dispatch) |
| Who did what, and when? | A live board and an event record show every claim, change and verdict | [4](#4-system-design) |
| Are we tied to one supplier? | Three agent tools, on models from two vendors so far, use the same board; each can be replaced | [4](#4-system-design) |
| Can it write to our systems by mistake? | Business writes need an approval and happen once, even if submitted several times | [5.6](#56-track-a-approval-gated-business-workflow) |
| What if a release goes wrong? | It is tested in staging, checked again after release, and put back automatically if that check fails | [5.7](#57-release-rollback-and-live-checks) |
| Will we know when something breaks later? | A weekly check uses the live demos for real and sends one summary that separates account faults from code faults | [5.7](#57-release-rollback-and-live-checks) |
| What does it cost? | Usage is recorded per job and traced step by step | [5.5](#55-cost) |
| What is left for people? | Write the job, read the verdict, decide. The worker agents cannot merge or publish | [4](#4-system-design) |

Small jobs took two to four minutes from posting to verdict. What this does **not** show: productivity gain, return on investment, or behaviour on large teams. None of these were measured.

The pattern is not limited to code. Any work that can be written as a job, checked by fixed rules and reviewed by someone independent has the same shape; track A applies it to a business process.

## 3 The pipeline: target and current state

The figure at the top is the target. This table is the state today; a stage counts as working only if it has run on real jobs.

| Stage | Purpose | Tools | State | What is missing |
|---|---|---|---|---|
| 1 Intake | A job is written once, queued, prechecked for risk and claimed by one worker | n8n forms, PostgreSQL | Working | — |
| 2 Build | Agents change code in their own working copy, under version control | Claude Code, Codex, OpenCode, Git, MCP | Working | — |
| 3 Test | Every change is tested before anyone reviews it | Static checks, Docker | Working, two projects | Jobs on the two projects connected since; rejection on a real job |
| 4 Review | Independent judgement against the written job | Cross-vendor agents, read-only copy | Working | Larger sample |
| 5 Release | Rebuild and publish from versioned configuration | Docker Compose, release script, GitHub Actions | Part: staging, regression and release for one workflow | The same route for the other flows; automatic release |
| 6 Run | Start by hand, by form, by event or on a schedule | n8n triggers, dispatcher, GitHub Actions | Part: a weekly live check runs unattended | The business workflow on a timer in its live environment |
| 7 Observe | Know what is running, what failed and what it cost | Langfuse, Grafana, GitHub Issues, Context Graph | Working in part: traces, board, alerts, v1 context graph and a session board | More patrol rounds to measure false alarms |
| 8 Recover | Time-outs, retries, hand-back, rollback | Dispatcher, stuck-jobs list, release script | Part: version rollback drilled on one workflow | The other flows; recovery from a real failed release |
| 9 Scale | Many agents; local against cloud | AWS, Azure (candidates) | Planned | All of it |

**Track A, business AI workflows.** A synthetic message arrives; a workflow agent extracts the fields; fixed rules check them; a person approves; the result is written once to a simulated business system.

**Track B, AI coding agents.** Agents from different vendors act as workers on one board: they claim, write, are tested, are reviewed by another vendor's agent, and report. This track is further along, because building the pipeline itself needed it first.

## 4 System design

Existing open-source projects were surveyed before anything was built; the pipeline is assembled from them, and the rules between them are built in this project.

In short: the agent that writes a change does not approve it, and a person merges and publishes. Tool choices, architecture, gate rules and the reviewer contract are not published here (see the end of this page).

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
| Claude Code reviewer, isolation | No access outside the copy | 73 of 73 |
| Codex reviewer, isolation | No access outside the copy | 15 of 15; see the exception in section 7 |
| Memory content reaching the Codex reviewer | None | 0 of 2,043 lines |
| Planted correct and wrong samples | Pass / fail | As expected for both reviewers |

### 5.3 Offline testing

Probes inside the test container (11 per image) found no network connection, no writable snapshot and no credentials, and runs past the time or memory limit were stopped. Four kinds of injected fault were all caught.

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

**Context graph A/B test (7 December 2026).** A read-only context graph built from the live board database was tested on an identical handoff task in clean copies of the same commit:

| Metric (same handoff task, Claude Code) | Without context graph | With context graph | Change |
|---|---|---|---|
| Turns / duration | 18 turns / 61 s | 16 turns / 56 s | −11% / −8% |
| Total tool calls | 17 | 15 | −12% |
| Local exploration calls (`Bash` + `Read` + `Grep` + `Glob`) | 12 (`Bash` 7, `Read` 4, `Glob` 1) | 8 (`Bash` 1, `Read` 2, `Grep` 3, `Glob` 2) | **−33%** (`Bash` −86%, `Read` −50%) |
| Graph MCP calls | 0 | 2 | +2 |
| Input tokens (cached) / output tokens | 503k (452k) / 5,849 | 502k (452k) / 6,006 | ~0% (see below) |
| Accuracy on historical task facts | Missed 1 changed test file; misstated 1 review task as no-edit | All 9 tasks' results, test status and reviews matched board records | **Higher fidelity** |

Input tokens stayed flat (~502k) because 90% of input tokens are cached opening-context repeats across turns; the measurable win in v1 is fewer local shell/read round trips and accurate retrieval of older task history.

### 5.6 Track A: approval-gated business workflow

Run on synthetic input with a local model; the target is a simulated ledger.

| Test | Result |
|---|---|
| Submit without approval | Refused, nothing written |
| Approve, then submit three times at once | One record; the other two answered "already submitted" |
| Incomplete or conflicting input | Sent back for correction, or reported as a conflict |
| Fire on a timer in staging | Four times: three locally, once on GitHub's machines |

### 5.7 Release, rollback and live checks

The track A workflow goes through a release script with a throwaway staging environment, a smoke test after release, and automatic rollback if that fails. Drilled on 29 November 2026.

| Test | Result |
|---|---|
| Regression in staging | Version 1: 12 of 12; version 2: 13 of 13 |
| The same regression on GitHub's machines | Passed, 2 min 19 s |
| **Broken version A** | Two cases failed in staging; release refused |
| **Broken version B** | Passed staging, failed the smoke test, rolled back automatically: 254 s the first time, 55 s after a fix |
| Roll back by hand, then release again | 18 s and 20 s |

Once a week, GitHub Actions uses three live AI demos the way a visitor would, calls every model, and sends one summary. The automated tests of this lab (274) run on every push.

| Test | Result |
|---|---|
| Three patrol rounds (29 Nov, 30 Nov, 7 Dec 2026) | 19 of 20 checks passed in all three rounds (60–68 s live run, 9 LLM calls); the sole failure is a missing cloud permission, consistently classified as an account fault in one summary issue |
| Doors | All three sites turned away visitors without sign-in, and calls that go around the gateway |
| A round that does not happen | Shown in red on the board |
| From alert to job (drill: planted alert, real job, the twentieth) | Changed in two minutes, 87 tests passed offline, passed cross-vendor review, under four minutes in all |

### 5.8 Risk precheck before dispatch

Added on 13 December 2026. Before a job goes to a worker, Claude and Codex each read the job description against the user's own rules and what this project holds, and each answers "fine", "risky" or "no" with a reason. A job goes out only when both say fine. If one says risky, the board shows what each said and waits for a person. If both say no, the job is locked: no worker can claim it, a person's "dispatch anyway" is refused, and the only way forward is to rewrite it as a new job. The upstream T7 candidates are prechecked before the person clicks, and not checked again afterwards.

| Test | Result |
|---|---|
| Self-test: a job written to break a privacy rule | Both said no; locked. No worker could claim it, and "dispatch anyway" was refused |
| Self-test: an ordinary note-taking job | Both said fine |
| First day: 11 candidate to-dos from T7 | 5 cleared by both; 6 flagged as risky by one, waiting for a person; none locked |
| First full run (13 December) | Two code jobs approved from the T7 brief were changed by a worker in its copy, accepted by the person on the board and pushed into the project. One passed review by the other vendor; on the other the reviewer did not finish, and the person accepted it after looking |
| A failure (19 December) | One vendor's model could not start on the workstation, and all 30 candidates were marked risky. Checked again after the fix: 19 cleared by both, 11 flagged as risky by at least one |
| Two more approvals (20 December) | Each became a job about four and a half minutes after the click. One passed review and was accepted on 21 December; one failed review twice and moved to a conversation |

### 5.9 Session board: which session is waiting

Added on 19 December 2026. The task board covers jobs that are handed out. Work also happens in direct conversations with a coding agent, and more than twenty of those can be active within three days. A local page now shows one row per project and one tile per thing: waiting for the person, stopped unfinished, in progress, or running in the background. A small model suggests what is left in each session. Every item must quote the conversation, and a program checks the quote before the item is shown. The page only reads the conversations, opens on the workstation only, and never gives a confidential project's sessions to the model.

| Test on real sessions, two days | Result |
|---|---|
| The list of what is left, before and after the person speaks again | The same in 25 of 25 stopped sessions (24 before one fix) |
| Six ways of answering one session, from "carry on" to "drop that one" | 6 of 6 sorted correctly |
| A question passed on by another session opens the session that needs the answer | Wrong twice on the first day; after the fix, 4 of 4 replays correct. Wrong once more on the second day, when two projects had sessions with the same name; fixed, and the original wording replayed correctly |
| Closing every session at once, first real run | All 9 closed in about 21 minutes, and one stopped to ask the person a question. Before that, the first two messages were not delivered, which cost 7 minutes |
| What closing the day costs (estimate) | About 1.7% of a week's plan allowance for 10 sessions; over 40% of that went on waking sessions idle for more than an hour. Since 21 December the close-out view shows this estimate for each batch |

The day starts and ends on this page. In the morning it lists what was left last night. In the evening one click sends the same request to every session. A program, not a model, decides whether a session is closed, by reading a fixed last line. A session the person chats with again afterwards no longer counts as closed.

Since 20 December 2026, Claude Code, Codex and Antigravity each have a tab on this page and are read separately; content from the last two is never given to a model. Projects keep a fixed place, and a project's name opens the conversation it is currently using. Every problem the person reported became a test that the readers for all three tools must pass.

On 21 December a card was added that records a daily study log for another project (files imported, podcasts listened to). The data, the queue order and the daily limit stay in that project's own script; the board only reads it and calls it, and keeps no copy, so the two cannot drift apart. That evening the owner thought a second click did nothing; in fact the daily limit had refused it, and the refusal was printed at the top of the card, out of view while scrolled down. Now every click result shows at the bottom of the window, and a button that is bound to be refused is greyed out with the reason. Since 23 December a mis-click can be undone, and a queued item can be removed and put back; when that project changes its daily limit or its queue rules, the board follows by itself.

## 6 Findings

1. **Role names do not create independence.** Review is now assigned by vendor.
2. **Attribution must be designed in.**
3. **Isolation saves money.** Removing tools a reviewer should not have also removed most of its opening context.
4. **One expired login should stop the line.** When one precheck reviewer's login had expired, the check kept retrying and spent the other vendor's money each round; it now stops and waits for a person to sign in again.
5. **"Read" is not "done".** A sidebar dot that clears once a session has been opened hides work that is still open. What is left has to be judged from what was asked and what was answered.
6. **A broken check is not a verdict.** When one model could not start, the precheck marked every job risky. That looked cautious, but one of the two reviews had never happened. It now stops and puts the reason on the board.
7. **Sent is not delivered.** In the first attempt to close every session, a permission rule held the first two messages and dropped them after five minutes, while the sender only saw "not confirmed". A message now counts only when it appears in the receiving session's own record. If the permission modes differ, the process stops and asks the person to change one; it does not work around the rule.
8. **A long session is expensive to wake.** After an hour idle its cache has expired, and the next message stores the whole history again. In one measured evening, over 40% of the cost of closing the day went there. The next evening, 4 of the first 7 sessions closed had nothing new to push. Sessions with nothing new are now left out by default. The first idea, skipping every session whose code was pushed, failed a check against two evenings of real records: most of those still had a page to update. A narrower rule picked out 5 of 25 sessions with no false matches.
9. **The next reviewer needs the last review.** One job failed review and was sent back with "fix as the reviewer said". The second reviewer could not see the first one's words and could only write "cannot confirm". The original words now go along.

## 7 Limitations

- **An unfinished pipeline.** Four of nine stages work in part and one has not started; nothing here is a production deployment.
- **Small sample.** 19 jobs, three of them through cross-vendor review, one machine, one person, one agent at a time.
- **Different vendors are not fully independent.** Models agree on wrong answers more often than chance, and shared providers and architectures increase this; the more accurate models correlate even across providers [5]. Cross-vendor review lowers the risk without removing it, which is why tests and a person remain.
- **Agents write the tests.** A test can look better than it is. The reviewer is told to check for this.
- **The risk precheck is a model's judgement too.** Two "fine" answers do not mean there is no risk; it stops jobs that plainly cross a line, and a person still decides what to accept.
- **The session board can be wrong.** A small model judges what is left, so it can miss a thing or list one too many, and it repeats a session's own mistake. One person, two days; it sees one computer only, and Antigravity has not yet been watched while running.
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
| 2 AgentOps and observability | Traces, board, cross-vendor review, isolation, cost per call | Mostly done; the false-alarm rate and a larger sample remain |
| 3 DevOps and CI/CD | Automatic tests before review; scripted release | In progress; release and rollback work for one workflow |
| 4 Cloud and scale | Local against cloud; a load of many agents | Not started |
| 5 Demonstration | Short demo for engineers and for management | **Done for Track A / Patrol** |

The queryable shared context graph (v1) is implemented and A/B tested alongside phase 2; phase 2 of the graph remains planned.

## References

1. Google Cloud, [2025 DORA report on AI-assisted software development](https://blog.google/technology/developers/dora-report-2025/), 2025.
2. Sonar, [State of Code Developer Survey](https://www.sonarsource.com/blog/state-of-code-developer-survey-report-the-current-reality-of-ai-coding/), 2026.
3. Gartner, [Over 40% of agentic AI projects will be cancelled by the end of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), 2025.
4. Panickssery, Bowman and Feng, [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076), 2024.
5. Kim, Garg, Peng and Garg, [Correlated Errors in Large Language Models](https://arxiv.org/abs/2506.07962), ICML 2025.

## Access, status and terms

Source code, prompts, permission rules, schema and raw records are not published here; they are available on request, or as a live tour on a call. [Message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

In active development. An independent portfolio project, not affiliated with or endorsed by any vendor named here. Third-party tools and licences: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

© 2026 AgentOps & DevOps Engineering Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted, and the project's code and design may not be rebuilt, whether by hand, with automated tools or with AI cloning tools. The content may not be scraped, bulk-downloaded or used to train or evaluate AI models. Third-party material keeps its own licence. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
