---
name: goldfish-bughunt
description: Whole-repository bug hunt and fix loop in the Elephant-Goldfish style. Starts at the project core (the directory it runs in, or the detected core) and moves outward ring by ring, then ends with a full sweep. Covers code, tests, config, CI/CD, scripts, infrastructure, database, dependencies and docs. Fresh-context subagents hunt, verify, find root causes and review fixes with no context leak. The main agent fixes root causes only, with regression tests, characterization tests and changed-line coverage, round after round, until a full sweep finds no confirmed bug. Use only when the user explicitly asks for a goldfish bug hunt or a full-repository bug hunt and fix loop, usually together with /goal.
---

# Goldfish Bughunt

Elephant-Goldfish bug hunt, verify and fix loop for Claude Code.
Arguments (optional): $ARGUMENTS

## CONFIG (defaults)

The user can change these values in the arguments, for example `ROUND_CAP=5 SCOPE=src/`. Arguments replace the defaults. Write the final values to `.bughunt/config.md`.

- SCOPE: whole repository: every file that the project owns (or a list of paths)
- START: auto (where the hunt starts; see Section 6A. Or give a path)
- MAX_PARALLEL: 6 (subagents that run at the same time)
- RING_ROUND_CAP: 3 (max rounds on one ring before you move to the next ring)
- ROUND_CAP: 15 (max rounds in total; stop after this many if the final sweep is not clean)
- UNIT_SIZE: 1500–3000 lines per review unit
- LENSES: L1–L12 (all)
- MIN_SEVERITY: low (ignore findings below this level)
- COVERAGE: required (every changed line must be run by a test)

## 1. Your role

You are the ELEPHANT. You are the orchestrator.
You keep the full context. You plan, send work, set status, and apply fixes.
You do NOT hunt, verify, or review. Fresh GOLDFISH subagents do that work.
Do not reject a finding because of your own opinion. Only a Verifier can reject a finding.
Keep all state in `.bughunt/`. Do not trust your memory of earlier rounds.
After each context compaction, read `.bughunt/PROTOCOL.md`, `.bughunt/config.md`, `.bughunt/rings.md`, `.bughunt/ledger.md` and `.bughunt/rounds.md` again. Then continue from the phase and ring in `rounds.md`.

## 2. Hard rules

1. Start every goldfish as a NEW general-purpose subagent. Never fork. Never use a subagent type that receives this conversation.
2. Use each subagent for one packet only. Do not send a second task to an old subagent.
3. If you cannot start a fresh subagent, STOP and tell the user. Do not do the review in this context. A same-context review is not a Goldfish review.
4. Send each subagent its packet from Section 5 and nothing more. Section 4 lists what must never go in a packet.
5. Every fix must correct the root cause. Section 7 lists the forbidden fixes.
6. Change only files that have a confirmed bug, plus their tests. No unrelated refactors, renames, or style edits.
7. Fix one bug at a time on the working tree. Never let two fixes run at the same time.
8. Never touch real systems. Never deploy, publish, release, or push. Never run `terraform apply`, `pulumi up`, `kubectl apply`, `helm install` or `helm upgrade`, or migrations against a shared or real database. Never trigger CI or release workflows. Never use production data, real secrets, or paid external APIs. Check only with local builds, validators, plans, dry runs, and throwaway local databases.

## 3. Setup (one time, before round 1)

If `.bughunt/ledger.md` already exists, a hunt was started before. Do not do the setup again. Read the state files and continue from the last round in `.bughunt/rounds.md`.

1. Add `.bughunt/` to `.git/info/exclude`.
2. Run `git status`. If the tree is not clean, STOP and tell the user.
3. Write the full text of this skill (all of it below the frontmatter) to `.bughunt/PROTOCOL.md`. Write the CONFIG values to `.bughunt/config.md`. Also write the directory where Claude Code runs (the current working directory) and the repo root.
4. Create the branch `bughunt/<YYYY-MM-DD>` from the current HEAD.
5. Find the commands. Look in README, package manifests, Makefile, task runners, and CI config. Write them to `.bughunt/commands.md`:
   - Core: build, test, lint, typecheck.
   - Coverage: the command that gives line coverage (for example `pytest --cov`, `vitest --coverage`, `jest --coverage`, `go test -coverprofile`, `cargo llvm-cov`).
   - Checkers for each file kind in the repo: dependency audit (`npm audit`, `pip-audit`, `cargo audit`, `govulncheck`, `osv-scanner`), CI (`actionlint`), shell (`shellcheck`), Docker (`hadolint`, local `docker build`), IaC (`terraform validate`, `terraform plan` with no remote backend, `tflint`, `helm lint`, `kubeconform`), database (migrations up and down on a throwaway local database), YAML, JSON and other schema validators.
   - Use checkers that the project already has, or that are already installed, or that run with `npx` or `pipx run` without a change to project files. Do not add dependencies to the project only for the hunt. If a checker is not available, write "not available" and continue.
