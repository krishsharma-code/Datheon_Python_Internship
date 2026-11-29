# Changelog

All notable changes to **Datheon Python Internship** are documented in this
file. The format is based on [Keep a Changelog], and this project adheres to
[Semantic Versioning].

Every released version in this file has a matching git tag (`v1.1.0`,
`v1.0.0`, …) and a GitHub Release whose notes are the entry below — the workflow
publishes `CHANGELOG.md` verbatim rather than a second copy of it, so the two
cannot disagree. `tools/release.py` audits the structure of this file, and
`pytest` runs that audit.

## [Unreleased]

### Added

- **Coverage reporting: the number the gate computes is now published (Day 36).**
  `.github/workflows/coverage.yml` measures the suite once, applies the same 90%
  floor through `tools/coverage_gate.py --report-only`, keeps `coverage.xml` and
  `coverage.json` as an artefact for fourteen days and uploads the XML to Codecov
  — tokenless, through GitHub's OIDC token, so no secret is stored for a public
  repository, and with `fail_ci_if_error: false`, so a third-party outage cannot
  redden a build every local gate passed. `codecov.yml` declares what "good"
  means: a project target equal to `fail_under`, a patch target of 85%, and an
  ignore list that mirrors `[tool.coverage.run] omit`. `tools/coverage_report.py`
  audits the whole declaration as data — 14 finding codes, no network and no
  Codecov account — and fails when the upload names a report the job does not
  write, when the action floats on a tag with no version, when the target and
  the floor disagree, when the ignore list drifts or hides shipped code, when a
  literal token reaches the file, or when a report artefact stops being
  git-ignored; `docs/coverage_reporting.md` documents every code and joins the
  site nav under *Quality gates*; the audit runs in CI with `--strict`; 69 test
  functions in `tests/test_coverage_report.py`.

- **A security policy and a code of conduct, with a gate behind each (Day 35).**
  `SECURITY.md` names the supported release lines, routes a report through
  GitHub's private vulnerability reporting instead of the public issue tracker,
  says what to include, commits to an acknowledgement in three business days and
  an assessment in ten, draws the scope in and out, and states the rule for a
  committed credential — rotate it, do not open a cleanup PR. `CODE_OF_CONDUCT.md`
  adapts the Contributor Covenant 2.1 with the attribution its licence requires,
  a named enforcement contact, and the four-tier enforcement ladder. Both are
  linked from the README and `CONTRIBUTING.md`, and both are checked:
  `tools/community_health.py` reads them as artefacts — 11 finding codes, standard
  library only — and fails when the support matrix stops naming the version in
  `pyproject.toml`, when the policy loses its private channel or its response
  commitment, when the code of conduct loses its contact or its covenant
  declaration, when a placeholder or a token-shaped string survives in either,
  or when the README, `CONTRIBUTING.md` or the tool's own page stops naming what
  it must. `docs/community_health.md` documents every code and joins the site
  nav under *Continuous integration*; the audit runs in CI with `--strict`; 40
  test functions in `tests/test_community_health.py`.

- **Container image: the organizer on a schedule (Day 33).** The organizer now
  ships as a cron-friendly container. A two-stage `Dockerfile` builds the wheel
  in `builder` and installs it into a slim `runtime` from the local wheel with
  `--no-index`, so the build needs the network and the run does not; both stages
  pin a minor Python version and a Debian release, the image carries the five
  OCI labels, runs as the fixed uid/gid `10001:10001` and uses the exec-form
  `ENTRYPOINT ["organizer"]`, so the Day 3 exit codes and `SIGTERM` survive
  `docker run`. `PYTHONUNBUFFERED=1` keeps cron's log capture honest and
  `DATHEON_LOG_DIR=/state/logs` puts the rotating log on a mounted state volume.
  `.dockerignore` keeps history, caches, the developer trees and credentials out
  of the build context; `docker/crontab.example` is one physical line with
  `flock -n`, `--rm`, `--network none`, `--read-only`, absolute mounts and a
  `2>&1` redirect; `.github/workflows/docker.yml` builds the image and asserts
  the uid, a real mounted-directory run and both error exit codes.
  `tools/docker_packaging.py` audits all four files as text — 40 finding codes,
  no daemon needed, exit `1` on a finding and exit `2` when it cannot measure —
  including the defect a build hides, a `COPY` of a path `.dockerignore`
  excludes. `docs/docker.md` documents the image, the volumes and the schedule;
  88 test functions in `tests/test_docker_packaging.py`. The first run caught two
  real defects: a `COPY --from` flag parsed as a source path, and a wrapped
  crontab line that hid its own log redirect.

