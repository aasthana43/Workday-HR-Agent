# AskHR

A multiagent system for HR assistance.

## Documentation Index

- [Development Guide](DEVELOPMENT.md): Local setup, environment variables, running the development server.
- [Deployment Guide](DEPLOYMENT.md): Cloud Run and Vertex AI Agent Engine deployment.

## Quick Start

If you have already configured your environment variables:

```bash
# Install dependencies
uv sync

# Run the ADK web server
make web
```

Navigate to http://localhost:8000 to interact with the agent.

## Recent Enhancements

-   **In-Memory Token Caching**: Speeds up API calls to Workday and ServiceNow by reusing tokens for their 1-hour lifespan.
-   **XML Response Parsing**: Stabilized Workday `customReport` endpoint by parsing standard XML payloads.
-   **Context-Aware ServiceNow Handoffs**: ServiceNow agent automatically checks chat history for Employee Numbers (WWID) before asking the user.
-   **Unified HR Persona**: All sub-agents speak as a single "HR Assistant" without leaking siloed limitations.
