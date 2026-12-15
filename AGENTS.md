# pact-avro-plugin

Rust Pact plugin that adds Avro content matching and generation over the Pact plugin gRPC protocol. Human contributors: see [`.github/CONTRIBUTING.adoc`](.github/CONTRIBUTING.adoc).

# Layout
- `src/main.rs`: the plugin process (gRPC server, handshake, idle timeout). `src/service.rs`, `src/interaction.rs`, `src/compare.rs` and `src/generate.rs` implement the plugin calls.
- `src/avro/`: schema handling, JSON-to-Avro conversion (`json.rs`, `record.rs`), binary encoding (`codec.rs`, `map_order.rs`), comparison and matching-rule paths.
- `tests/`: integration tests that start the plugin binary; `tests/common` holds the shared process helpers. `tests/fixtures` holds golden and schema fixtures.
- Docs: Antora pages in `docs/modules/ROOT/pages`.

# Rust Standards
- Avro conversion follows the full Avro specification, not the common case: reject values outside a type's range (booleans, `f32`, integers), accept integral floats for `int` and `long`, keep explicit nulls in nullable unions, convert defaults by the complete default-value rules, and read logical types through their underlying encoding.
- Binary decoders reject malformed input: trailing bytes, over-long varints. Loops over blocks iterate; they never recurse once per block.
- Matching-rule paths escape and quote map keys, and parsers keep quoted key contents intact.
- Shared timestamps updated from concurrent requests use monotonic updates (`fetch_max`), at millisecond precision. Timeouts start from the event they bound, not from process start.

# Tests
- `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings` and `cargo test --locked`.
- E2E: `cargo build --release --locked`, `bash scripts/pluginLocalInstall.sh`, then `cargo test --test e2e_consumer --test e2e_provider --locked -- --include-ignored`.
- A test that starts the plugin process kills it on every exit path, including handshake timeouts and validation errors, and bounds every read with a timeout.
- Timing tests anchor checkpoints to `Instant` deadlines and check past every server-wide limit they could hide behind.
- Tests assert behaviour the plugin owns, not log strings from dependencies. Pact files from one test run live in their own temporary directory, since `pact_consumer` merges into an existing file.
- Change a fixture under `tests/fixtures` only in a commit that states why the behaviour changed. Never edit a test to make it pass.

# Docs
- Document only implemented behaviour; check each documented option against the code.
- Troubleshooting pages name the exact symptom: which data is lost (interactions or plugin metadata) and which value is missing.
- Platform instructions name the shell they run in.

# Git
- Conventional Commit titles ending in `(#issue)` or `NO_ISSUE`; Rust changes use `feat(rust):` / `fix(rust):`, breaking changes append `!`.
- Name branches `<type>/<issue>_<snake_case_description>` (`<issue>` is the bare number, e.g. `198`), or `<type>/NO_ISSUE_<snake_case_description>` when no issue exists.
- Keep pre-existing issues unrelated to the assigned issue out of the change; file an issue for them instead.
- Workflows pin actions to full commit SHAs with a version comment, run Cargo with `--locked` and grant `contents: read` unless a job needs more. `zizmor` checks them.
- Releases go through the "Prepare release" workflow; never move or delete a published tag.
