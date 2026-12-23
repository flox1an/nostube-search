# nostube-search

Nostr video search engine — a Rust HTTP API and background indexer backed by MeiliSearch. The API and indexer run in a single process; the runtime container contains no Node.js.

**Documentation:** https://flox1an.github.io/nostube-search/

## Features

- Full-text search over Nostr video events, with filters for type, kind, duration, date, language, captions, HD and media availability
- Tag browsing, people search, title suggestions and word-level completion
- Related-video recommendations, optionally personalized by a user's Nostr pubkey
- Safety presets (NIP-78 kind 30078) and NSFW filtering
- Automatic relay indexing: incremental updates every 10 minutes and rolling-swap full re-indexes every 24 hours by default
- Media availability checking with durable results in MeiliSearch
- Author trust scores via ContextVM/relatr, rate limiting, response caching and an SEO sitemap
- Environment-variable configuration and a Docker Compose deployment

The indexer stores video metadata and links to media; it does not host or transcode video files.

## Quick start with Docker Compose

```bash
git clone https://github.com/flox1an/nostube-search.git
cd nostube-search
cp .env.example .env
# Set MEILI_MASTER_KEY in .env to a strong random value, e.g. `openssl rand -hex 32`
docker compose up -d
curl --fail http://localhost:3001/health
```

Compose starts three services:

| Service | Purpose | Default access |
| --- | --- | --- |
| `api` | HTTP API and background indexer | `http://localhost:3001` |
| `meilisearch` | Search indices and durable availability records | `http://127.0.0.1:7700` (loopback only) |
| `meilisearch-ui` | MeiliSearch admin dashboard | `http://127.0.0.1:24900` (loopback only) |

Compose pulls the published image `ghcr.io/flox1an/nostube-search:latest`; it does not build your source checkout. Persistent state lives in the `meilisearch_data` and `api_cache` named volumes. Keep MeiliSearch and its dashboard on loopback and never expose `MEILI_MASTER_KEY`.

On a fresh instance, wait for the initial full index build before expecting results. `/health` checks MeiliSearch connectivity, not indexing completion; `/healthz` is a liveness check with no upstream calls.

### Example query

```bash
curl --fail --get http://localhost:3001/api/search \
  --data-urlencode 'q=nostr' \
  --data-urlencode 'limit=5'
```

## Local development

Rust 1.99.1 is pinned in `rust-toolchain.toml` and the Dockerfile; `Cargo.toml` declares `rust-version = "1.85"` as MSRV. Node.js is needed only to build the documentation site.

```bash
cp .env.example .env
# Set MEILI_MASTER_KEY, then start MeiliSearch only:
docker compose up -d meilisearch
# Add host-side settings to .env:
#   MEILI_URL=http://127.0.0.1:7700
#   PORT=3001
cargo fetch --locked
cargo run --release --locked
```

The source binary loads `.env` and starts both the API and indexer. Existing MeiliSearch indexes are reused without a migration re-index. Compose services share ports and indices, so stop the containerized `api` before running the source build.

Quality checks (same as CI):

```bash
cargo fmt --all --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked --all-targets
cargo build --release --locked --bins
```

## Documentation

- [Getting started](docs/guide/getting-started.md) — Docker Compose and local source setup
- [Configuration](docs/guide/configuration.md) — environment variables, defaults and Compose forwarding
- [Operations](docs/guide/operations.md) — health, scheduling, rebuilds, backups and deployment
- [How the search engine works](docs/guide/search-engine.md) — event ingestion, metadata, ranking and safety
- [HTTP API](docs/reference/api.md) — search, filters, suggestions, people and recommendations

The documentation site is VitePress and deployed separately from the API. To work on it:

```bash
cd docs
npm ci
npm run docs:dev
# Production build and preview:
npm run docs:build
npm run docs:preview
```

Open the printed URL including `/nostube-search/`. Builds fail on broken internal page links. The `Docs` workflow checks pull requests and deploys `main` to GitHub Pages.

## Upgrading from Node.js

The Rust image replaces the former Node.js image without rebuilding the index. Keep the same MeiliSearch version, existing `meilisearch_data` and `api_cache` volumes, and `FORCE_FULL_REINDEX=false`. Pull and recreate only `api`; existing scheduler state and cache files remain compatible. See [Upgrading from Node.js to Rust](docs/guide/operations.md#upgrading-from-nodejs-to-rust).
