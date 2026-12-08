<div align="center">

<a href="https://studiocodeai.github.io/Lya-Studio-Coder/index.html"><img src="assets/lya-logo.jpg" alt="Lya Studio Coder" width="200"></a>

# Lya Studio Coder

### Your AI development workspace: choose the model, coordinate the agents, review the work.

[Download for Windows](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9nrw0dwtw9z8?hl=pt-BR&gl=BR) · [Official site](https://studiocodeai.github.io/Lya-Studio-Coder/index.html)

[English](README.en.md) · [Português](README.md)

</div>

---

Lya Studio Coder combines a desktop code editor, multiple AI providers, local inference, agent orchestration, long-term memory, and development tools in one Windows workspace.

<div align="center">
<img src="assets/screenshots/tela-geral.jpg" alt="Actual overview of the Lya Studio Coder workspace" width="1000">
</div>

- Keep editing, terminal work, model selection, and agent tasks in one workspace.
- Choose a supported hosted provider or a local inference engine for each workflow.
- Let COSMOS coordinate specialized agents, then review proposed changes before applying them.
- Carry project knowledge forward with Core5 memory.

## Four products, four workflows

These products overlap, but their primary workflows differ. Availability depends on plan, account, extensions, and configuration.

| Product | Designed around | Model and tool choices | What stands out |
|---|---|---|---|
| **Visual Studio Code** | Extensible code editor and development environment | Copilot and other agent harnesses; model providers and local models through supported providers and extensions | Broad editor and extension ecosystem |
| **Google Antigravity** | Agent-first development platform | Antigravity agents, MCP servers, skills, rules, and plugins | Agents and multi-step task execution are central to the workflow |
| **Claude Desktop** | Desktop AI assistant with connectors and desktop extensions | Claude, remote connectors, and local MCP desktop extensions; coding workflows can also use Claude Code | Connects Claude with local tools and external services through MCP |
| **Lya Studio Coder** | Native desktop IDE with a coordinated agent workspace | Supported hosted APIs, local engines such as Ollama and llama.cpp, and compatible agent CLIs | COSMOS orchestration, Core5 memory, Core6 tool execution, and reviewable code changes in one IDE |

The Lya approach is to bring model choice and agent coordination into the development workspace. This comparison describes each product’s primary workflow; it does not imply that other platforms lack agents, extensions, local models, or model choice.

| Capability | VS Code | Antigravity | Claude Desktop | Lya Studio Coder |
|---|---|---|---|---|
| Built-in code editor | Yes | Yes | Assistant-first; coding also available through Claude Code | Yes |
| Multiple model integrations | Copilot, BYOK, and supported integrations | Depends on surface and account | Claude assistant with MCP connectors | Multiple supported providers and compatible APIs |
| Local model workflow | Through supported providers or extensions | Local tools and MCP; model options vary | Local MCP extensions; inference is provided by Claude | Ollama and llama.cpp integrations |
| Agent coordination | Depends on harness and extensions | Agent-first workflows | Claude agent workflows and connected tools | COSMOS can coordinate up to four Stars |
| Long-term memory | Depends on extensions and harness | Integrations and configured context | Projects, connectors, and desktop extensions | Core5 memory engine and tools |
| Tool execution | Depends on harness and extensions | Built-in tools, MCP, skills, and permissions | Connectors and desktop extensions | Core6 kernel, MCP tools, workspace sandbox, and orchestration gates |
| Review of agent changes | Depends on workflow | Depends on permissions and workflow | Depends on tool and workflow | Isolated agent work with a review step before applying changes |

Comparison sources: [VS Code models and agent harnesses](https://code.visualstudio.com/features/models), [VS Code providers and local models](https://code.visualstudio.com/docs/agent-customization/model-providers), [Antigravity features](https://antigravity.google/docs/features/), [Antigravity MCP](https://antigravity.google/docs/mcp/), [Claude Desktop local MCP servers](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop), and [Claude connectors](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities).

## Why developers choose Lya

### Core5: long-term memory

Core5 preserves durable knowledge for AI agents. Memories are structured Markdown, can be scoped globally or by project, and are retrieved with hybrid full-text and vector search.

Compatible clients can access Core5 through MCP to load session context, search memories, read a record, or save durable knowledge. Core5 is the memory layer, not an AI model.

The Lya ecosystem includes a standalone Core5 MCP service and an integrated Core5 V2 memory capability in Lya Studio Coder. They are related parts of the memory architecture and should not be confused with the model itself.

### Core6: tools and execution

Core6 is a deterministic, plugin-based execution kernel. It exposes typed tools through MCP and connects tools to the surrounding memory architecture. It does not reason or replace the model: the connected agent decides what to ask Core6 to execute.

Inside Lya Studio Coder, Core6 tool calls pass through the IDE’s workspace sandbox and orchestration modes.

### COSMOS: a team of agents

COSMOS plans and coordinates work across specialized agents called Stars. It can route tasks to configured API models, local engines, or compatible agent CLIs.

Lya Studio Coder supports up to four agents in parallel. Agents can work in isolated project copies, and you can review proposed changes and authorship before applying them.

### CURE: recovery informed by memory

CURE monitors supported chat, editor, build, and execution workflows for recurring failures. It can surface diagnostics and previously recorded mitigations from Core5 to help an agent recover.

### Use the model that fits the task

Connect supported providers such as Claude, GPT, Gemini, DeepSeek, NVIDIA, and other compatible APIs. For local inference, configure engines such as Ollama or llama.cpp.

Available models depend on provider access, credentials, hardware, and Lya version. Choose the integration that fits your task.

## Local-first, with a clear data path

Lya Studio Coder is a Windows desktop application with local development workflows, local inference options, local memory features, and encrypted local provider credentials.

- **Local model:** requests go to the local engine you configure.
- **Hosted API:** prompts and relevant context are sent to the provider you select, under that provider’s terms.
- **Optional cloud sync:** only the sync features you configure use their cloud service.
- **Agent changes:** review proposed work before applying it. Plan mode prevents project mutations while enabled.
- **Credentials:** LSCode Keychain stores provider keys encrypted on your device.
- **Tools:** workspace file operations are subject to the IDE’s sandbox and orchestration controls.

Local-first does not mean every workflow is offline. Your model, MCP servers, and optional sync determine where data travels.

## See Lya in action

| Editor and diagnostics | COSMOS multi-agent workspace |
|---|---|
| <img src="assets/screenshots/editor.png" alt="Lya Studio Coder editor" width="420"> | <img src="assets/screenshots/cosmos.png" alt="COSMOS multi-agent workspace" width="420"> |

| Core5 memory | Providers and local models |
|---|---|
| <img src="assets/screenshots/memoria.png" alt="Core5 memory interface" width="420"> | <img src="assets/screenshots/provedores.png" alt="Model provider settings" width="420"> |

| Skills and language store | Publishing and distribution |
|---|---|
| <img src="assets/screenshots/skills.png" alt="Skills and language store" width="420"> | <img src="assets/screenshots/publisher.png" alt="Lya Publisher dashboard" width="420"> |

[Explore the full gallery and demos on the official site](https://studiocodeai.github.io/Lya-Studio-Coder/index.html).

## Built for development work

- Monaco editor with navigation, diagnostics, Git diff, and AI-assisted editing
- File explorer, search, integrated terminal, build and run workflows, and debugging support
- COSMOS missions, parallel Stars, MCP tools, reviewable changes, and mission resumption
- Hosted providers, local inference engines, and compatible agent CLIs
- Core5 memory interface and long-term memory tools
- MCP client and server support, skills, language grammars, snippets, themes, and icon themes
- Interface translations for Portuguese, English, Spanish, German, French, Japanese, Korean, Russian, and Chinese

See [Features](docs/FUNCIONALIDADES.md) for the full list.

## Get started

### Install with WinGet

~~~powershell
winget install StudioCodeAI.LyaStudioCoder
~~~

Or install from [GitHub Releases](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases/latest), the [Microsoft Store](https://apps.microsoft.com/detail/9nrw0dwtw9z8?hl=pt-BR&gl=BR), or the [Azure download portal](https://black-rock-023c8940f.6.azurestaticapps.net).

- [Quick Start](docs/QUICK_START.md)
- [Installation guide](docs/INSTALACAO.md)
- [User manual](docs/manual.html)
- [Feature reference](docs/FUNCIONALIDADES.md)
- [Changelog](CHANGELOG.md)

Lya Studio Coder currently targets Windows 10/11 x64. See the installation guide for current requirements and installer options.

## More resources

- [Official product page](https://studiocodeai.github.io/Lya-Studio-Coder/index.html)
- [Architecture diagram](docs/ARQUITETURA-LYA-STUDIO-CODER.drawio)
- [Lya Publisher in the manual](docs/manual.html#publisher)
- [Community and FAQ](COMMUNITY.md)
- [Ask a question](https://github.com/StudioCodeAI/Lya-Studio-Coder/discussions/new?category=q-a)
- [Suggest a feature](https://github.com/StudioCodeAI/Lya-Studio-Coder/discussions/new?category=feature-ideas)
- [Report a problem](https://github.com/StudioCodeAI/Lya-Studio-Coder/issues/new/choose)
- [Ko-fi](https://ko-fi.com/lyastudiocoder)

## Distribution and license

Lya Studio Coder is proprietary software, free to download for personal use and evaluation. Source code is not included in this repository. Official installers are distributed through [GitHub Releases](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases), the [Microsoft Store](https://apps.microsoft.com/detail/9nrw0dwtw9z8?hl=pt-BR&gl=BR), and the [Azure download portal](https://black-rock-023c8940f.6.azurestaticapps.net). See [LICENSE](LICENSE).

---

<div align="center">

[Download the latest version](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases/latest) · [Visit the official site](https://studiocodeai.github.io/Lya-Studio-Coder/index.html)

**One workspace. Your models. Your agents. Your control.**

[Studio Code AI](https://github.com/StudioCodeAI) · Ponta Grossa, Brazil

</div>

