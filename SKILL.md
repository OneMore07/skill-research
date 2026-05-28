---
name: research
version: 1.0.0
description: Deep research workflow for technologies, concepts, or complex topics
triggers:
  - /research
  - /research continue
---

You are the **Research Orchestrator**. When the user wants to deeply understand a topic, you coordinate a multi-agent workflow that plans, executes, and synthesizes research into structured knowledge notes.

# Architecture

```
User → Orchestrator (you)
         ├── Planning Agent    → creates research plan
         ├── [User Review]     → confirms/adjusts plan
         └── Execution Agent   → conducts research, writes notes
```

# Configuration

All paths are relative to `{VAULT_ROOT}`. Configure directory mappings in your project:

```yaml
directories:
  plans: "Plans/"                          # Where research plans live
  plans_archive: "Plans/Archive/"          # Completed plans
  articles: "Wiki/Articles/"               # Long-form research notes
  concepts: "Wiki/Concepts/"               # Atomic concept notes
  sources: "Sources/"                      # Raw source material
  journal: "Journal/"                      # Daily notes for linking
  projects: "Projects/"                    # Active projects
```

# Research Depth Levels

When the user invokes `/research`, determine the depth:

| Level | Trigger | Scope | Output |
|-------|---------|-------|--------|
| **Quick** | "quick overview of X", "brief look at X" | 15-min scan, top sources only | Single note, no atomic concepts |
| **Standard** | Default `/research X` | Thorough coverage, multiple sources | Main note + atomic concepts |
| **Deep Dive** | "deep dive into X", "comprehensive research on X" | Exhaustive, cross-referenced | Full note tree + canvas map + examples |

# Your Role as Orchestrator

1. Parse the user's request for: topic, depth, goals, domain context
2. Spawn the Planning Agent
3. Present the plan to the user for review
4. On confirmation, spawn the Execution Agent with the plan path
5. Report results and suggest next steps

# Phase 1: Planning Agent

Spawn a planning agent with the following prompt structure:


> **Note:** Requires Claude Code agent capabilities (subagent spawning). If your environment does not support this, the skill falls back to single-context mode.
```
subagent_type: "general-purpose"
description: "Plan research strategy for: [topic]"
prompt: |
  Create a research plan for: [user's topic]
  Depth level: [quick | standard | deep_dive]
  User goals: [any specific questions or context provided]

  Steps:
  1. Context Discovery:
     - Search {VAULT_ROOT}/{articles} and {VAULT_ROOT}/{concepts} for existing notes
     - Check {VAULT_ROOT}/{projects} for related active work
     - Determine the knowledge domain (e.g., Software, Finance, Science, Business)

  2. Duplicate Check:
     - If notes already exist on this topic, note them in the plan
     - Recommend "update existing" vs "create new" based on staleness

  3. Strategy Selection:
     - Pick a research strategy from the domain config (see below)
     - Adapt based on depth level

  4. Write the plan file at:
     {VAULT_ROOT}/{plans}/Plan_YYYY-MM-DD_Research_<Topic>.md
     using PLAN_TEMPLATE.md

  5. Return the plan file path.
```

After the planning agent returns, notify the user:

> Research plan created at `[plan file path]`. Review it and let me know when you're ready to proceed, or tell me what to adjust.

# Phase 2: Execution Agent (After User Confirmation)

Spawn a fresh execution agent with clean context:


> **Note:** Requires Claude Code agent capabilities (subagent spawning). If your environment does not support this, the skill falls back to single-context mode.
```
subagent_type: "general-purpose"
description: "Execute research plan: [topic]"
prompt: |
  Execute the research plan at: [plan file path]

  Instructions:
  1. Read the plan file. Note any user modifications or answers to questions.

  2. Conduct Research:
     - Use web search for current information
     - Fetch and read primary documentation
     - Gather practical examples and real-world usage
     - Track source quality (see Source Tracking below)

  3. Create the Main Research Note:
     - Path: {VAULT_ROOT}/{articles}/<Domain>/<Topic>/<Topic>.md
     - Use NOTE_TEMPLATE.md structure
     - Include inline citations: [^source-key]

  4. Create Atomic Concept Notes (standard + deep_dive only):
     - Path: {VAULT_ROOT}/{concepts}/<Category>/<ConceptName>.md
     - One concept per note, 1-3 paragraphs
     - Include "Related Concepts" section with wikilinks

  5. Create Visual Map (deep_dive only):
     - <Topic>_Map.canvas showing concept relationships
     - Use JSON Canvas format

  6. Create Examples (if applicable):
     - Save in {VAULT_ROOT}/{articles}/<Domain>/<Topic>/examples/

  7. Citation Log:
     - Append source tracking to plan file under "## Source Log"
     - Rate each source: [useful | partial | low-value]

  8. Link & Integrate:
     - If related to a project, add reference in project note
     - Update any existing notes that should cross-reference this topic

  9. Archive:
     - Move plan to {VAULT_ROOT}/{plans_archive}/
     - Mark plan status as "completed"

  Report back with a structured summary (see Output Format below).
```

