# 1. Meet Kiro

**9:40 – 10:00 · Talk and demo.** By the end of this chapter you know which Kiro to open for which job and what each building block is for. Listen now; this page is here to read again later.

<img src="/images/kiro-ghost.png" alt="The Kiro ghost" class="mascot-float" />

## One agent, every surface

Kiro is an AI teammate from AWS that plans, writes, tests and fixes software. One agent runs behind every surface, and your `.kiro/` folder (steering, specs, skills, hooks, MCP servers) works in all of them.

> "Start a spec in the IDE, continue it from the CLI, hand off implementation to the Web agent." — kiro.dev/docs

<div class="surface-row">
  <figure><img src="/images/icon-ide.png" alt="Kiro IDE" /><figcaption>IDE</figcaption></figure>
  <figure><img src="/images/icon-cli.png" alt="Kiro CLI" /><figcaption>CLI</figcaption></figure>
  <figure><img src="/images/icon-web.png" alt="Kiro Web" /><figcaption>Web</figcaption></figure>
  <figure><img src="/images/icon-mobile.png" alt="Kiro Mobile" /><figcaption>Mobile</figcaption></figure>
  <figure><img src="/images/icon-crew.png" alt="Kiro Crew" /><figcaption>Crew</figcaption></figure>
</div>

Today we go deep on two of them: the **IDE**, where you'll work all morning, and **Crew**, for work that carries on after you close the chat.

## Kiro IDE: build and review at your desk

A desktop editor built on a VS Code foundation. It's where you'll work today.

![Kiro IDE with a spec open: steering and spec files on the left, the tasks list in the middle, the chat and its built-in agents on the right](/images/kiro-ide-spec.png){.shot .wide}

*Kiro IDE with a spec open. Left: `.kiro/steering/` and `.kiro/specs/<feature>/`. Middle: `tasks.md` with **Start task** and **Run all tasks**. Right: the chat, with the built-in Spec, Plan, Bug Fix and Quick Spec agents.*

- **Specs:** requirements, design and tasks, reviewed in the editor.
- **Chat** with full project context, plus built-in agents: Spec, Plan, Bug Fix and Quick Spec.
- **Hooks, steering, skills and MCP servers** in the Kiro panel.

## Kiro Crew: a workspace that keeps working

IDE, CLI and Web handle one session while you drive. **Crew carries the work across sessions**: it remembers, runs on a schedule, and keeps working when no chat is open. It's open source (Apache 2.0), runs on the Kiro CLI by default and reads your project's `.kiro/steering/` files.

| Crew can | How |
|---|---|
| Work in parallel | Sessions and subagents that report back |
| Run on a schedule | Cron jobs and heartbeats that watch PRs and pipelines |
| Run a spec unattended | Task Runner: plans, runs, tests, retries and checkpoints |
| Remember | Teach a rule once; every future session applies it |
| Use a browser and your desktop | Browser control, and computer use on macOS and Windows (off by default) |
| Be reached | Desktop app, dashboard, CLI, Slack, Telegram, Discord, Teams, Webex and more |

### Many agents, one workspace

| Level | What it is |
|---|---|
| **Subagents** | Parallel helpers inside one chat. Each has its own session and context, then reports back |
| **Agents** | Reusable specialists: a model, a system prompt, tools and MCP servers |
| **Bots** | Persistent, named agents with their own thread, memory, workspace and goals |
| **Apps** | Packages that add agents, skills, MCP servers and schedules in one install |

A **bot** is a conductor: it does short tasks itself, briefs **workers** for long ones, and asks you before it changes its model, permissions or goals. It works towards a goal, with milestones you approve and regular check-ins.

![A Kiro Crew bot driving three specialist sessions](/images/kiro-crew-bot.png){.shot .wide}

*The "CEO Boss" bot drives AWS Cloud Architect, Data Engineer and DevOps/IaC sessions.*

## The other surfaces, one line each

