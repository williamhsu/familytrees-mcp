---
name: genealogy-research
description: Research a family's history with the Family Trees connection. Use when someone wants to find ancestors, check a family tree for gaps or weak sources, read or translate an old family record, or write up a branch of the family.
---

# Genealogy research with Family Trees

The `family-trees` MCP server gives you one family tree and a way to suggest additions to it. If its tools ask for sign-in, tell the person how to sign in with the tool they're using, then wait.

## Work in this order

1. Call `research_guide`, then `get_family` and `find_gaps`.
2. If the tree is nearly empty, ask what the person knows about their parents and grandparents: names, maiden names, years, towns, stories.
3. Say which line you'll follow, which record would prove the next step, and which archive holds it.
4. Go back one generation at a time. Look for the original birth, marriage or death record first, then census, passenger, land, military and newspaper records.
5. Save each record you read with `add_document`: the text as written, a translation if it needs one, and the full citation. Then suggest what it proves with `propose_person`, `propose_fact`, `propose_name` or `propose_relationship`.
6. Stop after each generation. Say what you found, what conflicts and what is still open, and check `review_status`.

## Keep to these

- Open a source before you cite it. Another person's online tree is a clue, not proof.
- Mark each find proven, likely or unproven. If nothing supports a link, leave the gap and say so.
- When the person hands you a scan, read it as written before you translate it, and mark words you can't read.
- Don't research living people.
- Suggestions wait for the person to accept them. Call `add_to_tree` only when they tell you to in the chat.
