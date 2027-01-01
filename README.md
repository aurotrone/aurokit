# AuroKit

**[Docs](https://docs.copilotkit.ai)**

**AuroKit is the open-source stack for putting AI agents in front of real users.** Bring the agent you already built, on any framework, and give it chat, generative UI, shared state, and human-in-the-loop in React, Angular, Vue, React Native, Slack, and Microsoft Teams.

Your agent handles reasoning and execution. AuroKit turns its work into a product experience. Events stream over **[AG-UI](https://github.com/ag-ui-protocol/ag-ui)**, the open Agent-User Interaction protocol, so the agent can show its work as it happens, read what the user is looking at, call tools that render UI, and pause for a person to approve the next step. Your agent logic stays the same on every surface.

## Quick start

**Let your coding agent do it.** Paste this prompt into Claude Code, Cursor, Codex, or any coding agent running in your project. It inspects your app and walks you through the integration.

```text
Help me get started with AuroKit. From the root of my project, run this
command and follow the instructions:

npx --yes copilotkit@latest onboard start
```

**Start a new project.** Scaffolds a fresh app in its own directory. It won't touch an app you already have.

```bash
npx copilotkit@latest create
```

**Give your coding agent the skills.** Helps it build features and debug issues once you're set up ([learn more](https://docs.copilotkit.ai/build-with-agents?ref=github_readme)).

```bash
npx copilotkit@latest skills install
```

<details>
<summary><b>Prefer to wire it up by hand? Here's a Next.js app in three files.</b></summary>

<br />

```bash
npm install @copilotkit/react-core @copilotkit/runtime
```

```bash
# .env.local
OPENAI_API_KEY=your_openai_api_key
```

```ts
// app/api/copilotkit/[[...slug]]/route.ts
import {
  CopilotRuntime,
  createCopilotRuntimeHandler,
  BuiltInAgent,
} from "@copilotkit/runtime/v2";

const runtime = new CopilotRuntime({
  agents: { default: new BuiltInAgent({ model: "openai:gpt-6-luna" }) },
});

const handler = createCopilotRuntimeHandler({
  runtime,
  basePath: "/api/copilotkit",
});
export { handler as GET, handler as POST, handler as PATCH, handler as DELETE };
```

```tsx
// app/page.tsx
"use client";
import { CopilotKitProvider, CopilotSidebar } from "@copilotkit/react-core/v2";
import "@copilotkit/react-core/v2/styles.css";

export default function Page() {
  return (
    <CopilotKitProvider runtimeUrl="/api/copilotkit">
      <main>
        <h1>Your App</h1>
        <CopilotSidebar />
      </main>
    </CopilotKitProvider>
  );
}
```

Already running LangGraph, CrewAI, Mastra, or another framework? Swap the Built-in Agent for yours using that framework's [quickstart](https://docs.copilotkit.ai/quickstart?ref=github_readme).

</details>

## How it works

Your agent handles reasoning and execution. AuroKit turns its work into a product experience: it shows the agent's work as it happens, reads what the user is looking at, calls tools that render UI, and pauses for a person to approve the next step, over the same AG-UI event stream on every surface.

## What you can build

| Feature | What it does |
| --- | --- |
| **[Chat components](https://docs.copilotkit.ai/prebuilt-components?ref=github_readme)** | Start with a working chat, replace the parts you need with slots, or go fully Headless UI. |
| **[Generative UI](https://docs.copilotkit.ai/concepts/generative-ui-overview?ref=github_readme)** | Agents render real UI, from your own components to A2UI specs to sandboxed MCP Apps. |
| **[Shared state](https://docs.copilotkit.ai/shared-state?ref=github_readme)** | One state layer that both the agent and your UI read and write in real time. |
| **[Human-in-the-loop](https://docs.copilotkit.ai/human-in-the-loop?ref=github_readme)** | Agents pause for input, confirmation, or edits before they act. |
| **[Frontend tools](https://docs.copilotkit.ai/frontend-tools?ref=github_readme)** | Let the agent take actions inside your app, with your code doing the work. |
| **[AG-UI Streams](https://docs.copilotkit.ai/threads?ref=github_readme)** | Conversations that survive reloads, devices, and sessions, with generative UI intact. |
| **[Voice](https://docs.copilotkit.ai/voice?ref=github_readme)** and **[WebMCP](https://docs.copilotkit.ai/webmcp?ref=github_readme)** | Talk to your agent, and expose your app's actions to browser agents. |
| **[Inspector](https://docs.copilotkit.ai/inspector?ref=github_readme)** | A localhost overlay that shows threads, agents, and learning as you build. |

### Full control with `useAgent`

Every component is built on hooks you can use directly. `useAgent` sits right on top of AG-UI and gives you programmatic control of the agent connection.

```tsx
import { useAgent } from "@copilotkit/react-core/v2";

function CityPicker() {
  const { agent } = useAgent({ agentId: "my_agent" });

  return (
    <div>
      <h1>{agent.state.city}</h1>
      <button onClick={() => agent.setState({ city: "NYC" })}>Set city</button>
    </div>
  );
}
```

More in the [programmatic control docs](https://docs.copilotkit.ai/programmatic-control?ref=github_readme).

### Generative UI, three ways

| Type | The agent... | Built on |
| --- | --- | --- |
| **[Controlled](https://docs.copilotkit.ai/concepts/generative-ui-overview?ref=github_readme)** | picks from components you registered | AG-UI tool calls and state |
| **[Declarative](https://docs.copilotkit.ai/generative-ui/a2ui?ref=github_readme)** | describes UI as a structured spec your app renders | A2UI |
| **[Open-ended](https://docs.copilotkit.ai/generative-ui/mcp-apps?ref=github_readme)** | ships a full interface that runs in a sandbox | MCP Apps |

Want to go deeper? The [Generative UI educational repo](https://github.com/aurotrone/aurokit/tree/main/examples/showcases/generative-ui) walks through all three.

## Works with your stack

One agent backend. Every frontend.

| Surface | Status | Get started |
| --- | --- | --- |
| React / Next.js | GA | [Quickstart](https://docs.copilotkit.ai/quickstart?ref=github_readme) |
| Angular | Supported | [Quickstart](https://docs.copilotkit.ai/angular?ref=github_readme) |
| Vue | Supported | [Quickstart](https://docs.copilotkit.ai/vue?ref=github_readme) |
| React Native | Supported | [Quickstart](https://docs.copilotkit.ai/react-native?ref=github_readme) |
| Slack / Microsoft Teams | GA on cloud-hosted Intelligence | [Slack](https://docs.copilotkit.ai/slack?ref=github_readme) - [Teams](https://docs.copilotkit.ai/teams?ref=github_readme) |
| Discord / WhatsApp | Channels SDK adapters | [Channels](https://docs.copilotkit.ai/intelligence/channels?ref=github_readme) |
| Google Chat / iMessage / SMS | On the roadmap | [Channels](https://docs.copilotkit.ai/intelligence/channels?ref=github_readme) |

**Agent frameworks.** [LangGraph](https://docs.copilotkit.ai/langgraph-python?ref=github_readme) - [Deep Agents](https://docs.copilotkit.ai/deepagents?ref=github_readme) - [CrewAI](https://docs.copilotkit.ai/crewai-crews?ref=github_readme) - [Mastra](https://docs.copilotkit.ai/mastra?ref=github_readme) - [Google ADK](https://docs.copilotkit.ai/google-adk?ref=github_readme) - [PydanticAI](https://docs.copilotkit.ai/pydantic-ai?ref=github_readme) - [Microsoft Agent Framework](https://docs.copilotkit.ai/ms-agent-python?ref=github_readme) - [AWS Strands](https://docs.copilotkit.ai/strands?ref=github_readme) - [Claude Agent SDK](https://docs.copilotkit.ai/claude-sdk-python?ref=github_readme) - [LlamaIndex](https://docs.copilotkit.ai/llamaindex?ref=github_readme) - [Agno](https://docs.copilotkit.ai/agno?ref=github_readme) - [AG2](https://docs.copilotkit.ai/ag2?ref=github_readme) - [A2A](https://docs.copilotkit.ai/a2a?ref=github_readme) - or AuroKit's [Built-in Agent](https://docs.copilotkit.ai/quickstart?ref=github_readme).

## Intelligence and learning

Most agents plateau at launch quality. AuroKit ships the production layer as first-class modules you can run cloud-connected or self-hosted in your own cluster:

- **[Continual Learning](https://docs.copilotkit.ai/learning?ref=github_readme)**: real use of your app becomes evidence-backed insights, then Skills you review and publish. Every learned behavior traces back to its source.
- **[AG-UI Streams](https://docs.copilotkit.ai/threads?ref=github_readme)**: conversations pick up where users left off, with messages, generative UI, and live runs restored as they were.
- **[User Memories](https://docs.copilotkit.ai/intelligence/memories?ref=github_readme)**: durable facts and preferences carried across conversations, recalled semantically.
- **[Product Analytics](https://docs.copilotkit.ai/intelligence/analytics?ref=github_readme)**: see what users ask for, what agents do, and where people get value.
- **[Channels](https://docs.copilotkit.ai/intelligence/channels?ref=github_readme)**: Slack and Microsoft Teams infrastructure for the agent you already built.
- **[Self-hosted](https://docs.copilotkit.ai/intelligence/self-hosting?ref=github_readme)**: the same platform inside your Kubernetes cluster, VPC, or air-gapped environment.

## The Aurotrone agent family

AuroKit is part of the Aurotrone agent family. Each project is MIT licensed and lives in its own repository:

- **[AuroBot](https://github.com/aurotrone/auro-bot)**: an open-source agent workspace; every AI coworker gets a computer of its own, with a browser, files, and tools.
- **[AuroDots](https://github.com/aurotrone/auro-dots)**: always-on coworkers for text, calls, and Slack.
- **[AuroFuse](https://github.com/aurotrone/auro-fuse)**: a personal agent for iOS, Android, and web.
- **[AuroTag](https://github.com/aurotrone/auro-tag)**: an on-call triage bot for Slack and Teams.

## AG-UI: the Agent-User Interaction protocol

AG-UI is the open, event-based protocol that connects agents to the people using them. MCP connects agents to tools, A2A connects agents to each other, and AG-UI connects them to your users. AuroKit is built on it, and it has first-party integrations across LangChain, CrewAI, Mastra, PydanticAI, Google ADK, AWS, Microsoft, and more.

```bash
npx create-ag-ui-app my-agent-app
```

**[Explore AG-UI on GitHub](https://github.com/ag-ui-protocol/ag-ui)**

## Contributing

Thanks for your interest in contributing to AuroKit! We value every contribution, whether it's code, docs, a demo app, or spreading the word.

- **Code:** start with [CONTRIBUTING.md](./CONTRIBUTING.md).
- **Docs:** see the [docs contribution guide](https://docs.copilotkit.ai/contributing/docs-contributions?ref=github_readme).

## License

The source code in this repository is available under the [MIT License](./LICENSE).
