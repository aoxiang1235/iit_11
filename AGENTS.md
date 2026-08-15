# AGENTS.md

## Cursor Cloud specific instructions

### Product
FastAPI backend (`IIT API`) for auth, merchants, and stores. No frontend in this repo.

### Runtime
- Use **Python 3.11** (system default 3.12 breaks older pydantic/fastapi combos; the venv should be created with `python3.11 -m venv .venv`).
- Activate: `source .venv/bin/activate`
- DB: code in `app/core/database.py` hardcodes **SQLite** (`sqlite:///./sql_app.db`, created in the process CWD). MySQL/`DATABASE_URL` in README/`core/config.py` are unused by the running engine.
- Start (from repo root): `uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload --reload-dir app`
  - Prefer `--reload-dir app` so changes under `.venv` do not crash the reloader.
- Docs: http://127.0.0.1:8000/docs

### Lint / test / build
- No dedicated lint config, test suite, or build step in this repo.
- Sanity check: `python -c "from app.main import app"` and hit `/`, `/api/register`, `/api/login`.

### Gotchas
- Pin **`bcrypt==4.0.1`** with `passlib`; bcrypt 5.x breaks password hashing.
- App code uses Pydantic v2 APIs (`model_dump`, `from_attributes`); keep `pydantic>=2`.
- `POST /merchants/apply` currently 500s: `MerchantService` passes schema fields (`status`, `phone`, …) that do not match `models/merchant.py`. Store + auth flows work.
- OAuth2 login form field is `username` but the value is the user **account** (see `/api/login`).
- `core/config.py` / `.env` are not required for the current SQLite path; JWT secret is hardcoded in `services/auth.py`.
