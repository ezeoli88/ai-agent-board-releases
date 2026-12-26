<div align="center">

# ai-agent-board

**A visual dashboard for managing autonomous AI coding agents.**

Sessions &bull; Specs &bull; Live steps &bull; Checks &bull; Diff review &bull; One-click PRs &bull; Analytics &bull; MCP

[![npm version](https://img.shields.io/npm/v/ai-agent-board?color=blue&label=npm)](https://www.npmjs.com/package/ai-agent-board)
[![License: free to use](https://img.shields.io/badge/license-free%20to%20use-yellow)](https://github.com/ezeoli88/ai-agent-board-releases/blob/main/LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D18-brightgreen)](https://nodejs.org)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)]()

</div>

---

<img alt="A session: the sessions by folder on the left, the chat with the agent in the middle, and its steps on the right" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/session.webp" />

## What is agent-board?

`agent-board` is a local web app to work with the AI coding agents you already use. Each piece of work is a **session**: you say what you need, the agent codes in its own copy of your repo, and you follow it in one conversation until you **create a PR** or **merge it locally**.

- **All your sessions in one list**, grouped by folder, whichever agent runs them. You can see at a glance which ones wait for you.
- **The chat is the page.** What the agent did, the files it changed, your checks and the diffs are in the conversation, where they happened.
- **The steps are always in sight**: the agent's own plan, marked as it advances, and what is left until the merge.
- **It can look for work, and learn from you.** Turn on the proactive agent and it proposes sessions from your issues and your PRs. Write to it in its own chat, and give it a name. Nothing starts without your OK.

It ships as a single **native binary**, a download of about 6 MB. No Docker and no database to set up.

It detects the coding CLIs you already have installed:

| Agent | Command | Notes |
|-------|---------|-------|
| **Claude Code** | `claude` | Requires Anthropic API key or CLI login |
| **Codex** | `codex` | Requires `codex login`, with a ChatGPT plan or an OpenAI API key. Settings shows the account and what is left of the plan |
| **Gemini** | `agy` | Runs through Antigravity CLI. Requires a Gemini API key or CLI login. Lists the models your `agy` offers |
| **GitHub Copilot** | `copilot` | Requires GitHub Copilot subscription |
| **MiniMax** | _(API)_ | No CLI needed, only an API key. The model list comes from your key |

## Quick Start

```bash
npx ai-agent-board
```

That's it. The app opens in your browser. Choose the folder of a git repo, write what you need, and send it. **Browse folders** goes through every folder of your computer, if yours isn't on the list.

> **Requirements:** Node.js >= 18, git, and at least one supported coding CLI installed or a MiniMax API key. Runs on macOS, Linux (x64) and Windows (x64).

### CLI Options

```
npx ai-agent-board [options]

  --port <number>   Server port (default: 51767)
  --no-open         Don't open browser automatically
  --clear-cache     Delete cached binary and re-download
  --version, -v     Show version
  --help, -h        Show help
```

## Features

### Sessions

1. **Write what you need** and pick the agent, the model and the effort level. The effort selector shows only the levels that the model supports.
2. **Follow it live.** The agent works in an isolated git worktree, so your checkout and your uncommitted changes stay as they are. The steps on the right are the ones the agent plans for itself (Claude Code, Codex and Gemini), followed by the ones to finish: checks, your review, and the pull request or merge.
3. **Write while it works.** Copilot and MiniMax read your message during the run. For Claude Code, Codex and Gemini it waits in a queue and goes out when the run ends.
4. **Review and finish.** Create a PR, or merge locally if the repo has no GitHub or GitLab remote.

You can also save a session for later, and find any of them with <kbd>Ctrl</kbd> <kbd>K</kbd>.

### Turns, Checks and Restore

<img alt="A finished turn with the diff of a file and its checks, ready to create a PR" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/review.webp" />

Each run of the agent ends with a block in the chat:

- **Files** it changed, with the lines added and removed. Each one opens to its diff.
- **Checks** of the folder, such as lint, tests and build. `agent-board` detects them from your project, runs them after each turn if you want, and can let the agent fix the ones that fail.
- **Restore**, to put the files back as they were at the end of that turn, or before the agent started. It can be undone.

### Specs

For bigger features, choose **Spec first**. It is the same conversation, with the document next to the chat:

<img alt="A spec ready to code, with the chat on the left and the document on the right" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/spec.webp" />

1. **Clarify the idea**: describe it and attach notes, screenshots or wireframes. The agent asks one question at a time until you confirm a brief.
2. **Write the spec**: user stories with Given/When/Then criteria, the approach, the project's commands and an ordered list of tasks.
3. **Check gaps**: the agent checks that the spec and its tasks cover the brief, and lists what is missing. Coding is blocked until there are no gaps, unless you choose to go on anyway.
4. **Code**: the tasks run on one branch, in a worktree of their own, with one commit per task. Independent tasks that touch different files can run **in parallel**, up to 4 at once.
5. **Checks and review**: an agent runs the project's commands on the finished branch. You can also ask for an **AI review**, where an agent reads the changes without touching them and lists its findings.
6. **Pull request**: one for the whole branch, or a local merge.

Specs run with Claude Code, Codex, Gemini and Copilot.

### Board

<img alt="The board, with the sessions of every folder in columns by state" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/board.webp" />

The same sessions in columns, for all your folders or only one. Each card shows the step it is on, the agent, the cost and the lines changed.

| State | What it means |
|-------|---------------|
| **To Do** | Saved for later, not started |
| **In Progress** | The agent is working |
| **In Review** | It is your turn: a question to answer, a brief or a spec to confirm, changes to review, or an open PR |
| **Done** | Merged, or marked as done |
| **Failed** | The run ended with an error. You can try again |
| **Canceled** | You stopped it. A session goes on with a new message |

### Proactive Agent

<img alt="The chat of the proactive agent, with something that it learned and a session that it prepared because the user asked for it" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/proactive.webp" />

It is off until you turn it on, at the top of the list of sessions. Then, for all your folders on GitHub, or the ones you choose:

- **It proposes work.** Every 15 minutes it looks for the open issues that you wrote, and for the PRs of your sessions with failed checks or conflicts. It proposes up to 5 sessions a day, and you accept or discard each one. Two work at once, and the others wait for their turn.
- **You can write to it.** Ask how things go, ask for a task or a spec, or tell it something to remember, in your language. It prepares it, and you start it or not. A spec starts with the questions that its agent has for you. Codex answers.
- **It learns what you repeat.** Once a day Codex reads what you said in your new sessions and suggests what the agents should remember, such as "prices are always in cents". You approve it for one folder or for all of them, correct it or delete it in **Memory**, where you can also write your own.
- **It shows its work.** Its character moves only while it looks at GitHub, thinks or answers you, and shows when it has something for you. **Activity** has what it looked at, what it left out and why, and what it spent. Each session says what it remembered.
- **It has the name and the model you want.** Change them in its **Settings**: the chat and the daily review each have their own model of Codex and effort. The notices on your phone have its name too.

It never merges, and it writes nothing on GitHub. The issues of other people are not read. The same switch stops it all, also from your phone, with the sessions that it started, which keep their files.

### Analytics and Limits

<img alt="Analytics: spend, runs that finished well, average time, tokens, monthly budget and spend per day" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/analytics.webp" />

Spend, runs that finished well, time and tokens by day, agent and folder. For agents that report tokens but not their cost, the spend is an estimate, marked with `~`. Codex runs on a ChatGPT plan say so and count as no spend.

Set a time limit per run, a spend limit per session and a monthly budget in Settings. You can also have new runs stop at the monthly limit.

### Git Integration

- **GitHub and GitLab.com**: connect with a personal access token to create the pull request (or merge request), ask the agent for changes on it and update it with the new commits.
- **Local merge**: for repos without a GitHub or GitLab remote, and for specs in any repo. It merges the branch into its target branch, stops on conflicts or uncommitted changes, and never discards anything.
- **Conflicts**: open VS Code at the session's worktree to resolve them.

### Preview

Run your dev server in the session's own copy of the folder, and see the change in the app before you merge it, on your computer or on your phone.

### Remote Access

Use the app from your phone or another computer, also away from home, over your own [Tailscale](https://tailscale.com) network. The agents and your code stay on your computer.

<img alt="Three phone screens: linking the phone, an agent working on a session, and its changes ready to review" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/remote-access.webp" />

1. Install Tailscale on both devices, with the same account.
2. Turn on **Settings > Remote access**. The first time, Tailscale asks you to allow HTTPS in your network.
3. Choose **Link a device** and scan the code with the camera of your phone.

From the phone you can also go through the folders of your computer and pick the one to work in. The app shows only the names of folders there, never files.

**On Android there is also an app.** It shows the same screens, and a notice when an agent finishes, fails or has a question, which you can answer from the notification. Choose **Get the app** in **Settings > Remote access** and scan its two codes: one installs it, and the other links it. The app is not in Google Play, so Android asks you to allow the installation, and Play Protect can stop to offer a scan: choose **Scan app**, or **More details > Install without scanning**. A mark on the phone icon tells when there is a new version. Notices are encrypted for your phone and need Google Play services, but no account.

<img alt="The Android app: linking the phone, answering an agent from its notification, and updating the app" src="https://raw.githubusercontent.com/ezeoli88/ai-agent-board-releases/main/docs/images/android-app.webp" />

Only the devices you link get in, and you can unlink them at any time. It works while your computer is on and `agent-board` is running.

### MCP Integration

`agent-board` has a [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server, so other assistants can manage your tasks: create and start them, send feedback, read the changes, and approve them. Find the setup for your tool in **Settings > Connections**.

### Your Data

Sessions and settings are stored in a local SQLite database, and your API keys and tokens are encrypted with AES-256-GCM. The agents talk to their own providers. The app talks to GitHub or GitLab when you create a PR, and to GitHub every 15 minutes while the proactive agent is on.

Light and dark themes are included, and the app follows your system preference.

### Environment Variables

Everything is set in the **Settings** page. These are optional, for when you want the app somewhere else:

```env
PORT=51767                           # Server port (default: 51767)
AGENT_BOARD_DATA_DIR=./agent-board   # Where the database and the worktrees are kept
DATABASE_PATH=./data/agent-board.db  # SQLite database file, if you want it somewhere else
LOG_LEVEL=info                       # debug | info | warn | error
```

## Questions and Problems

[Open an issue](https://github.com/ezeoli88/ai-agent-board-releases/issues) in the public repository. It has the downloads of every version, not the source code, which is private.

## License

Free to use, also for work. See the [license](https://github.com/ezeoli88/ai-agent-board-releases/blob/main/LICENSE). Versions up to 0.8.0 were published under the MIT License.

&copy; [Ezequiel Olivera](https://github.com/ezeoli88)
