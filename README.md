# Agent Control Desk

**Step away from several coding sessions. Come back to the decisions that need you.**

Codex is checking backend tests. Claude Code is reviewing frontend setup instructions. After a meeting, you want to know which task is still running, which one needs your input, and where to find the results.

Agent Control Desk (ACD) keeps work from Codex, Claude Code, OpenCode and Pi together on your machine. Each task retains its project folder, agent, conversation and results, so you can pick up a specific thread without searching through terminals.

[简体中文使用指南](README.zh-CN.md) · [Download for Apple Silicon](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/Agent-Control-Desk-0.1.10-mac-arm64.dmg) · [Releases](https://github.com/EmberRavager/agent-control-desk/releases) · [Build from source](#run-from-source)

让几个编程 Agent 同时干活，回来就能看到谁在等你、哪些结果需要检查。[查看中文上手示例](README.zh-CN.md#同时跟进两个项目)

> **v0.1.10 is a test release for Apple Silicon Macs.** The desktop app is ad-hoc signed and has not been notarized by Apple. Native Windows builds and runtime behavior still need verification.

## Try two projects side by side

Choose two disposable project folders that do not overlap. Delegate one task in each, then return to the first.

| In the control conversation | What to look for |
| --- | --- |
| Choose the backend folder and Codex. Ask it to identify missing failure cases in the tests without editing files. | The task keeps its goal, working directory and agent when you switch projects. |
| Choose the frontend folder and Claude Code. Ask it to compare the README with the start scripts. | The two tasks can run in parallel with separate histories and results. |
| Select the first task and add “Also check retry behavior after a timeout. Keep the review read-only.” | The follow-up reaches the original Codex session. The frontend task keeps its original instructions. |
| Open the inbox and task details. | Handle requests for input or approval, then compare each result with its original brief. |

Now try both tasks in the same folder. The second waits so that two agents do not work in the same directory at once. A parent folder and its child also count as overlapping. ACD accounts for native Codex activity it has observed. It does not create Git worktrees, merge edits or roll back changes.

For a closer look at the design, follow [how a message finds the right task](docs/routing.md) and [how ACD checks a delivery](docs/completion-reports.md). When an agent says “done,” you still need to know which task it means, where the work is and what remains unverified.

## Install and get started

1. Download the [DMG](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/Agent-Control-Desk-0.1.10-mac-arm64.dmg) or [ZIP](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/Agent-Control-Desk-0.1.10-mac-arm64.zip). Compare the file with [SHA256SUMS](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/SHA256SUMS) and copy `Agent Control Desk.app` to Applications. The desktop package includes its runtime.
2. Install, sign in to and configure an agent in its native tool. Enable it in **Connections**. Choose its executable manually if discovery misses it. The connection check confirms startup. A real task checks account access.
3. Under **Settings → Model Connection**, configure a supervisor model. Local Ollama and LM Studio are supported. The supervisor routes requests and summarizes results. Each execution agent keeps its own account, model and project settings.
4. Choose a disposable project folder and try this request.

> Read the README and package scripts. Tell me how to start this project and cite the files you used. Do not run commands or edit files.

Open the task details to check the chosen agent, working directory and answer. Questions complete when answered. Tasks that produce deliverables wait for review. Inspect the work, then confirm completion or request another revision.

## How routing works

Automatic assignment checks the project ranking first, then the global ranking, then other eligible agents and the supervisor's suggestion. An explicit choice that cannot handle the task produces an explanation and preserves the request. If the intended task is unclear, ACD asks for clarification.

| Agent | Start and resume | Steer while running | Interaction |
| --- | --- | --- | --- |
| Codex | Yes | Yes | Some native approvals and text prompts |
| Claude Code | Yes | No | No interactive approvals |
| OpenCode | Yes | No | Native permission choices |
| Pi ≥ 0.84.3 | Yes | Yes | Confirmations, choices and text input |

All four adapters accept stop requests. Stopping leaves prior changes in place. ACD can discover OpenClaw, Hermes and DeepSeek Harness installations, but cannot run tasks through them yet. See [agent adapters](docs/agent-adapters.md) and [routing](docs/routing.md).

## Everyday controls

- **Check previous work.** ACD reads limited local records first. For a specific unresolved source, Codex can check an isolated read-only branch. External native sessions are currently visible only for Codex and cannot be steered or stopped from ACD.
- **Keep preferences.** Manage explicit preferences and repeated workflows in **Settings → Personal memory**. Explicit preferences apply immediately. Automatic workflow reuse requires matching evidence from two distinct delivered tasks. [Memory details](docs/configuration.md#个人记忆)
- **Schedule work.** Create one-off, interval, daily or weekly jobs with a fixed agent. Keep the machine awake and the service running. Missed runs are skipped, as are overlapping runs of the same schedule.
- **Manage skills and notifications.** Preview, translate or restore skills and configure alerts. Personal WeChat supports direct text control for the paired user. Phone delivery, report forwarding and some desktop notifications still need device testing.
- **Change languages.** Choose English or Simplified Chinese under **Settings → Appearance → Language**. The CLI and desktop share this preference when they share a data directory. Existing conversation text stays intact.

### Use the CLI

Install Node.js ≥ 22.13.0 and npm, then download the [CLI archive](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/agent-control-desk-0.1.10.tgz). In the download directory, run the following commands.

```bash
npm install --global ./agent-control-desk-0.1.10.tgz
acd --help
acd agents list
acd tasks
acd sessions
acd inbox
acd schedules
```

Once connected, run `acd send "Read the project setup instructions and summarize them without editing files."` from your project. See the [CLI guide](docs/development.md) for agent selection, rankings and JSON output.

## Run from source

```bash
git clone https://github.com/EmberRavager/agent-control-desk.git
cd agent-control-desk
npm ci
npm test
npm run build
npm run desktop
```

Closing the window leaves the app in the tray by default. Quitting the desktop app leaves the service running. Use `acd service stop` or run `node apps/cli/acd.mjs service stop` from the built checkout to stop it.

## Current boundaries

- Task state lives on the machine. The model services you configure receive relevant conversation, summary and report content. The operating system's credential store holds model credentials and WeChat login data.
- After a disconnection or service restart, check the original session and artifacts before retrying. ACD does not automatically take over or rerun tasks with uncertain results. See [recovery](docs/message-recovery.md).
- Automatic routing selects an execution agent. Choosing an execution model based on task difficulty remains a future goal.

<details>
<summary>Documentation in Simplified Chinese</summary>

| Guide | Contents |
| --- | --- |
| [Installation and distribution](docs/distribution.md) | Desktop and CLI installation, upgrades, and package builds |
| [Routing and assignment](docs/routing.md) | Intent handling, priority order, capability checks, and assignment reasons |
| [Native-session observation](docs/native-observation.md) | Codex synchronization, AI task summaries, and data scope |
| [Completion reports](docs/completion-reports.md) | Delivery assessment, summaries, suggestions, and duplicate-report handling |
| [Scheduled tasks](docs/schedules.md) | Rules, trigger records, editing, and recovery boundaries |
| [Skill management](docs/skills.md) | Scanning, previews, translation, creation, trash, and restore |
| [Notifications](docs/notifications.md) | Notification center, desktop alerts, and background residence |
| [Personal WeChat](docs/wechat.md) | Pairing, text control, forwarding settings, and experimental limitations |
| [Message and draft recovery](docs/message-recovery.md) | Resending, retrying understanding, and reopening drafts |
| [Configuration and local data](docs/configuration.md) | Supervisor models, credential storage, and local data directories |
| [Development guide](docs/development.md) | Development commands, CLI operations, project structure, and packaging |
| [Architecture](docs/architecture.md) | Service, persistence, adapters, and APIs |
| [Feature status and validation](docs/product-status.md) | Implementation scope, verification records, and open work |

</details>

For development, see [CONTRIBUTING.md](CONTRIBUTING.md). For questions and feedback, contact [emberravager@gmail.com](mailto:emberravager@gmail.com).

[MIT](LICENSE) © 2026 EmberRavager.
