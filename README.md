# skills

Agent skills by Ian Pascoe.

## Install

```bash
npx skills@latest add ian-pascoe/skills
```

Skills here may depend on each other; when installing single skills with `--skill`, include what they require.

## Skills

| Skill                                                                  | Invoked by    | What it does                                                                                                                                                                                                                                                            | Requires                                                                                                                                                                           |
| ---------------------------------------------------------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`escalating-to-user`](skills/escalating-to-user/SKILL.md)             | agent or user | Decides on your behalf, escalating only what needs you and reporting the rest in a ledger.                                                                                                                                                                              | —                                                                                                                                                                                  |
| [`internal-grilling`](skills/internal-grilling/SKILL.md)               | agent or user | Grills a plan internally, answering its own questions down the whole design tree.                                                                                                                                                                                       | [`grilling`](#grilling), [`research`](#research), `escalating-to-user`                                                                                                             |
| [`grill-yourself`](skills/grill-yourself/SKILL.md)                     | user          | Runs `internal-grilling`.                                                                                                                                                                                                                                               | `internal-grilling`                                                                                                                                                                |
| [`grill-yourself-with-docs`](skills/grill-yourself-with-docs/SKILL.md) | user          | `internal-grilling`, writing the glossary and ADRs as decisions settle.                                                                                                                                                                                                 | `internal-grilling`, [`domain-modeling`](#domain-modeling)                                                                                                                         |
| [`subagent-grilling`](skills/subagent-grilling/SKILL.md)               | agent or user | Grills a strong-model subagent down the whole design tree in your place, after confirming its model with you.                                                                                                                                                           | [`grilling`](#grilling), [`research`](#research), `escalating-to-user`, [persistent subagents](#persistent-subagents)                                                              |
| [`grill-subagent`](skills/grill-subagent/SKILL.md)                     | user          | Runs `subagent-grilling`.                                                                                                                                                                                                                                               | `subagent-grilling`                                                                                                                                                                |
| [`grill-subagent-with-docs`](skills/grill-subagent-with-docs/SKILL.md) | user          | `subagent-grilling`, writing the glossary and ADRs as decisions settle.                                                                                                                                                                                                 | `subagent-grilling`, [`domain-modeling`](#domain-modeling)                                                                                                                         |
| [`split-grilling`](skills/split-grilling/SKILL.md)                     | agent or user | Grills you on a plan's architecture and itself or a subagent on the implementation detail, escalating only what needs you.                                                                                                                                              | [`grilling`](#grilling), [`codebase-design`](#codebase-design), `internal-grilling`, `subagent-grilling` for the subagent option, `escalating-to-user`                             |
| [`grill-us`](skills/grill-us/SKILL.md)                                 | user          | Runs `split-grilling`.                                                                                                                                                                                                                                                  | `split-grilling`                                                                                                                                                                   |
| [`grill-us-with-docs`](skills/grill-us-with-docs/SKILL.md)             | user          | `split-grilling`, writing the glossary and ADRs as decisions settle.                                                                                                                                                                                                    | `split-grilling`, [`domain-modeling`](#domain-modeling)                                                                                                                            |
| [`code-host`](skills/code-host/SKILL.md)                               | agent or user | Finds the repo's code host and holds its commands for PRs, reviews, checks, and merges.                                                                                                                                                                                 | [a code host](#code-host)                                                                                                                                                          |
| [`closing-the-loop`](skills/closing-the-loop/SKILL.md)                 | agent or user | Closes the loop on a run: looks back at its friction, decides which environment fixes are worth making, and makes or files them. Forked from `retro` so other skills can run it.                                                                                        | [`writing-for-agents`](#writing-for-agents), `escalating-to-user`, [the tracker config](#setup)                                                                                    |
| [`validating-ui`](skills/validating-ui/SKILL.md)                       | agent or user | Visually validates the web, desktop, or terminal UI a change touches using whichever browser, desktop, or terminal driver is available (plus `impeccable` where it applies), fixes what the change broke, then posts before-and-after screenshots and a demo to the PR. | [`impeccable` and UI drivers](#ui-validation), `escalating-to-user`, `code-host`                                                                                                   |
| [`landing`](skills/landing/SKILL.md)                                   | agent or user | Builds a change, reviews it, opens its PR, and merges it once its checks pass; supports fast mode for small, low-risk changes.                                                                                                                                          | [`tdd`](#tdd), [`code-review`](#code-review), [`pr`](#pr), `tiered-testing` when configured, `escalating-to-user`, `code-host`, `closing-the-loop`, `validating-ui` for UI changes |
| [`land`](skills/land/SKILL.md)                                         | user          | Runs `landing`.                                                                                                                                                                                                                                                         | `landing`                                                                                                                                                                          |
| [`fast-land`](skills/fast-land/SKILL.md)                               | user          | Runs `landing` in fast mode for small, low-risk changes.                                                                                                                                                                                                                | `landing`                                                                                                                                                                          |
| [`approaching`](skills/approaching/SKILL.md)                           | agent or user | Builds a change, reviews it, opens its PR, and gets its checks green, then stops short of the merge for your sign-off.                                                                                                                                                  | `landing`, `closing-the-loop`                                                                                                                                                      |
| [`approach`](skills/approach/SKILL.md)                                 | user          | Runs `approaching`.                                                                                                                                                                                                                                                     | `approaching`                                                                                                                                                                      |
| [`lane-landing`](skills/lane-landing/SKILL.md)                         | agent or user | Lands a parent issue's tickets, or a list, in parallel lanes of subagents, pausing once to approve the plan.                                                                                                                                                            | `code-host`, `landing`, `closing-the-loop`, `escalating-to-user`, `validating-ui` for UI changes, [persistent subagents](#persistent-subagents)                                    |
| [`land-tickets`](skills/land-tickets/SKILL.md)                         | user          | Runs `lane-landing`.                                                                                                                                                                                                                                                    | `lane-landing`                                                                                                                                                                     |
| [`addressing-pr-review`](skills/addressing-pr-review/SKILL.md)         | agent or user | Addresses the unresolved review feedback on the current branch's PR, then commits and pushes the fixes.                                                                                                                                                                 | `code-host`                                                                                                                                                                        |
| [`address-pr-review`](skills/address-pr-review/SKILL.md)               | user          | Runs `addressing-pr-review`.                                                                                                                                                                                                                                            | `addressing-pr-review`                                                                                                                                                             |
| [`tiered-testing`](skills/tiered-testing/SKILL.md)                     | agent or user | Separates disposable verification proofs (`verify/`) from the permanent production test suite, sets up TTL pruning and `prod-suite` PR labeling, and enforces an explicit promotion bar.                                                                                | —                                                                                                                                                                                  |
| [`purge-tests`](skills/purge-tests/SKILL.md)                           | user          | Aggressively prunes low-value, redundant, or brittle tests while preserving high-signal coverage and any user keep list.                                                                                                                                                | —                                                                                                                                                                                  |
| [`swarming`](skills/swarming/SKILL.md)                                 | agent or user | Runs a gated map-reduce swarm of parallel workers with disk-backed shard outputs, verified frontier synthesis, and optional bounded fixed-point loops for wide audits, bug-hunts, research, or experiment sweeps.                                                       | [parallel subagents](#persistent-subagents)                                                                                                                                        |
| [`swarm`](skills/swarm/SKILL.md)                                       | user          | Runs `swarming`.                                                                                                                                                                                                                                                        | `swarming`                                                                                                                                                                         |
| [`setup-ian-pascoe-skills`](skills/setup-ian-pascoe-skills/SKILL.md)   | user          | Checks the prerequisites, records the repo's code host and merge method for `code-host` and the landing skills, runs `impeccable`'s `init` where UI applies, and optionally sets up `tiered-testing`.                                                                   | [`setup-matt-pocock-skills`](#setup), `code-host`, `tiered-testing` (optional), [`impeccable` where applicable](#ui-validation)                                                    |

## Prerequisites

Some skills build on skills from [mattpocock/skills](https://github.com/mattpocock/skills). Install them alongside this repo, leaving them model-invoked (the default) so other skills can reach them:

```bash
npx skills@latest add mattpocock/skills --skill grilling research domain-modeling tdd codebase-design code-review pr writing-for-agents
```

Then set up each repo you use them in: see [Setup](#setup).

### `grilling`

[Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling). The design-tree interview that `internal-grilling` runs as an internal dialogue, `subagent-grilling` runs against a subagent, and `split-grilling` runs with you on the architecture only.

### `research`

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/research). Investigates a question against primary sources in a background agent and writes the cited findings to a Markdown file in your repo. `internal-grilling` and `subagent-grilling` run it when a load-bearing decision rests on a public fact.

### `domain-modeling`

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling). Builds `GLOSSARY.md` and ADRs as a design is discussed.

### `codebase-design`

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design). The deep-module vocabulary (module, interface, implementation, seam) that `split-grilling` draws its line between architecture and detail with.

### `tdd`

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd). The red → green loop `landing` builds a change with (refactoring belongs to review). It consults [`codebase-design`](#codebase-design) for interface vocabulary, so install that too.

### `code-review`

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review). The Standards and Spec review a PR must pass before `landing` merges it. It reads the issue tracker config that `/setup-matt-pocock-skills` writes (see [Setup](#setup)).

### `pr`

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/pr). The PR body template `landing` writes with.

### `writing-for-agents`

[Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents). The reference `closing-the-loop` judges steering files and skills by.

### Code host

`code-host` runs commands on the repo's code host for `landing`, `approaching`, `lane-landing`, `addressing-pr-review`, `validating-ui`, and `setup-ian-pascoe-skills`, so they need a remote they can push to (except `setup-ian-pascoe-skills`, which notes missing push access and carries on) and, for that host, one of:

| Code host                      | Needs                                                                                                                                                                  |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub (and Enterprise)        | an authenticated [`gh`](https://cli.github.com)                                                                                                                        |
| GitLab (.com and self-managed) | an authenticated [`glab`](https://gitlab.com/gitlab-org/cli) and `jq`                                                                                                  |
| Bitbucket Cloud                | `curl`, `jq`, and `BITBUCKET_EMAIL` plus `BITBUCKET_API_TOKEN` (an Atlassian API token)                                                                                |
| Azure DevOps Services          | `az` with the `azure-devops` extension, logged in, plus `jq` (and `curl` + `AZURE_DEVOPS_EXT_PAT` for attachments)                                                     |
| Gitea                          | an authenticated [`gt`](https://gitea.com/gitea/cli) on Gitea 28 or newer (plus `curl` and `GITEA_TOKEN` for attachments); below that, `curl`, `jq`, and `GITEA_TOKEN` |
| Forgejo, Codeberg              | `curl`, `jq`, and `FORGEJO_TOKEN`                                                                                                                                      |
| [GitCafe](https://git.cafe)    | an authenticated `cafe` ([`@gitcafe/cli`](https://git.cafe/docs/getting-started/cli.md))                                                                               |

Each host's commands live in [`skills/code-host/references/`](skills/code-host/references). They were researched from primary sources ([findings](docs/research/forge-clis.md)), and only GitHub's have been exercised so far. Bitbucket Data Center and Azure DevOps Server aren't covered.

### UI validation

`validating-ui`, which `landing` runs when a change touches UI, visually validates rendered surfaces with whichever browser, desktop, or terminal automation driver is available in the environment (MCP tool or installed skill/CLI — e.g., Ardia, `cua-driver`, [`agent-browser`](https://github.com/vercel-labs/agent-browser), [`agent-desktop`](https://github.com/vercel-labs/agent-desktop), or [`terminal-control`](https://github.com/anomalyco/terminal-control)), and audits and critiques with [`impeccable`](https://github.com/pbakaus/impeccable) where it applies (web, Electron, webview desktop, and mobile). If you don't already have drivers configured, here is a baseline CLI setup (plus `impeccable` if your UI uses it):

```bash
npx skills@latest add pbakaus/impeccable --skill impeccable
npx skills@latest add vercel-labs/agent-browser --skill agent-browser
npx skills@latest add vercel-labs/agent-desktop --skill agent-desktop
npx skills@latest add anomalyco/terminal-control --skill terminal-control
npm i -g agent-browser && agent-browser install
npm i -g agent-desktop
cargo install terminal-control
```

Recording demos and converting them to GIFs takes [`ffmpeg`](https://ffmpeg.org) on `PATH`, with the `libvpx` and `libx264` encoders.

For web, Electron, webview desktop, and mobile UIs, `setup-ian-pascoe-skills` runs `impeccable`'s `init` to write the `PRODUCT.md` that its `audit` and `critique` read. Repos without a UI need none of these.

### Persistent subagents

`subagent-grilling` (including when `split-grilling` uses it) and `lane-landing` need a harness that can spawn subagents and keep messaging them across turns, such as pi's subagent tools. The subagents load this repo's skills (`escalating-to-user`, `code-host`, `landing`, `validating-ui`, `closing-the-loop`), so install them where the subagents can see them too. `swarming` only needs parallel one-shot subagents rather than persistent multi-turn ones.

## Setup

In each repo you use these skills in, run [`/setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills), then `/setup-ian-pascoe-skills`. The first writes the issue tracker and domain doc config that `code-review` and the landing skills read; install it like the prerequisites:

```bash
npx skills@latest add mattpocock/skills --skill setup-matt-pocock-skills
```

The second checks the prerequisites, records the repo's code host config, `docs/agents/code-host.md`, runs `impeccable`'s `init` where `impeccable` applies (web, Electron, webview desktop, or mobile UI) to write `PRODUCT.md`, and optionally sets up `tiered-testing` (`docs/agents/testing.md`, `verify/` isolation, and optional GitHub workflows). Without it the landing skills still work, detecting the code host on every run, `validating-ui` reviews without product context, and tests follow the repo's existing layout.

## License

[MIT](LICENSE). The skills from [mattpocock/skills](https://github.com/mattpocock/skills) installed under `.agents/skills/` are Copyright (c) 2026 Matt Pocock, under [the MIT License](https://github.com/mattpocock/skills/blob/main/LICENSE), as is the [`retro`](https://github.com/mattpocock/skills/tree/main/skills/engineering/retro) skill `closing-the-loop` is forked from.
