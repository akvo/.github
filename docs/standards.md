# Akvo code standards

These rules make code easier to read and review, including code written by AI agents. They apply to Python and JS/TS repos.

Checks live in [`akvo/composite-actions`](https://github.com/akvo/composite-actions) (`quality.yml`), and [`akvo/akvo-app-deploy`](https://github.com/akvo/akvo-app-deploy) picks the checks for each repo. This page explains the rules; it enforces nothing.

## Decisions

- **Only CI blocks merges.** Config files, `CLAUDE.md` and pre-commit hooks help you pass CI before you push.
- **Rules depend on the repo tier.**
  - Tier 1 (production apps): every rule, blocking.
  - Tier 2 (demos, POCs, notebooks): formatter, PR template and prose linting only.
  - Tier 3 (empty, docs-only, archived): nothing.
- **Languages: Python, JavaScript and TypeScript only.** Other languages get no checks.
- **New and changed code only.** Lint and type findings are reported on the lines a PR adds (reviewdog `filter_mode: added`), so old code fails nothing.
  - Escape hatches (`# type: ignore`, `eslint-disable`, `# pragma: no cover`) are counted on the PR's base and head. CI fails if the count grows.
  - No baseline or count files are committed, except the Pyrefly baseline in old repos.
- **One set of tools, versions pinned:**

  | Goal | Python | JavaScript | TypeScript |
  |---|---|---|---|
  | Format | `ruff format`, line length 88 | Prettier, line length 100 | Prettier, line length 100 |
  | Lint | `ruff check` | ESLint (flat config) | ESLint (flat config) |
  | Types | Pyrefly ≥1.3 | none | `tsc --noEmit`, strict |
  | Tests | pytest + pytest-cov (branch) | Vitest + v8 | Vitest + v8 |

  Python dependencies are managed with uv and pinned. Across languages, jscpd finds duplicated code and Vale lints prose. We don't use lizard, radon/xenon, wily, mypy or pyright. SonarCloud is postponed.
- **Checks run in containers only** (`docker compose run --rm <path>`; Vale from its Docker image). There is no fallback to tools on your machine, which needs only Docker, make, git and pre-commit. `.akvo/stack.yml` lists each part's path, language and framework; the path is also its Compose service name.
- **Done means `make check` passes.** Run `make test` before pushing. CI runs the same targets, so local and CI results match.
- **Checks run in every repo, but block merges only in public ones.** On the GitHub Free plan, a failing check in a private repo shows red but doesn't stop a merge.

## Types

Tier 1 needs types; tier 2 doesn't. JavaScript has no type check.

- **TypeScript:**
  - `strict: true`.
  - No `any` and no `@ts-ignore`.
  - Exported functions have explicit types.
- **Python:**
  - Function signatures have annotations.
  - No `Any` (ruff `ANN401`) and no blanket `# type: ignore` (ruff `PGH003`).
  - Old repos start from a Pyrefly baseline that may only shrink.

## Size limits

These are starting values; they get stricter once we know where repos stand.

| Limit | Value | Why |
|---|---|---|
| Cyclomatic complexity | 10 | Each extra path through a function needs another test and more care to review. |
| Nesting depth | 3 | Deep nesting hides which conditions apply to a line. |
| Lines per function | 50 | A function you can read on one screen usually does one thing. |
| Lines per module | 400 | Small modules are easier to find your way around and to review. |
| Parameters | 5 | Many parameters suggest the function does too much or needs an object. |

## Pull requests

### Size

PRs are labelled `size/S`, `size/M` or `size/L` by changed lines. Lockfiles, migrations, snapshots and generated code don't count. The thresholds are the defaults in the `pr-size` action, which are still being calibrated, and a repo can override them. A PR above the fail limit needs the `large-pr-approved` label.

### Slicing

- **One concern per PR.**
- **Keep refactoring apart from behavior changes.** Reviewers can then check that the refactor changes nothing.
- **Schema and backend before UI.** Each PR then works on its own.
- **Use feature flags for unfinished work**, so it can merge without being visible to users.
- **Use stacked PRs above size L.**

### Template

Every PR fills in four sections: **Why**, **What changed**, **How verified** and **Risk / rollback**. A check fails on an empty section or one that still has placeholder text.

## Tests

- **Coverage is checked on changed lines.** A tier 1 PR fails if less than 80% of its changed lines are covered (diff-cover). Branches count, so an `if` with one untested side isn't covered.
- **Excluded from coverage:** migrations, settings, generated code and type stubs.
- **Every test asserts a result.** A test that runs code without checking anything proves nothing.
- **Mock only external boundaries:** network, time and third-party APIs. Mocking your own code tests the mock.
- **A bug fix comes with a test that failed before the fix.** Say so under "How verified".

## Comments and prose

- **Comments explain why, not what.** Keep them short and prefer clear names. Comment blocks over about 3 lines outside docstrings fail a check.
- **Use plain words.** Vale lints Markdown, docstrings and PR descriptions. It flags filler words and phrases common in AI-written text, and terms missing from the Akvo vocabulary.
- **Don't invent shorthand.** Define project terms in `docs/glossary.md`.

## Accessibility

User-facing web UI must conform to WCAG 2.1 Level AA. The rules for code are in [`akvo/akvo-skills`](https://github.com/akvo/akvo-skills/blob/main/standards/accessibility.md).
