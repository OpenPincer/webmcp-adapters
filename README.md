# WebMCP Adapters

This repository contains WebMCP userscripts that transform specific websites into MCP-accessible tools. Each website gets its own userscript under `/scripts`, exposing safe MCP tool endpoints agents can use.

## Initial Targets

* ChatGPT as a structured tool server.
* Suno integration to provide agents structured music generation tools.

## How It Works

Each adapter script uses WebMCP to inject an MCP-B server directly into the website, offering structured functions for agents to call.
