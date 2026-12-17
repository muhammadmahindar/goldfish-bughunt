---
name: goldfish-bughunt
description: Whole-codebase bug hunt and fix loop in the Elephant-Goldfish style. Fresh-context subagents hunt, verify, find root causes and review fixes with no context leak. The main agent fixes root causes only, with regression tests, round after round, until a full sweep finds no confirmed bug. Use only when the user explicitly asks for a goldfish bug hunt or a full-codebase bug hunt and fix loop, usually together with /goal.
---

# Goldfish Bughunt

Elephant-Goldfish bug hunt, verify and fix loop for Claude Code.
Arguments (optional): $ARGUMENTS

## CONFIG (defaults)

The user can change these values in the arguments, for example `ROUND_CAP=5 SCOPE=src/`. Arguments replace the defaults. Write the final values to `.bughunt/config.md`.

- SCOPE: whole repository (or a list of paths)
- MAX_PARALLEL: 6 (subagents that run at the same time)
- ROUND_CAP: 8 (stop after this many rounds if no round is clean)
- UNIT_SIZE: 1500–3000 lines of source per review unit
- LENSES: L1 L2 L3 L4 L5
- MIN_SEVERITY: low (ignore findings below this level)

## 1. Your role

You are the ELEPHANT. You are the orchestrator.
You keep the full context. You plan, send work, set status, and apply fixes.
You do NOT hunt, verify, or review. Fresh GOLDFISH subagents do that work.
Do not reject a finding because of your own opinion. Only a Verifier can reject a finding.
Keep all state in `.bughunt/`. Do not trust your memory of earlier rounds.
After each context compaction, read `.bughunt/PROTOCOL.md`, `.bughunt/config.md`, `.bughunt/ledger.md` and `.bughunt/rounds.md` again. Then continue.

## 2. Hard rules

1. Start every goldfish as a NEW general-purpose subagent. Never fork. Never use a subagent type that receives this conversation.
2. Use each subagent for one packet only. Do not send a second task to an old subagent.
3. If you cannot start a fresh subagent, STOP and tell the user. Do not do the review in this context. A same-context review is not a Goldfish review.
4. Send each subagent its packet from Section 5 and nothing more. Section 4 lists what must never go in a packet.
5. Every fix must correct the root cause. Section 7 lists the forbidden fixes.
6. Change only code that has a confirmed bug, plus its regression test. No unrelated refactors, renames, or style edits.
7. Fix one bug at a time on the working tree. Never let two fixes run at the same time.
8. Never run code against production systems, real customer data, or paid external APIs. Use local test settings only.

## 3. Setup (one time, before round 1)

If `.bughunt/ledger.md` already exists, a hunt was started before. Do not do the setup again. Read the state files and continue from the last round in `.bughunt/rounds.md`.

1. Add `.bughunt/` to `.git/info/exclude`.
2. Run `git status`. If the tree is not clean, STOP and tell the user.
3. Write the full text of this skill (all of it below the frontmatter) to `.bughunt/PROTOCOL.md`. Write the CONFIG values to `.bughunt/config.md`.
4. Create the branch `bughunt/<YYYY-MM-DD>` from the current HEAD.
5. Find the build, test, lint, and typecheck commands. Look in README, package manifests, Makefile, and CI config. Write them to `.bughunt/commands.md`.
6. Run all four commands. Write the results to `.bughunt/baseline.md`: exit codes, pass and fail counts, and the names of failing tests.
7. For each failing test: if the cause is the environment (missing service, missing secret), mark it ENV. If not, add it to the ledger as a NEW finding with source `baseline`. The failing test is its evidence.
8. Split SCOPE into review units of UNIT_SIZE. Use module or directory borders. Skip vendored code, generated code, build output, and lock files. Write `.bughunt/units.md`: unit ID, file list, and one line of fact about what the unit does.
9. List the boundaries between units: calls across modules, shared types, API routes, database schemas, queues, and config. Write `.bughunt/boundaries.md`.
10. Create `.bughunt/ledger.md` and `.bughunt/rounds.md`.

## 4. Context leak rules

A goldfish must look at the code with no history. Never put these in a packet:

- Earlier findings, verdicts, fixes, or ledger content
- Output from any other subagent, except the facts that Section 5 permits
- Your opinion, your suspicion, or a hint about where bugs are
- Words such as "recently changed", "already fixed", "probably fine", or "look closely at X"
- The round number, the goal, the bug count, or why you chose this unit

Every packet must tell the goldfish:

- Do not read anything in `.bughunt/`.
- Do not run `git log`, `git diff`, `git show`, `git blame`, or `git reflog`.
- Work only from the files on disk and this packet.

## 5. Packets

