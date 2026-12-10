# AgentBridge — user documentation

This folder ships **next to the executable** in every release archive (`docs/`) and is the
reference for people who install and operate AgentBridge. The developer documentation lives
in `docs-dev/` in the repository and is **not** distributed.

## Beginner guides

A series of short guides written in plain language for anyone who uses AgentBridge day to day. No technical knowledge is needed: each guide covers one aspect, in the order you are most likely to meet it.

| Guide | What it covers |
|---|---|
| [How AgentBridge works](00-How-It-Works) | What an AI agent is, what tools are and how to enable them, the documents area, attachments |
| [Getting started](01-Getting-Started) | Download, first start, the first indexing |
| [Choosing your AI](02-Choosing-Your-AI) | Cloud and local providers, API keys, switching |
| [Chatting with your agent](03-Chatting-with-Your-Agent) | The chat window, files, sessions, the web version |
| [Your documents area](04-Your-Documents-Area) | The folder the agent reads, indexing, asking questions |
| [Creating documents](05-Creating-Documents) | Word, Excel, PowerPoint and PDF from a request |
| [Email](06-Email) | Reading and sending mail with your account |
| [Web research](07-Web-Research) | Searching the internet, sources and reports |
| [Voice](08-Voice) | Dictating and hearing the assistant speak |
| [Phone access](09-Phone-Access) | Calling the assistant, the PIN, voice calls |
| [Telegram](10-Telegram) | Chatting with the assistant in Telegram |
| [Scheduled tasks](11-Scheduled-Tasks) | Deadlines and recurring work the agent does alone |
| [Podcasts](12-Podcasts) | Complete podcast episodes from one request |
| [Privacy and security](13-Privacy-and-Security) | The sandbox, anonymisation, what leaves your machine |
| [The agent's memory](14-The-Agents-Memory) | How the assistant remembers your work |
| [Updates](15-Updates) | How updates work and what they never touch |
| [Your own AI app](16-Using-AgentBridge-From-Your-Own-AI-App) | Using AgentBridge from Copilot, Claude Desktop or any other MCP client |

## Guides

| Guide | What it covers |
|---|---|
| [Manual](MANUAL) | **Start here** — install, configure the JSON files, use the terminal UI, connect OpenAI or MCP clients |
| [Terminal UI reference](TUI) | Every command, shortcut and mouse action |
| [HTTP API reference](API) | All endpoints: chat, sessions, LLM switching, TTS, voice, files, MCP connector |
| [MCP server](MCP) | Use AgentBridge from any MCP client — VS Code/Copilot, Claude Desktop, generic stdio/HTTP hosts — and the Official MCP Registry entry |
| [Telegram chat](telegram) | Connect the agents to Telegram: config, first login, allow-list, attachments |
| [SIP telephony](sip) | Phone-gate the agents: config, PIN/allow-list security, NAT/trunk, STT deployment |
| [SIP entry point](README) | Unattended Kamailio + rtpengine entry-point installation |
| [Auto-update](autoupdate) | How the automatic update works and what it never touches |
| [Events](events) | Run your own program or script when a tool creates, changes or deletes a file |
| [Background mode](background) | Run invisible with a tray icon that brings the app back — the mode of the automatic start |
| [OfficeManager](office-manager) | The 16-bit office view of your agents (served at /OfficeManager) |
| [Crash reporting](crash-reporting) | Privacy-safe crash diagnostics to the GitHub repository — what is sent and how to disable it |
| [Agent reporting](agent-reporting) | The agent reports malfunctions and requests features as GitHub issues — no sensitive data, disable anytime |
| [AIOrchestrator white paper](AIORCHESTRATOR-WHITEPAPER) | Why the AIOrchestrator library model outperforms MCP deployments |
| [Disclaimer](DISCLAIMER) | Warranty and liability terms, including AI-generated content and autonomous agent actions |
| [Windows installer](install.ps1) · [Linux/macOS installer](install.sh) | One-line installers for the release archives |

## Rules for contributors

- **User guides live in this folder.** They are copied to the build output and into every
  release archive automatically — if a guide is not here, it never reaches the installed app.
- **Developer guides** (architecture, release pipeline, TUI internals) live in `docs-dev/`
  and are **not** shipped.
- **`media/`** holds README demo assets only — never shipped.
