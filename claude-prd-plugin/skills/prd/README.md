# /prd Skill

Generates a discovery-stage PRD by pulling customer evidence, strategic context, and validated use cases before writing — replicating the PM thinking process rather than generating boilerplate.

## Usage

```
/prd <feature name>
/prd <feature name> — <seed notes>
```

Example: `/prd Supplier dashboard — buyers want better visibility into submission status`

## Required MCPs

| MCP | Used for |
|-----|----------|
| **Dovetail** | Pulling call transcripts and synthesised research insights |
| **Notion** (`claude.ai Notion`) | Fetching use cases and strategy/OKRs pages |
| **Linear** | Checking for existing projects; creating/updating the output project |

All three must be connected and authenticated in Claude Code before running the skill.

## Setup before first use

1. **Update `references/iterations.md`** with your team's Notion URLs:
   - Use cases page (validated user segments and needs)
   - Strategy and OKRs page (business priorities and key results)
   
   The default URLs are Abatable-specific — replace them for your organisation.

2. **Have call data in Dovetail.** The skill searches Dovetail for transcripts and insights related to the feature. If your calls aren't in Dovetail yet, run `/call` first to capture and save them, or be ready to provide customer evidence manually during the clarifying questions step.

3. **Know the feature name.** The skill uses it to search Dovetail and Linear. A specific name produces better results than a vague one.

## What it produces

- A `prd.md` at a path you confirm during the skill
- Discovery sections written in full (Summary, Goals, Non-goals, Users, Customer context, Success metrics, Resources)
- Post-discovery sections as TBD stubs (Requirements, UX, Technical considerations, etc.)
- Optionally creates or updates a Linear project with the PRD as its description

## Reference files

| File | Purpose |
|------|---------|
| `references/iterations.md` | Mutable source URLs — update when Notion pages move |
| `references/prd-template.md` | PRD section structure and writing conventions |
| `references/dd-hub-example.md` | Quality bar example — named customers, specific evidence, numbered goals |
