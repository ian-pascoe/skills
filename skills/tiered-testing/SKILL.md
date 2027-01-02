---
name: tiered-testing
description: Separate disposable verification tests from the permanent production test suite. Use when writing, adding, or modifying tests (including standalone tdd or code-review runs without landing), promoting a contract, invariant, or regression test to the production suite, or setting up tiered testing in a repo.
---

Keep agent scratch proofs out of the permanent test suite. Two tiers:

- **Verify bucket (`verify/`)**: disposable implementation proofs agents write and run freely while iterating. Excluded from CI, releases, typechecks, and linters; bounded growth via TTL (default `30d`, or `0` for gitignored/ephemeral).
- **Production suite**: existing permanent test paths (e.g., `tests/`, `crates/*/tests/`, `apps/*/test/`). Run on CI and releases; hands-off while iterating except for promoted black-box contracts, security/isolation boundaries, invariants, or real bug regressions.

For legacy suites already bloated with tautological or implementation-coupled tests, run `purge-tests` as a one-time retroactive cleanup.

## Missing config fallback

If `docs/agents/testing.md` does not exist and the user did not ask to set up tiered testing, do not scaffold `verify/` or workflows unasked. Follow the repo's existing test setup while holding the promotion bar below (keep tautological, mock-mirroring, and implementation-coupled tests out of permanent paths).

## Runtime (when `docs/agents/testing.md` exists)

1. Read `docs/agents/testing.md` for verify path, production suite paths, TTL, and targeted commands.
2. **Iterate in the verify bucket**: write disposable proofs under `<verify path>` using `YYYY-MM-DD-<slug>.<ext>` (UTC date prefix). Run them via the targeted verify command. Never edit, run, or "fix" stale files from prior runs. Leave production suite paths untouched while iterating unless an existing contract changed.
3. **Promote explicitly at the end of implementation** (before **Review**, or at the end of a standalone `tdd` run): promote at most **1–3** black-box contract, security/isolation boundary, invariant, or real bug-regression tests to the production suite. Give each promoted test:
   - a 1-line rationale comment in the language's comment syntax (`// contract: ...`, `// invariant: ...`, or `// regression: ...`);
   - a bullet under `### Production Suite` in the PR body (omit that section if no production tests changed).
     Run targeted checks on every touched production test.
4. **`code-review` Standards axis**: `docs/agents/testing.md` is a documented repo standard. Audit every diff touching production suite paths against the promotion bar and ignore `<verify path>`.

Done when verification proofs ran green via the targeted verify command, promoted production tests meet the bar with rationale comments and targeted checks green, and any PR body lists them under `### Production Suite`.

## Setup (once per repo)

1. **Detect**: identify the stack, existing production test paths (keep them intact), CI/lint/typecheck configs, and code host.
2. **Confirm**: before writing (unless already settled in a plan), confirm verify path, production suite paths, TTL (default `30d`; `0` = gitignored/ephemeral), targeted verify/production commands, and GitHub workflows (if on GitHub).
3. **Configure stack plumbing**: add exclusions, targeted verify runner, optional local prune command, and `verify/README.md` using [references/stacks.md](references/stacks.md). For `TTL: 0`, gitignore `verify/*` (keeping `!verify/README.md` optional) and omit the prune workflow.
4. **Install workflows (GitHub only)**: add `.github/workflows/prune-verify.yml` (skip when `TTL: 0`) and `.github/workflows/label-prod-suite.yml` from [references/workflows.md](references/workflows.md).
5. **Write contract and pointer**: write `docs/agents/testing.md` and add `### Testing` under `## Agent skills` in `AGENTS.md` (or `CLAUDE.md`) using the templates below. On reruns, update in place while preserving surrounding edits.
6. **Verify setup**: run a throwaway proof under `<verify path>` to confirm CI/lint/typecheck and the production suite ignore it and the targeted verify command executes it cleanly, then delete the throwaway file.
7. **Report**: list files written, commands, TTL mode, and any repo setting needed (such as GitHub Actions PR-creation permission for `GITHUB_TOKEN` so weekly pruning can open PRs).

Done when exclusions, workflows (where applicable), `docs/agents/testing.md`, and the `AGENTS.md` pointer are in place, and the throwaway proof confirmed isolation and targeted execution before deletion.

## Templates

`docs/agents/testing.md`:

```md
# Testing

- **Verify path:** `verify/`
- **Verify naming:** `YYYY-MM-DD-<slug>.<ext>`
- **Verify TTL:** `30d` (`0` = gitignored/ephemeral; pruned weekly via `.github/workflows/prune-verify.yml`)
- **Production suite paths:** `<path-1>`, `<path-2>`
- **Run verify (targeted):** `<command with <file> or <name>>`
- **Run production suite (targeted):** `<command with <file> or <name>>`
- **Production suite PR label:** `prod-suite` (`.github/workflows/label-prod-suite.yml`)

## Rules

- **Verify first:** Write disposable implementation proofs under `<verify path>` using `YYYY-MM-DD-<slug>.<ext>`. Never edit or fix existing files in `<verify path>` from prior runs.
- **Hands-off production suite:** Leave production suite paths untouched while iterating unless an existing contract changed or a real regression requires a permanent test.
- **Promotion bar:** At the end of implementation, promote at most 1–3 black-box contract, security/isolation boundary, invariant, or bug-regression tests to the production suite. Each promoted test must carry a 1-line rationale comment (`// contract: ...`, `// invariant: ...`, or `// regression: ...`, using the language's comment syntax) and a bullet under `### Production Suite` in the PR body.
- **Review standard:** `code-review` (Standards axis) audits every diff touching production suite paths against this promotion bar and ignores `<verify path>`.
```

`AGENTS.md` (or `CLAUDE.md`) pointer under `## Agent skills`:

```md
### Testing

Tiered testing: write verification proofs in `<verify path>`, keep `<production suite paths>` hands-off except promoted contract/invariant/regression tests. See `docs/agents/testing.md`.
```
