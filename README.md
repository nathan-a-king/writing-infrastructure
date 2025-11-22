# Vault Writing & Editing Skills

Project-specific skills and agents for the vault knowledge management system, focused on writing, editing, and argument strengthening.

## Overview

This collection provides specialized capabilities for:
- **Content revision** - Systematic prose improvement
- **Argument strengthening** - Logic analysis and gap detection
- **Blog publishing** - Metadata management and workflow
- **Pipeline tracking** - Progress monitoring through weekly stages

## Skills & Agents

### Core Context

#### vault-context
**Type**: Skill (always active)
**Purpose**: Foundation skill providing vault structure, workflows, and command awareness

**Provides**:
- Directory structure and file conventions
- Weekly writing pipeline (Mon-Sun stages)
- House rulebook principles
- Make command reference
- Template system

**When active**: Automatically when working with vault files

**Use when**: Need context about vault organization, workflows, or available commands

---

### Argument Strengthening

#### argument-analysis
**Type**: Skill (context framework)
**Purpose**: Claim-Evidence-Warrant framework for analyzing arguments

**Provides**:
- CEW methodology
- Toulmin model
- Rogerian argument
- Logical fallacy detection
- Steel-manning techniques

**When active**: When analyzing or strengthening arguments

**Use when**: Need framework for improving logic, detecting gaps, or generating counterarguments

#### argument-strengthener
**Type**: Agent (specialized worker)
**Purpose**: Deep argument analysis and improvement

**Capabilities**:
- Map argument structure
- Check CEW completeness
- Identify logical gaps and fallacies
- Generate steel-man counterarguments
- Suggest evidence needs

**Tool permissions**: Read, Grep, Glob (read-only)

**Invocation**: "Strengthen arguments in [file]" or "Check logic in [section]"

**Best for**: Your top priority - strengthening logic and improving reasoning

---

### Content Revision

#### revision-framework
**Type**: Skill (methodology)
**Purpose**: 3-column revision method and systematic prose improvement

**Provides**:
- 3-column method (Problem/Diagnosis/Fix)
- Top-down revision (Structure → Style → Mechanics)
- Common prose problems and fixes
- TK placeholder system
- Revision checklist

**When active**: When revising or editing content

**Use when**: Need systematic approach to improving prose quality

#### revision-agent
**Type**: Agent (specialized worker)
**Purpose**: Systematic prose revision using 3-column method

**Capabilities**:
- Structural revision (organization, flow, completeness)
- Style revision (voice, verbs, clarity, rhythm)
- Mechanical revision (word choice, grammar, formatting)
- House rulebook enforcement
- Pipeline-aware depth adjustment

**Tool permissions**: Read, Grep, Edit (advisory mode)

**Invocation**: "Revise [file]" or "This is Friday revision - go deep on [file]"

**Best for**: Friday revision stage - systematic top-down improvement

#### editor-agent
**Type**: Agent (specialized worker)
**Purpose**: Line-level editing for clarity, concision, and style

**Capabilities**:
- Sentence-level clarity improvements
- Concision (cutting filler, redundancy)
- Style enhancement (verbs, rhythm, word choice)
- Grammar and punctuation
- Read-aloud testing

**Tool permissions**: Read, Grep, Edit (advisory mode)

**Invocation**: "Polish the prose in [file]" or "Edit this for clarity: [text]"

**Best for**: Final polish after structure is solid

---

### Blog Publishing

#### blog-workflow
**Type**: Skill (publishing workflow)
**Purpose**: Blog post creation, metadata, and publishing

**Provides**:
- YAML frontmatter specification
- Auto-generation (slugs, excerpts, categories)
- Publishing checklist
- Export to PDF workflow
- Frontmatter validation

**When active**: When working with blog posts

**Use when**: Creating blog posts, managing metadata, or publishing

---

### Progress Tracking

#### pipeline-tracker
**Type**: Agent (workflow monitor)
**Purpose**: Track content through weekly writing stages

**Capabilities**:
- Identify pipeline stage for each piece
- Generate status dashboard
- Detect bottlenecks
- Suggest next actions
- Track writing metrics

**Tool permissions**: Read, Grep, Glob (read-only)

**Invocation**: "What's my pipeline status?" or "Generate weekly dashboard"

**Best for**: Weekly reviews, understanding what to work on next

---

## How to Use

### Typical Workflows

#### Monday-Tuesday: Capture & Cluster
**Active skills**: vault-context
**Actions**: Capture in daily notes, no agents needed yet

#### Wednesday: Outline
**Active skills**: vault-context, argument-analysis (if argument-heavy)
**Agents**: None (too early)
**Actions**: Create outline structure

#### Thursday: Draft
**Active skills**: vault-context
**Agents**: None (focus on speed, not quality)
**Actions**: Fast draft with TK placeholders

#### Friday: Revision ⭐
**Active skills**: vault-context, revision-framework, argument-analysis
**Agents**:
1. **revision-agent** - Full systematic revision (structure, style, mechanics)
2. **argument-strengthener** - Logic and reasoning (if needed)
3. **editor-agent** - Final polish (optional, if time)

**Actions**: Deep revision, TK resolution, systematic improvement

#### Saturday: Review
**Active skills**: vault-context
**Agents**: None (external feedback stage)
**Actions**: Get outside feedback, address notes

#### Sunday: Publish
**Active skills**: vault-context, blog-workflow (if blog post)
**Agents**:
- **pipeline-tracker** - Check readiness
- **editor-agent** - Final polish (if needed)

**Actions**: Final checks, publish or archive

---

## Agent Usage Patterns

