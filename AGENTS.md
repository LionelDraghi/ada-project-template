# Lionel's Ada project template — shared agent instructions <!-- omit from toc -->

This file is the shared instruction reference for Lionel's Ada projects
(bbt, smk, ArchiCheck, TopoProof, and the next ones). It describes
Lionel's process, which is suited to small projects; the process is
simplified by the use of `bbt`, which provides an executable
specification.

Each project's own `AGENTS.md` references this file and keeps only
what is specific to that project, starting from the ready-to-copy
[`project/`](project/) skeleton.

A local exception overrides a shared rule only when it is explicit and
justified.

## Contents <!-- omit from toc -->

- [How to use this file](#how-to-use-this-file)
- [Non-negotiable rules (shared)](#non-negotiable-rules-shared)
- [Start of every session](#start-of-every-session)
- [Local project configuration](#local-project-configuration)
- [Shared lifecycle](#shared-lifecycle)
- [Build pointers (shared)](#build-pointers-shared)
  - [Build profiles (shared)](#build-profiles-shared)
  - [Test results (shared)](#test-results-shared)
- [Source file headers (shared)](#source-file-headers-shared)
- [State and phase discipline](#state-and-phase-discipline)
- ["Put it in the TDL" (shared)](#put-it-in-the-tdl-shared)
- [Reference policy (shared)](#reference-policy-shared)
- [Semantic tools (shared)](#semantic-tools-shared)
- [Skills (shared)](#skills-shared)
- [Git discipline](#git-discipline)

## How to use this file

A project's `AGENTS.md` points to this file instead of copying it, and
keeps only what is specific to that project. The exact reference block
and the project skeleton are in the
[README](README.md#how-the-projects-use-it) and [`project/`](project/).

---

## Non-negotiable rules (shared)

- Never stage, commit, push, tag, create a release or publish to Alire
  without the owner's explicit consent. `git add` is as forbidden as
  `git commit` and `git push`.
- The consent is a separate, explicit approval given by the owner AFTER
  reviewing the diffs. The review is done on the files, before staging:
  present the working-tree diffs, and never stage to have the changes
  reviewed. It may come in a later message. A request in the task
  ("let's push this") states the goal, not the consent. When in doubt,
  wait.
- Never publish or send anything in the owner's name — issue, pull
  request or discussion comments, release notes, mails to maintainers
  or reviewers, social network posts — without the owner's prior
  review of the exact content or an explicit approval of that content.
  An instruction to answer or publish ("post a reply", "answer the
  issue") states the goal, not the consent: present the draft, and
  wait for the approval, like for a commit. When in doubt, wait.
- The index belongs to the owner. The owner works on the files at the
  same time as the agent: if a file is modified, the owner made the
  change; if it is staged, the owner approved it. An agent never
  overwrites such a file on the grounds that it did not make the
  changes itself, and never resets the index.
- An explicit "go" for commit or push approves all remaining modified
  files as well.
- If a build, test, documentation, cleanup or publication step fails,
  stop and report the failure.
- Do not include temporary files or test artifacts.
- Check repository cleanliness on the file system, not only with
  `git status`: Git-ignored files (`obj/`, `*.o`, `*.ali`, test
  directories, symlinks rebuilt by the test scenarios...) remain
  invisible to Git.
- Never modify a golden file (`expected_*`, reference output) without
  the owner's agreement.

## Start of every session

1. Read the local `AGENTS.md`.
2. Read this shared file from its current source.
3. Locate the skills available in `.agents`, `~/.agents/skills`, and this repository.
4. Before invoking a skill, read its current `SKILL.md`; never rely on a remembered copy.
5. Determine the current task and lifecycle phase before loading additional context.
6. Load only the documents needed for that phase.

## Local project configuration

Read the project's values — identity and purpose, enabled
capabilities, build and validation commands, specific paths or
parameters, justified exceptions — from its own `AGENTS.md`. Their
format is defined by the [`project/`](project/) skeleton.

A disabled capability is skipped. An enabled capability follows the common rules in this file and its skill. Do not recreate those rules locally.

## Shared lifecycle

Development work, bug fixes and doc updates follow the project's
`docs/dev/development_workflow.md`, which implements this shared
lifecycle. Release versioning, tagging, GitHub release and Alire
publication have a shared procedure instead: it lives in this
repository, `release_procedure.md`, parameterized by each project's
`docs/dev/release_procedure.md`.

`Refactor` is conditional. `Release` is optional and always requires an
explicit user decision.

The detailed lifecycle — phase descriptions, the skill to load in
each, the natural-language triggers, the verification
responsibilities, and the completion criteria per phase — lives in
[`lifecycle.md`](lifecycle.md). Read the phase you are entering, not
the whole file.

## Build pointers (shared)

Every project Makefile is self-documented: `make help` lists all the
targets with a short description, and is the documentation of record —
it shows everything, this file does not duplicate it. The three targets
every phase relies on:

- `make build`: validation-mode build; warnings, including style ones,
  are errors.
- `make check`: run the project's tests.
- `make clean`: remove the build and test artifacts.

A project deviates from these semantics only where the deviation is
explicitly stated in its own `AGENTS.md`.

### Build profiles (shared)

The three Alire build profiles are objectives, not interchangeable
switch presets. The root `.gpr` selects the compiler switches per
profile — a `case` on the config project's `Build_Profile` variable —
instead of one uniform list, and gives each profile its own object
directory:

- `development`: iterate fast towards the executable — fast
  compilation, no optimization, no runtime assertions, but static
  checks (style checks included) still on.
- `validation`: find errors — every check embedded (assertions,
  overflow, validity, stack), but no time-costly optimization. The
  default and working profile: it backs `make build` and `make check`,
  and is pinned in `alire.toml` under `[build-profiles]`.
- `release`: deliver an optimized executable (`-O3`, `-gnatn`) —
  runtime checks, assertions and style checks off.

Keep the debug info in every profile: it costs nothing at run time.
Each profile branch must be exercised at least once before being
relied on; `make release` is that occasion for `release`.

The profiles gate the shared workflow:

- a push may take place only once the complete validation — build and
  tests in validation mode — is green;
- a release requires a full recompilation in release mode after a
  complete clean, followed by a full replay of the tests on that
  executable; only a green run unlocks the release.

Two rules complete the profile semantics:

- performance measurements are taken on release executables: on a
  validation or instrumented build, they would measure the checks
  and the instrumentation, not the code;
- the Makefiles must be able to replay the test suite on any built
  variant — validation, release or instrumented — indifferently:
  the executable under test is a selection parameter, not a
  constant.

### Test results (shared)

Every test run writes its generated results (JUnit XML, results
indexes, badges) under a profile-suffixed results directory:

- local runs write under `docs/tests_results/<platform>/<profile>/`
  (`validation` for `make build` and `make check`, `release` for the
  release chain). These directories are Git-ignored: they exist to be
  platform and profile. The outputs are comparable; the run times are
  not — two machines never agree. `make clean` removes them;
- only CI runs are recorded: the CI workflows write their results and
  badges to the same `<platform>/<profile>/` directories and stage
  them by explicit `git add -f`, so that a local run can be diffed,
  in the editor, against the last committed run at the same path. A
  local run never feeds a committed result.

## Source file headers (shared)

Every hand-written source file — Ada units, `.gpr` project files,
Makefiles, shell scripts, JavaScript, and other code assets — starts
with the project banner carrying the two SPDX lines:

```ada
--  ----------------------------------------------------------------------------
--  <project name> (<project url>)
--  SPDX-License-Identifier: <license declared in alire.toml>
--  SPDX-FileCopyrightText: <year>, <author>
--  ----------------------------------------------------------------------------
```

- comment style follows the file type: `--` for Ada and `.gpr`, `#`
  for Makefiles and shell, `//` for JavaScript;
- the banner names the project;
- the SPDX license identifier matches the license declared in the
  project manifest;
- in Ada, banner and comments use the two-space form (`--  text`):
  the validation build profile enforces the comment format and the
  79-column limit (`-gnatyc`, `-gnatym`).

## State and phase discipline

The working state is one of:

```text
Initial | Exploring | Proposing | Implementing | Refactoring | Finalizing | Releasing
```

Infer it from the user's instruction, current changes, active proposal, and recent validation evidence. Do not create a state file solely to track this value.

- Finish or explicitly suspend current work before selecting unrelated work.
- A return from Implement to Propose is normal when the expected behavior needs correction or clarification.
- Never silently weaken a scenario to make an implementation pass.
- Never move a candidate specification into `docs/features/` before Finalize.
- Never publish, tag, or bump a release version without explicit release intent.

## "Put it in the TDL" (shared)

When the owner says "put it in the TDL" (or equivalent: remember this,
note it for later, don't handle it now), record the item immediately
in the durable file matching its nature — the point of the request is
not to forget it, so recording is not deferred to Finalize:

- defect, debt, design risk, quality issue -> `docs/dev/concerns.md`,
  with a priority justified by severity (P1/P2/P3);
- intentional future development -> `docs/roadmap.md`;
- a formulated candidate change -> `docs/proposed/`.

Confirm to the owner where the item was recorded. When the nature is
ambiguous, ask rather than guess. This rule authorizes writing to
these index files on the owner's explicit request.

## Reference policy (shared)

References are reading conditions, not a reading list. Never open all
documents up front: identify which document the current task requires,
state why, then read only that one.

Shape each reference as: "To <goal>, read <file>." A project's
`AGENTS.md` must not contain an unconditional "read first" list; if a
document is truly always needed, it belongs in the mandatory rules
instead.

## Semantic tools (shared)

Prefer the MCP language server over grep and hand-counted line edits:
navigate and modify code at the symbol level. With the Serena MCP,
activate the project matching the working directory first.

## Skills (shared)

Load the matching skill before the corresponding work; the lifecycle
annex ([`lifecycle.md`](lifecycle.md)) names the skill to load in each
phase.

All skills are installed with the skills CLI (`npx skills`), for
example `npx skills add LionelDraghi/ada-project-template`:

- The shared lifecycle skills (`explore`, `propose`, `implement`,
  `refactor`, `finalize`, `release`, `next-task`) live in this
  repository, in
  https://github.com/LionelDraghi/ada-project-template/tree/main/skills.
- Third-party skills are installed from their GitHub sources, and stay
  managed by the CLI: `ada-pro` (RREE/Ada-Pro), `gnatprove`
  (adacore/skills), and the **bbt skill** (LionelDraghi/bbt).
- To discover additional skills, use `find-skills`.

## Git discipline

- Inspect status and diff before and after changes.
- Keep unrelated changes in separate commits where possible.
- Do not discard user changes.
- Make commits focused and explain intent.
- Do not force-push, rewrite shared history, publish, or merge without explicit authorization.
- Push only when the complete validation — build and tests in
  validation mode — is green.
- Generated changes must be reproducible from their source and command.
