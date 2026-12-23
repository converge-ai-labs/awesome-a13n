# Awesome Agent Foundation (a13n)

A curated directory of App plugins, clients, integrations, projects, runnable examples, and tools for [Agent Foundation (a13n)](https://github.com/converge-ai-labs/agent-foundation).

Built a plugin, client, integration, workflow, or project with a13n? [Suggest a resource](https://github.com/converge-ai-labs/awesome-a13n/issues/new?template=suggest-a-resource.yml) or [add it with a pull request](CONTRIBUTING.md).

[Documentation](https://a13n.dev/docs/) · [Official examples](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples)

## Contents

- [App Plugins](#app-plugins)
  - [Service App Plugins](#service-app-plugins)
  - [Harness UI Plugins](#harness-ui-plugins)
- [Clients & Apps](#clients--apps)
- [Integrations](#integrations)
- [Projects](#projects)
- [Examples & Recipes](#examples--recipes)
  - [Official](#official)
  - [Community](#community)
- [SDKs & Tools](#sdks--tools)
- [Contributing](#contributing)

## App Plugins

Installable extensions for a13n Service and a13n Harness UI. Plugins run with host process permissions and listed projects are not security-reviewed or endorsed by this directory; review third-party packages before installing them.

### Service App Plugins

**Build your own:** Start with the [App plugin authoring guide](https://github.com/converge-ai-labs/agent-foundation/blob/main/docs/a13n-service/app-plugins.md) and the [Cookiecutter template](https://github.com/converge-ai-labs/agent-foundation/tree/template/app-plugin) for full-stack, frontend-only, or backend-only projects.

- [a13n-anycap](https://github.com/saurlax/a13n-anycap) by [saurlax](https://github.com/saurlax) — Expose AnyCap media generation, media understanding, web/social search, Drive/Page, and collaboration tools to Service agents with workspace API keys and approval controls. [Install](https://github.com/saurlax/a13n-anycap#install) from source (tested with a13n Service `0.3.2` and AnyCap CLI `0.6.6`). Apache-2.0.
- [a13n-channels](https://github.com/saurlax/a13n-channels) by [saurlax](https://github.com/saurlax) — Connect messaging platforms and event sources (QQ, Feishu, WeChat, WeCom, DingTalk, Discord, Telegram, Slack, MQTT, and GitHub) in Console, route incoming messages to agents, and let agents read permitted history and reply in the source channel. Available on PyPI (`a13n-channels`) or [build and install](https://github.com/saurlax/a13n-channels#build-and-install) from source against Service `1.2.0` ([pinned Service commit](https://github.com/saurlax/a13n-channels/blob/main/.service-ref)). Upstream license not specified.
- [a13n-claw](https://github.com/Wh1isper/a13n-claw) by [Wh1isper](https://github.com/Wh1isper) — Turn a13n Service agents into always-on, event-driven assistants with a durable PostgreSQL Inbox for Feishu/Lark, GitHub, cron schedules, and HTTP input, backed by a persistent sandbox Environment, Memory Space, optional Browser, and asynchronous workers in Console. [Quickstart](https://github.com/Wh1isper/a13n-claw#run-claw) with Docker Compose / GHCR or PyPI (`a13n-claw`, targets `a13n-service>=1.1.0,<1.2.0`), and [documentation](https://a13n-claw.wh1isper.top/docs/). BSD-3-Clause.

### Harness UI Plugins

- [a13n-harness-ui-github-app](https://github.com/saurlax/a13n-harness-ui-github-app) by [saurlax](https://github.com/saurlax) — Independent GitHub App user-authorization Connector (Device Flow and GitHub Remote MCP) for Harness UI (`a13n-harness-ui>=0.37.6,<0.38`; note that Harness UI also ships a built-in GitHub connector). [Load into Harness UI](https://github.com/saurlax/a13n-harness-ui-github-app#load-into-ahui). Upstream license not specified.
- [a13n-pet](https://github.com/saurlax/a13n-pet) by [saurlax](https://github.com/saurlax) — Multi-pet chibi desktop companion (`a13n-chan`), sidebar Pets manager, and Strawberry Letter theme App Plugin for Harness UI (`a13n-harness-ui>=0.54,<0.55`). [Try from PyPI or source](https://github.com/saurlax/a13n-pet#try-it). Upstream license not specified.

## Clients & Apps

Desktop and mobile clients for running or connecting to a13n Harness UI. Review third-party installers and local runtime permissions before use.

- [a13n Desktop](https://github.com/saurlax/a13n-desktop) by [saurlax](https://github.com/saurlax) — Native macOS and Windows desktop window (Qt) and App Plugin for Harness UI (`a13n-harness-ui>=0.63,<0.65`) with an embedded Local Browser panel for interactive local agents, always-on-top mode, and in-app updates. [Install](https://github.com/saurlax/a13n-desktop#getting-started) from prerelease installers, PyPI (`a13n-desktop`), or source. Upstream license not specified.
- [a13n Go](https://github.com/saurlax/a13n-go) by [saurlax](https://github.com/saurlax) — Android 11+ (ARM64) client for Harness UI supporting local on-device execution (Debian via `tawcroot`) and remote HTTPS servers, native chat and Web UI switching, and Live Mobile realtime voice with accessibility cross-app control. [Build from source](https://github.com/saurlax/a13n-go#development) (no prebuilt APK release yet). Upstream license not specified.

## Integrations

External bridges and gateways connecting third-party platforms to a13n Service.

- [a13n for AstrBot](https://github.com/saurlax/astrbot_plugin_a13n) by [saurlax](https://github.com/saurlax) — Route AstrBot (4.29.4+) text conversations to a13n Service `/api/v1` agents through a loopback Dify-compatible bridge with persistent Thread mapping. [Setup](https://github.com/saurlax/astrbot_plugin_a13n#setup). AGPL-3.0.
- [Channel Gateway](https://github.com/saurlax/channel-gateway) by [saurlax](https://github.com/saurlax) — Standalone multi-channel communication gateway (OneBot v11, QQ, WeChat, Slack, Feishu/Lark, Discord, and GitHub) with an a13n Service adapter and scoped MCP tools (single-process prototype). [Run from source](https://github.com/saurlax/channel-gateway#run-from-source). Apache-2.0.

## Projects

Standalone applications and domain agents built with a13n.

- [a13n Cyber](https://github.com/saurlax/a13n-cyber) by [saurlax](https://github.com/saurlax) — Autonomous security-task agent CLI and TSecBench evaluation runner built on a13n Harness (`a13n-harness==0.11.1`) with workspace tools, procedural skills, and optional MCP/Ghidra integration. [Work from source](https://github.com/saurlax/a13n-cyber#work-from-source). Upstream license not specified.

## Examples & Recipes

### Official

- [Agent application](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples/agent-app) — Run an offline streaming chat with Harness and resume the same conversation after a restart.
- [Environment Providers](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples/environment-provider) — Construct or re-enter Local, Docker, E2B, and Envd (stdio, HTTP, reverse WebSocket) Environments without an Agent or model.
- [Harness UI Connectors](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples/harness-ui-connectors) — Add a trusted local periodic Connector to Harness UI with structured setup, plugin-owned rule matching, and atomic Bot ingress.
- [MCP Apps counter](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples/mcp-apps) — Open an interactive tool result in Harness UI and see how MCP interactions retain state between calls.
- [Plugins](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples/plugins) — Compose custom Capabilities, middleware, Environment Providers, and Run extensions via installed entry points or explicit code.
- [Provider plugin](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples/provider-plugin) — Package and load an Environment Provider (`ProviderManifest`) as a separate Python distribution.
- [Reports App](https://github.com/converge-ai-labs/agent-foundation/tree/main/examples/service-app-plugin) — Build a Service App wheel with a reporting page, settings, and a workspace home view, using demo data.

### Community

- [a13n-demo](https://github.com/jagdeepm/a13n-demo) by [jagdeepm](https://github.com/jagdeepm) — Minimal Harness starter plus a Kubernetes SRE agent lab featuring runbook Skills, approvals, sandboxed shell, subagent, read-only Kubernetes MCP, and a 7-scenario `kind` cluster (`a13n-harness` `0.33.0`). [Start with the SRE guide](https://github.com/jagdeepm/a13n-demo/blob/main/sre/README.md). Upstream license not specified.

## SDKs & Tools

Official clients for a13n Service:

- [Go SDK](https://github.com/converge-ai-labs/a13n-sdk-go)
- [Python SDK](https://github.com/converge-ai-labs/a13n-sdk-python)
- [Rust SDK and CLI](https://github.com/converge-ai-labs/a13n-sdk-rust) — Includes the remote `a13n-service-cli`.
- [TypeScript SDK](https://github.com/converge-ai-labs/a13n-sdk-typescript)

## Contributing

[Suggest a resource](https://github.com/converge-ai-labs/awesome-a13n/issues/new?template=suggest-a-resource.yml) or follow the [contribution guide](CONTRIBUTING.md). For a project or case study, tell us what you built, how you used a13n, and what someone can try or learn from it.

## License

This directory is licensed under the [MIT License](LICENSE). Linked projects and resources retain their own licenses.
