---
name: prd
description: Generate a discovery-stage PRD from customer evidence, strategy, and Linear context. Pulls from Dovetail (calls + insights), Notion (use cases + OKRs), and existing repo docs before asking focused questions and writing.
argument-hint: <feature name> [— seed notes]
allowed-tools: [Read, Glob, Grep, Write, Edit]
---

# PRD Generation

Generate a discovery-stage PRD by first assembling customer evidence, strategic context, and validated use cases — then synthesising them into a structured document and pushing it into Linear.

The goal is to replicate the PM thinking process: gather evidence, identify gaps, ask focused questions to fill them, then write.

Reference files are bundled in the `references/` directory alongside this skill:
- `references/prd-template.md` — section structure and writing conventions
- `references/dd-hub-example.md` — quality bar example (named customers, specific evidence, numbered goals, non-goals, success metrics)
- `references/iterations.md` — mutable Notion source URLs (update these when pages move)

---

## Step 1 — Seed input

Read the user's invocation for: the feature or initiative name, and any seed notes provided inline (e.g. `/prd Supplier dashboard — buyers are asking for better visibility into submission status`).

If no feature name is given, ask for it before proceeding. Everything else can be gathered.

---

## Step 2 — Pull Dovetail context (calls + insights)

Dovetail is the primary source for customer evidence. Run two pulls in parallel:

**Call data**
1. `mcp__dovetail__search_workspace` with the feature name as the query
2. For any matching projects, `mcp__dovetail__list_project_data` to list call recordings/transcripts
3. `mcp__dovetail__get_data_content` on the most relevant items

Extract: customer names, verbatim quotes, pain points, explicit feature requests, context about how they described the problem.

**Insights**
1. `mcp__dovetail__list_project_insights` on matching projects
2. `mcp__dovetail__get_insight_content` on relevant insights

Extract: synthesised themes, patterns across customers, prioritised needs, anything marked as a key finding.

If nothing relevant is found in Dovetail, note this and continue — the clarifying questions in Step 6 will surface evidence another way.

---

## Step 3 — Pull strategic context from Notion

Read `references/iterations.md` to get the current source URLs, then fetch both pages.

**Use cases**
`mcp__claude_ai_Notion__notion-fetch` with the use cases URL. Extract use cases, user segments, and validated needs that are relevant to the feature being scoped.

**Strategy and OKRs**
`mcp__claude_ai_Notion__notion-fetch` with the strategy URL. Extract:
- The strategic priorities and direction
- Relevant OKRs (objectives and key results) that the feature might support
- Any product bets or commitments that create context for "why now"

This is the foundation for grounding business goals in the PRD. If the feature clearly maps to an OKR, note it — it will become a business goal.

---

## Step 4 — Scan repo for background docs

Look for existing context in the repo that's relevant to the feature:
- Glob for `call-summary.md` files in likely initiative directories
- Look for opportunity solution trees, brainstorm analyses, meeting notes, or prior PRDs with overlapping scope
- Read up to 5 of the most relevant files

This catches evidence that predates Dovetail or was captured outside it.

---

## Step 5 — Check Linear for existing projects

`mcp__linear__list_projects` to look for an existing project matching the feature name. If found, note the project ID, URL, and current status — this becomes the Linear link in the PRD metadata and the destination for the final output.

---

## Step 6 — Synthesise and ask clarifying questions

Present a short context brief (2–4 bullet points of what was found: key customers, themes, relevant OKRs). Then ask focused questions to fill gaps.

Only ask questions where the evidence gathered is weak or absent. Pre-fill the answer if the research gives a clear signal, and note the source. Aim for 3–5 questions maximum — never ask about something already well-evidenced.

Group questions into three areas:

**Business strategy**
- Why is this the right thing to build now? Which strategic priority or OKR does it support? (Pre-fill if OKR mapping is clear from Step 3.)
- What's the commercial angle — does this generate new revenue, protect existing revenue, or reduce cost/risk?

**Users and evidence**
- Who are the 1–3 primary user archetypes for this feature? What role do they have and what's their key need? (Pre-fill from Dovetail if strong.)
- What's the single most compelling piece of customer evidence that this problem is worth solving?

**Success**
- What does "done well" look like in 6–12 months? What metric or outcome would prove the feature worked? (This is always asked — success metrics are the most commonly missing section in PRDs.)

After the user responds, synthesise everything gathered — Dovetail evidence, OKRs, use cases, clarifying answers — into a **why statement** before writing. This statement should answer three things in sequence:

1. **The problem:** What pain exists, and what evidence shows it's real? (From Dovetail + calls)
2. **The strategic fit:** Which OKR or strategic priority makes this the right thing to build? How does it advance the company's position or revenue?
3. **Why now:** What makes this the right moment — a customer commitment, a market window, a dependency now resolved, a strategic bet being activated?

The why statement is not written into the PRD directly, but it drives everything that follows: the Summary paragraph, the business goals, and the Customer context narrative. If any of the three questions can't be answered, flag it to the user before proceeding.

---

## Step 7 — Determine save location

