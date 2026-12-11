# Agent Barn

> Self-hosted control plane that puts AI agents in your team's chat (Slack, Teams, Telegram, Discord), runs OpenClaw and Hermes runtimes on your own Kubernetes cluster, and records every conversation, tool call, log and cost.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [agentbarn.dev](https://agentbarn.dev) |
| **Repository** | [github.com/aai-labs/agent-barn](https://github.com/aai-labs/agent-barn) |
| **Status** | `Active` — shipping; repository last updated 2026-12 |
| **Openness** | `Open source (Apache-2.0)` |
| **Deployment** | `Self-hosted` — Helm chart / Helmfile into your own Kubernetes namespace, with PostgreSQL in the same namespace |
| **First release** | Unknown |
| **Last release / commit** | 2026-12 |
| **Language / Stack** | Python (control plane), Helm charts, PostgreSQL; LiteLLM proxy for model access |
| **License** | Apache-2.0 |

## What It Does

Agent Barn is the layer between a team and its agents. People talk to agents where they already work — Slack, Microsoft Teams, Telegram or Discord — instead of a separate chat UI, and agents act on connected tools such as Jira, GitHub and Confluence through scoped credentials. Underneath, it runs agent runtimes (OpenClaw and Hermes) on the customer's own Kubernetes cluster, so the control plane, the database, the model proxy and the agents all stay in the customer's namespace. Every conversation, tool call, log line and cost record is captured, which is what makes the setup reviewable after the fact rather than a black box.

## Key Mechanisms

- **Chat-as-interface**: each agent gets a role and a connection to one or more chat channels, so a request arrives as a message and the answer comes back in the same thread.
- **Per-agent model key and cost attribution**: each agent gets its own virtual key on a LiteLLM proxy running in your namespace, so token spend is attributable per agent and per organization instead of arriving as one invoice line.
- **Runtime choice on your cluster**: OpenClaw and Hermes run side by side under the same control plane, with runtime selection and boundaries documented rather than hard-coded.
- **Scoped tool credentials**: connections carry their own credentials, so an agent's reach into Jira, GitHub or Confluence is bounded by what that connection was granted.

## Agent Architecture

- **Agent model**: Multi-agent with human-in-loop
- **Coordination mechanism**: chat channels route requests to agents; each agent run records its steps, tool calls and output; connections mediate access to external systems
- **Human oversight**: approval before irreversible actions (for example, reviewing a draft Jira task before creation), scoped credentials per connection, and a recorded trail of every conversation and tool call

## Data & Storage Model

- **Primary store**: PostgreSQL inside your own Kubernetes namespace
- **Data portability**: the database is yours; it is a standard PostgreSQL instance you operate, so the data can be exported with ordinary database tooling
- **Offline capability**: the control plane runs entirely on your cluster; agents still need outbound access to whichever model providers you route through your LiteLLM proxy
- **Vendor lock-in risk**: **Low** — Apache-2.0, self-hosted, no hosted dependency and no paid-only tier

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Open source / self-hosted | $0 | No paid tier; you pay only your own infrastructure and model usage |

## Ecosystem & Integrations

- **Chat**: Slack, Microsoft Teams, Telegram, Discord; email as an agent channel
- **Tools**: Jira, GitHub, Confluence and other systems connected through per-agent credentials
- **Runtime**: OpenClaw and Hermes
- **API / extensibility**: control plane runs on Kubernetes via Helm; configuration and connections are managed from the control plane
- **Community**: [Discord](https://discord.gg/A3vJF5ZKnu)

## Screenshots / Demo

- [Workflow run view](https://github.com/aai-labs/agent-barn/blob/main/docs/features/agent-workflows/evidence/af-389/05-completed.png)
- Demo video: Unknown

## References

- [Guides and quickstart](https://agentbarn.dev/guides)
- [Workflow walkthroughs](https://github.com/aai-labs/agent-barn/blob/main/docs/use-cases.md)
- [Architecture: system map](https://github.com/aai-labs/agent-barn/blob/main/docs/architecture/system-map.md)

---

*Page maintained by: @aai-labs. Last verified: 2026-12.*
