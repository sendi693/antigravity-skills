---
name: poteto-help
description: Guides users through antigravity-skills, poteto-mode, and picking the skill, playbook, or principle for a task.
---

# Poteto help

Answer the user's question about these skills, hand them a prompt they can send, and link the file the answer came from. For a help question, don't start the work.

A message that asks for work, such as "use poteto-mode to fix this bug", is not a help question. Read [`poteto-mode`](../poteto-mode/SKILL.md) and do the work under it.

This file maps questions to the skills and reference files in this repository. Read the file you route to before you quote it.

## Find out what they need

Infer the need from the message and the conversation. A named situation, such as "which skill reviews a PR?", goes straight to its section. If the need is still unclear, ask one multiple-choice question with `ask_question`:

- Get set up
- Start a task with `poteto-mode`
- Pick a skill for a situation
- Fix a run that went wrong
- Make these skills my own

Check the state that changes the answer, and mention it only when it does:

- No `verify-*` skill or other app harness in the project means agents have no scripted way to drive the app. Mention `create-verification-skill` when the question is about proving a change works.

## Get set up

1. Place the `skills/` directory under `.agents/skills/` in your project or `~/.gemini/config/skills/` globally (or install the plugin via `agy plugin install` / the Plugins page).
2. Start a task with `poteto-mode`, a clear goal, and a check that can pass or fail.

See [README.md](../../README.md) for the overview and [`references/prompting.md`](references/prompting.md) for prompt shaping.

These skills use Antigravity's native tools: subagent delegation via `invoke_subagent` (`Model` tiers `inherit`, `pro`, `flash`, `flash_lite`), parallel swarms via the built-in `swarm` tool, scheduling via `create_trigger` / `/schedule`, and browser automation via the `browser` subagent.

## Start a task with `poteto-mode`

`poteto-mode` matches the task to a playbook, copies the playbook's steps into `update_steps`, and runs the other skills as the steps need them. A good prompt states the goal and how to tell it's done. Read [`references/prompting.md`](references/prompting.md) before you help word one.

To spawn a subagent with the same context, use `invoke_subagent` (`TypeName: "self"`, `Workspace: "inherit"`).

## Pick a skill

