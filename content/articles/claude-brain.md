Title: claude-brain
Date: 2026-08-29
Tags: typescript, mcp, ai
Summary: Persistent memory for Claude: an MCP server that logs every exchange to Postgres and lets Claude search its own history.

**Source code:** [github.com/s4239994/claude-brain](https://github.com/s4239994/claude-brain)

LLM conversations are ephemeral by default: close the session and the
context is gone. claude-brain gives Claude a durable, queryable memory.

## How it works

- An MCP server built on the official `@modelcontextprotocol/sdk`
- Every prompt/response exchange is stored in Supabase Postgres under a
  session id, with model and metadata
- Four tools: `save_memory`, `search_memory` (full-text search across
  everything stored), `get_recent_memory` and `list_conversations`
- Unit tests plus an end-to-end smoke test that drives the server over real
  MCP, run in CI on every push

## Stack

TypeScript, Node 22, MCP SDK, Supabase (Postgres), Vitest, GitHub Actions.
