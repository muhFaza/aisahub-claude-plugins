# Aisahub CLAUDE.md Golden Reference

## How This Reference Works

Each section below defines a required or recommended section for CLAUDE.md files. The section-auditor agent evaluates the target CLAUDE.md against these definitions one by one.

**Markers:**
- `[REQUIRED]` — Must be present. Absence is a critical finding.
- `[RECOMMENDED]` — Should be present. Absence is a suggestion.
- `[CONDITIONAL]` — Only required if a condition is met (e.g., project has docs/).

**Sections are listed in recommended document order.** The audit walks through them top to bottom.

---

## Section 1: Opening Header

**Status:** [REQUIRED]
**Purpose:** Identifies the project and gives Claude Code immediate context about what it's working on.

**Quality Bar:**
- First line must be a level-1 heading: `# Project Name` or `# CLAUDE.md`
- Must include a one-sentence description of what the project does within the first 3 lines
- Should mention the project's role if it's part of a larger system (e.g., "Backend API for the Octos mental health platform")

**Checks:**
- [ ] Level-1 heading present on first line
- [ ] One-sentence project description within first 3 lines
- [ ] Description says what the project DOES, not what the file IS

**Anti-patterns:**
- Starting with "This file provides instructions for Claude Code" (meta-description instead of project description)
- No heading at all
- Multi-paragraph introduction before any useful content

---

## Section 2: Build, Test, and Lint Commands

**Status:** [REQUIRED]
**Purpose:** Claude Code needs to know how to build, test, lint, and run the project. This is the single most important section — without it, Claude cannot verify its own changes.

**Quality Bar:**
- Must include runnable commands in code blocks
- Must cover: install dependencies, run dev server, run full test suite, run single test, lint/format
- Must specify the package manager explicitly (npm, pnpm, uv, pip, poetry, cargo, etc.)
- If platform-specific gotchas exist (e.g., Windows paths), must note them
- Commands must be current and actually work

**Checks:**
- [ ] Dependency installation command present
- [ ] Dev server start command present
- [ ] Full test suite command present
- [ ] Single test by name command present
- [ ] Lint/format command present
- [ ] Package manager explicitly named
- [ ] Commands are in code blocks (not inline)

**Anti-patterns:**
- Missing test commands entirely
- Commands that reference deleted scripts or renamed tools
- "Run tests" without showing the actual command
- Not specifying whether it's npm vs pnpm vs yarn

---

## Section 3: Architecture Overview

**Status:** [REQUIRED]
**Purpose:** Claude Code needs the big picture to make decisions that fit the system. Without architecture context, it may create code that works in isolation but breaks the system design.

**Quality Bar:**
- Must describe the high-level architecture (services, layers, data flow)
- Should include an ASCII diagram, table, or structured description of components
- Must mention external dependencies (databases, caches, message queues, third-party APIs)
- Should describe the primary request/data flow through the system
- Must mention ports if the project runs a server

