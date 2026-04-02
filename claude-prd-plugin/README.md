# Claude PRD Plugin

A Claude Code plugin that generates discovery-stage PRDs by pulling customer evidence, strategic context, and validated use cases before writing — replicating the PM thinking process rather than generating boilerplate.

**Repository:** https://github.com/AntieJ/abatable-ai

## Install

```
/plugin install prd@github:AntieJ/abatable-ai
```

Or install via `/plugin > Discover` in Claude Code.

## Usage

```
/prd <feature name>
/prd <feature name> — <seed notes>
```

Example:
```
/prd Supplier dashboard — buyers want better visibility into submission status
```

## What it does

1. Searches Dovetail for relevant call transcripts and research insights
2. Fetches your use cases and strategy/OKRs from Notion
3. Scans the repo for existing call summaries and background docs
4. Checks Linear for an existing project
5. Presents a context brief and asks focused questions (only where evidence is missing)
6. Synthesises a why statement — problem, strategic fit, why now — before writing
7. Writes a `prd.md` at a path you confirm
8. Creates or updates the Linear project with the PRD as its description

## Required MCPs

| MCP | Used for |
|-----|----------|
| **Dovetail** | Call transcripts and research insights |
| **Notion** (`claude.ai Notion`) | Use cases and strategy/OKRs pages |
| **Linear** | Existing project lookup; create/update output project |

All three must be connected in Claude Code before running `/prd`.

## Setup

Update `skills/prd/references/iterations.md` with your team's Notion URLs:
- **Use cases page** — validated user segments and needs by product area
- **Strategy and OKRs page** — business priorities and key results

The defaults point to Abatable's internal pages — replace them for your organisation.

## What it produces

- `prd.md` at a path you specify
- Discovery sections written in full: Summary (problem + strategic fit + why now), Goals (tied to OKRs), Non-goals, Users (named archetypes), Customer context (named evidence, not generic), Success metrics
- Post-discovery sections as TBD stubs: Requirements, UX, Technical considerations, etc.
- Linear project created or updated with the full PRD as its description

## Customising

| File | What to change |
|------|---------------|
| `skills/prd/references/iterations.md` | Notion source URLs — update when pages move |
| `skills/prd/references/prd-template.md` | PRD section structure |
| `skills/prd/references/dd-hub-example.md` | Replace with your own gold-standard PRD example |
