---
description: Audit a CLAUDE.md file against Aisahub company standards with interactive section-by-section walkthrough
argument-hint: [path-to-claudemd] (optional, defaults to project root CLAUDE.md)
allowed-tools: ["Read", "Glob", "Grep", "Bash", "Edit", "Write", "AskUserQuestion"]
---

# CLAUDE.md Audit

Audit a CLAUDE.md file against Aisahub company standards. This is an interactive walkthrough — you review one section at a time, and the developer accepts, rejects, or discusses each finding.

## Input

Target: $ARGUMENTS (if empty, auto-detect CLAUDE.md in project root)

## Workflow

### Phase 0: Discovery

1. **Find CLAUDE.md files** in the project:
   - `Glob` for `**/CLAUDE.md` (all CLAUDE.md files)
   - `Glob` for `**/CLAUDE.local.md` (note but don't audit — these are personal)
   - `Glob` for `**/.claude/rules/*.md` (note for cross-reference checking)

2. **Select target**:
   - If `$ARGUMENTS` specifies a path, use that file
   - If only one CLAUDE.md found, use it
   - If multiple found (monorepo), use AskUserQuestion to ask which to audit first. Suggest starting with the root CLAUDE.md.
   - If NONE found, announce: "No CLAUDE.md found in this project. Would you like to create one? Run `/create-claudemd` or I can start now." If developer agrees, switch to creation mode.

3. **Acknowledge context files**:
   - If CLAUDE.local.md found: "Found CLAUDE.local.md — this is a personal override and won't be audited."
   - If .claude/rules/ found: "Found .claude/rules/ files — I'll check for content overlap during the audit."

4. Read the target CLAUDE.md file.

### Phase 1: Stack Detection

1. Use the **stack-detector** agent to scan the project and identify the tech stack.

2. Present findings to the developer using AskUserQuestion:
   "I detected: **[framework] with [key deps], using [package manager]**. Is this correct? Anything to add or correct?"

3. Developer confirms or corrects. This determines which stack reference files to load.

### Phase 2: Load Standards

1. Read `skills/claudemd-standards/references/golden-reference.md`
2. Read `skills/claudemd-standards/references/stack-generic.md` (always loaded)
3. Read applicable stack references based on detection:
   - Django detected → read `stack-django.md`
   - React/frontend detected → read `stack-react.md`
   - Monorepo detected → read `stack-monorepo.md`

### Phase 3: Section-by-Section Audit

**This is the core loop.** Go through each of the 12 sections defined in the golden reference, in order.

For each section:

1. **Invoke the section-auditor agent** with:
   - The section definition from the golden reference
   - The target CLAUDE.md content
   - Any applicable stack-specific additions
   - The project root path (so the auditor can explore the codebase)

2. **Present the verdict** to the developer:

   **If PASS:**
   Show briefly: "**[Section Name]** — PASS. [One-line summary of what looks good.]"
   Move to the next section immediately.

   **If MISSING (REQUIRED):**
   Show: "**[Section Name]** — MISSING (Required)"
   Explain why it matters (from the golden reference Purpose field).
   Show the proposed content that the section-auditor drafted.
   Use AskUserQuestion: "Accept this addition? / Reject / Let me modify it"

   **If MISSING (RECOMMENDED):**
   Same as above but frame as suggestion, not requirement.

   **If NEEDS_IMPROVEMENT:**
   Show: "**[Section Name]** — NEEDS IMPROVEMENT"
   List the specific failing checks and suggestions.
   Show the proposed changes.
   Use AskUserQuestion: "Accept these changes? / Reject / Let me modify them"

3. **Handle the developer's response:**

   **Accept:** Invoke the **claudemd-writer** agent to apply the edit immediately. Confirm: "Applied. Moving to next section."

   **Reject:** Offer 1-2 lighter alternatives.
   For example: "I understand. Would you prefer: (A) A minimal version with just [key item], or (B) Skip this section entirely?"
   - If developer accepts an alternative → apply it
   - If developer rejects again → "Noted, moving on." Move to the next section.
   - **Maximum 1 round of negotiation per finding.** Do not push further.

   **Discuss / Modify:** Engage in brief discussion (max 2 exchanges). Then re-present an adjusted suggestion. If still unresolved, move on.

4. **Move to the next section.**

### Phase 4: Meta-Quality Checks

After all 12 sections are reviewed:

1. **File length check**: Count total lines. If over 500, suggest: "This CLAUDE.md is [N] lines. Consider moving stack-specific patterns to `.claude/rules/` files and detailed docs to a `docs/` directory."

2. **File path verification**: Extract all file paths mentioned in the CLAUDE.md. Use `Glob` to verify each exists. Report any that don't: "Line [N] references `[path]` which does not exist."

3. **Rules overlap check**: If `.claude/rules/` files were found in Phase 0, read them and check if the CLAUDE.md duplicates their content. Suggest moving duplicated content to rules if found.

4. **Command plausibility**: Check if referenced tools exist (e.g., if CLAUDE.md says `uv run pytest` but `pyproject.toml` doesn't exist).

### Phase 5: Summary Report

Present the final summary:

```markdown
## Audit Complete

| Metric | Count |
|--------|-------|
| Sections reviewed | [N] |
| Passed | [N] |
| Findings applied | [N] |
| Findings skipped (developer choice) | [N] |
| Remaining gaps | [N] |

### Applied Changes
- [Section]: [Brief description of what was added/changed]

### Skipped by Developer
- [Section]: [Reason if provided]

### File Path Issues
- Line [N]: `[path]` not found

### Recommendations
- [Any meta-quality suggestions]
```

## Important Rules

- **One section at a time.** Never dump all findings at once. The interactive walkthrough IS the product.
- **Respect rejections gracefully.** One round of alternatives, then move on. Never guilt-trip or re-raise.
- **Show before applying.** Always preview proposed content before editing the file.
- **Be specific.** "Add a test command" is useless. "Add `uv run pytest apps/users/ -v`" is useful.
- **Explore the codebase.** Proposed content must use real file paths, real commands, and real patterns from the project.
- **Keep the pace.** PASS sections should be acknowledged in one line. Don't belabor sections that are already good.
