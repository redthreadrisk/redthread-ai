# RedThread for AI assistants

Check people and companies against official sanctions, debarment, enforcement, defaulter and PEP lists from your AI assistant, with deep coverage of India. Every match links to its official source.

This repository has the Claude plugin (connector and skills) and the registry entry for the hosted MCP server.

**Server:** `https://api.redthreadrisk.com/mcp` (Streamable HTTP, OAuth sign-in or an API key)

## Install

**Claude Code**, connector and skills:

```
/plugin marketplace add redthreadrisk/redthread-ai
/plugin install redthread@redthread
```

**Claude Code**, connector only:

```
claude mcp add --transport http redthread https://api.redthreadrisk.com/mcp
```

**Other apps:** add the server URL above as a remote or custom MCP server. Steps for each app: https://redthreadrisk.com/docs/mcp

You need a RedThread account: https://redthreadrisk.com/signup

## Try

- "Is Example Infra Projects Pvt Ltd debarred by any Indian authority? Show the order and when it ends."
- "Screen these five vendors and list only the ones that need a closer look."
- "Is this match the same person, or only the same name?"

## Skills

| Skill | Use it for |
|---|---|
| `screen-party` | One person or company |
| `vendor-debarment-check` | Vendors, contractors and bidders |
| `review-matches` | Same party or namesake |
| `party-due-diligence` | A sourced note on a company and its directors |

## What accounts see

Free accounts get a small number of list searches with match strength and counts. Names, lists, sources, dates, court records and saved screenings need credits or a plan: https://redthreadrisk.com/pricing

## Please note

Results are possible matches by name, for a person to review. They are not findings. Do not use them to decide employment, credit, insurance or tenancy. Names you check pass through the AI assistant you use: https://redthreadrisk.com/privacy

Support: dev@redthreadrisk.com. Code in this repository: MIT licence.