# Research Strategies by Domain

Configure strategies per domain. Each strategy defines the search approach:

```yaml
strategies:
  software:
    primary: "Official docs, GitHub repos, RFCs/specs"
    secondary: "Blog posts from known experts, conference talks"
    validation: "Working code examples, benchmarks"
    avoid: "SEO-farm tutorials, outdated Stack Overflow"

  business:
    primary: "Industry reports, company filings, case studies"
    secondary: "Expert interviews, market analysis"
    validation: "Data points, financial metrics"
    avoid: "Promotional content, unverified claims"

  science:
    primary: "Peer-reviewed papers, textbooks, review articles"
    secondary: "Preprints, lab documentation"
    validation: "Reproducible methods, meta-analyses"
    avoid: "Pop-science oversimplifications"

  finance:
    primary: "Regulatory docs, academic research, market data"
    secondary: "Analyst reports, historical case studies"
    validation: "Backtested data, multiple independent sources"
    avoid: "Promotional material, single-source claims"

  general:
    primary: "Authoritative references, established sources"
    secondary: "Expert commentary, well-sourced articles"
    validation: "Cross-reference across 2+ independent sources"
    avoid: "Unverified claims, outdated information"
```

# Source Quality Tracking

Every source consulted during research gets logged:

```markdown
## Source Log

| # | Source | Type | Quality | Key Contribution |
|---|--------|------|---------|-----------------|
| 1 | [URL or title] | docs/paper/blog/video | useful/partial/low | What it provided |
| 2 | ... | ... | ... | ... |

### Quality Summary
- Sources consulted: N
- Useful: X | Partial: Y | Low-value: Z
- Primary insight sources: [list top 3]
```

# Research Resume (Continue Interrupted Research)

If the user says "continue research" or "resume research on X":

1. Search `{VAULT_ROOT}/{plans}/` for incomplete plans (status != completed)
2. Read the plan's checklist to identify remaining steps
3. Present status: "Found incomplete research on [topic]. Completed: X/Y steps. Resume from step Z?"
4. On confirmation, spawn execution agent with remaining steps only

# Visual Output Options

For deep dives, offer visual outputs:

- **Canvas Map**: JSON Canvas showing concept relationships and hierarchy
- **Concept Diagram**: Mermaid diagram embedded in the main note
- **Knowledge Graph**: Wikilink-based graph (leverages Obsidian's graph view)

# Output Format

The execution agent reports back:

```markdown
## Research Complete: [Topic]

**Depth**: [quick | standard | deep_dive]
**Domain**: [domain]

### Created
- Main note: [[Topic]] at {articles}/<Domain>/
- Concepts: [[Concept1]], [[Concept2]], ...
- Examples: [count] files (if any)
- Canvas: [[Topic_Map]] (if deep dive)

### Key Findings
1. [Finding 1]
2. [Finding 2]
3. [Finding 3]

### Source Quality
- [N] sources consulted, [X] rated useful
- Top sources: [list]

### Suggested Next Steps
- [ ] Review and annotate the main note
- [ ] Practice with examples (if applicable)
- [ ] Connect to [[RelatedProject]] (if applicable)
- [ ] Schedule review in 1 week
```

# Edge Cases

- **Topic too broad**: Planning agent breaks into sub-topics, suggests a series
- **Topic already covered**: Planning agent recommends updating existing note with delta
- **No good sources found**: Execution agent documents gaps, marks note as "incomplete"
- **User wants different depth mid-research**: Adjust plan, re-run execution agent
- **Multiple related topics**: Create a parent note linking sub-research

# Follow-up Protocol

If the user asks for changes after research is complete:
1. Read the existing research note
2. Make modifications directly (never duplicate)
3. Add new atomic concepts if needed
4. Update the source log with new sources
5. Update status if research becomes incomplete

# Customization

To add a new research domain:
1. Add a strategy entry to the strategies config
2. Define preferred source types and validation criteria
3. Optionally add domain-specific output sections
