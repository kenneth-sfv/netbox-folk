# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is NetBox

NetBox is an open-source **network infrastructure source of truth** built on Django. It models physical and virtual network infrastructure (devices, racks, cables, IP addresses, VLANs, circuits, etc.) and exposes this data through REST and GraphQL APIs. It does not interact with network nodes directly — it defines intended state for consumption by automation tooling.

Current version: **4.2.3** (Community Edition). Requires Python 3.10+, PostgreSQL, and Redis.

## Commands

All management commands are run from the `netbox/` subdirectory (not the repo root), using `./manage.py` or `python manage.py`.

### Development Server

```bash
cd netbox/
python manage.py runserver
```

Before first run, copy `netbox/netbox/configuration_example.py` to `netbox/netbox/configuration.py` and set `ALLOWED_HOSTS`, `DATABASES`, `REDIS`, `SECRET_KEY`, `DEBUG = True`, and `DEVELOPER = True`.

### Running Tests

```bash
export NETBOX_CONFIGURATION=netbox.configuration_testing
cd netbox/
python manage.py test                         # full suite
python manage.py test --keepdb                # skip DB rebuild (when schema is unchanged)
python manage.py test --parallel <n>          # parallel execution
python manage.py test dcim.tests.test_views  # single test module
```

### Database Migrations

```bash
# Requires DEVELOPER = True in configuration.py
python netbox/manage.py makemigrations <app> -n <name> --no-header
python netbox/manage.py migrate
python netbox/manage.py makemigrations --check  # verify no missing migrations
```

### Python Linting

```bash
ruff check netbox/
```

Line length limit is 120 characters. Rules F403 and F405 (wildcard imports) are ignored — they are permitted for `constants.py` files and modules that define `__all__`.

### Frontend (TypeScript & Sass)

All frontend work is in `netbox/project-static/`. Requires Node.js LTS and Yarn v1.

```bash
cd netbox/project-static
yarn                          # install dependencies
yarn bundle                   # compile TypeScript → JS and Sass → CSS
yarn bundle:scripts           # TypeScript only
yarn bundle:styles            # Sass only
yarn validate                 # run ESLint + TypeScript type check
yarn format                   # auto-format TypeScript and Sass
```

After bundling, run `python netbox/manage.py collectstatic` for changes to appear in the dev server.

### Pre-commit Hooks

```bash
pip install ruff pre-commit
pre-commit install
```

Hooks run: ruff linter, Django system check, missing-migrations check, mkdocs build, yarn validate, static asset bundle verification.

### Documentation

```bash
mkdocs build   # build docs site
```

## Architecture

### Django App Layout

Each domain is a standalone Django app under `netbox/`:

| App | Domain |
|-----|--------|
| `dcim` | Physical infrastructure: sites, racks, devices, cables, interfaces |
| `ipam` | IP address management: prefixes, VRFs, VLANs, ASNs |
| `circuits` | Service provider circuits |
| `virtualization` | VMs, clusters, VM interfaces |
| `vpn` | VPN tunnels, IKE/IPSec policies, L2VPN |
| `wireless` | Wireless LANs and links |
| `tenancy` | Tenants, contacts |
| `extras` | Custom fields, scripts, reports, tags, webhooks, event rules, dashboards |
| `core` | Data sources, background jobs |
| `users` | User accounts, tokens, permissions |
| `account` | User preferences and notifications |
| `utilities` | Shared library code (not a Django app with models) |
| `netbox/netbox/` | Django settings, URL routing, registry, plugins framework, base model classes |

### Standard App Structure

Each app follows this layout:

```
<app>/
  models/          # or models.py — domain model definitions
  views.py         # Django views (list, detail, edit, delete, bulk ops)
  urls.py          # URL patterns
  forms/           # Model form, bulk edit, CSV import, filter forms
  tables/          # django-tables2 table classes
  filtersets.py    # django-filter FilterSet classes
  search.py        # SearchIndex subclasses for global search
  choices.py       # ChoiceSet constants
  constants.py     # Other constants (wildcard-imported in app code)
  api/
    serializers.py # DRF serializers (full + nested)
    views.py       # DRF ViewSets
    urls.py        # API router registration
  graphql/
    types.py       # Strawberry type definitions
    filters.py     # GraphQL filter types
    schema.py      # Query class extensions
  tests/
    test_api.py
    test_filtersets.py
    test_views.py
    test_models.py
```

