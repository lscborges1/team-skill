<div align="center">

<img src="assets/hero.svg" alt="/team. One command. Four models. One reviewed branch." width="100%" />

A [Claude Code](https://claude.com/claude-code) skill that turns a task into a multi-model team run inside [T3 Code](https://t3.codes): a Lead writes the spec, Builders work in parallel worktrees, a Playtester tries to break the result, and a Copywriter updates the docs. You approve the spec and you do the merge.

![License: MIT](https://img.shields.io/badge/license-MIT-4f46e5)
![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757)
![Runs on T3 Code](https://img.shields.io/badge/runs%20on-T3%20Code-0f172a)

</div>

```text
/team add CSV export to the invoices page
```

> [!TIP]
> **No T3 Code? Get the edition that only needs Claude Code.** Every requirement gets an ID and a yes-or-no check, and a fresh agent reviews the build against them. In our test we broke 4 requirements on purpose, removed the tests that covered them, and the suite still passed 20 of 20. The review found all 4, in 3 runs out of 3.
> [Spec-Driven AI Dev Team on Agensi](https://agensi.io/skills/spec-driven-ai-dev-team-for-claude-code) (paid, $15). The version in this repository stays free under MIT.

## How it works

<img src="assets/flow-run.svg" alt="Swimlane flowchart of a /team run in seven steps: grill, launch, spec, build, review, docs, report. You approve the spec and you merge." width="100%" />

1. **Grill.** `/team` interviews you until three things are agreed: the task in one sentence, an acceptance test the Lead can check, and the decisions taken along the way. Pass an agents.chat task id instead of a description and the task body supplies them.
2. **Launch.** It opens a new T3 Code thread titled `Lead: <task>` and hands you the link.
3. **Spec.** The Lead reads the codebase, writes `SPEC.md` (goal, files touched, risks, test plan) and stops for your approval.
4. **Build.** The Lead splits the work into slices that touch different files, starts one Builder per slice in its own worktree, and keeps the hardest slice. Each Builder commits on its own branch, and the Lead merges those into a run branch (`feat/<task>`).
5. **Review.** The Playtester gets the run branch and its combined diff, and reports bugs without fixing any. The Lead fixes them, for three rounds at most.
6. **Docs.** The Copywriter updates docs, README, changelog and the UI strings its brief names.
7. **Report.** The Lead reports slices, owners, test results and open risks. Merging the run branch is yours.

## The team

| Role       | Model         | Job                                                         |
| ---------- | ------------- | ----------------------------------------------------------- |
| Lead       | Fable 5.2     | Writes `SPEC.md`, splits the work, takes the hardest slice. |
| Builder    | Opus 5.6      | One slice each, one worktree each.                          |
| Playtester | GPT-6.3 Astra | Read-only. Reports bugs, never fixes them.                  |
| Copywriter | Gemini 4 Neon | Docs, README, changelog and the UI strings its brief names. |
| Dispatcher | agents.chat   | Optional. Files tasks. Never merges, never deploys.         |

A child agent sees its brief and nothing else, so every handoff uses one format:

<img src="assets/flow-handoff.svg" alt="Flowchart of a handoff: the Lead writes a BRIEF, the child works in its own worktree until the DONE WHEN check passes, then sends the RETURN report back." width="100%" />

```text
BRIEF FOR: @<model>
ROLE:      <lead | builder | playtester | copywriter>
GOAL:      <the outcome in one sentence>
CONTEXT:   <files, decisions made, link to SPEC.md>
DONE WHEN: <a test passes, a command returns 0, a checklist is true>
DO NOT:    <files to leave alone, commands never to run>
RETURN:    <exactly what to report back>
```

[`TEAM.md`](TEAM.md) is the charter: roles, models, rules and a ready prompt for each role. [`SKILL.md`](SKILL.md) only launches the Lead.

## Guardrails

> [!WARNING]
> Every role runs in T3 Code's **Full access** mode, so no agent stops to ask you to approve a command. The limits below are written into the prompts. Nothing sandboxes them. Read `TEAM.md` before your first run, and start with a repository where a mistake is cheap.

- **Never write to production.** No deploy, no push or merge to a production branch, no command against a production database, server or API.
- **Never delete.** No deleting files the task didn't create, branches, data or records.
- **Never merge into main, deploy or force-push.** The Lead only merges the children's branches into the run branch. The rest is yours.
- **Ask first** before touching `.env*`, database migrations, CI or deploy configuration.
- **One writer per checkout.** Parallel slices touch different files, each in its own worktree.
- **Bounded delegation.** Approving `SPEC.md` approves one Builder per slice, up to three review rounds and one Copywriter. Anything else needs you first: work outside the spec, a fourth review round, a child starting a child of its own.

## Requirements

- **T3 Code** with its MCP tools available to the agent (`t3_thread_launch`, `delegate_task`, `orchestrator_capabilities`).
- **Three providers signed in** in T3 Code: Claude, Codex and Antigravity. Missing one? Change the model for that role (see [Make it yours](#make-it-yours)).
- **A skill named `grilling`** that interviews you one question at a time until you both agree on the plan. `/team` runs it on every free-text task.
- **A git repository** for the Lead to work in.

## Install

```bash
git clone https://github.com/lscborges1/team-skill ~/.claude/skills/team
ln -s ~/.claude/skills/team/TEAM.md ~/.claude/TEAM.md
```

The role prompts point at `~/.claude/TEAM.md`, which is what the symlink is for.

Then tell every provider where the charter lives. Add this line to each global instructions file you use (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`):

```markdown
When a task arrives as a `BRIEF` or names a team role (lead, builder, playtester, copywriter), read `~/.claude/TEAM.md` first: it holds the roles, the handoff format and the limits on delegation.
```

<details>
<summary>With skillshare</summary>

```bash
skillshare install lscborges1/team-skill --name team
skillshare sync
ln -s ~/.config/skillshare/skills/team/TEAM.md ~/.claude/TEAM.md
```

</details>

## Usage

From a T3 Code thread inside a git repository:

```text
/team <task description>
/team <agents.chat task id>
```

`/team` replies with the link to the Lead thread. Open it, read `SPEC.md` when the Lead stops, and approve or push back there. The rest of the run happens in that thread.

Prefer to start by hand? `TEAM.md` has the Lead prompt ready to paste into a new thread.

## More than one machine

<img src="assets/flow-machines.svg" alt="Flowchart of placement: the Lead reads the load of three machines, skips the busy one and sends the child to the free machine with the most memory." width="100%" />

If T3 Code is linked to several of your machines, the Lead spreads the children across them. Before each batch it reads every machine's load and sends each child to the machine with the most free memory that has the child's provider, the same repository, and what the brief's check needs. A slice whose check depends on something local (a `.env`, a running database, a signed-in CLI) stays on the Lead's machine. The rules are in the Machines section of `TEAM.md`.

## Make it yours

Everything lives in `TEAM.md`:

- **Models.** Edit the Roles table and the handle map below it (`@opus`, `@astra`, `@neon` to provider and model id). The Lead's model is also set in `SKILL.md`, step 3.
- **Limits.** The Rules section holds the review rounds, what a spec approval covers and the files nobody touches without asking.
- **Role prompts.** The Playtester's checklist and the Copywriter's tone are plain text. Adjust them to your product.

Your repository's own `AGENTS.md` or `CLAUDE.md` still holds the engineering rules. Where it disagrees with `TEAM.md`, the repository wins.

## License

[MIT](LICENSE)
