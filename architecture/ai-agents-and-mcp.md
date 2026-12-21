# AI Agents and Model Context Protocol (MCP)

## Concept

An AI agent can use tools to interact with systems beyond the language model itself. The model reasons about a user's request and selects from the tools made available to it.

Model Context Protocol (MCP) provides a standardised way for an MCP client to discover and call tools exposed by an MCP server.

## Typical Interaction

1. A user submits a request to an AI agent.
2. The agent receives the available tool definitions.
3. The model determines whether a tool is needed and selects an appropriate tool.
4. The MCP client sends the tool call to the MCP server.
5. The server validates and executes the requested operation using application services.
6. The result is returned to the agent, which uses it to formulate a response.

## Design Principle

The agent should not need unrestricted access to the underlying database. A safer architecture exposes specific, validated operations through application services and MCP tools.

This supports clearer boundaries around permissions, validation, auditing and business logic.

## Portfolio Context

The Global Business Intelligence project is a practical exploration of this architecture, using an AI agent, MCP tools and a PostgreSQL-backed application.

This page describes the concepts at a high level; it does not publish credentials, private endpoints or production configuration.