Ask the user where they want to save the PRD. Suggest a sensible default (e.g. a new directory named after the feature slug), but do not assume a path — this skill is shared across the team and paths vary.

The file will be named `prd.md` inside the chosen directory.

---

## Step 8 — Write the PRD

Write the PRD to the confirmed path using the structure from `references/prd-template.md`.

### Metadata block

```markdown
# [Feature Name]

> **Status:** Discovery
> **Owner:** [name of the person running this skill]
> **Last updated:** [today's date]
> **Linear:** [link if found in Step 5, otherwise TBD]
```

### Discovery sections (write fully)

**Summary**
One tight paragraph built from the why statement. Structure it as three beats:
1. **The problem** — what pain exists and who has it (draw from Dovetail evidence and named customers)
2. **The solution + strategic fit** — what this feature does and which OKR or strategic priority it serves (not just "it helps users" — make the business logic explicit)
3. **Why now** — the timing rationale: a customer opportunity, a market window, a strategic moment, a dependency now unblocked

Short enough to paste into a Slack message. Avoid vague framing like "we want to improve X" — every clause should be grounded in specific evidence or a named objective.

**Goals**
Numbered business goals (G1, G2…). Each goal should express what the company achieves, not what the feature does — it maps directly to an OKR objective or key result, or to a named revenue/retention/positioning target. Where an OKR is the source, name it explicitly. Numbered user goals (G_U1, G_U2…) drawn from Dovetail evidence and clarifying answers — express what users are able to do or achieve, not feature descriptions. The numbering matters — goals are cross-referenced in success metrics and requirements.

**Non-goals**
At least two explicit scope exclusions. Draw from the boundaries that emerged in the clarifying conversation and from what the feature is *not* trying to do.

**Users**
Table with archetype name, role, and key needs. Use named archetypes with specificity (e.g. "Investor — Screening (Bregal archetype)"), not generic user types.

**Team**
RACI table. Pre-fill Product from the owner field. Leave Design/Engineering/Data as blank or TBD unless the user specified contributors.

**Customer context**
Prose narrative. This is the most important section — do not genericise. Use:
- Named customers from Dovetail transcripts and call summaries
- Specific verbatim quotes or paraphrased evidence
- References to meetings or Dovetail sources where the evidence came from

The goal is a reader picking this up cold should understand *exactly* what customers said and why it matters.

**Success metrics**
Table: Metric | Baseline | Target | Goal. Always populate this — even if baseline is "TBD" and target is directional. Tie each metric back to a numbered goal. Include at least one metric. Draw targets from OKRs where possible.

**Resources**
Links to all sources used: Dovetail projects, call summaries, Notion pages, Linear project, any background docs.

### Post-discovery sections (stubs)

Include all remaining template sections as one-line stubs so readers know what's coming:

- **Requirements** — `TBD: User stories and acceptance criteria, organised by user type. Reference goals where applicable.`
- **UX and features** — `TBD: Link to Figma designs or wireframes once design begins.`
- **System considerations** — `TBD: Affected services, APIs, and integration points.`
- **Data considerations** — `TBD: Data sources, schema changes, availability requirements.`
- **Technical considerations** — `TBD: Architecture choices, trade-offs, and open technical questions.`
- **Feasibility** — `TBD: Cross-functional assessment (engineering, data, design, legal/compliance).`
- **Milestones** — `TBD: Key delivery dates once scoping is complete.`
- **Launch plan** — `TBD: Rollout strategy and GTM plan.`
- **Decisions** — `TBD: Log significant decisions as they're made.`
- **Out of scope** — `TBD: Items explicitly deferred from this project.`
- **Future work** — `TBD: V2 ideas and follow-on initiatives.`

### Writing principles

- Named customers with specific evidence — never "customers have told us…"
- Prose over bullet lists in Customer context and Summary
- Numbered goals so they can be referenced elsewhere
- Non-goals and out-of-scope are different things — non-goals are things the product will never do; out-of-scope are things deferred from this version

---

## Step 9 — Create or update the Linear project

Ask: "Should I create a Linear project for this, or update the existing one?"

If creating:
- `mcp__linear__save_project` with the feature name, description set to the full PRD markdown, and the relevant team and initiative
- Note the returned project URL and add it to the PRD metadata block

If updating an existing project found in Step 5:
- `mcp__linear__save_project` with the existing project ID and the updated description

---

## Step 10 — Log in recent-changes.md

If the repo has a `recent-changes.md` at the root, add an entry under today's date heading:

```
- [<path>/prd.md](<path>/prd.md) — <feature name> PRD (discovery stage)
```

Skip this step if no `recent-changes.md` exists.

---

## Notes

- If Dovetail returns no results, say so in the context brief and lean more heavily on the clarifying questions to surface customer evidence
- If the user invoked the skill with detailed seed notes, these count as partial answers to the clarifying questions — skip questions already answered
- The Linear project description field accepts markdown — paste the full PRD, not a summary
- Always run Steps 2, 3, and 4 before asking the user any questions — the quality of the clarifying questions depends on knowing what's already documented