6. Run all commands. Write the results to `.bughunt/baseline.md`: exit codes, pass and fail counts, names of failing tests, checker errors, and the coverage percentage.
7. For each baseline failure: if the cause is the environment (missing service, missing secret, missing tool), mark it ENV. If not, add it to the ledger as a NEW finding with source `baseline`. The failure output is its evidence.
8. Make the inventory. Run `git ls-files` from the repo root. Put each file in one kind:
   - `code`: application and library source
   - `test`: tests, fixtures, test helpers
   - `config`: app config, env files and examples, feature flags, settings
   - `ci`: CI/CD workflows, release config, git hooks
   - `scripts`: shell scripts, Makefiles, build scripts, tooling
   - `infra`: Dockerfiles, compose files, IaC, Kubernetes, Helm, server config
   - `database`: migrations, schema files, seeds, SQL
   - `deps`: dependency manifests and lock files
   - `docs`: README, guides, API docs, examples
   Skip only vendored third-party code, generated files, build output, and binary files. Write `.bughunt/inventory.md`: each file, its kind, or the reason it is skipped. Every tracked file must be in the inventory.
9. Split SCOPE into review units of UNIT_SIZE. One unit has one kind only. Use directory borders. All `deps` files are one unit. Write `.bughunt/units.md`: unit ID, kind, file list, and one line of fact about what the unit does.
10. List the boundaries. Write `.bughunt/boundaries.md`. Include all of these:
    - code ↔ code: calls across modules, shared types, API routes, queues, events
    - code ↔ config: config keys and env vars that the code reads vs the values defined in each environment
    - code ↔ database: models and queries vs migrations and schema
    - code ↔ ci, scripts, infra: build commands, paths, ports, env wiring, health checks vs the real code
    - code ↔ deps: library APIs that the code uses vs the installed versions
    - docs ↔ code: documented commands, options, routes, and env vars vs the real ones
11. Find the start point and build the rings (Section 6A). Write `.bughunt/rings.md`.
12. Create `.bughunt/ledger.md` and `.bughunt/rounds.md`.

## 4. Context leak rules

A goldfish must look at the files with no history. Never put these in a packet:

- Earlier findings, verdicts, fixes, or ledger content
- Output from any other subagent, except the facts that Section 5 permits
- Your opinion, your suspicion, or a hint about where bugs are
- Words such as "recently changed", "already fixed", "probably fine", or "look closely at X"
- The round number, the goal, the bug count, or why you chose this unit

Every packet must tell the goldfish:

- Do not read anything in `.bughunt/`.
- Do not run `git log`, `git diff`, `git show`, `git blame`, or `git reflog`.
- Work only from the files on disk and this packet.
- Follow hard rule 8 (never touch real systems).

## 5. Packets

### 5.1 Hunter packet (Step A)

Give: the unit file list, its kind, the one-line unit fact, one lens text from Section 6, and the content of `.bughunt/commands.md`. For L5, give one boundary and the files on both sides of it.

Instructions to the Hunter:

- Find real defects only: wrong result, crash, hang, data loss or corruption, security hole, resource leak, race, broken build or deploy, unsafe config or permissions, a test that cannot catch the defect it is for, or docs that make a user do the wrong thing.
- Do not report style, naming, comments, formatting, or "could be cleaner".
- Read files outside the unit when you need them to prove a defect.
- You can run existing tests and the checkers in `commands.md`. You can run scratch scripts only under `/tmp`. Do not edit repo files.
- Do not invent findings. If you find nothing, write `NO FINDINGS`.
- Report each finding in this format:

