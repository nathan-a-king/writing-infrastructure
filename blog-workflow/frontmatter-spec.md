# YAML Frontmatter Specification

Complete reference for blog post frontmatter in the vault.

## Required Structure

```yaml
---
slug: url-friendly-identifier
title: "Display Title"
date: Month Day, Year
excerpt: "Brief summary for previews"
categories: ["Category1", "Category2"]
---
```

## Field Specifications

### slug

**Type**: String (unquoted)
**Required**: Yes
**Format**: lowercase-with-hyphens

**Rules**:
- Only lowercase letters, numbers, and hyphens
- No spaces, underscores, or special characters
- No leading or trailing hyphens
- 3-10 words ideal length
- Should reflect main topic/keywords

**Valid Examples**:
```yaml
slug: mcp-isnt-dead
slug: game-theory-basics
slug: 2024-year-in-review
slug: how-to-write
```

**Invalid Examples**:
```yaml
❌ slug: My Post            # Has spaces, capitals
❌ slug: post_one           # Has underscore
❌ slug: -leading-hyphen    # Starts with hyphen
❌ slug: special!chars      # Has special characters
```

**Generation Algorithm**:
```
1. Take post title
2. Convert to lowercase
3. Replace spaces with hyphens
4. Remove special characters
5. Remove articles (a, an, the) if length > 5 words
6. Limit to 10 words max
```

**Example Generations**:
- "MCP Isn't Dead—It's Evolving" → `mcp-isnt-dead-its-evolving`
- "The Five Laws of Game Theory" → `five-laws-game-theory` (removed "the")
- "Building AI Products That Users Love" → `building-ai-products-users-love`

### title

**Type**: String (quoted)
**Required**: Yes
**Format**: Free text, quoted with double quotes

**Rules**:
- Must be quoted (even if no special characters)
- 3-10 words ideal
- Can use Title Case or sentence case
- Can include punctuation (—, :, ?, !)
- Should match or expand on H1 in content

**Valid Examples**:
```yaml
title: "MCP Isn't Dead—It's Evolving"
title: "Game Theory for Product Managers"
title: "How to Write Every Day"
title: "Why I Left Google"
```

**Invalid Examples**:
```yaml
❌ title: My Post          # Not quoted
❌ title: 'My Post'        # Single quotes (prefer double)
❌ title: "Post"           # Too vague
```

**Title Formatting Guidelines**:

**Title Case** (recommended for formal posts):
- Capitalize: First word, last word, all major words
- Lowercase: a, an, the, and, but, or, for, nor, at, by, in, of, on, to, up

**Sentence case** (for casual or how-to posts):
- Capitalize: First word, proper nouns
- Lowercase: Everything else

**Examples**:
- Title Case: "The Art of Product Thinking"
- Sentence case: "The art of product thinking"
- Title Case: "Building Products in Public"
- Sentence case: "Building products in public"

### date

**Type**: String (unquoted)
**Required**: Yes
**Format**: Month Day, Year

**Rules**:
- Full month name (not abbreviated)
- Day as number (no leading zero for 1-9)
- Comma after day
- Four-digit year
- Space between each component

**Valid Examples**:
```yaml
date: November 22, 2025
date: January 1, 2024
date: December 31, 2023
```

**Invalid Examples**:
```yaml
❌ date: Nov 22, 2025       # Abbreviated month
❌ date: 11/22/2025         # Numeric format
❌ date: 22 November 2025   # Wrong order
❌ date: November 22 2025   # Missing comma
❌ date: November 22, 25    # Two-digit year
```

**Current Date**: Use actual publication date (not draft creation date)

**Backdating**: OK if republishing old content, but note original date in post body

### excerpt

**Type**: String (quoted)
**Required**: Yes
**Format**: 1-2 complete sentences, 15-30 words

