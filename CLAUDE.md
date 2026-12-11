# Propvista

Django 5.0 + DRF real-estate platform with a JWT API and a lightweight npm
frontend asset pipeline.

## Layout

- `propvista/` — project settings (`DJANGO_SETTINGS_MODULE=propvista.settings`)
- Apps: `accounts`, `properties`, `favorites`, `inquiries`, `leads`,
  `notifications`, `analytics`, `search`, `reports`
- `templates/`, `static/` — server-rendered UI
- `_sources/`, `project_archive/` — reference material, not application code.
  Do not edit these as part of a feature.

## Commands

```bash
python manage.py migrate
python manage.py runserver
python manage.py makemigrations
```

Tests use pytest-django (`pytest.ini` sets `DJANGO_SETTINGS_MODULE=propvista.settings`):

```bash
pytest                       # whole suite
pytest accounts/             # one app
pytest -k "some test name"   # one test
```

Format and lint: `ruff format .` and `ruff check .` (line length 88).

## Stack notes

- DRF + `djangorestframework-simplejwt` for the API — auth is JWT, not sessions.
  Don't switch an endpoint to session auth to "fix" a 401.
- `django-filter` is used for queryset filtering.
- `django-environ` reads `.env`. Never read or print `.env` contents; use
  `.env.example` to see which keys exist.
- PostgreSQL via `psycopg` 3. Some workflows may still fall back to SQLite — check
  `DATABASES` in `propvista/settings.py` before assuming which DB you're on.

## Conventions

- Migrations: always `makemigrations`, never hand-edit a committed migration.
- Run `python manage.py check` after touching settings or app config.
- Keep API changes backwards compatible unless asked otherwise.
