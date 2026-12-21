# Global Business Intelligence

## Overview

Global Business Intelligence is a technical project exploring how structured company data, APIs and AI agents can be combined to support business and entity intelligence.

The project is being developed as a platform-oriented solution, with an emphasis on making data available through well-defined services and tools rather than limiting access to a single user interface.

## Architecture Areas

- **Data layer:** PostgreSQL relational storage for company and related entity information.
- **Service layer:** API and data-access capabilities for retrieving and working with entities.
- **AI integration:** An AI agent that can use Model Context Protocol (MCP) tools to interact with approved application capabilities.
- **User experience:** A web interface for interacting with the platform.

## AI Agent and MCP

The project investigates the separation of responsibilities between an AI agent and the systems it uses.

The agent interprets a request and decides which available tool is appropriate. The MCP server exposes a defined set of tools. Those tools call application services that work with the underlying data store.

This approach keeps database access and business logic behind controlled application interfaces rather than giving the language model unrestricted database access.

## Technology

- TypeScript / Node.js
- PostgreSQL
- Model Context Protocol (MCP)
- Gemini
- API-based integration

## Presales and Solution Architecture Relevance

This project demonstrates practical exploration of:

- Translating business questions into technical capabilities.
- Designing a layered architecture.
- Integrating AI agents with existing services and data.
- Exposing capabilities through reusable interfaces.
- Considering access control, data quality and maintainability.

## Demonstration Notes

Any public demonstration should use synthetic data only. Connection strings, API keys, credentials, customer information and private source code are not included in this portfolio.