### For Deep Revision (Friday)
```
Sequential workflow:
1. "Revise blog/post.md" → revision-agent
   - Structure, style, mechanics
2. "Strengthen arguments in blog/post.md" → argument-strengthener
   - Logic, gaps, counterarguments
3. "Polish the prose in blog/post.md" → editor-agent
   - Final line-level refinement
```

### For Argument-Heavy Pieces
```
1. "Strengthen arguments in projects/essay.md" → argument-strengthener
   - Map claims, identify gaps
2. "Revise projects/essay.md" → revision-agent
   - Fix structure and style
3. Apply fixes, iterate if needed
```

### For Quick Polish
```
"Edit this for clarity: [paste text]" → editor-agent
- Skip full revision, just polish sentences
```

### For Weekly Review
```
"What's my pipeline status?" → pipeline-tracker
- See what's where
- Get next action suggestions
```

---

## File Structure

```
.claude/skills/
├── README.md (this file)
├── vault-context/
│   ├── SKILL.md
│   └── make-commands.md
├── argument-analysis/
│   ├── SKILL.md
│   ├── fallacies.md
│   └── frameworks.md
├── argument-strengthener/
│   └── SKILL.md
├── revision-framework/
│   ├── SKILL.md
│   └── checklist.md
├── revision-agent/
│   └── SKILL.md
├── editor-agent/
│   └── SKILL.md
├── blog-workflow/
│   ├── SKILL.md
│   └── frontmatter-spec.md
└── pipeline-tracker/
    └── SKILL.md
```

## Skill Discovery

Claude automatically discovers these skills when:
1. You work with vault files
2. You mention relevant keywords (revise, strengthen, edit, pipeline, blog, etc.)
3. You explicitly invoke agents

**To see all available skills**:
```
What skills are available?
```

**To inspect a specific skill**:
```bash
cat .claude/skills/skill-name/SKILL.md
```

---

## Integration with Make Commands

Skills are aware of and suggest relevant Make commands:

### Before Revision
```bash
make lint           # Check formatting
make lint-fix       # Auto-fix issues
```

### During Work
```bash
make search TERM="keyword"     # Find related content
make wordcount FILE=path       # Track length
make recent                    # See what's active
make todo                      # Find TODO items
```

### After Revision
```bash
make check-links               # Validate links
make search TERM="[TK:"        # Find placeholders
make lint                      # Final check
make export-blog POST=path     # Test export
```

### Weekly Review
```bash
make stats                     # Vault statistics
make track-words              # Update word count history
make backup                    # Create backup
```

---

## Customization

### Adding Your Own Skills

1. Create directory: `.claude/skills/my-skill/`
2. Add `SKILL.md` with frontmatter:
   ```yaml
   ---
   name: my-skill
   description: What it does and when to use it
   ---
   ```
3. Write instructions for Claude
4. Add supporting files if needed

### Modifying Existing Skills

Skills are markdown files - edit them directly:
```bash
code .claude/skills/skill-name/SKILL.md
```

Changes take effect immediately (restart Claude Code if needed).

---

## Tips for Best Results

### 1. Be Specific in Requests
❌ "Edit this"
✅ "Edit this for clarity" or "Polish the prose in blog/post.md"

### 2. Tell Agents Your Context
❌ "Revise this"
✅ "This is Friday revision - go deep on blog/post.md"

### 3. Use Agents Sequentially, Not Simultaneously
❌ "Revise and strengthen arguments and edit"
✅ Use revision-agent, then argument-strengthener, then editor-agent

### 4. Match Agent to Pipeline Stage
- **Outline stage**: No agents yet
- **Draft stage**: No agents (focus on speed)
- **Revise stage**: revision-agent + argument-strengthener
- **Publish stage**: editor-agent (polish only)

### 5. Combine Agents with Tools
```
After revision-agent suggests fixes:
- Run make lint
- Run make check-links
- Apply changes
- Run make lint again
```

---

## Troubleshooting

### "Claude doesn't use my skill"
**Check**:
1. Is the description specific enough? (Include "Use when...")
2. Is YAML frontmatter valid? (Opening/closing `---`)
3. Is the skill in `.claude/skills/`?
4. Are you mentioning relevant keywords?

### "Agent gives wrong depth"
**Fix**: Specify pipeline stage in request
- ❌ "Revise this"
- ✅ "This is Thursday draft - light pass only"
- ✅ "This is Friday revision - full systematic revision"

### "Too many suggestions, can't apply them all"
**Fix**: Ask agent to prioritize
- "What are the top 3 critical fixes?"
- "Focus on clarity only, skip style"

### "Agent conflicts with my style"
**Fix**: Give clear direction
- "Keep conversational tone"
- "This is formal, not casual"
- "Preserve my voice, just fix clarity"

---

## Quick Reference

| Task | Use This | Command |
|------|----------|---------|
| Full Friday revision | revision-agent | "Revise [file]" |
| Strengthen arguments | argument-strengthener | "Strengthen arguments in [file]" |
| Final polish | editor-agent | "Polish prose in [file]" |
| Check pipeline | pipeline-tracker | "What's my pipeline status?" |
| Create blog post | blog-workflow | "Create new blog post about [topic]" |
| Find TK gaps | vault-context | `make search TERM="[TK:"` |
| Validate links | vault-context | `make check-links` |
| Export blog | blog-workflow | `make export-blog POST=[file]` |

---

## Version

**Current**: 1.0
**Created**: November 2025
**Focus**: Writing, editing, argument strengthening

**Future enhancements**:
- Research agent (TK placeholder resolution)
- Cross-reference agent (link suggestions)
- Archive manager (auto-archiving)
- Content clustering (theme detection)

For questions or improvements, edit this README or skill files directly.
