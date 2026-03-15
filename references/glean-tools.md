# Glean MCP Tools Reference

## Tool Overview

| Tool | Function | Best For |
|------|----------|----------|
| `mcp_glean_mcp_search` | Structured search with filters | Document discovery, URLs, metadata |
| `mcp_glean_mcp_chat` | AI-powered synthesis | Complex questions, summarized answers |
| `mcp_glean_mcp_employee_search` | Find employees/org info | SMEs, solution owners |
| `mcp_glean_mcp_code_search` | Search code repositories | Demos, notebooks, repos |
| `mcp_glean_mcp_read_document` | Full document content by URL | Deep extraction after discovery |

## Query Templates

All templates use `{solution_name}` — replace with the actual solution name at runtime.

### Search Tool (`mcp_glean_mcp_search`)

| Category | Query Template |
|----------|---------------|
| Internal Docs | `"{solution_name}" snowflake` |
| Technical Assets | `"{solution_name}" demo quickstart architecture` |
| Customer Stories | `"{solution_name}" customer story case study` |
| Solution Write-ups | `"{solution_name}" solution central write-up` |
| Reference Arch | `"{solution_name}" reference architecture diagram` |
| Architecture Components | `"{solution_name}" snowflake products platform capabilities` |
| Integration Points | `"{solution_name}" integration data sources ingestion` |
| Industry Context | `"{solution_name}" industry use case value proposition` |

**Filters:** `owner:"name"`, `from:"name"`, `updated:past_week`, `after:YYYY-MM-DD`

### Chat Tool (`mcp_glean_mcp_chat`)

| Query Template | Purpose |
|---------------|---------|
| `"What is {solution_name}? Documentation, solutions, resources?"` | Overview |
| `"What demos, quickstarts, implementations for {solution_name}?"` | Executable assets |
| `"Customer success stories for {solution_name}?"` | Customer references |
| `"Key use cases and value propositions for {solution_name}?"` | Positioning content |
| `"What Snowflake products and platform capabilities are used for {solution_name}?"` | Architecture research |
| `"Who are SMEs or solution owners for {solution_name}?"` | SME identification |

### Employee Search (`mcp_glean_mcp_employee_search`)

| Query | Purpose |
|-------|---------|
| `"{solution_name}"` | People working on this solution |
| `"{solution_name} solutions engineer"` | Technical experts |
| Solution-specific terms | Domain specialists |

### Code Search (`mcp_glean_mcp_code_search`)

| Query | Purpose |
|-------|---------|
| `"{solution_name}"` | Code implementations |
| `"{solution_name} snowflake"` | Solution-specific code |
| `"demo {solution_name}"` | Demo repos |

### Read Document (`mcp_glean_mcp_read_document`)

**Workflow:** Search/Chat → Collect URLs → `read_document` with URL array → Extract details

```
urls: ["https://docs.google.com/document/d/xxx", "https://docs.google.com/presentation/d/yyy"]
```

## Recommended Execution Order

```
Phase 1: Discovery (Parallel)
  - chat → overview question
  - search → documentation query
  - search → technical assets query
  - search → customer stories query

Phase 2: Deep Dive (Based on Phase 1)
  - code_search → technical implementations
  - employee_search → SMEs
  - search → fill gaps from Phase 1

Phase 3: Content Extraction
  - Collect all URLs from Phases 1-2
  - read_document → top 5-10 most relevant URLs
  - Extract details for template sections
```

## Tool Selection Guide

| Question Type | Tool |
|--------------|------|
| "Find all docs about X" | search |
| "What is X and how does it work?" | chat |
| "Who works on X?" | employee_search |
| "Find code for X" | code_search |
| "Get full content of this doc" | read_document |
| "Summarize resources for X" | chat → then search |
| "Find recent updates on X" | search with `updated:` filter |
