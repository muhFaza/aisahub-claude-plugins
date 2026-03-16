# Stack Reference: Monorepo

**Applies when:** Multiple CLAUDE.md files exist at different directory levels, or workspace configuration is detected in root `package.json` / `pyproject.toml`.

These checks apply to the **root CLAUDE.md** of a monorepo. Sub-project CLAUDE.md files are audited with their own stack-specific references.

---

## Root CLAUDE.md Requirements

### Architecture Diagram
- [ ] Visual or tabular overview of ALL services/packages in the monorepo
- [ ] Ports and stack for each service documented
- [ ] Communication patterns between services shown (REST, gRPC, shared DB, message queue)

### Services Table
- [ ] Table listing: Service name | Directory | Port | Stack | Purpose
- [ ] All active services included (no stale entries for removed services)

### Cross-Service Data Flow
- [ ] Primary message/data flow described (e.g., "Frontend → Backend → AI Service → Firebase ← Frontend")
- [ ] Streaming or async patterns documented if present
- [ ] Shared databases or caches identified

### Quick Start
- [ ] Commands to start ALL services documented
- [ ] Terminal-per-service approach shown (or docker-compose alternative)
- [ ] Dependency installation for all services

### Cross-Project Coordination
- [ ] Shared environment variables documented (used by multiple services)
- [ ] API contracts between services documented or linked
- [ ] Shared concepts/domain model documented (if concepts span services)

### Sub-Project References
- [ ] Each sub-project's CLAUDE.md referenced with a brief description of what it covers
- [ ] Table format preferred: Project | Key Topics

---

## Sub-Project CLAUDE.md Checks

When auditing a sub-project CLAUDE.md within a monorepo:

### Self-Containment
- [ ] Sub-project CLAUDE.md is usable independently (doesn't require reading root CLAUDE.md first)
- [ ] Build/test commands are complete for this service alone
- [ ] Architecture section describes this service's internal architecture (not the whole system)

### Cross-References
- [ ] References to other services use relative terms, not absolute assumptions
- [ ] API endpoints consumed from other services are documented
- [ ] Shared types or contracts are referenced

---

## Common Monorepo Anti-Patterns

- Root CLAUDE.md only describes one service (the "main" one) and ignores others
- Sub-project CLAUDE.md duplicates the root's architecture section verbatim
- Stale service references (services that have been removed or renamed)
- Missing quick start for new developers (no "how to run everything" guide)
- Shared environment variables undocumented (devs don't know which .env files to set up)
