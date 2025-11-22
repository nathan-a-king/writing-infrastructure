# Make Commands Reference

Complete reference for all vault automation commands.

## Content Creation

### `make daily`
Creates today's daily note if it doesn't exist.
- Path: `daily/YYYY/MM/YYYY-MM-DD.md`
- Template includes: top 3, log, gratitude sections

**Example**:
```bash
make daily
# Creates: daily/2025/11/2025-11-22.md
```

### `make new`
Interactive file creation wizard.
- Prompts for file type (blog, letter, project, daily)
- Uses templates with variable substitution
- Creates file in appropriate directory

**Example**:
```bash
make new
# Interactive prompts guide you through creation
```

## Export & Publishing

### `make export LETTER=path`
Export letter to PDF using Pandoc + xelatex.
- Requires: Pandoc, xelatex or lualatex
- Outputs: PDF in same directory as source

**Example**:
```bash
make export LETTER=letters/cover-letter.md
# Creates: letters/cover-letter.pdf
```

### `make export-blog POST=path`
Export blog post to PDF (strips YAML frontmatter).
- Removes frontmatter before PDF generation
- Uses custom CSS from style.css if available

**Example**:
```bash
make export-blog POST=blog/mcp-isnt-dead.md
# Creates: blog/mcp-isnt-dead.pdf
```

## Search & Discovery

### `make search TERM=keyword`
Full-text search across all markdown files.
- Case-insensitive
- Excludes .git directory
- Shows file path and matching lines

**Example**:
```bash
make search TERM="game theory"
# Searches all .md files for "game theory"
```

### `make wordcount FILE=path`
Count words and lines in a file.

**Example**:
```bash
make wordcount FILE=projects/game-theory/chapter-1.md
# Output: 3424 words, 287 lines
```

### `make recent`
Show last 10 modified files with timestamps and previews.
- Sorted by modification time (newest first)
- Shows first non-empty line as preview

**Example**:
```bash
make recent
# 📂 Recently modified files (last 10):
# 2025-11-22 14:30 - blog/new-post.md
#   Preview: Building Better Arguments
```

### `make todo`
Find all TODO, FIXME, and NOTE comments.
- Searches all markdown files
- Shows file path and line number

**Example**:
```bash
make todo
# 📝 TODO/FIXME/NOTE comments:
# projects/game-theory/chapter-1.md:42:TODO: Add citation
```

### `make tags`
Extract and index all #hashtags from content.

**Example**:
```bash
make tags
# Generates tag index showing all tags and where they're used
```

### `make graph`
Generate Mermaid visualization of internal links.
- Shows connections between files
- Helps identify orphaned content

**Example**:
```bash
make graph
# Creates link graph in Mermaid format
```

## Quality & Maintenance

### `make lint`
Check for markdown formatting issues:
- Trailing whitespace
- Multiple blank lines
- Header spacing
- Tab characters
- Missing final newlines
- 18 total issue types

**Example**:
```bash
make lint
# ❌ blog/post.md:23: Trailing whitespace
# ❌ projects/draft.md:45: Multiple blank lines
```

### `make lint-fix`
Auto-fix common formatting issues.
- Removes trailing whitespace
- Fixes blank line issues
- Ensures final newlines
- Creates backup before changes

**Example**:
```bash
make lint-fix
# ✅ Fixed 5 issues in 3 files
```

### `make check-links`
Validate internal links.
- Checks relative path links
- Checks wiki-style [[links]]
- Reports broken or missing targets

**Example**:
```bash
make check-links
# ⚠️ Broken link in blog/post.md: [[missing-file]]
```

### `make update-index`
Auto-update all index.md files.
- Scans directories for index.md
- Updates file listings
- Maintains index freshness

**Example**:
```bash
make update-index
# ✅ Updated 4 index files
```

## Analytics & Tracking

### `make stats`
Display vault statistics dashboard:
- Total markdown files
- Total words
- Blog posts count
- Letters count
- Daily notes count
- Recent activity (last 5 modified)

**Example**:
```bash
make stats
# 📊 Vault Statistics
# Total markdown files: 42
# Total words: 28,453
# Blog posts: 8
# Daily notes: 14
```

### `make track-words`
Track word count history over time.
- Logs total word count with timestamp
- Useful for tracking writing progress

**Example**:
```bash
make track-words
# Appends current word count to history log
```

## Backup & Cleanup

### `make backup`
Create timestamped backup archive.
- Creates .tar.gz backup
- Includes all markdown files
- Excludes generated PDFs and .git

**Example**:
```bash
make backup
# 📦 Created: backups/vault-2025-11-22-143022.tar.gz
```

### `make clean`
Remove all generated PDF files.
- Finds and deletes all .pdf files
- Use before backups to reduce size

**Example**:
```bash
make clean
# 🧹 Cleaning generated PDFs...
# ✅ Done
```

## Git Integration

### `make commit MSG="message"`
Quick git commit.
- Stages all changes (git add -A)
- Commits with provided message
- Does NOT push to remote

**Example**:
```bash
make commit MSG="Add new blog post"
# ✅ Committed with message: Add new blog post
```

## Usage Tips

1. **Chain commands** for common workflows:
   ```bash
   make lint-fix && make commit MSG="Fix formatting"
   ```

2. **Check before committing**:
   ```bash
   make lint && make check-links && make commit MSG="..."
   ```

3. **Weekly review workflow**:
   ```bash
   make stats && make recent && make todo
   ```

4. **Publishing workflow**:
   ```bash
   make lint-fix && make export-blog POST=blog/post.md
   ```

5. **Backup workflow**:
   ```bash
   make clean && make backup
   ```
