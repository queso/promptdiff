# Auto-merge rules: promptdiff

An automated merge check reads this file from the base branch of a pull request and says whether the
PR could merge without a maintainer. It runs in shadow mode: it reports a verdict and merges nothing.
A maintainer merges every PR.

A merge to main runs CI and release-please, which opens or updates a release PR. Nothing reaches npm
until that release PR merges and its tag is pushed. The release PR changes `package.json`, so these
rules always leave it to a maintainer. Small changes to tested source are allowed for that reason.

## What a passing verdict requires

- Every required check concluded `success` on the PR head. `neutral` and `skipped` do not count.
- At most 200 changed lines and 8 files.
- Every file is in `allow_paths` and none is in `deny_paths`. `.github/**`, `CLAUDE*.md`,
  `AGENTS*.md` and `.claude/**` are always denied.
- None of the `deny_kinds` applies, and the PR body has a `Refs #n` to an issue labelled `agent`.

In `examples/`, only the README files are allowed. The other Markdown files there are prompts, skills
and rubrics that the examples run.

```yaml
max_changed_lines: 200  # small enough to read in one sitting
max_changed_files: 8  # keeps a PR to one focused change
required_checks:
  - "check"  # bun test and typecheck
allow_paths:
  - "src/**"  # tested source
  - "test/**"  # tests
  - "examples/**/README.md"  # example guides
  - "README.md"  # root readme
  - "SPEC.md"  # behaviour spec
deny_paths:
  - "src/runner/**"  # starts model runs, handles the API key and enforces the budget
  - "src/engine/{grader,grader-file}.ts"  # runs shell commands and grader files
  - "src/engine/judge.ts"  # model-graded verdicts and their calibration
  - "src/engine/{sandbox,skill-install}.ts"  # creates and deletes directories, installs skills
  - "src/index.ts"  # public entry point of the package
  - "promptdiff"  # the executable shim
  - "{package.json,bun.lock,tsconfig.json}"  # version, dependencies and compiler settings
  - "{release-please-config,.release-please-manifest}.json"  # release config and version
  - "CHANGELOG.md"  # written by the release PR
  - "**/.env*"  # secrets
  - "**/CLAUDE*.md"  # agent instructions, root or nested
  - "**/AGENTS*.md"  # agent instructions, root or nested
  - "**/.claude/**"  # agent settings, root or nested
  - "**/{SKILL,GEMINI}.md"  # other agent instruction files
  - "AUTO_MERGE.md"  # a PR must not loosen the rules it is judged by
deny_kinds:
  - new_or_bumped_dependency  # any package.json or lockfile change
  - test_deleted_skipped_or_loosened  # deleted test, added skip/only, or fewer assertion lines
  - expected_value_edited  # a removed or edited assertion line in a test file
  - route_action_added_or_changed
  - missing_issue_reference  # PR body must say Refs #n to an issue labelled agent
```
