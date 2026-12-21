# Python style and duplicate detection at Coracha Labs

Proposed 2026-12-20 · Effective on merge

## Decision

Follow the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
when writing or reviewing Python across Coracha Labs. This applies to
contributors and agents working on libraries, applications, scripts,
examples and tests, including Python in mixed-language projects.

Labs uses [Ruff](https://docs.astral.sh/ruff/) for formatting and linting.
It replaces Black and gives contributors one tool for both checks. Use an
88-column target and configure the oldest Python version the project
supports. Use [jscpd](https://jscpd.dev/concepts/clone-types) to catch
repeated code across files. These choices take precedence over Google's
tooling and formatting recommendations.

## Design and review

Search the code and tests for existing behavior before adding another
implementation. Share a rule when its callers should change together.
For example, two views can share how they label a missing owner while
keeping their layouts independent.

Follow [Google §2.6](https://google.github.io/styleguide/pyguide.html#nested-classes-functions)
for nested functions. Prefer a private module function or a method.
Keep a closure when it captures a value specific to the enclosing call
beyond `self` or `cls` and makes the code clearer than an explicit argument.
Reviewers should be able to identify the inputs, side effects and failure
behavior of each operation.

## Checks

Each project pins Ruff and jscpd as development tools and documents its
commands, scan paths and settings. Applications and standalone scripts
run without either tool.

| Where | Checks |
| --- | --- |
| Local development | Apply `ruff format` and review the diff. Run `ruff format --check`, `ruff check`, conventional jscpd and the project tests. |
| Lefthook pre-commit | Check staged Python files with Ruff. Compare code across the full index snapshot with jscpd so a new copy can match an unchanged file. Leave the index and unstaged edits intact. |
| GitHub Actions | Check formatting, lint and conventional duplication across the full checkout without writing fixes. |

Fail the conventional check on new duplicates. Each project chooses its
thresholds and records any existing copies in a reviewed baseline in version
control. Remove entries as the copies are resolved.

### Existing violations

**A change must never make an existing violation worse.** This includes
findings hidden by a suppression or a duplicate baseline. Compare each
affected function or duplicated block at the merge base and the proposed
revision using the same pinned tools and settings. Record the before and
after values for each affected rule in the review.

For inline Ruff exceptions, run `ruff check --ignore-noqa` on both versions.
A function that grows from 56 to 59 statements still produces one warning
at a limit of 50. Refactor it before merging. An improvement elsewhere
cannot compensate for a regression. Never raise a limit, widen a suppression
or expand a baseline to pass a check. Remove exceptions and baseline entries
as you fix the findings.

### Optional semantic review

When two implementations might differ in structure, run
[jscpd semantic matching](https://jscpd.dev/guides/semantic-clones) locally.
Download the model once with `jscpd --semantic-download`. Run
`jscpd --semantic --semantic-provider local` on the project's source paths.
The model runs on the local CPU. Keep code and embeddings on the machine,
use no API endpoint or key and leave model downloads and inference out of
setup, hooks and CI.

Treat matches as review suggestions. A high score can link two functions
with different behavior. The model compares whole functions and can miss
short repeated expressions. Semantic results never block a commit or merge.

## Adoption

Apply the decision to new and changed code. Preserve published interfaces
and explain project-specific exceptions in the repository. Track existing
findings and baseline cleanup in a separate migration issue. Keep
unrelated reformatting and refactoring out of feature pull requests.
