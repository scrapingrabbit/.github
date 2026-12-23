# ScrapingRabbit

Open-source SDKs, agent tools and examples for the [ScrapingRabbit](https://scrapingrabbit.com) web data API: YouTube transcripts and comments, TikTok, Instagram, X, Amazon, Walmart, Google, App Store and SEO data as JSON, with one API key. API reference: [scrapingrabbit.com/docs](https://scrapingrabbit.com/docs). OpenAPI spec: [scrapingrabbit.com/openapi.json](https://scrapingrabbit.com/openapi.json).

You pay only for successful calls. Failed calls are free, and so is a 404 (not found). A successful call with an empty result, such as a profile without posts, is charged like any other. New accounts get 1,000 free credits, no card needed: [scrapingrabbit.com/login](https://scrapingrabbit.com/login).

## Packages and integrations

| Use it from | Repo | Install |
|---|---|---|
| Python | [scrapingrabbit-python](https://github.com/scrapingrabbit/scrapingrabbit-python) | `pip install scrapingrabbit` |
| JavaScript / TypeScript | [scrapingrabbit-node](https://github.com/scrapingrabbit/scrapingrabbit-node) | `npm install scrapingrabbit` |
| Any language (curl, Node and Python examples for every endpoint) | [scrapingrabbit-examples](https://github.com/scrapingrabbit/scrapingrabbit-examples) | none, HTTP |
| MCP clients (Claude, Cursor, VS Code) and the `scrapingrabbit` CLI | [scrapingrabbit-mcp](https://github.com/scrapingrabbit/scrapingrabbit-mcp) | `npx -y scrapingrabbit-mcp` |
| Agent skill (Claude Code, Codex, Cursor) | [scrapingrabbit-skills](https://github.com/scrapingrabbit/scrapingrabbit-skills) | `npx skills add scrapingrabbit/scrapingrabbit-skills` |
| LangChain | [langchain-scrapingrabbit](https://github.com/scrapingrabbit/langchain-scrapingrabbit) | `pip install langchain-scrapingrabbit` |
| LlamaIndex | [llama-index-tools-scrapingrabbit](https://github.com/scrapingrabbit/llama-index-tools-scrapingrabbit) | `pip install llama-index-tools-scrapingrabbit` |
| CrewAI | [crewai-scrapingrabbit](https://github.com/scrapingrabbit/crewai-scrapingrabbit) | `pip install crewai-scrapingrabbit` |
| LangChain.js | [scrapingrabbit-integrations](https://github.com/scrapingrabbit/scrapingrabbit-integrations/tree/main/packages/langchain-scrapingrabbit-js) | `npm install langchain-scrapingrabbit @langchain/core` |
| n8n (community node) | [scrapingrabbit-integrations](https://github.com/scrapingrabbit/scrapingrabbit-integrations/tree/main/packages/n8n-nodes-scrapingrabbit) | Settings > Community nodes > `n8n-nodes-scrapingrabbit` |
| Vercel AI SDK and Mastra | [ai-sdk-scrapingrabbit](https://github.com/scrapingrabbit/ai-sdk-scrapingrabbit) | `npm install @scrapingrabbit/ai-sdk ai` |
| Haystack | [scrapingrabbit-haystack](https://github.com/scrapingrabbit/scrapingrabbit-haystack) | `pip install scrapingrabbit-haystack` |
| `llm` command-line tool | [llm-scrapingrabbit](https://github.com/scrapingrabbit/llm-scrapingrabbit) | `llm install llm-scrapingrabbit` |
| Dify | [dify-plugin-scrapingrabbit](https://github.com/scrapingrabbit/dify-plugin-scrapingrabbit) | [Dify Marketplace](https://marketplace.dify.ai/plugin/scrapingrabbit/scrapingrabbit), or `.difypkg` from [releases](https://github.com/scrapingrabbit/dify-plugin-scrapingrabbit/releases) |
| Claude Code plugin | [scrapingrabbit-claude-plugin](https://github.com/scrapingrabbit/scrapingrabbit-claude-plugin) | `/plugin marketplace add scrapingrabbit/scrapingrabbit-claude-plugin` |

The SDKs, the MCP server and the agent integrations are generated from the OpenAPI spec. The Python and Node SDKs and the MCP server check it every day and release new endpoints; integrations that carry their own copy of the endpoint list (n8n, LangChain.js, Dify) get them with their next release.

## About

These repositories are maintained by the ScrapingRabbit team and are MIT licensed. Issues and pull requests are welcome on any of them.
