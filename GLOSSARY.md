# Skills

Agent skills that let the agent or a subagent make a user's design decisions and hand back only the few that need the user. The grilling terms (design tree, round, frontier) are as `grilling` defines them.

## Skills

**Core skill**:
A skill holding one behaviour, which agents and other skills can start by name.
_Avoid_: base skill

**Wrapper**:
A skill only the user can start, which just runs one or more core skills under a short command.
_Avoid_: alias, shortcut, command

**Setup skill**:
A skill only the user can start, which writes a repo's configuration for the other skills.
_Avoid_: init, bootstrap, installer

**Prerequisite**:
A skill from another repo that this repo's skills run by name without bundling it.
_Avoid_: vendored skill, dependency

## Escalation

**Escalation**:
A decision handed to the user because it passes both escalation tests, or in a split grilling because it is architecture that turned up after the user's rounds.
_Avoid_: question, ask

**Escalation tests**:
The two tests a decision must pass to be escalated: user-held or split, and load-bearing.

**Decision**:
A call the agent makes itself, recorded with its rationale and the strongest alternative it rejected.
_Avoid_: assumption

**Provisional answer**:
The recommended answer to an escalation, assumed until the user replies.
_Avoid_: default, placeholder

**Durable work**:
Work that outlives the session (docs, commits, published changes), held while it rests on a provisional answer.

**Ledger**:
The single report a user reviews in place of answering every question: escalations, the calls worth a glance, and every decision, plus in a split grilling the user's own answers.
_Avoid_: summary, report

## Split grilling

**Architecture**:
The part of a design tree that reaches past one module's implementation, which the user owns in a split grilling.
_Avoid_: high level, big picture

**Detail**:
The part of a design tree inside one module's implementation, which the agent or an interviewee owns in a split grilling.
_Avoid_: weeds, low level

## Subagent grilling

**Interviewee**:
The subagent that answers a grilling in the user's place.
_Avoid_: agent, grillee, answerer

## Landing

**Change**:
The work one PR lands: a ticket, or a plan settled in the conversation.
_Avoid_: task, feature, work item, slice, patch

