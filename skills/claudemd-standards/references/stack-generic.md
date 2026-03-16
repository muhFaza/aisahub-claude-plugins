# Stack Reference: Generic (All Projects)

**Applies to:** Every project, regardless of tech stack. These are baseline checks applied alongside any stack-specific reference.

---

## Additional Checks for Any Project

### CI/CD Awareness
If `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, or similar CI config exists:
- [ ] CI/CD pipeline mentioned in CLAUDE.md (at least which checks run)
- [ ] Any CI-specific environment requirements noted

### Docker Awareness
If `Dockerfile` or `docker-compose.yml` exists:
- [ ] Docker commands documented (build, run, compose up)
- [ ] Docker vs local development preference stated
- [ ] Port mappings documented

### Git Workflow
- [ ] Branch naming convention mentioned (if enforced)
- [ ] Commit message convention mentioned (if enforced)
- [ ] PR process noted (if relevant to Claude Code workflow)

### API Documentation
If the project provides or consumes APIs:
- [ ] API base URL or endpoint prefix documented (e.g., `/api/v1/`)
- [ ] Authentication method documented (API keys, JWT, session, OAuth)
- [ ] Key API endpoints listed or linked to API docs

### Testing Strategy
- [ ] Test directory structure documented
- [ ] Test naming conventions documented
- [ ] Test categories explained (unit, integration, e2e) if multiple exist
- [ ] Coverage expectations mentioned (if any)

### Deployment
If deployment information is relevant:
- [ ] Deployment target mentioned (Vercel, AWS, GCP, Railway, etc.)
- [ ] Environment-specific configuration noted (staging vs production)
- [ ] Any deployment gotchas documented
