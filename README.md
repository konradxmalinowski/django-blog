# DevLog

Developer blog in Django. Its posts describe how the blog itself was built, from the first models to two-factor login and the REST API.

## What it does

- Posts in Markdown with a live preview and tags, plus an RSS feed
- Threaded comments that wait for approval by the author
- Two-factor login with an authenticator app
- Newsletter with subscription management
- REST API with token authorization
- Author panel with an audit log

Login attempts are limited, HTML from users is cleaned with `bleach`, and pages send a Content Security Policy. The details are in [docs/03-security.md](docs/03-security.md).

## Built with

Python 3.14, Django 5.2, Django REST Framework, pyotp, django-axes, pytest. SQLite in development, ready for PostgreSQL. The interface is plain CSS and JavaScript.

## Run it locally

You need Python 3.14. The newsletter and backup codes also need an SMTP account.

```bash
git clone https://github.com/konradxmalinowski/django-blog.git
cd django-blog

python3.14 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements/local.txt

cp .env.example .env
# Fill in SECRET_KEY, SUPERUSER_*, and EMAIL_* in .env
```

Then:

```bash
DJANGO_SETTINGS_MODULE=devlog.settings.local python manage.py migrate
# Superuser and sample posts are created automatically by a data migration

DJANGO_SETTINGS_MODULE=devlog.settings.local python manage.py runserver
```

| URL | Description |
|---|---|
| `http://127.0.0.1:8000` | Application |
| `http://127.0.0.1:8000/admin` | Django admin |
| `http://127.0.0.1:8000/api/` | REST API root |

Tests:

```bash
DJANGO_SETTINGS_MODULE=devlog.settings.local venv/bin/pytest
```

## Documentation

| File | Contents |
|---|---|
| [`docs/01-setup.md`](docs/01-setup.md) | Installation, environment variables, tests, backup, logging |
| [`docs/02-architecture.md`](docs/02-architecture.md) | Stack, data models, URL namespaces, middleware |
| [`docs/03-security.md`](docs/03-security.md) | Brute-force protection, rate limiting, 2FA, XSS, CSRF, audit log |
| [`docs/04-api.md`](docs/04-api.md) | REST API - endpoints, authorization, curl examples |
| [`docs/05-frontend.md`](docs/05-frontend.md) | CSS design system, JS, dark/light mode, components |
| [`docs/06-features.md`](docs/06-features.md) | Comments, 2FA, newsletter, author panel, moderation |

## License

[MIT](LICENSE)
