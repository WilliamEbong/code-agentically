# Code Agentically

A skill for [Claude Code](https://code.claude.com/docs). It makes Claude the manager of a coding project. Claude plans the work, gives each part to a worker agent, has an independent reviewer check the result, and adds a check for each error it finds.

```
/code-agentically Add team accounts: invite by email, roles, and a members page.
```

## The problem

One AI agent can do a small task well. A large task is different.

- One agent does all the parts in sequence. It is slow, and its memory fills.
- The agent that writes the code also decides that the code is good.
- The same error comes back in the next task, because nothing stops it.
- If you start many agents with no plan, they do the same work twice and use many tokens.

## What this skill does

Code Agentically is one file of instructions. It tells Claude how to manage a project.

- **Claude owns the project.** It makes the decisions and records each one. It asks you one time, at the start, to approve the plan.
- **Claude looks at its tools first.** Before it plans, it reads the skills, models and tools that your session has. The plan says which ones each part uses.
- **Workers build the parts.** Each worker gets a complete brief: the goal, the files it owns, the limits, and the checks. Two workers never change the same file at the same time.
- **The correct model does each job.** The strong model does design, difficult work and review. A cheaper model does searches, simple edits and test runs.
- **One part goes first.** Claude completes one part fully before it starts the others. An error in the plan shows early, when it costs little.
- **Nothing is done without proof.** A worker must show test output, a screenshot or a command result. Claude examines the changes itself.
- **A second reviewer checks the work.** A different model, or an agent with no earlier context, reviews each part and then the full result.
- **Each error becomes a check.** If an error can occur again, Claude adds a type, a lint rule or a test that prevents it. A written rule is the last option. The review repeats until it finds no important problem, or three times at most.
- **Claude does not forget.** It keeps a plan, a log and a handoff note in your project. After a long session it reads them and continues.
- **Claude does not build too much.** It reuses existing code and writes the smallest solution that works. It stops when the checks pass.

## Which skill do you need?

| Your task | Use |
|---|---|
| A small change | No skill. Ask Claude. |
| One task that you want done while you are away | [build-continuously](https://github.com/WilliamEbong/build-continuously) |
| A large task with two or more separate parts | Code Agentically |

Code Agentically makes this decision at the start of each run. If your task is small, it does not start workers.

## What a run looks like

1. You type `/code-agentically` and your task.
2. Claude reads its skills and tools. It writes `PLAN.md` and shows you the plan.
3. You answer "go".
4. Claude starts one worker. It examines the result and corrects the brief.
5. Claude starts the other workers, two or three at a time.
6. The reviewer examines all the work. Claude corrects the confirmed problems and adds checks.
7. Claude gives you a report: what it built, the proof for each part, the decisions you can change, and what is not done.

## Safety limits

After you approve the plan, Claude stops and asks you in these four conditions only:

- The task needs a password, an account, a payment or a paid service that you did not supply.
- The task needs an action that you cannot undo or that other persons can see: push, deploy, publish, send, delete data outside the project, change system or security settings, or spend money.
- A requirement is unclear, an incorrect guess loses most of the work, and no choice is easy to undo.
- Claude found the cause of a problem and tried three different solutions. All three failed.

In a git project, Claude works on a branch that is not the main branch. It makes a local commit each time the checks pass. It does not push, merge or deploy.

## Install

You need [Claude Code](https://code.claude.com/docs). [git](https://git-scm.com/downloads) makes the install one command, but you can install without it.

**Mac or Linux.** Open a terminal and run:

```bash
git clone https://github.com/WilliamEbong/code-agentically ~/.claude/skills/code-agentically
```

**Windows.** Open PowerShell and run:

```powershell
git clone https://github.com/WilliamEbong/code-agentically "$HOME\.claude\skills\code-agentically"
```

Then start Claude Code again. The skill is ready.

**No git?**

1. Open [SKILL.md](SKILL.md) and download the file.
2. Open your home folder.
3. Make the folder `.claude/skills/code-agentically/`.
4. Put `SKILL.md` in that folder.
5. Start Claude Code again.

**To update:** if you used git, run `git pull` in that folder. If you downloaded the file, download the new one and replace the old one.

## Use it

Open your project in Claude Code and type:

```
/code-agentically <your task>
```

You can also use your own words: "orchestrate this" or "you are the orchestrator".

Give a good task. Say what you want, and name the parts if you know them:

```
/code-agentically Add team accounts. Part 1: invite a member by email. Part 2: roles for
owner, editor and viewer. Part 3: a members page where the owner can remove a member.
A viewer must not be able to edit.
```

If you will be away, say so: "I am stepping away. Do not wait for my approval." Claude still writes the plan. It starts the work without your answer and records that it did.

## Files it writes in your project

| File | What it contains |
|---|---|
| `PLAN.md` | The goal, the checks, the parts and who does each, the review checklist, the "Later" list |
| `SESSION-LOG.md` | One line for each action, decision, failure and review finding |
| `HANDOFF.md` | The current state, each worker and its part, and the next step |

If your project already has files for this purpose, Claude uses them. If Claude loses its place, tell it: "Read the plan, the log and the handoff, then continue."

## Recommended tools

The skill works with no other tools. Each step tells Claude what to do by hand. Parallel workers and an independent review need a client that can start agents. If Claude cannot do a check, it says so in the report.

The tools below are recommended. Each one does a step better than Claude does it by hand. Install them one at a time. Start with the first two.

Lines that start with `/` are commands for Claude Code. Type them in Claude Code, one line at a time. The other lines are commands for your terminal.

### 1. Codex plugin: a reviewer from a different model

[The Codex plugin](https://github.com/openai/codex-plugin-cc) lets a model from a different company review the work. This is the most useful addition, because a different model finds errors that Claude does not see in its own work. You need an OpenAI account.

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
```

Start Claude Code again. Then type `/codex:setup` and obey the steps it shows.

### 2. ponytail: the smallest solution

[ponytail](https://github.com/DietrichGebert/ponytail) stops Claude and its workers when they start to build too much.

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

### 3. build-continuously: unattended work

[build-continuously](https://github.com/WilliamEbong/build-continuously) is the skill for one task that runs while you are away. Code Agentically uses the same plan, log and handoff method. Install it for the tasks that do not need workers. The install steps are in its README.

### 4. Playwright MCP: Claude looks at the real page

[Playwright MCP](https://github.com/microsoft/playwright-mcp) gives Claude a browser. A worker can then prove a page works with a screenshot. It needs Node.js 20 or newer.

```bash
claude mcp add playwright npx @playwright/mcp@latest
```

### 5. superpowers and Context7: debugging and current documentation

[superpowers](https://github.com/obra/superpowers) contains skills for debugging, tests and verification.

```
/plugin install superpowers@claude-plugins-official
```

[Context7](https://github.com/upstash/context7) gives Claude the current documentation for a library.

```
/plugin marketplace add upstash/context7
/plugin install context7@context7-marketplace
```

Start Claude Code again, type `/mcp`, select Context7 and sign in.

## Questions

**Does it use many tokens?**
It uses more than one agent does on a small task. That is why the skill examines the size first and starts workers only for parts that need them. On a large task it saves work: the plan prevents duplicate work, and the first part finds plan errors early.

**Do I need the Codex plugin?**
No. Without it, Claude uses a reviewer agent with no earlier context, if your client can start one. A different model is better. If no reviewer is available, Claude does the other checks and says in the report that the review is missing.

**Can I see the workers?**
In the Claude desktop app, a worker can be a separate session that you can open and steer. In other clients, workers are subagents and you see their reports.

**Can it break my project?**
In a git project, all changes are on a branch that is not the main branch. Claude does not push or deploy.

**Does it work with other agents?**
It is written for Claude Code. `SKILL.md` is plain text, so you can try it in an agent that reads skill files.

## Licence

[MIT](LICENSE). Use it, change it and share it.
