# Stack plumbing templates

Copy-ready configurations for isolating `verify/` from CI, linters, typechecks, and production test runs while keeping existing production test paths intact.

## 1. TypeScript / JavaScript (Vite+/Vitest, Bun, pnpm monorepo)

Keep existing production paths as they are (for example `apps/*/test/` and `infra/src/*.test.ts`). Add a root `verify/` directory.

- **`tsconfig.json`** (root and any workspace config matching root globs):

  ```json
  {
    "exclude": ["node_modules", "dist", "verify"]
  }
  ```

- **Linter / formatter (`oxlint`, ESLint, `vite.config.ts`)**:
  - `oxlint`: add `"verify"` to `ignorePatterns` in `.oxlintrc.json` (or `lint.ignorePatterns` in `vite.config.ts`).
  - ESLint flat config: add `{ ignores: ["verify/**"] }`.
  - Vitest / Vite+: add `"verify/**"` to `test.exclude` (and keep `coverage.exclude` matching `"verify/**"`).
- **Repo check scripts** (such as `scripts/check.ts` `check:all` and `--changed`): filter out paths starting with `verify/` before linting, typechecking, or running production tests.
- **Targeted verify command** (`package.json` scripts):
  - Vite+: `"test:verify": "vp test run --config verify/vitest.config.ts"` (or pass `verify/<file>` when using a config that overrides `exclude`: `vp test run verify/<file>` with `verify/` excluded only from default globs).
  - Vitest: `"test:verify": "vitest run"` (with `verify/vitest.config.ts` setting `test: { include: ["**/*.{test,spec}.ts"], exclude: [] }`, invoked as `pnpm test:verify verify/<file>`).
  - Bun: `"test:verify": "bun test"` (invoked as `bun test verify/<file>`).
- **Optional local prune script**:

  ```json
  {
    "scripts": {
      "prune:verify": "node -e \"const fs=require('fs'),p=require('path');const cut=Date.now()-30*864e5;for(const f of fs.readdirSync('verify')){const m=f.match(/^(\\d{4}-\\d{2}-\\d{2})-/);if(m&&Date.parse(m[1])<cut)fs.unlinkSync(p.join('verify',f));}\""
    }
  }
  ```

  (Prefer the GitHub workflow in [workflows.md](workflows.md) for authoritative TTL pruning, including `git log` fallback and scaffolding preservation.)

## 2. Rust (Cargo workspace)

Keep existing workspace tests (`crates/*/tests/`, `tests/`) intact. Make `verify/` a standalone Cargo package sharing the workspace build cache so each proof compiles independently (~1s incremental) and a stale proof never breaks `cargo test --workspace`, `cargo clippy --workspace --all-targets`, or new proofs.

- **Root `Cargo.toml`**:

  ```toml
  [workspace]
  exclude = ["verify"]
  ```

- **`verify/Cargo.toml`**:

  ```toml
  [package]
  name = "verify"
  version = "0.0.0"
  edition = "2021"
  publish = false

  [dev-dependencies]
  # Depend on workspace crates by relative path:
  # my-crate = { path = "../crates/my-crate" }
  ```

- **`verify/.cargo/config.toml`**:

  ```toml
  [build]
  target-dir = "../target"
  ```

- **Proof layout**: place each proof at `verify/tests/YYYY-MM-DD-<slug>.rs` (so Cargo compiles it as its own integration test binary, isolated from sibling files).
- **Targeted verify command**:

  ```sh
  cargo test --manifest-path verify/Cargo.toml --test <slug>
  ```

  Optional `justfile` recipes:

  ```just
  # Run one verification proof by test target name (filename without .rs)
  verify name:
      cargo test --manifest-path verify/Cargo.toml --test {{name}}

  # Delete expired proofs older than N days (default 30)
  prune-verify days="30":
      @find verify/tests -maxdepth 1 -name '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]-*.rs' -print0 | while IFS= read -r -d '' f; do \
        d="$(basename "$f" | cut -c1-10)"; \
        cutoff="$(date -u -d "-{{days}} days" +%Y-%m-%d 2>/dev/null || date -u -v-{{days}}d +%Y-%m-%d)"; \
        [ "$d" \< "$cutoff" ] && rm -v "$f" || true; \
      done
  ```

## 3. Python (`pytest`)

Keep existing production paths (`tests/`) intact. Add a root `verify/` directory.

- **`pyproject.toml`**:

  ```toml
  [tool.pytest.ini_options]
  testpaths = ["tests"]
  norecursedirs = ["verify", ".git", ".venv", "dist", "build"]

  [tool.ruff]
  extend-exclude = ["verify"]

  [tool.mypy]
  exclude = ["^verify/"]

  [tool.pyright]
  exclude = ["verify"]
  ```

- **Targeted verify command**:

  ```sh
  pytest -o norecursedirs= verify/<file>.py
  ```

  (Overrides `norecursedirs` only for the explicit path you pass.)

## 4. Ephemeral mode (`TTL: 0`)

For repos that want zero committed scratch tests:

- **`.gitignore`**:

  ```gitignore
  verify/*
  !verify/README.md
  ```

- Omit `.github/workflows/prune-verify.yml`.
- Keep `.github/workflows/label-prod-suite.yml` so production suite changes remain visible on PRs.
- Record `**Verify TTL:** \`0\` (gitignored/ephemeral)`in`docs/agents/testing.md`.

## 5. `verify/README.md` template

Adapt the TTL line to match `docs/agents/testing.md` (use the ephemeral note when `TTL: 0`).

```md
# Verification Proofs (Disposable)

Files in this directory are **disposable agent verification proofs** written while implementing changes.

- **Excluded from CI, releases, typechecks, and linters.**
- **May be stale.** Do not edit, run, or "fix" existing files from prior runs.
- **Naming:** `YYYY-MM-DD-<slug>.<ext>` (UTC date prefix).
- **Retention:** Pruned after `30d` by `.github/workflows/prune-verify.yml` (full history stays in `git log -- verify/`).
- **Permanent tests:** Promote contract, invariant, or bug-regression tests to the production suite instead of keeping them here. See `docs/agents/testing.md`.
```
