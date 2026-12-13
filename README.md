# NodeRings agent skill

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/noderings/agent-skill/blob/main/LICENSE)

An agent skill that tells a coding agent how to use [NodeRings](https://noderings.com), a marketplace for VPS providers, through its hosted MCP server and public price list.

## Install

```
npx skills add noderings/agent-skill
```

Or copy `SKILL.md` into your agent's skills folder.

## What it covers

- Connecting to the hosted MCP server at https://mcp.noderings.com/mcp
- Looking up plans (also available without sign-in at https://noderings.com/pricing.json)
- Creating and powering servers, and editing DNS records, with a few safety rules

The skill is a single Markdown file. It contains no scripts and downloads nothing.

## Links

- Website: [noderings.com](https://noderings.com)
- Docs: [docs.noderings.com](https://docs.noderings.com)
- MCP server: [github.com/noderings/mcp](https://github.com/noderings/mcp)
- MCP page: [noderings.com/mcp](https://noderings.com/mcp)

## License

MIT
