# goldfish-bughunt

A Claude Code skill that finds bugs in a whole repository and fixes them at the root cause.

It checks every file that the project owns: code, tests, config, CI/CD, scripts, infrastructure, database migrations, dependencies, and docs.

It uses the Elephant-Goldfish method. Fresh-context subagents (the goldfish) hunt, verify, find root causes, and review fixes. They get no history, so they have no bias. The main agent (the elephant) keeps the context, sends the work, and applies the fixes. The loop continues round after round until a full sweep by new hunters finds no confirmed bug.

It is made to run with the Claude Code `/goal` command.

## How it works

| Role | Context | Job |
| --- | --- | --- |
| Elephant (main agent) | Full | Plans, sends packets, keeps the ledger, applies fixes |
| Hunter (goldfish) | Fresh | Finds defects in one unit through one lens |
| Verifier (goldfish) | Fresh | Starts from "the claim is false", proves or rejects with a test, a check, or a full trace |
| Reasoner (goldfish) | Fresh | Finds the root cause, all other places with the same flaw, and the behaviors that must not change |
| Fix Reviewer (goldfish) | Fresh | Checks the diff for root-cause fix, hacks, test coverage, and broken callers |

Each round:

1. **Hunt** — new hunters sweep every unit with the lenses for its file kind, plus one hunter for each boundary (code ↔ code, config, database, CI/infra, dependencies, docs).
2. **Triage** — the elephant merges duplicates and drops findings that were rejected before.
3. **Verify** — independent verifiers confirm or reject each finding. Critical and high findings get two verifiers. Only confirmed bugs go on to a fix.
4. **Root cause** — a reasoner finds the real cause, the sibling sites, and the behaviors that must stay the same.
5. **Fix** — see below.
6. **Fix review** — a fresh reviewer approves or rejects. After 3 rejects, the bug is marked BLOCKED. It never gets a hack.
7. **Report** — a status block goes to the chat, so the `/goal` evaluator can read it.

### What it checks

| File kind | Lenses |
| --- | --- |
| Code | Logic and edge cases · Errors and resources · Concurrency and state · Security and input |
| Tests | Tests that cannot fail, assert wrong behavior, test the mock, or are flaky |
| Config | Missing or wrong values per environment, unsafe defaults, committed secrets |
| CI/CD and scripts | Steps that do not fail on error, stale caches, unpinned actions, wide permissions, shell bugs |
| Infrastructure | Ports, health checks, limits, root containers, public exposure, environment drift |
| Database | Data-losing or irreversible migrations, schema vs model mismatch, missing constraints |
| Dependencies | Lock drift, known vulnerabilities, missing or conflicting packages |
| Docs | Commands, options, routes, and env vars that do not match the code |
| Boundaries | The two sides disagree on types, names, paths, ports, env vars, versions, or schema |

Only vendored third-party code, generated files, build output, and binary files are skipped. Each skipped file is listed with a reason in `.bughunt/inventory.md`.

### How a fix is made safe

1. **Regression test first** — a test (or a failing validator, dry run, or local build for non-code files) that shows the bug. It must fail before the fix.
2. **Characterization tests** — tests that lock in the other correct behaviors of each function or file that the fix will change. They must pass before and after the fix.
3. **Root-cause fix** — at the source, and at every other place with the same flaw.
4. **Changed-line coverage** — every changed line must be run by at least one test. Coverage of the changed files must not go down.
5. **Full check** — build, tests, lint, typecheck, and the checkers for each touched file kind must be equal to or better than before the hunt.
6. **Fresh review** — the reviewer reverts the fix in its own worktree, checks that the regression test fails and the characterization tests pass, then checks the fix again.
7. **Next round** — new hunters sweep everything again, including the fixed files.

### No context leaks

A goldfish gets only a fixed packet. It never sees earlier findings, fixes, verdicts, hints, or the round number. It must not read `.bughunt/` or run `git log`, `git diff`, `git show`, `git blame`, or `git reflog`. If Claude Code cannot start a fresh subagent, the skill stops. It does not fake the review in the main context.

### No hacky fixes

The skill rejects these fixes: empty or catch-all error handlers, suppression comments (`@ts-ignore`, `eslint-disable`, `# type: ignore`, `# noqa`, `# shellcheck disable` and others), audit ignore entries, deleted or weakened tests, lower coverage thresholds, special cases for test inputs, guards at the symptom, sleeps or retries that hide races, `|| true` or `continue-on-error` on failing steps, edits to migrations that already ran, disabled checks, commented-out code, mocks in production code, and `--no-verify`. If a correct fix needs a decision (API break, data migration, product rule), the bug is marked BLOCKED with options in the ledger.

### It never touches real systems

No deploy, publish, release, or push. No `terraform apply`, `kubectl apply`, `helm install`, or migrations on a real database. No CI triggers. It checks with local builds, validators, plans, dry runs, and throwaway local databases only.

## Install

