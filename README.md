# Model Context Protocol (MCP): Hands-On with Agentic AI

## Description

The Model Context Protocol (MCP) allows developers to add agent behavior to LLMs by providing a universal protocol providing context to language models so they can interface with data and applications in a consistent way. MCP servers expose resources (data), tools (actions), and prompts (instructions) for the LLM and the user to use in performing more complex operations. In this repo you’ll explore how the MCP works in Claude Desktop to extend its functionality, and you’ll build your own MCP servers using Python and TypeScript to give LLMs new capabilities to do things on the computer, connect with external APIs, and perform advanced multi-step actions.

## Instructions
You can work with these files in GitHub Codespaces or in an editor on your computer.

To run the MCP servers in development mode using the MCP Inspector and test them in Claude Desktop and Cursor, you need to clone the repository to your computer.

## Contents
This repository contains folders with supporting files. 

### Example MCP Servers
- [`mcp-server-examples/text-assist`](mcp-server-examples/text-assist): Python MCP server with tools to count characters and words in any given text
- [`mcp-server-examples/open-meteo-weather`](mcp-server-examples/open-meteo-weather): Python MCP server with tools to get current and forecasted weather from Open-Meteo
- [`mcp-server-examples/projectDocumenter`](mcp-server-examples/projectDocumenter): TypeScript MCP server with tools to summarize any project and generate comprehensive README.md documents
- [`mcp-server-examples/gh-models-comparison`](mcp-server-examples/gh-models-comparison): TypeScript MCP server with tools to list all available GitHub Models, compare models, and run completion comparisons between models

### Hands-on Practice
- [`gh-models-helper`](gh-models-helper): Starting point for "Building an advanced MCP server using TypeScript" 

### MCP Server Templates
- [`templates/mcp-server-python-template`](templates/mcp-server-python-template): README.md file with step-by-step instructions to set up a bare-bones MCP server using the [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk)
- [`templates/mcp-server-typescript-template`](templates/mcp-server-typescript-template): Scaffolding and instructions to set up a bare-bones MCP server using the [TypeScript MCP SDK](https://github.com/modelcontextprotocol/typescript-sdk)

## Installing
Each folder has a `README.md` file with installation instructions.

## Credits

Inspired by the course [Model Context Protocol (MCP): Hands-On with Agentic AI](https://www.linkedin.com/learning/model-context-protocol-mcp-hands-on-with-agentic-ai/mcp-connecting-ai-agents-to-data-apps-and-more) on LinkedIn Learning, created by [Morten Rand-Hendriksen](https://www.linkedin.com/learning/instructors/morten-rand-hendriksen).