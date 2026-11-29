# AGENTS.md

hashcards-web is a multi-user web server for plain-text Markdown spaced repetition (FSRS), forked from eudoxia0/hashcards and now a separate project.

## Rules

This app follows the overcuriousity dev manifest **v2026.11.3**:
https://github.com/overcuriousity/overcuriousity-dev-manifest/tree/v2026.11.3/manifest

- Language: rust. Kind: web. Profile: everyday.
- Read the manifest files in number order before changing UI, security or ops.
- Before declaring work done, run `manifest/99-review-checklist.md` and `oc-check .`.

## Deviations

| Rule | Deviation | Why | Status |
|---|---|---|---|
| STK table | maud instead of Askama, rusqlite instead of sqlx, `log`/`env_logger` instead of `tracing`. | Inherited from upstream; owner decision against rewrites. | accepted |
| SEC-01, SEC-02 | No CSP or other security headers. | Not built yet. | planned |
| SEC-03, SEC-04 | Inline `onclick` handlers, `style=` attributes and inline `<script>` (`src/flash.rs`, `src/cmd/serve/browse.rs`, `files_ui.rs`, `stats_page.rs`, `template.rs`, `auth.rs`). | Not cleaned up yet. | planned |
| STK-11 | About 145 `unwrap()` outside tests; `unwrap_used`/`expect_used` not denied. | Not cleaned up yet. | planned |
| VIS-06 | About 76 literal colours in `src/cmd/drill/style.css`. | Re-skin pending. | planned |
| VIS-13 | Inter instead of Atkinson Hyperlegible Next. | Re-skin pending. | planned |
| VIS-02 | No contrast unit test. | Re-skin pending. | planned |
| OPS-06, OPS-09 | Releases are glibc, macOS and Windows binaries without the offline bundle or `install.sh --archive`. | Not built yet. | planned |
| STK-10 | Release builds use a nightly toolchain; rustfmt options need nightly. | Not aligned yet. | planned |

# Overview

hashcards-web is a multi-user web server for plain-text spaced repetition,
written in Rust. It parses Markdown files containing flashcards, stores
performance data in SQLite, and presents cards through a web interface using
the FSRS algorithm for scheduling. Forked from eudoxia0/hashcards, which was
a local CLI tool; the CLI is gone.

# Design and Internals

- Cards are content addressed.
- One review database per user, at `{data_dir}/db/{tree}.db`. Every row
  carries its `collection_id`. `Database` is a *view* of one collection on a
  `UserDatabase`'s shared connection, and that mutex is not reentrant: a
  method takes the lock once and calls only free functions under it.
- Media files are referenced in markdown using standard image syntax: `![](path/to/file.ext)`. Standard image and AV formats are supported.
- We use `pulldown-cmark` to parse/process/render Markdown.
- In `markdown.rs`: URLs are rewritten to `/file/{url}` endpoints for serving.
- In `media.rs`: Image references are extracted and validated during collection loading.
- Files are served via `/file/*path` endpoint, resolved relative to collection directory.
- Path validation (in `src/media/load.rs`) prevents directory traversal attacks.
- Deleting moves to `{data_dir}/trash/{tree}/` and leaves the collection's
  review rows behind as orphans, which every read path ignores. A restore
  finds them again by content address. Emptying the trash is the only thing
  that erases them, and the only thing that destroys anything.
- A collection's *slug* addresses it in URLs and MCP calls; paths are built
  from its folder name (`collection_folder`). They differ whenever the name
  is not already slug-shaped.
- Everything that opens a review database goes through `src/cmd/serve/reviewdb.rs`,
  which is where the failed-merge gate lives. Take `open_user_db` when you need
  two views of one collection: two `open_collection_db` calls are two connections.
- The MCP tools are adapters over the same functions the web handlers call.
  Never reimplement one there: the guards (`refuse_if_drilling`, the
  slug-collision check, the migration gate, `CardRoot`'s path checking) apply
  to a model only because it is the same code.
- The MCP has no purge tool, by design, and a test enforces it.

# Layout

- One binary, one job: `hashcards-web [--config <path>]`, defaulting to
  `hashcards.toml`. There are no subcommands. A config file is mandatory.
- `src/cmd/serve/` is the server: routing, handlers, auth, config, editing,
  decks, export, and the startup merge of pre-consolidation databases.
- `src/cmd/serve/mcp/` is the MCP endpoint at `/mcp`: routing, the bearer
  middleware, and the tools. `src/auth_db.rs` is its token store, at
  `{data_dir}/auth.db`. Tokens are minted from `/tokens`
  (`src/cmd/serve/tokens.rs`).
- `src/cmd/serve/trash.rs` is the trash; `trash_ui.rs` is its page.
- `src/cmd/drill/` is the drill engine the server embeds — rendering
  (`get.rs`), actions (`post.rs`), session state, cache, templates and
  static assets. The directory names predate the fork; there is no drill
  command any more.
- `Collection::new`, `ResolvedServeConfig::from_directories` and
  `wait_for_server` are `#[cfg(test)]`. Do not reach for them in production
  code: the server resolves databases through the config, not by convention.

# Rules

- Use newtypes for domain concepts.
- When fixing bugs, add a failing regression test first.
- No `unwrap()` calls in production code. Tests are ok.
- Use `Fallible` and `?` for error handling.
- Use `fail()` function for creating custom errors.
- All errors are user-facing, so messages should be clear.
- Keep functions small and focused.
- Module files should re-export what's needed, hide implementation details.
- Prefer imports to fully qualified names: e.g. instead of writing `foo::bar()`, add a `use foo::bar;` statement at the top of the module.
- Each grade is written to the database as it happens, so an interrupted session keeps its progress. Undo marks the review `voided` rather than deleting it; read paths filter on `voided = 0`. Write the review and the card's performance in one transaction.
- The cache stays the in-memory working state for the session (rendering, undo). It is no longer the sole writer.
- Don't use timezones: dates are naive for a reason. Due dates etc. are more like the dates in a journal entry than precise points in time.
- When relevant, update `CHANGELOG.md` under `## [Unreleased]`.
- When updating this file, be terse.

# Watch Out

- Cloze deletion positions are _byte_ positions, not _character_ positions. Therefore: when working with cloze positions, always use `.bytes()` not `.chars()`.

Thank you. Good luck little buddy.
