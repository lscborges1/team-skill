---
name: team
description: >-
  Start the multi-model team from the TEAM.md beside this skill by opening a Lead thread (Fable 5.2, effort High, Full access). Usage: /team <agents.chat task id | task description>
disable-model-invocation: true
---

`TEAM.md`, in this skill's folder next to this file, is the single source of truth for roles, models and the Lead prompt. Read it first; this skill only launches the Lead.

1. **Inputs.** The argument is an agents.chat task id or a free description.
   - **Task id:** fetch the task. Its body supplies the task and its acceptance criteria. When it has no acceptance criteria, grill it as below.
   - **Description:** run the `grilling` skill on it, in this thread, before anything is launched. Done when the user confirms shared understanding of three things: the task in one sentence, an acceptance test the Lead can check, and the decisions taken along the way.
2. **Workspace.** The Lead needs a git repository. If this thread sits in one, the new thread inherits it (omit `projectId`). Otherwise list projects with `t3_project_list` and ask which one, recommending the most likely match.
3. **Launch.** Call `t3_thread_launch` with:
   - `title`: `Lead: <task, under 50 chars>`
   - `modelSelection`: provider `claudeAgent`, model `claude-fable-5-2`, options `[{"id":"effort","value":"high"}]`
   - `runtimeMode`: `full-access`. Every child the Lead starts runs in Full access too (see TEAM.md), so nobody gets approval prompts.
   - `message`: the Lead prompt block from TEAM.md, copied verbatim, with `<feature>` replaced by the task, `<how I will know it works>` by the acceptance test, and `~/.claude/TEAM.md` by this TEAM.md's absolute path. Below the `Acceptance test:` line add `Decisions:` with the grilling's decisions, one per line, and `Source:` with the agents.chat task id when there is one.
4. **Hand back.** Reply with the thread's `link` and one line: the Lead will stop for SPEC.md approval in that thread. Done when the link is in the reply; the run continues there.

If the launch rejects the model or mode, report the error as is. The Lead's model and mode are fixed by TEAM.md.
