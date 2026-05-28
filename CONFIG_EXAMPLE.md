# Research Skill — Configuration Example

> Copy the relevant sections into your project's `CLAUDE.md` to configure the research skill.

---

## Minimal Config

```markdown
## Research Configuration

Vault root: /path/to/your/vault
Directories:
- output: "Wiki/Articles"
- inbox: "Inbox"
```

That's it. The research skill will save notes to `Wiki/Articles/` and route unresolved threads to `Inbox/`.

---

## Full Configuration

Add to your `CLAUDE.md` or a dedicated config section. All paths relative to `{VAULT_ROOT}`.

### Directory Mapping

```yaml
research:
  output_dir: "Wiki/Articles"       # Where completed research notes are saved
  inbox_dir: "Inbox"                # Where unresolved threads land
  concepts_dir: "Wiki/Concepts"     # Where concept stubs are created
  sources_dir: "Sources"            # Optional: archive raw source material
```

### Research Depth

Controls how many sub-queries the Execution Agent spawns per research plan.

```yaml
  depth: standard
  # Options:
  #   quick    — 3-5 queries, 1 synthesis pass. Best for known topics.
  #   standard — 6-10 queries, 2 synthesis passes (default)
  #   deep     — 10+ queries, iterative refinement. Best for novel topics.
```

### Output Note Format

```yaml
  note_format: wiki-article
  # Options:
  #   wiki-article  — Structured: Background / Findings / Analysis / References (default)
  #   insight       — Atomic note, one key finding per file
  #   raw           — Lightly formatted dump of all retrieved content
```

### Source Preferences

Steer which source types the Execution Agent prioritizes.

```yaml
  source_preference:
    - official-docs       # First: official documentation and changelogs
    - academic-papers     # Second: arXiv, ACM, IEEE
    - engineering-blogs   # Third: dev blogs, Hacker News, Simon Willison
    - community           # Fourth: Reddit, Stack Overflow, GitHub Issues
```

### Auto-Link Behavior

```yaml
  auto_link: true
  # true  — Automatically add [[wikilinks]] to related existing notes (default)
  # false — Output plain text; user adds links manually
```

---

## Example: Obsidian PARA Vault

```markdown
## Research Configuration

Vault root: ~/Documents/MyVault
Directories:
- output_dir: "3-Resources/Articles"
- inbox_dir: "0-Inbox"
- concepts_dir: "3-Resources/Concepts"

Depth: standard
Note format: wiki-article
Auto-link: true
```

## Example: Flat Vault (Minimal Structure)

```markdown
## Research Configuration

Vault root: ~/notes
Directories:
- output_dir: "research"
- inbox_dir: "inbox"

Depth: quick
Note format: insight
Auto-link: false
```

---

## Domain Strategy Presets

Speed up configuration for common research domains.

### AI & Machine Learning

```yaml
research:
  output_dir: "Wiki/Articles/AI"
  depth: deep
  source_preference:
    - academic-papers
    - official-docs
    - engineering-blogs
```

### Product & Strategy

```yaml
research:
  output_dir: "Wiki/Articles/Product"
  depth: standard
  note_format: insight
  source_preference:
    - engineering-blogs
    - community
    - official-docs
```

### Technical Reference

```yaml
research:
  output_dir: "Wiki/Articles/Tech"
  depth: quick
  note_format: wiki-article
  source_preference:
    - official-docs
    - engineering-blogs
```

---

## Updating Configuration

Changes take effect on the next `/research` invocation. No restart needed.