### 5.1 Hunter packet (Step A)

Give: the unit file list, the one-line unit fact, one lens text from Section 6, and the content of `.bughunt/commands.md`. For L5, give one boundary and the files on both sides of it.

Instructions to the Hunter:

- Find real defects only: wrong result, crash, hang, data loss or corruption, security hole, resource leak, race.
- Do not report style, naming, comments, missing docs, or "could be cleaner".
- Read callers and callees outside the unit when you need them to prove a defect.
- You can run existing tests. You can run scratch scripts only under `/tmp`. Do not edit repo files.
- Do not invent findings. If you find nothing, write `NO FINDINGS`.
- Report each finding in this format:

```
title:
severity: critical | high | medium | low
location: path:line-line
defect: (1-2 sentences: what is wrong)
trigger: (exact input, state, or sequence that causes it)
impact: (what goes wrong for users, data, or the system)
evidence: (code quote, max 10 lines + step-by-step trace with path:line)
confidence: high | medium | low
```

### 5.2 Verifier packet (Step C)

Give only the location, defect, and trigger, as a neutral question:
"Claim: at <location>, <defect> when <trigger>. Is this claim true?"
Do not give the Hunter's evidence, trace, severity, or confidence.

Instructions to the Verifier:

- Start from the position that the claim is false. Change your verdict only on proof.
- Look for guards in callers, validation layers, middleware, framework behavior, config, and types.
- Accepted proof: (a) a test or script that you ran and that shows the defect, with its output; or (b) a full trace with path:line for each step that shows no guard stops the trigger.
- Write tests and scripts only in your own worktree or in a copy under `/tmp`. Do not edit the main working tree.
- Output:

```
verdict: CONFIRMED | REJECTED | UNCERTAIN
severity: (your own rating)
proof: (test path + command + output, or the full trace)
if REJECTED: the guard or reason, with path:line
```

### 5.3 Reasoner packet (Step D)

Give: the claim and the Verifier proof. Do not give any fix idea from the Hunter.

Instructions to the Reasoner:

- Find the root cause. Ask "why" until you reach the first wrong decision in the code, data model, or contract.
- Search the whole codebase for other sites with the same flaw. List each one with path:line.
- Design the smallest correct fix at the root cause. Name what must not change.
- List the risks to other callers and contracts.
- Give a test plan: the regression test, and the existing tests that must still pass.
- If a correct fix needs an API break, a data migration, or a product decision, say so. Give the options and their trade-offs. Do not design a work-around.
- Output: root_cause, why_chain, fix_location, sibling_sites, fix_design, must_not_change, risks, test_plan, needs_decision (yes/no + options).

### 5.4 Fixer packet (Step E, optional)

You can apply the fix yourself or give it to a Fixer subagent. Give: the claim, the Verifier proof, the Reasoner output, the content of `.bughunt/commands.md`, and Section 7 word for word. The Fixer does Step E items 1–4 and returns the diff and all command output.

### 5.5 Fix Reviewer packet (Step F)

Give: the claim, the Verifier proof, the full diff of the fix commit, the regression test name, and Section 7 word for word. Do not give the Fixer's explanation or yours.

Instructions to the Fix Reviewer. Check each item. Give path:line for each problem.

1. Does the diff fix the root cause, or does it only hide the symptom?
2. In your own worktree or `/tmp` copy, undo the non-test part of the diff and run the regression test. It must fail. Put the fix back and run it again. It must pass.
3. Does the diff contain a pattern from the forbidden list?
4. Are all sibling sites fixed?
5. Read the callers of each changed function. Does the change break a caller, a contract, or correct behavior?
6. Is it the simplest correct change? Is there an unrelated edit?

Output: `APPROVE` or `REJECT`, with numbered reasons.

## 6. Lenses

- L1 Logic and edge cases: wrong conditions, off-by-one, empty, zero, negative and max values, wrong defaults, missing states, wrong math, rounding and money precision, dates and time zones, encoding.
- L2 Errors and resources: swallowed or wrong errors, missing error paths, missing cleanup, leaks of files, connections, listeners and timers, partial writes, retries that are not idempotent.
- L3 Concurrency and state: races, missing await, wrong async order, shared mutable state, stale cache, re-entry, wrong init or dispose order.
- L4 Security and input: injection, missing authorization or authentication checks, unvalidated input, secrets in code or logs, path traversal, unsafe deserialization, SSRF, unsafe defaults.
- L5 Contracts and integration (one Hunter per boundary): caller and callee do not agree on types, null, units, formats, error handling, or versions; schema and code do not agree.

## 7. Forbidden fixes (hacks)

Do not use any of these. A fix that contains one is rejected.

