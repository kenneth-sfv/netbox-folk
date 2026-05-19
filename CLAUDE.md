# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

NetBox is a Django-based network infrastructure source-of-truth application. It provides IPAM (IP Address Management) and DCIM (Data Center Infrastructure Management) capabilities along with REST and GraphQL APIs, custom fields, event rules, and a plugin framework.

## Development Environment Setup

Dependencies: Python 3.10+, PostgreSQL, Redis.

```bash
# Install Python dependencies
python -m pip install -r requirements.txt

# Install linting and pre-commit hooks
python -m pip install ruff pre-commit
pre-commit install

# Configure NetBox: copy and edit configuration
cp netbox/netbox/configuration_example.py netbox/netbox/configuration.py
# Set ALLOWED_HOSTS, DATABASES, REDIS, SECRET_KEY, DEBUG=True, DEVELOPER=True

# Apply migrations and start dev server (from netbox/ directory)
cd netbox/
python manage.py migrate
python manage.py runserver
```

For UI development (TypeScript/Sass sources in `netbox/project-static/`):
```bash
cd netbox/project-static
yarn           # install dependencies
yarn bundle    # compile TypeScript + Sass → dist/
# After bundling: python manage.py collectstatic
```

## Commands

All management commands run from `netbox/` (not repo root). Tests require `NETBOX_CONFIGURATION` to point to the test config:

```bash
# Run all tests
export NETBOX_CONFIGURATION=netbox.configuration_testing
cd netbox/
python manage.py test

# Run tests with reused DB (faster, only when no schema changes)
python manage.py test --keepdb

# Run tests in parallel
python manage.py test --parallel 4

# Run specific tests
python manage.py test dcim.tests.test_views ipam.tests.test_api

# Python linting
ruff check netbox/

# Generate migrations (requires DEVELOPER=True in config)
python manage.py makemigrations <app> -n <short_name> --no-header

# UI validation (from netbox/project-static/)
yarn validate
yarn format
```

## Architecture Overview

### Django Apps

Each domain is a self-contained Django app under `netbox/`:

| App | Domain |
|-----|--------|
| `dcim` | Physical infrastructure: sites, racks, devices, cables, interfaces |
| `ipam` | IP address management: prefixes, addresses, VLANs, VRFs |
| `circuits` | Service provider circuits |
| `virtualization` | VMs, clusters, virtual interfaces |
| `vpn` | VPNs, tunnels, IKE/IPSec policies |
| `wireless` | Wireless LANs and links |
| `tenancy` | Tenants, contacts |
| `extras` | Custom fields, tags, scripts, event rules, config contexts, export templates |
| `core` | Data sources, background jobs, object types |
| `users` | Users, tokens, permissions, preferences |
| `account` | User-facing account management |
| `netbox` | Core framework: settings, base models, views, API, navigation, plugins |
| `utilities` | Shared helpers: forms, tables, testing base classes, template tags |

### Model Hierarchy

Models inherit from base classes in `netbox/models/`:

- **`NetBoxModel`** — Full-featured model supporting change logging, custom fields, tags, custom links, export templates, journaling, event rules, bookmarks, notifications
- **`OrganizationalModel`** — Simpler model for lookup/classification types (no tagging or journaling)
- **`NestedGroupModel`** — Organizational model with MPTT self-nesting (e.g. Region, Location)
- **`ComponentModel`** / **`DeviceComponent`** — For device and VM sub-components

Features are mixed in via `netbox/models/features.py`: `ChangeLoggingMixin`, `CustomFieldsMixin`, `TagsMixin`, `JournalingMixin`, `EventRulesMixin`, etc.

The **application registry** (`netbox/registry.py`) is an in-memory store tracking which models support which features, all registered plugins, search indexes, and view mappings. Import with `from netbox.registry import registry`.

### Standard App Structure

Each app follows this pattern:

