# httpx-frugal: PyPI Package Roadmap

An httpx client with persistent caching and rate limiting, designed for data pipelines that need to conserve API quota across process restarts.

---

## Status

Published on PyPI (0.2.0 on 2026-05-16, 0.2.1 on 2026-05-22). Everything that was listed
here as "fix before publishing" and "missing core features" shipped in 0.2.0 (see
`CHANGELOG.md`):

- `validate_rate_list` raises `ValueError` instead of `assert`.
- `use_file_lock` is a constructor parameter.
- Print statements replaced with `logging.getLogger(__name__)`.
- The in-file test moved to `tests/`.
- Async client, `blocking` mode, `tokens_available(domain)`, per-request TTL, and
  `clear_cache_for(url)`.
- `would_hit_cache` still uses hishel internals; the fragility is documented in the README
  and hishel is pinned `>=1.2,<2`.

What remains is below.

---

## Storage Backends to Add

| Backend | Use case |
|---|---|
| SQLite (current) | Single-process, local pipeline |
| In-memory | Testing, short-lived scripts |
| Redis | Multi-process, multi-host (Celery workers, Kubernetes jobs) |
| Filesystem | Simple persistence without SQLite dependency |

Both hishel and pyrate-limiter already support Redis — it is mostly wiring.

---

## Nice-to-Have Features

- **Retry with backoff.** When `blocking=True` and the rate limit is hit, exponential backoff before retrying rather than immediately raising.

- **Observability hooks.** Callbacks or log events for cache hits, cache misses, rate limit waits, and rate limit errors. Useful for monitoring pipeline health.

- **Custom cache key function.** Allow the caller to override how cache keys are computed (e.g., to normalize URL query parameter ordering).

---

## Packaging Checklist

- [x] `pyproject.toml` with proper metadata, classifiers, and optional dependency groups (`async`, `http2`; `redis` waits for a Redis backend)
- [x] `README.md` with quickstart example
- [x] `CHANGELOG.md`
- [x] `tests/` directory with at least one integration test using a mock transport
- [ ] GitHub Actions CI (lint, test, publish to PyPI on tag)
- [x] Minimum Python version declaration (`requires-python = ">=3.11"`)
- [x] Pin or bound hishel and pyrate-limiter versions given reliance on their internals
