# Global Business Intelligence — High-Level Architecture

This diagram shows the intended separation between the user interface, AI agent, MCP integration, application services and data storage.

```mermaid
flowchart TB
    U[User] --> UI[Web Interface]
    UI --> AG[AI Agent]
    AG <--> LLM[Gemini Model]
    AG --> MC[MCP Client]
    MC <--> MS[MCP Server]
    MS --> SVC[Application Services]
    SVC --> DB[(PostgreSQL Database)]

    UI --> API[Application API]
    API --> SVC

    classDef user fill:#e8f1ff,stroke:#356ac3,color:#16345f
    classDef ai fill:#f1eaff,stroke:#8056b3,color:#352052
    classDef service fill:#e9f7ef,stroke:#39845a,color:#183e29
    classDef data fill:#fff3df,stroke:#bd8125,color:#583a0d

    class U,UI user
    class AG,LLM,MC,MS ai
    class SVC,API service
    class DB data
```

## Component Responsibilities

| Component | Responsibility |
|---|---|
| Web interface | Accepts user requests and presents results. |
| AI agent | Interprets requests and decides when to use an available tool. |
| Gemini model | Provides the language-model reasoning used by the agent. |
| MCP client | Connects the agent to the MCP server and invokes tools. |
| MCP server | Exposes a controlled set of tools and validates tool inputs. |
| Application services | Apply application rules and perform approved operations. |
| Application API | Exposes application capabilities to the web interface. |
| PostgreSQL | Stores structured company and entity data. |

## Example Request Flow

1. The user asks the interface to find companies matching a name.
2. The AI agent determines that a company-search tool is appropriate.
3. The MCP client invokes the tool exposed by the MCP server.
4. The MCP server validates the request and calls the relevant application service.
5. The service queries PostgreSQL and returns matching records.
6. The result travels back through MCP to the agent.
7. The agent explains the results to the user through the interface.

## Architecture Principles

- The language model does not receive unrestricted database access.
- Tools expose specific operations rather than arbitrary SQL execution.
- Validation and business rules belong in the server-side application.
- The web interface and AI agent can use shared application services.
- Authentication, authorisation, logging and error handling should be applied at the appropriate boundaries.

## Scope

This is a high-level portfolio diagram, not a deployment or security architecture. It intentionally omits credentials, private endpoints, network topology and production configuration.
