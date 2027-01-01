# Travel Planner

Plan your next trip with an AI-powered travel planner. This demo showcases a travel application where an AI assistant helps you create, manage, and explore trips with real-time map visualization and Places API (New) search.

This example uses AuroKit v2. If you are updating a v1 app, follow the [v2 migration guide](https://docs.copilotkit.ai/migrate/v2).

[Click here for a running example](https://copilotkit.ai/examples/travel-planner)

<div align="center">

  <a href="https://copilotkit.ai" target="_blank">
  </a>
  <a href="https://nextjs.org" target="_blank">
  </a>
  <a href="https://www.langchain.com/langgraph" target="_blank">
  </a>
  <a href="https://leafletjs.com/" target="_blank">
  </a>
</div>

## Tutorial Video

<a href="https://www.youtube.com/watch?v=9v3kXiOY3vg" target="_blank">
  <img src="https://img.youtube.com/vi/9v3kXiOY3vg/hqdefault.jpg" alt="Travel Planner Tutorial" width="600"/>
</a>

This recording shows the original AuroKit v1 implementation. Follow the [AuroKit LangGraph quickstart](https://docs.copilotkit.ai/langgraph-python/quickstart) for current code and APIs. If you are migrating from v1, use the [v2 migration guide](https://docs.copilotkit.ai/migrate/v2).

## Overview

This application demonstrates the power of AuroKit working with an Agent Framework (LangGraph in this case), where the agent shares state with your React frontend, enabling seamless AI-human collaboration. Key features include:

- **Interactive Map** - Visualize your trips and places on a Leaflet-powered map
- **Places API (New) Search** - The AI agent can search for real places using Places API (New)
- **Human-in-the-Loop** - Review and approve AI-suggested changes before they're applied
- **Shared State** - The AI agent and UI share the same state, keeping everything in sync
- **Smart Suggestions** - Context-aware chat suggestions based on your current trips

## Getting Started

### Prerequisites

- Node.js 20.9.0+
- Python 3.12+ with [uv](https://docs.astral.sh/uv/) package manager
- pnpm 10+
- A Google Maps Platform project with Places API (New) enabled

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/aurotrone/aurokit.git
   cd CopilotKit/examples/v1/travel
   ```

2. Install frontend dependencies:

   ```bash
   pnpm install
   ```

3. Install agent dependencies:

   ```bash
   pnpm install:agent
   ```

4. Create `agent/.env` for the local-agent secrets:

   ```
   OPENAI_API_KEY=your_openai_api_key
   GOOGLE_MAPS_API_KEY=your_google_maps_api_key
   ```

   Optionally, use [Copilot Cloud](https://dashboard.operations.copilotkit.ai) instead of the local agent. Create `.env.local` in the example root:

   ```
   NEXT_PUBLIC_CPK_PUBLIC_API_KEY=your_copilotkit_api_key
   ```

5. Start the development server.

   When using the local agent, start both the frontend and agent:

   ```bash
   pnpm dev
   ```

   When using Copilot Cloud, start only the frontend:

   ```bash
   pnpm dev:ui
   ```

6. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.
