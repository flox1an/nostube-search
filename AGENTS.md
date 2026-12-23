# Repository Guidance

Nostube Search is a self-hosted Nostr video search engine: a Rust HTTP API and background indexer in one process, backed by MeiliSearch. It indexes video metadata and links to media; it does not host or transcode video.

## Repository layout

- `src/` — application code (`server.rs` HTTP routes, `indexer.rs` scheduler and rebuilds, `domain.rs` event parsing and documents, plus safety, recommendations, media availability, rate limiting and caches)
- `tests/` — HTTP and network contract tests
- `docs/` — VitePress documentation site (separate npm package)
- `docs/agents/` — agent workflow notes, excluded from the public docs site
- `docker-compose.yml`, `Dockerfile`, `.env.example` — deployment and runtime configuration

## Development and checks

- Rust toolchain: 1.99.1 (`rust-toolchain.toml`, Dockerfile). MSRV: 1.85 (`Cargo.toml`).
- Run the checks that CI runs:

```bash
cargo fmt --all --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked --all-targets
cargo build --release --locked --bins
```

- `Cargo.toml` forbids `unsafe` and denies `dbg!`, `todo!` and `unimplemented!`; `unwrap`/`expect` are warnings. Held std locks across `.await` are denied.

## Conventions

- **Nostube parsing** — video event parsing must match `extractVideoMeta` from `../nostube/server/meta.ts`:
  - Thumbnail priority: `thumb` > `image` > `imeta` image URLs
  - `imeta` tags provide `url`, `m` (MIME), `dim` (dimensions), `image`
  - Summary from tag `summary` or `event.content`
  - Video URL from `imeta` (video MIME) or fallback `url` tag
  - Author pubkey should be npub-encoded
- Keep `.env.example`, `docker-compose.yml` and `docs/guide/configuration.md` in sync when adding configuration variables.
- `docs/guide/getting-started.md` and `docs/guide/operations.md` document deployment behavior; update them when changing runtime or upgrade behavior.
- Do not commit runtime state or cache files (`.indexer-state.json`, `.profile-cache.json`, `.trust-cache.json`, `.playlist-scores.json`).

## Docs

The public documentation site is built with VitePress from `docs/` (`npm ci && npm run docs:build`). Local links must resolve. Agent notes under `docs/agents/` are excluded from the published site.

## Agent workflow notes

- **Issue tracker**: GitHub Issues for `flox1an/nostube-search` — see `docs/agents/issue-tracker.md`.
- **Triage labels**: the five canonical roles and their label strings — see `docs/agents/triage-labels.md`.
- **Domain docs**: single-context repository — see `docs/agents/domain.md`.
