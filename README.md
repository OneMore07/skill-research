# Research Skill for Claude Code

When you need to deeply understand something, this skill plans the research, executes it across multiple sources, and saves structured notes you can actually use later.

No more one-shot prompts that forget what they found. No more copy-pasting into notes manually.

## Example Session

```
You: /research React Server Components

Orchestrator: I'll plan this research. Checking your vault for existing notes...

  Planning Agent:
  - Found 0 existing notes on this topic
  - Domain: software
  - Strategy: official docs + RFCs first, expert blogs second
  - Depth: standard (main note + atomic concepts)

Orchestrator: Research plan created at Plans/Plan_2025-01-15_Research_RSC.md
  Review it and let me know when ready, or tell me what to adjust.

You: Looks good, but add a comparison with Next.js App Router.

Orchestrator: Updated. Executing research now...

  Execution Agent:
  - Searched 8 sources, rated 6 as useful
  - Created main note: Wiki/Articles/Software/React-Server-Components.md
  - Extracted concepts: [[Server Component]], [[Client Component]],
    [[RSC Payload]], [[Streaming SSR]]
  - Added 3 code examples

Orchestrator:
  Research complete. Key findings:
  1. RSCs eliminate client JS for static content, reducing bundle size
  2. Mental model shifts to "server by default"
  3. Data fetching moves into components, removing useEffect patterns

  Top sources: React RFC, Next.js docs, Dan Abramov's deep-dive
```

## Quick Start

1. Copy the skill into your Claude Code skills directory:

```bash
cp -r research/ ~/.claude/skills/research/
# Or for project-level:
cp -r research/ .claude/skills/research/
```

2. Edit the `directories` section in `SKILL.md` to match your vault paths.

3. Run your first research:

```
/research <any topic you want to understand>
```

That's it. The skill handles planning, execution, and note organization.

## How It Works

```
                         +-----------------+
                         |      You        |
                         +--------+--------+
                                  |
                           /research X
                                  |
                         +--------v--------+
                         |  Orchestrator   |
                         |  (main agent)   |
                         +--------+--------+
                                  |
                    +-------------+-------------+
                    |                           |
           +-------v-------+          +--------v--------+
           | Planning Agent |          | Execution Agent |
           | (subagent #1)  |          | (subagent #2)   |
           +-------+-------+          +--------+--------+
                   |                           |
        - Check vault for dupes      - Web search & fetch
        - Pick domain strategy       - Write main note
        - Write plan file            - Extract concepts
        - Return for review          - Log sources
                   |                  - Build canvas map
                   v                           |
           +-------+-------+                   v
           |  [User Review] |          +-------+--------+
           |  Confirm/Edit  |          |  Your Vault    |
           +---------------+          +----------------+
```

**Why multi-agent?** Single-prompt research burns context on planning, leaving less room for actual research. Splitting the work gives each agent a full context window for its job. The result: deeper research, better notes, fewer wasted tokens.

## Depth Levels

| Level | When to use | What you get | Time |
|-------|-------------|--------------|------|
| **Quick** | "I just need the gist" | Single note, top sources only | ~2 min |
| **Standard** | Default for most topics | Main note + atomic concepts + examples | ~5 min |
| **Deep Dive** | "I need to master this" | Full note tree + canvas map + cross-refs | ~10 min |

Trigger words:
- Quick: "quick overview of...", "brief look at..."
- Standard: just `/research <topic>` (default)
- Deep Dive: "deep dive into...", "comprehensive research on..."

## Domain Strategies

The skill adapts its search approach based on the topic domain:

| Domain | Primary Sources | Validation Method |
|--------|----------------|-------------------|
| **Software** | Official docs, GitHub repos, RFCs | Working code examples |
| **Business** | Industry reports, filings, case studies | Data points, metrics |
| **Science** | Peer-reviewed papers, textbooks | Reproducible methods |
| **Finance** | Regulatory docs, market data | Backtested data, multi-source |
| **General** | Authoritative references | Cross-reference 2+ sources |

You can add custom domains by editing the `strategies` section in `SKILL.md`.

## Output Structure

After research completes, your vault contains:

```
Wiki/
+-- Articles/
|   +-- Software/
|       +-- React-Server-Components/
|           +-- React-Server-Components.md    <- Main research note
|           +-- examples/
|               +-- basic-rsc.tsx
|               +-- data-fetching.tsx
+-- Concepts/
    +-- React/
        +-- Server-Component.md               <- Atomic concept
        +-- Client-Component.md
        +-- RSC-Payload.md

Plans/Archive/
+-- Plan_2025-01-15_Research_RSC.md           <- Archived plan with source log
```

## Resume Feature

Research got interrupted? Pick up where you left off:

```
/research continue
```

The skill finds incomplete plans, shows you what's done and what remains, and resumes from the next uncompleted step.

## Requirements

- **Claude Code with agent/subagent capabilities** (Task tool / Agent tool). This skill spawns separate agents for planning and execution. Not all AI assistants or Claude interfaces support this — it requires Claude Code's multi-agent orchestration.
- **Web search access** for the execution agent to fetch current sources.
- **A markdown-based vault** (Obsidian, Logseq, or any folder of `.md` files).

## Configuration

Copy `CONFIG_EXAMPLE.md` from the skill directory as a starting point, then customize to your vault structure. At minimum, edit the `directories` block in `SKILL.md`:

```yaml
directories:
  plans: "Plans/"
  plans_archive: "Plans/Archive/"
  articles: "Wiki/Articles/"
  concepts: "Wiki/Concepts/"
  sources: "Sources/"
  journal: "Journal/"
  projects: "Projects/"
```

See [`CONFIG_EXAMPLE.md`](./CONFIG_EXAMPLE.md) for the full configuration reference, including depth presets, domain strategy overrides, note format options, and auto-link settings.

## License

MIT License. See [LICENSE](./LICENSE).