| Surface | In one line |
|---|---|
| **Kiro CLI** | The same agent in your terminal: over SSH, in scripts, or as a headless step in a CI/CD pipeline |
| **Kiro Web** | A browser agent at **app.kiro.dev**: hand over a task, get a pull request back from an isolated sandbox |
| **Kiro Mobile** | Start and follow sessions, reply to the agent and track pull requests on the go |
| **Kiro for VS Code** | The Kiro agent inside Visual Studio Code, with the same specs, steering and MCP setup |

::: details More on Kiro CLI and Kiro Web
**Kiro CLI**

![Kiro CLI V3 asking to trust a workspace](/images/kiro-cli-v3.png){.shot .wide}

```bash
curl -fsSL https://cli.kiro.dev/install | bash
kiro-cli
```

On Windows, install from PowerShell with `irm 'https://cli.kiro.dev/install.ps1' | iex`.

The first time you start it in a folder, Kiro asks whether to trust the workspace. Until you trust it, Kiro doesn't load that folder's steering, skills, custom agents or MCP servers. Trust only folders you mean Kiro to work in.

**Kiro Web**

Every task runs in its own isolated sandbox, and Kiro never merges on its own: you review the pull request.

![Kiro Web: a finished task that opened pull requests in five repositories](/images/kiro-web-full.png){.shot .wide}

*Kiro Web after a task across five repositories, with the pull requests it opened. Screenshot: Kiro First Call Deck (names blurred).*

| Mode | Use it for |
|---|---|
| **Default** | Chat and build together |
| **Spec** | Plan before it builds |
| **Autonomous** | A clear feature, a reproducible bug, tests for existing code: Kiro plans, builds with sub-agents and opens the PR |

You can also start work from GitHub: add the `kiro` label to an issue, or comment `/kiro`. Kiro Web needs a Pro plan or higher.
:::

## Which one, when?

| You want to… | Open |
|---|---|
| Code and review at your desk | **Kiro IDE** |
| Work in the terminal, over SSH, or in a CI pipeline | **Kiro CLI** |
| Say "come back with a pull request" | **Kiro Web**, autonomous mode |
| Keep something watched and reported on for days | **Kiro Crew** |

## Next: a spec, from prompt to task list

At 10:00 the trainer builds a small spec live in Kiro IDE, so you've seen the whole flow once before you try it yourselves in [Chapter 3](./03-spec/).

| Step | What to watch for |
|---|---|
| **Steering** | The `.kiro/steering/` files. By default, each one goes into every request |
| **Requirements** | `requirements.md` in `WHEN … THE SYSTEM SHALL …` form, and Kiro stopping for review |
| **Design** | `design.md`, with each decision pointing back to a requirement |
| **Tasks** | A short `tasks.md`, each task linked to the requirements it covers |

The trainer starts from the client's Word brief and turns it into steering first, so you see where steering files come from.

::: tip Try it
Open Kiro IDE and ask the chat:

```text
In two sentences, what can you do in this workspace, and which steering files have you loaded?
```
:::

::: info Sources
- [kiro.dev/docs](https://kiro.dev/docs)
- [kiro.dev/docs/ide](https://kiro.dev/docs/ide)
- [kiro.dev/docs/custom-agents/built-in](https://kiro.dev/docs/custom-agents/built-in)
- [kiro.dev/docs/specs/feature-specs](https://kiro.dev/docs/specs/feature-specs)
- [kiro.dev/docs/steering](https://kiro.dev/docs/steering)
- [kiro.dev/docs/cli](https://kiro.dev/docs/cli)
- [kiro.dev/docs/permissions](https://kiro.dev/docs/permissions)
- [kiro.dev/docs/web](https://kiro.dev/docs/web)
- [kiro.dev/docs/web/autonomous-mode](https://kiro.dev/docs/web/autonomous-mode)
- [kiro.dev/docs/web/github](https://kiro.dev/docs/web/github)
- [kiro.dev/docs/mobile](https://kiro.dev/docs/mobile)
- [kiro.dev/crew](https://kiro.dev/crew)
- [kiro.dev/docs/crew/features](https://kiro.dev/docs/crew/features)
- [kiro.dev/docs/crew/bots](https://kiro.dev/docs/crew/bots)
- Product images: [kiro.dev](https://kiro.dev)
:::
