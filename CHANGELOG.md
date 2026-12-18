# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

- npm package: [`@lazyants/lexware-mcp-server`](https://www.npmjs.com/package/@lazyants/lexware-mcp-server)
- MCP Registry: [`io.github.lazyants/lexware`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.lazyants/lexware)

## [Unreleased]

## [5.5.2] — 2026-12-18

The server's own code is unchanged since 5.5.1.

### Security

- Update the locked `minimatch` 11.0.9 → 11.0.18 (GHSA-3924-r96c-gp9w, low). It is a development
  dependency of the linter and is not installed with this package (#173).

### Changed

- Update the locked `@napi-rs/keyring`, the optional package that reads the API token from the OS
  keyring, to 2.1.3. `package.json` ranges unchanged (#175).

### Maintenance

- Bump development tooling: `eslint` 10.17.0 and `typescript-eslint` 8.76.0 (#175).

## [5.5.1] — 2026-12-18

The server's own code is unchanged since 5.5.0.

### Security

- Update the locked `vite` 8.3.4 → 8.4.4 (GHSA-p4f5-76q4-ffq7, critical). It is a
  development dependency used only to run the tests and is not installed with this package. The
  flaw needs a Vite development server exposed to the network with `--host` (#174).
- Update the locked `cross-spawn` 7.0.6 → 7.1.2 (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh,
  GHSA-w3gc-668g-rf8f) (#169).

### Changed

- Update the locked `axios` to 1.22.0. `package.json` ranges unchanged (#166, #171).

### Maintenance

- Bump development tooling: `eslint` 10.16.0, `globals` 17.15.0, `typescript-eslint` 8.74.0,
  and the `actions/setup-node` workflow action to 7.2.0 (#166, #167, #168, #170, #171).

## [5.5.0] — 2026-11-13

### Added

- `LEXWARE_API_BASE` sets the base URL of the Lexware REST API, so the server can run against a
  test double or a recording proxy instead of a live account. Unset keeps
  `https://api.lexware.io/v1`; an invalid value stops the server from starting instead of falling
  back to the real gateway, and a valid override is named on stderr at start. See
  [Run against a test double](docs/configuration.md#run-against-a-test-double) (#159, #163).

### Fixed

- `lexware_list_voucherlist` no longer reports a complete result when a
  `fetchAllPages`, `contactName` or `hasOpenAmount` search reaches Lexware's
  documented limit of 10,000 entries per search. The aggregate result adds
  `searchWindowReached`, which means more vouchers may match than were
  returned, and the walk never requests a page past the limit (#161).

### Security

- Refresh the lockfile: `hono` 4.13.12 → 4.13.18 (GHSA-4m76-xfj5-7975,
  GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6, GHSA-46wx-v44x-9hh2,
  GHSA-4h7h-rv7c-7m2v). `package.json` ranges unchanged (#160).

## [5.4.1] — 2026-11-07

### Security

- Raise the `qs` override floor to `^6.16.1` and `@hono/node-server` to
  `^2.1.3`, add a `follow-redirects` override at `^1.16.2`, and refresh the
  lockfile: `qs` 6.16.0 → 6.17.1 (GHSA-6pq8-jhm2-2vcw), `@hono/node-server`
  2.0.12 → 2.1.6 (GHSA-rmxm-3fg6-px4f) and `follow-redirects` 1.16.1 → 1.16.2
  (GHSA-mrwp-f3q8-3g9p) (#156).

### Changed

- Update the locked `@modelcontextprotocol/sdk` to 1.32.2 and `axios` to
  1.21.0. `package.json` ranges unchanged (#157).

### Maintenance

- Bump development tooling: `eslint` 10.14.0, `globals` 17.14.0,
  `typescript-eslint` 8.72.1 (#157).

## [5.4.0] — 2026-10-26

### Added

- Opt-in read-only mode. Set `LEXWARE_READ_ONLY=true` (or `1`) and the full server and every split
  server refuse each tool that creates, changes, deletes, uploads or pursues data. Blocked tools
  stay in the tool list, marked "Blocked"; a call to one returns an error and sends no request to
  Lexware. Off by default; an unrecognized value stops the server from starting. See
  `docs/configuration.md` § Read-only mode (#149).
- `server.json` lists `LEXWARE_READ_ONLY` among the environment variables, so
  the MCP Registry entry shows the option.

### Changed

- Document who enforces each safeguard against unintended changes, and a
  conservative setup, in the new `docs/configuration.md` section "Limit what
  the server can change". The README and usage notes link to it instead of the
  earlier "use read-only access" advice, which did not say who enforces it
  (#150).
- SECURITY.md scope: a tool whose description or annotations misstate its
  effect is in scope; a change made by a correctly described tool, with
  read-only mode off and after your MCP client approved the call, is out of
  scope (#150).
- The environment-variable example reads the token with `read -rs`, so it no
  longer lands in shell history (#150).
- SECURITY.md lists 5.x as the supported major and 4.x security fixes through
  2027-01-27, applying its existing six-month policy (#150).

## [5.3.3] — 2026-10-26

### Security

- Raise the `body-parser` override floor to `^2.4.0` and `fast-uri` to
  `^3.1.9`, and refresh the lockfile for the production dependency advisories
  addressed in #147.

## [5.3.2] — 2026-10-23

### Fixed

- Ship this project's own `README.md` and `LICENSE` (FSL-1.1-MIT) in the npm
  package. The 5.3.1 package on npm contains the README and license of the
  `mcp-publisher` release tool instead: the publish workflow unpacked the
  tool's archive into the checkout just before `npm publish`. The workflow
  now unpacks only the tool binary, in a temporary directory, and refuses to
  publish if any tracked file changed after checkout.

No code or dependency changes: 5.3.2 ships the 5.3.1 changes below unchanged.

## [5.3.1] — 2026-10-23

### Changed

- The optional OS-keyring token lookup now uses `@napi-rs/keyring` `^2.1.2`
  (was `^1.3.0`). Same platform binaries; the environment-token fallback is
  unchanged (#130).
- Add the AgentHub listing badge to the README (#135).
- Shorten the README to a quick start. Keyring and client setup, API usage
  notes and the release procedure move to `docs/configuration.md`,
  `docs/usage.md` and `docs/releasing.md`; Claude Code setup now uses
  `claude mcp add` or `.mcp.json` instead of `~/.claude/settings.json`.

### Security

- Bump locked production dependency versions to clear advisories:
  `@modelcontextprotocol/sdk` 1.31.0 → 1.32.1
  (GHSA-22jm-h49p-29qw, GHSA-46jr-4wx8-v453, GHSA-6prh-2h8m-c8cw,
  GHSA-rvq5-wwqv-78pq), `follow-redirects` 1.16.0 → 1.16.1
  (GHSA-q3jh-wrc6-jgq8, GHSA-8r9p-f939-6h3c), `ip-address` 10.7.3 → 10.7.4
  (GHSA-rxp7-6hxx-x8q5) and `proxy-addr` 2.0.7 → 2.0.8 (GHSA-jqcg-44mw-7w3h).
  `package.json` ranges unchanged (#140, #141).

### Maintenance

- Update `actions/setup-node` to v7.1.0 in every workflow (#138), keep
  Dependabot off Vitest majors while Node 20 is supported (#142), and bump
  development tooling (#141, #143).

## [5.3.0] — 2026-10-03

### Added

- Creation-time `finalize` on the standalone quotation, credit-note, order-confirmation and
  delivery-note tools. Only explicit `true` forwards `?finalize=true`; false or omitted creates
  a draft (#70).
- `updatedDateFrom`, `updatedDateTo` and `sort` on `lexware_list_voucherlist`, including
  documentation of the `transferred` and `sepadebit` status filters (#70).
- `format: "xml"` on `lexware_download_file` for available e-invoice XML originals. PDF remains
  the default; XML embedded in a PDF cannot be retrieved separately (#70).

### Changed

- Keep `lexware_deeplink_contact`'s `url` as a permanent alias for `deeplink` and
  document both supported output keys (#78).
- Document the existing `unchecked` to `open` voucher-update constraint and required
  optimistic-locking `version` in MCP discovery and the bundled reference (#120).
- Expose Lexware's supported sales-voucher and article-description formatting, with
  field examples and the unsupported article-title constraint; preserve caller text (#121).
- Explain external webhook handlers, HTTP 200/204 acknowledgement within 5 seconds,
  asynchronous queue processing, and rate-limited API calls in MCP and README guidance (#122).

### Fixed

- Refresh dependency security floors for Axios, Hono, fast-uri, ip-address,
  brace-expansion and Vitest, and resolve patched PostCSS and nanoid versions
  in the lockfile so the required production audit can pass again.
- Clean build output and exclude test files and source maps from published packages; correct the Hono override
  floor to a published patched version (#131).
- Document optional keyring and environment-token authentication in the MCP
  Registry package metadata, and reject already-published npm versions in the
  prepublish check (#131).
- Wait up to 10 minutes for the npm tarball to become available before submitting
  to the MCP Registry, preventing propagation delays from leaving the registries
  out of sync (#118).

### Maintenance

- Pin GitHub Actions to verified commits and update the pinned MCP Registry
  publisher across the release workflow (#132).

## [5.2.0] — 2026-08-20

### Added

- The publish workflow fails before `npm publish` when the GitHub Release tag
  and `package.json` version disagree. `check-versions.mjs` proved that
  `package.json`, `server.json` and the lockfile agreed with each other, but
  nothing tied that version to the tag the release was cut from — so tagging
  `v4.9.0` on a commit reading `5.0.0` would have published 5.0.0 to npm and the
  MCP Registry while the GitHub Release — the artifact humans read — claimed
  otherwise, silently and on the irreversible side of the publish (#103).

### Changed

- Raised the `@modelcontextprotocol/sdk` floor to `^1.30.0`, which declares
  `@hono/node-server: ^1.19.9 || ^2.0.5` where 1.29.0 declared only `^1.19.9`.
  This does **not** change what a fresh, standalone consumer resolves — measured
  against a packed tarball in an empty project, both the already-published 5.1.0
  and this build resolve `@hono/node-server` 2.1.1 with `npm audit --omit=dev`
  clean, because `^1.29.0` already admitted SDK 1.30.0. What it buys is that this
  repo's `@hono/node-server` override no longer forces a major *outside* the
  SDK's declared range, and that a resolver cannot fall back to an SDK whose
  range predates the widening. The override itself stays as a floor pin: the
  SDK's `^2.0.5` still admits 2.0.5–2.0.9, which sit inside GHSA-9mqv-5hh9-4cgg
  (#81).
- The publish job runs on Node 24 (Active LTS) instead of Node 20. npm's Trusted
  Publishing prerequisite is two-part — npm 11.5.1+ **and** Node 22.14+ — and
  the job satisfied only the npm half, leaving the irreversible `npm publish`
  step one npm patch away from breaking if that floor starts being enforced. The
  CI *test* matrix stays on Node 20 + 22: it tracks `engines.node`, which is
  unchanged (#102).

### Fixed

- Raised the `brace-expansion` override floor to `^5.0.9`. GHSA-rgw5-rvv9-x895
  (published 2026-08-03) covers `>= 4.0.0, < 5.0.9`, so the previous `^5.0.8`
  pin — correct when written — had drifted inside a live advisory range. This is
  a devDependency (eslint → minimatch) and never reached the `--omit=dev` CI
  gate, which was green throughout; the published runtime package is unaffected.
  It is the second rot on this same pin, and the guard test cannot catch the
  class: it asserts the floor it is given, so a range growing past a correct pin
  still produces a green run. That is now recorded on the entry itself (#112).

## [5.1.0] — 2026-08-20

### Added

- Both upload tools (`lexware_upload_file`, `lexware_upload_voucher_file`) accept
  a `filePath` — an absolute path on the MCP server host — as an alternative to
  `contentBase64`. Base64 inflates a payload by ~33% and has to travel through
  the model's context window, so a multi-megabyte scan that is unusable inline is
  trivial by path. Exactly one of the two must be given; with `filePath`,
  `fileName` defaults to the file's own name and `contentType` is inferred from
  the extension (PNG/JPEG/TIFF/XML, falling back to `application/pdf`) (#105).
- Uploads are capped at 5 MiB of decoded content. The `filePath` branch opens the
  file once and checks the size from that descriptor before reading, so an
  oversized file costs one `fstat` rather than a full read into memory, and a
  non-regular file (a character device such as `/dev/zero`) is rejected outright
  instead of hanging the server. Over-limit uploads fail with a machine-readable
  `{ error: "file_too_large", actualSize, maxSize, suggestion }` (#105).
- `lexware_list_voucherlist` gained `fetchAllPages`, plus two client-side filters
  applied after fetching: `contactName` (SQL-style `%`/`_` wildcards,
  case-insensitive) and `hasOpenAmount`. Aggregate responses report
  `filteredCount`, `fetchedPages` and `truncated` so a short list is never
  mistaken for a complete one; auto-pagination is bounded at 100 requests (#106).

### Changed

- `lexware_get_voucher` now retries a 404 three times (1 s / 2 s / 4 s) to absorb
  the indexing delay after an upload, and answers
  `{ voucherId, status: "processing", message }` if the voucher is still missing
  rather than failing. Any other status still surfaces as a tool error — a 401 or
  500 reported as "still processing" would tell the caller to wait for something
  that is never coming. The response's `voucherStatus` is also normalized to its
  canonical lowercase form, and the `status` alias is dropped, so a filter for
  `Open` no longer silently matches nothing (#106).
- `lexware_get_file_status` now calls `GET /files/{id}/status`. It previously
  called the binary download route, which answers 200 with the file body — so it
  returned a file where a status was expected. The tool needs an API key carrying
  the file-status scope; keys without it get `access_denied` from Lexware (#105).
- `lexware_list_vouchers` is documented and typed as a lookup, not a browsable
  collection: `voucherNumber` is now a **required** input, because `GET /vouchers`
  rejects any call without it with HTTP 400. No call that previously succeeded is
  affected — such a call always failed at the API — but the rejection now happens
  at the MCP input boundary and `voucherNumber` appears in the published schema's
  `required` array. Use `lexware_list_voucherlist` to browse or filter; it is the
  collection endpoint and carries the summary fields (`contactName`,
  `openAmount`) that `/vouchers` does not (#106).
- `fileName` and `contentBase64` are no longer unconditionally required on the
  upload tools' published schemas — the constraint moved into cross-field rules
  (`fileName` is required only with `contentBase64`). Existing base64 calls are
  unaffected (#105).

### Fixed

- Refreshed the `overrides` floors for `hono` (`^4.12.34`), `fast-uri`
  (`^3.1.5`) and `ip-address` (new, `^10.3.1`). Three advisory ranges had grown
  past the previous pins, reddening `npm audit --audit-level=moderate
  --omit=dev` on an untouched `main` and on every open pull request. `ip-address`
  had no pin at all, which is why it drifted into range while the pinned
  packages re-resolved themselves (#110).

### Dependencies

- `@modelcontextprotocol/sdk` 1.29.0 → 1.30.0, plus `axios`, `globals` and
  `typescript-eslint` within the minor-and-patch group (#109).

## [5.0.0] — 2026-07-27

### Removed

- **BREAKING** — `lexware_upload_file` and `lexware_upload_voucher_file` no
  longer accept `contentType: ""`. Up to 4.2.0 an empty string reached the
  `contentType || 'application/pdf'` fallback and uploaded as a PDF; it is now
  rejected at the MCP input boundary. The constraint is a `pattern` on the
  published input schema, so a client that pre-validates against `tools/list`
  will refuse to send the call rather than have it fail server-side. **Omitting
  the field is unchanged and still defaults to `application/pdf`** — pass no
  `contentType` instead of an empty one. This is the only breaking change in
  5.0.0 (#88).

### Changed

- `contentType` on both upload tools is now validated at the MCP input boundary
  rather than only at the service-layer sink, so a malformed value is refused
  before any request is built and the constraint is discoverable in the
  published input schema. The two layers share one grammar — the exported
  `MIME_TYPE_RE` in `src/schemas/common.ts`, used by the boundary's
  `MimeTypeSchema` and by the service-layer guard directly — so they can no
  longer drift apart. That grammar has always rejected `''`; the fallback
  simply intercepted it first, which is what makes this a breaking change
  (see Removed) (#88).
- Dependabot no longer opens `typescript` semver-major pull requests. The
  installed `typescript-eslint` declares a `typescript` peer range that
  excludes `^7`, so a TypeScript 7 bump fails `npm ci` with `ERESOLVE` before
  the build or tests can run. Tracked in #95, whose first instruction is to
  delete the ignore rule once a `typescript-eslint` release admits `^7` (#96).

### Fixed

- Corrected the README's rate-limiting note, which claimed file uploads were
  excluded from the automatic 429 retry. They are not: since the multipart
  body became a native `FormData`, it is rebuilt fresh on every attempt and
  replays safely. Locked in by a real-socket regression test that drives the
  actual axios HTTP adapter: each attempt's file part is compared byte-exactly
  against the source bytes, and the two attempts' parsed multipart structures
  must be equal. Raw request-body equality is deliberately not asserted — axios
  mints a fresh multipart boundary per attempt, so the bodies legitimately
  differ byte-for-byte (#89).

## [4.2.0] — 2026-07-27

### Security

- Refreshed the npm `overrides` pins that had rotted into live advisory ranges,
  restoring the `npm audit --audit-level=moderate --omit=dev` CI gate: `fast-uri`
  `^3.1.2` → `^3.1.4` (GHSA-v2hh-gcrm-f6hx, high), `hono` `^4.12.25` → `^4.12.27`,
  `brace-expansion` `^5.0.6` → `^5.0.8` (GHSA-mh99-v99m-4gvg, high), plus new
  overrides for `@hono/node-server` `^2.0.10` (GHSA-frvp-7c67-39w9,
  GHSA-9mqv-5hh9-4cgg) and `body-parser` `^2.3.0` (GHSA-v422-hmwv-36x6). No code
  changed — later advisories extended the ranges the existing pins resolved into
  (#80).
- `lexware_upload_file` and `lexware_upload_voucher_file` now reject a malformed
  `contentType` instead of passing it into the multipart body. Previously a value
  containing CR/LF was concatenated verbatim into the part headers (`form-data`
  escapes the field name and filename but not the content type) (#67).
- `wrapLexwareError` is now fail-closed and scrubs request/response bodies. It
  additionally removes `config.data`, `config.params` and the query string of
  `config.url`, drops `response.data`, and returns a status-only message when full
  redaction cannot be guaranteed, so a logger walking the chained cause cannot
  surface submitted PII (#75).

### Added

- A git-aware release-drift guard (`scripts/check-release-drift.mjs` +
  `.github/workflows/release-drift.yml`) that fails when shippable paths have
  changed since the last release tag without a version bump, and warns when a
  version was bumped but never released (#74).
- A `tools/list` round-trip test locking `required[]` arrays and `.describe()`
  propagation, guarding the Zod-4 `optin` regression class (#69).

### Fixed

- `Content-Disposition` filenames are no longer truncated at the first space.
  `filename="Rechnung RE-2026 001.pdf"` previously yielded `Rechnung`. The parser
  now handles the quoted form with spaces, RFC 5987/8187 `filename*` (with
  `filename*` taking precedence per RFC 6266), rejects undecodable byte sequences
  rather than emitting replacement characters, and reduces the result to a
  sanitized basename (#63).
- Uploads use Node's global `FormData`/`Blob` instead of the `form-data` package,
  so an upload body is replayable and a 429 upload is now retried rather than
  rejected outright (#74).

### Changed

- Test files are no longer compiled into `dist/` or shipped to npm consumers. The
  published tarball drops from 214 files to 109; type-checking of tests is
  retained via a full-project `tsc --noEmit` in `build` (#86).
- Deduplicated the eight identical download handlers behind a shared
  `downloadFileResult()`, replaced six copies of the fatal-catch boot line with
  `runServer()`, and made the per-entry tool counts in `smoke.test.ts` consume the
  same registrar arrays the binaries do, so the count test is a real drift guard
  (#69).

### Removed

- 20 unreferenced modules under `src/types/` plus the unused `LexwarePagedResponse`
  and `LexwareCreationResponse` exports, and the dead `DEFAULT_PAGE_SIZE` constant
  (`MAX_PAGE_SIZE` now backs the pagination schema) (#69).

## [4.1.0] — 2026-07-18

### Added

- `lexware_deeplink_contact` now also returns a `deeplink` key, uniform with the
  ten other deeplink tools. The original `url` key is retained as a deprecated
  backward-compat alias equal to `deeplink` and will be removed in the next major
  (#66).
- Documentation for the optional `LEXWARE_WEBHOOK_PUBLIC_KEY` environment variable
  (a PEM public key overriding the auto-fetched webhook-signature key used by
  `lexware_verify_webhook_signature`) in the README and `.env.example` (#68).

### Changed

- Removed the undocumented `archived` (contacts) and `voucherStatus` (vouchers)
  query filters that the Lexware API ignores; status filtering remains available
  via `lexware_list_voucherlist`. The non-strict schemas strip the keys, so a call
  still passing them returns identical results (#65).

### Fixed

- `lexware_deeplink_down_payment_invoice` now builds the `permalink/invoices/edit/{id}`
  route — down-payment invoices reuse the invoices permalink per Lexware docs —
  replacing the dead `permalink/down-payment-invoices/…` path that never resolved
  (#64).

## [4.0.0] — 2026-07-17

### Removed

- **BREAKING:** `lexware_create_dunning`. It `POST`ed `/dunnings` with no
  `precedingSalesVoucherId` query parameter, which the Lexware API requires for
  every dunning, so the call could never succeed (#60). Migration: use
  `lexware_pursue_dunning` (`POST /dunnings?precedingSalesVoucherId={id}`), the
  only documented way to create a dunning. The full server now exposes 66 tools
  (was 67); `lexware-mcp-sales` exposes 32 (was 33).

### Fixed

- `lexware_upload_file` now sends the mandatory `type=voucher` multipart form
  field required by `POST /v1/files`, fixing an HTTP 400 on every standalone
  file upload (#58). The voucher-attachment path (`POST /vouchers/{id}/files`)
  is unchanged — that endpoint takes no `type` field.
- The 429 retry interceptor no longer replays a one-shot `form-data` upload
  stream. A drained multipart body re-piped on retry emitted nothing and never
  ended, hanging the request until the request timeout and surfacing a
  misleading `Network error: timeout` that masked the real rate-limit response;
  uploads hit by a 429 now reject immediately with the correctly formatted
  `Lexware API [429]` error (#62). Non-stream (JSON) request bodies retry as
  before.
- `lexware_list_voucherlist` now defaults `voucherType` and `voucherStatus` to
  the `"any"` wildcard instead of omitting them. Both filters are mandatory on
  the Lexware API and the service layer strips omitted keys before sending, so a
  parameterless call previously returned HTTP 400 (#61).
- Parse the `Retry-After` header correctly in the 429 retry backoff (#54,
  previously merged but never released). The delay was computed as
  `parseInt(retryAfter, 10) * 1000`, which yields `NaN` for the RFC 7231
  HTTP-date form (only delta-seconds parse); `setTimeout(NaN)` fires
  immediately, collapsing the backoff into a tight retry loop against an
  already rate-limited API. A new `parseRetryAfterMs` accepts both permitted
  forms — delta-seconds and a strict IMF-fixdate validated by an exact
  `Date.UTC` round-trip — and every computed delay is clamped to `setTimeout`'s
  32-bit ceiling so an oversized value can no longer wrap and fire immediately.

## [3.2.1] — 2026-06-20

### Security

- Redact the bearer token (`LEXWARE_API_TOKEN`) from rethrown axios error cause
  chains (defense-in-depth, #51). API errors are wrapped as
  `new Error(msg, { cause: err })`; the chained `AxiosError` previously retained
  the token in `config.headers.Authorization` and Node's raw `request._header`
  block, so a logger walking the cause via `util.inspect(err, { depth: null })`
  or `AxiosError.toJSON()` could surface it. A central `wrapLexwareError` now
  sanitizes the error in place — scrubbing `Authorization`/`proxy-authorization`/
  `cookie` headers (case-insensitively) on both `config` refs, and dropping
  `config.auth`/`proxy.auth`, the `request`/`response.request` objects, and any
  object `cause` — and every axios call site (`lexwareRequest`, `lexwareUpload`,
  `lexwareDownload`) routes through it. `lexwareRequest` messages are unchanged;
  `lexwareUpload`/`lexwareDownload` (previously unwrapped) now surface formatted
  `Lexware API …` errors instead of the raw `AxiosError`. Locked with a
  regression test asserting no token survives `util.inspect(depth:null)` or
  `toJSON()`.

## [3.2.0] — 2026-06-20

### Added

- e-invoice (XRechnung) XML download for the three voucher download tools whose
  Lexware endpoints support it — `lexware_download_invoice_file`,
  `lexware_download_credit_note_file`, and
  `lexware_download_down_payment_invoice_file`. Each gains an optional `format`
  parameter (`pdf` default, or `xml`) that threads the matching `Accept` header
  through `lexwareDownload`. The default path is byte-for-byte unchanged (still
  PDF, still the per-tool `<resource>.pdf` fallback name); the fallback filename
  only swaps to `.xml` when the API actually returns an XML content type. The
  remaining voucher download tools (quotations, order confirmations, delivery
  notes, dunnings) and the generic `lexware_download_file` tool stay PDF-only —
  the Lexware API documents those endpoints as PDF-only and rejects `xml` with
  `406 Not Acceptable`, so no `format` parameter is exposed there.
- Three deeplink tools for parity with the existing permalink tools:
  `lexware_deeplink_voucher` (`/permalink/vouchers/edit/{id}`),
  `lexware_deeplink_recurring_template`
  (`/permalink/recurring-templates/edit/{id}`), and `lexware_deeplink_file`.
  The file deeplink is idless by design — per the Lexware docs it opens the
  bookkeeping inbox of newly-uploaded files (`/permalink/files/view`), not a
  per-file link.
- Tool count: 64 → 67 (entry-bookkeeping 7 → 8, entry-system 10 → 12).

## [3.1.1] — 2026-06-20

### Security

- Bump the `hono` override to `^4.12.25` and the `form-data` dependency to
  `^4.0.6` to clear two HIGH advisories that started failing the
  `npm audit --audit-level=moderate --omit=dev` CI gate: `form-data` CRLF
  injection via unescaped multipart field/file names (GHSA-hmw2-7cc7-3qxx)
  and the `hono` `serve-static` path traversal et al. (`hono <= 4.12.24`).
  Dependency-only change; no runtime or API behaviour changes.

## [3.1.0] — 2026-06-13

### Added

- Read-only API-reference MCP Resource `reference://lexware/api`
  (`text/markdown`) exposing a concise Lexware Office API quick-reference
  so clients can pull it without a tool call. Registered on the main
  binary and all five split entry points (#45).

## [3.0.1] — 2026-06-13

### Changed

- Bumped the `minor-and-patch` dependency group in the lockfile
  (6 updates) via Dependabot (#43).

### Fixed

- Deeplink/permalink tools now use the Lexware Office web app domain
  `https://app.lexware.de` instead of the API-root-style `.io` domain.
  This fixes generated links for contacts, invoices, quotations, credit
  notes, delivery notes, order confirmations, down payment invoices, and
  dunnings (#39).

### Security

- Pinned the `qs` override to `^6.15.2` to clear the npm-audit
  denial-of-service advisory
  ([GHSA-q8mj-m7cp-5q26](https://github.com/advisories/GHSA-q8mj-m7cp-5q26))
  pulled in transitively via `qs` (#42). `npm audit --omit=dev` reports
  0 vulnerabilities again.

## [3.0.0] — 2026-05-20

### Added

- Per-tool axios-mock test coverage for contacts, articles,
  vouchers, payments, sales follow-up resources, platform
  resources, and reference/misc resources (PRs #30, #31, #32,
  #34, #35). Tests live under `src/tests/tools/<domain>.test.ts`
  and exercise path/method/body/version shape against a mocked
  axios client.

### Removed

- `lexware_finalize_invoice` tool. It called an undocumented
  `POST /invoices/{id}/actions/finalize` endpoint that returns
  HTTP 404 on the current Lexware Office API. Per the official
  docs ("The status of an invoice cannot be changed via the
  api"), no per-id finalize action exists. Total tool count
  drops from 66 to 65.
- `lexware_pursue_quotation` tool. Quotations are the start of
  the Lexware sales-voucher document chain — there is no
  preceding voucher to pursue from, and the Lexware API documents
  no `Pursue to a Quotation` endpoint. The prior implementation
  hit `POST /quotations/{id}/actions/pursue` which returns HTTP
  404 on the live API. Total tool count drops from 65 to 64.

### Changed

- `lexware_create_invoice` gains an optional `finalize` boolean
  parameter. When true, the invoice is created in finalized
  status ("open") via the documented
  `POST /invoices?finalize=true` query parameter — this is the
  only documented way to obtain a finalized invoice through the
  API.
- **BREAKING**: `lexware_pursue_credit_note`,
  `lexware_pursue_delivery_note`,
  `lexware_pursue_order_confirmation`, and
  `lexware_pursue_dunning` were rewired to the documented
  `POST /<resource>?precedingSalesVoucherId={id}` Lexware
  endpoints. The prior implementations hit undocumented
  `POST /<resource>/{id}/actions/pursue` paths that return HTTP
  404 on the live API. The input schema changed from
  `{ id, version }` to `{ precedingSalesVoucherId, body }`
  (plus an optional `finalize` boolean on `pursue_credit_note`,
  which is the only sibling whose docs document `[&finalize=true]`
  on the pursue endpoint). Callers using the old `{ id, version }`
  shape will fail input validation.

## [2.0.1] — 2026-05-06

### Security

- Bumped transitive dependencies in the lockfile to clear the
  `ip-address` XSS advisory ([GHSA-v2v4-37r5-5v8g](https://github.com/advisories/GHSA-v2v4-37r5-5v8g)):
  `express-rate-limit` 8.3.1 → 8.5.1 and `ip-address` 10.1.0 → 10.2.0,
  both pulled in transitively via `@modelcontextprotocol/sdk`'s HTTP
  stack. `package.json` ranges unchanged. The vulnerable code paths
  (`express-rate-limit`, HTTP transport) are not exercised by this
  server — it uses `StdioServerTransport` only — so the XSS is not
  reachable in the running app; the bump is `npm audit` gate hygiene.

### Changed

- First release cut against the cross-ported publish pipeline (npm
  Trusted Publishing + provenance, no `NPM_TOKEN` secret). Required
  the `registry-url`, npm-version, and binding fixes that landed in
  `2.0.0` plus the cross-port commit on `main`.

## [2.0.0] — 2026-05-04

### Changed

- **License updated to [FSL-1.1-MIT](LICENSE).** Versions `1.1.0` and
  earlier remain under their original MIT license. (The license change
  is what makes this a semver-major bump; the rest of the entries below
  would be minor/patch on their own.)
- **Dependencies:** bumped `zod` to `^4.4.0`, `typescript` to `^6.0.0`,
  `vitest` to `^4.1.0`, `actions/checkout` to `v6`, `actions/setup-node`
  to `v6`. Migrated 12 sites of `z.record(z.unknown())` to
  `z.record(z.string(), z.unknown())` per zod 4's two-arg signature
  requirement (key type narrowed from "anything" to `string`; net effect
  on input validation is neutral-to-stricter).
- **Releasing:** GitHub Releases now auto-publish to npm with provenance
  (`--provenance --access public`) before pushing to the MCP Registry.
  The workflow installs `mcp-publisher` early and smoke-tests it before
  the irreversible `npm publish` so a broken publisher binary fails
  fast. Skips `npm publish` cleanly if the version is already on npm
  (cutover/recovery guard). Requires `NPM_TOKEN` repo secret as a
  granular access token (classic legacy tokens fail silently with
  `--provenance` per npm's 2024 enforcement).
- **Dependabot:** added `ignore` rule for `@types/node` major bumps so
  type definitions stay aligned with `engines.node >= 20`.

### Added

- **ESLint 9 flat config** (`eslint.config.mjs`) with
  `tseslint.configs.recommended` + `globals.node`. New `npm run lint`
  script, plus a Lint step in `test.yml` that runs before the version
  sync and audit gates.

## [1.1.0] — 2026-05-04

### Added

- New tool `lexware_verify_webhook_signature`: verifies the
  `X-Lxo-Signature` header (RSA-SHA512, base64) against the raw webhook
  body using Node's `crypto`. Public key is fetched once from
  `developers.lexware.io` and cached for the process; set
  `LEXWARE_WEBHOOK_PUBLIC_KEY` (PEM) to override.
- `eventType` description on `lexware_create_event_subscription` now
  enumerates the documented event types from the Lexware docs.

### Fixed

- `lexware_deeplink_contact` now produces
  `https://app.lexware.de/permalink/contacts/view/<id>` (Lexware docs
  document `view/` for contacts; `edit/` was a dangling permalink).

### Changed

- Tool count: 65 → 66 in the full server, 9 → 10 in
  `lexware-mcp-system`.

## [1.0.2] — 2026-05-04

### Security

- Bumped `axios` from `^1.7.0` to `^1.16.0`, resolving two moderate
  advisories: `GHSA-3p68-rc4w-qgx5` (NO_PROXY hostname normalization → SSRF)
  and `GHSA-fvcv-3m26-pcqx` (cloud metadata exfiltration via header injection).
- Bumped `@modelcontextprotocol/sdk` from `^1.27.0` to `^1.29.0`.
- `npm audit --audit-level=moderate --omit=dev` now reports 0 vulnerabilities.

### Added

- `.github/dependabot.yml` for weekly npm + GitHub Actions updates.
- `engines.node >= 20` in `package.json`.
- `scripts/check-versions.mjs` enforces `package.json#version`
  matches `server.json#/packages[0].version` (hard fail) and warns on
  registry-version regressions; wired into `test.yml`,
  `publish-registry.yml`, and the `prepublishOnly` hook.
- `SECURITY.md` with a vulnerability disclosure path.
- CHANGELOG.md (this file).

### Changed

- CI matrix expanded to Node 20 and 22.
- CI now caches the npm download cache and runs `npm audit`.

## [1.0.1] — 2026-03-12

### Added

- Logo and icon metadata in `server.json` for directory listings.
- `stdio` transport entry in `server.json` for the MCP Registry.

### Fixed

- Registry publish: use the existing npm version in `packages[0]` while
  bumping only the registry-side `version` (root `1.0.1`, packages still
  `1.0.0`).

## [1.0.0] — 2026-03-12

### Added

- Initial release.
- 65 MCP tools across 20 modules: invoices, credit notes, quotations, order
  confirmations, delivery notes, down-payment invoices, dunnings,
  voucherlist, contacts, articles, vouchers, payments, countries, payment
  conditions, posting categories, profile, print layouts, event
  subscriptions, files, recurring templates.
- Five split entry points (`lexware-mcp-sales`, `lexware-mcp-contacts`,
  `lexware-mcp-bookkeeping`, `lexware-mcp-reference`, `lexware-mcp-system`)
  for context-size optimization.
- Bearer-token authentication via `LEXWARE_API_TOKEN`.
- Rate-limit handling with exponential backoff.
- Dual error-format handling (standard `{ message, status }` and legacy
  `{ IssueList }`).
- GitHub Actions test workflow.
- MCP Registry publishing via `mcp-publisher` GitHub OIDC.

[5.5.2]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.5.2
[5.5.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.5.1
[5.5.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.5.0
[5.4.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.4.1
[5.4.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.4.0
[5.3.3]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.3.3
[5.3.2]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.3.2
[5.3.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.3.1
[5.3.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.3.0
[5.2.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.2.0
[5.1.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.1.0
[5.0.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v5.0.0
[4.2.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v4.2.0
[4.1.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v4.1.0
[4.0.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v4.0.0
[3.2.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v3.2.1
[3.2.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v3.2.0
[3.1.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v3.1.1
[3.1.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v3.1.0
[3.0.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v3.0.1
[3.0.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v3.0.0
[2.0.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v2.0.1
[2.0.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v2.0.0
[1.1.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v1.1.0
[1.0.2]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v1.0.2
[1.0.1]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v1.0.1
[1.0.0]: https://github.com/lazyants/lexware-mcp-server/releases/tag/v1.0.0
