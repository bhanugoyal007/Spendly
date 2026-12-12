# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pip install -r requirements     # the file is "requirements", with no .txt extension
python app.py                   # dev server with reload, http://127.0.0.1:5001
python -m pytest                # all tests
python -m pytest tests/test_auth.py::test_name   # a single test
```

There is no build step or linter. There are no tests yet: `pytest` and `pytest-flask` are installed from `requirements`, and `pytest-flask` expects an `app` fixture (for example in `tests/conftest.py`). Use `python -m pytest` so that `from app import app` resolves from the repo root.

## Architecture

Spendly is a server-rendered Flask expense tracker (Jinja templates, SQLite, amounts in ₹). It is a teaching scaffold that is built up in numbered steps, so much of it is intentionally unimplemented. Do not fill in a later step unless asked.

- `app.py` holds every route. The ones under the "Placeholder routes" banner return a "coming in Step N" string (logout, profile, add/edit/delete expense).
- `database/db.py` is only a comment describing the Step 1 contract: `get_db()` (SQLite connection with `row_factory` and foreign keys on), `init_db()` (`CREATE TABLE IF NOT EXISTS`) and `seed_db()` (sample data). Nothing imports it yet. The database file `expense_tracker.db` is gitignored.
- The register and login templates are ahead of the backend: their forms POST to `/register` and `/login` and they display an `error` variable, but both routes accept only GET, so submitting returns 405.
- There is no session or authentication, so the navbar in `base.html` always shows the signed-out links.

## Frontend conventions

- Every page extends `templates/base.html`, which owns the navbar and footer. A change to either applies site-wide and belongs there, not in a page template.
- All styling is in `static/css/style.css`, grouped under banner comments by page or component. Reuse the `:root` variables for colours, fonts and radii.
- The legal pages (terms, privacy) share the `.legal-*` classes and reuse the landing page's `.hero-badge`, `.hero-title` and `.hero-subtitle`.
- Vanilla JS only, with no JS libraries or frameworks. Page-specific scripts go in `{% block scripts %}` (see the video modal in `landing.html`); `static/js/main.js` is loaded on every page.
