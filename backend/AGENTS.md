# backend/AGENTS.md: backend rules

These rules add to the root `AGENTS.md`. They do not replace it.

## Structure
- `app/api/` (routers and request/response wiring only) → `app/services/` (business rules: revisions, locks, de-duplication, validation, export) → `app/repositories/` (SQLAlchemy). **No business logic in routers. No SQL outside repositories.**
- `app/models/` holds the Pydantic v2 models. They are the **single source of truth** for the API and the annotation-document schema. After any change, run `make contracts` and commit the regenerated `schemas/` (INV-07).
- Configuration uses `pydantic-settings` with environment variables prefixed `AS_` (for example `AS_DATA_DIR`, `AS_DB_URL`). Defaults are safe for local development. No secrets in defaults.

## Database
- SQLAlchemy 2.x style. Write SQL that works on both SQLite and PostgreSQL. Anything specific to SQLite (such as `PRAGMA journal_mode=WAL` and `busy_timeout`) is allowed only in the connection setup.
- Every schema change is an Alembic migration, named `NNNN_<slug>.py`. Expand/contract only (INV-09). Each migration has an upgrade test that runs with data in the database.
- A save happens in one transaction: check the revision, validate, upsert the current row, insert the history row with `mutation_id`, and increase the revision by one (INV-10). A repeated `mutation_id` returns the original result.

## API behavior
- Every route is under `/api/v1`, apart from `/health/live` and `/health/ready`. Changes are additive only (INV-08).
- Errors use one JSON shape: `{"error": {"code": "...", "message": "...", "request_id": "..."}}`.
- Status codes:
  - `409` revision conflict (the body includes the server's revision);
  - `428` `If-Match` missing;
  - `413` file too large;
  - `415` unsupported image type;
  - `422` invalid document.
- Image bytes are served with a strong `ETag` and `Cache-Control: public, max-age=31536000, immutable`.

## Files
- Write only under `AS_DATA_DIR`. Images go to `images/<sha[0:2]>/<sha>.<ext>`, thumbnails to `thumbs/`. Write to a temporary file, then rename, so a file is never half written.
- Check uploads by content with Pillow, and enforce the limits from spec FR-IMG-04.

## Process
- Uvicorn's graceful shutdown must be kept working (finish in-flight requests on SIGTERM). Do not add background threads in the MVP. Lock leases expire lazily, computed at read time.
- Logs are structured JSON with a `request_id`, which is also returned in the `X-Request-ID` header.

## Tests
- pytest with a temporary `AS_DATA_DIR` and a temporary SQLite database for each test. `httpx` with an ASGI transport for API tests. `hypothesis` for document validation.
- Never touch real external networks. Never use a developer's real data directory.
