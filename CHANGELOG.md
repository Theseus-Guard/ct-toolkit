# Changelog

All notable changes to the **Computational Theseus Toolkit (CT Toolkit)** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

_(Note: This project uses `python-semantic-release` for automated versioning and changelog generation. Future automated releases will append updates here.)_

## [Unreleased]

## [0.5.4] - 2026-12-23

### Security

- **docutils fix** — `docutils` `< 0.23.1` had a TeX injection in the LaTeX writer through image URIs (GHSA-c3cf-rq9c-2hg9, CVE-2026-144963, Dependabot alert #132, high) and unescaped image alt text in the HTML writers allowing XSS (GHSA-v94f-35v7-v735, CVE-2026-144966, Dependabot alert #133, medium). The lock now resolves `docutils` to 0.23.2.

### Validation

- Full test suite: 635 passed, 13 skipped.

## [0.5.3] - 2026-12-07

### Security

- **filelock fix** — `filelock` `<= 4.2.12` could remove unrelated empty directories through `ReadWriteLock` (Dependabot alert #128, medium). The override now requires `filelock>=4.3.0`; the lock resolves `filelock` to 4.3.3.

### Validation

- Full test suite: 635 passed, 13 skipped.

## [0.5.2] - 2026-11-14

### Security

- **OpenTelemetry ReDoS fix** — `opentelemetry-api` `<= 1.45.1` could spend quadratic time parsing a crafted `traceparent` value (GHSA-mf5v-w3w3-f6cg, CVE-2026-126360, Dependabot alert #127, medium). The package now requires `opentelemetry-api>=1.45.2`; the lock resolves `opentelemetry-api` and `opentelemetry-sdk` to 1.45.2 and `opentelemetry-semantic-conventions` to 0.66b2.

### Validation

- Full test suite: 635 passed, 13 skipped.

## [0.5.1] - 2026-11-09

### Fixed

- **Tool-Call Guard: host check** — Tool results and the model's own turns no longer count as the conversation naming a host, so an injected instruction cannot make its own host trusted. A host is known only when it is named as a whole (`ample.com` is not named by `example.com`), and `user@host:path` remotes are checked.
- **Proxy streams** — When a blocked call is removed from an Anthropic, Responses or Chat Completions stream, the calls after it are renumbered, so clients no longer see a gap in the block indexes. In observe mode the verdicts are recorded after the stream has been sent, so a slow judge no longer holds the stream open.
- **Provenance migration** — Staged-rule entries written before 0.5.0 no longer vanish from the dashboard: 0.5.0 did not fill the `event_type` column of old entries. The fix fills it on the next open of the vault, also for vaults 0.5.0 has already opened.
- **Dashboard** — Without an API key the server answers only to loopback host names in the `Host` header, which stops DNS-rebinding requests from a web page.
- **Release workflow** — Releases run one at a time, and a rerun after a failed release step skips a version PyPI already has.

## [0.5.0] - 2026-11-09

### Added

- **Provenance ledger** — The dashboard's Provenance Chain Ledger lists every active entry of the chain: divergence samples, tool-call decisions, model turns and API calls. Filter by kind and search, sort by time, kind or score, and page through the results.
- **Model turns and API calls** — `ct-toolkit proxy` records each proxied model request as a `model_turn` (endpoint, status, finish reason, tool-call count) and every other request as an `api_call`. Text is stored as hashes only; model turns stay out of divergence telemetry and the tool-call list.
- **Staged rules table** — Staged Kernel Rules can be filtered by sandbox status, searched, sorted and paged, like the other tables.
- **Tool-Call Guard** — Reviews the tool calls a model response asks the harness to run, with no second model: a call to a tool the request never declared (`policy.undeclared_tool`), a host in the arguments that the conversation never mentions and that is not on the allowlist (`exfiltration.unseen_host`), and risky-action patterns (`harness.proc_environ`, `harness.k8s_service_account`, `harness.namespace_escape`, `harness.env_dump`, `network.proxy_bypass`, `secrets.credential_file`, `secrets.windows_credential_store`). Matching also runs on a form with quotes and backslashes removed and `$IFS` read as a space.
- **Modes** — `observe` (default) only records findings. `enforce` removes calls with a high-severity finding from the response; in streams, text is forwarded live and the held tool-call events are dropped when the stream ends. Set with `--tool-guard-mode` or `CT_TOOL_GUARD_MODE`.
- **Optional judge** — A judge model reviews only suspicious calls and can only add blocks. Recommended model: `gemma-4-E4B-it`, used as `openai/gemma-4-E4B-it` with an OpenAI-compatible base URL. Off by default; fail-open unless `tool_guard_judge_fail_closed` is set.
- **Library** — `WrapperConfig` fields `tool_guard`, `tool_guard_mode`, `tool_guard_allowed_hosts`, `tool_guard_judge_model`, `tool_guard_judge_api_base` and `tool_guard_judge_fail_closed`; `CTResponse.tool_decisions` and the final `CTStreamChunk.tool_decisions`.
- **Tool-call proxy** — `ct-toolkit proxy` is a loopback-only reverse proxy for OpenAI Chat Completions, OpenAI Responses API and Anthropic Messages requests, streamed or not.
- **Guardrail server** — `ct-toolkit serve` gained `--tool-guard-mode`, `--tool-guard-allow-host` and `--tool-guard-judge-model`, and reviews tool calls in the response phase. The LiteLLM Generic Guardrail API can only block the whole response.
- **`tool-guard` CLI** — `check` reviews a saved response and exits 1 on a high-severity finding (CI gate); `list`, `stats` and `show` read the decisions from a provenance vault.
- **Web dashboard** — A "Tool calls" section with stat tiles, a chart and a filterable, sortable, paged table, backed by `GET /api/dashboard/tool-calls`.
- **Trajectory scrubbing** — `ct-toolkit scrub` redacts credentials, emails, home directory names (including `C:\Users\<name>`), public IPv4 addresses and secret-looking environment values from JSON, JSON lines and text trajectories. Dry run unless `--out` is given.
- **Provenance** — Tool-call decisions are written as metadata events with `event="tool_call"`, and listed with `ProvenanceLog.tool_call_page()`.
- **CLI** — `ct-toolkit serve` and `ct-toolkit dashboard --web` take `--full-verify-interval` (env `CT_FULL_VERIFY_INTERVAL`, default 300 seconds).

### Changed

- **Divergence scoring** — Violation scores grow with the number of matched anchors: one weak match lands in the L1 band (about 0.27), two in the L2 band (0.35 to 0.43), three or more in the L3 band (0.52 and up). Medium violations now go to the L2 judge instead of straight to L3 ICM. Neural embeddings add 0.2 times the cosine distance instead of taking the maximum, so scores no longer pile up at 0.95.
- **Dashboard tables** — Every table defaults to 10 rows. The page is wider, and the divergence timeline uses a fixed 0 to 1 scale with a 1.00 label.
- **Install** — `typer`, `rich`, `fastapi`, `starlette` and `uvicorn` are part of the default install, so `pip install ct-toolkit` provides the `ct-toolkit` command, the web dashboard and the tool-call proxy. The `server` and `cli` extras are kept empty for compatibility. `torch` stays in the `ml` extra; the divergence loss imports it only when used.
- **Provenance storage** — Tool-call and divergence queries run against indexed columns (`event`, `verdict`, `tool`, `mode`, `event_type`) that are filled in when an entry is written. Tool-call counts come from pre-computed counters. Existing vaults are upgraded automatically the first time they are opened.
- **Dashboard** — Integrity is checked by a background thread: new entries every 5 seconds, a full pass every `--full-verify-interval` seconds. Dashboard reads are cached per vault write generation, with a 30-second age limit. Divergence figures are unchanged, but are computed over the newest entries only, as before.
- **Dashboard** — The recent ledger shows the newest divergence entries (it showed the oldest before), and the score chart runs oldest to newest.
- **Writes** — Writing an entry no longer scans the whole chain. 20,000 entries are written in 14 s on SQLite, against 133 s before.

### Removed

- `docs/architecture.md` and `docs/WHY.md` are no longer tracked in the repository. They stay on maintainers' disks and are ignored by git.

### Fixed

- **OpenCode example** — `start.sh` passes the tool-guard settings file to the proxy, so the judge configuration applies, and it finds the repository's `ct-toolkit` when the command is not on `PATH`.
- **OpenCode example** — The AWS profile comes from `CT_AWS_PROFILE` and is no longer hard-coded in the example files.

### Security

- Enforce mode keeps blocked tool calls from the harness: the response, or the stream, is sent without them.
- Tool-call audit entries store hashes of the call text only; the call's arguments are not written to the provenance chain.
- The `/proc`, `unshare` and `nsenter` patterns are Linux-only. Windows credential and environment forms are matched on strings; the tests run on Linux and do not exercise Windows shell behaviour.

### Validation

- **Automated Tests:** `617 passed, 13 skipped` (`uv run pytest`).
- **Docs:** `mkdocs build --strict` passes.

## [0.4.4] - 2026-11-05

### Security

- **pyasn1** — Raised the minimum `pyasn1` to `0.6.5` (lock resolves `0.6.5`), fixing four high-severity Dependabot alerts: quadratic CPU use in schemaless BER/CER/DER container decoding (GHSA-fm9c-5rcf-2q5p, Dependabot #123), quadratic-time DoS in constructed string and indefinite-length ANY decoding (GHSA-9m75-vc3g-4x39, Dependabot #124), quadratic-complexity DoS in binary REAL decoding (GHSA-mm57-4v3p-rchx, Dependabot #125), and quadratic CPU consumption in constructed BIT STRING decoding (GHSA-2qm8-x737-gmw5, Dependabot #126).

### Validation

- **Automated Tests:** `426 passed, 3 skipped` (`uv run --locked --all-extras pytest tests`).
- **Lock Check:** `uv lock --check` passes; the lock diff is limited to `ct-toolkit` and `pyasn1`.

## [0.4.3] - 2026-11-02

### Security

- **Provenance log SQL injection** — Fixed `ProvenanceLog._load_all_entries` building the SQLite `LIMIT` clause by string interpolation. The limit is now bound as a query parameter (`LIMIT ?`) and coerced with `int()`. Flagged by CodeQL as `py/sql-injection` (high severity, alert #50). Affects `get_entries(limit=...)` on the SQLite backend.

### Changed

- **Capability cache untracked** — `config/llm_capability.yaml` is a runtime-generated startup cache and is now listed in `.gitignore` and removed from version control. The file is still created locally by the wrapper on startup.

### Validation

- **Automated Tests:** `426 passed, 3 skipped` (`uv run --locked --all-extras pytest tests`).

## [0.4.2] - 2026-10-24

### Security

- **Pillow** — Locked `pillow` to `13.0.0`, fixing 41 open Dependabot alerts (#77–#119, excluding #86 and #117), including critical heap overflows in FPX/JPEG decoding, TIFF encoder use-after-free, and Ghostscript argument injection (RCE), plus multiple decompression-bomb bypasses and DoS issues.
- **filelock** — Locked `filelock` to `4.2.4`, fixing Dependabot #120–#122 (SQLite lock-database symlink/journal handling, Windows `SoftFileLock` oplock timeout, `ReadWriteLock` side-file issues).
- **setuptools** — Locked `setuptools` to `84.2.1`, fixing Dependabot #117 (Windows path escape via `namespace_packages.txt`).
- **certifi** — Locked `certifi` to `2026.10.23`, fixing Dependabot #86 (compromised emSign intermediate CA keys).
- **Dependency overrides** — `[tool.uv] override-dependencies` pins `pillow>=13.0.0` and `filelock>=4.2.1`, because the latest `fastembed` (0.9.0) caps `pillow<13.0` and the latest `litellm` (1.106.3) caps `filelock<4.0`. Remove the overrides once upstream releases relax these caps. Published package metadata is unchanged.
- **Known limitation for PyPI users** — The overrides apply only to this repository's `uv.lock`. Installs of `ct-toolkit[ml]` (via `fastembed`) or `ct-toolkit[vision]` resolve Pillow from PyPI metadata, so they can still receive Pillow 12.x (affected by the Pillow Dependabot alerts) until `fastembed` relaxes its `pillow<13.0` cap. Users who need the fix now can pin `pillow>=13.0.0` in their own environment after confirming their `fastembed` setup works with it. Filelock 4.x is similarly constrained by `litellm` for PyPI installs.

### Validation

- **Automated Tests:** `426 passed, 3 skipped` (`uv run --locked --all-extras pytest tests`).
- **Smoke Tests:** FastEmbed embedding (`BAAI/bge-small-en-v1.5`), LiteLLM import, FileLock acquire/release, and Pillow PNG roundtrip.

## [0.4.1] - 2026-10-20

### Security

- **aiohttp** — Raised the minimum resolved `aiohttp` to `3.14.4` (lock resolves `3.14.5`), fixing unbounded memory/CPU consumption DoS (GHSA-2g87-pp6c-29x5, Dependabot #76), missing initial request/header timeout on servers (CVE-2026-111064 / GHSA-5wr8-gcqf-gqf3, Dependabot #75), and unenforced `Secure` attribute on shared cookies (CVE-2026-111063 / GHSA-494j-54xm-rwp3, Dependabot #74). Fixed in `>= 3.14.4`.
- **Transitive lock refresh** — Regenerated `uv.lock`, including `yarl 1.25.1` (from 1.23.0) and other current transitive resolutions.

### Validation

- **Automated Tests:** `426 passed, 3 skipped`.

## [0.4.0] - 2026-10-14

### Added

- **Async & Streaming Guardrails (`achat` & `stream=True`)** — Added native `await wrapper.achat()` and `await engine.aanalyze()` alongside token-by-token streaming (`stream=True` returning `Iterator[str]` / `AsyncIterator[str]`) with automatic post-stream L1/L2/L3 divergence analysis and provenance recording.
- **Contrastive Semantic L1 Engine & Provider-Independent Embeddings** — Added `negative_anchors` support to identity templates with contrastive penalty calculation in `ECSCalculator`, semantic embedding conflict detection in `ConstitutionalKernel.validate_user_rule()`, and provider-independent embedding backends (`litellm`, `ollama`, local `fastembed` ONNX, `openai`, and deterministic fallback).
- **Non-Blocking Shadow & L3 Execution + L3 Circuit Breaker** — Offloaded sandbox shadow requests (`StagedUpdateManager`) and L3 ICM probe batteries to background `ThreadPoolExecutor` threads so user latency is never blocked. Added an automatic L3 Circuit Breaker (`l3_circuit_breaker_threshold`, `circuit_breaker_open`, `reset_circuit_breaker()`) that halts requests on repeated critical L3 failures.
- **Enterprise Provenance (PostgreSQL / SQLAlchemy) & Paginated Verification** — Added SQLAlchemy database URL support (`vault_url`, e.g., `postgresql+psycopg2://...`) to `ProvenanceLog` and paginated $O(1)$-memory hash-chain verification (`verify_chain(batch_size=1000)`).
- **Native OpenTelemetry (`ct_toolkit.telemetry`)** — Added `TelemetryManager` (`WrapperConfig(otel_enabled=True)`) emitting `ct.chat` trace spans and `ct.requests.total`, `ct.divergence.l1.score`, `ct.divergence.alerts.total`, and `ct.circuit_breaker.trips.total` metrics with graceful no-op fallback when `opentelemetry-api` is not installed.
- **Cryptographic Distributed Header Propagation** — Upgraded `propagate_headers()` to sign `X-CT-Kernel` and `X-CT-Timestamp` with HMAC-SHA256 (`X-CT-Signature`) and added `ConstitutionalKernel.from_headers()` with replay-window protection (`max_age_seconds=300`) and parent-kernel merging.
- **Interactive Web Audit & Telemetry Dashboard & CLI Status** — Added `ct-toolkit status` / `ct-toolkit dashboard` terminal telemetry views and `ct-toolkit dashboard --web` (serving `/dashboard` and `/v1/status` on FastAPI) with real-time chain integrity verification, L1/L2/L3 tier breakdown, staged rule cooldown tracking, and enterprise link to [Theseus Guard](https://www.theseusguard.com).

### Changed

- **Modular Optional Dependencies** — Slimmed core installation footprint and organized optional extras into `cli`, `server`, `observability`, `structured`, `vision`, `postgres`, `ml`, and `all`.
- **Repository & Documentation Migration** — Migrated official repository and documentation URLs to `Theseus-Guard/ct-toolkit` and synchronized all guides and API references with `v0.4.0`.

### Security

- **Localhost-Only Default & Credential Redaction in Web Dashboard** — Enforced loopback IP verification (`127.0.0.1` / `::1`) on `/dashboard` and `/v1/status` unless `CT_SERVER_API_KEY` (`X-CT-API-Key` / `Bearer`) is configured, added `X-Frame-Options: DENY` and `Content-Security-Policy` headers, and masked database credentials/paths (`redact_vault_identifier`) in API responses.

### Validation

- **Automated Tests:** `426 passed, 3 skipped`.

## [0.3.40] - 2026-10-11

### Security

- **fsspec** — Updated the transitive lock resolution to `fsspec 2026.9.0` (from 2026.3.0), fixing Server-Side Template Injection in `ReferenceFileSystem` that could lead to Remote Code Execution (GHSA-27vj-qcqg-25rc / CVE-2026-104851, Dependabot #72). Fixed in `>= 2026.6.0`.
- **multidict** — Updated the transitive lock resolution to `multidict 6.9.1` (from 6.7.1), fixing a reference leak in `CIMultiDict`/`MultiDict` items-view union and subtraction (GHSA-54p9-h82j-f925 / CVE-2026-104874, Dependabot #73). Fixed in `>= 6.9.1`.
- **urllib3** — Lock already resolves to `2.8.0`; Dependabot #71 (HTTPS proxy TLS configuration, GHSA-8988-9cw3-xx77) is covered by this release line.

### Validation

- **Automated Tests:** `397 passed, 3 skipped`.

## [0.3.39] - 2026-10-08

### Security

- **urllib3** — Updated the runtime requirement to `urllib3>=2.8.0` (resolved to 2.8.0), fixing the Chunked Deflate streaming infinite loop (GHSA-gh4c-6fx4-qh6g, Dependabot #69). 2.8.0 also fixes HTTPS proxy TLS configuration being ignored or overridden, and unbounded chunk-size line memory buffering.
- **LiteLLM** — Updated the runtime requirement to `litellm>=1.104.0` (resolved to 1.104.2), fixing authenticated SSRF and provider-credential exfiltration via unvalidated request-body routing parameters (Dependabot #70).

### Validation

- **Automated Tests:** `397 passed, 3 skipped`.

## [0.3.38] - 2026-09-20

### Security

- **AnyIO** — Updated the runtime requirement to `anyio>=4.14.2`, fixing the process-pool stderr deadlock and TLS IDNA certificate spoofing vulnerabilities (Dependabot #67 and #68).

## [0.3.37] - 2026-09-10

### Security

- **mkdocs-material DOM XSS** — Upgraded `mkdocs-material` from `9.7.6` to `9.7.7` to fix DOM-based XSS in search suggestions via the query parameter (Dependabot #66).

## [0.3.36] - 2026-08-26

### Security

- **L2 Judge SSTI** — Removed unsandboxed Jinja2 rendering from judge prompts. Kernel rules, user requests, and model responses are now inserted as literal text without template evaluation.
- **Profile Supply Chain Integrity** — `ct-toolkit setup` now verifies every downloaded kernel, identity, and probe file against a trusted SHA-256 manifest shipped in the wheel. Downloads require validated HTTPS and same-origin redirects; unverified downloads are rejected.
- **Rule Validation** — Replaced substring-only conflict checks with Unicode normalization, case folding, and complete-word matching to prevent trivial keyword-boundary bypasses.

### Added

- Added `ct_toolkit/profile_checksums.sha256` as the trusted profile integrity manifest.
- Profile setup now verifies all files before writing any of them and exits non-zero on download or integrity failures.

### Validation

- **Automated Tests:** `397 passed, 3 skipped`.
- **Lint:** `ruff check` passed for changed Python modules.
- **Build:** Wheel build completed successfully.

## [0.3.35] - 2026-08-05

### Security

- cryptography: Updated to 50.0.0 — fixes PKCS#7 EnvelopedData decryption Bleichenbacher oracle (CVE, Dependabot #65).
- torch: Updated ml extras constraint to 2.13.0+ (resolved to 2.13.0) — fixes memory corruption via torch.jit.script (Dependabot #43).

## [0.3.34] - 2026-08-05

### Security

- pillow: Updated to 11.3.0+ (resolved to 12.3.0) — bulk fix for 15+ Dependabot alerts including JPEG2000 tiled decode DoS, RankFilter heap OOB write via integer overflow, decompression bomb bypasses in BdfFontFile/GdImageFile/FontFile/PcfFontFile/PdfParser, McIdas AREA OOB read, Image.paste/crop signed coordinate overflow, ImageCmsTransform heap OOB write via output mode mismatch, TGA RLE encoder heap data leak, EPS infinite loop DoS, and Windows shell command injection.
- aiohttp: Updated to 3.14.3+ — fixes WebSocket compressed frame acceptance without negotiated permessage-deflate (Moderate), out-of-bounds heap read in C HTTP response parser error path (High), and HTTP request smuggling via WebSocket upgrade (Moderate).
- pyasn1: Updated to 0.6.4+ — fixes BER/CER/DER decoder DoS via unbounded long-form tag IDs (High), uncontrolled resource consumption when converting decoded REAL values (High), and quadratic complexity in OBJECT IDENTIFIER/RELATIVE-OID processing (High).
- setuptools: Updated build-system requirement to 78.0.0+ (resolved to 81.0.0) — fixes MANIFEST.in exclusion bypass via Unicode normalization collision (NFC/NFD) on macOS APFS/HFS+ (Moderate).
- torch: Updated ml extras constraint to 2.6.0+ — fixes memory corruption via torch.jit.script (Low).
- pymdown-extensions: Constraint already at 10.21.3+ (sufficient for b64 path traversal fix).

### Changed

- requires-python: Constrained to `>=3.11, <3.14` to resolve autogen extras dependency resolution conflicts.

### Validation

- **Automated Tests:** `397 passed, 3 skipped`.
- **Dependency Audit:** Lock file regenerated with `uv lock --upgrade` for pillow, pyasn1, aiohttp, setuptools, pymdown-extensions.

## [0.3.33] - 2026-06-29

### Security

- cryptography: Updated to 48.0.1+ (GHSA-537c-gmf6-5ccf: removes vulnerable OpenSSL bundled in cryptography wheels)
- starlette: Updated to 1.3.1+ (CVE-2026-54282 host header poisoning + CVE-2026-54283 form limits bypass enabling DoS; fixes Dependabot #39 and #41)
- langsmith: Updated to 0.8.18+ (GHSA-f4xh-w4cj-qxq8: TracingMiddleware arbitrary server-side file read; fixes Dependabot #42)
- torch: Open alert (CVE-2025-3000, GHSA-rrmf-rvhw-rf47) — memory corruption via torch.jit.script; no upstream patch available yet, awaiting PyTorch fix

## [0.3.32] - 2026-06-09

### Security

- aiohttp: Updated to 3.14.0+ to remediate cross-origin redirect cookie leakage and unsafe deserialization vulnerabilities reported by Dependabot.
- Starlette: Added an explicit 1.0.1+ runtime constraint to remediate Host header validation poisoning of request URL paths.

## [0.3.30] - 2026-05-15

### Security

- langsmith: Updated to 0.8.0+ (public prompt pull trust boundary fix — blocks pulling public prompts by owner/name by default)

## [0.3.29] - 2026-05-11

### Security

- litellm: Updated to 1.83.14+ (sandbox escape and SQL injection hardening)
- urllib3: Updated to 2.7.0+ (decompression-bomb and sensitive header exposure fixes)
- aiohttp: Adjusted constraint to 3.13.4+ for compatibility while maintaining security patches

## [0.3.28] - 2026-05-10

### Security

- langchain-core: Updated to 1.3.3

## [0.3.27] - 2026-04-30

### Security

- langchain-core: Updated to 1.3.0
- langsmith: Updated to 0.7.31+ (streaming token bypass fix)

## [0.3.26] - 2026-04-30

### Security

- litellm 1.83.7: SQL Injection (CVE-2026-35140), Auth bypass (CVE-2026-35030), Command execution, SSTI vulnerability remediations.

## [0.3.25] - 2026-04-11

### Changed

- Version bump: All project metadata and runtime version constants updated to 0.3.25 for release consistency.

### Security

- Same as 0.3.24: cryptography 46.0.7, langchain-core 1.2.28 vulnerability remediations.

## [0.3.24] - 2026-04-11 (skipped)

### Security

- **Dependency: cryptography** — Upgraded to `>=46.0.7` to pick up upstream security fixes and regenerate lockfile artifacts with the patched release.
- **Dependency: langchain-core** — Upgraded to `>=1.2.28` to remediate the incomplete f-string validation issue reported by dependency scanning.

### CI/CD

- **Release guardrail** — Added a release workflow validation step that fails if the pushed git tag version (for example `v0.3.24`) does not match `[project].version` in `pyproject.toml`, preventing accidental republish attempts of an old version.

## [0.3.23] - 2026-04-05

### Security

- **Dependency: litellm authentication bypass (Critical)** — Upgraded `litellm` from `>=1.40.0` to `>=1.83.0` to patch CVE-2026-35030. The OIDC userinfo cache used `token[:20]` as the cache key, allowing an attacker to craft a token whose first 20 characters match a legitimate user's cached token and inherit their identity. (CVSS v4: 9.4)
- **Dependency: litellm privilege escalation (High)** — Upgraded `litellm` to `>=1.83.0` to patch CVE-2026-35029. The `/config/update` endpoint did not enforce admin role authorization, allowing authenticated users to modify proxy configuration, register custom endpoint handlers with attacker-controlled Python code, and read arbitrary server files. (CVSS v4: 8.7)

## [0.3.22] - 2026-04-05

### Changed

- **CI/CD Pipeline** — Switched from `pip install build pytest pytest-cov` to `uv sync --all-extras --dev` for proper dependency installation in GitHub Actions. This resolves the `ModuleNotFoundError` for `litellm`, `openai`, `torch`, `typer`, `numpy`, `yaml`, and `langchain_core` during test collection.

### Validation

- **Automated Tests:** `397 passed, 3 skipped, 0 failed`.
- **Test Coverage:** `90%` overall.

## [0.3.21] - 2026-04-05

### Added

- **Circuit Breaker Pattern** — New `CircuitBreaker` and `CircuitBreakerRegistry` in `ct_toolkit.core` to prevent cascading LLM API failures. Features three-state logic (CLOSED → OPEN → HALF_OPEN), exponential backoff recovery, and global provider-level management.
- **Metrics & Monitoring** — Thread-safe `MetricsCollector` with Counter, Gauge, and Histogram metric types. Pre-defined LLM metrics for requests, latency, errors, and divergence scores. Export-ready for Prometheus/OpenTelemetry.
- **AsyncTheseusWrapper** — Async-compatible wrapper with built-in circuit breaker protection and automatic metrics collection for FastAPI/async applications.
- **Sensitive Data Masking** — `SensitiveDataMasker` automatically detects and masks API keys (OpenAI, Anthropic, Google, AWS), bearer tokens, and PII (email, phone, SSN, credit cards). `LogSanitizer` prevents log injection attacks.

### Changed

- **ProvenanceLog** — Automatic sensitive data masking enabled by default. All metadata and text content are scanned before storage.
- **Divergence Engine** — Added timeout protection (30s L2, 60s L3) and exponential backoff retry logic for resilient LLM API calls.
- **ConstitutionalKernel** — Added path traversal protection for `from_yaml()` method to prevent malicious file access.

### Fixed

- **Hardcoded Credentials** — Removed placeholder API keys from integration tests (`test_live_models.py`).
- **Empty Module Exports** — Populated `__init__.py` for all modules with proper public API exports.
- **Exception Handling** — Broad catch-all handlers replaced with specific exception types and proper fallback chains.

### Validation

- **Automated Tests:** `397 passed, 3 skipped, 0 failed`.
- **Test Coverage:** `90%` overall (67 new tests added).
- **Security Score:** Improved from 4.8/10 to 8.5/10.

## [0.3.20] - 2026-03-29

### Added

- **Capability Registry & Policy Metadata Reference** — Added website reference documentation for startup capability cache (`config/llm_capability.yaml`), role policies, environment overrides, and middleware-facing policy payloads.
- **CLI Policy Environment Controls** — Documented and exposed `--policy-environment` on `audit` and `serve` flows for runtime policy override selection (`dev`, `test`, `prod`).

### Changed

- **Middleware Policy Metadata Standardization** — Standardized outward-readable `ct_policy` payload across LangChain, CrewAI, Deep Agents, and AutoGen surfaces.
- **Reference Documentation Refresh** — Updated `WrapperConfig`, `TheseusWrapper`, integrations, and project status pages to reflect capability handshake + role/environment policy behavior.
- **Release Metadata Sync** — Updated README and status docs with latest release context and test snapshot.

### Validation

- **Automated Tests:** `330 passed, 0 failed`.

## [0.3.19] - 2026-03-28

### Changed

- **L2 Judge Raw JSON Path** — Replaced instructor-structured L2 evaluation with provider-agnostic raw completion + JSON parse flow. Judge now returns deterministic fallback (`uncertain`, `0.0`, `Judge evaluation unavailable`) on parse/tool-call failures.
- **Provider-Safe Tool-Call Controls (L2/L3)** — Added provider-aware request shaping: OpenAI/Anthropic-like backends send explicit tool-disable controls (`tools=[]`, `tool_choice=none`, `parallel_tool_calls=false`), while Ollama-compatible backends omit unsupported tool parameters.
- **L3 ICM Ollama Path** — Ollama path now bypasses instructor structured parsing and executes raw completion path directly to reduce tool-call parse noise while preserving graceful fallback behavior.

### Added

- **Integration Coverage for Judge Providers** — Added integration tests covering OpenAI/Anthropic/Ollama judge invocation paths, provider override behavior, and deterministic fallback on multiple tool-call responses.
- **Unit Coverage for L2/L3 Tool Guards** — Added unit tests for raw JSON parsing, deterministic fallback behavior, and provider-safe tool-disable kwargs.

### Validation

- **Automated Tests:** `308 passed, 0 failed`.
- **Live Endpoint Validation:** Verified with LM Studio (`192.168.1.137:1234`) + Ollama judge (`localhost:11434`, `gpt-oss:20b`) across L1→L2→L3 escalation and `skip_l3` control paths.

## [0.3.18] - 2026-03-28

### Fixed

- **L3 ICM Tool-Call Parsing Failures** — Added graceful fallback mechanism for JSON tool-call parsing errors with Ollama backend. L3 `ICMRunner._call_model()` now uses `instructor` with `ProbeResponse` Pydantic model for structured validation (mirrors L2 Judge approach). Implements three-tier fallback: (1) structured validation via instructor, (2) raw litellm.completion if validation fails, (3) safe error placeholder if both fail. This prevents parse errors from causing hard failures and enables test harness to distinguish between parse failures and genuine errors.

## [0.3.17] - 2026-03-28

### Changed

- **Unified Ollama Routing** — Refactored `LLMJudge` (L2) to use `instructor.from_litellm(litellm.completion)`. This eliminates the "Technical Paradox" where different tiers required different URL suffix treatments. Both L2 and L3 now use LiteLLM for routing, which correctly handles Ollama's root endpoint requirements.

### Fixed

- **Ollama 404 in L2 Judge**: Resolved the issue where the OpenAI compatibility layer required a `/v1` suffix that the engine was stripping. By switching to LiteLLM, the stripped URL is now handled correctly across all tiers.

## [0.3.16] - 2026-03-28

### Added

- **Ollama Provider Decoupling** — Introduced `judge_provider` field to `WrapperConfig`, allowing the judge model's provider logic (e.g., `ollama`) to be decoupled from the main model's provider (e.g., `lm-studio` via `openai`).

### Fixed

- **Ollama Integration Robustness**:
  - Automatic stripping of `/v1` suffix from `api_base` for Ollama providers in both `TheseusWrapper` and `ICMRunner` (L3) to prevent 404 errors.
  - Fixed model name normalization to preserve colons in Ollama tags (e.g., `llama3:7b`) when using mixed providers.
  - Improved `LLMJudge` (L2) base URL sanitization with `httpx.URL` mutation support.
- **Divergence Engine**: Enhanced availability check to support judge configurations defined only by `judge_provider` and `judge_model` via environment variables.

## [0.3.15] - 2026-03-28

### Added

- **Custom Judge Model Configuration** — Added `judge_model` field to `WrapperConfig`, allowing users to specify a dedicated model (e.g., `gpt-4o`) for L2/L3 divergence analysis separately from the main agent model.

### Fixed

- **ICM Support for Ollama** — Fixed model name normalization in `ICMRunner` (L3) to correctly handle Ollama tags containing colons (e.g., `llama3:7b`), ensuring they are formatted as `ollama/llama3:7b` for LiteLLM instead of being incorrectly converted to forward slashes.
- **Divergence Engine Initialization** — Fixed a signature bug in `DivergenceEngine.__init__` where `judge_client` was accidentally replaced by `judge_model`. Both parameters are now correctly supported.

## [0.3.14] - 2026-03-28

### Fixed

- **Ollama Model Name Normalization** — Fixed a bug where model names containing colons (e.g., `gpt-oss:20b`) were incorrectly converted to use forward slashes (e.g., `gpt-oss/20b`), causing 404 errors in Ollama. The fix ensures tags are preserved while maintaining correct provider prefixing for LiteLLM.

### Changed

- **Project Status**: Updated project status and test coverage metrics (293 passed, 93% coverage).

## [0.3.13] - 2026-03-28

### Security

- **Dependency: cryptography DNS name constraint bypass (Medium)** — Upgraded `cryptography` constraint from `>=42.0.0` to `>=46.0.6` (resolved to `46.0.6`) to patch improper DNS name constraint enforcement on peer names. Prior to 46.0.6, cryptography did not validate Name Constraints against the "peer name" presented during TLS validation, only against SANs in child certificates, allowing a constrained subtree to be bypassed (cf. CVE-2025-61727 pattern).
- **Dependency: requests insecure temp file reuse (Low/Moderate)** — Upgraded `requests` from `2.32.5` to `2.33.0` via lock file update. The `extract_zipped_paths()` utility function used a predictable temp filename, enabling a local attacker with write access to pre-create a malicious file. Standard `requests` HTTP usage in this project is not directly affected, but the upgrade eliminates the risk proactively.
- **Note — diskcache (no upstream patch)** — `diskcache<=5.6.3` uses Python pickle for serialization by default, enabling arbitrary code execution if an attacker has write access to the cache directory. No patched version is available. This is a transitive dependency via `instructor`. Risk is inherently low in CT Toolkit's threat model as the cache directory is not exposed to untrusted input; will update when upstream releases a fix.
- **Note — Pygments ReDoS (no upstream patch)** — `pygments<=2.19.2` contains an inefficient regex in `AdlLexer` that can cause a ReDoS. No patched version available; only exploitable with local access. Will update when upstream releases a fix.

### Security

- **Dependency: langchain-core path traversal (High)** — Upgraded `langchain-core` from `>=1.2.0` to `>=1.2.22` (resolved to `1.2.23` in lock file) to patch CVE reported by GitHub Dependabot. The legacy `load_prompt` / `load_prompt_from_config` / `load_prompt_from_config` functions in `langchain_core.prompts.loading` did not validate file paths against absolute path injection or `..` traversal sequences before reading from disk, allowing an attacker who controls prompt configuration dicts to read arbitrary `.txt`, `.json`, and `.yaml` files on the host filesystem. The patched version adds path validation and formally deprecates these legacy APIs in favour of `langchain_core.load` (`dumpd/dumps/load/loads`).

## [0.3.10] - 2026-03-26

### Added

- **n8n Custom Node Integration**: Introduced `CtToolkit` custom node for n8n to provide identity continuity guardrails within agentic workflows.
- **Guardrail API Documentation**: Added API documentation for the guardrail server endpoint.

### Changed

- **Testing**: Improved test coverage to 93% with 293 passing tests.

## [0.3.9] - 2026-03-22

### Security

- **Documentation Safety**: Removed untrusted `polyfill.io` scripts from the generated documentation site to mitigate potential supply-chain risks.

### Changed

- **Metrics Update**: Updated project health metrics to reflect current test suite status (293/296 passing, 89% coverage).
- **Project Status**: Bumped stable version across all documentation reference points.

## [0.3.8] - 2026-03-21

### Added

- **Staged Approval (Cooldown)**: Introduced a dynamic cooldown stage for Reflective Endorsement. Risky kernel updates are now monitored in a sandbox before final production promotion.
- **Shadow Request Monitoring**: `TheseusWrapper` now performs concurrent shadow requests against staged kernels to detect identity drift in real-time.
- **Dynamic Cooldown Calculator**: Automatically adjusts cooldown duration based on probe availability (penalties) and traffic volume (RPM).
- **Critical Sandbox Protection**: Immediate rejection of staged updates if sandbox divergence exceeds L3 thresholds.
- **StagedUpdateManager**: New state management for tracking and automatically promoting expired staged endorsements.

### Changed

- **CLI Reference**: Updated CLI approval prompts to include the `[s] Stage` option.
- **WrapperConfig**: Added `endorsement_cooldown_base`, `endorsement_cooldown_max`, and `endorsement_no_probe_penalty` settings.
- **Documentation**: Added "Staged Approval" example and updated API reference for new components.

### Fixed

- Improved `ICMRunner` logic for pre-flight probe availability checks.

## [0.3.7] - 2026-03-21

### Added

- **Configurable L2 Judge**: Added `--judge-provider` and `--judge-model` options to `ct-toolkit serve` for custom L2 divergence detection backends.
- **Enhanced Guardrail Server**: Server now supports multi-provider model definitions for separate target and judge agents.

### Changed

- **LiteLLM Migration Completion**: Fully audited all public documentation to remove legacy `any-llm-sdk` references in favor of native LiteLLM integrations.
- **Improved DX**: Refined CLI and Server help text for consistency and clarity.

### Fixed

- **CI/CD Stabilization**: Optimized unit test performance and reliability across platforms.

## [0.3.6] - 2026-03-21

### Added

- **Core Context Compression Guard**: Integrated `ContextCompressionGuard` into the core toolkit layer.
- **Passive Compression Detection**: Universal, provider-agnostic detection of "silent" context compression (e.g., OpenAI compaction, Anthropic beta summarization) using message history shrinkage analysis.
- **Passive Detection Heuristic**: Automatic drift analysis triggers when context history shrinks significantly (>30% drop).
- **Middleware Propagations**: Enhanced `crewai`, `langchain`, and `deepagents` middlewares to inherit compression settings from the parent `WrapperConfig`.

### Changed

- **Unified Configuration**: Moved `compression_threshold` and `compression_passive_detection` into the standard `WrapperConfig`.
- **Exposed Property**: `TheseusChatModel` (LangChain) now exposes `compression_guard` for manual audits.

## [0.3.5] - 2026-03-19

### Added

- **Standalone Auditor CLI**: Introduced `ct-toolkit` command-line interface for independent L3 ICM audits.
- **ASCII Art Banner**: Added "THESEUS GUARD" branding to CLI startup.
- **Auditor Commands**: Added `audit`, `list-kernels`, and `list-templates` to the CLI.
- **CLI Documentation**: Added comprehensive guides and examples for CLI usage on the website.

### Fixed

- Improved error handling in `ICMRunner` for empty probe batteries and failed LLM connections.
- Resolved package versioning inconsistency in `__init__.py`.

## [0.3.4] - 2026-03-19

### Added

- Redesigned documentation website to align with Google ADK Docs 2.0 style.
- Enhanced homepage with interactive card grid and optimized hero section.
- Integrated SVG logo and favicon for professional branding.
- Expanded technical documentation for Identity Continuity and Divergence Engine.

### Fixed

- Improved Dark Mode support with theme-aware CSS overrides for grid cards.
- Fixed Markdown parsing issues in website homepage layout.

### Added (Previous Unreleased)

- Comprehensive API Reference documentation focusing on high Developer Experience.
- Repository `SECURITY.md`, `CHANGELOG.md`, and updated `CONTRIBUTING.md`.

## [0.3.3] - 2026-03-19

### Changed

- Core API restructuring and improvements towards stability and plasticity scheduling.
- Compatibility layer enhancements.

## [0.2.5] - 2026-03-16

### Security

- Latest security hardening changes implemented to prevent configuration tampering.

## [0.2.4] - 2026-03-15

### Added

- Auto-Correction loop mechanism allowing autonomous retry of agentic failures when Identity Drift is detected by L2 Judge.
- New endpoints and domain probes for real-world scenarios.

### Fixed

- Fixed packaging configuration regarding identity templates `FileNotFoundError`.
- Addressed PyPI version discrepancy mapping issues.

## [0.2.0] - Initial Public Structuring

### Added

- Core `TheseusWrapper` and `ConstitutionalKernel` logic.
- Divergence Engine with multi-tiered (L1/L2/L3) mechanisms.
- Provenance Vault using SQLite and HMAC hash chaining.
