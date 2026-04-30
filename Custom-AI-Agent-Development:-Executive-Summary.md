## Purpose

This guide summarizes the current landscape for building **custom AI agents**. It is intended for users who want to understand what options exist, not for detailed implementation.

This guide is **not** about interactive AI coding tools such as **Codex**, **Claude Code**, or chat-based assistants. Those tools are useful for human-in-the-loop coding and troubleshooting, but they are not the main category discussed here. The focus here is on **programmatically built agents** that can run workflows, use tools, maintain state, and operate inside controlled execution environments.

---

## The Three-Layer Agent Stack

Custom agent systems usually involve three separate layers:

```mermaid
flowchart TD
    A[Application / Business Workflow] --> B[Agent Development Framework]
    B --> C[Runtime / Execution Environment]
    C --> D[Inference Provider / Model API]

    B:::layer
    C:::layer
    D:::layer

    classDef layer fill:#f5f5f5,stroke:#333,stroke-width:1px;
````

### 1. Agent Development Framework: the “Harness”

The agent framework defines **how the agent behaves**.

It usually handles:

* tool calling
* planning loops
* memory or state
* handoffs between agents
* structured outputs
* guardrails
* workflow orchestration

Good current examples:

* [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — lightweight framework for building agentic applications and multi-agent workflows. OpenAI recently expanded the SDK with sandbox-oriented agent capabilities. ([OpenAI GitHub][1])
* [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) — programmatic access to Claude Code-style agent capabilities, including built-in tool execution. ([Claude][2])
* [Google Agent Development Kit / ADK](https://adk.dev/) — Google’s open-source framework for building, debugging, and deploying agents, with support across multiple languages. ([Adk][3])
* [LangChain Deep Agents](https://www.langchain.com/deep-agents) — LangChain’s agent harness for long-running, multi-step agents with planning, context management, and multi-agent orchestration. ([langchain.com][4])

---

### 2. Runtime Environment: where the Agent Executes

The runtime is where the agent actually runs. It provides execution, isolation, scaling, logging, state handling, permissions, and operational control.

```mermaid
flowchart LR
    A[Agent Code] --> B[Runtime]
    B --> C[Logs / Traces]
    B --> D[Tool Execution]
    B --> E[State / Memory]
    B --> F[Security Boundaries]
    B --> G[Model API Calls]
```

Current runtime categories:

#### Fully managed agent runtimes

These reduce infrastructure burden by providing the agent loop, sandboxing, execution infrastructure, and operational controls.

Examples:

* [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) — Anthropic’s managed environment for running Claude as an autonomous agent, including file access, command execution, browsing, code execution, prompt caching, and compaction. ([Claude][5])

#### Managed / cloud deployment platforms

These provide hosted deployment and operations for agents built with one or more frameworks.

Examples:

* [LangSmith Deployment](https://docs.langchain.com/langsmith/deployment) — a managed orchestration runtime for agent workloads, described as framework-agnostic and usable with LangGraph or other frameworks. ([LangChain Docs][6])

#### Self-hosted or Kubernetes-native platforms

These are useful when teams need tighter control over infrastructure, networking, data boundaries, or cluster-native operations.

Examples:

* [kagent](https://kagent.dev/docs/kagent) — Kubernetes-native agent platform for building, deploying, and managing AI agents in Kubernetes environments. ([kagent.dev][7])
* [Langfuse](https://langfuse.com/blog/2024-07-ai-agent-observability-with-langfuse) — best categorized as **observability, tracing, evaluation, prompt management, and debugging**, not as the primary runtime. It can support production agent operations but does not replace the execution environment itself. ([Langfuse][8])

---

### 3. Inference Provider: the Model Backend

The inference provider supplies the actual model used by the agent.

The same agent framework can often call different providers, and the same model family may be available through multiple access paths.

```mermaid
flowchart TD
    A[Agent Framework] --> B{Inference Access Path}
    B --> C[Direct Model API]
    B --> D[Cloud Provider Model Platform]
    B --> E[Model Gateway / Router]

    C --> C1[OpenAI API]
    C --> C2[Anthropic API]
    C --> C3[Google Gemini API]

    D --> D1[Amazon Bedrock]
    D --> D2[Azure OpenAI / Microsoft Foundry]
    D --> D3[Google Vertex AI]

    E --> E1[OpenRouter or similar gateway]
