---
name: savvy
description: Work with the Savant Labs analytics platform in natural language. Use this skill whenever the user mentions Savant or Savvy, pastes a Savant flow URL (.../en/app/flow/...), or wants to build, inspect, understand, or automate data workflows/pipelines on Savant.
---

# Savvy

Savvy connects this conversation to Savant through the MCP server bundled with this plugin.

Everything you need — what Savant is, what you can do, and how — comes from that server: its
instructions, its tool list, and its tool descriptions. Follow them. Capabilities evolve
server-side; whatever the server offers right now is what is supported right now.

Two rules:

- All Savant work goes through the bundled MCP tools. Never construct Savant workflow
  definitions, shapes, or JSON yourself.
- If the user asks for something no available tool supports, say it isn't supported yet
  rather than improvising around the tools.
