## Repo Health Report
Date: 2026-12-07

## Summary
- Lint and tests both passed in CI (`make lint` exit 0, `make test` exit 0); no blocker from the automated quality gates.
- Core layering is largely intact: routes call services, repositories own SQLAlchemy queries, and services raise typed domain errors without FastAPI imports.
- No production secrets found in tracked source; `.env` is gitignored and matches placeholder local-dev values from `.env.example`.
- Highest-risk gaps are operational hardening (rate limiting, security headers, unused CORS settings) and a potential 500 from circle geo math at extreme latitudes.
- Test suite is broad (unit/integration/contract/e2e) but still thin on geo success contracts, nearby success, refresh/import failure paths, and full RBAC (intentionally deferred).

## Checks Run
- make lint (exit=0)
- make test (exit=0)

Static inspection only (no additional commands executed in this review):
- Architecture/layering scan of `app/api`, `app/services`, `app/repositories`
- Settings/env usage (`os.getenv` / `os.environ`)
- Secrets/credentials pattern scan across source, env examples, workflows
- Alembic revision chain and upgrade/downgrade review
- Test inventory vs AGENTS endpoint/contract expectations

## Findings (prioritized)

### P0 (must fix)
- None identified from static review + CI gates. No committed high-entropy secrets, no broken layering that routes→repositories skip services, and CI lint/tests are green.

### P1 (should fix)
- **Circle geo can divide by zero at polar latitudes.** `_apply_circle_filter` computes `cos(radians(center_lat))` with no guard; valid `center_lat=±90` can raise `ZeroDivisionError` → unhandled 500. (`app/repositories/housing_unit_repository.py`)
- **`CORS_ALLOWED_ORIGINS` is configured but unused.** Settings and `.env.example` expose CORS, but `app/main.py` never registers `CORSMiddleware`. Docs imply CORS restriction is a readiness item; current behavior is “no CORS middleware” rather than the documented allow-list.
- **Public API hardening gaps remain open.** No rate limiting/throttling, no security headers/CSP, and no write-path audit trail beyond generic request logs — called out in README/AGENTS as remaining work and still absent.
- **Business validation for `/refresh` lives in the route layer.** Missing `project_id`/`building_id` raises `HTTPException` in `housing_units.py` instead of a service-layer `ValidationError` from `app/core/errors.py` (that domain type is currently unused).
- **Contract coverage gaps for required geo behavior.** Geo negative paths are covered, but there are no contract tests asserting successful `geo_shape=rectangle` / `geo_shape=circle` list responses (schema + filter semantics). Nearby has failure contracts only (no success + `X-Geo-Approximation` header assertion).
- **Single shared write API key (no viewer/editor/admin RBAC).** Documented as intentional for challenge scope, but AGENTS still lists role boundaries as definition-of-done; any caller with `WRITE_API_KEY` can create, update, delete, and refresh.

### P2 (nice to have)
- **Service layer depends on SQLAlchemy `Session` types.** Services do not run queries (good), but importing/typing `Session` couples the service layer to the ORM; a session protocol / unit-of-work abstraction would better match “services never touch SQLAlchemy.”
- **ETL script bypasses the service layer.** `app/scripts/import_nyc_data.py` calls `housing_unit_repository` directly. Reasonable for bulk import, but it duplicates orchestration outside the normal route→service→repo path.
- **`tests/e2e/conftest.py` calls `os.getenv("E2E_BASE_URL")`.** Violates the “only `app/settings.py` reads env” rule; prefer a settings field or test-only settings helper.
- **Magic pagination / limit defaults** (`100`, `1000`, nearby `10`) live in route `Query(...)` / schema defaults rather than named constants in `app/core/constants.py`.
- **ILIKE filters embed raw user substrings** (`%{street_name}%`, construction_type). Parameterized (no SQL injection), but `%` / `_` wildcards are not escaped — callers can broaden matches unintentionally.
- **API key comparison is not constant-time** (`!=` in `require_write_auth`); low practical risk for local/dev keys, worth `hmac.compare_digest` for production.
- **Compose publishes Postgres `5432:5432`.** Fine for local review; tighten for shared/prod-like environments.
- **Alembic migrations are linear with correct downgrades**, but upgrades are not defensively idempotent (`IF NOT EXISTS`); safe under Alembic versioning, brittle if re-applied out of band. Unique constraint on nullable `(project_id, building_id)` allows multiple all-NULL pairs (Postgres semantics) — acceptable for manual rows, worth documenting.
- **IntegrityError → ConflictError mapping is coarse.** Any integrity failure on create/update becomes a generic conflict message (does not distinguish source-identity vs `socrata_row_id` collisions).
- **E2E surface is minimal** (health + one CRUD lifecycle). Refresh, geo list, nearby, and conflict paths are not exercised over real HTTP beyond contract/unit coverage.

## Suggested next actions
1. Guard circle lon-delta math for `|center_lat|` near 90° (clamp, reject with `422 INVALID_GEO_FILTER`, or switch to PostGIS `ST_DWithin` as README already plans).
2. Either wire `CORSMiddleware` from `settings.cors_allowed_origins` or remove/relabel the unused setting until implemented; add rate limiting + baseline security headers in the same hardening pass.
3. Move `/refresh` source-identity validation into the service (raise domain `ValidationError`); keep HTTP mapping in the route only.
4. Add contract tests for: successful rectangle/circle list filters; nearby success including `X-Geo-Approximation: bounding-box`; optional e2e coverage for refresh auth/422/404.
5. Keep `.env` untracked (already gitignored); rotate any real `WRITE_API_KEY` / `SODA_APP_TOKEN` if they were ever committed historically; continue using placeholders only in `.env.example`.
6. When expanding beyond challenge scope, introduce role-scoped keys (editor vs admin) and audit logs for write/refresh/import operations.
