# Component Diagram

## High-Level Architecture

```mermaid
graph TB
    subgraph "End Users"
        BU[Business Users<br/>Browser]
        DEV[Developers<br/>Terminal]
    end

    subgraph "Frontend — React SPA"
        direction TB
        RT[TanStack Router<br/>Pages & Layouts]
        UI[Chat UI Components<br/>Messages, Input, Side Panel]
        HK[Hooks<br/>use-agent, use-side-panel, etc.]
        ST[State Management<br/>Zustand Stores]
        QR[React Query<br/>Server State Cache]
        TRPC_C[tRPC Client]
        AI_R[@ai-sdk/react<br/>Streaming UI]
    end

    subgraph "Backend — Fastify + tRPC"
        direction TB

        subgraph "API Layer"
            TRPC_S[tRPC Router<br/>chat, project, user, memory,<br/>story, usage, skill, mcp, ...]
            HTTP[HTTP Routes<br/>/api/agent, /auth, /c,<br/>/slack, /teams]
            MW[Middleware<br/>Auth, CORS, Body Parsing]
        end

        subgraph "Business Logic"
            AGTH[Agent Handler<br/>Message routing, chat creation]
            AGTS[Agent Service<br/>Model resolution, tool context]
            SVC[Services<br/>Compaction, Memory, MCP,<br/>Skill, Slack, Teams, Email]
        end

        subgraph "AI / Agent Engine"
            AGENT[Vercel AI SDK Agent<br/>Tool-loop streaming]
            PROV[LLM Providers<br/>Anthropic, OpenAI, Google,<br/>Mistral, Azure, Bedrock, ...]
            TOOLS[Agent Tools<br/>execute-sql, execute-python,<br/>grep, read, display-chart,<br/>web-search, suggest-follow-ups]
            MEM[Memory & Compaction<br/>LLM-based extraction]
        end

        subgraph "Data Layer"
            QRY[Queries<br/>chat, project, user,<br/>organization, memory, usage]
            ORM[Drizzle ORM<br/>Dual schema]
        end

        AUTH[better-auth<br/>GitHub & Google OAuth]
    end

    subgraph "Shared Package — @nao/shared"
        TOOL_DEF[Tool Definitions<br/>execute-sql, grep, read,<br/>display-chart, story, ...]
        TYPES_S[Shared Types<br/>UserRole, Filters]
        UTIL_S[Utilities<br/>citation, mentions, pluralize]
    end

    subgraph "CLI — nao-core (Python)"
        direction TB
        CLI_CMD[Commands<br/>init, sync, chat, debug, upgrade]
        CLI_CFG[Config<br/>Databases, LLM, Repos,<br/>Slack, Skills, Notion]
        CLI_CTX[Context<br/>Project runtime context]
        CLI_SYNC[Sync Engine<br/>Data source synchronization]
        CLI_AUTH[Auth & Tracking]
    end

    subgraph "Databases"
        SQLITE[(SQLite<br/>Development)]
        PG[(PostgreSQL<br/>Production)]
    end

    subgraph "External Services"
        LLM_EXT[LLM APIs<br/>Anthropic, OpenAI,<br/>Google, Mistral, ...]
        MCP_EXT[MCP Servers<br/>Dynamic Tools]
        SLACK_EXT[Slack]
        TEAMS_EXT[Microsoft Teams]
        USER_DB[(User Databases<br/>Postgres, BigQuery,<br/>Snowflake, ClickHouse, ...)]
    end

    %% User connections
    BU -->|Browser| RT
    DEV -->|Terminal| CLI_CMD

    %% Frontend internal flow
    RT --> UI
    UI --> HK
    HK --> ST
    HK --> QR
    QR --> TRPC_C
    HK --> AI_R

    %% Frontend to Backend
    TRPC_C -->|/api/trpc| TRPC_S
    AI_R -->|SSE /api/agent| HTTP

    %% Backend API to logic
    HTTP --> MW --> AGTH
    TRPC_S --> MW
    TRPC_S --> SVC
    TRPC_S --> QRY
    AGTH --> AGTS
    AGTS --> AGENT

    %% Agent engine
    AGENT --> PROV
    AGENT --> TOOLS
    AGENT --> MEM
    PROV -->|API calls| LLM_EXT

    %% Tools & services to data
    TOOLS --> QRY
    TOOLS -->|SQL execution| USER_DB
    SVC --> QRY
    SVC --> MCP_EXT
    SVC --> SLACK_EXT
    SVC --> TEAMS_EXT

    %% Data layer
    QRY --> ORM
    ORM --> SQLITE
    ORM --> PG
    AUTH --> ORM

    %% Shared package usage
    TOOL_DEF -.->|imported by| AGTS
    TOOL_DEF -.->|imported by| UI
    TYPES_S -.->|imported by| TRPC_C
    TYPES_S -.->|imported by| TRPC_S

    %% CLI connections
    CLI_CMD --> CLI_CFG
    CLI_CMD --> CLI_SYNC
    CLI_CMD --> CLI_CTX
    CLI_SYNC -->|Data ingestion| USER_DB
    CLI_AUTH -->|Analytics| LLM_EXT

    %% Styling
    classDef frontend fill:#3b82f6,stroke:#1d4ed8,color:#fff
    classDef backend fill:#8b5cf6,stroke:#6d28d9,color:#fff
    classDef shared fill:#f59e0b,stroke:#d97706,color:#fff
    classDef cli fill:#10b981,stroke:#059669,color:#fff
    classDef db fill:#6b7280,stroke:#4b5563,color:#fff
    classDef ext fill:#ef4444,stroke:#dc2626,color:#fff
    classDef user fill:#e5e7eb,stroke:#9ca3af,color:#111

    class RT,UI,HK,ST,QR,TRPC_C,AI_R frontend
    class TRPC_S,HTTP,MW,AGTH,AGTS,SVC,AGENT,PROV,TOOLS,MEM,QRY,ORM,AUTH backend
    class TOOL_DEF,TYPES_S,UTIL_S shared
    class CLI_CMD,CLI_CFG,CLI_CTX,CLI_SYNC,CLI_AUTH cli
    class SQLITE,PG,USER_DB db
    class LLM_EXT,MCP_EXT,SLACK_EXT,TEAMS_EXT ext
    class BU,DEV user
```

## Component Summary

| Component | Technology | Role |
|-----------|-----------|------|
| **Frontend** | React, TanStack Router/Query, Zustand, Tailwind, Radix UI | Chat UI for business users |
| **Backend** | Fastify, tRPC, Drizzle ORM, Vercel AI SDK | API server, agent orchestration |
| **Shared** | TypeScript | Tool definitions, shared types & utilities |
| **CLI** | Python (Cyclopts, Ibis, Pydantic) | Project scaffolding, data sync, config |
| **Databases** | SQLite (dev), PostgreSQL (prod) | Application state persistence |
| **LLM Providers** | Anthropic, OpenAI, Google, Mistral, Azure, Bedrock | AI model inference |
| **MCP Servers** | Model Context Protocol | Dynamic external tool integration |

## Data Flow

1. **User question** &rarr; Chat UI &rarr; `use-agent` hook &rarr; `POST /api/agent`
2. **Agent handler** creates/loads chat, inserts message, calls `AgentService`
3. **AgentService** resolves model, assembles tools & context, starts `Agent.stream()`
4. **Agent loop** calls LLM, executes tools (SQL, Python, search, ...), streams response via SSE
5. **Frontend** renders streamed message parts (text, reasoning, tool calls, charts)
6. **tRPC** handles all CRUD operations (chats, projects, users, memories, settings)