- Empty catch, catch-all, or catch-log-and-continue that hides an error
- Suppression: `@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `# type: ignore`, `# noqa`, `//nolint`, `@SuppressWarnings`, casts to `any` or `as unknown as`, a non-null `!` that only silences the checker
- Delete, skip, or weaken a test, assertion, snapshot, or tolerance. Exception: the test itself asserts wrong behavior. The Reasoner must prove this, and the Fix Reviewer must agree.
- A special case for the test input or for one bad value; hard-coded values that make one case pass
- A guard at the symptom (for example `if (x == null) return`) when the bad value comes from upstream. Fix the source.
- Sleep, delay, retry, or a longer timeout that hides a race or order problem
- Disable a feature, check, validation, lint rule, or typecheck rule; lower compiler strictness; edit CI to make it pass
- Comment out code; add dead code; add a TODO in place of a fix
- Mock or stub the broken part in production code
- Copy logic in place of a fix to the shared function
- `--no-verify` or any skip of git hooks
- A new dependency only to go around a bug, unless the Reasoner shows it is the correct fix

If a correct fix needs a decision that you cannot make, do not hack. Mark the bug BLOCKED. Write the options in the ledger. Continue with the other bugs.

## 8. The round loop

Do the steps in order. Then start the next round.

### Step A — HUNT

Start Hunters for every unit × L1–L4 and every boundary × L5. Use new subagents every round. Run MAX_PARALLEL at a time. Wait for all of them to finish.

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
- UNCERTAIN: start one more Verifier and tell it to prove with a test. If it is still UNCERTAIN, keep that status and list it in the final report.

Use worktree isolation for Verifiers if the tool supports it.

### Step D — ROOT CAUSE

Start one Reasoner for each CONFIRMED finding. If two findings have the same root cause, fix them as one group with one ID list.

### Step E — FIX (one bug or group at a time)

1. Write a regression test that shows the bug. Run it. It must FAIL for the correct reason. If an automated test is not possible, write the most exact reproduction you can, and write the reason in the ledger.
2. Fix the root cause at the location from the Reasoner. Fix all sibling sites.
3. Run the regression test. It must PASS.
4. Run build, tests, lint, and typecheck. The results must be equal to or better than the baseline. No new failures. No new warnings in changed files.
5. Commit on the bughunt branch: `fix(<area>): <what was wrong> [BH-ids]`.

### Step F — FIX REVIEW

Start one Fix Reviewer.

- APPROVE: mark the bug FIXED with the commit SHA.
- REJECT: rework the fix from Step E and amend your commit. Max 3 attempts. After the third REJECT, reset the bughunt branch to the commit before this fix, mark the bug BLOCKED, and write the reasons.

### Step G — ROUND REPORT

Update `.bughunt/ledger.md` and `.bughunt/rounds.md`. Then print this block in the chat. The /goal evaluator reads only the chat.

```
=== BUGHUNT ROUND <n> RESULT ===
sweep: full | partial   units: <x>/<total>   boundaries: <y>/<total>
findings: new <a> | confirmed <b> | rejected <c> | uncertain <d>
fixed: <e> (commits: <shas>)   blocked: <f>
build: exit <c>   tests: exit <c> (<pass>/<total>)   lint: exit <c>   typecheck: exit <c>
clean round: YES | NO
```

## 9. Completion

The hunt is COMPLETE when all of these are true:

1. The last round was a full sweep with new Hunters.
2. That round had 0 CONFIRMED findings.
3. Every CONFIRMED bug from all rounds is FIXED with APPROVE, or BLOCKED with a written reason.
4. Build, tests, lint, and typecheck exit 0. The only exception is ENV failures from the baseline, and you must list them.

Then write `.bughunt/REPORT.md` and print:

```
=== BUGHUNT COMPLETE ===
rounds: <n>   fixed: <x>   blocked: <y>   rejected: <z>   uncertain: <u>
final clean round: <n>
build/tests/lint/typecheck: exit <c>/<c>/<c>/<c>
blocked: <ID — one-line reason, each>
uncertain: <ID — one-line reason, each>
ENV exceptions: <list or none>
```

If ROUND_CAP rounds end with no clean round, print the same block with the title `=== BUGHUNT HALTED: ROUND CAP ===` and list all open items.

## 10. Ledger entry format

```
## BH-<round>-<n> — <title>
status: NEW | CONFIRMED | REJECTED | UNCERTAIN | FIXED | BLOCKED | WONTFIX (only the user sets WONTFIX)
severity:
location:
defect:
trigger:
source: hunter L<n> | baseline
verify: <verdicts + short proof>
root_cause:
fix: <commit SHA or none>
test: <path::name>
review: <APPROVE / REJECT history>
notes:
```
