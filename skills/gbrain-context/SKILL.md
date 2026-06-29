---
name: gbrain-context
description: Pull project-specific context from a GBrain knowledge brain before coding tasks, and ingest session learnings back after. Use when GBrain MCP is available and the task involves architecture decisions, recurring patterns, or knowledge that outlives the session.
origin: ECC
requires_mcp:
  - gbrain
---

# GBrain Context Bridge

Connects ECC coding agents to a GBrain knowledge brain for richer, citation-grounded context. Two directions: **pull** context before a task starts, **push** learnings back after it completes.

## When to Activate

- Starting a complex feature, refactor, or architecture decision where past context matters
- Any task where you want to avoid re-deriving decisions already captured in the brain
- After a session produces reusable patterns, decisions, or architecture notes worth keeping
- User says "check the brain", "what do we know about X", "save this to the brain", "remember this pattern"
- When knowledge-ops detects that Layer 3 (MCP memory) holds stale or low-signal content

## Pre-Task Pull (Context Enrichment)

Before beginning a substantial coding task:

1. **Decompose the task** into 2-4 search queries (entity names, domain terms, component names)
2. **Query the brain** for each:
   ```
   gbrain query "<task domain> patterns" --limit 5
   gbrain search "<component name>" --limit 3
   ```
   Via MCP: `mcp__gbrain__query` / `mcp__gbrain__search`
3. **Read top results** — fetch the 2-3 highest-relevance pages via `mcp__gbrain__get_page`
4. **Inject context** into your working plan:
   - Prior decisions that constrain this task
   - Established patterns to follow (not re-derive)
   - Known failure modes to avoid
   - Related entities and their relationships
5. **Flag gaps** explicitly: "the brain has no record of X — proceeding without that context"

## Post-Task Push (Brain Ingest)

After completing a task that produced durable knowledge:

### What to ingest
- Architecture decisions with rationale (ADRs)
- Non-obvious patterns discovered during the task
- Bug root causes and their fixes
- Performance findings with measurements
- API surface decisions

### What NOT to ingest
- Implementation details that belong in code comments
- Transient debugging notes
- Anything already captured in a commit message or PR

### Ingest workflow
1. Summarize the key learning in 2-5 sentences
2. Assign a slug: `<project>/<topic>` (e.g. `myapp/auth-token-refresh`)
3. Ingest via MCP: `mcp__gbrain__ingest` with the summary and source metadata
4. For relationship-heavy knowledge (e.g. "component A depends on service B"), also call `mcp__gbrain__upsert_entity` + `mcp__gbrain__upsert_relation`

## Integration with knowledge-ops

This skill is a **Layer 3 upgrade** for knowledge-ops. When gbrain MCP is available:
- Replace `mcp__memory__search_nodes` calls with `mcp__gbrain__query` (hybrid search beats flat graph for code context)
- Replace `mcp__memory__create_entities` with `mcp__gbrain__ingest` for durable storage
- Keep `mcp__memory__create_entities` only for ephemeral in-session relationship tracking

## Search Strategy by Task Type

| Task | Primary query | Secondary query |
|------|--------------|-----------------|
| Feature implementation | `"<feature domain> patterns"` | `"<component name> interface"` |
| Bug fix | `"<symptom> root cause"` | `"<affected component> known issues"` |
| Refactor | `"<component> architecture decisions"` | `"<component> dependencies"` |
| API design | `"<domain> API conventions"` | `"<resource type> patterns"` |
| Security review | `"<component> trust boundary"` | `"<data type> validation rules"` |

## Quality Gate

Before completing a task where this skill was activated:
- Pre-task: at least one brain query executed (or explicit "brain empty for this domain" note)
- Post-task: durable learnings ingested if any were produced
- No hallucinated citations — every brain reference traces to a real slug returned by gbrain
- Gaps flagged, not papered over

## Fallback

If gbrain MCP is unavailable or the brain is empty for the domain, fall back to knowledge-ops Layer 2 (Claude Code memory files) and Layer 4 (knowledge base repo). Do not fail silently — note the fallback in your plan.