| The user wants to | Skill |
|---|---|
| Do any non-trivial task with rigor | [`poteto-mode`](../poteto-mode/SKILL.md) |
| Check that the agent understood their goal and the problem before it starts | [`in-your-own-words`](../in-your-own-words/SKILL.md) |
| Get a prompt rewritten deeper, not bigger, before sending it | [`sharpen`](../sharpen/SKILL.md) |
| Learn expert terminology for what they're building and rewrite the description | [`reframe`](../reframe/SKILL.md) |
| Know how code works now, or where new code should live | [`how`](../how/SKILL.md) |
| Know why code is shaped this way, or where a number came from | [`why`](../why/SKILL.md) |
| Understand a change or subsystem, explained plainly | [`teach`](../teach/SKILL.md) |
| Catch up on their own recent work on a topic | [`recall`](../recall/SKILL.md) |
| Catch up on what changed in this chat since their last message | [`ketchup`](../ketchup/SKILL.md) |
| Know what a small diff could break outside itself | [`blast-radius`](../blast-radius/SKILL.md) |
| Settle types and module shape before code that crosses a function boundary | [`architect`](../architect/SKILL.md) |
| Get several attempts at one brief, merged into the best one | [`arena`](../arena/SKILL.md) |
| Have reviewers stress-test a diff and prove findings with real runs | [`interrogate`](../interrogate/SKILL.md) |
| Fix a bug test-first when a cheap local test exists | [`tdd`](../tdd/SKILL.md) |
| Apply TypeScript rules to `.ts` or `.tsx` work | [`typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| Strip redundant comments before review | [`no-comments`](../no-comments/SKILL.md) |
| Clean AI tells out of prose | [`unslop`](../unslop/SKILL.md) |
| Write docs, an RFC, a README, a PR description, or a commit message | [`technical-writing`](../technical-writing/SKILL.md) |
| Hear the last reply again in plain words | [`bro`](../bro/SKILL.md) |
| Give agents a scripted way to drive the app and prove behavior | [`create-verification-skill`](../create-verification-skill/SKILL.md) |
| Bring a verification skill and its feature map back in line with the app | [`maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| Vet a performance number before reporting or acting on it | [`benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| Run a large or cross-cutting change with an audit trail | [`figure-it-out`](../figure-it-out/SKILL.md) |
| Keep a decision log during a run, and review it afterward | [`show-me-your-work`](../show-me-your-work/SKILL.md) |
| Apply the 24 core engineering principles | [`engineering-principles`](../engineering-principles/SKILL.md) |
| Turn their own working habits into a personal mode skill | [`automate-me`](../automate-me/SKILL.md) |
| Turn what a finished task taught into skill edits | [`reflect`](../reflect/SKILL.md) |
| Stop agents from repeating the same mistakes in this repo | [`correct`](../correct/SKILL.md) |
| Audit agent-facing prose and encode enforceable rules in code/checks | [`no-prose`](../no-prose/SKILL.md) |
| Find their way around these skills | [`poteto-help`](SKILL.md) |

Close calls:

- `how` explains what the code does. `why` explains the reasons. `teach` runs one or both and explains the result plainly.
- `arena` gives every worker the same brief and merges the best parts. Antigravity's built-in `swarm` tool splits work across workers on the shared board.
- `interrogate` reviews the diff. `blast-radius` looks for breakage outside the diff and proves the one fact that makes the change safe.
- `recall` rebuilds context across available history. `ketchup` covers only this chat since the user's last message.
- `figure-it-out` designs one rigorous run. The Autonomous run playbook drives one task to a finish condition.
- `correct` starts from recurring agent mistakes and encodes fixes. `no-prose` audits existing docs, rules, and skills top-down.

Not in this collection (provided by Antigravity):

- Verification and UI driving use the `browser` subagent, a `verify-*` skill, or CLI.
- Scheduling uses `create_trigger` / `/schedule`, and skill authoring follows `agy-customizations`.
- Visual charts and interactive HTML previews use `generative_ui`.

## Playbooks and principles

Playbooks live inside [`poteto-mode/playbooks/`](../poteto-mode/SKILL.md#playbooks).

Antigravity's `/plan` works alongside `poteto-mode`. For work that spans phases or stacked PRs, use the [Multi-phase plan playbook](../poteto-mode/playbooks/multi-phase-plan.md).

All 24 engineering principles are indexed in [`engineering-principles`](../engineering-principles/SKILL.md).

## Fix a run that went wrong

| Symptom | Fix |
|---|---|
| A question got treated as the next step of the last task | Say "new task", or say the turn doesn't need `poteto-mode`. |
| Parallel agents overwrote each other | Partition into disjoint files/output dirs (`/tmp/...`), or use Antigravity's built-in `swarm` tool. |
| A scheduled run moved but finished nothing | `create_trigger` (or `/schedule`) needs a check that can pass or fail, not a duration. |
| The reply claims success from a green build | Ask for the real command, flow, stored value, or output (`prove-it-works` in `engineering-principles`). |

For a run that drifts, [`references/prompting.md`](references/prompting.md) has one-line steers.

## Make these skills my own

- [`automate-me`](../automate-me/SKILL.md) drafts a personal mode skill from the user's preferences.
- [`reflect`](../reflect/SKILL.md) turns session lessons into skill edits the user approves.
- Fix a misbehaving skill in its own PR, not inside the feature work where it went wrong.

## Reply

Lead with the answer. Give at most one example prompt in a code block, adapted from [`references/recipes.md`](references/recipes.md) when one fits, then the link to that file. Keep it short unless the user asked for the whole map.