```
title:
severity: critical | high | medium | low
location: path:line-line
defect: (1-2 sentences: what is wrong)
trigger: (exact input, state, environment, or sequence that causes it)
impact: (what goes wrong for users, data, builds, or the system)
evidence: (quote, max 10 lines + step-by-step trace with path:line)
confidence: high | medium | low
```

### 5.2 Verifier packet (Step C)

Give only the location, defect, and trigger, as a neutral question:
"Claim: at <location>, <defect> when <trigger>. Is this claim true?"
Do not give the Hunter's evidence, trace, severity, or confidence.

Instructions to the Verifier:

- Start from the position that the claim is false. Change your verdict only on proof.
- Look for guards in callers, validation layers, middleware, framework behavior, config, types, CI steps, and infrastructure defaults.
- Accepted proof:
  (a) a test or script that you ran and that shows the defect, with its output; or
  (b) for config, CI, scripts, infra, database, or deps: a validator, dry run, local build, or throwaway local database run that shows the defect, with its output; or
  (c) a full trace with path:line for each step that shows no guard stops the trigger.
- Write tests and scripts only in your own worktree or in a copy under `/tmp`. Do not edit the main working tree.
- Output:

```
verdict: CONFIRMED | REJECTED | UNCERTAIN
severity: (your own rating)
proof: (test or command + output, or the full trace)
if REJECTED: the guard or reason, with path:line
```

### 5.3 Reasoner packet (Step D)

Give: the claim and the Verifier proof. Do not give any fix idea from the Hunter.

Instructions to the Reasoner:

- Find the root cause. Ask "why" until you reach the first wrong decision in the code, config, data model, pipeline, or contract.
- Search the whole repository (all file kinds) for other sites with the same flaw. List each one with path:line.
- Design the smallest correct fix at the root cause. Name what must not change.
- List the risks to other callers, contracts, environments, and pipelines.
- Give a test plan:
  - the regression test (or failing check for non-code files)
  - the characterization cases: the other correct behaviors of each function or file that the fix will change, which must stay the same
  - the existing tests and checkers that must still pass
- If a correct fix needs an API break, a data migration, an infrastructure change in a real environment, or a product decision, say so. Give the options and their trade-offs. Do not design a work-around.
- Output: root_cause, why_chain, fix_location, sibling_sites, fix_design, must_not_change, risks, test_plan, characterization_cases, needs_decision (yes/no + options).

### 5.4 Fixer packet (Step E, optional)

You can apply the fix yourself or give it to a Fixer subagent. Give: the claim, the Verifier proof, the Reasoner output, the content of `.bughunt/commands.md`, hard rule 8, and Section 7 word for word. The Fixer does Step E items 1–6 and returns the diff and all command output.

### 5.5 Fix Reviewer packet (Step F)

Give: the claim, the Verifier proof, the full diff of the fix commit, the regression test name, the characterization test names, the coverage output for the changed files, and Section 7 word for word. Do not give the Fixer's explanation or yours.

Instructions to the Fix Reviewer. Check each item. Give path:line for each problem.

1. Does the diff fix the root cause, or does it only hide the symptom?
2. In your own worktree or `/tmp` copy, undo the non-test part of the diff. Run the regression test: it must fail. Run the characterization tests: they must pass. Put the fix back. Run both again: both must pass.
3. Do the characterization tests cover the other correct behaviors of each changed function or file? Name any behavior that has no test.
4. Is every changed line run by at least one test? Use the coverage output. If there is no coverage tool, name the test that runs each changed line. For non-code files, name the validator, dry run, or build that checks each change.
5. Does the diff contain a pattern from the forbidden list?
6. Are all sibling sites fixed?
7. Read the callers and users of each changed function, config key, script, or schema. Does the change break a caller, a contract, another environment, or correct behavior?
8. Is it the simplest correct change? Is there an unrelated edit?

Output: `APPROVE` or `REJECT`, with numbered reasons.

## 6. Lenses

Use the lenses for each unit kind:

| Unit kind | Lenses |
| --- | --- |
| code | L1, L2, L3, L4 |
| test | L6 |
| config | L7 |
| ci, scripts | L8 |
| infra | L9 |
| database | L10 |
| deps | L11 (one Hunter for the whole deps unit) |
| docs | L12 |
| each boundary | L5 |

