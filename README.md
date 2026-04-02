# abatable-ai

A collection of Claude Code plugins and shareable AI tools built at Abatable.

## Install a plugin

```
/plugin install <name>@github:AntieJ/abatable-ai
```

Or browse via `/plugin > Discover` in Claude Code.

---

## What's included

### claude-prd-plugin

Generates discovery-stage PRDs by pulling customer evidence, strategic context, and validated use cases before writing — replicating the PM thinking process rather than generating boilerplate.

**Install:**
```
/plugin install prd@github:AntieJ/abatable-ai
```

**Usage:**
```
/prd <feature name>
/prd <feature name> — <seed notes>
```

Example:
```
/prd Supplier dashboard — buyers want better visibility into submission status
```

**What it does:**
1. Searches Dovetail for relevant call transcripts and research insights
2. Fetches your use cases and strategy/OKRs from Notion
3. Scans the repo for existing call summaries and background docs
4. Checks Linear for an existing project
5. Presents a context brief and asks focused questions (only where evidence is missing)
6. Synthesises a why statement — problem, strategic fit, why now — before writing
7. Writes a `prd.md` at a path you confirm
8. Creates or updates the Linear project with the PRD as its description

**Required MCPs:**

| MCP | Used for |
|-----|----------|
| **Dovetail** | Call transcripts and research insights |
| **Notion** (`claude.ai Notion`) | Use cases and strategy/OKRs pages |
| **Linear** | Existing project lookup; create/update output project |

All three must be connected in Claude Code before running `/prd`.

**Setup:**
Update `claude-prd-plugin/skills/prd/references/iterations.md` with your team's Notion URLs (use cases page and strategy/OKRs page). The defaults point to Abatable's internal pages.

**Customising:**

| File | What to change |
|------|---------------|
| `skills/prd/references/iterations.md` | Notion source URLs |
| `skills/prd/references/prd-template.md` | PRD section structure |
| `skills/prd/references/dd-hub-example.md` | Your own gold-standard PRD example |
