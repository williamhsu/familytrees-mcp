<img src="logo.png" width="80" alt="Family Trees" align="right">

# Family Trees MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-williamhsu-familytrees-mcp-e36436e3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-williamhsu-familytrees-mcp-e36436e3)

Research your family history with the AI you already use. This is the hosted [Model Context Protocol](https://modelcontextprotocol.io) server for [Family Trees](https://familytreesapp.com), a family tree and photo album for the web, iPhone and iPad.

Your assistant reads your tree, looks for the ancestors and records that are missing, and sends back what it finds with a source for each one. **Nothing enters your tree until you accept it.** Finds wait on a review screen, where you add or turn down each one.

| | |
|---|---|
| **MCP endpoint** | `https://familytreesapp.com/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 (PKCE, dynamic client registration). No API key. |
| **Account** | A Family Trees account. Free for one tree of up to 100 people. |
| **Tools** | 8: four read, four propose |
| **Guides** | https://familytreesapp.com/ai-genealogy/ |
| **Official MCP registry** | `com.familytreesapp/family-tree` |

## Tools

| Tool | What it does | Changes your tree? |
|---|---|---|
| `research_guide` | How to work, the standard of evidence, and which archives to use | No |
| `get_family` | The people in the tree, with dates, places, parents and partners | No |
| `find_gaps` | Ancestors with missing parents, and facts with no source | No |
| `review_status` | What you accepted, turned down or still have to review | No |
| `propose_person` | Suggests a relative, how they are related, and the evidence | Only if you accept |
| `propose_fact` | Suggests a date, place or event | Only if you accept |
| `add_document` | Suggests a record: transcription, translation, citation, image | Only if you accept |
| `propose_chapter` | Suggests a chapter of the written family history, citing its documents | Only if you accept |

## Setup

### Claude (web, desktop, mobile)

Settings > Connectors > Add custom connector. Name: `Family Trees`, URL: `https://familytreesapp.com/mcp`. Then press Connect, sign in, and pick a tree.

### Claude Code

```bash
claude mcp add --transport http family-trees https://familytreesapp.com/mcp
```

Then run `/mcp` and choose family-trees to sign in.

### Codex

```bash
codex mcp add family-trees --url https://familytreesapp.com/mcp
codex mcp login family-trees
```

### ChatGPT, Grok and Muse

Step by step, with the plans each one needs: https://familytreesapp.com/ai-genealogy/

### Cursor

`~/.cursor/mcp.json`:

```json
{ "mcpServers": { "family-trees": { "url": "https://familytreesapp.com/mcp" } } }
```

### VS Code

`.vscode/mcp.json`:

```json
{ "servers": { "family-trees": { "type": "http", "url": "https://familytreesapp.com/mcp" } } }
```

## Things to ask

- "Trace my father's line back one generation at a time. Give me a source for every person."
- "Find every record you can about my great-grandmother."
- "Read this letter, translate it, and add it to our records."
- "Check my tree for weak links and facts with no source."

Ready-made prompts: https://familytreesapp.com/ai-genealogy/prompts/

## Privacy

- You choose one tree when you connect. The assistant can't see your other trees.
- Living people are limited to name, gender and relationships. No dates, places or notes.
- What the assistant reads goes to that assistant's provider, under its terms.
- You can disconnect at any time in Family Trees, under Records > Research.
- Privacy policy: https://familytreesapp.com/privacy

## Files

- `server.json`: the entry in the [official MCP registry](https://registry.modelcontextprotocol.io).
- `llms-install.md`: install notes for coding agents (Cline and others).

This repository documents the hosted server, which runs at familytreesapp.com. Questions: support@familytreesapp.com.

Operated by C6 Labs LLC. Documentation is MIT licensed.