- **Live demos on the published site (Day 32).** The five tools now run on the
  documentation site instead of being described by it: `docs/demos/` holds a page
  per tool, each replaying a **real captured session** in an animated terminal
  with play, pause, step and 1×/2×/4× controls. `tools/live_demos.py` captures
  those sessions by running the real `main.py` files with real stdin in a
  per-tool scratch directory (`--capture`), regenerates the page block from the
  JSON, and fails the build when the two disagree (`--check`) or when a tool's
  output no longer matches the committed transcript (`--verify`). The player is
  two local files — `docs/javascripts/terminal-player.js` and
  `docs/stylesheets/live-demos.css` — with no CDN and no build step; every page
  also carries the full transcript as static HTML, so the demos read without
  JavaScript and for a screen reader, and `prefers-reduced-motion` renders the
  session whole. Machine-specific lines are scrubbed (absolute paths, durations,
  dates) and `--check` fails if a host path ever reaches a page. 69 test
  functions in `tests/test_live_demos.py`, including a re-capture of the four
  deterministic sessions compared byte for byte with the committed ones.

- **Maintenance: static type gate (Day 31).** `tools/typecheck.py` runs
  `mypy --strict` over every shipped module — the thirteen shared core modules,
  the `datheon` package and all five projects — in six phases, and fails the
  build on a single error. The five task packs are checked from a *shadow tree*
  (core modules plus the project's files, flat in one directory), because their
  numbered directory names are not valid Python package names and mypy refuses
  to name the files inside them. The gate audits its own scope: `[tool.mypy]
  files` is compared against `[tool.setuptools] py-modules`, so a new core
  module cannot ship untyped, and `typecheck.pytyped`, `typecheck.ci` and
  `typecheck.requirement` keep the marker, the workflow job and the pinned
  requirement from drifting away. Exit `0` clean, `1` a type error or a
  declaration finding, `2` when mypy cannot be run. The first run found 39
  errors in 15 files, six of them real defects: an `asyncio.run` handed an
  `Awaitable` instead of a coroutine, a JSON string iterated as a list of
  characters in the intent loader, a `len()` on an `Optional`, a callback
  contract no caller met in `persistence.atomic_write_with`, an import that was
  never a re-export, and a `type: ignore` that suppressed the wrong error code.
  `.github/workflows/ci.yml` gains a `type-check` job (one runner, one
  interpreter — a type error is not a platform signal) and lists it in the
  `CI status` aggregate; `mypy>=1.11` joins `requirements.txt` and the `dev`
  extra; `docs/type_checking.md` documents the contract, and 76 test functions
  in `tests/test_typecheck.py` prove the parser, every audit code and both
  halves of the exit-code contract.

- **Maintenance: performance regression gate (Day 30).** The four hot paths
  Day 12 profiled are now timed by `benchmarks/bench_core.py` (pytest-benchmark,
  eight benchmarks including a pure-arithmetic calibration), and
  `tools/benchmark_budget.py` grades the run against `benchmarks/budget.json` —
  exit `1` on a regression, an unbudgeted benchmark or a ceiling with no
  measurement, exit `2` when no verdict is reachable. Every ceiling is scaled by
  how fast the machine is relative to the calibration recorded with the budget,
  so a slower runner gets a slower budget instead of a false failure.
  `.github/workflows/benchmarks.yml` runs the gate on pull requests, weekly and
  on demand; `docs/benchmarking.md` documents the contract. `tests/` gains 80
  test functions (373 new cases), including audits that prove each check
  fires on a doctored copy.

- **Maintenance: `--json` on every tool (Day 29).** Each of the five command
  lines can now emit one machine-readable JSON document instead of a table.
  The mode lives in `cli_contract.py` — `add_json_flag`, `human_output` and
  `JsonEmitter` — so the envelope (`tool`, `schema`, `version`, `command`,
  `ok`, and `data` or `error`) is identical across `hangman`, `portfolio`,
  `organizer`, `assistant` and `inventory`. Human-readable output moves to
  `stderr`, `stdout` carries exactly one document, and exit codes are
  unchanged, including on the failure path where the document carries the
  `DatheonError` catalogue code. `docs/cli_contract.md` documents the payload
  per sub-command and `tests/test_cli_json.py` pins the envelope for all five.

- **Submission polish (Day 27).** The README is now an audited artefact. A
  hand-authored layered architecture diagram (`docs/assets/architecture.svg`)
  embedded in both the README and the documentation home, an animated demo of
  all five tools rendered from their real output
  (`docs/assets/demo/quickstart.gif` + the transcript behind it), and
  `tools/readme_audit.py` — nine finding codes covering missing sections, a
  quickstart that lost a command, broken relative links and anchors, unusable
  or over-budget assets, an unreferenced diagram or demo, orphan assets,
  leftover placeholders and token-shaped strings. `tools/demo_assets.py`
  re-captures the transcript and re-renders the GIF, so the demo is rebuilt
  rather than retyped. The README gains a table of contents, an architecture
  section and a demo section; `docs/polish.md` documents the contract.

- **Final verification & submission (Day 28).** `tools/final_verification.py`
  gives the whole submission one verdict: it runs the green run (compileall,
  flake8, black, pytest, and the six static audits) as one command, reads the
  submission's claims back out of the files that make them — licence, console
  scripts, changelog, ledger PR numbers, one log entry per completed day, the
  `.gitignore` rules and the paths the plan's checklist names — and prints the
  certificate checklist with the check that proves each line. Twelve finding
  codes, exit `2` when a check cannot measure, and `docs/submission/freeze.json`
  — a SHA-256 manifest over 146 shipped files that fails the run when the tree
  drifts from the state that was submitted. The suite runs once under coverage
  and the coverage gate re-reads that report, so the whole verification costs
  one suite pass rather than two. `docs/final_verification.md` records the run.

### Fixed

- **The hygiene audit reads `.gitattributes` before it judges a file (Day 37).**
  `tools/precommit_config.py` reported `CRLF line endings` for any tracked file
  whose bytes contained `\r\n`, without asking whether git had put them there.
  On the four `windows-latest` cells of the Day 24 matrix the checkout is the
  only source of CRLF, so the audit called a correct tree broken on a whole
  platform — nine tests red for one cause, and a gate a reader learns to ignore.
  The audit now parses `.gitattributes` into ordered rules (`parse_gitattributes`),
  resolves the attributes that apply to a path with git's own precedence
  (`path_attributes`), skips a path declared `binary` or `-text`
  (`declares_binary`), and withholds the CRLF finding from a path whose endings
  git converts — `eol=lf`, `eol=crlf`, `text`, `text=auto`
  (`normalises_newlines`). A path the attributes do not cover is still reported,
  so the check keeps its teeth: 20 new test functions, including one that asserts
  the committed `.gitattributes` governs every tracked text file.

## [1.1.0] - 2026-11-14

The distribution release: the five tools become an installable package with a
published documentation site, a twelve-cell CI matrix and an automated release
pipeline.

### Added

- **Packaging & entry points (Day 22).** PEP 621 metadata and one
  `console_scripts` entry per tool, so `pip install -e .` puts `hangman`,
  `portfolio`, `organizer`, `assistant` and `inventory` on the user's `PATH`.
  The `datheon/cli/` shim layer loads the numbered project directories through
  `importlib`, so no tool had to move.
- **Build & distribution (Day 23).** `tools/distribution.py` builds a wheel and
  an sdist and verifies their contents against both `pyproject.toml` and the
  source tree — five console scripts, thirteen core modules, eight packages,
  three datasets, `py.typed` and the licence — then installs the wheel into a
  clean virtual environment and runs every `--version`. `twine check` validates
  the metadata PyPI would validate.
- **CI multi-OS matrix (Day 24).** Twelve cells: `ubuntu-latest`,
  `macos-latest` and `windows-latest` × Python 3.10–3.13, with `fail-fast:
  false`, pip caching, one `bash` shell on all three runners and an aggregate
  `CI status` job. `tools/ci_matrix.py` audits the declaration.
- **Documentation site (Day 25).** MkDocs (Material) with an API reference
  generated from the docstrings by `mkdocstrings`, deployed to GitHub Pages
  from `.github/workflows/docs.yml` and built with `--strict`, so a dead link
  fails the build. `tools/docs_site.py` audits the site against the repository.
- **Release automation (Day 26).** `CHANGELOG.md` (this file),
  `.github/workflows/release.yml` and `tools/release.py`, which audits the
  version in all three declarations, the changelog's structure, the publishing
  workflow and the release policy, and extracts the release notes from this
  file for `gh release create --notes-file`.

### Changed

- The version moves from `1.0.0` to `1.1.0` in `pyproject.toml`,
  `datheon.__version__` and `cli_contract.PROGRAM_VERSION` together. The
  version-dependent tests now read the declared version instead of repeating a
  literal, so the next bump touches three files rather than seven.
- `README.md` links the Releases page and this changelog from the project
  header, and the documentation site gained a **Release automation** page under
  *Continuous integration*.

### Fixed

- The distribution ships `py.typed`, so the `Typing :: Typed` classifier is
  true for an installed package and not only for an editable checkout.
- `PIP_USER` is scrubbed from the environment of the clean-venv install probe,
  which had been silently letting a user-site install satisfy the check.
- `.gitattributes` forces LF line endings, so the Windows CI cell checks out a
  tree that `black --check` and the POSIX-mode assertions agree with.

## [1.0.0] - 2026-10-21

The first release: five task-pack projects, taken from "it runs" to a gated,
observable, tested package over four weeks.

### Added

- **Repository scaffold (Day 1).** MIT licence, contributing guide, strict
  `.gitignore`, five projects under `projects/01_…`–`05_…`, a pytest suite and
  a GitHub Actions pipeline running `flake8`, `black --check` and `pytest`.
- **Official datasets (Day 2).** The hangman word list, the S&P 500
  constituents CSV and the assistant's FAQ corpus, loaded by code that validates
  them.
- **CLI ergonomics (Day 3).** One `argparse` convention across all five tools,
  `--version` everywhere, and a documented exit-code contract — `0` success,
  `1` user or data error, `2` usage error.
- **Input validation (Day 4).** Strict validators for symbols, quantities,
  prices, paths, letters and dates, plus a `--strict` mode with actionable
  messages.
- **Edge-case sweep (Day 5).** Empty directories, permission errors, name
  collisions, missing and oversized files, interrupted input and broken pipes,
  each with a regression test.
- **Loader hardening (Day 6).** Schema validation, BOM/CRLF tolerance,
  encoding fallbacks and malformed-row reporting with line numbers.
- **Error taxonomy (Day 7).** A `DatheonError` base with per-domain subclasses
  and a user-facing error catalogue in `docs/error_catalogue.md`.
- **Logging (Days 8, 10).** `--log-level`, console and rotating file handlers
  wired into every project, then JSON log records with run IDs and durations.
- **Persistence (Day 9).** Atomic writes (temp file plus `os.replace`), a schema
  version field and read-back validation, so a killed write cannot corrupt the
  target file.
- **Async I/O (Day 11).** The organizer's moves run on `asyncio` with a bounded
  semaphore; the synchronous API is preserved.
- **Performance work (Day 12).** A `cProfile` analysis of the organizer, the
  loaders and the matcher, with the top three costs optimised and before/after
  timings recorded in `docs/performance_profiling.md`.
- **Caching (Day 13).** The word list, the constituents table and the compiled
  intent regexes are cached with explicit invalidation.
- **Test depth (Days 15–21).** Assertion census gated at 200+ (now well past
  2,000), filesystem/clock/network mocking, Hypothesis property tests, a fuzz
  corpus of sixteen targets, a `mutmut` mutation gate at 100% over
  `error_catalogue.py`, a 90% coverage floor enforced by
  `tools/coverage_gate.py`, and the Week 3 test strategy and QA report.
- **Consolidation reports.** `docs/week2_performance_observability_report.md`
  and `docs/week3_qa_report.md`, plus a daily learning log covering every day.

### Security

- No secrets, tokens or credentials anywhere in the history; the CI workflows
  hold `contents: read` and nothing else.

[Unreleased]: https://github.com/krishsharma-code/Datheon_Python_Internship/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/krishsharma-code/Datheon_Python_Internship/releases/tag/v1.1.0
[1.0.0]: https://github.com/krishsharma-code/Datheon_Python_Internship/releases/tag/v1.0.0
[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
