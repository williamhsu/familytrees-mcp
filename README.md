<img src="logo.png" width="80" alt="Family Trees" align="right">

# Family Trees MCP Server

Research your family history with the AI you already use. This is the hosted [Model Context Protocol](https://modelcontextprotocol.io) server for [Family Trees](https://familytreesapp.com), a family tree and photo album for the web, iPhone and iPad.

Your assistant reads your tree, looks for the ancestors and records that are missing, and sends back what it finds with a source for each one. **Nothing enters your tree until you accept it.** Finds wait on a review screen, where you add or turn down each one.

| | |
|---|---|
| **MCP endpoint** | `https://familytreesapp.com/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 (PKCE, dynamic client registration). No API key. |
| **Account** | A Family Trees account. The owner of the tree needs Plus or Lifetime to connect an AI. |
| **Tools** | 16: six read, ten suggest or add |
| **Guides** | https://familytreesapp.com/ai-genealogy/ |
| **Official MCP registry** | `com.familytreesapp/family-tree` |

## Tools

| Tool | What it does | Changes your tree? |
|---|---|---|
| `research_guide` | How to work, the standard of evidence, and which archives to use | No |
| `get_family` | The people in the tree, with dates, places, parents and partners | No |
| `find_gaps` | Ancestors with missing parents, and facts with no source | No |
| `get_person` | One person in full: names, facts, sources, family | No |
| `get_documents` | The records the tree already holds, with their text | No |
| `review_status` | What you accepted, turned down or still have to review | No |
| `propose_person` | Suggests a relative, how they are related, and the evidence | Only if you accept |
| `propose_fact` | Suggests a date, place or event | Only if you accept |
| `propose_name` | Suggests a fuller name, a maiden name or a name in another script | Only if you accept |
| `propose_relationship` | Suggests how two people were together, such as married or divorced | Only if you accept |
| `propose_source` | Suggests a better citation for a fact | Only if you accept |
| `propose_chapter` | Suggests a chapter of the written family history | Only if you accept |
| `add_document` | Suggests a record: transcription, translation, citation, image | Only if you accept |
| `attach_image` | Adds a scan to a document | Only if you accept |
| `link_document` | Suggests who else a record names | Only if you accept |
| `add_to_tree` | Adds suggestions you told it to add | Only if you allow it |

## Setup

Step by step, with the plans each one needs: [Claude](https://familytreesapp.com/ai-genealogy/connect-claude) · [ChatGPT](https://familytreesapp.com/ai-genealogy/connect-chatgpt) · [Gemini](https://familytreesapp.com/ai-genealogy/connect-gemini) · [Grok](https://familytreesapp.com/ai-genealogy/connect-grok) · [Muse](https://familytreesapp.com/ai-genealogy/connect-muse) · [Claude Code](https://familytreesapp.com/ai-genealogy/connect-claude-code) · [Codex](https://familytreesapp.com/ai-genealogy/connect-codex) · [Gemini CLI](https://familytreesapp.com/ai-genealogy/connect-gemini-cli) · [Antigravity](https://familytreesapp.com/ai-genealogy/connect-antigravity) · [Cursor / Grok Build](https://familytreesapp.com/ai-genealogy/connect-cursor) · [VS Code and Copilot](https://familytreesapp.com/ai-genealogy/connect-vs-code) · [Windsurf / Devin Desktop](https://familytreesapp.com/ai-genealogy/connect-windsurf) · [JetBrains](https://familytreesapp.com/ai-genealogy/connect-jetbrains) · [Zed](https://familytreesapp.com/ai-genealogy/connect-zed) · [Muse Code](https://familytreesapp.com/ai-genealogy/connect-muse-code) · [OpenCode](https://familytreesapp.com/ai-genealogy/connect-opencode) · [Kiro](https://familytreesapp.com/ai-genealogy/connect-kiro)

### Claude (web, desktop, mobile)

Settings > Connectors > Add custom connector. Name: `Family Trees`, URL: `https://familytreesapp.com/mcp`. Then press Connect, sign in, and pick a tree.

### Claude Code

As a plugin, with a genealogy research skill:

```bash
claude plugin marketplace add williamhsu/familytrees-mcp
claude plugin install family-trees@familytreesapp
```

Or only the server:

```bash
claude mcp add --transport http --scope user family-trees https://familytreesapp.com/mcp
```

Then run `/mcp` and choose family-trees to sign in.

### Codex

```bash
codex mcp add family-trees --url https://familytreesapp.com/mcp
codex mcp login family-trees
```

### Gemini CLI

```bash
gemini extensions install https://github.com/williamhsu/familytrees-mcp
```

Then type `/mcp auth family-trees`.

### GitHub Copilot CLI and VS Code

```bash
copilot mcp add --transport http family-trees https://familytreesapp.com/mcp
```

### Grok Build (formerly Cursor)

```bash
grok mcp add --transport http family-trees https://familytreesapp.com/mcp
```

Or in the editor, `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "family-trees": { "url": "https://familytreesapp.com/mcp" } } }
```

### OpenCode

```bash
opencode mcp add family-trees --url https://familytreesapp.com/mcp
opencode mcp auth family-trees
```

## Things to ask

- "Trace my father's line back one generation at a time. Give me a source for every person."
- "Find every record you can about my great-grandmother."
- "Read this letter, translate it, and add it to our records."
- "Check my tree for weak links and facts with no source."

Ready-made prompts: https://familytreesapp.com/ai-genealogy/prompts/

## Privacy

- You choose one tree when you connect. The assistant can't see your other trees.
- People marked as living are limited to name, gender and relationships.
- For people who have died, the assistant can also read dates, places, events, sources and notes. It can read the text of saved records, including records that name someone living.
- What the assistant reads goes to that assistant's provider, under its terms.
- You can disconnect at any time in Family Trees, under Records > Research.
- Privacy policy: https://familytreesapp.com/privacy

## Network and credentials

This plugin contains no code that runs on your computer. It connects to one address, `https://familytreesapp.com/mcp`, and signs in with OAuth in your browser. It asks for no API key and reads no environment variables.

## Files

- `plugin.json`, `mcp.json`, `.mcp.json`, `.claude-plugin/`, `gemini-extension.json`: the same server, packaged for each coding tool.
- `skills/genealogy-research/`: how to research with it, for tools that read skills.
- `server.json`: the entry in the [official MCP registry](https://registry.modelcontextprotocol.io).
- `llms-install.md`: install notes for coding agents (Cline and others).

This repository documents the hosted server, which runs at familytreesapp.com. Questions: support@familytreesapp.com.

Operated by C6 Labs LLC. Everything in this repository is MIT licensed. The server itself is not open source.
