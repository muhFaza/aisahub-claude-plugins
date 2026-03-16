---
description: Scaffold a new CLAUDE.md file for a project following Aisahub company standards
argument-hint: [path] (optional, defaults to project root)
allowed-tools: ["Read", "Glob", "Grep", "Bash", "Write", "AskUserQuestion"]
---

# CLAUDE.md Creator

Scaffold a new CLAUDE.md file by exploring the project's codebase and generating content section by section, with developer approval at each step.

## Input

Target directory: $ARGUMENTS (if empty, use current project root)

## Workflow

### Phase 0: Pre-Check

1. Check if a CLAUDE.md already exists at the target path.
   - If it exists and has content (>10 lines): "A CLAUDE.md already exists at [path] with [N] lines. Would you like to audit it instead? Run `/check-claudemd`."
   - If it exists but is a stub (<10 lines): "Found a stub CLAUDE.md. I'll build it out section by section."
   - If it doesn't exist: Proceed with creation.

### Phase 1: Stack Detection

1. Use the **stack-detector** agent to scan the project and identify the tech stack.
2. Present findings and ask for confirmation (same as /check-claudemd Phase 1).

### Phase 2: Plan the Outline

Based on the detected stack and golden reference, present the proposed outline:

```
I'll create a CLAUDE.md with these sections:

**Required:**
1. Opening Header
2. Build, Test, and Lint Commands
3. Architecture Overview
4. Project Structure
5. Key Patterns
6. Code Style and Documentation
7. Environment Variables

**Recommended:**
8. Key Entry Points
9. Domain Model / Key Concepts
10. Gotchas and Quirks
11. Common Tasks / Recipes

**Conditional:**
12. Deep Dive Documentation Links (docs/ directory detected)

Want to add or remove any sections?
```

Use AskUserQuestion to let the developer customize the section list.

### Phase 3: Section-by-Section Generation

For each approved section:

1. Use the **claudemd-writer** agent to:
   - Explore the codebase for relevant information
   - Generate the section content based on actual project data
   - Follow the style guidelines from the golden reference

2. Present the generated content:
   "Here is the proposed **[Section Name]** section:"
   [Show the content]

3. Use AskUserQuestion: "Accept this section? / Skip / Let me adjust it"

4. Handle response:
   - **Accept**: Buffer the content. Move to next section.
   - **Skip**: Omit the section. Move to next section.
   - **Adjust**: Developer provides feedback. Regenerate once with adjustments. Present again. If still not right, accept the developer's version or skip.

### Phase 4: Assembly and Write

1. Assemble all accepted sections into a single CLAUDE.md document.
2. Ensure consistent heading levels and formatting.
3. Show the full document one final time: "Here is the complete CLAUDE.md ([N] lines):"
4. Use AskUserQuestion: "Write this to [path]? / Let me review more / Abort"
5. If approved, use the **claudemd-writer** agent to Write the file.

### Phase 5: Follow-Up

1. If monorepo detected: "This appears to be a monorepo. Would you like me to also create CLAUDE.md files for sub-projects? Detected: [list]"

2. Suggest next steps: "Your CLAUDE.md is ready. You can:"
   - "Run `/check-claudemd` anytime to audit it against updated standards"
   - "Add `.claude/rules/` files for stack-specific patterns that are too detailed for CLAUDE.md"
   - "Create a `CLAUDE.local.md` for personal overrides (gitignored)"

## Important Rules

- **Never write placeholder content.** Every section must contain real project data.
- **Explore before generating.** Always use Glob, Read, and Grep to gather real information before writing any section.
- **Keep total length under 300 lines** for initial creation. It's easier to add than remove.
- **Show everything before writing.** The developer must see and approve the full document before it's written to disk.
- **Respect skips.** If the developer skips a RECOMMENDED section, don't bring it up again.
