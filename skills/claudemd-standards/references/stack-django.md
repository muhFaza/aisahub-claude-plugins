# Stack Reference: Django

**Applies when:** `manage.py` or `pyproject.toml` with `django` dependency is detected.

These checks are **in addition to** the golden reference. They add Django-specific requirements to existing sections.

---

## Section 2 Additions: Build, Test, and Lint Commands

**Additional required commands:**
- [ ] `migrate` command present (e.g., `uv run python manage.py migrate`)
- [ ] `makemigrations` command present
- [ ] `createsuperuser` command present or noted
- [ ] Test runner specified (pytest-django preferred, or `manage.py test`)
- [ ] Single test execution syntax shown (e.g., `uv run pytest apps/users/tests/test_models.py::TestUser -v`)
- [ ] If pre-commit hooks configured, command to run them shown

**If Celery detected** (celery in dependencies):
- [ ] Celery worker start command present
- [ ] Celery beat command present (if periodic tasks exist)

**If using uv:**
- [ ] All commands prefixed with `uv run` or wrapped in `uv sync` first

---

## Section 3 Additions: Architecture Overview

**Additional requirements:**
- [ ] Settings module structure documented (base, local, test, production)
- [ ] Database engine specified (PostgreSQL, SQLite, etc.)
- [ ] Cache backend mentioned (if configured)
- [ ] Async processing mentioned (Celery, Django Q, or none)
- [ ] Auth backend specified (session, JWT, OAuth, etc.)

---

## Section 4 Additions: Project Structure

**Additional requirements:**
- [ ] `apps/` directory shown with each app's purpose
- [ ] Core/shared apps distinguished from feature apps
- [ ] `config/` or project settings directory shown
- [ ] `manage.py` location noted (especially if non-standard)

---

## Section 5 Additions: Key Patterns

**Additional requirements:**
- [ ] Base model pattern documented (TimeStampedModel, UUID keys, soft delete)
- [ ] Service layer convention documented (static methods vs instance, location in `services/`)
- [ ] Serializer patterns documented (List vs Detail serializers, nested serializers)
- [ ] ViewSet/View patterns documented (ModelViewSet, APIView, custom actions)
- [ ] URL configuration pattern documented (app-level urls.py, API versioning)
- [ ] Permission pattern documented (IsAuthenticated, custom permissions)

**If Celery detected:**
- [ ] Task definition pattern documented (decorator usage, retry config)
- [ ] Task routing/queue configuration documented

**If signals used:**
- [ ] Signal patterns documented (where defined, how connected)

---

## Section 8 Additions: Environment Variables

**Additional requirements:**
- [ ] `DJANGO_SETTINGS_MODULE` documented
- [ ] `SECRET_KEY` mentioned (never the actual value)
- [ ] `DATABASE_URL` or database connection vars documented
- [ ] `ALLOWED_HOSTS` documented
- [ ] `DEBUG` flag documented with production guidance

---

## Section 12 Additions: Common Tasks

**Suggested Django-specific tasks:**
- Adding a new Django app
- Creating and running migrations
- Adding a new API endpoint (model → serializer → view → URL)
- Adding a Celery task (if applicable)
- Running specific test categories (unit, integration, API)
