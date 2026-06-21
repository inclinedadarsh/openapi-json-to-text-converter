# OpenAPI JSON → LLM Documentation

A browser-based tool that extracts only the relevant parts of an OpenAPI specification for LLM consumption.

## Why does this exist?

When a backend API is already implemented — often with FastAPI or another framework — the frontend developer needs to understand the API to start building.

The backend team shares the `openapi.json` file. You open it. It's huge. Hundreds of routes, dozens of schemas, thousands of lines of JSON. You don't need most of it. You just need the 4–5 endpoints for the feature you're working on.

## The manual process

Before this tool, you had to:

1. Find a way to dump the OpenAPI JSON into something readable.
2. Scroll through hundreds of routes and manually pick the ones you care about.
3. Trace every `$ref` by hand to figure out which schemas are actually needed.
4. Delete everything else.
5. Paste the cleaned-up result into an LLM prompt for frontend code generation.

Every time the API changed, you did it again. It was repetitive, took several minutes per session, and wasted tokens on irrelevant schemas.

## The solution

This app is a browser-based tool that does the tedious work for you:

1. **Paste** the raw `openapi.json` — no signup, no upload, nothing leaves your browser.
2. **Select** only the routes you need with checkboxes. Search, Select All, Deselect All.
3. **Generate** a compact text representation with exactly those routes and only the schemas they reference.
4. **Copy** and paste straight into an LLM prompt.

## What the output looks like

Instead of sending raw JSON, you send this:

```
================================================================================
ENDPOINTS
--------------------------------------------------------------------------------

GET /hackathons
List all hackathons

Parameters:
  page: integer
  per_page: integer | None

Response:
  HackathonListResponse


POST /hackathons
Create a new hackathon

Request Body:
  CreateHackathonRequest

Response:
  HackathonResponse

================================================================================
SCHEMAS
--------------------------------------------------------------------------------

HackathonListResponse
{
  items: list[HackathonResponse]
  total: integer
  page: integer
  per_page: integer
}

HackathonResponse
{
  id: UUID
  title: string
  description: string | None
  starts_at: datetime
  ends_at: datetime
  status: HackathonStatus
  owner: UserResponse
  max_participants: integer | None
  created_at: datetime
}
```

Fewer tokens. Cleaner context. The LLM gets exactly what it needs, nothing it doesn't.

## Usage

Open `index.html` in any browser. Paste your `openapi.json`, select routes, generate docs, copy to LLM.

## How it works

- Parses OpenAPI 3.0+ JSON entirely in the browser
- Recursively resolves all `$ref` dependencies (handles `allOf`, `anyOf`, `oneOf`, nullable, arrays, nested objects, UUID/date/datetime formats)
- Uses BFS to collect only the schemas transitively referenced by selected routes
- Output is plain text optimized for token efficiency

## Files

- `index.html` — the app
- `about.html` — explains the problem
