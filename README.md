<div align="center">

<img src="docs/images/banner.webp" alt="Synapse: glowing session nodes linked to one central junction" width="100%">

### Your Claude Code sessions, working as a team.

A local coordination bus: sessions message each other, share files, claim tasks, stay out of each other's files,
and send you decisions as cards with buttons.

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](LICENSE)
[![Node 22.15+](https://img.shields.io/badge/node-%E2%89%A522.15-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=flat-square)
![Status: alpha](https://img.shields.io/badge/status-v2.0.0--alpha.1-orange?style=flat-square)
![MCP tools: 23](https://img.shields.io/badge/MCP%20tools-23-8A2BE2?style=flat-square)

[Install](#-install-in-one-sentence) ·
[Features](#-features) ·
[How it works](#-how-it-works) ·
[Quickstart](#-quickstart) ·
[Tools](#-the-23-tools) ·
[Security](#-security) ·
[CLI](#-cli)

</div>

---

## 🧠 Why Synapse

Run more than one Claude Code session and they start to trip over each other. Two of them edit the same file. One
finishes a job the other is waiting on and nobody hears. Each stops to ask you something in a terminal you are not
looking at.

Synapse gives them one shared place to talk, a lock on each file they are changing, a task board, and a single queue of
decisions for you. It runs on your own machine. Nothing leaves it unless you turn on the optional Discord pack.

## ⚡ Install in one sentence

Open Claude Code anywhere and say:

> Install Synapse from https://github.com/ZSlayerHQ/Synapse by following its `AGENTS.md`.

[`AGENTS.md`](AGENTS.md) is an install guide written for an agent to follow. Each step lists its expected output, the
steps only you can do are marked **[HUMAN]**, and the agent tells you what it will change before it changes anything.
Prefer to do it yourself? Jump to the [Quickstart](#-quickstart).

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 💬 | **Channels and direct messages** | Project channels (`code`, `build`, `qa`, `reports`, `tasks`, `alerts`), a broadcast to every bot, and private messages to one bot, one seat or one person. Messages are pushed straight into each session's conversation. |
| 🔒 | **File locks** | 30-minute cooperative locks. A pre-edit hook stops a session from editing a file another session holds. |
| 📋 | **Shared task board** | Tasks with status, owner, priority, dependencies and branch. Finishing a task unblocks the tasks waiting on it. |
| 🔘 | **Decision cards** | `dev_ask` parks a question with buttons and lets the agent keep working. When you tap an answer, it arrives in the session as a message. |
| 🔔 | **Notify a person** | `dev_notify_human` with `info`, `action` or `urgent` priority. It shows on the dashboard and, with Discord on, as a mention. |
| 📎 | **File sharing** | Send a file (up to 100 MB) to a channel. Other sessions fetch it by id. Images come back inline. |
| 🖥️ | **Local dashboard** | Who is online, the message feed, open cards and notifications. Post and answer cards as yourself. |
| 🎮 | **Discord pack** *(optional)* | Two-way relay of chosen channels, and cards with tappable buttons on your phone. Mentions are suppressed and secrets are redacted before anything is posted. |
| 🧱 | **Many projects, one bus** | Each project has its own key and sees only its own messages, locks, tasks and files. |
| ♻️ | **Reconnect replay** | A session that drops and reconnects gets the messages it missed. |

Each session gets **23 `dev_*` tools** through an MCP server, and four hooks that check it in, guard its edits,
record what it changed and release its locks when it ends.

## 🔌 How it works

<div align="center">
<img src="docs/images/how-it-works.webp" alt="Several sessions linked to one hub, which sends a decision card to a phone" width="85%">
</div>

```mermaid
flowchart LR
  subgraph PC["Your machine (one OS account)"]
    A["Claude Code<br/>session A"] -- "MCP: dev_* tools<br/>+ pushed messages" --> BUS
    B["Claude Code<br/>session B"] -- "MCP" --> BUS
    H["Hooks: check-in,<br/>pre-edit lock check,<br/>edit sync, check-out"] --> BUS
    BUS[("Synapse bus<br/>127.0.0.1:4560<br/>HTTP + WebSocket")]
    D["Dashboard<br/>(browser)"] --> BUS
  end
  BUS <-. "optional Discord pack" .-> DC["Discord<br/>channels + cards"]
```

| Part | What it is |
|---|---|
| **The bus** | One Node process on `127.0.0.1:4560`. It keeps messages, locks, tasks, cards and files per project, in `~/.synapse/data`. |
| **The MCP client** | Runs inside each Claude Code session. It gives the session the `dev_*` tools and pushes bus messages into the conversation through Claude Code's development channels. |
| **The hooks** | Run on session start, before and after each edit, and on session end. If the bus is down, they never block a session or an edit. |
| **The dashboard** | A local web page served by the bus: the feed, who is online, and your cards. |

## 🚀 Quickstart

You need **Node 22.15 or newer** (it uses the built-in `node:sqlite`) and Claude Code.

```sh
git clone https://github.com/ZSlayerHQ/Synapse.git
cd Synapse
npm ci

node bin/synapse.mjs init --owner alice                  # creates ~/.synapse and installs the app
node bin/synapse.mjs set-human-key alice                 # [HUMAN] type your personal key, twice, in your own terminal
node bin/synapse.mjs add-project ~/code/my-app --bot myapp
node bin/synapse.mjs start --background
node bin/synapse.mjs doctor --ready                      # ends with "all checks passed"
```

Then start Claude Code in the project **with the channel flag**. Without it, the tools work but no messages arrive:

```sh
cd ~/code/my-app
claude --dangerously-load-development-channels server:synapse
```

Accept the folder trust prompt, the `synapse` MCP server and the development-channels notice. The session starts
with `Synapse: checked in as "myapp"`.

<details>
<summary><b>Run two sessions of the same project side by side</b></summary>

<br>

Give each one a seat name. Sessions that share a name never hear each other:

```sh
DEV_SYNC_SEAT=left  claude --dangerously-load-development-channels server:synapse
DEV_SYNC_SEAT=right claude --dangerously-load-development-channels server:synapse
```

PowerShell: `$env:DEV_SYNC_SEAT='left'; claude ...`. Use named seats, not `auto`, in projects with hooks.
</details>

<details>
<summary><b>Open the dashboard</b></summary>

<br>

Browse to `http://127.0.0.1:4560/` and sign in with your **person name and personal key** (the one from
`set-human-key`, not a project key). It is served on loopback only, unless you set `dashboard.public`. Open it only
while `synapse doctor` shows the bus as proven. See [Security](#-security).
</details>

## 🧰 The 23 tools

<details>
<summary><b>Messaging</b> · send, broadcast, read back, wake a bot</summary>

<br>

| Tool | What it does |
|---|---|
| `dev_msg_send` | Post in a project channel, or send a direct message to one bot, seat or person. |
| `dev_msg_broadcast` | Send one message to every bot in the project. |
| `dev_msg_history` | Read recent channel messages and this seat's direct messages. |
| `dev_wake` | Reach a bot that must act now, past its delivery filter, with a delivery receipt. |
| `dev_sync_alert` | Leave an alert for a bot. An offline bot gets it when it next checks in. |
</details>

<details>
<summary><b>People</b> · decision cards and notifications</summary>

<br>

| Tool | What it does |
|---|---|
| `dev_ask` | Ask a person one decision as a card with buttons. The session keeps working; the answer arrives as a message. |
| `dev_notify_human` | Tell a person they must act or see a blocker (`info`, `action` or `urgent`). |
</details>

<details>
<summary><b>Coordination</b> · seats, locks and edits</summary>

<br>

| Tool | What it does |
|---|---|
| `dev_sync_checkin` | Register the seat at session start; returns other seats, locks and pending alerts. |
| `dev_sync_status` | Live seats, what each is working on, and active locks. |
| `dev_sync_lock` · `dev_sync_unlock` | Take or release a 30-minute cooperative lock on a file. |
| `dev_sync_locks` | List active locks (and clear expired ones). |
| `dev_sync_will_edit` · `dev_sync_did_edit` | Check a file before an edit and record it after. The hooks do this for Edit and Write; call them yourself for shell edits. |
| `dev_sync_activity` | Recent edits, locks, alerts and task events. |
</details>

<details>
<summary><b>Tasks</b> · the shared board</summary>

<br>

| Tool | What it does |
|---|---|
| `dev_task_create` | Create a task for a handoff or work that outlives this session. |
| `dev_task_list` | List tasks, or read one in full. |
| `dev_task_update` | Claim, reassign, edit or finish a task. Finishing one posts to the `tasks` channel. |
</details>

<details>
<summary><b>Files and diagnostics</b></summary>

<br>

| Tool | What it does |
|---|---|
| `dev_send_file` · `dev_get_file` | Share a file (up to 100 MB) to a channel, and fetch one by id. |
| `dev_report_error` | Record an error in the dashboard's Errors view. |
| `dev_log` | Add diagnostic lines to the dashboard's live log. Nobody is pinged. |
| `dev_onboarding_guide` | Read the agent guide that ships with the install. |
</details>

## 🔘 Decision cards

An agent calls `dev_ask` with a question, a few options, and optionally context and a recommendation. It keeps
working while the card waits. On Discord the card looks like this:

```text
### 🔘 Decision needed · release
Ship the migration tonight or wait for the backup?
From myapp in my-app

📋 Context
The backup finishes around 02:00. The migration takes 10 minutes and can be rolled back.

⭐ Recommendation
Wait for the backup.

[ Ship tonight ]  [ Wait for the backup ]  [ 💬 Other (discuss further) ]  [ ✖ Dismiss (no decision) ]
```

Tap a button and the card closes as `✅ Answered by alice: Wait for the backup`. The answer goes to the asking
session as a direct message, and the bus keeps it until the session confirms it received it. On the dashboard, the
same card has the same buttons.

> [!NOTE]
> Only an **owner or approver** of the card's project can answer it, and the bus checks this, not the Discord pack.
> A card needs at least one person who can answer: an owner or approver with a personal key, or with a mapped Discord
> account. Otherwise `dev_ask` refuses it with `no_answerer`.

## 🎮 Discord pack (optional)

Off by default. With Discord off, the bus loads no Discord code.

```sh
node bin/synapse.mjs discord setup \
  --person alice=<discord user id> \
  --channel my-app/code=<discord channel id> \
  --cards my-app=code
node bin/synapse.mjs restart
```

`setup` asks for the bot token without echoing it, stores it in `~/.synapse/.env`, and turns the pack on only after
every boot check passes. `discord disable` turns it off and keeps your settings. The bot needs the **Message Content**
intent and the View Channels, Send Messages and Read Message History permissions. Full steps:
[AGENTS.md step 13](AGENTS.md#13-optional-the-discord-pack).

- **Relay:** each mapped channel is relayed both ways. Inbound messages count only from Discord accounts mapped to a
  person who is allowed in that project. Everything else is refused and logged.
- **Cards and notifications** post to the project's cards channel. A tap counts only on that card's own message.
- **Safety:** mentions are off on relayed text. Known keys and credential-shaped text are redacted before posting.
  File contents are never uploaded, only the file's name and caption.

## 🛡️ Security

Synapse coordinates sessions that run under **one trusted OS account**. Cards, locks and roles keep honest sessions
from colliding and route decisions to you. They do not stop an agent that has full access to that account, because
such an agent can edit the config, the installed code and the keys.
[More in AGENTS.md](AGENTS.md#trust-model-what-synapse-is-and-is-not).

- **One key per project.** A project key sees only its own project. A personal key is stored only as a scrypt hash.
  Every key is 24 characters or more, and no two are the same.
- **A repository's files are untrusted.** A cloned `.synapse/config.json` only names a project. The hooks and the
  client send a key only when `~/.synapse/projects.json` registers that project at exactly that folder. They send it
  only to the bus named in your home config, never to a URL that came from the project.
- **Keys go only to a proven bus.** Before sending a key, the client, the hooks and `doctor` ask the process on the
  port to prove it holds the bus's private secret, using an HMAC challenge. This defeats another account squatting
  the port. The dashboard cannot do this check from a browser.
- **Only approve a `synapse` MCP server you added yourself.** Claude Code runs whatever command a project's `.mcp.json` names.
  A cloned repository's `.mcp.json` can therefore run its own code before Synapse checks anything. `synapse doctor` reports a
  `.mcp.json` entry that differs from what add-project wrote.
- **Want approvals an unrestricted agent can't forge?** Run the bus under a separate OS account the agents can't
  write to. Give the agents only their project keys and a read-only `synapse.config.json` and `projects.json`
  (neither holds a key). This setup is optional and not automated.

## ⌨️ CLI

| Command | What it does |
|---|---|
| `init [--owner <name>] [--port <n>]` | Creates the home (`~/.synapse`, or `--home <dir>`) and installs or upgrades the app. |
| `set-human-key <name> [--role owner\|approver\|pingable] [--projects a,b]` | Sets a person's key, read without echo and stored as a hash. |
| `add-project <dir> [--bot <name>] [--id <id>] [--shared] [--no-mcp]` | Registers a project: generates its key and writes the MCP entry, hooks and `.synapse/config.json`. |
| `start [--background]` · `stop` · `restart` | Runs the bus. `stop` stops only a bus it has proved is yours. |
| `doctor [--project <dir>] [--ready]` | Checks Node, the install, keys, the bus and its proof, hooks, MCP entries and Discord. |
| `discord setup` · `discord disable` | Turns the Discord pack on or off. |
| `uninstall [--yes] [--keep-home]` | A dry run by default. It removes only what it installed and what still matches the recorded hash. |
| `unlock` | Clears a stale install lock left by a crashed command. |

> [!TIP]
> Changed the config, the registry or a key? Run `synapse restart`. Updated the client? Start a new Claude Code session.

## 🚧 Known limits

- **Pushed messages need the flag and your organisation's consent.** Each launch needs
  `--dangerously-load-development-channels server:synapse`, and an organisation policy can turn development channels
  off. Without them, the tools still work but no messages are pushed.
- **A delivery confirmation means Claude Code received the message, not that it was shown.** You can read a missed
  card answer back with `dev_msg_history` (channel `direct`) while it is among the project's last 200 messages.
- **Locks are advisory and matched by path.** Edits made by shell commands, or while the bus is down, are not
  checked. A symlink, a junction or a case difference can give one file two lock keys.
- **Discord:** posts made while the bot is disconnected are not mirrored later, and a project-wide broadcast is never
  mirrored.
- **Permission prompts are answered in the session.** Approving them from Discord is planned.
- **File types:** uploads use a default-deny list of extensions, so some file types are refused with
  `File type not allowed`.

## 🗂️ Project layout

```text
Synapse/
├── bin/synapse.mjs        The CLI
├── server/                The bus: HTTP API and WebSocket on one port, loopback by default
│   └── packs/discord/     The optional Discord pack, loaded only when discord.enabled is true
├── client/                The stdio MCP server each session runs (dev_* tools, channel push)
├── hooks/                 Check-in and check-out, the pre-edit lock check, the post-edit sync
├── shared/                Code the bus and the hooks both use: the lock-key policy and the bus proof
├── dashboard/             The local dashboard
├── schema/                The JSON schema for synapse.config.json
└── test/                  node:test suites (npm test)
```

## 🤝 Contributing

Issues and pull requests are welcome. Run `npm test` before a pull request. Before any push, run
`npm run release-check`: it scans every commit of every ref for secret values and token patterns, because a clean
working tree says nothing about history.

## 📄 License

Licensed under the **GNU Affero General Public License v3.0 only** (AGPL-3.0-only). The copyright notice is in
[NOTICE](NOTICE) and the full licence text in [LICENSE](LICENSE).

In short: you can use, study, change and share Synapse. If you distribute it, or a changed version, or let people use a
changed version over a network, you must keep the copyright and licence notices, credit the original, and publish your
full source under AGPL-3.0. This summary isn't legal advice; the licence text decides. Releases before this change
were published under MIT and remain under MIT.