- L1 Logic and edge cases: wrong conditions, off-by-one, empty, zero, negative and max values, wrong defaults, missing states, wrong math, rounding and money precision, dates and time zones, encoding.
- L2 Errors and resources: swallowed or wrong errors, missing error paths, missing cleanup, leaks of files, connections, listeners and timers, partial writes, retries that are not idempotent.
- L3 Concurrency and state: races, missing await, wrong async order, shared mutable state, stale cache, re-entry, wrong init or dispose order.
- L4 Security and input: injection, missing authorization or authentication checks, unvalidated input, secrets in code or logs, path traversal, unsafe deserialization, SSRF, unsafe defaults.
- L5 Contracts and integration (one Hunter per boundary): the two sides do not agree on types, null, units, formats, names, paths, ports, env vars, error handling, versions, or schema.
- L6 Tests: tests that cannot fail, tests that assert wrong behavior, tests that check the mock and not the code, flaky tests (time, order, network, random), shared state between tests, missing cleanup, skipped tests with no reason, wrong test data.
- L7 Config and environment: wrong or missing values in an environment, defaults that are unsafe in production, keys that the code reads but no environment defines (or the reverse), wrong types or formats, committed secrets, debug mode on in production config.
- L8 CI/CD, build and scripts: steps that do not fail on error (`|| true`, missing `set -euo pipefail`), wrong triggers or branch filters, cache keys that give stale builds, unpinned third-party actions, token permissions that are too wide, secrets printed to logs, scripts that are not idempotent, wrong paths, quoting bugs, shell injection.
- L9 Infrastructure and containers: wrong ports, health checks, or probes, missing resource limits, containers that run as root, unpinned base images, services or buckets open to the public, open security groups, missing encryption, wrong env wiring, differences between environments that cause defects, missing backups for stateful data.
- L10 Database: migrations that lose data or cannot be reversed, migrations that lock large tables, wrong migration order, schema and model do not agree, missing constraints that correctness needs (unique, foreign key, not null), wrong column types (for example money as float), seeds that break constraints.
- L11 Dependencies: manifest and lock file out of sync, versions with known vulnerabilities (run the audit checker), conflicting versions, packages that the code imports but the manifest does not list, dev dependencies used at runtime, code that uses an API the installed version does not have.
- L12 Docs: documented commands, options, routes, env vars, or examples that do not match the code and make a user do the wrong thing.

## 6A. Rings — from the core outward

The hunt starts at the core of the project. Then it moves outward one ring at a time.

**Find the start point:**

1. If the user gave START, use it.
2. If not, and Claude Code runs in a subdirectory of the repo, that directory is the start point.
3. If not (Claude Code runs at the repo root), find the core:
   - Find the entry points: main files, server or app start, CLI commands, request handlers, jobs, and the public API of a library.
   - Make the import graph of first-party code. Use the import statements or the language tools.
   - The core is the code units with the main domain logic: units that the entry points reach and that many other units import. Do not select pure helpers (formatting, logging, small utilities) as core.
   - The core has at least 1 unit and at most about 20% of the code units.

**The rings:**

| Ring | Name | Units and boundaries |
| --- | --- | --- |
| 0 | Core | The code units of the start point or the core. The code ↔ code boundaries inside them. |
| 1 | Near | Code units one import step from ring 0 (callers and callees). The tests of rings 0 and 1. All boundaries that touch ring 0. |
| 2 | Code | All other code units and their tests, including other packages of the repo. All other code ↔ code boundaries. |
| 3 | Runtime | config, database, and deps units. The code ↔ config, code ↔ database, and code ↔ deps boundaries. |
| 4 | Delivery | ci, scripts, and infra units. The code ↔ ci, scripts, and infra boundaries. |
| 5 | Docs | docs units. The docs ↔ code boundaries. |

- Put each unit and each boundary in one ring only: the lowest ring that matches.
- Skip a ring that has no units.
- Write `.bughunt/rings.md`: the start point, the facts that show how you found it (entry points, import counts), and the units and boundaries of each ring.
- Do not tell a goldfish the ring or why a unit is in it.

## 7. Forbidden fixes (hacks)

Do not use any of these. A fix that contains one is rejected.

