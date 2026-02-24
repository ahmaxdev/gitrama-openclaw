---
name: gitrama
description: >
  Git history intelligence powered by AI. Use when the user asks about git history,
  commit messages, branch names, repo insights, code archaeology, or wants to understand
  what happened in a codebase. Triggers on: "git history", "commit message", "branch name",
  "who changed", "what happened", "repo summary", "code archaeology", "semantic search git",
  "generate commit", "smart commit", "git log analysis", "contributor insights".
version: 1.0.0
homepage: https://gitrama.ai
metadata:
  openclaw:
    emoji: "🌿"
    requires:
      env:
        - ANTHROPIC_API_KEY
      bins:
        - git
        - pip
      binsAnyOf:
        - python3
        - python
    primaryEnv: ANTHROPIC_API_KEY
    install:
      pip:
        - gitrama
---

# Gitrama — Git History Intelligence

Gitrama is a CLI tool that brings AI-powered semantic search and intelligence to your Git history. It includes **AskGIT**, an embedded AI assistant that understands your entire repo context.

## Capabilities

### 1. AskGIT — Semantic Git History Chat
Ask natural language questions about your repository:
- "What changes were made to the authentication module last month?"
- "Who has been the main contributor to the API layer?"
- "Summarize the last 20 commits"
- "What breaking changes happened between v1.0 and v2.0?"

**Command:** `gtr chat`

AskGIT automatically gathers context from 10 git subprocess calls (branch info, recent commits, diffs, contributors, file tree) and uses that to answer intelligently.

### 2. Smart Commit Message Generation
Generate conventional commit messages from staged changes:
- Analyzes your `git diff --staged`
- Produces properly formatted conventional commits (feat:, fix:, docs:, etc.)
- Respects your project's commit conventions

**Command:** `gtr commit`

### 3. Branch Name Generation
Generate clean, descriptive branch names from a task description:
- Follows git branch naming conventions
- Includes type prefixes (feature/, bugfix/, hotfix/)
- Keeps names concise and meaningful

**Command:** `gtr branch`

### 4. Git Log Analysis & Repo Insights
Get AI-powered analysis of your repository:
- Contributor activity patterns
- Code change frequency by area
- Release history summaries
- Technical debt indicators

**Command:** `gtr chat` then ask about repo insights

## Installation

Gitrama is distributed via PyPI:

```bash
pip install gitrama
```

Verify installation:

```bash
gtr version
```

## Configuration

Gitrama requires an API key for AI features. Set it as an environment variable:

```bash
export ANTHROPIC_API_KEY=your-key-here
```

Or configure via:

```bash
gtr config
```

## Usage Examples

When the user asks about git history or repo context, run the appropriate gitrama command:

```bash
# Start an interactive chat about the repo
gtr chat

# Generate a commit message for staged changes
gtr commit

# Generate a branch name
gtr branch "add user authentication with OAuth"

# Quick shortcuts
gtr c   # alias for commit
gtr b   # alias for branch
gtr ch  # alias for chat
```

## Important Notes

- Gitrama must be run inside a git repository
- AskGIT maintains a 40-message conversation history for multi-turn context
- The tool collects repo context automatically — no manual configuration needed
- All AI processing is done server-side via api.gitrama.ai — no sensitive IP runs locally

## Error Handling

If `gtr` is not found after install:
```bash
# Ensure pip scripts are on PATH
python3 -m gitrama --version
```

If API key errors occur:
```bash
# Verify the key is set
echo $ANTHROPIC_API_KEY
```

## Links

- Website: https://gitrama.ai
- PyPI: https://pypi.org/project/gitrama/
