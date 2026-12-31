# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [0.5.3] - 2026-12-31

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- The Linux builds in a container use Go 1.27.5, as the macOS build does.
  Go 1.27.4 there carried GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052 in its standard library.
- The macOS binary is rebuilt with Go 1.27.5 too: the published one was built
  with Go 1.27.4, whose standard library has GO-2026-7037, GO-2026-7038,
  GO-2026-7039, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.5.2] - 2026-11-24

### Security

- **CVE-2026-111497 is fixed** (the out-of-bounds write in the Brotli decoder
  that DuckDB's parquet extension bundles). The DuckDB driver moves from
  `github.com/duckdb/duckdb-go/v2` v2.20000.0 to v2.20001.0, which bundles
  DuckDB v2.0.1; that release carries the upstream decoder fix
  (duckdb/duckdb#27791). Brotli still reports version 1.1.0, because the fix
  was ported into the bundled decoder rather than taken as a new Brotli
  release. lite-rag never reads Parquet, so the decoder was linked but not
  reached.

### Changed

- The Linux builds are scanned with `govulncheck` inside the container that
  builds them (`make cross-build-linux`), right before each is built and with
  that build's own environment; a finding stops the build. They are cgo builds
  for another OS, which the macOS host cannot load, so `make vuln` could only
  ever judge the darwin build. The container installs `govulncheck` by version
  (`GOVULNCHECK_VERSION` in the Makefile).

## [0.5.1] - 2026-11-14

### Security

- **Rebuilt with Go 1.27.4, which `go.mod` now requires** (it was `go 1.26.1`),
  and the image the Linux binaries are built in is `golang:1.27.4`, pinned by
  digest (it was the moving tag `golang:1.26`). No code of the tool changed.
  v0.5.0 came out of two toolchains: the darwin-arm64 binary was built with
  Go 1.27.3, the two Linux binaries with Go 1.26.10 — whatever the tag pointed
  at that day. `govulncheck -mode binary` finds one standard-library advisory
  in each of the three published binaries: GO-2026-6859 in `net/http`, fixed
  in Go 1.26.11 and 1.27.4. Binary mode shows that the affected function
  (`http.MaxBytesReader`) is linked into the binary, not that the tool calls
  it, and lite-rag's own code does not call it. The advisory is described at
  `https://pkg.go.dev/vuln/GO-2026-6859`.

### Changed

- `make dist`, `make dist-darwin` and `make dist-linux` run `make vuln`
  (govulncheck) first and stop on a finding, so a release archive cannot be
  built past one. Until now only `make check` ran it.

## [0.5.0] - 2026-11-04

### Changed

- **An unknown key in `config.toml` is now an error** that names the key,
  where it used to be skipped without a word. A typo such as
  `[retrieval] query_rewirte` no longer leaves a setting that seems to do
  nothing. Remove or correct the key the message names.
- **The config file is read by nlink-jp/toml** (v0.1.1) instead of the
  third-party `BurntSushi/toml`, so the tool carries no TOML code from
  outside the organization.

## [0.4.1] - 2026-10-26

### Fixed

- **A failed database close is reported instead of ignored.** Every command
  closed the DuckDB index with a bare `defer db.Close()`. DuckDB checkpoints on
  close, so after `index`, `reindex` or `docs delete` a failure there can mean
  the change never reached the file — and the command still exited 0. The close
  error is now returned (joined with any earlier error).

### Internal

- **`make lint` works again on Go 1.27.** It installed golangci-lint v1 from the
  v1 module path, whose `golang.org/x/tools` cannot read Go 1.27 export data, so
  `make check` stopped on the first file. The Makefile now pins golangci-lint
  v2.14.0 (a version stamp reinstalls it when the pin changes), lists every
  finding (`--max-same-issues 0`), and `.golangci.yml` keeps the organization's
  single errcheck exclusion (`fmt.Fprint*`). The 44 findings it surfaced are
  fixed: read-side `Close` calls are discarded explicitly, tests check or
  discard theirs, and two staticcheck and two unused-code findings are gone.

## [0.4.0] - 2026-10-26

### Changed

- **DuckDB driver moved to `github.com/duckdb/duckdb-go/v2` v2.20000.0, which
  bundles DuckDB v2.0.0 LTS** (was `github.com/marcboeker/go-duckdb/v2` v2.4.3
  with DuckDB v1.4.1). The old module path's last release came in 2025-10, so
  lite-rag could not take a DuckDB fix. Indexing and search behave as before.
- **An index created by this release does not open in older versions.** DuckDB
  2.0 writes a storage format DuckDB 1.x cannot read. Indexes created earlier
  keep working here and stay readable by v0.3.x after this release has updated
  them; a new index file does not open in v0.3.x.

### Security

- **CVE-2026-111497 (Brotli decoder out-of-bounds write) is not fixed yet.**
  DuckDB's parquet extension vendors Brotli 1.1.0, and every DuckDB release so
  far — v2.0.0 included — still does; the upstream fix (duckdb/duckdb#27791) was
  unmerged on 2026-10-25. lite-rag never reads Parquet, so the decoder is linked
  but not reached. This release moves lite-rag onto the maintained driver line
  so the fix lands as a dependency bump once DuckDB ships it.
- **`golang.org/x/text` updated to v0.42.0 (GO-2026-5970).** Unicode
  normalization looped forever on certain invalid input, and lite-rag
  normalizes every document it indexes, so a crafted document could hang
  `lite-rag index`. `govulncheck` now reports no vulnerabilities.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make dist-linux` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Removed

- Two build outputs committed with v0.1.0 at the repository root, `eval` and
  `lite-rag` (about 61 MB and 62 MB), are no longer tracked. `make build` writes
  to `dist/`, which is ignored. The names are deliberately not added to
  `.gitignore`: `cmd/eval/` and `cmd/lite-rag/` would be ignored with them.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the binary, `config.example.toml`, `README.md` and
  `LICENSE`, compared in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [0.3.1] — 2026-07-26

### Fixed

- **`--version` now works.** The binary only implemented a `version`
  subcommand, so `lite-rag --version` failed with "unknown flag" — and the
  shared org homebrew formula template tests exactly that invocation, so
  `brew test lite-rag` failed. `rootCmd.Version` is now set, which makes cobra
  provide the flag. The `version` subcommand is unchanged, and both spellings
  print the identical `lite-rag <version>` string.

## [0.3.0] — 2026-07-12

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source.

### Changed

- **darwin release archives are now `.zip`** (were `.tar.gz`), per
  `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard. Because the
  shipped darwin archive is now a `.zip`, notarytool submits it directly —
  the previous temp-zip-for-notarization indirection is gone. Linux archives
  remain `.tar.gz`.
- **`LICENSE` is now bundled** in every release archive (alongside
  `README.md` and `config.example.toml`).
- **darwin code-signature identifier** is now the canonical `lite-rag`
  (was `lite-rag-darwin-arm64`), set via `codesign -i` so it stays stable
  after the archived binary is renamed to its canonical name.

No change to the binary's behaviour — a packaging / build-config release.

## [0.2.7] — 2026-05-23

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  The `lite-rag` binary inside
  `lite-rag-v0.2.7-darwin-{amd64,arm64}.tar.gz` carries a full Apple
  Developer ID Application signature and a notarization ticket from
  Apple. End users on macOS no longer need to bypass Gatekeeper
  with right-click → Open or `xattr -d com.apple.quarantine` on
  first launch; local users who place `lite-rag` under
  Dropbox-synced (or any other FileProvider-managed) paths are no
  longer killed by macOS's ad-hoc + provenance distrust policy.
  Pipeline: `scripts/codesign-darwin.sh` +
  `scripts/notarize-darwin.sh`, driven by `make dist-darwin`.
  Adopts the org-wide convention in `nlink-jp/.github`
  CONVENTIONS.md §Code Signing. Apple's notary service only
  accepts zip / dmg / pkg, so each signed binary is temp-zipped,
  submitted, and the zip is discarded — the tar.gz distribution
  format is preserved (notary tickets are CDHash-keyed on Apple's
  servers and remain valid regardless of the final container).

No behaviour change to the binary itself — feature-wise this is
identical to v0.2.6.

## [0.2.6] — 2026-03-31

### Fixed
- Skip config file permission check on Windows/NTFS (always reports 0666)

---

## [0.2.5] — 2026-03-28

### Internal

- Added macOS-specific entries to `.gitignore`.

---

## [0.2.4] — 2026-03-27

### Security

- Added config file permission check: warns to stderr and suggests `chmod 600`
  when the config file is readable by group or others (`perm & 0077 != 0`).

---

## [0.2.3] — 2026-03-27

### Added

- **`reindex` command** — re-embeds all documents whose stored `embedding_model` differs
  from the current config. Uses chunk text already in the database, so source files do not
  need to exist on disk. Only embedding vectors and `embedding_model` are updated; chunk
  content and file hashes are unchanged.

---

## [0.2.2] — 2026-03-26

### Added

- **`--db` global flag** — overrides `database.path` from the command line, allowing
  multiple indexed collections to be switched without editing the config file.
  Applies to all subcommands (`index`, `ask`, `serve`, `docs`).

---

## [0.2.1] — 2026-03-21

### Added

- **Multilingual query rewriting** — when `query_rewrite = true`, the LLM rewrites the
  query into both Japanese (`JA:`) and English (`EN:`) declarative statements in a single
  API call. Three vector searches run concurrently (original + JA + EN) and their results
  are merged (max score per chunk ID) before context expansion. This improves recall across
  multilingual document collections regardless of the query's input language.

---

## [0.2.0] — 2026-03-21

### Breaking Changes

- **`index` command**: positional `<directory>` argument replaced with explicit flags.
  - `lite-rag index --dir <directory>` — recursively index all `*.md` files (previous behaviour)
  - `lite-rag index --file <file>` — index a single file, any extension
  - Exactly one of `--dir` or `--file` is required; specifying both is an error.

### Added

- **`index --file <file>`** — single-file ingestion for external integrations.
  Accepts any file extension. Errors are returned immediately (unlike `--dir` which
  logs per-file errors and continues).

- **`ask --json`** — outputs the answer and deduplicated sources as a single JSON object.
  Progress messages are suppressed; stdout contains only valid JSON. Useful for
  scripting and external integrations.

  ```json
  {
    "answer": "...",
    "sources": [{"file_path": "...", "heading_path": "...", "score": 0.872}]
  }
  ```

---

## [0.1.2] — 2026-03-21

### Fixed

- **XSS in Web UI**: LLM responses rendered via `marked.parse()` could contain raw HTML
  (e.g. via prompt injection in indexed documents). The marked renderer now escapes raw
  HTML blocks instead of passing them through to `innerHTML`.

---

## [0.1.1] — 2026-03-21

### Added

- **`docs` subcommand** — manage documents stored in the index database.
  - `docs list [--json]` — list all indexed documents as a text table or JSON array.
    Each entry includes document ID (SHA-256), file path, chunk count, embedding model,
    and indexed timestamp.
  - `docs show <id>` — reconstruct and print the stored text of a document from its
    chunks; heading hierarchy is shown as `<!-- heading -->` comment separators.
  - `docs delete <id>` — remove a document and all its chunks from the database.

---

## [0.1.0] — 2026-03-21

### Added

- **`index <directory>`** — recursively indexes `*.md` files into a local DuckDB database.
  SHA-256-based change detection; unchanged files are skipped (idempotent).
  Unicode NFKC normalization, heading-aware Markdown chunker with JP/EN sentence
  boundary support. Embeddings stored as `FLOAT[]` via go-duckdb v2.

- **`ask <question>`** — answers natural-language questions using indexed documents.
  Cosine similarity search via DuckDB `list_cosine_similarity`. Context window
  expansion (±N adjacent chunks per hit). Overlapping windows deduplicated.
  LLM answer streamed to stdout.

- **`serve`** — starts a local HTTP API server with an embedded Web UI.
  - `POST /api/ask` — SSE-streamed RAG answer
  - `GET /api/status` — health check and version
  - `GET /` — embedded Web UI with Markdown rendering and Raw/Rendered toggle
  - `--addr` flag overrides the listen address at runtime
  - Configurable via `server.addr` and `server.log_level` in config file

- **`version`** — prints build-time version string.

- **Query rewriting** (`query_rewrite = true`) — LLM-assisted hybrid search rewrites
  the user query into a declarative retrieval statement and merges both result sets
  (max score per chunk). Improves top-score in 88% of benchmark queries on the full
  documentation corpus; adds ~2 s latency per query.

- **Prompt injection defense** — nonce-tagged XML context blocks with collision
  detection; prevents user content from escaping the document context boundary.

- **XDG config path** — default config location: `$XDG_CONFIG_HOME/lite-rag/config.toml`
  (fallback: `~/.config/lite-rag/config.toml`). Override with `--config`.

- **Environment variable overrides** for all key settings:
  `LITE_RAG_API_BASE_URL`, `LITE_RAG_API_KEY`, `LITE_RAG_EMBEDDING_MODEL`,
  `LITE_RAG_CHAT_MODEL`, `LITE_RAG_DB_PATH`.

- **Privacy-aware structured logging** — `log/slog` JSON to stderr.
  Query content logged at DEBUG only; INFO logs metadata (passages, score, latency).

- **`make dist`** — packages release archives (`tar.gz`) for all four platforms.

- **Cross-compilation** via `make cross-build`:
  - darwin/arm64, darwin/amd64 — macOS system `clang -arch`
  - linux/amd64, linux/arm64 — Podman/Docker container with GCC cross-compilers

- **Authoring guide** (`docs/en/authoring-guide.md`) — how to write Markdown documents
  for best RAG retrieval results, with Japanese translation.

- **Query-rewrite evaluation report** (`docs/en/eval/query-rewrite.md`) — benchmark
  results comparing baseline vs. hybrid retrieval on the full documentation corpus.

### Platform support

| OS    | Arch  | Archive |
|-------|-------|---------|
| macOS | arm64 | `lite-rag-0.1.0-darwin-arm64.tar.gz` |
| macOS | amd64 | `lite-rag-0.1.0-darwin-amd64.tar.gz` |
| Linux | amd64 | `lite-rag-0.1.0-linux-amd64.tar.gz` |
| Linux | arm64 | `lite-rag-0.1.0-linux-arm64.tar.gz` |

Windows is not supported due to CGo constraints from `go-duckdb`.

[0.4.1]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.4.1
[0.4.0]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.4.0
[0.3.1]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.3.1
[0.3.0]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.3.0
[0.2.7]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.7
[0.2.6]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.6
[0.2.5]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.5
[0.2.4]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.4
[0.2.3]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.3
[0.2.2]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.2
[0.2.1]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.1
[0.2.0]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.2.0
[0.1.2]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.1.2
[0.1.1]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.1.1
[0.1.0]: https://github.com/nlink-jp/lite-rag/releases/tag/v0.1.0