With the [skills CLI](https://skills.sh), in your project:

```bash
npx skills add muhammadmahindar/goldfish-bughunt --skill goldfish-bughunt --agent claude-code
```

Or by hand, for all your projects:

```bash
git clone https://github.com/muhammadmahindar/goldfish-bughunt.git
mkdir -p ~/.claude/skills
cp -r goldfish-bughunt/skills/goldfish-bughunt ~/.claude/skills/
```

For one project only, copy the folder to `.claude/skills/` in that project.

## Use

### 1. Prepare the project

- Use Claude Code v2.1.139 or later. `/goal` needs it.
- Commit or stash your work. The skill stops if the git tree is not clean.
- Make sure the tests can run on your machine (for example, a local database). If they cannot run, the skill can verify only by reading the code.
- Optional: install the checkers for your stack (for example `actionlint`, `shellcheck`, `hadolint`, `tflint`, `pip-audit`). The skill uses the ones it finds and writes "not available" for the others.

### 2. Start the hunt

Start Claude Code in auto mode, so the loop can run without approval prompts:

```bash
cd your-project
claude --permission-mode auto
```

Then send this goal:

```text
/goal Run the goldfish-bughunt skill and follow it exactly. The goal is met only when one of these is true: (1) your latest message shows the "=== BUGHUNT COMPLETE ===" block, and the transcript shows a final full-sweep round by new fresh subagents over all file kinds with 0 confirmed findings, every confirmed bug FIXED with an APPROVE fix review or BLOCKED with a written reason, every changed line covered by a test, and build, test, lint, typecheck and checker runs after the last fix that exit 0, with no test deleted, skipped or weakened and no suppression comment added; or (2) your latest message shows the "=== BUGHUNT HALTED: ROUND CAP ===" block.
```

To change the defaults, put them after the skill name, for example `/goal Run the goldfish-bughunt skill with ROUND_CAP=4 SCOPE=src/ and follow it exactly. ...`

You can also start it with `/goldfish-bughunt` and no goal. Then Claude can stop before the loop is complete.

### First run

Start with a small `SCOPE` and `ROUND_CAP=2`. Then you can see how many tokens one round uses before you run it on the whole repository.

### 3. While it runs

- After each round, Claude prints a `=== BUGHUNT ROUND <n> RESULT ===` block.
- Type `/goal` to see the status, the turn count, and the token use.
- Press `Ctrl+O` to see why the goal is not met yet.
- Type `/goal clear` to stop the hunt.
- If the session stops, run `claude --continue`. The goal comes back, and the skill continues from `.bughunt/ledger.md`.

### 4. When it ends

- Read `.bughunt/REPORT.md`. The BLOCKED and UNCERTAIN items need your decision.
- Examine the `bughunt/<date>` branch. It has one commit for each bug or root-cause group.
- Merge the branch yourself. The skill does not merge it.

## Config

| Key | Default | Meaning |
| --- | --- | --- |
| `SCOPE` | whole repository | Paths to hunt in |
| `MAX_PARALLEL` | 6 | Subagents that run at the same time |
| `ROUND_CAP` | 8 | Stop after this many rounds if no round is clean |
| `UNIT_SIZE` | 1500–3000 lines | Size of one review unit |
| `LENSES` | L1–L12 | Hunt lenses to use |
| `MIN_SEVERITY` | low | Ignore findings below this level |
| `COVERAGE` | required | Every changed line must be run by a test |

## Files it writes

All state is in `.bughunt/` (git-ignored through `.git/info/exclude`), so the hunt continues correctly after a context compaction or a resume.

| File | Content |
| --- | --- |
| `PROTOCOL.md` | Copy of the skill, read again after each compaction |
| `config.md` | The config values for this hunt |
| `commands.md` | Build, test, lint, typecheck, coverage, and checker commands |
| `baseline.md` | Results before any fix |
| `inventory.md` | Every tracked file, its kind, or why it is skipped |
| `units.md`, `boundaries.md` | Review units and the boundaries between them |
| `ledger.md` | Every finding, its status, proof, root cause, fix commit, tests, coverage, and review |
| `rounds.md` | Counts for each round |
| `REPORT.md` | Final report |

Fixes go on a new branch `bughunt/<date>`, one commit per bug or root-cause group.

## Limits

- The review is done by AI, so it is not a guarantee. Examine the branch before you merge it.
- Tests find only what they cover. The characterization tests and the changed-line coverage rule close most of this gap, but not all of it.
- Some checks need tools or services on your machine. If they are missing, the skill verifies by reading the files.

## Cost

Each round starts 4 hunters for each code unit, 1 for each other unit, and 1 for each boundary, plus verifiers, reasoners, and reviewers. A large repository uses many tokens. To use fewer, lower `ROUND_CAP`, remove lenses, or set a smaller `SCOPE`.

## Credits

The method comes from Google's [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model): design with full context, review with fresh eyes. This skill applies that idea to bug hunting and fixing across a whole repository. It is an independent project and is not affiliated with Google.

## License

MIT