```
<app>/
  models/          # or models.py — subclass NetBoxModel or OrganizationalModel
  views.py         # ObjectView, ObjectEditView, ObjectDeleteView, etc.
  urls.py          # URL routing
  forms/           # model form, bulk edit form, CSV import form, filter form
  filtersets.py    # FilterSet subclass (for API and UI filtering)
  tables.py        # django-tables2 table class
  search.py        # SearchIndex subclass for global search
  choices.py       # ChoiceSet subclasses for field choices
  constants.py     # App-level constants (wildcard import OK)
  api/
    serializers.py / serializers_/  # NetBoxModelSerializer subclasses
    views.py        # DRF viewsets
    urls.py         # API router
  graphql/
    types.py        # Strawberry-Django types
    filters.py      # GraphQL filters
    schema.py       # Query class extensions
  tests/
    test_api.py     # APIViewTestCases
    test_filtersets.py
    test_views.py
    test_models.py
```

### Views

Generic views live in `netbox/views/generic/`: `ObjectView`, `ObjectEditView`, `ObjectDeleteView`, `ObjectChildrenView`, `ComponentCreateView`, plus bulk views. App views subclass these. The `@register_model_view(Model, 'name')` decorator in `utilities/views.py` attaches additional tab views to a model's detail page and auto-generates URL patterns.

### REST API

API serializers extend `NetBoxModelSerializer` (which composes `TaggableModelSerializer`, `CustomFieldModelSerializer`, and `ValidatedModelSerializer`). Related objects use `nested=True` on the serializer, and nested serializers for cross-app references must be imported directly (e.g. `from ipam.api.nested_serializers import NestedIPAddressSerializer`).

### Search

Global search uses `CachedValue` (in `extras`). To register a model, create a `SearchIndex` subclass in `search.py` with `@register_search` decorator. Field weight conventions: 100 = primary identifier (name), 500 = description, 5000 = comments.

### Navigation

The navigation menu is defined in `netbox/netbox/navigation/menu.py` using `Menu`, `MenuGroup`, and `MenuItem` / `get_model_item()` helpers.

## Key Conventions

### Code Style

- Linter: `ruff` with 120-character line length. Wildcard imports are allowed from `constants.py` and files defining `__all__`.
- Quote style: single quotes (enforced by ruff formatter).
- Every model must have a docstring. Every custom method should explain its purpose.
- Constants go in `constants.py` within each app.
- Field choices are `ChoiceSet` subclasses in `choices.py`.
- Do not use f-strings for translatable strings — use `"...".format(...)` instead.

### Internationalization

All human-readable strings must be wrapped with `gettext_lazy as _`:
- Model `verbose_name`, `verbose_name_plural`, field `verbose_name`, and `help_text`
- Form field `label` and `FieldSet` names
- Table column `verbose_name`
- Template strings via `{% trans %}` / `{% blocktrans trimmed %}`

### Adding a New Model — Checklist

1. Define model class subclassing appropriate base; add to `__all__`
2. Add field choices to `choices.py` using `ChoiceSet`
3. Generate migration: `manage.py makemigrations <app> -n <name> --no-header`
4. Create views (list, detail, edit, delete, bulk import, bulk edit, bulk delete)
5. Add URL patterns to `urls.py`
6. Create forms: model form, bulk edit form, CSV import form, filter form
7. Create `FilterSet` subclass in `filtersets.py`
8. Create table class in `tables.py` (specify `fields` and `default_columns`)
9. Create `SearchIndex` subclass in `search.py`
10. Create HTML object template extending `generic/object.html`
11. Add navigation menu entries in `netbox/netbox/navigation/menu.py`
12. Create API serializer (extending `NetBoxModelSerializer`), viewset, and URL route
13. Create GraphQL type, filter, and schema extension
14. Add tests: views, API, filtersets
15. Create documentation at `docs/models/<app>/<model>.md`

### Extending an Existing Model — Checklist

When adding a field: update model → generate + run migration → add validation in `clean()` → update queryset prefetches → update API serializer → update forms → update FilterSet → update table → update SearchIndex → update template → update tests → update docs.

### Dependencies

New Python dependencies must be: open source, actively maintained, available on PyPI. Add description + repo URL to `base_requirements.txt`; add pinned version to `requirements.txt`. Avoid new frontend dependencies — every addition increases client bundle size.

### Migrations

- Always use `--no-header` flag when generating migrations.
- Related changes within a single release can be combined into one migration by merging `operations` lists.
- Never alter migrations from a published release (only bug-fix corrections allowed).

### Pre-commit Hooks

Commits automatically run: ruff linter, Django system check, missing migration check, mkdocs build (if docs changed), yarn validate (if frontend changed), static asset bundle verification. Fix all failures before committing.