**Rules**:
- Must be quoted (even if no special characters)
- 1-2 sentences (complete sentences, not fragments)
- 15-30 words ideal (brief but compelling)
- No spoilers (don't give away punchline)
- Standalone (makes sense without reading post)
- Should hook reader and create curiosity

**Valid Examples**:
```yaml
excerpt: "Everyone thinks MCP failed. But the reports of its death are greatly exaggerated—here's why."

excerpt: "Game theory isn't just for economists. It's a mental model that transforms how you make product decisions."

excerpt: "I've been writing daily for 500 days. Here's what I learned about building a sustainable practice."
```

**Invalid Examples**:
```yaml
❌ excerpt: This post is about writing
   # Too vague, not compelling

❌ excerpt: In this post I'll discuss game theory and how it applies to product management and also share some examples from my experience
   # Too long (25 words), boring construction

❌ excerpt: "The five laws are: reciprocity, commitment, social proof, authority, and scarcity."
   # Spoiler (gives away the content)

❌ excerpt: A guide to writing
   # Fragment, not complete sentence
```

**Excerpt Formulas**:

**Problem-Solution**:
"[Common problem]. [Why solution works]."
- "Most writing advice is generic. Here's a framework that actually works."

**Contrarian**:
"Everyone thinks [X]. But [why they're wrong]."
- "Everyone thinks AI will replace writers. But they're missing the real story."

**Curiosity Gap**:
"I [did X] and discovered [surprising thing]."
- "I analyzed 100 viral posts and found one surprising pattern."

**Big Promise**:
"Here's how [technique] [transformed Y]."
- "Here's how game theory transformed my product decisions."

**Question Hook**:
"[Provocative question]. [Hint at answer]."
- "Why do great writers read bad books? The answer might surprise you."

### categories

**Type**: Array of strings
**Required**: Yes
**Format**: JSON array syntax with quoted strings

**Rules**:
- Must use bracket syntax: ["Cat1", "Cat2"]
- Each category must be quoted
- 1-3 categories per post (1-2 ideal)
- Use existing categories when possible
- Title Case for category names
- Broad enough to group posts, specific enough to be useful

**Valid Examples**:
```yaml
categories: ["Writing"]
categories: ["AI", "Product"]
categories: ["Engineering", "Tutorial"]
```

**Invalid Examples**:
```yaml
❌ categories: Writing, AI
   # Missing brackets and quotes

❌ categories: [Writing, AI]
   # Missing quotes around categories

❌ categories: ["writing", "ai"]
   # Lowercase (should be Title Case)

❌ categories: ["Writing", "AI", "Product", "Tutorial", "Opinion"]
   # Too many categories (limit 3)
```

**Standard Categories in Vault**:

Based on existing blog posts, use these categories:
- **AI** - Artificial intelligence, ML, LLMs
- **Writing** - Writing craft, techniques, practices
- **Product** - Product management, decisions, strategy
- **Engineering** - Code, technical implementation
- **Productivity** - Workflows, habits, systems
- **Opinion** - Perspective pieces, commentary
- **Tutorial** - How-to guides, step-by-step instructions

**Category Selection Guide**:

**Primary category** (content focus):
- What is this post primarily about?
- Choose the main topic

**Secondary category** (format or angle):
- How is this presented?
- What's the approach?

**Examples**:
- AI topic, product angle → ["AI", "Product"]
- Writing topic, how-to format → ["Writing", "Tutorial"]
- Engineering topic, opinion piece → ["Engineering", "Opinion"]
- Productivity topic, solo → ["Productivity"]

**Creating New Categories**:
- Check existing categories first: `make search TERM="categories:"`
- Only create if none of the existing fit
- Keep category list manageable (10-15 max total)
- Merge similar categories when possible

## Complete Example

```yaml
---
slug: game-theory-for-product-managers
title: "Game Theory for Product Managers"
date: November 22, 2025
excerpt: "Game theory isn't just for economists. Here's how it transforms everyday product decisions."
categories: ["Product", "Tutorial"]
---
```

## Validation Checklist

Before publishing, verify frontmatter:

### slug
- [ ] Lowercase only
- [ ] Hyphens between words (no spaces, underscores)
- [ ] 3-10 words
- [ ] Descriptive of content
- [ ] No special characters

### title
- [ ] Quoted with double quotes
- [ ] Compelling and specific
- [ ] 3-10 words
- [ ] Matches content
- [ ] Proper capitalization

### date
- [ ] Full month name (not abbreviated)
- [ ] Correct format: "Month Day, Year"
- [ ] Comma after day
- [ ] Four-digit year
- [ ] Accurate publication date

### excerpt
- [ ] Quoted with double quotes
- [ ] 1-2 complete sentences
- [ ] 15-30 words
- [ ] Compelling hook
- [ ] No spoilers
- [ ] Standalone (makes sense without post)

### categories
- [ ] Array format: ["Cat1", "Cat2"]
- [ ] All categories quoted
- [ ] 1-3 categories total
- [ ] Title Case
- [ ] Uses existing categories when possible

## Common Validation Errors

### Error: Missing quotes
```yaml
❌ title: My Post
✅ title: "My Post"

❌ excerpt: A brief summary
✅ excerpt: "A brief summary"
```

### Error: Wrong date format
```yaml
❌ date: 11/22/2025
❌ date: Nov 22, 2025
❌ date: 2025-11-22
✅ date: November 22, 2025
```

### Error: Categories not array
```yaml
❌ categories: Writing, AI
❌ categories: [Writing, AI]
✅ categories: ["Writing", "AI"]
```

### Error: Slug not URL-friendly
```yaml
❌ slug: My Great Post!
❌ slug: my_post
✅ slug: my-great-post
```

### Error: Missing closing ---
```yaml
❌ ---
   slug: my-post
   title: "My Post"
   date: November 22, 2025
   excerpt: "Summary"
   categories: ["Writing"]
   # Missing closing ---

✅ ---
   slug: my-post
   title: "My Post"
   date: November 22, 2025
   excerpt: "Summary"
   categories: ["Writing"]
   ---
```

## Automated Validation

### Search for Malformed Frontmatter

**Find posts missing frontmatter**:
```bash
grep -L "^---" blog/*.md
```

**Find posts with malformed categories**:
```bash
grep -E "categories: [^[]" blog/*.md
```

**Find posts with wrong date format**:
```bash
grep -E "date: [0-9]{1,2}/[0-9]{1,2}/[0-9]{4}" blog/*.md
```

**Find posts with unquoted titles**:
```bash
grep -E "^title: [^\"']" blog/*.md
```

### Lint Integration

The `make lint` command checks:
- Frontmatter exists (opening and closing `---`)
- Basic YAML syntax validity

For full frontmatter validation, manually review each field against this spec.

## Template Variables

The blog template (`templates/blog.md`) uses these placeholders:

```yaml
---
slug: {{SLUG}}
title: "{{TITLE}}"
date: {{DATE}}
excerpt: "{{EXCERPT}}"
categories: ["{{CATEGORY}}"]
---
```

When using `make new`:
1. Script prompts for each value
2. Substitutes `{{PLACEHOLDER}}` with user input
3. Creates file in `blog/` directory

**Manual substitution**:
- Copy template
- Replace each `{{PLACEHOLDER}}` with actual value
- Ensure format matches this spec

## Export Impact

When running `make export-blog POST=blog/post.md`:

1. **Frontmatter is stripped** from PDF
2. **Title** becomes PDF title (from H1 in content, not frontmatter)
3. **Metadata** is not included in PDF output

**Implication**: PDF doesn't need frontmatter to be valid, but web/blog publishing does.

**Best practice**: Always validate frontmatter before publishing, even if PDF export works without it.

## Version History

**Current version**: 1.0

**Format**: YAML frontmatter with 5 required fields
**Fields**: slug, title, date, excerpt, categories
**Syntax**: Strict YAML with specific format requirements per field

**Future considerations**:
- Tags (separate from categories?)
- Author (for multi-author blogs)
- Draft status (draft: true/false)
- SEO metadata (description, keywords)

For now, stick to the five required fields to maintain consistency across all vault blog posts.
