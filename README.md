<div align="center">

# LucidCode

**Plan it, build it: an agentic AI coding agent that writes and edits code in your terminal, powered by LucidQuery.**

[![npm version](https://img.shields.io/npm/v/@lucidquery/lucidcode?color=0b7285&label=npm)](https://www.npmjs.com/package/@lucidquery/lucidcode)
[![node](https://img.shields.io/badge/node-%3E%3D22-0b7285)](https://nodejs.org)
[![platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-555)](#requirements)

<img src="https://lucidquery.com/cdn/lucidcode/lucidcode-build-01.png?v=1" alt="LucidCode building and editing code in the terminal" width="860">

</div>

## Overview

LucidCode is a terminal native AI coding agent. It reads your codebase, plans an approach, then writes and edits code through natural language, running entirely from your command line and scoped to the directory you launch it in. It is powered by LucidQuery AGI models, which use an orchestrator that routes work to specialist models for coding, web research, and vision.

If you already live in the terminal, LucidCode fits your workflow: no context switching, no browser tab, just an AI coding agent that plans, builds, and edits alongside you.

## Why LucidCode

- **Agentic coding, not autocomplete.** LucidCode runs a real tool loop: it reads files, searches your repo, runs commands, and applies edits as reviewable diffs.
- **Two focused modes.** Switch instantly between Plan (read only, propose an approach) and Build (write, edit, and run). Press Tab to toggle.
- **Powered by LucidQuery AGI models.** An orchestrator coordinates specialist models instead of relying on a single generalist, so coding, research, and vision each run on a model tuned for the job.
- **You stay in control.** Approval modes let you gate every tool call, only the risky ones, or none. The default keeps you in the loop without slowing you down.
- **Clean, fast install.** A dependency free runtime with no native build step. It installs in seconds and runs anywhere Node 22 runs.

## Install

```bash
npm install -g @lucidquery/lucidcode
```

Then start it inside any project:

```bash
lucidcode
```

### Requirements

- Node.js 22 or newer
- macOS, Linux, or Windows

## Quickstart

1. Run `lucidcode` in your project directory.
2. Choose how to connect with `/login`: free (no account), subscription (Premium), or API key.
3. Type your task and press Enter. Press Tab to switch between Plan and Build.

That is it. LucidCode works from the directory you launch it in and never touches files outside it.

## Plan and Build modes

LucidCode gives you two working modes, so you can think before you change anything.

### Plan

<p align="center">
  <img src="https://lucidquery.com/cdn/lucidcode/lucidcode-plan-01.png?v=1" alt="LucidCode planning a change in Plan mode" width="820">
</p>

Plan mode is read only. LucidCode explores your codebase, reasons about the change, and lays out the steps it intends to take. Nothing is written until you are satisfied with the plan.

### Build

<p align="center">
  <img src="https://lucidquery.com/cdn/lucidcode/lucidcode-build-edit.png?v=1" alt="LucidCode applying a diff in Build mode" width="820">
</p>

Build mode is where LucidCode writes and edits files, runs tools, and presents every change as a unified diff you can review before it lands. Press Tab at any time to move between Plan and Build.

## Powered by LucidQuery AGI models

LucidCode runs on LucidQuery AGI models. Rather than sending everything to one model, an orchestrator plans the work and delegates to specialists for code generation, web search, and vision. You choose the tier that fits the task, and you can tune reasoning effort per run.

| Model | Best for | Character |
| --- | --- | --- |
| **AGI Swift** (default) | Everyday coding, fast iteration | Quick, balanced, responsive |
| **AGI Frontier** | The hardest problems and deep reasoning | Deeper analysis, higher budget |

Switch models from inside the app at any time.

## Approvals and safety

LucidCode asks before it acts, and you decide how often.

| Mode | Behavior |
| --- | --- |
| Strict | Ask before every tool call |
| Balanced (default) | Ask only for risky tools |
| Full | Run everything automatically |

Every file edit is shown as a diff, and all tool access is scoped to the directory you launched from.

## Plans and access

| Access | How to connect | What you get |
| --- | --- | --- |
| Free | Start instantly, no account | Anonymous usage to try LucidCode |
| Subscription | `/login`, sign in to your account | Your account plan limits, Free or Premium |
| API key | `/login`, paste a dashboard key | Pay as you go usage on your key |

A per session context window meter keeps you aware of how much room the model has left.

## Commands and shortcuts

| Command | Action |
| --- | --- |
| `/login` | Connect: free, subscription, or API key |
| `/logout` | Sign out and return to free |
| `/status` | Show your plan and current usage |
| `/approvals` | Set the approval mode |
| `/clear` | Start a fresh session |
| `/help` | List commands and shortcuts |

| Shortcut | Action |
| --- | --- |
| `Tab` | Switch between Plan and Build |
| `Enter` | Send |
| `Ctrl+J` | New line |

## Configuration

LucidCode reads configuration from `~/.lucidcode/config.json`, or from the path set in `LUCIDCODE_CONFIG`. The following environment variables override the file:

| Variable | Purpose |
| --- | --- |
| `LUCIDCODE_MODEL` | Select the model, for example the Swift or Frontier tier |
| `LUCIDCODE_APPROVAL_MODE` | `strict`, `balanced`, or `full` |
| `LUCIDCODE_API_KEY` | Use a dashboard API key |
| `LUCIDCODE_AUTH_MODE` | `free`, `subscription`, or `apikey` |

## Support

Found a bug or have a request? Open an issue at [github.com/Lucidquery/LucidCode/issues](https://github.com/Lucidquery/LucidCode/issues).

## License

See the [LICENSE](./LICENSE) file for terms.

<div align="center">
<sub>Built by LucidQuery. LucidCode, an AI coding agent for your terminal.</sub>
</div>