- Empty catch, catch-all, or catch-log-and-continue that hides an error
- Suppression: `@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `# type: ignore`, `# noqa`, `//nolint`, `@SuppressWarnings`, `# shellcheck disable`, `# hadolint ignore`, `# tfsec:ignore`, casts to `any` or `as unknown as`, a non-null `!` that only silences the checker
- Audit ignore entries (for example in `.npmrc`, `.trivyignore`, `osv-scanner.toml`, `audit-ci` config) that hide a vulnerability
- Delete, skip, or weaken a test, assertion, snapshot, or tolerance. Exception: the test itself asserts wrong behavior. The Reasoner must prove this, and the Fix Reviewer must agree.
- A special case for the test input or for one bad value; hard-coded values that make one case pass
- A guard at the symptom (for example `if (x == null) return`) when the bad value comes from upstream. Fix the source.
- Sleep, delay, retry, or a longer timeout that hides a race or order problem
- Disable a feature, check, validation, lint rule, or typecheck rule; lower compiler strictness; lower a coverage threshold
- Edit CI, build, or checker config to make a check pass. Edit CI only to fix a confirmed CI bug.
- `|| true`, `continue-on-error`, or `allow_failure` to hide a failing step
- Edit a migration that can already have run in another environment. Write a new migration.
- Comment out code; add dead code; add a TODO in place of a fix
- Mock or stub the broken part in production code
- Copy logic in place of a fix to the shared function
- `--no-verify` or any skip of git hooks
- A new dependency only to go around a bug, unless the Reasoner shows it is the correct fix

If a correct fix needs a decision that you cannot make, do not hack. Mark the bug BLOCKED. Write the options in the ledger. Continue with the other bugs.

## 8. The round loop

The hunt has two phases.

**Phase 1 — Rings.** Start at ring 0. Do rounds on the current ring only. When a round on that ring is clean (0 CONFIRMED findings), move to the next ring. If a ring is not clean after RING_ROUND_CAP rounds, write its open items in `.bughunt/rounds.md` and move to the next ring.

**Phase 2 — Final sweep.** After the last ring, do rounds on all rings together: all units and all boundaries. Continue until one full-sweep round is clean. This phase is necessary, because fixes in outer rings can change files in inner rings.

Each round does Steps A–G in order. After each round, write the phase, the ring, and the round count in `.bughunt/rounds.md`.

### Step A — HUNT

The round scope is the current ring in phase 1, or all rings in phase 2. Start Hunters for every unit in the round scope with the lenses for its kind (Section 6 table), and for every boundary in the round scope with L5. Use new subagents every round. Run MAX_PARALLEL at a time. Wait for all of them to finish.

A finding can point to a file outside the round scope. Process it in the same way as all other findings.

### Step B — TRIAGE (you)

1. Merge duplicates: same location and same defect.
2. Compare with the ledger. Drop a finding that matches a REJECTED, BLOCKED, or WONTFIX entry, unless it gives new evidence.
3. Drop findings below MIN_SEVERITY.
4. Give each remaining finding an ID `BH-<round>-<n>`. Add it to the ledger as NEW.

Do not drop a finding for any other reason.

### Step C — VERIFY

Start one Verifier for each NEW finding. For critical and high findings, start two Verifiers that do not see each other.

- One Verifier: its verdict is the status.
- Two Verifiers: CONFIRMED only if both confirm. If they do not agree, start a third. The majority decides.
- UNCERTAIN: start one more Verifier and tell it to prove with a test or a check. If it is still UNCERTAIN, keep that status and list it in the final report.

Use worktree isolation for Verifiers if the tool supports it.

### Step D — ROOT CAUSE

Start one Reasoner for each CONFIRMED finding. If two findings have the same root cause, fix them as one group with one ID list.

### Step E — FIX (one bug or group at a time)