**Checks:**
- [ ] Architecture described (not just a file tree — that's Project Structure)
- [ ] Components and their relationships shown
- [ ] External dependencies mentioned (databases, APIs, caches)
- [ ] Primary data/request flow described
- [ ] Ports/URLs documented (if applicable)

**Anti-patterns:**
- Confusing project structure (file tree) with architecture
- Only listing technologies without explaining how they interact
- Missing database/cache/queue information
- No mention of how services communicate

---

## Section 4: Project Structure

**Status:** [REQUIRED]
**Purpose:** Claude Code needs to know where things live to navigate the codebase efficiently.

**Quality Bar:**
- Must include a file/directory tree showing the source directory organization
- Each directory must have a brief annotation of its purpose
- Should stop at 2-3 levels deep (not every file)
- Must be accurate to the current state of the project
- For large projects, focus on the `src/` or `apps/` directory

**Checks:**
- [ ] File tree present using code block
- [ ] Directories annotated with purpose
- [ ] Depth is 2-3 levels (not exhaustive)
- [ ] Key entry point files called out

**Anti-patterns:**
- File tree with no annotations
- Tree that goes 5+ levels deep
- Outdated tree that doesn't match the actual project
- Listing every single file instead of summarizing directories

---

## Section 5: Key Patterns

**Status:** [REQUIRED]
**Purpose:** Claude Code must follow existing conventions, not invent new ones. This section prevents Claude from writing code that works but doesn't match the project's style.

**Quality Bar:**
- Must document the project's conventions for: models/types, services/business logic, API layer
- Must include naming conventions (files, classes, functions, variables)
- Should include brief code examples of the preferred pattern
- Must cover how errors are handled
- Should explain the project's approach to state management (if frontend) or data access (if backend)

**Checks:**
- [ ] Model/type patterns documented
- [ ] Service/business logic patterns documented
- [ ] API/endpoint patterns documented
- [ ] Naming conventions specified
- [ ] At least one code example shown

**Anti-patterns:**
- Only listing framework features without showing project-specific conventions
- No code examples (forces Claude to guess conventions)
- Describing patterns that aren't actually followed in the codebase

---

## Section 6: Code Style and Documentation

**Status:** [REQUIRED]
**Purpose:** Without explicit style guidance, Claude Code tends toward verbose documentation and inconsistent formatting. This section calibrates Claude's output.

**Quality Bar:**
- Must specify docstring/comment conventions (brief one-liners vs detailed, when to comment)
- Must mention linter/formatter if configured (black, prettier, eslint, ruff, etc.)
- Should specify import ordering conventions if enforced
- Should mention any CI/CD style checks that code must pass

**Checks:**
- [ ] Docstring/comment style specified
- [ ] Linter/formatter mentioned (if configured)
- [ ] Comment philosophy stated (e.g., "comments only for non-obvious business logic")

**Anti-patterns:**
- No mention of documentation style at all (Claude defaults to verbose)
- Contradicting the project's actual linter config
- Saying "follow PEP 8" without project-specific additions

---

## Section 7: Key Entry Points

**Status:** [RECOMMENDED]
**Purpose:** A lookup table of important files accelerates Claude Code's navigation and reduces unnecessary file exploration.

**Quality Bar:**
- Should be a table mapping purpose to file path
- Should cover: main app entry, routing/URLs, API client, authentication, configuration
- File paths must be current and valid

**Checks:**
- [ ] Entry points listed with file paths
- [ ] Covers main entry, routing, and config at minimum
- [ ] Table or structured list format used

**Anti-patterns:**
- Paths that don't exist
- Listing every file (defeats the purpose — focus on the 5-15 most important)

---

## Section 8: Environment Variables

**Status:** [REQUIRED]
**Purpose:** Claude Code needs to understand what environment configuration the project requires. Missing this causes broken local setup and accidental exposure of secrets.

**Quality Bar:**
- Must list key environment variables with descriptions
- Must distinguish required vs optional
- Must reference `.env.example` if it exists
- Must NOT include actual secret values
- Should group by category (database, API keys, feature flags, etc.)

**Checks:**
- [ ] Environment variables listed with descriptions
- [ ] Required vs optional distinguished
- [ ] `.env.example` referenced (if it exists)
- [ ] No actual secret values in the CLAUDE.md

**Anti-patterns:**
- Listing variable names without descriptions
- Including real API keys or database passwords
- Not mentioning `.env.example` when one exists

---

## Section 9: Domain Model / Key Concepts

**Status:** [RECOMMENDED]
**Purpose:** Prevents Claude Code from misunderstanding business domain terminology. Critical for projects with non-obvious distinctions (e.g., "Conversation vs Session" in a chat app).

**Quality Bar:**
- Should explain core domain concepts and their relationships
- Should clarify non-obvious distinctions between similar concepts
- Use diagrams, relationship notation, or examples when helpful
- Focus on concepts that affect code decisions

**Checks:**
- [ ] Core domain concepts explained (at least 2-3)
- [ ] Relationships between concepts shown
- [ ] Non-obvious distinctions clarified

**Anti-patterns:**
- Defining obvious terms (e.g., "User: a person who uses the app")
- Missing the concepts that actually cause confusion

---

## Section 10: Gotchas and Quirks

**Status:** [RECOMMENDED]
**Purpose:** Saves Claude Code from known pitfalls. Every project has non-obvious behaviors that waste time if not documented.

**Quality Bar:**
- Should list non-obvious behaviors, known bugs, or workarounds
- Should categorize by area (API, UI, data, deployment, etc.)
- Each gotcha should be specific and actionable
- Minimum 2-3 items (every project has gotchas)

**Checks:**
- [ ] At least 2-3 gotchas documented
- [ ] Each gotcha is specific (not generic advice)
- [ ] Categorized by area

**Anti-patterns:**
- Generic advice ("be careful with async code")
- Empty section with a "TODO" placeholder
- Gotchas that have been fixed but not removed

---

## Section 11: Deep Dive Documentation Links

**Status:** [CONDITIONAL] — Required if the project has a `docs/` folder or extensive documentation
**Purpose:** Directs Claude Code to read focused documentation before working in specific areas, preventing it from working with incomplete context.

**Quality Bar:**
- Must link to supplementary docs with "read when..." guidance
- Table format preferred: Topic | Doc path | When to read
- All linked files must exist

**Checks:**
- [ ] Links to detailed docs present
- [ ] "Read when..." context provided for each link
- [ ] All linked files actually exist

**Anti-patterns:**
- Links to files that don't exist
- No guidance on when to read each doc
- Duplicating doc content instead of linking

---

## Section 12: Common Tasks / Recipes

**Status:** [RECOMMENDED]
**Purpose:** Step-by-step guides for frequent development patterns. Prevents Claude from reinventing existing workflows.

**Quality Bar:**
- Should describe 3-5 common developer tasks with step-by-step instructions
- Each task should reference specific files to modify
- Should cover the tasks developers do most often
- Steps should be concrete, not abstract

**Checks:**
- [ ] At least 2 common tasks documented
- [ ] Specific file paths referenced in each task
- [ ] Steps are actionable (not "update the relevant files")

**Anti-patterns:**
- Tasks so generic they could apply to any project
- Missing file path references
- Steps that skip the hard parts

---

## Meta-Quality Checks

These apply to the entire CLAUDE.md file after all sections are reviewed.

### Brevity
- [ ] Total file length under 500 lines
- [ ] No redundant explanations across sections
- [ ] If over 500 lines, suggest moving stack-specific patterns to `.claude/rules/` and detailed docs to `docs/`

### Accuracy
- [ ] All file paths referenced in the document actually exist in the project
- [ ] All commands referenced are plausible (tools/scripts exist)
- [ ] Architecture description matches current codebase structure

### Completeness
- [ ] All [REQUIRED] sections present
- [ ] Stack-specific requirements met (check applicable stack reference)
- [ ] No critical sections with only placeholder content ("TODO", "TBD")

### Organization
- [ ] Sections follow the recommended order (commands near top, gotchas near bottom)
- [ ] Consistent heading levels throughout
- [ ] Consistent formatting (tables, code blocks, lists used appropriately)
- [ ] No content that would be better as a `.claude/rules/` file (e.g., pattern-specific rules with narrow applicability)
