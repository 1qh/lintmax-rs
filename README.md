# lintmax-rs

Maximum-strictness Rust quality gate in one command. Zero per-project config. Designed for coding agents, not humans.

## The lintmax family

| Variant | Language | Command |
| --- | --- | --- |
| [lintmax](https://github.com/1qh/lintmax) | TypeScript and JavaScript | `lintmax` |
| [lintmax-go](https://github.com/1qh/lintmax-go) | Go | `lintmax-go` |
| [lintmax-py](https://github.com/1qh/lintmax-py) | Python | `lintmax-py` |
| [**lintmax-rs**](https://github.com/1qh/lintmax-rs) | Rust | `cargo lintmax` |
| [lintmax-cs](https://github.com/1qh/lintmax-cs) | C# and XAML | `lintmax-cs` |

Every variant is built to 1 contract: the same 4 commands, `ok` on success and detail only on failure, every rule at error or off, tools always at their latest release, and no per-project rule configuration. A variant that departs from it names the departure under Strictness policy.

## Why

Rust has allow-by-default lints that require explicit enforcement. This gate supplies explicit rustc severity lists and denies Clippy groups with earned exceptions. It also checks documentation, feature combinations, dependencies, spelling, shell scripts and formatting, and reports source advisories.

## Install

```sh
cargo install cargo-lintmax # crates.io
cargo install --path . --root "${CARGO_HOME}" # source checkout, workflow method
```

## Commands

| Command | Does |
| --- | --- |
| `cargo lintmax fix` (default: `cargo lintmax`) | Autofix, reorder items, strip ordinary root-source comments, fix spelling and formatting, then verify. |
| `cargo lintmax check` | Validate exceptions, prepare tools, then use a local green cache or run verification. |
| `cargo lintmax rules` | Print severity sets, allowed Clippy lints, analyzer names and a gate summary. |
| `cargo lintmax version` | Print the compiled package version. |

Successful fix/check prints `ok`, cached check prints `ok (cached)`, child output and advisories can also appear, and failures print diagnostics; success exits 0, application failures exit 1, and some child failures preserve their exit codes.

## Automatic, never a command

- Preparation installs missing `cargo-deny`, `cargo-hack`, `cargo-machete`, `cargo-nextest`, `dprint` and `typos`, plus missing active Clippy/rustfmt components and nightly rustfmt. It reuses installed tools; it does not install `shellcheck`, `shfmt`, `git`, `curl`, Cargo or rustup.
- Local fix attempts `cargo update` and `dprint config update` every 86,400 seconds; CI fix attempts them every time. Refresh failures do not fail the gate. Check does not refresh. Fix also attempts legacy dprint plugin URL updates; npm plugin specifiers depend on the cadenced update.
- There is no self-update or periodic upgrade of installed child binaries or an existing nightly formatter.
- The local check cache keys on package version, selected external exception path/content, and sorted eligible filenames/content digests, with state separated by current-directory path. It omits tool versions, toolchain versions, registry state and elapsed time. A hit skips all verification, scratch configs and advisories after exception validation and tool preparation; fix does not save a green result.
- State uses `XDG_CACHE_HOME/lintmax-rs/state.json`, falling back to `HOME/Library/Caches/lintmax-rs/state.json` on macOS or `HOME/.cache/lintmax-rs/state.json` elsewhere. Cache reads and writes are best effort.
- Staleness compares root `Cargo.toml` dependency pins and numeric release pins in direct `.github/workflows` files against registry releases. Matching major components tolerate minor/patch differences, including `0.x`. Findings are advisory; enumeration failure fails. Unreachable or unparseable responses yield no finding. Cache hits and `LINTMAX_SKIP_STALENESS=1` skip it.
- Any readable `CI` or `GITHUB_ACTIONS` value bypasses the green cache and forces fix refresh. Bare invocation still fixes. Check uses locked Cargo operations where implemented, but can install tools, write scratch/cache files and produce build artifacts.

## What runs

Fix runs its first 6 stages before verification. It stops at the first fix failure, cleans managed configs, and verifies only after successful fixes. Verification stops at its first hard failure, then runs advisories; an advisory enumeration failure stops later advisories.

| Stage | Tool | Covers | Enforces |
| --- | --- | --- | --- |
| `clippy_fix` (fix only) | Clippy | Workspace, all targets/features; optional binary pass | Shared lint flags with `--fix --allow-dirty`. |
| `reorder_items` (fix only) | Built-in sorter | Eligible `.rs` files | Item ordering; preserves files if token multiset changes. |
| `remove_comments` (fix only) | Built-in stripper | Eligible root `src/**/*.rs` | Removes ordinary comments; preserves doc comments and recognized literals. |
| `typos_fix` (fix only) | `typos` | Eligible project files | Spelling fixes with `-w`. |
| `shfmt_fix` (fix only) | `shfmt` | Eligible shell files | Formatting with `-w`. |
| `fmt_all` (fix only) | Nightly rustfmt, `dprint` | Eligible project Rust and plugin-supported files | Selected formatter configs. |
| `deny` | `cargo deny` | All-feature dependency graph | Advisory, license, duplicate, wildcard and source policies; upstream-only duplicate failures can be suppressed. |
| `doc` | `cargo doc` | Workspace, all features, no dependencies | Warnings, missing crate docs, private doc tests and unescaped backticks denied. |
| `feature_matrix` | `cargo hack clippy` | Workspace, all targets, each feature | Shared lint flags; each-feature checks. |
| `fmt_check` | Nightly rustfmt, `dprint` | Eligible project `.rs` and plugin-supported files | Per-file Rust checks with `skip_children=true`; both formatter results evaluated. |
| `lint` | Clippy | All targets/features; workspace binary pass when present | Explicit rustc lists and Clippy groups; binary pass forbids `dead_code_pub_in_binary`. |
| `machete` | `cargo-machete` | Eligible project `Cargo.toml` files | Unused dependencies fail. |
| `no_comments` | Built-in scanner | Eligible root `src/**/*.rs` | Ordinary `//` comments fail; `///`, `//!` and recognized same-line literals survive. |
| `shellcheck` | ShellCheck | Base eligible `.sh` files or first-line shebangs with a `sh` token | Style severity and all optional checks; selected findings fail. |
| `shfmt_check` | `shfmt` | Same shell set | `-i=2 -ci -sr -bn -s -d`. |
| `test` | `cargo nextest`, `cargo test --doc` | All features; workspace doctests | Test failures fail; no tests and no-library doctests accepted. |
| `typos` | `typos` | Eligible project filenames and contents | Selected spelling config with `--force-exclude`. |
| `staleness` | Built-in scanner, `curl` | Root dependencies and workflow release pins | Advisory findings; enumeration failure fails. |
| `dupconst` | Built-in scanner | Eligible root `src/**/*.rs` | Advisory for quoted constants of at least 3 bytes shared by at least 2 names. |
| `gibberish` | Built-in scanner | Eligible root `src/**/*.rs` | Advisory for long mixed-case identifiers with at least half digits. |
| `floatdiv` | Built-in scanner | Eligible root `src/**/*.rs` | Advisory for detected float division by length/count without recognized same-line guards. |

Eligible files are Git-tracked plus untracked nonignored files, or walked files outside Git; `.git` is skipped and directory symlinks are not followed. Project-file stages additionally exclude generated globs and local non-workspace dependency directories. Shell, reorder and root-source scanners use base eligibility.

## Project inputs

- Optional root `lintmax-exceptions.toml` and an additional file selected by `LINTMAX_EXCEPTIONS` merge 4 string arrays. Missing root files are accepted; invalid files and unreadable selected files fail before cache lookup. Relative and absolute external paths work. These arrays do not change CLI lint severities.

```toml
advisories = []
duplicates = []
generated = []
words = []
```

- `advisories` extends cargo-deny's ignored advisories; it does not exempt staleness or source advisories. `duplicates` extends cargo-deny's duplicate skip list while keeping multiple-version denial.
- `generated` excludes root-relative globs from explicit rustfmt, dprint, typos and machete arguments, and extends embedded dprint/typos excludes. It does not disable Cargo compilation, lint, docs, tests, shell checks, reorder or root-source scanners. Staleness uses workflow path suffix matching only; root dependency scanning ignores it.
- `words` adds identity mappings to the merged embedded typos config. It does not change identifiers, source advisory rules or Clippy doc vocabulary; a local `typos.toml` can take precedence.
- Local `clippy.toml`, `deny.toml`, `dprint.json`, `rustfmt.toml` and `typos.toml` win over scratch defaults and can change settings, plugins or exclusions. Fix preserves differing user configs, writes managed configs and cleans matching managed files; CLI lint severities remain separately constructed.
- Git metadata and ignore rules select scan candidates, not Cargo build targets; tracked ignored files remain eligible.
- Cargo manifests, lockfiles, metadata and normal Cargo settings define dependencies, workspace members, binaries, features, tests and docs. They do not provide lintmax coverage thresholds or custom character lists.
- Compiler lint annotations can affect denied or allowed lints; `#[expect(lint, reason = "...")]` cannot lower forbidden lints.

| Variable | Effect |
| --- | --- |
| `LINTMAX_EXCEPTIONS` | Required additional exception file; path/content enter the local cache identity. |
| `LINTMAX_SKIP_STALENESS` | Exact value `1` skips staleness before enumeration. |
| `CI`, `GITHUB_ACTIONS` | Any readable value enables CI cache bypass and forced fix refresh. |
| `PATH` | First executable search path. |
| `CARGO_HOME` | Searches `CARGO_HOME/bin` after `PATH`; suppresses the home Cargo fallback. |
| `HOME` | Supplies `.cargo/bin` fallback and OS cache fallback roots. |
| `XDG_CACHE_HOME` | Nonempty value takes priority for the state cache root. |
| `CARGO_PKG_VERSION` | Compile-time version and cache identity; no runtime setting. |
| `CLIPPY_CONF_DIR` | Set for checking Cargo children to the selected Clippy config directory. |
| `RUSTDOCFLAGS` | Replaced for docs with the gate's warning and rustdoc severity flags. |
| `CARGO_TERM_COLOR`, `CARGO_INCREMENTAL` | Repository workflow settings: `always` and `0`. |
| `CARGO_TARGET_DIR`, `RUNNER_TEMP` | Repository workflows derive Cargo directories from runner temporary storage. |
| `GITHUB_ENV`, `GITHUB_PATH` | Repository workflows publish environment and executable-path changes. |
| `GITHUB_WORKSPACE` | Repository workflow workspace cleanup path. |
| `CARGO_REGISTRY_TOKEN` | Repository publication authentication. |
| `GH_TOKEN` | Repository release creation/pruning and CI history pruning authentication. |
| `GITHUB_REF_NAME`, `GITHUB_REPOSITORY` | Repository release creation and pruning inputs. |
| `REPO`, `KEEP_RUN_ID` | Repository CI history pruning inputs; current run is retained. |

## Strictness policy

- Departure from the family contract: for this variant, embedded defaults need no project configuration, but local configurations can override them; installed tools are reused, and successful runs can emit child output and advisories.

- Lint severities are error or off: explicit rustc `forbid`/`deny`, Clippy group `deny`, then explicit Clippy `allow`. Source and staleness advisories report findings without failing.
- Group membership inherits new Clippy rules through the installed toolchain. Rustc lists are explicit; installed tools are reused. Binary updates carry embedded defaults, but local configs can retain different settings.
- Disables resolve conflicting rules, compensate for tool limitations or defer to a sibling stage. The list below records those reasons; project advisory/duplicate exception reasons are documented expectations, not parser-validated fields.

## Earned disables

| Rule | Reason |
| --- | --- |
| `clippy::blanket_clippy_restriction_lints` | Enables the whole restriction group deliberately. |
| `clippy::cognitive_complexity` | Macro expansion counts tracing/log complexity; other size and nesting limits remain. |
| `clippy::float_arithmetic` | The `floatdiv` advisory targets unguarded division. |
| `clippy::implicit_return` | Conflicts with enforced `needless_return`. |
| `clippy::multiple_crate_versions` | Cargo-deny handles duplicates and declared exceptions. |
| `clippy::pub_with_shorthand` | Keeps `pub_without_shorthand` and explicit `pub(crate)`. |
| `clippy::question_mark_used` | Keeps `question_mark` error propagation. |
| `clippy::redundant_pub_crate` | Keeps explicit crate visibility in binaries. |
| `clippy::ref_patterns` | Keeps `pattern_type_mismatch` and explicit reference destructuring. |
| `clippy::self_named_module_files` | Keeps `mod_module_files` and directory `mod.rs` layout. |
| `clippy::semicolon_outside_block` | Keeps `semicolon_if_nothing_returned`. |
| `clippy::separated_literal_suffix` | Keeps `unseparated_literal_suffix`, such as `1i32`. |
| `clippy::single_call_fn` | Avoids requiring all single-use dispatch functions to be inlined. |
| `deprecated_llvm_intrinsic`, `implicit_provenance_casts`, `multiple_supertrait_upcastable`, `must_not_suspend` | Guidance excludes nightly-only lints unknown on stable. |
| `non_exhaustive_omitted_patterns`, `resolving_to_items_shadowing_supertrait_items`, `shadowing_supertrait_items`, `unqualified_local_imports` | Same nightly-only rationale. |
| Rustfmt `format_strings=false` | Literal rewrites can change semantics or produce invalid code. |
| Cargo-deny private license checks | Unpublished private crate licenses do not determine distributable dependency licensing. |
| Cargo-deny upstream-only duplicates | Suppresses duplicate-only failures when no duplicate is a direct workspace dependency. |
| `dprint` and `typos` exclusions | Embedded configs exclude `target/` and `Cargo.lock`. |

## License

MIT, as declared in `Cargo.toml`.
