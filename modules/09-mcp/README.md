<img src="../../assets/banners/m09.png" alt="Module 9: MCP" width="100%">

# Module 9 · MCP

> **Connect AI apps to any tool through one standard.** MCP (Model Context Protocol) is an open standard for connecting AI apps to tools and data. Write a tool once as an MCP server and any MCP app, like Claude Desktop, can use it. You build one and put the course project's tools behind it.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 50 | What is MCP (Model Context Protocol)? | [open](ep50/) |
| 51 | Hosts, clients and servers: how MCP fits together | [open](ep51/) |
| 52 | Build your first MCP server | [open](ep52/) |
| 53 | Capstone #4: The course project's tools as an MCP server, used from Claude | [open](ep53/) |

## Key ideas
- **Why a standard plug** (Ep 50) — Like USB-C for AI: one way to connect, so tools work in many apps.
- **Tools, resources, prompts** (Ep 50) — A server can offer three things: actions, data to read, and ready-made prompts.
- **Host, client, server** (Ep 51) — The host is the AI app, the client is its connection, the server is your tool.
- **MCP Inspector** (Ep 51) — A test tool: list a server's tools and call them by hand, no model needed.
- **Build your own server** (Ep 52) — With the Python SDK, a typed function plus a decorator becomes an MCP tool.
- **Project tools over MCP** (Ep 53) — Expose guideline search and the due-date tool, then use them from Claude.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| MCP Python SDK | Official SDK; FastMCP makes a server from plain functions | open source |
| MCP Inspector | List and call a server's tools by hand while testing | open source |
| Ready-made servers | Filesystem, GitHub and many more you can add in minutes | open source |
| Claude Desktop | A host app: add servers in its config and use them in chat | app |
| Cloud Run | Host a remote MCP server on Google Cloud over HTTP | cloud |

## Words you’ll know
**MCP** · **Host** · **Client** · **Server** · **Tool** · **Resource** · **stdio** · **MCP Inspector** · **Least privilege** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Model Context Protocol](https://modelcontextprotocol.io) — Official site: concepts, quickstarts, specification
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) — FastMCP examples and how to run your server
- [MCP servers list](https://github.com/modelcontextprotocol/servers) — Reference servers to read and reuse
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — How to test and debug a server
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) — Free short courses, including building with MCP

## Before you move on
- [ ] I can explain MCP in one sentence and why a standard helps
- [ ] I can name host, client and server and say what each does
- [ ] I can list and call a server's tools in the MCP Inspector
- [ ] I can build a small Python MCP server with one tool
- [ ] I can add my server to Claude Desktop and use it in chat
- [ ] I keep each tool small, read-only where possible, and trusted

---
[← Roadmap](../../README.md) · [Next: Module 10 →](../10-evals-and-safety/)
