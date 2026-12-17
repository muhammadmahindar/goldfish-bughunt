# goldfish-bughunt

A Claude Code skill that finds bugs in a whole codebase and fixes them at the root cause.

It uses the Elephant-Goldfish method. Fresh-context subagents (the goldfish) hunt, verify, find root causes, and review fixes. They get no history, so they have no bias. The main agent (the elephant) keeps the context, sends the work, and applies the fixes. The loop continues round after round until a full sweep by new hunters finds no confirmed bug.

It is made to run with the Claude Code `/goal` command.

## How it works

| Role | Context | Job |
| --- | --- | --- |
| Elephant (main agent) | Full | Plans, sends packets, keeps the ledger, applies fixes |
| Hunter (goldfish) | Fresh | Finds defects in one unit through one lens |
| Verifier (goldfish) | Fresh | Starts from "the claim is false", proves or rejects with a test or a full trace |
| Reasoner (goldfish) | Fresh | Finds the root cause and all other places with the same flaw |
| Fix Reviewer (goldfish) | Fresh | Checks the diff for root-cause fix, hacks, and broken callers |

Each round:

1. **Hunt** — new hunters sweep every unit through 4 lenses (logic, errors and resources, concurrency, security), plus one hunter for each boundary between modules.
2. **Triage** — the elephant merges duplicates and drops findings that were rejected before.
3. **Verify** — independent verifiers confirm or reject each finding. Critical and high findings get two verifiers.
4. **Root cause** — a reasoner finds the real cause and the sibling sites.
5. **Fix** — failing regression test first, then the root-cause fix, then the full build, test, lint, and typecheck.
6. **Fix review** — a fresh reviewer approves or rejects. After 3 rejects, the bug is marked BLOCKED. It never gets a hack.
7. **Report** — a status block goes to the chat, so the `/goal` evaluator can read it.

### No context leaks

A goldfish gets only a fixed packet. It never sees earlier findings, fixes, verdicts, hints, or the round number. It must not read `.bughunt/` or run `git log`, `git diff`, `git show`, `git blame`, or `git reflog`. If Claude Code cannot start a fresh subagent, the skill stops. It does not fake the review in the main context.

### No hacky fixes

The skill rejects these fixes: empty or catch-all error handlers, suppression comments (`@ts-ignore`, `eslint-disable`, `# type: ignore`, `# noqa` and others), deleted or weakened tests, special cases for test inputs, guards at the symptom, sleeps or retries that hide races, disabled checks, commented-out code, mocks in production code, and `--no-verify`. If a correct fix needs a decision (API break, data migration, product rule), the bug is marked BLOCKED with options in the ledger.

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

1. Commit or stash your work. The skill stops if the git tree is not clean.
2. Start Claude Code in auto mode, so the loop can run without approval prompts:

   ```bash
   claude --permission-mode auto
   ```

3. Send this goal:

   ```text
   /goal Run the goldfish-bughunt skill and follow it exactly. The goal is met only when one of these is true: (1) your latest message shows the "=== BUGHUNT COMPLETE ===" block, and the transcript shows a final full-sweep round by new fresh subagents with 0 confirmed findings, every confirmed bug FIXED with an APPROVE fix review or BLOCKED with a written reason, and build, test, lint and typecheck runs after the last fix that exit 0, with no test deleted, skipped or weakened and no suppression comment added; or (2) your latest message shows the "=== BUGHUNT HALTED: ROUND CAP ===" block.
   ```

To change the defaults, add them to the goal, for example `Run the goldfish-bughunt skill with ROUND_CAP=5 SCOPE=src/ ...`.

You can also start it with `/goldfish-bughunt` and no goal. Then Claude can stop before the loop is complete.

`/goal` needs Claude Code v2.1.139 or later.

## Config

| Key | Default | Meaning |
| --- | --- | --- |
| `SCOPE` | whole repository | Paths to hunt in |
| `MAX_PARALLEL` | 6 | Subagents that run at the same time |
| `ROUND_CAP` | 8 | Stop after this many rounds if no round is clean |
| `UNIT_SIZE` | 1500–3000 lines | Source size of one review unit |
| `LENSES` | L1 L2 L3 L4 L5 | Hunt lenses to use |
| `MIN_SEVERITY` | low | Ignore findings below this level |

## Files it writes

All state is in `.bughunt/` (git-ignored through `.git/info/exclude`), so the hunt continues correctly after a context compaction or a resume.

| File | Content |
| --- | --- |
| `PROTOCOL.md` | Copy of the skill, read again after each compaction |
| `config.md` | The config values for this hunt |
| `commands.md` | Build, test, lint, and typecheck commands |
| `baseline.md` | Results before any fix |
| `units.md`, `boundaries.md` | Review units and the boundaries between them |
| `ledger.md` | Every finding, its status, proof, root cause, fix commit, and review |
| `rounds.md` | Counts for each round |
| `REPORT.md` | Final report |

Fixes go on a new branch `bughunt/<date>`, one commit per bug or root-cause group.

## Cost

Each round starts (units × 4) + boundaries hunters, plus verifiers, reasoners, and reviewers. A large codebase uses many tokens. To use fewer, lower `ROUND_CAP`, remove lenses, or set a smaller `SCOPE`.

## Credits

The method comes from Google's [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model): design with full context, review with fresh eyes. This skill applies that idea to code bug hunting and fixing. It is an independent project and is not affiliated with Google.

## License

MIT
