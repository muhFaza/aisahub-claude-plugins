---
name: CLAUDE.md Standards
description: Aisahub company standards for CLAUDE.md files. Use when the user mentions "CLAUDE.md", "check claudemd", "audit documentation", "project documentation standards", "review my CLAUDE.md", or "create CLAUDE.md". Provides the golden reference checklist and stack-specific requirements that agents use for auditing and scaffolding.
version: 0.1.0
---

# CLAUDE.md Standards

## Overview

This skill contains Aisahub's company-wide standards for CLAUDE.md files. It defines what sections a good CLAUDE.md must have, what quality looks like for each section, and stack-specific requirements for Django, React, and monorepo projects.

## When This Skill Is Used

The `/check-claudemd` and `/create-claudemd` commands load this skill's reference files to:
1. Know what sections to check for (golden reference)
2. Apply stack-specific requirements (stack references)
3. Generate content that matches company conventions

## Reference Files

- **`references/golden-reference.md`** — The core standard. Defines 12 sections with status (REQUIRED/RECOMMENDED/CONDITIONAL), quality bars, checklists, and anti-patterns.
- **`references/stack-django.md`** — Additional requirements for Django projects (models, services, Celery, migrations).
- **`references/stack-react.md`** — Additional requirements for React/frontend projects (state management, routing, streaming).
- **`references/stack-generic.md`** — Baseline requirements for any project (CI/CD, Docker, deployment).
- **`references/stack-monorepo.md`** — Requirements for monorepo root CLAUDE.md files (cross-service coordination).

## Key Principles

1. **CLAUDE.md exists for Claude Code, not for humans** — Every section should help Claude Code make better decisions
2. **Brevity over completeness** — Under 500 lines. Move details to `docs/` or `.claude/rules/`
3. **Accuracy is non-negotiable** — Every file path and command must be current
4. **Stack-specific sections matter** — A Django project without migration commands is missing critical context