```

Common options:

#### Direct provider APIs

* [OpenAI API](https://platform.openai.com/)
* [Anthropic API](https://platform.claude.com/)
* [Google Gemini API](https://ai.google.dev/)

#### Cloud provider model platforms

* [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-claude.html) — supports Anthropic Claude models through AWS-managed infrastructure. ([AWS Documentation][9])
* [Claude on Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock) — Anthropic documents Bedrock as a supported Claude access path. ([Claude][10])
* [Azure OpenAI in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/working-with-models) — provides OpenAI model access through Azure infrastructure, with model availability varying by region and deployment. ([Microsoft Learn][11])
* [Claude on Google Vertex AI](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude) — provides Anthropic Claude models as managed APIs through Vertex AI. ([Google Cloud Documentation][12])

#### Model gateways / routers

* [OpenRouter](https://openrouter.ai/docs/guides/get-started/for-providers) — a model routing and marketplace layer that can abstract access across multiple providers. Useful for experimentation, fallback routing, or avoiding hard-coding a single provider. ([OpenRouter][13])

---

## Recommended Example Set

For a high-level user guide, the strongest current examples are:

| Category                         | Recommended Examples                                                   |
| -------------------------------- | ---------------------------------------------------------------------- |
| Interactive tools, out of scope  | Codex, Claude Code, ChatGPT                                            |
| Agent frameworks                 | OpenAI Agents SDK, Claude Agent SDK, Google ADK, LangChain Deep Agents |
| Fully managed runtime            | Claude Managed Agents                                                  |
| Managed deployment runtime       | LangSmith Deployment                                                   |
| Kubernetes/self-managed platform | kagent                                                                 |
| Observability / evals            | Langfuse, LangSmith                                                    |
| Direct inference providers       | OpenAI, Anthropic, Google                                              |
| Cloud inference platforms        | Amazon Bedrock, Azure OpenAI / Microsoft Foundry, Google Vertex AI     |
| Model gateway                    | OpenRouter                                                             |

---

## Key Takeaways

* The **agent framework** is the harness: it defines agent behavior, tool use, orchestration, and control flow.
* The **runtime environment** is where the agent executes: it provides isolation, scaling, state, monitoring, and operational controls.
* The **inference provider** is the model backend: it supplies the LLM used by the agent.
* These layers are composable. For example, a team could build with **OpenAI Agents SDK**, run in a self-managed Kubernetes environment with **Langfuse** for tracing, and call **Claude through Amazon Bedrock**.
* Tool choice should be driven by security, data boundaries, operational ownership, model access, cost, and how much infrastructure the team wants to manage.

```
[1]: https://openai.github.io/openai-agents-python/?utm_source=chatgpt.com "OpenAI Agents SDK"
[2]: https://code.claude.com/docs/en/agent-sdk/overview?utm_source=chatgpt.com "Agent SDK overview - Claude Code Docs"
[3]: https://adk.dev/?utm_source=chatgpt.com "Agent Development Kit (ADK) - Agent Development Kit (ADK)"
[4]: https://www.langchain.com/deep-agents?utm_source=chatgpt.com "LangChain Deep Agents: Build Agents for Complex, Multi-Step Tasks"
[5]: https://platform.claude.com/docs/en/managed-agents/overview?utm_source=chatgpt.com "Claude Managed Agents overview - Claude API Docs"
[6]: https://docs.langchain.com/langsmith/deployment?utm_source=chatgpt.com "LangSmith Deployment - Docs by LangChain"
[7]: https://kagent.dev/docs/kagent?utm_source=chatgpt.com "Kagent Documentation"
[8]: https://langfuse.com/blog/2024-07-ai-agent-observability-with-langfuse?utm_source=chatgpt.com "AI Agent Observability, Tracing & Evaluation with Langfuse"
[9]: https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-claude.html?utm_source=chatgpt.com "Anthropic Claude models - Amazon Bedrock"
[10]: https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock?utm_source=chatgpt.com "Claude in Amazon Bedrock - Claude API Docs"
[11]: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/working-with-models?utm_source=chatgpt.com "Azure OpenAI in Microsoft Foundry Models working with models ..."
[12]: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude?utm_source=chatgpt.com "Anthropic's Claude models | Generative AI on Vertex AI | Google Cloud ..."
[13]: https://openrouter.ai/docs/guides/get-started/for-providers?utm_source=chatgpt.com "Provider Integration - Add Your Models to OpenRouter"
```