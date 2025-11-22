# Complete Revision Checklist

Use this comprehensive checklist when revising content. Work top-down: structure → style → mechanics.

## Pre-Revision Setup

- [ ] Run `make lint` to identify formatting issues
- [ ] Run `make lint-fix` to auto-fix common problems
- [ ] Determine pipeline stage (Draft? Revise? Publish?)
- [ ] Set aside adequate time (don't rush)

## Level 1: Structure (Macro)

### Thesis & Focus
- [ ] **Clear main point** - Can I state the thesis in one sentence?
- [ ] **Every section serves the thesis** - Can I cut any section without losing the argument?
- [ ] **Single idea per file** - Does this file try to do too much?

### Organization
- [ ] **Logical section order** - Does each section build on the previous?
- [ ] **Strong opening** - Does it hook the reader and establish the thesis?
- [ ] **Strong closing** - Does it deliver on the promise and provide closure?
- [ ] **No tangents** - Are there digressions that could be cut or moved to separate files?

### Paragraphs
- [ ] **One idea per paragraph** - Can I summarize each paragraph in one sentence?
- [ ] **Topic sentences** - Does the first sentence signal what the paragraph is about?
- [ ] **Paragraph length varies** - Mix short (2-3 sentences) and long (6-8 sentences)?
- [ ] **Smooth transitions** - Does each paragraph connect to the next?

### Flow
- [ ] **Reader can follow** - Are there confusing leaps or gaps?
- [ ] **Appropriate pacing** - Too slow (belaboring)? Too fast (rushing)?
- [ ] **Balance** - Are sections roughly proportional to their importance?

### Structural Questions
- Where would a reader get lost?
- What can I cut without losing meaning?
- Is anything out of order?
- Are there gaps that need filling?

## Level 2: Style (Meso)

### Voice & Tone
- [ ] **Active voice** - Passive only when intentional?
- [ ] **Consistent tone** - Formal? Conversational? Appropriate for audience?
- [ ] **Appropriate hedging** - Not too many "maybe", "possibly", "might"?
- [ ] **Confident** - Committing to claims (not waffling)?

### Verbs
- [ ] **Strong verbs** - Replace "is", "have", "make", "get", "do" where possible
- [ ] **Action verbs** - Showing, not telling?
- [ ] **Consistent tense** - Past or present, but not switching?
- [ ] **No nominalizations** - "We investigated" not "We conducted an investigation"

### Nouns & Subjects
- [ ] **Concrete nouns** - Specific, not vague generalities?
- [ ] **Clear subjects** - Avoiding empty "it" and "there"?
- [ ] **Precise pronouns** - "This" and "that" have clear referents?

### Sentence Structure
- [ ] **Varied length** - Mix short (5-10 words), medium (15-20), long (25+)?
- [ ] **Varied openings** - Not every sentence starts the same way?
- [ ] **Parallel structure** - Lists use consistent grammar?
- [ ] **No run-ons** - Long sentences have proper punctuation?
- [ ] **Appropriate complexity** - Match audience sophistication?

### Clarity
- [ ] **No filler phrases** - Cut "It is important to note", "What I mean is", etc.?
- [ ] **No redundancy** - "End result", "past history", "future plans" → "result", "history", "plans"?
- [ ] **Specific, not vague** - Numbers, names, details instead of "significantly", "recently", "many"?
- [ ] **No jargon** - Technical terms defined or avoided?

### Rhythm & Flow
- [ ] **Read aloud test** - Does it sound natural when read aloud?
- [ ] **Breathing** - Can I read each sentence in one breath?
- [ ] **Cadence** - Mix staccato and flowing sentences?

### Style Questions
- Can I make any sentence shorter?
- Can I replace weak verbs with strong ones?
- Are my subjects clear and concrete?
- Where is the prose clunky or awkward?

## Level 3: Mechanics (Micro)

### Word Choice
- [ ] **Precise words** - Best word, not just adequate word?
- [ ] **No repetition** - Same word used too close together?
- [ ] **Appropriate connotation** - Word choice matches tone?
- [ ] **Vivid language** - Can I replace bland with colorful?

### Grammar & Punctuation
- [ ] **Grammar correct** - No subject-verb disagreement, dangling modifiers, etc.?
- [ ] **Punctuation correct** - Commas, semicolons, dashes used properly?
- [ ] **Apostrophes** - Correct possessives and contractions?
- [ ] **Quote marks** - Proper use and punctuation?

### Consistency
- [ ] **Tense consistent** - Not switching between past/present?
- [ ] **Voice consistent** - Not switching between first/third person?
- [ ] **Capitalization** - Consistent style for headings, terms?
- [ ] **Numbers** - Consistent style (spell out or numerals)?

### Formatting (Markdown)
- [ ] **Headings** - Proper hierarchy (H1 for title, H2 for sections, H3 for subsections)?
- [ ] **Lists** - Proper markdown syntax (-, *, or numbers)?
- [ ] **Code blocks** - Triple backticks with language specified?
- [ ] **Links** - Proper syntax, relative paths or wiki-style?
- [ ] **Emphasis** - *italic* and **bold** used appropriately?

### Spelling & Typos
- [ ] **Spell check** - No misspellings?
- [ ] **Homophones** - Their/there/they're, your/you're, its/it's correct?
- [ ] **Double words** - No accidental "the the"?
- [ ] **Missing words** - All necessary words present?

### Mechanical Questions
- Is every word the right word?
- Are there any errors?
- Is the formatting clean and correct?

## Blog-Specific Checks

### YAML Frontmatter
- [ ] **Slug** - URL-friendly, descriptive?
- [ ] **Title** - Accurate and compelling?
- [ ] **Date** - Correct format (Month Day, Year)?
- [ ] **Excerpt** - Concise summary (1-2 sentences)?
- [ ] **Categories** - Appropriate tags?

### Publishing
- [ ] **No TK placeholders** - All `[TK: ...]` resolved?
- [ ] **Links work** - Run `make check-links`?
- [ ] **Export test** - Run `make export-blog POST=file.md` to verify PDF?

## House Rulebook Compliance

### Markdown Quality
- [ ] **Clean markdown** - No weird formatting hacks?
- [ ] **Source of truth** - All content in markdown, not just exports?
- [ ] **No tabs** - Using spaces for indentation?
- [ ] **Final newline** - File ends with blank line?

### File Organization
- [ ] **One idea per file** - If covering multiple independent ideas, split?
- [ ] **Utilitarian filename** - Simple, descriptive, lowercase-with-hyphens?
- [ ] **Title inside file** - Using `# Title` as H1?
- [ ] **Proper directory** - In correct folder (blog/, projects/, etc.)?

### Links
- [ ] **Relative paths** - Using `../reference/file.md` format?
- [ ] **Or wiki-style** - Using `[[filename]]` format?
- [ ] **Links valid** - All links point to existing files?
- [ ] **No broken links** - Run `make check-links` to verify?

### Version Control
- [ ] **Append, don't delete** - Preserving drafts and iterations?
- [ ] **Commit message** - Clear description of changes?
- [ ] **Lint before commit** - Run `make lint` and `make lint-fix`?

## TK Resolution

### Finding TKs
- [ ] **Search for TKs** - Run `make search TERM="[TK:"`?
- [ ] **List all TKs** - Document what needs research?

### Resolving Each TK
- [ ] **Research completed** - Found sources/data/examples?
- [ ] **Content added** - Replaced TK with actual content?
- [ ] **Or deleted** - If not needed, removed entirely?
- [ ] **Citations added** - Sources properly credited?

## Final Checks

### Read-Through
- [ ] **Read aloud** - Does it sound natural?
- [ ] **Reader perspective** - Where would I get bored/confused/skeptical?
- [ ] **Completeness** - Did I deliver on the opening promise?

### Validation
- [ ] **Lint check** - Run `make lint` one more time?
- [ ] **Link check** - Run `make check-links` one more time?
- [ ] **Word count** - Run `make wordcount FILE=path` if tracking?
- [ ] **Stats** - Run `make stats` to see progress?

### Pipeline Stage
- [ ] **Ready for next stage** - Complete enough to advance?
- [ ] **Archive if done** - Should this move to archive/?
- [ ] **Update index** - Run `make update-index` if needed?

## Quick Reference: Common Issues

### Most Common Problems to Fix

1. **Weak verbs** - is, have, make, get, do → action verbs
2. **Passive voice** - "was done by" → active construction
3. **Filler phrases** - "It is important to note" → delete
4. **Vague language** - "significantly", "many" → specific numbers
5. **Redundancy** - "end result" → "result"
6. **Unclear pronouns** - "this" → "this [specific thing]"
7. **Monotonous rhythm** - vary sentence length
8. **TK placeholders** - research and replace
9. **Broken links** - fix or remove
10. **Formatting issues** - proper markdown syntax

### Emergency Quick Pass (5 minutes)

If you only have 5 minutes:

1. ✅ Search for and fix `[TK:...]` placeholders
2. ✅ Run `make lint-fix`
3. ✅ Run `make check-links` and fix broken links
4. ✅ Read opening and closing - do they deliver?
5. ✅ Search for "is", "have", "make" and replace where possible

### Weekend Review Prep (for Saturday feedback)

Before sharing for outside review:

1. ✅ Complete full revision (structure → style → mechanics)
2. ✅ Resolve all TK placeholders
3. ✅ Run `make lint` and `make lint-fix`
4. ✅ Run `make check-links`
5. ✅ Export to PDF to see how it looks: `make export-blog POST=file.md`
6. ✅ Read aloud once more
7. ✅ Add specific questions for reviewer at top of file

### Sunday Publish Checklist

Before publishing:

1. ✅ All reviewer feedback addressed
2. ✅ No TK placeholders: `make search TERM="[TK:"`
3. ✅ YAML frontmatter complete and correct
4. ✅ Links work: `make check-links`
5. ✅ Lint clean: `make lint`
6. ✅ Export looks good: `make export-blog POST=file.md`
7. ✅ Final read-through
8. ✅ Commit to git with clear message
9. ✅ Move to appropriate location (archive/ if done)

## Usage Tips

### For Long Documents
Work section by section rather than trying to revise the entire piece at once:
- Revise section 1 fully (structure → style → mechanics)
- Move to section 2
- Do final holistic pass at the end

### For Collaborative Review
Share the 3-column revision template with reviewers:
- They can fill it out as they read
- Gives you actionable feedback
- Teaches them your revision standards

### For Building Skills
Keep a revision log:
- Note common problems you encounter
- Build your personal "rules to remember"
- Review monthly to see patterns

### For Different Pipeline Stages

**Outline stage**: Structure checklist only
**Draft stage**: Skip mechanics, focus on getting ideas down
**Revise stage**: Full checklist (all three levels)
**Review stage**: Mechanics and final polish
**Publish stage**: Quick validation pass only