### Model Hierarchy

All NetBox models inherit from one of these base classes in `netbox.models`:

- **`NetBoxModel`** — Full feature set. Use for most new models (supports custom fields, tags, journaling, change logging, event rules, etc.).
- **`PrimaryModel`** — Extends `NetBoxModel` with `description` and `comments` fields. Use for core infrastructure objects.
- **`OrganizationalModel`** — For classification/grouping objects (e.g., DeviceRole). Has `name`, `slug`, `description`.
- **`NestedGroupModel`** — For recursive hierarchies (e.g., Region). Uses MPTT via `django-mptt`.
- **`ChangeLoggedModel`** — Minimal base for ancillary objects that don't need the full feature set.

Model features (custom fields, tags, journaling, event rules, etc.) are implemented as mixin classes in `netbox.models.features`. Features are registered in the application `registry` (imported from `netbox.registry`), which is a global in-memory dict that is write-once at startup and maps feature names to lists of supporting models.

### Application Registry

`registry` (from `netbox.registry`) is the central in-memory store for:
- `model_features` — which models support which features
- `search` — model → SearchIndex mapping
- `plugins` — registered plugin components
- `views` — registered model views (used by `get_model_urls()`)
- `data_backends`, `tables`, `widgets`, `counter_fields`, and others

Models register themselves via `register_models()` called in each app's `AppConfig.ready()`.

### REST API

Built on **Django REST Framework** + **drf-spectacular** (OpenAPI 3 schema generation). Each app's `api/serializers.py` contains both full serializers and nested serializers. Nested serializers (used for related-object representations) must always be imported directly from their source app — e.g., `from ipam.api.nested_serializers import NestedIPAddressSerializer`.

### GraphQL API

Built with **Strawberry GraphQL** + **strawberry-graphql-django**. Each app contributes types, filters, and a schema fragment merged into the root schema.

### Frontend Stack

- **Bootstrap 5 + Tabler** for layout and UI components
- **TypeScript** compiled with a custom bundler script (`bundle.js`) in `netbox/project-static/`
- **Sass (SCSS)** for styles, compiled to CSS via the same bundler
- **HTMX** for dynamic partial-page updates without full JS frameworks
- **Tom Select** for enhanced select fields, **flatpickr** for date/time, **gridstack.js** for the dashboard

Compiled output goes to `netbox/project-static/dist/` and is collected by Django's `collectstatic`.

### Global Search

Models opt into global search by declaring a `SearchIndex` subclass in `search.py` decorated with `@register_search`. Fields are weighted by importance (100 = primary identifier, 5000 = comments field). Search data is cached in `extras.CachedValue`.

### Configuration

The active configuration module is determined by the `NETBOX_CONFIGURATION` environment variable (defaults to `netbox.configuration`). Tests use `netbox.configuration_testing`. The settings module in `netbox/netbox/settings.py` reads from this module at startup.

## Key Conventions

### Adding a New Model

Follow the 15-step process in `docs/development/adding-models.md`: define model → choices → migration → views → URLs → forms → FilterSet → table → SearchIndex → template → navigation → REST API → GraphQL → tests → docs.

### Extending an Existing Model

Follow `docs/development/extending-models.md`: add field → migrate → update `clean()` → update querysets → update serializer → update forms → update FilterSet → update table → update SearchIndex → update template → add/extend tests → update docs.

### Internationalization

All user-visible strings must use `gettext_lazy` (imported as `_`). This applies to model field `verbose_name`/`help_text`, form field `label`, table column `verbose_name`, form `fieldsets` headers, and all strings in templates (`{% trans %}` / `{% blocktrans %}`). Do **not** use f-strings for translatable text; use `.format()` instead.

### Navigation Menu

Add new model navigation items to `netbox/netbox/navigation/menu.py` using `get_model_item()`.

### New Dependencies

Avoid adding dependencies unless absolutely necessary. Any new Python dependency must be added to both `base_requirements.txt` (with a comment and repo URL) and `requirements.txt` (pinned to a specific version). Any new frontend dependency should be evaluated with Bundlephobia for bundle size impact.

### Branch Strategy

- `main` — current stable patch release development
- `feature` — upcoming minor/major release development

PRs must correspond to an accepted, assigned issue. Commit messages should be prefixed with `Fixes #NNNN:` or `Closes #NNNN:`.