**Ticket**:
A unit of work tracked on the repo's issue tracker.
_Avoid_: issue (except for the tracker's own object), task

**Land**:
Take an approved change through building, review, a PR, and checks onto the default branch.
_Avoid_: ship, release, deliver

**Landed**:
A change whose PR is merged into the default branch and whose tickets are closed.
_Avoid_: merged, shipped, done

**Fast land**:
Land a small, low-risk change through targeted checks, an in-thread self-check, a PR, and checks, skipping dual-axis `code-review`.
_Avoid_: quick merge, yolo merge, fast ship

**Approach**:
Take an approved change through building, review, a PR, and checks, stopping short of the merge for a person's sign-off.
_Avoid_: ready, stage, propose

**On approach**:
A change whose PR's current diff has passed review and whose current head has passed its checks, waiting only on sign-off to merge.
_Avoid_: ready, pending merge, staged

**Sign-off**:
A person's approval that clears a change on approach to land, given on the PR or by landing it themselves.
_Avoid_: approval (except the host's own), go-ahead

**Lane**:
An ordered chain of tickets, linked by blocked-by edges, that land one after another; lanes land in parallel.
_Avoid_: track, stream, workstream, queue, stack

**Implementer**:
The subagent that builds one ticket, opens its PR, and fixes its findings, but never merges.
_Avoid_: worker, agent, builder, coder

**Orchestrator**:
The agent that plans the lanes, dispatches implementers, reviews every ticket's branch, and restacks and merges every PR.
_Avoid_: coordinator, manager, lead

**Friction log**:
The record a run keeps of each moment it fought its environment rather than the work, which `closing-the-loop` turns into fixes, tickets, and issues.
_Avoid_: retro notes, struggle log, incident log

**Current scope**:
The open work that the skill running `closing-the-loop` can still take fixes into, or none; `landing` passes none.
_Avoid_: current work, in-scope work

## UI validation

**Surface**:
One place a user sees, such as a page, screen, window, terminal view, or component, in the state that shows it.
_Avoid_: view, screen (for the general term), page

**Evidence**:
The screenshots and demos `validating-ui` captures of each surface at the base and the head, kept out of the change's commits and posted to its PR.
_Avoid_: artifacts, proof, captures

**Demo**:
A short video `validating-ui` records of the change's main flow working at the head, posted to the PR as video or a GIF.
_Avoid_: recording, walkthrough, screencast

**UI finding**:
A problem `validating-ui` finds on a surface, from impeccable's audit or critique, interactive checks, or visual inspection of rendered screenshots; blocking or advisory.
_Avoid_: design issue, visual bug

**UI report**:
The `## UI` section `validating-ui` hands back for the PR: its findings, scores, and each surface's screenshots and demos.
_Avoid_: UI summary, visual report

**Introduced finding**:
A UI finding present at the head and absent at the base, so the change caused it; only these, and failed acceptance criteria, can block.
_Avoid_: regression, new issue

**Baseline finding**:
A UI finding present at the base too, which stays advisory.
_Avoid_: existing issue, legacy issue

## Code hosts

**Code host**:
The service holding the repo's remote, its PRs, its checks, and the rules that gate a merge.
_Avoid_: forge, git host, provider, platform

**Code host reference**:
One code host's commands, in `code-host`'s `references/`, under the same headings as every other host's.
_Avoid_: host doc, adapter

**Code host config**:
A repo's record of its code host, code host reference, push remote, and merge method, written by the setup skill.
_Avoid_: code host doc, host doc

**PR**:
A code host's request to merge one branch into another, whatever the host calls it.
_Avoid_: merge request, MR (except in a host's own commands)

**Checks**:
The results a code host reports on a PR's head commit, from CI or any other status, that its merge rules can require.
_Avoid_: CI, pipeline, build, status

**Merge rules**:
The code host's conditions that must hold before a PR can merge, such as required checks, approvals, and resolved threads.
_Avoid_: branch protection, policies, rulesets

**Merge queue**:
A code host's line of PRs, required by its merge rules, that re-checks each PR against the latest target before merging it.
_Avoid_: merge train

**Review thread**:
A discussion on a PR that the code host can mark resolved, or that its merge rules can count against a merge.
_Avoid_: comment, conversation, discussion, task

**Finding**:
Something a review asks to change: a blocker from `code-review`, an unresolved review thread, or a change a reviewer asked for outside any thread, such as in a blocking verdict.
_Avoid_: issue, comment, feedback item

**Review report**:
The passing code-review result posted on a PR, naming the head commit it reviewed.
_Avoid_: review comment, review summary

## Swarming

**Swarm**:
A gated map-reduce pass where flat parallel workers (read-only on shared targets, or isolated per candidate in experiment sweeps) process non-overlapping shards, write structured outputs to disk, and blind frontier synthesizers verify and merge them into one report.
_Avoid_: fan-out, batch run

**Shard**:
One non-overlapping reporting slice of a swarm's target (or an isolated experiment variant/slice), sized with headroom for one worker pass with its own disk output file.
_Avoid_: chunk, partition, bucket

**Synthesizer**:
A blind frontier pass in a clean context that reads shard outputs on disk, verifies cited claims against primary sources (and diffs/logs in experiment sweeps), separates verified, rejected, and unverified items, and consolidates findings.
_Avoid_: reducer, aggregator, summarizer

**Fixed-point loop**:
In a bug-hunt fixing in place, a bounded loop (default `max_passes = 3`) that checkpoints the commit SHA, lands operator-aligned verified fixes, runs grounded checks, and re-swarms changed and adjacent surfaces in fresh verify-first contexts until halting on zero grounded P0/P1 findings, `max_passes`, oscillation, or stagnation/regression.
_Avoid_: convergence loop, rerun loop

## Tiered testing

**Verify bucket**:
A repo's disposable verification directory (default `verify/`) where agents write and run dated implementation proofs (`YYYY-MM-DD-<slug>.<ext>`), excluded from CI, releases, typechecks, and linters and pruned by TTL (or gitignored when `TTL: 0`).
_Avoid_: scratch tests, temp tests, throwaway suite

**Production suite**:
The repo's existing permanent test paths run on CI and releases, treated as hands-off while iterating except for promoted contracts, security/isolation boundaries, invariants, or real bug regressions.
_Avoid_: real tests, main suite

**Promotion**:
Moving 1–3 high-signal black-box contract, security/isolation boundary, invariant, or bug-regression tests from implementation into the production suite with a 1-line rationale comment and a `### Production Suite` PR body bullet.
_Avoid_: graduation, uplift