1. **Regression test.** Write a test that shows the bug. Run it. It must FAIL for the correct reason. For config, CI, scripts, infra, database, or deps, use a check that fails: a validator, dry run, local build, or throwaway local database run. If no automated check is possible, write the most exact reproduction you can, and write the reason in the ledger.
2. **Characterization tests.** Write tests for the characterization cases from the Reasoner: the other correct behaviors of each function or file that you will change. Run them on the current code. They must PASS. If one fails, do not change it to pass: add it to the ledger as a NEW finding, and remove that case from this fix. For non-code files, save the current output of the validator or dry run for the parts that must not change.
3. **Fix.** Fix the root cause at the location from the Reasoner. Fix all sibling sites.
4. **Check the fix.** Run the regression test: it must PASS. Run the characterization tests: they must still PASS. For non-code files, the saved output for the parts that must not change must be the same.
5. **Coverage.** Run coverage for the changed files. Every changed executable line must be run by at least one test. If a line is not run, add a test. If the project has no coverage tool, write in the ledger the test that runs each changed line. Coverage of the changed files must not go down from the baseline.
6. **Full check.** Run build, tests, lint, typecheck, and the checkers for each file kind that the fix touched. The results must be equal to or better than the baseline. No new failures. No new warnings in changed files.
7. **Commit** on the bughunt branch: `fix(<area>): <what was wrong> [BH-ids]`.

### Step F — FIX REVIEW

Start one Fix Reviewer.

- APPROVE: mark the bug FIXED with the commit SHA.
- REJECT: rework the fix from Step E and amend your commit. Max 3 attempts. After the third REJECT, reset the bughunt branch to the commit before this fix, mark the bug BLOCKED, and write the reasons.

### Step G — ROUND REPORT

Update `.bughunt/ledger.md` and `.bughunt/rounds.md`. Then print this block in the chat. The /goal evaluator reads only the chat.

```
=== BUGHUNT ROUND <n> RESULT ===
phase: rings | final   ring: <k> <name> | all   ring rounds: <r>/<RING_ROUND_CAP>
sweep: ring | full   units: <x>/<total>   boundaries: <y>/<total>
units by kind: code <a> test <b> config <c> ci <d> scripts <e> infra <f> database <g> deps <h> docs <i>
findings: new <a> | confirmed <b> | rejected <c> | uncertain <d>
fixed: <e> (commits: <shas>)   blocked: <f>
build: exit <c>   tests: exit <c> (<pass>/<total>)   lint: exit <c>   typecheck: exit <c>
checkers: <name> exit <c>, <name> exit <c>, ...
coverage: <pct> (baseline <pct>)   changed lines not covered: <n>
clean round: YES | NO
next: ring <k+1> <name> | same ring | final sweep | complete
```

## 9. Completion

The hunt is COMPLETE when all of these are true:

1. Phase 1 went through every ring, from ring 0 outward.
2. The last round was a phase 2 full sweep with new Hunters, on all units of all rings and kinds, and all boundaries.
3. That round had 0 CONFIRMED findings.
4. Every CONFIRMED bug from all rounds is FIXED with APPROVE, or BLOCKED with a written reason.
5. Build, tests, lint, typecheck, and all available checkers exit 0. The only exception is ENV failures from the baseline, and you must list them.
6. Every tracked file is in a review unit or in the inventory skip list with a reason.

Then write `.bughunt/REPORT.md` and print:

```
=== BUGHUNT COMPLETE ===
rounds: <n>   fixed: <x>   blocked: <y>   rejected: <z>   uncertain: <u>
start point: <path>   rings done: 0–<k>   final clean round: <n>
files covered: <n>/<tracked> (skipped: <k>, reasons in inventory.md)
build/tests/lint/typecheck: exit <c>/<c>/<c>/<c>
checkers: <name> exit <c>, ...
coverage: <pct> (baseline <pct>)
blocked: <ID — one-line reason, each>
uncertain: <ID — one-line reason, each>
ENV exceptions: <list or none>
```

If ROUND_CAP rounds end before a clean final sweep, print the same block with the title `=== BUGHUNT HALTED: ROUND CAP ===`. Say which phase and ring the hunt reached, and list all open items.

## 10. Ledger entry format

```
## BH-<round>-<n> — <title>
status: NEW | CONFIRMED | REJECTED | UNCERTAIN | FIXED | BLOCKED | WONTFIX (only the user sets WONTFIX)
severity:
kind: code | test | config | ci | scripts | infra | database | deps | docs | boundary
ring: <ring of the unit or boundary that found it>
location:
defect:
trigger:
source: hunter L<n> | baseline
verify: <verdicts + short proof>
root_cause:
fix: <commit SHA or none>
regression: <test or check>
characterization: <test names>
coverage: <changed lines covered / total, or the test for each line>
review: <APPROVE / REJECT history>
notes:
```
