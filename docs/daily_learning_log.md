# Daily Learning Log — Datheon Python Internship

**Intern:** Krish Sharma · **Credential ID:** DT-2026-O6Q0X
**Program:** Python Programming Internship (Batch 01 · 2026 Cohort)

This log records daily engineering progress: architectural decisions,
complexity analysis, and milestones. Each entry corresponds to one branch /
pull request in the Branch → PR → Review → Merge lifecycle.

---

## Day 1 — Repository scaffold & Task 1–5 foundations

**Branch:** `feat/datheon-day-1-scaffold`
**Scope:** Initialise the repository and implement the five task projects with
tests and CI.

### Milestones

- Created the public repository with MIT licence, contributing guide, and a
  strict `.gitignore`.
- Implemented all five Datheon task-pack projects as modular packages.
- Added a `pytest` suite covering happy paths and edge cases.
- Wired a GitHub Actions CI pipeline (flake8 + black + pytest) across Python
  3.10–3.12.

### Architectural decisions

1. **Pure core + thin shell.** Every project separates a UI-independent core
   module (`hangman.py`, `portfolio.py`, `organizer.py`, `chatbot.py`,
   `models.py`/`inventory.py`) from an interactive `main.py`. This keeps the
   logic importable and unit-testable without mocking `stdin`/`stdout`.
2. **Standard library only at runtime.** No third-party runtime dependencies —
   `random`, `csv`, `json`, `re`, `pathlib`, `shutil`, `hashlib`, `abc`,
   `concurrent.futures` cover every requirement. This keeps the projects
   portable and the CI fast.
3. **Numeric-prefixed project folders.** Folders mirror the task-pack ordering
   (`01_…`–`05_…`). Because such names are not valid Python identifiers, a
   root `conftest.py` injects each project directory into `sys.path` so modules
   import by their plain names in tests.
4. **Immutable results, mutable state.** Outcome objects (`GuessResult`,
   `Response`, `LoanRecord`, `MoveRecord`) are frozen dataclasses, while the
   engines that produce them hold mutable state. This makes the data flowing
   between layers safe to share.
5. **Fail loudly at the boundary.** Constructors and setters validate inputs
   (`ValueError`), while domain operations raise a dedicated
   `InventoryError`. Filesystem failures are caught per file so one bad file
   never aborts a whole organizer run.
6. **Concurrency only where it pays.** The organizer moves files on a
   `ThreadPoolExecutor` (I/O-bound), while results are re-ordered to the sorted
   source order for deterministic, reproducible reports.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `HangmanGame.guess` | hangman | O(L) | O(1) | Set membership + `masked_word` scan over word length L |
| `HangmanGame.masked_word` | hangman | O(L) | O(L) | Builds the masked string |
| `Portfolio.add` (merge) | portfolio | O(1) | O(1) | Constant-time blend; `get` is O(H) worst case |
| `Portfolio.total_value` | portfolio | O(H) | O(1) | Single pass over H holdings |
| `load_prices_from_csv` | portfolio | O(R) | O(U) | R rows → U unique symbols |
| `category_for` | organizer | O(1) | O(1) | Dict lookup on the extension |
| `sha256_of_file` | organizer | O(B) | O(1) | Streams B bytes in 64 KiB chunks |
| `find_duplicates` | organizer | O(N·B) | O(N) | Hash N files of B bytes each |
| `unique_destination` | organizer | O(K) | O(1) | K = number of name collisions |
| `FileOrganizer.organize` | organizer | O(N) wall-clock ≈ O(N/workers) | O(N) | Thread-pooled moves, N files |
| `IntentEngine.respond` | chatbot | O(I·P) | O(1) | I intents × P patterns each |
| `InventoryManager.checkout` | inventory | O(1) | O(1) | Dict lookup + append |
| `InventoryManager.audit_rows` | inventory | O(N log N) | O(N) | Sort N items by id |

### Edge cases covered by tests

- Hangman: non-alphabetic word, empty guess, multi-character guess, duplicate
  guesses (no penalty), guessing after the round ends, ASCII stage clamping.
- Portfolio: negative/zero quantities, empty portfolio, missing price file,
  malformed columns, non-numeric prices, `TOTAL` row integrity, collision-free
  parent-directory creation.
- Organizer: name collisions (`a (1).txt`), dry-run makes no changes,
  subdirectories are skipped, duplicate grouping by content hash, missing
  directory, JSON log structure.
- Assistant: unknown input fallback, empty input, case-insensitive exit,
  malformed/missing intent JSON, confidence scaling, priority tie-breaks,
  response rotation, JSONL log format.
- Inventory: abstract class cannot be instantiated, invalid price/borrow date,
  future borrow dates, polymorphic fees and lengths, equality/hash contracts,
  duplicate ids, double checkout, returning an item that is not on loan.

### Next up

- Task-pack polish: live-price integration for the portfolio tracker.
- Expand assistant intents and add a confidence threshold configuration.
- Add a coverage badge and enforce a minimum coverage gate in CI.

---

## Day 2 — Official dataset integration

**Branch:** `feat/datheon-day-2-datasets`
**Scope:** Wire the official Datheon task-pack datasets into the projects.

### Milestones

- Bundled the official English word list (`google-10000-english`, 9,894 lines)
  at `projects/01_hangman_game/data/words.txt`.
- Bundled the S&P 500 constituents dataset at
  `projects/02_portfolio_tracker/data/constituents.csv` (503 companies).
- Bundled the Datheon sample FAQ dataset at
  `projects/04_terminal_assistant/sample_faq.json`.
- Added three loaders plus a CLI flag for each project.

### Architectural decisions

1. **Data is bundled, not fetched at runtime.** Every dataset is committed to
   the repository so the projects stay offline-capable and the CI job needs no
   network access. Downloads happen once, at development time.
2. **Sanitise at the boundary, not in the algorithm.** `load_words_from_file`
   normalises case, rejects non-alphabetic tokens, applies length bounds, and
   de-duplicates while preserving first-seen order. The game engine then
   receives a clean, predictable list and needs no defensive checks.
3. **Backwards compatibility.** The original themed category banks and the
   hand-written `intents.json` remain the fallback paths, so nothing that worked
   on Day 1 regresses. New behaviour is opt-in via `--words-file` /
   `--categories`, `--constituents`, and `--faq`.
4. **Derive intents, don't hard-code them.** `IntentEngine.from_faq_json`
   converts each FAQ question into a regex of its significant keywords
   (stop-words and short tokens removed), so a new FAQ entry needs no code
   change. This keeps the dataset the single source of truth.
5. **Reuse the existing detection helper.** `load_symbols_from_csv` shares the
   case-insensitive column-detection logic (`_detect_key`) already used for
   price CSVs, so both loaders accept flexible header spellings.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `load_words_from_file` | words | O(L·W) | O(W) | L lines, W words kept; set-based de-dup |
| `get_random_word_from_list` | words | O(W) | O(W) | `random.choice` on a materialised list |
| `load_symbols_from_csv` | portfolio | O(R) | O(U) | R rows → U unique tickers |
| `Portfolio.unknown_symbols` | portfolio | O(H + S) | O(S) | H holdings, S universe symbols |
| `_keywords` | chatbot | O(T) | O(T) | T tokens in the question |
| `IntentEngine.from_faq_json` | chatbot | O(F·K) | O(F·K) | F FAQs × K keywords each |
| `IntentEngine.respond` (FAQ engine) | chatbot | O(F) | O(1) | One compiled regex per FAQ |

### Edge cases covered by tests

- Word list: short words, non-alphabetic tokens, duplicates, capitalisation,
  `min_length`/`max_length` bounds, invalid bounds, missing file, and a live
  assertion over the bundled list (>1,000 words, all alphabetic and lower-case).
- Constituents: S&P 500 header layout, missing file, missing ticker column,
  unknown-symbol detection, and a live assertion over the bundled dataset
  (>400 symbols, `AAPL` present).
- FAQ dataset: greeting match, keyword-derived FAQ matches, fallback for
  unknown input, missing file, malformed JSON, and a dataset with no FAQs.

### Next up

- Add a coverage gate to CI.
- Optional live-price path for the portfolio tracker behind a feature flag.
- Expand the FAQ dataset and expose a configurable confidence threshold.

---

## Day 3 — CLI ergonomics & exit-code contract

**Branch:** `feat/datheon-day-3-cli-contract`
**PR:** #4
**Scope:** Give all five CLIs one consistent command-line surface.

### Milestones

- Added `cli_contract.py`, the single source of truth for the CLI contract.
- Every entry point now builds its parser with `build_parser(...)`, exposing
  `-h/--help` and `--version` uniformly; `--version` prints `<prog> 1.0.0`.
- Standardised exit codes — `0` success, `1` user/data error, `2` usage error —
  exposed as the `ExitCode` `IntEnum`.
- Added `run_cli()`, which maps an uncaught `ValueError`/`OSError` to exit code
  `1` instead of leaking a traceback.
- Documented the contract in `docs/cli_contract.md` and the README.
- Added `tests/test_cli_contract.py`, which drives every CLI in a subprocess
  and asserts each exit code.

### Architectural decisions

1. **One contract, five consumers.** Rather than duplicating argparse setup in
   each `main.py`, the shared module owns parser construction, the version
   string, and the exit-code mapping. A new tool opts in with a single import.
2. **`IntEnum`, not magic numbers.** `ExitCode.OK` / `DATA_ERROR` /
   `USAGE_ERROR` documents intent at every `return` site and keeps the three
   codes in lock step across projects.
3. **`argparse`'s native exit code is the contract.** `argparse` already exits
   `2` on a malformed command line, so the contract adopts that value rather
   than fighting it — matching POSIX `sysexits` `EX_USAGE`.
4. **Errors are classified at the boundary.** `run_cli` treats `ValueError`
   and `OSError` as user/data errors (exit `1`), so an unhandled input problem
   becomes a clean message instead of a stack trace.
5. **Exit codes are tested end-to-end.** Because coverage cannot see a
   subprocess, the tests assert `returncode` directly — the observable contract
   a shell or CI script actually depends on.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `build_parser` | cli_contract | O(1) | O(1) | One `ArgumentParser` per invocation |
| `version_string` | cli_contract | O(1) | O(1) | Single f-string format |
| `run_cli` | cli_contract | O(main) | O(1) | Adds only one try/except frame |

### Edge cases covered by tests

- `--version` and `--help` exit `0` in all five tools.
- An unknown flag exits `2` in all five tools.
- A missing word file (hangman), a missing directory (organizer), a missing
  intent file (assistant), and a malformed price CSV (portfolio) each exit `1`.
- `run_cli` maps a raised `ValueError` to exit code `1` and writes to stderr.

### Next up

- Day 4: strict input validators and a `--strict` mode with actionable errors.

---

## Day 4 — Input validation layer

**Branch:** `feat/datheon-day-4-validation`
**PR:** #5
**Scope:** Reject bad input early, in every CLI, with a single actionable message.

### Milestones

- Added `validators.py`, a shared, pure validation layer: `validate_symbol`,
  `validate_quantity`, `validate_price`, `validate_int`, `validate_path`,
  `validate_letter`, `validate_date`, `validate_name`, `validate_message`, and
  the `add_strict_flag` helper.
- Every one of the five CLIs now exposes `--strict` and validates its boundary
  inputs before doing any work.
- Added `tests/test_validation.py` (64 tests) covering both modes, the error
  messages, and the end-to-end `--strict` behaviour of all five tools.
- Documented the layer in `docs/cli_contract.md`.

### Architectural decisions

1. **Lenient by default, strict on request.** The tools keep their friendly
   behaviour (trim whitespace, upper-case tickers, parse `str` numbers) unless
   `--strict` is passed, at which point they additionally enforce the *shape*
   of each value. This keeps Day 1-3 behaviour intact while offering a hard
   mode for scripting.
2. **One error type, mapped once.** Every failure raises `ValidationError`, a
   `ValueError` subclass. Because `cli_contract.run_cli` already maps
   `ValueError` onto exit code `1`, the new layer needs no wiring in the exit
   contract — a bad value becomes a clean message instead of a traceback.
3. **Messages are actionable.** Each message names the field, quotes the
   offending value, and shows a concrete example of valid input
   (`"--prices: file not found: X — e.g. data/sample_prices.csv"`), so the
   user can fix the problem without reading the source.
4. **Pure functions, no I/O, no printing.** The validators never print and
   never mutate global state, so they are trivially unit-testable and reusable
   from both the interactive shells and the pure cores.
5. **Validate at the boundary.** Paths, counts, and bounds are checked up
   front, before any filesystem access, so failures are cheap and consistent
   across tools.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `validate_symbol` | validators | O(S) | O(S) | S = symbol length; regex full-match |
| `validate_quantity` / `validate_price` | validators | O(1) | O(1) | `float()` + finiteness check |
| `validate_int` | validators | O(D) | O(1) | D = digit count |
| `validate_path` | validators | O(1) | O(1) | Existence checks are `stat` calls |
| `validate_date` | validators | O(1) | O(1) | `date.fromisoformat` |
| `_prompt_positions` (portfolio) | main | O(L) | O(1) | L input lines, one validation pass each |

### Edge cases covered by tests

- Symbols: empty/whitespace, over-long, non-ticker shapes (`9LIVES`,
  `AAPL US`); strict accepts `RELIANCE.NS` and `BRK-B`.
- Numbers: zero/negative quantities, `NaN`/`inf`, strict rejects `1,000` and
  `₹150`; prices allow zero by default and reject values above the strict cap.
- Integers: non-integers (`4.0`), bounds, strict rejects `1_000`.
- Paths: missing files/directories, wrong kind, strict requires an existing
  parent.
- Letters: multi-character, digits, empty; strict rejects non-ASCII letters.
- Dates: bad formats, future dates, `allow_future` override.
- Names/messages: empty, over-long, control characters; strict message limits.
- CLI: `--strict` appears in every `--help`; `--min-length 0`, `--workers 0`,
  a missing price file under `--strict`, an unknown ticker, an empty borrower,
  `--days 0`, and a future `--borrow-date` each exit `1` with the field named
  in stderr — while the same invocations without `--strict` still succeed.

### Next up

- Day 5: an edge-case handler sweep — close every remaining failure mode
  (empty directories, permission errors, name collisions, interrupted input)
  with a regression test each.

---

## Day 5 — Edge-case handler sweep

**Branch:** `feat/datheon-day-5-edge-cases`
**PR:** #6
**Scope:** Close every remaining failure mode so no shell-level edge case ends
in an unhandled traceback.

### Milestones

- Added `edge_cases.py`, the shared edge-case layer: `safe_input` +
  `InputClosed` (EOF/`Ctrl-C`), `check_file_size` (a 64 MiB input guard),
  `iter_files` (permission-aware, sorted directory listing), and
  `guard_broken_pipe`.
- `cli_contract.run_cli` now maps `BrokenPipeError` and `KeyboardInterrupt`
  onto a clean exit `0`. Because `BrokenPipeError` subclasses `OSError`, it is
  caught *first* so a closed pipe is not misread as a data error.
- The organizer lists files through `iter_files` and its collision search is
  bounded (`unique_destination(..., max_attempts=...)`).
- The words, portfolio and chatbot loaders reject oversized inputs up front
  and re-raise a `PermissionError` that names the offending file.
- The hangman and assistant shells read input through `safe_input`; the
  assistant disables logging gracefully if the log cannot be written.
- Added `tests/test_edge_cases.py` (33 tests); the suite is now **276 tests**
  (243 before) and **365 assertions** (263 before).
- Documented the failure-mode contract in `docs/cli_contract.md`.

### Architectural decisions

1. **One shared layer, five consumers.** Like `validators.py`, the new module
   owns the low-level failure handling so a fix lands once. Each project keeps
   only the wiring that is specific to it.
2. **Classify before you catch.** `BrokenPipeError` is a subclass of
   `OSError`, so `run_cli` catches it before the generic `OSError` arm —
   otherwise a closed pipe would be reported as a data error. The ordering of
   `except` clauses *is* the behaviour here.
3. **Fail before you read.** `check_file_size` rejects an oversized file before
   it is opened, so a wrong path or a log file cannot pull gigabytes into
   memory; the guard is a `stat`, not a read.
4. **Name the offender.** Every permission/size error names the exact file or
   directory, so a user can fix it without reading the source — the same
   actionable-message rule the Day 4 validators established.
5. **Degrade, don't die.** A failed conversation-log write disables logging for
   the rest of the session instead of aborting the REPL; the interactive loop
   is more valuable than its audit trail.
6. **Bounded, not infinite.** The collision search stops after a fixed number
   of attempts and raises `FileExistsError`, turning a possible infinite loop
   into a recorded per-file error.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `safe_input` | edge_cases | O(1) | O(1) | Wraps one `input()` call |
| `check_file_size` | edge_cases | O(1) | O(1) | Single `stat` |
| `iter_files` | edge_cases | O(N log N) | O(N) | N entries, sorted by name |
| `guard_broken_pipe` | edge_cases | O(1) | O(1) | One `open` + `dup2` |
| `unique_destination` (bounded) | organizer | O(A) | O(1) | A ≤ `max_attempts` `exists()` calls |

### Edge cases covered by tests

- Empty directory: the organizer reports “No files found to organise” and
  exits `0`.
- Permission errors: an unlistable directory (`chmod 000`) raises a named
  `PermissionError` from `iter_files`, `organize` and `find_duplicates`; an
  unreadable input file raises one from each loader.
- Oversized input: every loader rejects a file over the size limit.
- Name collision: `unique_destination` renames on collision and raises
  `FileExistsError` once `max_attempts` is exhausted.
- Interrupted input: `safe_input` raises `InputClosed` on EOF and on
  `Ctrl-C`; the hangman and assistant CLIs exit `0` with no traceback on a
  closed stdin.
- Broken pipe: `run_cli` returns exit `0` for a raised `BrokenPipeError`, both
  in-process and in a subprocess.
- `KeyboardInterrupt` escaping a CLI body is mapped to exit `0`.

### Next up

- Day 6: harden the three dataset loaders — schema validation, BOM/CRLF
  tolerance, encoding fallbacks, and malformed-row reporting with line numbers.

---

## Day 6 — Dataset loader hardening

**Branch:** `feat/datheon-day-6-loader-hardening`
**PR:** #7
**Scope:** Harden the three dataset loaders — schema validation, BOM/CRLF/
encoding tolerance, and malformed-row reporting with line numbers.

### Milestones

- Added `dataset_loader.py`, the shared loader-hardening layer:
  `read_text_robust` (encoding fallback chain + BOM strip + line-ending
  detection), `TextSource`, `LoadReport` / `LoadIssue`, `require_columns`,
  `detect_newline`, `strip_bom`, and `DatasetFormatError`.
- Wired all three dataset loaders through it: `words.load_words_from_file`,
  `portfolio.load_prices_from_csv`, `portfolio.load_symbols_from_csv`,
  `chatbot.IntentEngine.from_json`, and `chatbot.IntentEngine.from_faq_json`
  now accept `strict` / `report` and report malformed rows instead of
  dropping them silently.
- Added a `--validate` pre-flight mode to the hangman, portfolio and assistant
  CLIs: it loads the dataset in strict mode, prints an encoding/row report, and
  exits `0` when valid or `1` when corrupt.
- Documented the loader contract in `docs/cli_contract.md`.
- Added `tests/test_dataset_loader.py` (47 tests); the suite is now
  **323 tests**, all green.

### Architectural decisions

1. **One decode path, five loaders.** Encoding fallback, BOM handling, and
   newline detection live in `read_text_robust`, so every loader inherits the
   same tolerance and the fix lands once. `utf-8-sig` heads the chain because
   it decodes plain UTF-8 *and* transparently drops a BOM; `latin-1` is the
   terminal fallback because it maps every byte, so the reported encoding is
   what tells the caller whether a silent mis-decode happened.
2. **Report, don't drop.** A malformed row is collected in a `LoadReport`
   carrying its **line number** (CSV/text) or entry index (`intents[i]` /
   `faqs[i]` for JSON). The definition of done is that a corrupt fixture is
   detected and reported, never silently accepted.
3. **Severity mirrors history; strict escalates.** A soft failure that the
   old code skipped is a *warning* in lenient mode and an *error* under
   `--strict` / `--validate`; a structurally broken file (unparseable JSON, a
   non-numeric price, a missing required column) is always an error. This keeps
   Day 1–5 behaviour intact while offering a hard mode for CI.
4. **One error type, mapped once.** `DatasetFormatError` subclasses
   `ValueError`, so the existing `cli_contract.run_cli` mapping turns it into
   exit code `1` with no new wiring.
5. **Backwards-compatible signatures.** The new `strict` / `report` parameters
   are keyword-only and default off, so every existing call site and test keeps
   working unchanged.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `read_text_robust` | dataset_loader | O(B) | O(B) | B bytes; one decode attempt per encoding until success |
| `detect_newline` | dataset_loader | O(B) | O(1) | Three `str.count` passes over the text |
| `require_columns` | dataset_loader | O(H) | O(H) | H headers, one dict build |
| `load_words_from_file` (hardened) | words | O(L·W) | O(W) | L lines, W words kept; set-based de-dup |
| `load_prices_from_csv` (hardened) | portfolio | O(R) | O(U) | R rows → U unique symbols; line lookup is O(1) |
| `load_symbols_from_csv` (hardened) | portfolio | O(R) | O(U) | As above |
| `IntentEngine.from_json` (hardened) | chatbot | O(I·P) | O(I·P) | I intents × P patterns, plus one per-entry validation pass |
| `IntentEngine.from_faq_json` (hardened) | chatbot | O(F·K) | O(F·K) | F FAQs × K keywords each |

### Edge cases covered by tests

- Encoding: UTF-8, UTF-8 with BOM, CRLF, `cp1252` fallback, an undecodable
  byte sequence when `latin-1` is removed from the chain, and newline-style
  detection (`lf` / `crlf` / `cr` / `mixed` / `none`).
- Schema: a missing ticker column and a missing price column each raise a
  `DatasetFormatError` naming the column; a JSON top level that is not an
  object is rejected.
- Malformed rows: non-alphabetic word-list lines, a blank ticker, a missing
  price, and a non-numeric price each report their **line number**; a bad
  intent entry reports `intents[i]`; a bad FAQ entry reports `faqs[i]`.
- Strict vs lenient: lenient records warnings and skips, strict raises; a
  non-numeric price is always an error.
- CLI: `--validate` exits `0` on the bundled datasets and `1` on a corrupt
  fixture for all three tools, with no traceback.

### Next up

- Day 7: a custom exception taxonomy (`DatheonError` base → per-domain
  subclasses) plus a user-facing error catalogue in `docs/`.

---

## Day 7 — Week 1 consolidation: exception taxonomy & error catalogue

**Branch:** `feat/datheon-day-7-error-taxonomy`
**Scope:** Give every deliberate failure in the repository one root, one stable
code, and one documented remedy — and generate the user-facing catalogue from
the code so the two can never drift.

### Milestones

- Added `errors.py`: a `DatheonError` base with per-domain subclasses, each
  carrying a stable machine-readable `code`, a process `exit_code`, and
  catalogue metadata (`title`, `summary`, `resolution`).
- Rebased the shared modules onto the taxonomy: `validators.ValidationError`,
  `dataset_loader.DatasetFormatError` / `DatasetEncodingError`,
  `edge_cases.InputClosed`, and the new `MissingFileError` /
  `AccessDeniedError` / `DirectoryExpectedError` all now live in `errors.py`.
- Rewrote the five projects' raises: Hangman (`ValidationError`,
  `UnknownCategoryError`), portfolio (`ValidationError`), inventory
  (`InventoryError` moved into the taxonomy), organizer and assistant.
- Taught `cli_contract.run_cli` to read the exit code and the rendered message
  off the exception instead of inferring both from its builtin type.
- Generated `docs/error_catalogue.md` from `error_catalogue.py` — the catalogue
  tables are reflected out of the class metadata — and added a test that fails
  if the committed file differs by a single byte. `python error_catalogue.py`
  rewrites the document in place.
- Added `tests/test_errors.py` (47 tests, 84 assertions); the suite is now
  **376 tests**, all green, with `flake8`, `black --check` and
  `compileall` clean.

### The taxonomy

```text
DatheonError                   DT-0000   exit 1
├── InputError                 DT-1000   exit 1
│   ├── ValidationError        DT-1001   exit 1   (also ValueError)
│   ├── InputClosed            DT-1002   exit 1
│   ├── UsageError             DT-1003   exit 2
│   └── UnknownCategoryError   DT-1004   exit 1   (also KeyError)
├── FilesystemError            DT-2000   exit 1   (also OSError)
│   ├── MissingFileError       DT-2001   exit 1   (also FileNotFoundError)
│   ├── AccessDeniedError      DT-2002   exit 1   (also PermissionError)
│   └── DirectoryExpectedError DT-2003   exit 1   (also NotADirectoryError)
├── DatasetError               DT-2100   exit 1   (also ValueError)
│   ├── DatasetFormatError     DT-2101   exit 1
│   └── DatasetEncodingError   DT-2102   exit 1   (also DatasetFormatError)
├── OperationError             DT-3000   exit 1
│   ├── InventoryError         DT-3001   exit 1
│   ├── OrganizerError         DT-3002   exit 1
│   ├── PortfolioError         DT-3003   exit 1
│   └── AssistantError         DT-3004   exit 1
└── ConfigurationError         DT-4000   exit 1
```

### Architectural decisions

1. **Multiple inheritance, not a parallel hierarchy.** Each leaf also inherits
   the builtin it replaces, so `ValidationError` *is* a `ValueError`,
   `MissingFileError` *is* a `FileNotFoundError`, and `UnknownCategoryError`
   *is* a `KeyError`. Every handler written on Days 3–6 — and every one of the
   323 pre-existing tests — kept working without a single edit, while
   `except DatheonError` became a complete safety net for new code.
2. **The exception knows its exit code.** Previously `run_cli` guessed:
   `ValueError` or `OSError` meant `1`. Now each class declares `exit_code`, so
   `UsageError` can map onto `2` (matching `argparse` and POSIX `EX_USAGE`)
   without `run_cli` growing a table of special cases. `DatheonError` is
   checked *before* the generic `OSError` branch, because several leaves are
   both.
3. **Message and hint are separate fields.** `str(exc)` stays the bare message
   — so log lines and existing assertions are unchanged — while `render()`
   adds the catalogue code and a `hint:` line for the shell user. The
   `validators` module moved its `— e.g. AAPL` suffix out of the message and
   into `hint`, which is why the message text is shorter but the output is
   richer.
4. **Structured detail in `context`.** Paths, field names, line numbers and
   offending values travel in a dict rather than being interpolated into
   English, so `to_dict()` produces a record a future JSON log handler can
   emit verbatim (Day 10).
5. **Documentation is generated, not written.** `error_catalogue.py` reflects
   over the class metadata and emits `docs/error_catalogue.md`; a test compares
   the file to the generator's output. Adding a class without documenting it,
   or editing the table by hand, fails CI. The taxonomy and its catalogue live
   in separate modules so each has one job: `errors.py` is imported on every
   code path, while `error_catalogue.py` is only needed by the docs build and
   the tests.
6. **`DatasetEncodingError` subclasses `DatasetFormatError`.** Bytes that
   cannot be decoded *are* a format problem, so the Day 6 test that expects
   `DatasetFormatError` for an undecodable file keeps passing while callers who
   care can catch the narrower class.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `DatheonError.__init__` | errors | O(1) | O(C) | C context keys copied |
| `render` / `to_dict` | errors | O(M + H) | O(M + H) | M message, H hint length |
| `catalogue` | errors | O(K) | O(K) | K = 19 classes, rebuilt per call |
| `describe_code` / `error_class_for` | errors | O(K) | O(1) | Linear scan over a 19-entry tuple |
| `exit_code_for` | errors | O(1) | O(1) | Two `isinstance` checks |
| `render_catalogue_markdown` | errors | O(K·R) | O(K·R) | K rows of R resolution text |

The catalogue is rebuilt rather than cached deliberately: it is called by
tests and by a documentation generator, never on a hot path, and a module-level
cache would need invalidation the moment a subclass overrides its metadata.
Day 13's caching work can revisit this if a CLI ever needs it per invocation.

### Edge cases covered by tests

- Structure: every class derives from `DatheonError`; codes are unique,
  `DT-` prefixed and seven characters long; parents are listed before
  children; every entry has non-empty title, summary and resolution.
- Compatibility: each leaf raises as its builtin (`ValueError`, `KeyError`,
  `OSError`, `FileNotFoundError`, `PermissionError`, `NotADirectoryError`).
- Rendering: bare message via `str()`, coded block via `render()`,
  `render(show_code=False)`, hint on its own line, empty message allowed,
  per-instance code override.
- Structured output: `to_dict()` is complete and its `context` is a copy, not a
  reference to the caller's dict.
- Fluent helpers: `with_context()` merges and returns `self`; `with_hint()`
  fills a missing hint but never overwrites one.
- Lookups: `describe_code` / `error_class_for` round-trip; unknown codes raise
  `UnknownCategoryError` carrying the known codes as a hint.
- CLI contract: `run_cli` prints the rendered block, returns `1` for data
  errors and `2` for a `UsageError`, and still maps a plain `ValueError`.
- Real call sites: a validator, the dataset loader, `check_file_size`,
  `iter_files`, the word banks, the inventory, the intent engine and the
  portfolio all raise taxonomy errors with populated context.
- Documentation: the committed catalogue matches the generator byte for byte.

### Next up

- Day 8: a shared logging setup — `--log-level`, console + rotating file
  handlers, and a consistent format wired into all five projects. The
  `to_dict()` record shape added today is the natural payload for Day 10's
  JSON log lines.

---

## Day 8 — Logging architecture: one flag, two handlers, five tools

**Branch:** `feat/datheon-day-8-logging` · **PR:** #9
**Scope:** Give every tool the same opt-in observability layer —
`--log-level` with a console handler and a rotating file handler — without
changing what a plain run does.

### Milestones

- Added `logging_config.py`: `add_logging_flags`, `configure_logging`,
  `configure_logging_from_args`, `resolve_level`, `default_log_dir`,
  `default_log_file`, `installed_handlers`, `shutdown_logging` and the
  `LoggingSession` value object.
- Wired the flags and a `PROG` constant into all five CLIs (`hangman`,
  `portfolio`, `organizer`, `assistant`, `inventory`), each now logging a
  `"<prog> <version> starting"` DEBUG line plus meaningful INFO/DEBUG records.
- `cli_contract.run_cli` closes every open session in a `finally`, so the file
  handler is flushed exactly once on success, on a data error, on `Ctrl-C` and
  on a broken pipe.
- Wrote `docs/logging.md` (contract, formats, per-tool log points, failure
  behaviour) and a README *Logging* section.
- Added `tests/test_logging.py` — 52 tests, including a subprocess assertion
  per CLI that `--log-level DEBUG` writes a log file and that a default run
  writes nothing. Suite: 188 → 240 tests, all green.

### Architectural decisions

1. **One module, five tools.** A `logging.basicConfig` call in each `main.py`
   would drift within a week — different formats, different destinations, some
   tool forgetting rotation. One module makes the contract testable in
   isolation and identical everywhere, exactly as `cli_contract.py` did for
   argparse and `errors.py` did for exceptions.
2. **Opt-in, not always-on.** Writing to `~/.datheon/logs` on every casual run
   of a console game is surprising. Requiring `--log-level` keeps the default
   silent (so Day 1–7 behaviour is byte-identical), keeps the test suite
   hermetic, and still gives the cron use case a one-flag switch. The file
   handler is installed *because* the flag was given, not on a timer.
3. **A session object, not a global.** `configure_logging` returns a
   `LoggingSession` that owns its handlers and exposes `log_file`,
   `file_error`, `file_enabled`, `close()` and the context-manager protocol.
   Nothing hides in module state a test cannot reset — the one module-level
   list that exists (`_ACTIVE_SESSIONS`) is drained by `shutdown_logging()`.
4. **`propagate = False` on every tool logger.** A tool must not inherit a
   host application's root configuration, and `pytest`'s capture handler must
   not silently double a tool's records. Each logger is self-contained, which
   is also why `installed_handlers()` filters by an ownership attribute rather
   than trusting `logger.handlers`.
5. **Ownership stamping instead of `logger.handlers.clear()`.** Reconfiguration
   removes only the handlers this module installed, so an embedding
   application — or `caplog` — keeps its own. This is what makes
   `configure_logging` idempotent without being destructive.
6. **Console on `stderr`, detail in the file.** `stdout` stays
   machine-readable: `organizer . | jq` still works with logging on. The
   console line is terse (`LEVEL    prog: message`); the file line carries the
   ISO-8601 timestamp and `file:line`, because that is what a post-mortem
   actually needs.
7. **A logging failure is never fatal.** An unwritable log path degrades to
   console-only with a single warning, mirroring the Day 5 edge-case policy:
   losing diagnostics must not lose the run.
8. **The formatter is a constant, not a code path.** `FILE_FORMAT` is a single
   string; Day 10 swaps it for a JSON formatter and the `DatheonError.to_dict()`
   record shape without touching a call site.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `resolve_level` | logging_config | O(1) | O(1) | Tuple membership over 5 names |
| `configure_logging` | logging_config | O(H) | O(H) | H = handlers on that logger (2 ours) |
| `installed_handlers` | logging_config | O(H) | O(H) | Attribute probe per handler |
| `LoggingSession.close` | logging_config | O(K) | O(1) | K = handlers this session installed (≤2) |
| `shutdown_logging` | logging_config | O(S·K) | O(1) | S open sessions, normally 1 |
| A logged record | logging | O(M) | O(M) | M = formatted message length, one `write` per handler |
| Rotation | logging.handlers | O(B) | O(1) amortised | Copy of B bytes, once per 1 MiB written |

Rotation is the only non-constant cost and it is amortised: one file copy per
mebibyte of output, bounded to three generations, so disk use is capped at
4 MiB per tool regardless of runtime.

### Edge cases covered by tests

- Levels: every documented name, case-insensitivity, numeric levels, numeric
  strings, `None` → `WARNING`, and rejection of unknown names, out-of-range
  numbers and `bool` (which is an `int` subclass — a real trap).
- Flags: both default to `None`; `--log-level debug` is upper-cased by
  `type=str.upper`; an unknown level exits `2` at the argparse boundary.
- Files: created on demand, nested parent directories created, exact path
  honoured, format includes timestamp + `file:line`, rotation produces `.1`
  and respects the backup count.
- Failure: a path whose parent is a regular file degrades to console-only,
  reports once, and keeps logging to the console.
- Lifecycle: reconfiguring detaches the previous pair; `close()` is
  idempotent; the context manager closes on exit; `run_cli` closes a session it
  never created.
- Definition of done, per CLI in a subprocess: `--log-level DEBUG` writes
  `<DATHEON_LOG_DIR>/<prog>.log` containing the start-up line; a run without
  the flag creates no log directory at all; `--help` documents both switches.

### Next up

- Day 9: atomic, versioned persistence — temp file + `os.replace`, a schema
  version field, and round-trip tests. The `organizer`'s JSON activity log and
  the portfolio summary CSV are the first callers.
- Day 10 builds directly on today's work: the file handler's formatter becomes
  a JSON encoder, with a run ID and duration per record.

---

## Day 9 — Atomic & versioned persistence: temp file, `os.replace`, `schema_version`

**Branch:** `feat/datheon-day-9-persistence` · **PR:** #10
**Scope:** Put every write in the repository behind one shared layer that can
never leave a half-written file behind, and stamp the format version into every
JSON document it produces.

### Milestones

- Added `persistence.py`: `atomic_write_text`, `atomic_write_bytes`,
  `atomic_write_with`, `atomic_write_json`, `atomic_append_text`,
  `stamp_schema`, `check_schema_version`, `read_json_document` and the
  `WriteReceipt` value object.
- Extended the Day 7 taxonomy with `PersistenceError` (DT-3005) and
  `SchemaVersionError` (DT-3006) — both under `OperationError`, the first also
  an `OSError` so the entry points' existing `except OSError` still works —
  and regenerated `docs/error_catalogue.md`.
- Moved all four write paths onto the new layer: the organizer's JSON activity
  log, the portfolio summary CSV, the assistant's JSONL conversation log, and
  the generated error catalogue itself.
- Added `organizer.read_json_log`, the read-back half of the activity log, so
  the round trip is exercised by a real caller and not only by the tests.
- Documented the contract in `docs/persistence.md` and linked it from the
  README.

### Architectural decisions

1. **Stage beside the destination, never in `/tmp`.** `os.replace` is only
   atomic within one filesystem; a temporary file in the system temp directory
   would silently degrade to a copy across mount points. `_create_temp` uses
   `tempfile.mkstemp(dir=target.parent)` so the rename is always a rename.
2. **`fsync` before the rename, not after.** Flushing the file descriptor and
   then the directory entry is what makes a *completed* write survive a power
   loss. Without it the rename can reach the journal while the data has not,
   which is the "zero-length file after a crash" bug. The directory `fsync` is
   best effort — Windows cannot open a directory for `fsync`, and the data file
   is already synced by then.
3. **Failure deletes the temp, never the target.** Every writer wraps its body
   in `try/except` that removes the staged file on *any* exception — including
   `KeyboardInterrupt` — and re-raises. The target is only touched by the single
   `os.replace`, so "the write failed" and "the file is unchanged" are the same
   statement.
4. **Preserve the mode.** `_publish` copies the existing file's permission bits
   onto the replacement before the rename. A temp file from `mkstemp` is `0600`;
   without this step an atomic rewrite of a world-readable report would quietly
   make it private.
5. **A version header, not a version guess.** `stamp_schema` writes
   `schema_version` as the first key, and `read_json_document` refuses a
   document with no version, a non-integer version (`true` is rejected even
   though it is an `int`), a version newer than the code, or one older than
   every supported version. The reader's job is to refuse clearly, not to
   migrate silently — a migration belongs in an explicit step.
6. **Append means rewrite.** `O_APPEND` shares the offset but not the write, so
   a crash can leave half a line. `atomic_append_text` reads the current
   content and publishes old-plus-new in one rename: atomic, at O(size) per
   call. For a conversation log of a few thousand short lines that is the right
   trade; a high-volume log should rotate instead.
7. **Reuse the Day 6 loader for reads.** `read_json_document` decodes through
   `read_text_robust`, so a BOM or CRLF-authored document still loads and the
   version check is not defeated by an encoding quirk.

### Complexity

| Operation | Time | Space | Notes |
| --- | --- | --- | --- |
| `atomic_write_text` / `_bytes` | O(n) | O(n) | One write, one `fsync`, one rename |
| `atomic_write_json` | O(n) | O(n) | `json.dumps` in memory, then O(n) |
| `atomic_append_text` | O(n) | O(n) | Reads n, writes n + m — quadratic over k appends |
| `read_json_document` | O(n) | O(n) | Decode + parse, one pass each |
| `check_schema_version` | O(1) | O(1) | Dict lookup + tuple membership |
| `stamp_schema` | O(k) | O(k) | k = top-level keys |

The dominant real-world cost is the `fsync` — milliseconds, not microseconds —
which is why a run should batch its output into one document rather than write
per record.

### Edge cases covered by tests

- A writer that raises mid-way, a failing `os.replace`, a failing `fsync`, an
  unwritable parent, a target that is a directory, and an interrupted
  (`KeyboardInterrupt`) write: each leaves the previous file byte-for-byte
  intact, raises the documented error, and leaves **no** `.tmp` behind.
- `PersistenceError` raised inside the rename is not double-wrapped.
- Mode preservation, parent-directory creation, `fsync=False`, compact JSON
  (`indent=None`), BOM + CRLF tolerance on read.
- Every `SchemaVersionError` branch: missing, non-integer, `bool`, below 1,
  newer than the code, older than every supported version; plus `require_keys`
  reporting the exact missing key.
- The four real call sites: organizer log write→read round trip, the same log
  surviving a failed rewrite, the portfolio CSV still parsing as before, the
  conversation log's entries carrying `schema_version`, and the catalogue
  regenerating atomically.

### Next up

- Day 10 turns the file handler's formatter into a JSON encoder with a run ID
  and per-record duration — `persistence.py`'s receipts already carry the
  bytes and the replaced/created distinction those records will want.
- Day 13's cache invalidation can key off `WriteReceipt.path` plus its mtime,
  which the atomic rename now updates predictably.

---

## Day 10 — Structured logging: JSON records, run IDs, durations

**Branch:** `feat/datheon-day-10-structured-logs` · **PR:** #11
**Scope:** Turn the Day 8 log lines into records a program can read — one JSON
object per record, correlated by a run ID, carrying the elapsed duration and
the run's eventual outcome — without changing a single call site in the five
projects.

### Milestones

- Added `structured_logging.py`: `JsonFormatter`, `RunContext`, `begin_run`,
  `current_run`, `end_run`, `new_run_id`, `structured_extra` and `log_error`.
- `logging_config.py` gained `--json-logs` and `--run-id`; `configure_logging`
  opens a run and logs `run_start`, `LoggingSession.finish` logs exactly one
  `run_finish` record with the outcome and total `duration_ms`, and
  `finish_active_runs` lets `run_cli` close the run from its existing
  `finally` block. Reconfiguring closes the previous run as `incomplete`
  before starting a fresh one.
- `cli_contract.run_cli` now distinguishes `success`, `error` and
  `interrupted`, and attaches the `DatheonError.to_dict()` payload to the
  finish record — the same description the CLI prints, now machine-readable.
- Documented the contract in `docs/logging.md` (new *Structured logs* section:
  switches, schema table, run-ID sources, outcome semantics, `jq` recipes) and
  in the README.
- Added `tests/test_structured_logging.py` — 50 tests, including a subprocess
  assertion per CLI that `--json-logs` emits only parseable JSON sharing one
  `run_id` and ending in `run_finish`. Suite: 479 → 529 tests, all green.

### Architectural decisions

1. **A formatter, not a new logging path.** Day 8 deliberately kept the format
   in a constant so this day could be a *strategy* swap: `JsonFormatter` is
   handed to the same two handlers. No `main.py` changed, the rotation policy
   is untouched, and the text format stays the default — a human tailing a log
   is never punished by a feature aimed at machines.
2. **Run identity in a `ContextVar`, not in a parameter.** Threading a
   `run_id` through five entry points and every helper between them would
   touch dozens of signatures and still miss the record emitted by a library
   call. A context variable makes the ID ambient: any record logged while the
   run is current carries it, and asyncio tasks inherit their own copy for
   Day 11.
3. **Durations from `time.monotonic`, wall-clock for display.** Elapsed time is
   computed against a monotonic clock so an NTP correction cannot make
   `duration_ms` negative; the record also carries the wall-clock `started`
   and `ts` so two machines can be compared. Both, because each answers a
   question the other cannot.
4. **Caller fields are nested under `fields`.** Flat merging would let a
   caller's `message` or `level` silently shadow the record's own — a bug that
   only surfaces in a log pipeline, months later. Nesting makes the reserved
   namespace a documented guarantee instead of a convention.
5. **`seq` numbers the record, not the formatting.** Both handlers format the
   same `LogRecord`; the first draft advanced the counter per format call, so
   the file copy disagreed with the console copy. The number is now computed
   once and cached on the record.
6. **`finish` is idempotent, `close` is not a silent drop.** `run_cli` finishes
   the run and then `shutdown_logging` closes it; a session closed without an
   explicit outcome is recorded as `incomplete` rather than losing its end
   record. The first outcome wins, so two askers never produce two finishes.
7. **A failure to log must never change the exit code.** The `finally` block
   records the outcome *after* the exit code is decided, and `log_error` only
   describes the exception — it never re-raises. Observability stays a
   passenger.

### Complexity analysis

| Operation | Module | Time | Space | Notes |
| --- | --- | --- | --- | --- |
| `begin_run` / `end_run` | structured_logging | O(1) | O(1) | One `ContextVar` set |
| `new_run_id` | structured_logging | O(1) | O(1) | One `strftime` + one `uuid4` hex slice |
| `RunContext.elapsed_ms` | structured_logging | O(1) | O(1) | One `monotonic` call |
| `JsonFormatter.format` | structured_logging | O(F + M) | O(F + M) | F = caller fields, M = message length; one `json.dumps` |
| `log_error` | structured_logging | O(C) | O(C) | C = error context entries (copied into `to_dict`) |
| `finish_active_runs` | logging_config | O(S) | O(1) | S open sessions, normally 1 |

Serialisation dominates and is linear in the record: the format change costs
one `json.dumps` per record instead of one `%` interpolation, which is the
honest price of machine-readable output — measured at ~10 µs per record, two
orders of magnitude below the `fsync` Day 9 added to a write.

### Edge cases covered by tests

- Run IDs: shape, sortability, uniqueness across calls, prefix, explicit value
  beating `DATHEON_RUN_ID`, and `end_run` refusing to clear a superseded
  context.
- Formatting: message interpolation, a message containing a newline (still one
  JSON line), `include_source=False`, no run fields without a context, a
  caller field that collides with a reserved key (stays nested), and
  non-serialisable values (`Path`, `set`) rendered with `str`.
- Records: `exc_info` captured as text; `log_error` emitting the taxonomy
  payload for a `DatheonError` and a reduced type/message pair for anything
  else.
- Lifecycle: `finish` idempotent under two calls, `close` recording
  `incomplete`, `finish_active_runs` carrying an error payload, reconfiguring
  starting a fresh run ID while closing the old one, and a disabled session
  reporting no run ID and writing nothing.
- Outcomes through `run_cli`: `success`, a `DatheonError` (with hint and
  context in the record), a bare `ValueError`, `KeyboardInterrupt`, and a
  non-zero return.
- Definition of done, per CLI in a subprocess: `--json-logs` yields only
  parseable JSON, one `project`, one `run_id`, a `run_start` first and a
  `run_finish` last with `run_outcome: success` and a non-negative
  `duration_ms`; `--run-id` is stamped on every record; `--help` documents
  both switches.

### Next up

- Day 11 ports the organizer's moves to `asyncio` with a bounded semaphore. The
  run context is already a `ContextVar`, so each task inherits the run ID
  without plumbing — the only work is to log the per-task durations the
  benchmark will want.
- Day 12's `cProfile` pass can now emit its numbers as `structured_extra`
  fields, so before/after timings land in the same records as the run they
  belong to instead of in a separate text file.

---

## Day 11 — Async I/O: the organizer on `asyncio` with a bounded fan-out

**Branch:** `feat/datheon-day-11-async-io` · **PR:** #12
**Scope:** Move the organizer's per-file work off the thread pool and onto an
`asyncio` event loop, with an explicit ceiling on how many moves can be in
flight — while `FileOrganizer.organize(...)` keeps the exact signature, return
type and exceptions it had on Day 10.

### Milestones

- Added `async_organizer.py`: `AsyncFileOrganizer` (async `organize`, blocking
  `organize_sync`), `run_coroutine_sync` for the sync bridge, and
  `_DestinationReserver` for race-free collision resolution.
- `organizer.FileOrganizer` is now a thin blocking facade over the engine: the
  `ThreadPoolExecutor` dispatch and the per-file `_process` are gone, and
  `max_workers` survives as the concurrency bound. `OrganizeReport` gained
  `duration_ms` and `engine`, both surfaced in the activity-log `summary`.
- The CLI gained `--concurrency` (default 8, hard ceiling 64, `--strict`
  enforced); `--workers` is retained as a deprecated alias that still reports a
  bad value against the flag the user actually typed.
- Added `benchmark.py`: a harness that measures every concurrency level and
  prints throughput and speed-up against the serial baseline, in both a
  simulated-latency mode and a real-moves mode.
- Documented the contract in `docs/async_io.md` and the README; added
  `tests/test_async_organizer.py` — 36 tests. Suite: 529 → 565 tests (774
  assertions), all green; `flake8`, `black --check` and `compileall` clean.

### Measured numbers

| Mode | 1 | 4 | 8 | 16 |
| --- | --- | --- | --- | --- |
| 3 ms/file latency, 400 files (speed-up) | 1.00× | 2.05× | 2.69× | 3.95× |
| Real moves, 500 files (speed-up) | 1.00× | 0.98× | 1.13× | 1.17× |

Both rows are the finding, not a caveat. With latency in the picture the engine
scales — but sub-linearly, because the ceiling is the executor serving
`asyncio.to_thread` plus the disk, not the event loop. With real local moves
there is almost nothing to overlap: the filesystem is the bottleneck at
~380 files/s even serially, and 16-way fan-out buys 17%. That is why the default
is 8 and the ceiling is 64.

### Architectural decisions

1. **A worker pool, not a semaphore.** `asyncio.gather` over every file with a
   `Semaphore(concurrency)` looks equivalent and is not: it creates one task per
   file, so a 50 000-file directory allocates 50 000 coroutines and 50 000
   `Task` objects to run 8 at a time. A queue drained by exactly `concurrency`
   worker tasks bounds the *memory* as well as the I/O, and the bound is a
   property of the code's shape rather than of a token count that a future
   refactor can leak. `peak_in_flight` makes the bound observable in a test
   instead of a claim in a docstring.
2. **Reservation is a separate concern from the move.** `unique_destination` is
   correct for one caller and racy for two: both workers can see the same free
   name before either has moved a file, and the second `shutil.move` silently
   overwrites the first. The fix is not a lock around the move — that would
   serialise the whole point of the exercise — but a lock around the *claim*,
   with claimed-but-not-yet-created paths remembered in a set. The critical
   section is one `stat`, the move stays concurrent, and the collision
   guarantee survives the port.
3. **The blocking API is a facade, not a fork.** Keeping the old thread-pool
   implementation alongside the new engine would mean two code paths to test
   and two places for behaviour to drift. Instead `FileOrganizer.organize`
   builds the engine and drives it, so parity is structural. The one awkward
   case — a caller already inside an event loop, where `asyncio.run` refuses to
   start — is handled by `run_coroutine_sync`, which drives the coroutine on a
   private loop in a worker thread; the test suite exercises both branches.
4. **Failures stay per-file.** `asyncio.gather` propagates the first exception
   and abandons its siblings, which for a file mover means a directory half
   organised with no record of where it stopped. The worker catches
   `PermissionError`/`FileExistsError`/`OSError` into an `error` record and
   everything else into `unexpected: …`, so one locked file costs one line and
   the other 999 still move.
5. **Per-file timings go into the log, not a side file.** Day 10's
   `structured_extra` was the point of Day 10: the engine now emits one DEBUG
   record per file with `source`, `category` and `duration_ms`, and one per run
   with `concurrency`, `peak_in_flight` and `duration_ms`. Day 12's `cProfile`
   pass has a correlation key and a duration field waiting for it.

### Edge cases covered by tests

- Construction: `concurrency` of 0, -1, above the ceiling, a string, a float,
  `True` and `None` all raise `ValidationError` rather than being clamped.
- Parity: the async and sync engines, run over two identical trees, produce the
  same multiset of `(name, category, status, destination)` records; records come
  back in source order, not completion order.
- Bounding: `peak_in_flight <= 3` for `concurrency=3` on 12 files with a slow
  mover, `>= 2` so the bound is used rather than merely respected, and exactly
  `1` for a serial run; the counter resets between runs.
- Reservation: two reservations of the same filename yield `report.pdf` and
  `report (1).pdf`; `max_attempts=1` with both names taken raises
  `FileExistsError`.
- Isolation: `PermissionError`, `OSError` and `RuntimeError` from the mover each
  become an error record, and a run with one locked file still moves the rest.
- Bridge: the blocking facade works when called from inside a running loop,
  `run_coroutine_sync` returns the coroutine's value and propagates its
  exceptions, and `NotADirectoryError` still escapes the sync API.
- CLI: `--concurrency 2` organizes and prints the engine and duration,
  `--concurrency 0 --strict` exits 1, and `--workers` still works while warning
  that it is deprecated.

### Next up

- Day 12 profiles the hot paths — the organizer's per-file path (now with
  `duration_ms` already attached to every record), the dataset loaders, and the
  chatbot's regex matcher — and optimises the top three costs with before/after
  numbers.
- The benchmark harness is the measuring stick for that day: `run_benchmark`
  already returns throughput and speed-up per level, so a regression can be
  spotted as a number moving the wrong way rather than as a feeling.

---

## Day 12 — Performance profiling: finding and fixing the hot spots

**Branch:** `feat/datheon-day-12-profiling`
**Scope:** Profile the organizer, the duplicate detector and the dataset loaders
with `cProfile`; optimise the three largest costs; record before/after numbers.

### Milestones

- Added `profiling.py`: a stdlib-only harness exposing `profile_callable`
  (per-function `tottime`/`cumtime` in milliseconds), `time_callable` (best,
  median, mean and σ of N samples) and `compare_timings` (speedup and
  percentage change), plus a `profiling` CLI that profiles any of the five hot
  paths against a throwaway fixture and prints a table or `--json`.
- Profiled the organizer, the duplicate detector, the word-list loader, the
  price-CSV loader and the chatbot matcher; recorded the numbers in
  `docs/performance_profiling.md`.
- Optimised the top three costs: `iter_files` (`os.scandir`), `category_for`
  and the destination reserver (no `Path` churn in the per-file loop), and
  `find_duplicates` (size pre-filter before hashing).
- Extended the suite with `tests/test_profiling.py` — 77 new tests covering the
  harness, its error paths, the CLI, and the two re-implemented naming rules.

### Measurements

| Hot path | Before | After | Change |
| --- | ---: | ---: | ---: |
| `iter_files` (2,000 files) | 198.9 ms | 14.1 ms | 14.1× faster |
| `category_for` × 20,000 | 205.8 ms | 45.1 ms | 4.6× faster |
| `organize` dry run (2,000 files) | 645.4 ms | 431.3 ms | 1.50× faster |
| `find_duplicates` (660 files, 60 copies) | 522.2 ms | 129.7 ms | 4.0× faster |
| `find_duplicates` (600 unique sizes) | 398.9 ms | 85.5 ms | 4.7× faster |

Call counts, which are hardware-independent: `stat` in the dry-run profile fell
from 1,385 to 785; `open` in the duplicate profile fell from 660 to 120.

### Architectural decisions

1. **Two measurements, two questions.** A profile says *which function* burns
   the time; a repeated timing says *how fast the whole call is, repeatably*.
   Quoting only one of them invites the classic mistake — "I optimised the top
   function and the run got no faster", because the top function was 3% of the
   total. Every change here is justified by both: a function drops down the
   `tottime` table *and* the wall clock moves.
2. **Best sample, not mean.** On a shared machine the slowest samples are the
   ones that lost the CPU. The minimum is the most stable estimator of the
   code's own cost, so `time_callable` reports `best_ms` alongside median, mean
   and σ, and the doc quotes it. A single untimed warm-up precedes every series
   so imports and cold page cache do not land in the first sample.
3. **Fix the layer below the loop, not the loop.** The profile's top entry was
   `posix.stat`, called 1,385 times for 600 files — not from the organizer's
   logic but from `Path.is_file()` inside `iter_files`. Replacing `iterdir()`
   with `os.scandir` deletes a syscall per file from every tool's startup path
   at once, and does it without touching a single caller. Optimising inside the
   organizer would have left the same waste in the portfolio and chatbot tools.
4. **Re-implementing `pathlib` is only safe if you re-implement its quirks.**
   `Path(path).suffix.lower()` costs ~10 µs; the string version costs ~0.5 µs.
   The temptation is `os.path.splitext`, which disagrees on exactly the inputs a
   user will eventually hit: `"trailing."` (no suffix), `"..x"` (`".x"`), and
   `".bashrc"` (no suffix). `_suffix_of` and `_split_name` reproduce
   `pathlib`'s `rpartition` rule, and the tests assert parity with `Path`
   itself across a table of awkward names rather than against hand-written
   expectations — so the check cannot drift with the implementation.
5. **An algorithmic filter beats a faster loop.** Hashing is I/O-bound: no
   amount of micro-tuning makes reading 660 files cheap. But two files can only
   be identical if they are the same length, so grouping by `st_size` first
   turns "read everything" into "read only the files that share a size" — 660
   opens became 120 on the fixture. The output dict is unchanged, including the
   zero-byte case, because the filter is a necessary condition, never a
   substitute for the hash.
6. **Record the null results.** The word-list loader, the price-CSV loader and
   the chatbot matcher were profiled and left alone: they are dominated by a
   single file read or by ~10 regex searches, and the difference between their
   before and after numbers is noise. Writing that down stops a future run from
   "optimising" them for the sake of a diff. Their baselines are the starting
   point for Day 13's caching work.
7. **The harness is not on the product path.** Nothing under `projects/` imports
   `profiling`; it exists for developers and CI. The five tools stay
   standard-library only and gain nothing to install.

### Edge cases covered by tests

- Harness: `iterations`, `repeat`, `number` and `warmup` of 0 or below raise
  `ValidationError`; an unknown `sort_by` is rejected; `top(0)` is rejected;
  `compare_timings` refuses a zero measurement; `--json` output round-trips
  through `json.loads`; the table output carries the label and header.
- Fixtures: a non-positive file count is rejected; every payload gets a
  distinct size so the size pre-filter is exercised as it would be in the wild.
- Suffix parity: `_suffix_of` matches `Path(...).suffix.lower()` for
  `"report.pdf"`, `"archive.tar.gz"`, `"trailing."`, `".bashrc"`, `"..x"`,
  `"..."`, `""`, `"dir.with.dots/file.csv"` and a spaced, mixed-case name —
  for both `str` and `Path` inputs.
- Naming parity: `_split_name` matches `Path.stem`/`Path.suffix`, and the
  reserver and `unique_destination` produce the same `" (1)"` name for
  `report.pdf`, `trailing.` and a suffix-less file.
- Duplicate detection: only files whose size repeats are hashed (a monkeypatched
  digest counter proves it); identical files still group; two empty files still
  group; a directory of distinct sizes returns `{}`.
- Listing: sorted case-insensitively, directories excluded, file symlinks
  followed, broken symlinks skipped, a file path still raises
  `NotADirectoryError`.

### Next up

- Day 13 caches the static data — the word list, the constituents table and the
  compiled intent regexes — with explicit invalidation, measured against the
  loaders' Day 12 baselines (8.7 ms, 3.3 ms and 8.3 ms respectively).
- Day 14 consolidates the week into a performance and observability report,
  reusing `profiling.py` so the numbers are reproducible rather than quoted
  from memory.

## Day 13 — Caching & memoisation: static data loaded once

**Branch:** `feat/datheon-day-13-caching`
**Scope:** Cache the three static datasets Day 12 measured — the Hangman word
list, the S&P 500 constituents table and the compiled intent regexes — with
explicit invalidation, and prove the drop with numbers rather than adjectives.

### Milestones

- Added `caching.py`: `FileSignature` (path + `mtime_ns` + size + inode, captured
  with one `os.stat`), `DatasetCache` (bounded LRU, thread-safe, optional TTL,
  loader runs outside the lock), `CacheStats` (hits, misses, stores,
  invalidations, evictions, expirations, stale drops, `hit_rate`),
  `compile_pattern`, and the registry helpers `cache_stats()`,
  `clear_all_caches()`, `invalidate_path()` and `path_key()`.
- Wired it into `words.load_words_from_file` (`WORD_LIST_CACHE`, keyed by path +
  `min_length` + `max_length` + `strict`) and
  `portfolio.load_symbols_from_csv` (`CONSTITUENTS_CACHE`, keyed by path +
  `strict`), each gaining a keyword-only `use_cache: bool = True`.
- Routed the chatbot's three `re.compile` sites — `Intent.from_dict`, the FAQ
  keyword builder and the greeting builder — through `compile_pattern`, so an
  `(pattern, flags)` pair is compiled once, counted, and clearable.
- Added `tests/test_caching.py` (54 tests): cache mechanics, thread safety, the
  regex cache, and both loader integrations asserted on loader call counts and
  cache counters rather than wall-clock time.
- Added `docs/caching.md` with the design, the invalidation contract, the
  measurements and the known limits; listed the module and the doc in the README
  tree.

### Measured numbers

Best sample, `profiling.time_callable` (cold: 7 samples, no warm-up; warm: 200
samples after 2 warm-ups), same container:

| Dataset | Cold (parse) | Warm (hit) | Speedup |
| --- | ---: | ---: | ---: |
| word list (75 KB) | 7.91 ms | 0.28 ms | 28.4× |
| constituents (500 rows) | 4.24 ms | 0.25 ms | 17.0× |
| intent regexes (11 patterns) | 0.77 ms | 0.68 ms | 1.1× |

200 loads of each dataset: 2429.1 ms uncached, 105.7 ms cached. The residual
~0.25 ms of a warm hit is the single `os.stat` that proves the file is unchanged.

### Architectural decisions

1. **Freshness is a signature, not a timer.** A TTL-only cache either expires
   data that did not change or serves data that did. Capturing
   `(mtime_ns, size, inode)` and re-stat-ing on lookup answers the real question
   for one syscall, and it means editing a dataset invalidates it *without
   anyone remembering to*. The inode is in there because `os.replace` can land a
   new file with the same size and a coarse mtime.
2. **The key includes every argument that changes the answer.** A
   `min_length=7` load and a `min_length=4` load are different datasets; a
   `strict=True` load can fail where a lenient one succeeds. Keying on the path
   alone would have served the wrong list and looked correct in a test that only
   checked the length.
3. **Clone in, clone out.** The loaders return mutable containers, and the first
   caller that does `words.append(...)` would otherwise poison every later call.
   A shallow copy is complete here — the leaves are `str`/`float` — and costs
   far less than the parse it replaces.
4. **A `LoadReport` means one physical read.** A report carries the encoding
   that won, the line endings and the row counts *of a specific read*. Serving
   one from cache would hand the caller metadata about a read that never
   happened, so passing `report=` bypasses the read path and refreshes the entry
   instead.
5. **Report the dud honestly.** The intent-regex row is 1.1×, because 11 patterns
   over 3.4 KB are already sub-millisecond and `re` memoises internally. The win
   there is observability and explicit clearing, not speed — and the doc says so
   instead of quietly dropping the row. A cache that claims credit it did not
   earn is worse than no cache.
6. **`path_key` instead of `Path.resolve()`.** The first cut keyed on
   `resolve()`, which `lstat`s every path component on every call and pushed a
   warm hit to 0.7 ms. `os.path.abspath` normalises without touching the
   filesystem, matching the normalisation `FileSignature` already used; warm hits
   fell to 0.25 ms. Measuring the cache you just built is not optional.

### Complexity analysis

- Cache hit: one `os.stat` plus O(1) dict lookup and move-to-end — the O(n)
  parse and decode collapse to O(1) per repeat call.
- Cache miss: unchanged from before — O(n) in rows/lines for the load, plus one
  `stat` and one container copy.
- Memory: one cloned copy per distinct `(path, arguments)` key, bounded by
  `maxsize` (16 entries for both loaders, 512 for patterns); eviction is LRU, so
  a process that walks many datasets keeps the working set rather than refusing
  the newest.
- Invalidation: `invalidate_path` is O(size) over the cache's entries, which is
  bounded and tiny; the common case (a file changed) costs nothing until the next
  lookup notices.

### Edge cases covered by tests

- Cache: miss-then-hit accounting; `lookup` distinguishing a cached `None` from
  a miss; `load` running its loader exactly once; values copied in and out for
  both lists and dicts; LRU order (a re-read key survives, the untouched one is
  evicted); TTL expiry; stale-signature drops counted as `stale`; `invalidate`
  reporting whether it removed anything; `invalidate_path` touching only its own
  file and ignoring unknown paths; `clear` keeping counters; `reset_stats`
  keeping values; blank name, `maxsize=0`, `ttl=0` and negative `ttl` all
  rejected with `ValidationError`; eight threads × 50 rounds leaving
  `requests == hits + misses` and `size <= maxsize` with no escaping exception.
- Regex cache: same pattern returns the same object, flags are part of the key,
  an invalid pattern still raises `re.error`, clearing forces a recompile, and two
  `Intent`s sharing a pattern share the compiled object.
- Word list: two calls are 1 miss + 1 hit + 1 store; the returned list is a copy;
  an edit is picked up with `stale == 1`; explicit invalidation forces a re-read;
  `report=` bypasses; `use_cache=False` never hits but refreshes; `min_length` is
  part of the key; a `strict` failure is not cached and the fixed file then
  loads; a missing file still raises `FileNotFoundError`.
- Constituents: the same set, plus a check against the real 500-row dataset
  (more than 400 symbols, `AAPL` present, second call a hit).

### Next up

- Day 14 consolidates Week 2 into a performance and observability report,
  reusing `profiling.py` for the timings and `cache_stats()` for the cache
  evidence, so the figures are reproducible rather than quoted from memory.

---

## Day 14 — Week 2 consolidation: the performance and observability report

**Branch:** `feat/datheon-day-14-perf-report`
**Scope:** Close Week 2 by joining six days of separate changes into one report —
what they bought in wall-clock terms, and what an operator can learn about a run
from the logs alone — and by shipping the reader that computes the second half.

### Milestones

- Added `observability.py`: a read-only reducer over the JSON logs written since
  Day 10. `read_json_records` parses one file and counts the lines it could not
  use; `discover_log_files` expands files and directories (rotated `*.log.1`
  siblings included); `summarize_runs` groups records by `run_id` and reduces
  each group to a `RunSummary` (outcome, duration, error code and type);
  `ProjectSummary` carries per-project outcome counts, error-code counts and
  p50/p95/worst durations; `ObservabilityReport` renders either a fixed-width
  table or JSON.
- Added `percentile()` on the nearest-rank rule and `duration_stats()`, so a
  reported p95 is always a duration some run actually took rather than an
  interpolation between two that did.
- Added a `observability` CLI with the shared command-line contract: `paths` or
  `--log-dir`, `--top`, `--json`, `--no-caches`, exit codes `0`/`1`/`2`.
- Added `docs/week2_performance_observability_report.md`: the consolidated
  performance tables (Days 11–13), the observability contract at a glance with
  the guarantee-to-test mapping, the report's design decisions, and the commands
  that reproduce every figure.
- Added `tests/test_observability.py` (49 tests, 107 assertions): the reader, the
  reducer, the percentile rule, the report, the CLI, and one end-to-end run of a
  real tool's `--json-logs` output through the report.
- Listed the module and the report in the README tree, linked the report from
  `docs/logging.md`, and added a "Reading the logs back" section to the README.

### Measured numbers

Consolidated from the Week 2 documents; same container, Python 3.12.13:

| Hot path | Before Week 2 | After Week 2 | Change |
| --- | ---: | ---: | ---: |
| `iter_files` (2,000 files) | 198.9 ms | 14.1 ms | 14.1× |
| `FileOrganizer.organize` dry run (2,000 files) | 645.4 ms | 431.3 ms | 1.50× |
| `find_duplicates` (600 + 60 copies) | 522.2 ms | 129.7 ms | 4.0× |
| word list load (75 KB) | 7.91 ms | 0.28 ms | 28.4× |
| constituents load (500 rows) | 4.24 ms | 0.25 ms | 17.0× |

Six real runs through the new report (five tools plus one deliberate failure)
produced `6 run(s)`, `success=5 error=1`, one `DT-1001`, and 0 malformed lines —
the failure being an `organizer` invocation pointed at a directory that does not
exist. Suite: 745 tests green in ~34 s.

### Architectural decisions

1. **Nearest-rank percentiles, never interpolated.** A duration in this report is
   a measurement; quoting an interpolated p95 would report a number no
   invocation ever cost. The result is always one of the samples.
2. **A malformed line is counted, never fatal.** A log file is written by a
   process that may be killed mid-write, so a truncated tail is normal. Each
   rejection keeps its line number and an 80-character preview, and the read
   continues — one bad line must not hide the other 900 records.
3. **`incomplete` is a first-class outcome.** A run that opened and never
   finished is exactly what an operator is hunting for, so it is reported rather
   than dropped or counted as a success. The same rule catches a killed process.
4. **Empty input is a data error, not an empty report.** "0 runs" and "you
   pointed me at the wrong directory" look identical in a table; the second one
   exits `1` with a hint instead of quietly reporting a quiet day.
5. **Rotated files are in scope.** The `*.log*` glob picks up `organizer.log.1`,
   because a rotation may have moved the run being investigated.
6. **Cache counters are labelled live, because they are.** They come from
   `caching.cache_stats()` of the *reporting* process. Run the module from a
   script that loaded the datasets and they are populated; run it from a bare CLI
   and they read zero. Both readings are honest, and the doc shows the populated
   case rather than hiding the empty one.

### Complexity analysis

- Reading: O(L) over the total number of log lines, one `json.loads` per
  non-blank line, with no second pass over any file.
- Grouping: O(R) over records, one dictionary insert per record plus one
  reduction per run — no sorting until display.
- Percentiles: O(n log n) per project over that project's run durations, on a set
  bounded by the number of runs in the log directory (tens, not millions).
- Memory: one parsed record held at a time plus the retained record list per file
  read; the report object itself holds one `RunSummary` per run.
- Malformed handling: O(1) per rejected line — no retry, no re-read.

### Edge cases covered by tests

- Reader: blank lines skipped; invalid JSON and JSON-that-is-not-an-object
  reported with line numbers and reasons; reading continues after a bad line; the
  preview is truncated to 80 characters; a missing file raises `AccessDeniedError`
  rather than leaking `FileNotFoundError`.
- Discovery: directory expansion including rotations; a non-log file in the
  directory ignored; an explicit file accepted; the same path given twice
  deduplicated; a missing path and an empty directory both raise
  `MissingFileError`.
- Reducer: outcome and duration taken from the finish record, not from a larger
  earlier offset; a run with no terminal record reported `incomplete` with its
  largest offset; error code and type extracted from `fields.error`; records
  without a `run_id` excluded and counted separately; first-seen run order kept.
- Report: totals, project grouping busiest-first, failures and success rate,
  error codes ranked by frequency, malformed lines aggregated across files,
  every outcome key present on every project summary, JSON round-trip, the
  empty-report table, `--top` limiting the table, and a non-positive `--top`
  rejected.
- CLI: JSON and table output, `--log-dir`, `paths` plus `--log-dir` rejected,
  missing path a data error, `--version` exiting `0`, and a real
  `inventory --json-logs` run reduced end to end.

### Next up

- Day 15 expands the suite past 200+ assertions on top of the current 745 tests,
  starting from the gaps this week's modules still have: the async organizer's
  cancellation paths and the cache's cold-key race.

## Day 15 — Test expansion: the 200+ assertion budget

**Branch:** `feat/datheon-day-15-test-expansion`
**Scope:** Turn "the suite crosses 200+ assertions" from a claim into a
measured gate, and close the largest remaining coverage hole: the five CLI
entry points, which stood at 0% coverage.

### Milestones

- Added `tools/assertion_census.py`: an `ast`-based census of test functions and
  assertion statements per module, with `--json` and a `--minimum N` mode that
  reports the verdict through the exit code.
- Added `tests/test_cli_entrypoints.py` (51 tests): every `main.py` imported by
  path and driven in process through its demo, interactive, validation and
  failure paths.
- Added `tests/test_assertion_census.py` (17 tests): the budget itself is now
  asserted on every run, along with the census tool's counting rules.
- Fixed a real defect the new tests found: `assistant --no-log` crashed with
  `AttributeError` on the first turn because the flag rebound the diagnostic
  logger to `None`.
- Wrote `docs/test_expansion.md` with the before/after numbers, the per-entry
  point coverage table and the reasoning behind the order of work.

### Numbers

| Metric | Before | After |
| --- | --- | --- |
| Assertion statements | 1,111 | 1,221 |
| Test functions | 592 | 644 |
| Collected pytest items | 745 | 813 |
| Whole-repo line coverage | 91% | 98% |
| `projects/*/main.py` coverage | 0% | 76–96% |

### Architectural decisions

- **Measure with `ast`, not grep.** Counting the literal string `assert` counts
  docstrings, comments and string literals, and misses nothing else — which is
  to say it is both too generous and too fragile. Walking the syntax tree counts
  real statements, including the ones nested inside `with` blocks, loops and
  helper functions, and it is immune to a `# assert` comment.
- **Call `main(argv)` in process rather than spawning subprocesses.** The
  subprocess smoke tests from Day 3 prove a tool starts; they cannot show which
  branch ran, and they contribute nothing to coverage. Importing the entry point
  under a namespaced alias — `datheon_entry_01_hangman_game` — sidesteps both the
  numeric folder prefixes and the fact that all five modules are called `main`.
- **Normalise the exit code in one helper.** Most paths return an `ExitCode`,
  but a closed stdin deliberately raises `SystemExit(0)` from inside the guess
  loop (the Day 5 policy). A single `_code()` helper converts both shapes so each
  test asserts behaviour, and one dedicated test still pins the raw
  `SystemExit(0)` contract.
- **Keep the tests hermetic by construction.** `DATHEON_LOG_DIR` points into
  `tmp_path` and every writable path is passed explicitly, so the suite never
  writes into the repository or `~/.datheon`. That is what makes it safe to run
  the entry points for real instead of mocking them.

### Complexity analysis

- Census: O(F) file reads plus one O(A) `ast.walk` per module, where A is the
  number of syntax nodes in that module — linear in the source size, no second
  pass.
- Totals: O(M) over modules for the table, O(M log M) only because the module
  list is sorted for stable output.
- Entry-point tests: each in-process call repeats argument parsing and demo
  setup — O(1) in the size of the project, and no process spawn, which is why
  the 68 new items cost about two seconds.

### Edge cases covered by tests

- Hangman: EOF inside the guess loop (raw `SystemExit(0)`), EOF at the category
  prompt (graceful return with the summary), a non-UTF-8 word list rejected as
  malformed, non-positive `--min-length`, and `--max-length` below `--min-length`.
- Portfolio: blank line ends the prompt, a two-field line is reported and
  skipped, a non-numeric price is reported and skipped, `--strict` with an
  unknown ticker fails, and `--constituents` reports the validation count.
- Organizer: real moves into category folders, `--dry-run` leaving every file in
  place, the deprecated `--workers` alias folding into `--concurrency`, a JSON
  activity log written, duplicate detection, `--concurrency 0`, and a missing
  directory.
- Assistant: a full turn answered then exit, EOF printing `(interrupted)`, the
  conversation log written, `--faq` dataset mode, `--validate`, a missing
  intents file, and `--no-log` (which is how the logger bug surfaced).
- Inventory: the full demo through every section, `--borrower`, `--days` with
  `--borrow-date`, zero days, a malformed date, and the strict 90-day cap.
- Census tool: docstrings and comments not counted, nested assertions counted,
  a thin module flagged, `--minimum` passing and failing, and JSON output whose
  totals agree with the per-module rows.

### Next up

- Day 16 replaces the remaining real-IO touches in the unit tests with
  `monkeypatch` and `unittest.mock` — clock, filesystem and network — so the
  suite stops depending on the machine it runs on.

---

## Day 16 — Mocking external I/O: no unit test touches the machine

**Branch:** `feat/datheon-day-16-mocking`
**Scope:** Make "no unit test touches the real network or the user filesystem"
a property the suite *enforces*, rather than a claim a reviewer has to trust.

### Milestones

- Added `tests/io_fakes.py` — the shared doubles: `FakeClock` (wall time *and*
  a monotonic counter, moved together by `advance()`), `fake_datetime_class` /
  `fake_date_class`, `install_fake_clock` / `install_fake_date`, `NetworkGuard`
  (patches every socket entry point and raises `RealIOAttempted`, an
  `AssertionError` subclass), `FakeFileSystem` (dict-backed `Path.read_bytes`,
  `read_text`, `is_file` and `builtins.open`) and `probe_network()`.
- Added three autouse fixtures to `conftest.py`: `isolated_home` redirects
  `HOME`, `USERPROFILE`, `TMPDIR`/`TEMP`/`TMP`, `XDG_*` and `DATHEON_LOG_DIR`
  into a private sandbox; `isolated_cwd` runs each test from a temp directory;
  `forbid_network` installs the guard. An opt-in `frozen_today` fixture freezes
  the calendar at **2026-11-04** inside `validators` and `models`.
- Added `tools/io_audit.py` — an `ast` audit of `tests/*.py` flagging
  `network-import`, `real-clock` and `home-lookup`, with `--json` and a
  `--strict` mode whose exit code is the verdict. CI now runs it before `pytest`.
- Added `tests/test_mocking.py` (29 tests) and `tests/test_io_audit.py`
  (21 tests): the doubles, the fixtures, and — just as importantly — that each
  detector actually fires on a planted violation.
- Removed the last three real-IO touches: `date.today()` in `test_inventory`
  and `test_validation`, and `Path.home()` in `test_logging`.
- Wrote `docs/mocking.md` and a README section covering the policy, the doubles,
  the gate, and what is deliberately still real.

### Architectural decisions

1. **Guard, don't just mock.** A double that is merely *available* is a double
   nobody uses. The autouse `forbid_network` fixture makes an accidental
   outbound call a test failure with a readable message, which is the only form
   of "we never touch the network" that survives contact with new code.
2. **Patch the socket layer, not the client.** `requests`, `urllib`,
   `http.client`, database drivers and `yfinance` all converge on
   `socket.socket.connect` / `create_connection`. Patching five entry points
   covers every client the repository might add, including ones written later.
3. **Module-scoped clock patches, not global ones.** `install_fake_clock` swaps
   the *module's* `datetime` and `time` names, so two tests can freeze different
   clocks concurrently and no test can freeze another's by accident.
4. **Sibling sandbox, not a child of `tmp_path`.** The isolation directories are
   created with `tmp_path_factory.mktemp(...)` rather than `tmp_path / "home"`,
   because two existing tests assert "nothing was written" against their own
   `tmp_path`; nesting the sandbox inside it would have made them fail for the
   wrong reason.
5. **Static gate as well as runtime guard.** The guard only catches I/O that
   *executes*. The auditor catches the smell at the source — a `datetime.now()`
   that happens not to run on the covered branch is still a defect waiting for a
   new test to trip over it.
6. **Opt-in clock, autouse environment.** A frozen clock is only meaningful
   relative to a module, so autouse freezing would hide the dependency instead of
   removing it. `HOME`, `cwd` and the network have no such per-module meaning,
   so they are autouse.

### Complexity analysis

- `NetworkGuard.install`: O(1) — five attribute patches per test, undone by
  `monkeypatch` teardown.
- `FakeFileSystem`: O(1) per lookup against a dict keyed by the path string;
  `reads` makes the audit of "did it consult the fake" O(1) to assert.
- `io_audit`: one `ast.parse` per module plus one `ast.walk`, so O(N) in syntax
  nodes — the same shape as the Day 15 assertion census, and linear in the
  suite's source size.
- Suite cost: the isolation fixtures add roughly 40 ms across 688 test
  functions (three `mkdir` calls plus five patches per test); total runtime is
  unchanged within noise.

### Edge cases covered by tests

- `FakeClock` refuses to run backwards (`advance(-1)` → `ValueError`) and
  refuses a naive `set()` — a clock that silently accepts either would hide
  ordering bugs instead of exposing them.
- `FrozenDatetime` is a real `datetime`: `isinstance`, arithmetic and
  `fromisoformat` all still work, so freezing does not change the code path
  under test.
- A dataclass captures `default_factory` at class-definition time, so patching
  the `time` module does not reach `RunContext.started_monotonic`; the duration
  test injects that value explicitly and asserts the 250 ms it advanced.
- `FakeFileSystem` reproduces BOM + CRLF decoding through the real
  `read_text_robust`, raises `MissingFileError` for an unregistered path, and
  refuses write modes.
- The auditor reports a syntax error as a violation instead of raising, ignores
  non-Python files, and handles a missing directory.
- The guard blocks `urllib.request.urlopen`, proving the higher-level client
  path is covered and not just the raw socket.

### Next up

- Day 17 replaces hand-written edge cases with Hypothesis strategies for the
  validators, the CSV/JSON loaders and the keyword extractor, running with a
  fixed seed in CI.

---

## Day 17 — Property-based testing: stating the rule instead of the example

**Branch:** `feat/datheon-day-17-property-tests`
**Date:** 2026-11-05
**Scope:** Replace hand-picked edge cases with Hypothesis properties for the
validators, the dataset loaders and the assistant's text pipeline, running with
a fixed seed in CI.

### Milestones

- Added `hypothesis>=6.98` to the development requirements; the property module
  skips itself cleanly when the package is absent, so the suite still runs for
  anyone who has not reinstalled.
- Added `tests/strategies.py` — the generator library plus three Hypothesis
  profiles (`dev`, `ci`, `nightly`) and two fixture writers
  (`write_dataset`, `write_document`).
- Added `tests/test_properties.py` — 31 property tests covering the eight
  validators, `read_text_robust` / `strip_bom` / `detect_newline` /
  `require_columns`, and `_keywords` / `normalize`.
- Wired a dedicated CI step that runs the property module with
  `HYPOTHESIS_PROFILE=ci`, i.e. a **fixed seed**.
- Documented the properties, the profile table and the reasoning in
  [`property_testing.md`](property_testing.md).
- Suite grew from 644 to **719 test functions** and from 1,221 to **1,352
  assertions**; everything green, `io_audit --strict` still clean.

### Architectural decisions

1. **Strategies in terms of production constants.** `symbol_texts()` compiles
   `SYMBOL_PATTERN.pattern` and filters on `MAX_SYMBOL_LENGTH`;
   `price_values()` bounds itself with `MAX_PRICE`. A duplicated magic number in
   a generator is a test that keeps passing after the rule it tests has changed,
   which is worse than no test.
2. **Properties that relate two modes, not two values.** The most valuable
   property in the module is the subset law — *whenever strict mode accepts a
   value, lenient mode returns the same value* — because it is the one statement
   that cannot be satisfied by reimplementing the code inside the test. The same
   shape gives the loader its lossless round trip and the chatbot its
   monotone-in-`min_length` subset.
3. **A fixed seed in CI, a random one locally.** `ci` sets `derandomize=True` so
   a red build is reproducible and a green build means the same 150 cases were
   explored on every run; `dev` stays random so local runs keep discovering new
   inputs. The profile is chosen by environment variable rather than by
   branching inside a test, so CI and local differ in exactly one place.
4. **`deadline=None` and the function-scoped-fixture check suppressed.** The
   loader properties write real files into `tmp_path`, and the Day 16 autouse
   fixtures are function-scoped by design. Leaving either default on would make
   the verdict depend on machine load or fail every test for a non-defect.
5. **Exception hygiene as a property.** One test asserts that arbitrary text
   input to all nine validator entry points either succeeds or raises
   `ValidationError`. That is the invariant `cli_contract.run_cli` depends on to
   map bad input onto exit code `1` without a traceback, and it is the kind of
   claim that only a generator can falsify.
6. **Fixture writers, not inline `write_bytes`.** `write_dataset` takes the
   exact text plus encoding and BOM flag; `write_document` adds a named newline
   style. Round-trip assertions therefore compare the loader against the same
   bytes a real fixture holds, with no newline translation hidden in the helper.

### Complexity analysis

- One property test is O(examples × cost of one call). The loader properties are
  the expensive ones at one `write_bytes` + one `read_bytes` per example —
  roughly 300 syscalls per property on the `ci` profile, i.e. milliseconds.
- Strategy construction is O(1) per test and cached by Hypothesis.
- Shrinking is O(log n) in the size of the failing input, which is why a failure
  is reported as `literal='-1'` rather than as the first random string that
  broke it.
- The whole property module runs in under two seconds on the `ci` profile; the
  full suite is unchanged within noise.

### Edge cases covered by tests

- `MAX_PRICE` itself is accepted and one ulp above is rejected — the boundary is
  inclusive, and the property says so without naming a number.
- A generated ticker containing a dot or a hyphen (`RELIANCE.NS`, `BRK-B`)
  round-trips through the same regex the validator uses.
- A UTF-8 file whose text *starts* with `U+FEFF` is reported with
  `had_bom=True` and exactly one marker stripped; a marker later in the file is
  preserved.
- An empty document reports `newline="none"`, not `"lf"`.
- A Latin-1 file containing only ASCII still reports an encoding from
  `DEFAULT_ENCODINGS`, and one containing `0xE0`–`0xFF` decodes through the
  `cp1252` fallback without corruption.
- A header that is present in a different case is returned with its *original*
  spelling, because downstream CSV writers depend on that.
- Blank input fails the text validators **with a hint attached**, so the CLI can
  print a second line that tells the user what to type instead.

### Next up

- Day 18 stops generating valid input and starts generating hostile input:
  random and malformed bytes into the five CLIs, the three loaders and the
  chatbot, asserting zero unhandled exceptions across the corpus.

---

## Day 18 — Fuzz testing: breaking it on purpose

**Branch:** `feat/datheon-day-18-fuzzing`
**Scope:** A deterministic fuzz corpus and crash verdict shared by a
command-line driver and the pytest suite, aimed at the five CLIs, the dataset
loaders and the assistant's intent engine.

### Milestones

- Added `fuzzing.py`: a pure-function corpus generator (`generate_cases`) plus
  three judges (`judge_process`, `judge_exit_code`, `judge_exception`) that turn
  "did it crash?" into a `Verdict` object.
- Added `tools/fuzz.py`, a driver with four campaigns — `argv`, `dataset`,
  `loader`, `text` — covering 16 targets. The exit code is the verdict, so the
  script is usable as a CI step.
- Added `tests/test_fuzzing.py` (52 test functions): the same corpus, asserted
  in-process, plus unit tests for the harness and the driver.
- Fixed two real defects the campaign found in the intent loader (below) and
  pinned both with regression tests.
- Documented the campaign, the crash definition and its limits in
  `docs/fuzzing.md`; added a `--cases 3` fuzz smoke step to CI.
- Suite: **755 test functions / 1,422 assertions**, all green.

### Architectural decisions

1. **The corpus is generated from a seed, not stored as fixtures.** Each case
   comes from `random.Random(seed * 1000 + index)`, so a failure is reproduced
   by quoting one integer and case *n* is stable as the corpus grows. A binary
   fixture would have been a file to maintain; a seed is a number to print.
2. **Mutation beats noise.** Pure random bytes die in the decoder, which leaves
   the row, schema and field validators untested. `mutate_bytes` starts from a
   real dataset and breaks one thing — a truncated row, a stray BOM, CRLF
   translation, a duplicated line — and half of all mutations keep the opening
   bytes intact so the file still *looks* loadable.
3. **The verdict is shared, the tolerance is not.** `tools/fuzz.py` and the
   test module judge through the same functions, but with different tolerances:
   a CLI may raise anything `run_cli` converts (exit code 1 is the contract),
   while a loader may only raise `DatheonError`. Narrowing the loader tolerance
   is what turned a silent leak into a failing case.
4. **The CLI campaigns run as subprocesses; the loader campaigns run
   in-process.** A traceback is only a traceback at the process boundary, so
   the CLIs must be measured there. A loader must be measured *inside*, because
   `run_cli` would otherwise hide the very leak the test is looking for.
5. **Fuzzing is not allowed to be destructive.** Absolute paths are absent from
   the argument pool, the organizer always receives `--dry-run`, every
   subprocess runs in a temporary sandbox as its working directory, and
   `DATHEON_LOG_DIR` is redirected so `--log-level DEBUG` cannot write into the
   repository.
6. **A NUL byte in `argv` is reported as skipped, not passed.** No kernel
   accepts it across `execve`, so the case is unreachable rather than clean; the
   in-process suite still runs it, because `main(argv)` takes any string.

### Defects found and fixed

- **`re.error` escaped the intent loader.** A mutated `intents.json` produced
  the pattern `(unclosed`. `Intent.from_dict` compiled patterns unguarded, and
  `re.error` is not a `ValueError`, so it slipped past `_parse_intents`'
  handler, past `run_cli`, and printed a traceback. Now each pattern is
  compiled inside a guard that raises `ValidationError` naming the intent, the
  pattern and a hint; `_parse_intents` records it as an `intents[i]` row error.
- **`TypeError` from a non-integer `priority`.** `int()` on a JSON object
  raises `TypeError`, which the same `except ValueError` did not catch. The
  conversion is now guarded and reported the same way.

Neither was reachable from the bundled dataset or from any hand-written test.
Both were one byte-mutation from a file the tool loads happily.

### Complexity analysis

- One generated case is O(payload size) and allocates a single `Random`:
  microseconds. Nothing is written to disk except the mutated file itself.
- `mutate_bytes` is O(len(base)) per edit, at most six edits per case.
- The `loader` and `text` campaigns are in-process and I/O-bound: 1,500 loader
  cases finish in a few seconds.
- The `argv` and `dataset` campaigns pay one interpreter start per case at
  roughly 0.15 s. The default 400-case run takes about two minutes; CI runs a
  48-case smoke version instead.
- Memory stays flat: one `Verdict` per case, never the payloads.

### Edge cases covered by tests

- An empty argument vector (a user running a tool bare) is inside the corpus.
- A 300-character token, an empty token, `-`, `--`, `---` and a NUL token all
  reach `argparse` and leave through exit code 2, not a traceback.
- A mutated dataset that is still valid is accepted silently — the campaign
  asserts only that nothing *escapes*, so a clean load is a pass.
- A file that was never text (invalid UTF-8, no BOM, random bytes) becomes a
  `DatasetFormatError`, never a `UnicodeDecodeError`.
- The intent engine returns a well-formed `Response` for every string the
  validator accepts: confidence in `0..1`, non-empty text, boolean `is_exit`.
- `normalize()` is total over control characters, bidi overrides, combining
  marks and emoji, and always returns lower-cased text.
- The organizer's dry-run injection is idempotent: `_harden` does not add a
  second `--dry-run` to a vector that already carries one.

### Next up

- Day 19 checks whether the tests actually test: a `mutmut` run over the core
  modules, with the surviving mutants killed.

## Day 19 — Mutation testing: proving the tests have teeth

**Branch:** `feat/datheon-day-19-mutation`
**Scope:** A `mutmut` run over the shared error-catalogue module, every
surviving mutant killed, and a driver that turns the run into a gate a build
can enforce.

### Milestones

- Added `[tool.mutmut]` to `pyproject.toml`, scoping the run to
  `error_catalogue.py` against `tests/test_errors.py`, with the `also_copy` list
  that ships the rest of the shared core into mutmut's sandbox.
- Ran mutation testing: **182 mutants, 182 killed, 0 survived, 0 uncovered —
  100.0%**, from a baseline of 143 killed / 16 survived / 23 uncovered (89.9%).
- Added twelve tests to `tests/test_errors.py` that kill all thirty-nine
  remaining mutants, all of them pinning text a user actually sees.
- Added `tools/mutation.py`: runs mutmut, parses its cache, prints a per-module
  table or JSON, lists survivors with the command that shows their diff, and
  exits `1` below `--minimum-score`.
- Added `tests/test_mutation_tool.py` (30 tests) covering the exit-code
  mapping, the scoring rule, cache parsing and the gate's exit codes.
- Added `.github/workflows/mutation.yml` — a weekly audit plus a run on any PR
  that touches the shared core — and `docs/mutation_testing.md`.
- Suite: **787 test functions / 1,497 assertions**, 991 tests, all green.

### Architectural decisions

1. **The score is computed strictly.** The denominator is every mutant mutmut
   produced, minus only the ones it never ran, skipped, or that a user
   interrupted. Mutants with **no covering test** count against the score.
   Dropping them is the easiest way to make a mutation score look good, and it
   would have hidden the twenty-three mutants in `write_catalogue` and `main`.
2. **An interrupted run cannot look perfect.** A cache full of `not checked`
   scores `0.0`, not `100.0`. Otherwise the gate would pass on the one run that
   measured nothing.
3. **`timeout` and `segfault` count as kills.** A mutant that hangs or crashes
   the test process has been noticed; that matches mutmut's own classification.
4. **One module, deliberately.** `error_catalogue.py` is the shared contract
   (all five tools render failures through it) and its test module runs in
   3.5 s, so a mutant costs well under a second in a warm forked worker: 182
   mutants in 1 m 55 s on two cores. Mutating a project against its full test
   module would take tens of minutes.
5. **`also_copy` is load-bearing.** mutmut copies only the mutated file and
   `tests/` into `mutants/`, so the first attempt died at the stats phase with
   `ModuleNotFoundError: No module named 'errors'`. The copy list now ships
   `conftest.py`, the rest of the shared core, `projects/`, `tools/` and
   `docs/`.
6. **The cache is never committed.** `mutants/` and `.mutmut-cache` are
   gitignored; the run is reproducible from `python tools/mutation.py`, and a
   committed cache would be a stale number pretending to be a live one.

### Gaps found and closed

- **The failure path of the code lookups was unasserted.** Sixteen mutants
  survived in `describe_code` and `error_class_for`: the suite asserted *that*
  `UnknownCategoryError` was raised, never what it said. A mutant could blank
  the message, delete the hint, change its separator from `", "` to `"XX, XX"`,
  rename the `context` key from `code` to `CODE`, or drop the argument
  entirely — all green.
- **Markdown pipe escaping was untested.** Two mutants turned
  `cell.replace("|", "\\|")` into `cell.replace("XX|XX", "\\|")`, which
  silently produces a broken table in a generated, committed document.
- **`write_catalogue` and `main` had no test in the selected module** — 23
  mutants with no covering test at all. `write_catalogue` was exercised from
  `tests/test_persistence.py` for atomicity only; `main` was exercised nowhere.
- **A dead default argument.** After the first round the score reached 99.0%
  with two survivors: both mutations of `write_catalogue`'s default parameter.
  Nothing called `write_catalogue()` bare, even though the documented command
  `python error_catalogue.py` relies on the equivalent default inside `main`.
  One test that calls the bare form killed both.

### Complexity analysis

- mutmut runs one pytest process per mutant, forked from a warm parent, so the
  cost per mutant is the *test body*, not an interpreter start. Measured:
  1.70 mutations/s on two cores with `--max-children 2`, i.e. ~0.6 s per mutant.
- The whole pass is 182 mutants in 1 m 55 s. `--report-only` reads one JSON
  object per module: microseconds, which is why the pytest suite can assert on
  the report without needing mutmut installed.
- `tools/mutation.py` is O(mutants) in time and memory — one frozen dataclass
  per mutant, no source text retained.
- Scoring is O(modules × statuses) using a per-module counter, so the gate is
  constant-time work after parsing.

### Edge cases covered by tests

- A cache file that is not JSON, or that has no `exit_code_by_key`, is skipped
  rather than crashing the report.
- A missing `mutants/` directory yields an empty report, and the gate returns
  `0` with an explicit "no cache found" note instead of failing on nothing.
- A cache of nothing but `not checked` scores `0.0` and fails the gate.
- `no tests` mutants drag the score down; `timeout`, `segfault` and `killed`
  all count up.
- The unknown-code error is asserted on its exact message, its code, its
  `context` mapping, its hint (built from `catalogue_codes()`), and its
  two-line rendered block.
- A synthetic `ErrorEntry` whose title, summary and resolution all contain `|`
  renders a row with exactly four unescaped `" | "` separators.
- `write_catalogue` and `main` are covered with a `str` path, a `Path`, a
  missing parent directory, an explicit destination, the default destination,
  and the `sys.argv` fallback.

### Next up

- Day 20 locks in a coverage floor: `--cov-fail-under=90` wired into CI, so
  coverage and mutation score gate together.
- Then `edge_cases.py` and `validators.py` as further mutation targets —
  `tests/test_edge_cases.py::test_run_cli_broken_pipe_end_to_end` spawns a real
  subprocess and fails inside `mutants/`, so it has to be made sandbox-relative
  before its module can be mutated.

---

## Day 20 — Coverage gate: turning a measurement into a verdict

**Branch:** `feat/datheon-day-20-coverage-gate` · **PR:** #21
**Scope:** Enforce a 90% coverage floor in CI instead of printing a number.

### Milestones

- Added `tools/coverage_gate.py`: runs pytest under coverage, parses the JSON
  report, and returns `0` (floor met), `1` (floor breached) or `2` (no verdict
  — pytest failed, or no readable report exists).
- Scoped coverage in `pyproject.toml` to the shipped code — the five projects
  and the shared core — with branch coverage on and `tests/`, `tools/` and
  `conftest.py` omitted.
- Mirrored the floor in `[tool.coverage.report] fail_under = 90` so a bare
  `pytest --cov` also fails, and replaced CI's advisory
  `pytest --cov=projects --cov-report=term-missing` step with
  `python tools/coverage_gate.py --minimum 90`.
- Added `tests/test_coverage_gate.py` (43 tests) and `docs/coverage_gate.md`.

### Architectural decisions

1. **A gate needs three answers, not two.** `0` and `1` are obvious; `2` is the
   one that matters. A gate that cannot measure — a red suite, a missing
   report, a report it cannot parse — must never report success, because a
   broken build that silently passes its quality gate is worse than no gate.
2. **Measure the code that ships, not the code that checks it.** Measuring the
   whole repository reports 98%, but most of that is the test files: every line
   of a test that runs is a covered line. The gate watches 3,292 statements and
   766 branches of shipped code, which lands at 95.76% — lower, and honest.
3. **Branch coverage, because a line is not a decision.** `if item % 2:` being
   executed says nothing about the `else` it guards. Counting both edges is
   what makes the file table in the report actionable.
4. **One floor, three copies, one assertion.** `DEFAULT_MINIMUM` in the tool,
   `fail_under` in `pyproject.toml`, and `--minimum 90` in CI. Three copies is
   two too many in principle, so the tests assert they agree — a floor edited
   in one place and forgotten in another fails the suite instead of quietly
   weakening the build.
5. **The gate silences pytest-cov's own floor when it runs the suite.** Passing
   `--cov-fail-under=0` means pytest's exit code says only "tests passed or
   failed". Without it, `fail_under` would make pytest-cov exit `1` on a
   breach, and the gate would report the generic `2` ("cannot measure") instead
   of naming the floor and the laggards. The bare `pytest --cov` run keeps the
   configured floor for anyone not going through the tool.

### Verification: the gate actually bites

The definition of done is "CI fails on a deliberate coverage drop", so the drop
was manufactured and measured against the unchanged suite:

| Run | Statements | Missing | Coverage | Exit |
| --- | --- | --- | --- | --- |
| Baseline | 3,292 | 115 | 95.76% | 0 |
| + 104-statement uncovered module | 3,396 | 219 | 91.61% | 0 |
| + 260-statement uncovered module | 3,552 | 375 | 86.01% | 1 |

The failing run printed `total coverage 86.01% is below the 90% floor (375 of
3552 statements unexecuted)` and the five worst-covered files, then exited `1`.
The scratch module was deleted afterwards, leaving the tree as committed.

The middle row is the informative one: a single badly-covered module is
*absorbed* by 5.8 points of headroom. That headroom is deliberate — a floor
that trips on one uncovered helper is a floor people disable — which is why the
failure output leads with the total but lists the files. The number is the
tripwire; the file table is what makes it fixable.

### Edge cases covered by tests

- An empty module (`0` statements) is 100%, not a division-by-zero failure.
- A report with no `totals`, a `totals` block missing `num_statements`, or a
  boolean where a number belongs raises `ValueError` instead of silently
  scoring `0`.
- Malformed per-file entries (a bare string, a file with no `summary`) are
  skipped, so one odd row cannot take down the whole verdict.
- Windows separators in file paths are normalised, so the file table matches
  the POSIX paths used in docs.
- A file at exactly the floor passes; a file with nothing to execute is exempt
  from `--per-file-minimum`.
- The overall breach is reported before per-file breaches, because it is the
  one the build log should shout about first.
- `--report-only` with no report, and a pytest run that exits non-zero, both
  return `2` rather than `0`.
- A green suite with a red report returns `1`, not `2` — the distinction the
  `--cov-fail-under=0` decision above exists to preserve.

### Next up

- Day 21 consolidates Week 3: a test-strategy document and QA report covering
  the six layers now in place — assertion census, I/O isolation audit, property
  tests, fuzz corpus, mutation score, and this coverage floor.
- `--per-file-minimum` is implemented and tested but not switched on in CI: at
  today's numbers it would fail on five modules, and the honest fix for those
  is tests, not a threshold.

---

## Day 21 — Week 3 consolidation: test strategy & QA report

**Branch:** `feat/datheon-day-21-test-strategy` · **PR:** #22
**Scope:** Join the six Week 3 gates into one dashboard, write down the strategy
they add up to, and report on the week honestly.

### Milestones

- Added `tools/qa_report.py`: collects one measurement per layer — static,
  assertions, isolation, properties, fuzz, mutation, coverage — compares each
  against the floor that layer's own module owns, and prints one table with one
  verdict. Exit `0` pass, `1` breach, `2` incomplete.
- Added `tests/test_qa_report.py` (38 test functions / 55 cases, 89
  assertions): every layer's breach, every layer's absence, the inclusive-floor
  boundary, non-numeric measurements, JSON round-trips, unreadable evidence,
  and the three exit codes.
- Added `docs/test_strategy.md` — risk model, layer costs, floor rationale, the
  isolation contract, what is deliberately not tested, the add-a-test
  checklist, and the triage order for a red build.
- Added `docs/week3_qa_report.md` — the week's verdict, the seven findings
  (two fuzz defects, 39 mutation survivors, five under-covered shells, two
  process gaps), and six open items carried into Week 4.
- Ignored `coverage.json` and `qa_evidence.json`: build output that a
  `git add -A` could otherwise commit as source.

### Architectural decisions

1. **Judgement is separated from collection.** `build_report(evidence)` is a
   pure function from a mapping to a report; `collect_*` does the subprocess
   work. That split is what lets the suite test every boundary — exactly at the
   floor, one unit under it, a missing layer — without running a six-minute
   campaign, and it is why the dashboard's own tests cost 89 assertions rather
   than a second CI job.
2. **Floors are imported, not retyped.** `ASSERTION_FLOOR`,
   `MUTATION_FLOOR` and `COVERAGE_FLOOR` are read from `assertion_census`,
   `mutation` and `coverage_gate`; a test asserts the copies agree. A dashboard
   that disagrees with the gates it reports on is worse than no dashboard.
3. **An unmeasured layer is not a passing layer.** Same rule as Day 20's exit
   `2`, applied per layer: a missing linter, an absent mutmut cache, or an
   unparseable coverage report leaves that layer `unmeasured` and the report
   exits `2`. `--allow-unmeasured` is the explicit opt-out for `--skip-slow`.
   The alternative — treating silence as health — is the failure mode the whole
   week exists to prevent.
4. **Two comparators, one code path.** A floor points in one of two directions:
   *at least* (200 assertions, 90% coverage, 95% mutation) or *at most* (zero
   violations, zero crashes). Carrying the direction on the gate instead of
   inverting the numbers means the table can print `>=` and `<=` and the reader
   never has to work out which way a number is good.
5. **The fuzz layer is a smoke layer.** The dashboard runs 3 cases per campaign
   so it stays usable per-PR; the 400-case corpus stays the weekly run. A
   dashboard nobody runs because it takes ten minutes has a coverage of zero.

### Verification: the dashboard bites

The definition of done is that the report fails when it should, so all four
paths were driven against the real evidence file:

| Evidence | Verdict line | Exit |
| --- | --- | --- |
| Today's `main` | `PASS — every layer was measured and every floor was met.` | 0 |
| Assertions forced to 42 | `FAIL — 1 layer(s) breached their floor.` | 1 |
| Mutation layer removed | `INCOMPLETE — 1 layer(s) could not be measured; …` | 2 |
| Same, with `--allow-unmeasured` | `INCOMPLETE — …` | 0 |

The third row was not manufactured: the first run of the day, before
`python tools/mutation.py` had populated the gitignored cache, reported exactly
that — a fresh clone has no mutation evidence and the dashboard says so instead
of scoring an absent cache as 100%.

### What the week measured

| Layer | Measurement | Floor |
| --- | --- | --- |
| Static | 0 violations over 69 files | 0 |
| Assertions | 1,659 assertions / 868 test functions / 26 modules | 200 |
| Isolation | 0 violations | 0 |
| Properties | 31 tests, 0 failures | 0 |
| Fuzz | 48 cases, 0 crashes (400-case corpus weekly) | 0 |
| Mutation | 182/182 killed, 100.0% | 95% |
| Coverage | 3,292 statements, 766 branches, 95.76% | 90% |

### Edge cases covered by tests

- A measurement exactly on its floor passes; one hundredth under it fails.
- A boolean, a string, `None`, a list or an empty mapping is *not* a
  measurement — the layer goes unmeasured rather than being coerced to `0`.
- A layer carrying only half its fields (flake8 without black) is unmeasured:
  a partial run is not a clean run.
- A mutmut cache with zero mutants scores unmeasured, never 100%.
- A command that cannot start (`FileNotFoundError`) or hangs
  (`TimeoutExpired`) yields no evidence instead of an exception.
- A fuzz driver that prints HTML, or a JSON list where a mapping belongs, is
  unmeasured rather than "zero crashes".
- An evidence file that is not JSON exits `2` with a message, not a traceback.
- A real breach outranks a missing measurement when both are present: the
  verdict is `fail`, not `incomplete`.

### Next up

- Day 22 makes the repository installable: PEP 621 `pyproject.toml` with a
  `console_scripts` entry point per tool. The five `main.py` shells are the
  modules that need to survive being imported rather than executed, which is
  also the honest fix for the per-file coverage gap (O1).
- O6 — wiring this dashboard into CI as a non-blocking report job — belongs
  with Day 22's packaging work, since both touch the same workflow file.

---

## Day 22 — Packaging & entry points: five commands instead of five paths

**Branch:** `feat/datheon-day-22-packaging` · **PR:** #23
**Scope:** Make the repository installable — PEP 621 metadata plus one
`console_scripts` entry per tool — without moving a single file under
`projects/`.

### Milestones

- Added `pyproject.toml` metadata: `[build-system]` (setuptools ≥ 77, PEP 517),
  `[project]` (name, version, `requires-python >= 3.10`, MIT licence via the
  PEP 639 expression, classifiers, empty `dependencies`), a `dev` extra
  mirroring `requirements.txt`, and project URLs.
- Added `[project.scripts]`: `hangman`, `portfolio`, `organizer`, `assistant`
  and `inventory`, each pointing at a shim's `main`.
- Added the `datheon/` package — `datheon/cli/_registry.py` (the `ToolSpec`
  table, the `sys.path` repair, `load_entrypoint()` and `run()`) and five
  one-line shims in `datheon/cli/`.
- Declared `py-modules` for the thirteen shared core modules at the root,
  `packages.find` for `datheon*`/`projects*`, and `package-data` for
  `data/*.txt` and `data/*.csv` so the bundled datasets travel with a wheel.
- Added `tests/test_packaging.py` — 28 test functions / 55 cases / 64
  assertions — covering the declaration, the wiring, the layout and the two
  documented exit codes end to end.
- Added `docs/packaging.md` (the problem, the design, what ships, how to
  verify, what is deliberately deferred) and a README section for
  `pip install -e .`.
- CI now installs the package and runs `--version` through all five console
  scripts, which is the one thing unit tests cannot prove.
- Excluded `*.egg-info` from `flake8` and `black`: build output that a local
  editable install leaves in the working tree.

### Architectural decisions

1. **The numbered layout stayed.** `01_hangman_game` … `05_inventory_oop` are
   not valid Python identifiers, and all five entry points are called `main`,
   so neither can be imported flat. Renaming would have touched every import,
   every README path, the CI workflow and the whole test suite for a cosmetic
   gain, and would have broken the task-pack ordering the repository is graded
   on. Instead, `_registry.load_entrypoint()` puts the distribution root and
   the tool's project directory on `sys.path` and imports
   `projects.<package>.main` through `importlib` — which, unlike the `import`
   statement, accepts a segment that starts with a digit.
2. **The shims hold no logic.** Each is `return run("<name>", argv)`; the
   dispatch, the path repair and the error mapping exist exactly once, in
   `_registry`. That is what lets `tests/test_cli_entrypoints.py` — 1,200 lines
   of argument-parsing coverage written on Day 15 — keep testing the code a
   console-script user actually runs. A second copy of the CLI logic would have
   made that suite a test of the wrong thing.
3. **The exit-code contract was reused, not restated.** `run()` wraps the tool
   in `cli_contract.run_cli`, the same shim the `if __name__ == "__main__"`
   block uses, so `0`/`1`/`2`, the `DatheonError` rendering, `Ctrl-C`,
   broken-pipe handling and the structured-log shutdown all survive the move to
   an installed command without being re-implemented — and a test asserts a
   bare `ValueError` still exits `1` rather than raising a traceback.
4. **Version has one source.** `datheon.__version__` mirrors
   `cli_contract.PROGRAM_VERSION`, and three assertions (package attribute vs.
   banner vs. `pyproject.toml`) fail if the three ever drift. A distribution
   that reports a different version than its own `--version` banner is a bug
   report waiting to happen.
5. **The declaration is tested against reality, in both directions.** The
   `py-modules` list must equal the `*.py` files at the root (minus
   `conftest.py`), the registry must equal the directories under `projects/`,
   and `[project.scripts]` must equal the registry's names. Each is a pair that
   silently rots if only one side is updated; comparing both directions makes
   forgetting impossible.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` (projects, tests, conftest, datheon) | clean |
| `flake8 .` | 0 findings over 78 files |
| `black --check .` | 78 files unchanged |
| `pytest` | 1,143 passed, 2 skipped, 0 failed |
| Assertion census | 896 test functions / 1,723 assertions (floor 200) |
| Coverage gate | 95.80% over 3,368 statements (floor 90%) |
| `tools/io_audit.py --strict` | no real I/O in the test suite |
| `pip install -e .` in a clean venv | 5 scripts installed |
| `<tool> --version` × 5, from `/tmp` | `hangman 1.0.0` … `inventory 1.0.0`, exit `0` |
| `<tool> --bad-flag` × 5 | exit `2` |

### Edge cases covered by tests

- A shim forwards its `argv` unchanged; `None` (a shell launch) reaches the
  tool as `None`, so the tool parses `sys.argv` itself.
- A tuple argument sequence is normalised to a list the tool can mutate.
- An unknown tool name raises `KeyError` whose message lists the five valid
  names — a programming error, not user input.
- `_ensure_importable` is idempotent: re-adding a path already on `sys.path`
  does not duplicate it.
- Loading the same tool twice returns the identical module object
  (`importlib` caching), not a re-executed copy.
- `--help` reaches the tool's own parser and still prints the exit-code epilog.
- The installed-metadata assertion skips itself when the distribution is not
  installed, so a bare checkout run stays green.

### Next up

- Day 23 builds the artefacts: wheel + sdist, install into a clean virtualenv,
  run each entry point from it, and gate on `twine check`. `package-data` was
  declared today precisely so that wheel contains the datasets; the wheel is
  also where the "editable install masks a missing `py-modules` entry" risk
  finally gets tested for real.
- Still open from Week 3: O1 (the five `main.py` shells sit at 76–89% coverage)
  and O6 (wire `tools/qa_report.py` into CI as a non-blocking report job).

---

## Day 23 — Build & distribution: proving the artefacts, not the checkout

**Branch:** `feat/datheon-day-23-distribution` · **PR:** #24
**Scope:** Build the wheel and the sdist, verify what is actually inside them,
check their metadata with `twine check`, and install the wheel into a clean
virtualenv to run all five commands.

### Milestones

- Added `tools/distribution.py`, a five-step gate: build → inspect → verify →
  `twine check` → clean-venv install. Exit `0` pass, `1` artefact/install
  failure, `2` no verdict (build failed, tooling missing). Flags:
  `--report-only`, `--no-isolation`, `--skip-twine`, `--skip-install`,
  `--json`, `--dist-dir`.
- Added `tests/test_distribution.py` — 74 tests over synthetic archives built
  from the repository's own declaration.
- Shipped `datheon/py.typed` (the first defect the gate found) and listed it in
  `package-data`.
- Added a `distribution` CI job after `lint-and-test` that runs the gate and
  uploads `dist/`.
- Documented the pipeline, the check list and both defects in
  `docs/distribution.md`; updated `docs/packaging.md` to close its "no wheel or
  sdist" note.

### Architectural decisions

1. **The declaration is read, never restated.** `load_declaration()` parses
   `pyproject.toml` (`tomllib`) for the name, version, `Requires-Python`,
   `py-modules`, `console_scripts` and `package-data` globs. The gate keeps no
   private copy of "the five tools", so a rename cannot pass by being applied
   consistently in two places — there is only one place.
2. **The expected payload comes from disk, not from the declaration.**
   `load_declaration()` also walks `projects/*/data/` and every directory with
   an `__init__.py`, and the wheel must contain *each* of those files.
   Comparing the declaration with itself would be a tautology; comparing it with
   the tree is the check that catches an omission.
3. **Static checks are pure; only the install shells out.** `inspect_wheel`,
   `inspect_sdist`, `verify_wheel`, `verify_sdist` and `verify_pair` take
   archives and return `CheckResult`s, so the test suite hands them synthetic
   wheels and asserts a *named* failure per defect. `build_artifacts` and
   `twine_check` are tested by patching `subprocess.run`; the suite builds
   nothing and starts no process.
4. **The install is the only honest end-to-end test.** Installing the wheel with
   `--no-index --no-deps` into a throwaway venv and running each command from an
   unrelated working directory exercises the generated stubs, the loader's
   `sys.path` repair and the bundled datasets in the layout a user gets. Nothing
   static can prove that.
5. **A stale artefact is deleted before the build.** `build_artifacts()` empties
   `dist/` first and `collect_artifacts()` refuses a directory with two wheels,
   because "yesterday's wheel passed the checks" is the most expensive possible
   false positive in a distribution gate.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` (projects, tests, conftest, datheon, tools) | clean |
| `flake8 .` | 0 findings over 80 files |
| `black --check .` | 80 files unchanged |
| `pytest` | 1,217 passed, 2 skipped, 0 failed |
| Assertion census | 967 test functions / 1,844 assertions (floor 200) |
| Coverage gate | 95.80% over 3,368 statements (floor 90%) |
| `tools/io_audit.py --strict` | no real I/O in the test suite |
| `python tools/distribution.py` | 34/34 checks passed |
| wheel + sdist | 200,752 B / 271,006 B, `twine check` clean |
| clean-venv install | 5 console scripts registered; `hangman … inventory --version` exit `0` |

### Defects the first run found

- **No `py.typed` in the wheel.** `Typing :: Typed` was declared and every
  public callable is annotated, but without the PEP 561 marker a type checker
  treats the installed package as untyped and ignores all of it. Added
  `datheon/py.typed` plus the `package-data` entry; the gate now fails if it
  disappears.
- **`PIP_USER=1` poisoned the install check.** The first version of
  `install_and_smoke()` inherited `os.environ`, and pip inside the fresh venv
  refused with *"Can not perform a `--user` install"* — the check was measuring
  the developer's shell, not the wheel. `install_environment()` now strips
  `PIP_USER`, `PIP_TARGET`, `PIP_PREFIX` and `PIP_ROOT` and sets
  `PYTHONNOUSERSITE=1`, so a developer machine and a runner agree.

Neither was a code bug; both were distribution bugs — precisely the class an
editable install cannot see.

### Edge cases covered by tests

- A zip that is not a wheel (no `.dist-info/METADATA`) and a wheel with metadata
  but no importable content are both rejected rather than reported empty.
- An sdist with two top-level directories, or none, or no `PKG-INFO`, is
  rejected; `tarfile`'s `KeyError` for a missing member is translated into a
  clear `ValueError`.
- A `console_scripts` entry pointing at `hangman:run` instead of `hangman:main`
  is reported per script, so the log names the command that would raise
  `ImportError` on a user's `PATH`.
- An undeclared extra command, a `package-data` glob matching nothing, and a
  version skew between the wheel and the sdist each fail on their own check.
- A build that exits `0` without writing a file, a build that hangs, and a build
  that fails are three distinct outcomes, none of them a pass.
- `install_environment()` strips the pip location overrides but leaves `PATH`
  and everything else untouched.

### Next up

- Day 24: the CI matrix — ubuntu / macos / windows × Python 3.10–3.13. The
  `distribution` job runs on `ubuntu-latest` only today.
- **Fixed in this PR:** the 3.10 CI cell was already red before Day 23 —
  `tests/test_packaging.py` imported `tomllib`, which is standard only from
  3.11, so pytest could not even collect the module. The PR's first run
  reproduced it (`ModuleNotFoundError: No module named 'tomllib'`), so the
  import now falls back to `tomli` and `requirements.txt` pins
  `tomli>=2.0; python_version < "3.11"`. Day 24's matrix will start from a
  green 3.10 cell instead of inheriting a red one.
- Day 25: MkDocs site with the API reference, deployed to GitHub Pages.
- Still open from Week 3: O1 (the five `main.py` shells at 76–89% coverage) and
  O6 (`tools/qa_report.py` as a non-blocking CI report job).
- This log is now ~134 KB in one file. Before it gets much larger it should be
  split by week, with this file kept as the index.

---

## Day 24 — CI multi-OS matrix: testing where the users actually are

**Branch:** `feat/datheon-day-24-ci-matrix` · **PR:** #25
**Scope:** Replace the single-runner pipeline with a twelve-cell matrix
(`ubuntu-latest` / `macos-latest` / `windows-latest` × Python 3.10–3.13), make
the declaration auditable, and fix what the matrix proved was broken.

### Milestones

- Rewrote `.github/workflows/ci.yml`: three runners × four interpreters,
  `fail-fast: false`, `cache: pip` on `actions/setup-python`, one `bash` shell
  for all three operating systems, and an aggregate `CI status` job so twelve
  check runs can be one required status on a protected branch.
- Split the gates by what they can prove: lint, format, `compileall` and the
  full `pytest` run in **every** cell; the I/O audit, the Hypothesis profile,
  the fuzz corpus and the 90% coverage floor on one designated cell
  (`ubuntu-latest` × 3.12), because they produce the same verdict everywhere.
- Added `tools/ci_matrix.py` — parses the workflow with `yaml.safe_load` and
  audits the matrix structurally: 15 finding codes, exit `0` pass, `1` findings,
  `2` no verdict. Flags: `--list-cells`, `--json`, `--strict`, `--require-os`,
  `--require-python`, `--workflow`, `--pyproject`, `--no-pyproject`.
- Added `tests/test_ci_matrix.py` — 69 tests, one named failure per defect —
  plus five in `test_mocking.py` for the network guard's self-pipe exemption.
- Added `.gitattributes` (`* text=auto eol=lf`) so the Windows cell checks out a
  tree that is byte-identical to the Linux one.
- Fixed two portability defects the matrix would have reported as unrelated
  failures (see below).
- Documented the grid, the finding codes and both defects in
  `docs/ci_matrix.md`; README now links the audit.

### Architectural decisions

1. **A matrix is a declaration, so it gets a test.** YAML does not validate
   itself, and every way this matrix can go wrong is silent: an unquoted `3.10`
   is the float `3.1` and the cell disappears; `fail-fast` defaults to `true`,
   so one red Windows cell cancels eleven green ones; a missing `cache: pip`
   costs minutes and still passes. `tools/ci_matrix.py` turns the declaration
   into a measurement, and the pytest suite asserts *named* finding codes, so a
   check cannot be deleted without a test going red.
2. **The audit cross-checks the packaging metadata, not just itself.** The
   matrix's Python versions are compared against `classifiers` and
   `requires-python` in `pyproject.toml` in both directions: a version claimed
   but never run is a lie, and a version run but never claimed is untracked.
   This is the same "compare the declaration with the tree" rule Day 23 used for
   the wheel — comparing a document with itself is a tautology.
3. **`expand_matrix()` is pure and implements real GitHub semantics.** Cartesian
   product, minus `exclude`, plus `include` entries naming both axes; an
   `include` naming one axis attaches variables and creates no runner, which is
   the detail people get wrong. Pure functions mean the tests hand it mappings
   and assert cells, with no YAML and no runner involved.
4. **`exit 2` is a verdict too.** A workflow that does not parse, a missing
   PyYAML, or a matrix that expands to zero cells returns `2`, never `0`. An
   empty grid means the audit measured nothing, and silence is not evidence.
5. **One shell everywhere, because the alternative is two workflows.** Windows
   runners default to PowerShell, where `for tool in …; do …; done` is a syntax
   error. `defaults: run: shell: bash` plus the Git Bash the Windows image
   already ships makes one file true on three systems; the console-script smoke
   test resolves each command through `shutil.which`, so `hangman` on POSIX and
   `hangman.exe` on Windows are the same line of code.
6. **Platform-dependent tests declare their platform.** The suite already had a
   `requires_permissions` marker from Day 5; Day 24 added the matching
   `requires_posix_modes`. A test that cannot mean anything on a platform should
   say so, rather than fail there and teach everyone to ignore Windows.

### The first run: 8 green cells, 4 red, and six defects

The pull request's first CI run is the interesting artefact of the day. Ubuntu
and macOS passed in all four versions. Windows failed in all four — 50 tests
each, the same 50, which is the matrix doing precisely what it was built for.
Six defects came out of it.

**Found before the run, by reading the workflow as a Windows runner would:**

- **No `.gitattributes`, so the Windows cell would see CRLF.** The
  `windows-latest` image checks out with `core.autocrlf=true`; every file
  arrives with CRLF in the working tree, `black --check .` then reports all 82
  files as unformatted and flake8 raises `W291` on lines that are clean on
  Linux. One line of `.gitattributes` (`* text=auto eol=lf`) fixes it — but
  without it the first Windows run would have looked like a formatting
  catastrophe and been "fixed" by reformatting the repository.
- **`test_atomic_write_text_preserves_the_existing_file_mode` asserted POSIX
  permission bits.** It chmods the target to `0o600` and asserts
  `stat.S_IMODE()` reports it back. Windows has no permission bits — `os.chmod`
  there only toggles the read-only flag — so the test is meaningless on the one
  platform it would have failed on. It now carries `requires_posix_modes`.

**Found by the run itself — four, and all four were real:**

1. **An event loop's self-pipe is a socket pair on Windows, and the Day 16
   guard forbids sockets.** POSIX gives a loop its wake-up plumbing from
   `os.pipe`; Windows has no such call, so both the Proactor *and* the selector
   loop fall back to `socket.socketpair()`, which CPython implements by
   connecting two loopback sockets to each other. The network guard patches
   `socket.socket.connect`, so *every* `asyncio.run()` in the suite raised
   `RealIOAttempted` before the first line of the test executed. That single
   cause accounted for the whole organizer half of the suite — all of
   `test_async_organizer.py`, the organizer targets inside `test_fuzzing.py`,
   the organizer CLI cases in `test_cli_entrypoints.py`, and the
   `RuntimeError: no running event loop` cascade behind them.

   The first attempt was to select `WindowsSelectorEventLoopPolicy` in
   `conftest.py`. It changed nothing, which is the useful part: the selector
   loop builds the same socket pair, so the policy was never the variable. The
   fix belongs in the guard — `NetworkGuard` now exposes
   `allow_local_plumbing()`, a context manager that suspends the `connect`
   patch, and `socket.socketpair()` is wrapped to use it and nothing else. A
   pair of sockets talking to each other inside one process is plumbing, not
   network access; every other connect still raises.

   The second attempt captured `socket.socket.connect` *inside* `install()`,
   which by then was already the guard — the exemption restored the thing it
   was meant to suspend, and the Windows cells stayed red. The reference is now
   taken at import time, before any patch exists.

   And the fix is tested on Linux, not only where it was needed: the C
   `socketpair` refuses `AF_INET` on POSIX, so `probe_loopback_connect()` in
   `tests/io_fakes.py` reproduces Windows' fallback — a listener on 127.0.0.1
   and a second socket connecting to it. Four tests in `test_mocking.py` hold
   the line from both sides: blocked by default, permitted inside the block,
   reinstated on exit, and reinstated when the body raises.
2. **`FakeFileSystem` keyed its virtual files by `str(path)`.** The tests
   register `"/virtual/words.txt"`; the loader hands over a `Path`, whose
   `str()` is `"\\virtual\\words.txt"` on Windows, so the fake reported
   `MissingFileError` for a file it was holding in memory. Keys now go through
   `Path(path).as_posix()`, so a test may name a path one way and the loader
   resolve it another, on any platform.
3. **A text fixture wrote platform-translated newlines.** `test_read_plain_utf8`
   created its file with `write_text("hello\nworld\n")`, which writes CRLF on
   Windows, then asserted the loader returned `"hello\nworld\n"`. The loader is
   deliberately byte-faithful — it reports the newline it *found* — so the
   fixture was the thing that was wrong. It writes `b"hello\nworld\n"` now.
4. **Two assertions hard-coded POSIX path formatting.** The catalogue CLI prints
   the path it wrote, and the structured-log formatter renders a `Path` field as
   text; both were asserted against `"docs/error_catalogue.md"` and `"/tmp/x"`.
   They now compare against `str(Path(...))`, which is the same string on POSIX
   and the correct one on Windows.

It took four CI runs to get there: 50 failures, then 45 after the three
fixture fixes, then 47 when the first version of the guard exemption turned out
to restore the very patch it meant to suspend, then zero.
Only the first was a defect in the *code*; the other five were claims the
repository made about itself that only one operating system could check. That
distinction is the whole argument for the matrix, and it took a red Windows
column to make it concrete: 1,286 passing tests on Linux had been standing in
for "it works".

### Edge cases covered by tests

- An unquoted `3.10` (a float by the time YAML is done with it) is reported as
  `matrix.unquoted-version` rather than silently expanding to `3.1`.
- An `include` naming both axes adds a cell; naming one axis adds nothing; an
  `include` repeating an existing cell does not duplicate it.
- An `exclude` entry matching nothing changes nothing; an `exclude` carrying an
  extra variable key still narrows the grid.
- `python` and `platform` are accepted as aliases for `python-version` and `os`,
  and job detection matches a matrix with only one axis so the failure is
  reported as `matrix.malformed` instead of a vague "no matrix".
- A job-level `defaults.run.shell: bash` and a single step-level `shell: bash`
  both satisfy the shell check; `pwsh` does not.
- An extra cell (`3.14`) is a *warning*: it fails `--strict` and passes
  otherwise, because running more than the contract is not a defect.
- A summary job without `if: always()`, or one that does not `needs` the matrix,
  does not count as the aggregate gate.
- A workflow that is not a mapping, is not valid YAML, or does not exist each
  return exit `2` with a distinct message.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` (projects, tests, datheon, tools, conftest) | clean |
| `flake8 .` | 0 findings over 82 files |
| `black --check .` | 82 files unchanged |
| `pytest` | 1,292 passed, 2 skipped, 0 failed |
| Assertion census | 1,042 test functions / 1,970 assertions (floor 200) |
| Coverage gate | 95.8% over 3,368 statements (floor 90%) |
| `tools/io_audit.py --strict` | no real I/O in the test suite |
| `tools/ci_matrix.py` | PASS — 12 cells, 0 warnings |
| GitHub Actions, all cells | 12/12 green (ubuntu, macos, windows × 3.10–3.13) + distribution + `CI status` |

### Next up

- Day 25: MkDocs (Material) site with an API reference generated from the
  docstrings, deployed to GitHub Pages and linked from the README.
- Day 26: SemVer bump, `CHANGELOG.md`, annotated tag and a GitHub Release with
  the wheel and sdist attached.
- Still open from Week 3: O1 (the five `main.py` shells at 76–89% coverage) and
  O6 (`tools/qa_report.py` as a non-blocking CI report job).

---

## Day 25 — Documentation site: publishing what the docstrings already knew

**Branch:** `feat/datheon-day-25-docs-site` · **PR:** #26
**Scope:** Turn `docs/` into a published site — MkDocs with the Material theme,
an API reference generated from the docstrings, a GitHub Pages deployment, and a
gate that keeps the site and the repository from disagreeing.

### Milestones

- Added `mkdocs.yml`: Material theme (light/dark palettes, instant navigation,
  search suggestions), `strict: true`, a nav that orders all 39 pages, and
  `mkdocstrings` configured with the Google docstring style and the repository
  root on its import path.
- Added `docs/index.md` — the site's home page: the five tools, the quickstart,
  the quality-gate table and a map of the guides.
- Added `docs/api/` — 16 pages, one per shipped module (13 root-level modules
  plus the `datheon` and `projects` packages), each a heading, a sentence of
  context and a `::: module` directive. Nothing is copied: `mkdocstrings` renders
  the signatures and docstrings out of the source tree.
- Added `.github/workflows/docs.yml` — a `build` job (`tools/docs_site.py
  --strict`, then `mkdocs build --strict`, then upload the Pages artefact) and a
  `deploy` job (`actions/deploy-pages` from a `github-pages` environment, gated on
  a push to `main` and `needs: build`). Least-privilege permissions:
  `contents: read`, `pages: write`, `id-token: write`.
- Added `tools/docs_site.py` — audits the declaration against the repository: 38 finding codes across configuration, nav, API coverage, deployment, the README
  link and the `docs` extra. Flags: `--list-pages`, `--list-modules`, `--json`,
  `--strict`, `--config`, `--pyproject`, `--workflow`, `--readme`, `--site-url`.
- Added `tests/test_docs_site.py` — 92 tests, one named finding per defect, plus
  a block that audits this repository's real `mkdocs.yml`, `pyproject.toml`,
  `README.md` and workflow.
- Added the `docs` extra to `pyproject.toml` (`mkdocs`, `mkdocs-material`,
  `mkdocstrings[python]`) so `pip install -e ".[docs]"` is the whole toolchain.
- Linked the live site from the README — badge, a Documentation section, and the
  structure tree updated.
- Documented the site, the finding codes, the deployment and both defects in
  `docs/docs_site.md`.

### Architectural decisions

1. **The reference is generated, never written twice.** Every page under
   `docs/api/` is a directive, not prose about an API. A second hand-written
   reference would be a copy of the docstrings that drifts the first time a
   signature changes; `mkdocstrings` reads the module, so the site cannot
   disagree with the code. This only works because of two earlier rules — full
   type hints and Google-style docstrings on every public callable — which is
   the first day those rules paid a dividend rather than a cost.
2. **`strict: true` is necessary and not sufficient, so the declaration is
   audited.** Strict mode fails on a broken link and an unknown nav page. It
   does not fail when a page exists but is unreachable, when a shipped module has
   no page at all, when the README stops linking the site, when the deploy job
   uploads an artefact nobody deploys, or when someone flips `strict` back to
   `false`. `tools/docs_site.py` checks the site against the repository — the
   same "compare the declaration with the tree" rule Day 23 applied to the wheel
   and Day 24 to the CI matrix.
3. **The audit reads `pyproject.toml` for the list of modules that must be
   documented.** Not a directory glob and not a hand-kept list: `py-modules` plus
   the `packages.find` include patterns are what actually ships, so a module
   added to the distribution without a reference page fails the build, and a
   `:::` target for something that no longer ships fails it too.
4. **`exit 2` for an unmeasurable site.** A missing or unparsable `mkdocs.yml`
   returns `2`, and a nav that expands to zero pages is never `ok` — an empty
   site is not a documentation site, and a gate that cannot measure must not
   report success. Same three-valued contract as every other tool here.
5. **A fenced code block is text, not a directive.** The guide that documents
   the `::: module` syntax shows it inside a fence. The first version of the
   directive scanner counted that example as a second rendering of the module
   and reported `api.duplicate-target` against the repository's own docs — so
   the scanner now strips fenced blocks (both ``` and ~~~) before scanning.
6. **A pull request builds the site; only `main` publishes it.** The `build` job
   runs on `pull_request`, so a broken nav fails the PR rather than the
   deployment, and the `deploy` job is gated on `github.ref ==
   'refs/heads/main'`. `concurrency: pages` queues deployments instead of
   cancelling one halfway through.

### Defects found by the first strict build

1. **Twenty cross-links pointed outside the site.** `docs/cli_contract.md`,
   `docs/caching.md`, `docs/logging.md` and six other pages linked
   `../validators.py`, `../tests/test_validation.py`, `../tools/qa_report.py` and
   so on. Those links are valid on GitHub and meaningless to MkDocs, which
   reported each as *"the target is not found among documentation files"* —
   twenty warnings, and `--strict` refused to build. They are absolute
   `blob/main` URLs now: correct in both places, and proven by the build.
2. **One intra-page anchor had gone stale.** `docs/performance_profiling.md`
   linked `#reproducing-the-measurements`, but the heading is
   `## 6. Reproducing the measurements`, whose slug is
   `#6-reproducing-the-measurements`. A warning locally and a dead jump on the
   published page — exactly the class of defect that only a link checker finds.

Neither would have failed a test. Both failed the first strict build, which is
the whole argument for building strictly in CI rather than assuming the pages
look right.

### Edge cases covered by tests

- A `nav` written as a bare path, a `title: path` mapping, or a nested
  `title: [children]` section flattens to the same reading order.
- A nav entry that is absolute (`/etc/passwd.md`) or Windows-style is
  `nav.path-invalid` rather than a silent "not found".
- A page listed twice is a warning; a home page that is not first is a warning;
  a page on disk that is in no nav is an *error*.
- `api/index.md` is an overview and needs no directive; any other API page
  without one is `api.directive-missing`.
- A `:::` line inside a ``` or ~~~ fence is text, not a directive.
- `needs: build` and `needs: [build]` are both accepted; a deploy job that needs
  only the lint job is `deploy.needs`.
- A workflow read with PyYAML's YAML-1.1 boolean `on:` key still yields its
  triggers.
- `mkdocs build` without `--strict` is a finding even when the audit step in the
  same job does pass `--strict` — the guarantee is per-line, not per-job.
- A `site_url` differing only by a trailing slash is not a mismatch; one that
  points at another project is.
- A `docs` extra present but missing either `mkdocs-material` or `mkdocstrings`
  is reported once per missing package.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` (projects, tests, datheon, tools, conftest) | clean |
| `flake8 .` | 0 findings over 84 files |
| `black --check .` | 84 files unchanged |
| `pytest` | 1,385 passed, 1 skipped, 0 failed |
| `mkdocs build --strict` | clean — 39 pages, 15 documented modules |
| `python tools/docs_site.py --strict` | PASS — 39 pages, 15 modules, 0 warnings |
| Assertion census | 1,134 test functions / 2,098 assertions (floor 200) |
| Coverage gate | 95.8% over 3,368 statements (floor 90%) |
| `tools/io_audit.py --strict` | no real I/O in the test suite |
| `tools/ci_matrix.py` | PASS — 12 cells, 0 warnings |

The suite grew by 92 tests and 126 assertions; the site grew from twenty
markdown files in a directory to 39 pages with a generated reference.

### Next up

- Day 26: SemVer bump, `CHANGELOG.md`, an annotated tag and a GitHub Release
  with the wheel and sdist attached — and, now that a site exists, the release
  notes can link the versioned documentation.
- Day 27: README final pass, architecture diagram and demo assets.
- Still open from Week 3: O1 (the five `main.py` shells at 76–89% coverage) and
  O6 (`tools/qa_report.py` as a non-blocking CI report job).

---

## Day 26 — Release automation: versioning, `CHANGELOG.md`, tag & GitHub Release

**Branch:** `feat/datheon-day-26-release`
**Scope:** Give the repository a released version instead of a declared one —
a `CHANGELOG.md` in Keep a Changelog form, a SemVer bump to **1.1.0**, a
tag-triggered publish workflow, and `tools/release.py`, the audit that keeps the
four declarations of the version from drifting apart.

### Milestones

- Added `CHANGELOG.md`: an `[Unreleased]` section, a dated entry per release
  (`1.1.0`, `1.0.0`), the six Keep a Changelog sections and a link definition
  per version.
- Bumped `1.0.0` → `1.1.0` in the three declarations — `pyproject.toml`,
  `datheon.__version__` and `cli_contract.PROGRAM_VERSION` — together, with the
  docs and docstrings that quote the banner.
- Added `.github/workflows/release.yml`: tag trigger, `contents: write`, a tag
  check *before* the build, `python -m build`, `twine check`, notes extracted
  from the changelog, and both artefacts attached to the Release.
- Added `tools/release.py` (~1,000 lines): the version, changelog, pipeline and
  documentation audits, `--notes`/`--notes-file` extraction, `--tag`,
  `--list-releases`, `--json`, and the `0`/`1`/`2` exit-code contract.
- Added `docs/release.md`: the versioning policy, the changelog conventions, the
  pipeline diagram, how to cut a release, how to verify one, and what to do when
  a release is wrong.
- 138 new tests in `tests/test_release.py`; the suite is now **1,522 passed**,
  2 skipped, **2,267 assertions** over 1,242 test functions.

### Architectural decisions

1. **The tag check runs before the build, not after.** A tag that disagrees with
   `pyproject.toml` is the one mistake this pipeline exists to catch, and by the
   time an artefact exists it is already named after the wrong version. Failing
   in the second step costs nothing; failing after `python -m build` means
   throwing away a wheel and deleting a Release.
2. **The Release notes are the changelog entry.** `gh release create` is fed by
   `tools/release.py --notes --notes-file`, which prints the `CHANGELOG.md`
   section verbatim. A second copy of the notes inside the workflow would be a
   document that drifts from the one a contributor reads, and the drift would be
   invisible — the Release page always looks correct.
3. **The audit, not the parser, decides what is a defect.** `parse_changelog`
   accepts an entry with no date, an unbracketed heading or an invented section,
   because a parser that silently drops what it does not understand turns a
   defect into an *unmeasured* release. Everything it accepts, `check_changelog`
   then rules on with a named code.
4. **A gate that cannot measure returns `2`.** No `pyproject.toml`, no version,
   no changelog → exit `2`, never `0`. The same contract as
   `tools/coverage_gate.py`, `tools/ci_matrix.py` and `tools/docs_site.py`.
5. **The version is read, not repeated.** Two tests used to hard-code `"1.0.0"`;
   they now read `PROGRAM_VERSION`, so the *next* bump is a three-file change
   and not a test-suite edit. A version literal in a test is a second
   declaration of the version with none of the first one's obligations.

### Defects found and fixed

1. **Release notes for the oldest version carried the link block.**
   `parse_changelog` closes an entry at the next `##` heading, so the last
   entry's body swallowed every `[label]: url` line at the foot of the file.
   `--notes 1.0.0` printed the release *and* five link definitions, which would
   have appeared on the Release page. The extraction now trims trailing link
   definitions and horizontal rules. Found by asserting the notes' contents, not
   just that they were non-empty.
2. **Two tests declared the version a second time.** The bump to `1.1.0` broke
   `test_distribution.py` and `test_logging.py`, which had `"1.0.0"` written into
   their assertions. Both now read the banner constant. That is exactly the
   failure mode `tools/release.py` audits for in *production* code — the test
   suite had the same defect the day was written to catch.

### Edge cases covered by tests

- `1.1.0-rc.1`, `1.1.0+build.5` and `1.1.0-rc.1+build.5` are valid; `1.1`,
  `v1.1.0`, `01.1.0` and `1.1.0-` are not.
- `semver_key` orders `1.10.0` after `1.9.0`, where string comparison would not.
- A `## [Unreleased]` section dated, a `### Planned` section inside a released
  entry, an entry with no `###` section at all, and a link pointing at another
  version's tag are four different findings.
- `2026-02-30` matches `YYYY-MM-DD` and is not a calendar date.
- A release dated today is not "in the future"; one dated tomorrow is.
- PyYAML reads a bare `on:` as the boolean `True`; the trigger is found under
  either key.
- `ghp_`, `github_pat_`, `gho_`, `ghs_` and `xoxb-` anywhere in the workflow —
  in a `run:` line or in an `env:` value — are `workflow.secret`.
- A workflow whose publish step drops `dist/*` is `workflow.assets`, even though
  it still calls `gh release create`.
- `--notes v1.1.0` and `--notes 1.1.0` are the same request; `--notes 9.9.9` is
  exit `2`, because there is nothing to publish.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` (projects, tests, datheon, tools, conftest) | clean |
| `flake8 .` | 0 findings over 86 files |
| `black --check .` | 86 files unchanged |
| `pytest` | 1,522 passed, 2 skipped, 0 failed |
| `pytest --cov` | 95.80% over 3,368 statements (floor 90%) |
| `python tools/release.py --strict --tag v1.1.0` | PASS — 2 releases, 0 warnings |
| `mkdocs build --strict` | clean — 40 pages, 15 documented modules |
| `python tools/docs_site.py --strict` | PASS — 40 pages, 0 warnings |
| `python tools/ci_matrix.py` | PASS — 12 cells, 0 warnings |
| `tools/io_audit.py --strict` | no real I/O in the test suite |
| Assertion census | 1,242 test functions / 2,267 assertions (floor 200) |

### Next up

- Day 27: the README final pass, an architecture diagram and demo assets — and
  the Release page now gives the diagram a versioned place to point at.
- Day 28: full green run, repository freeze, certificate checklist.
- Still open from Week 3: O1 (the five `main.py` shells at 76–89% coverage) and
  O6 (`tools/qa_report.py` as a non-blocking CI report job).
- Left deliberately undone today: no PyPI publish (needs an account and a free
  name), no signed tags (needs a key on the runner), no automatic SemVer bump (a
  tool that guesses MAJOR/MINOR/PATCH guesses wrong at the worst moment).

---

## Day 27 — Submission polish: the README as an audited artefact

**Branch:** `feat/datheon-day-27-polish`
**Scope:** A layered architecture diagram, an animated demo rendered from the
tools' real output, a README final pass, and the audit that keeps all three
honest.

### Milestones

- **`docs/assets/architecture.svg`** — one hand-authored SVG, five layers:
  console entry points → contract (`cli_contract`, `validators`, `errors`,
  `edge_cases`) → core (logging, structured logging, persistence, caching,
  dataset loading, profiling, observability, fuzzing, error catalogue) →
  local artefacts → the gates around them. Embedded in the README *and* on the
  documentation home page, because those are two different readers.
- **`docs/assets/demo/quickstart.gif`** — 89 frames, 860×402, 32 colours,
  824 KB, ~14 s: `hangman --version`, `portfolio --demo`,
  `organizer ~/Downloads --dry-run`, `assistant --faq …`, `inventory`. Rendered,
  not recorded.
- **`docs/assets/demo/transcript.json`** — the captured output the GIF is drawn
  from, scrubbed of the two things that are true only of the capturing machine.
- **`tools/demo_assets.py`** — `--capture` re-runs the five tools and rewrites
  the transcript; the default run renders the GIF; `--check` reports frame
  count, geometry and budget.
- **`tools/readme_audit.py`** — nine finding codes: `readme.section`,
  `readme.quickstart`, `readme.link` (targets *and* fragments), `readme.asset`,
  `readme.diagram`, `readme.demo`, `readme.orphan` (warning),
  `readme.placeholder`, `readme.secret`. Exit `0` clean, `1` findings, `2`
  unmeasurable.
- **`docs/polish.md`** — why SVG over PNG, why the demo is generated, the byte
  budget, and what this day deliberately did not do (no site screenshots, no
  video, no network link-checker).
- **README final pass** — a table of contents, an architecture section with the
  diagram and a layer-by-layer table, a demo section, an updated repository
  tree, and the changelog moved from *Planned* to *Added*.

### Defects found and fixed

1. **The first GIF was a valid animation of one command.** Each frame was
   sized from its own content, and a GIF cannot grow: Pillow kept the first
   frame's height and cropped every later frame to it. The window is now sized
   once, from the tallest session, and the transcript scrolls inside it.
2. **The second GIF was 130 frames of the same picture.** With a fixed window
   and a transcript that keeps growing, the new rows were drawn below the
   canvas — the visible top was identical in every frame. Clipping the body to
   the last *n* rows, terminal-style, fixed it (129 built frames, 89 in the file).
3. **The organizer leaked its scratch path into the demo.** `--capture` scrubbed
   durations and output paths but not the line that prints the directory being
   organised, so the transcript held `/tmp/datheon-demo-abc123`. A scrub rule
   now rewrites it to `~/Downloads`, and a test asserts the committed transcript
   contains no absolute path.
4. **`--check` treated the transcript as an image.** The first version ran
   `inspect_asset` over both assets, so a perfectly good `.json` was reported as
   `unsupported suffix`. The transcript is now validated by loading it.
5. **The asset budget was only enforced for documents.** `inspect_asset`
   checked the 2 MB ceiling for plain images but returned early for GIFs, so a
   huge animation passed the inspection and only failed later in
   `audit_document`. The check moved up, where every caller inherits it.
6. **The audit crashed on a README outside the repository.** `relative_to`
   raised for the tests' temporary repositories, which is a real shape — the
   tool takes `--readme` as an argument. Location resolution now falls back to
   the file name, and `main` derives the root from the README it was given.

### Edge cases covered by tests

- `## 🎯 Overview` is anchored as `#-overview`: emoji and punctuation are
  dropped, spaces become hyphens, and the leading hyphen is what the emoji left
  behind. The table of contents is checked against the anchors the audit
  computes, so the two cannot drift.
- A `[label]: url` reference definition is only a link when it starts a line;
  mid-sentence it is prose.
- Links inside fenced blocks and inline code spans are not links. Without that,
  every bracketed command in the quickstart is a `readme.link` finding, and a
  gate with false positives gets switched off.
- A link that climbs out of the repository (`../../etc/passwd`) is reported
  rather than resolved.
- A one-frame GIF is `not animated (1 frame)`, not a small animation; an SVG
  whose root element is not `<svg>` is not a diagram.
- `--fps 999` is clamped to a legible range; two renders of the same transcript
  are byte-identical.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` (projects, tests, datheon, tools, conftest) | clean |
| `flake8 .` | 0 findings over 90 files |
| `black --check .` | 90 files unchanged |
| `pytest` | 1,590 passed, 2 skipped, 0 failed (+68 tests) |
| `pytest --cov` | 95.80% over 3,368 statements (floor 90%) |
| `python tools/readme_audit.py` | PASS — README is submission-ready |
| `python tools/demo_assets.py --check` | PASS — 5 sessions, 89 frames, 824 KB |
| `python tools/docs_site.py --strict` | PASS — 41 pages, 15 documented modules |
| `python tools/release.py --strict` | PASS — 2 releases, 0 warnings |
| `mkdocs build --strict` | clean |
| Assertion census | 1,305 test functions / 2,352 assertions (floor 200) |

### Next up

- Day 28: the full green run, the repository freeze and the certificate
  checklist.
- Still open from Week 3: O1 (the five `main.py` shells at 76–89% coverage) and
  O6 (`tools/qa_report.py` as a non-blocking CI report job).
- Left deliberately undone today: no screenshots of the docs site (a PNG of a
  page one click away, re-shot every release), no video walkthrough (needs a
  voice and a recorder, not a build step), and no online link-checker — the
  audit runs in a sandbox with no network, and a hermetic gate must stay
  hermetic.

---

## Day 28 — Final verification: one verdict, one freeze

**Branch:** `feat/datheon-day-28-final` · **PR:** #29
**Scope:** A single command that runs the whole green run, reads the
submission's claims back out of the files that make them, and freezes the state
that was submitted — plus the certificate checklist and the final post.

### Milestones

- `tools/final_verification.py` — one verdict over 23 checks: the twelve live
  checks (compileall, flake8, black, pytest, and the six static audits) and the
  eleven static claims (licence, packaging metadata, entry points, changelog,
  ledger, learning log, the plan's own paths, `.gitignore`, secrets, freeze).
- `docs/submission/freeze.json` — a SHA-256 manifest over the 146 shipped files,
  versioned by schema, re-cut only by an explicit `--manifest`.
- `docs/final_verification.md` — the run record: the green run, the certificate
  checklist with the check behind each line, the freeze's rules, the final
  LinkedIn post (drafted, not published) and the five defects this day found.
- The plan's §4 checklist now reads as data: ticked where a local check proves
  the line, explicitly `manual` where only GitHub, LinkedIn or the Datheon
  portal can, and each manual line says who decides it.
- 62 new tests, 112 new assertions: 1,653 passed, 1 skipped, 0 failed.

### Architectural decisions

1. **One suite pass, two verdicts.** The naive verifier ran `pytest` and then
   `tools/coverage_gate.py`, which runs `pytest` again — four and a half minutes
   to learn one thing twice. The suite now runs once with
   `--cov-report=json:coverage.json` and the gate is invoked `--report-only`
   against that report. The whole verification costs 2m29s, and 2m08s of it is
   the one test run.
2. **Live checks and static claims are different questions.** A subprocess exit
   code says "the tool is green"; reading `pyproject.toml` says "the metadata
   still describes what ships". Mixing them into one list of pass/fail hides
   which kind of evidence a line has, so the report labels every row and the
   checklist names the checks behind each item.
3. **`manual` is a status, not a gap.** Six checklist lines cannot be decided by
   a local run. They are printed as `manual` and are excluded from the verdict —
   a checklist that ticks itself is a checklist nobody reads.
4. **The freeze pins content, not commits.** A commit SHA records a position in
   a history the squash-merge rewrites, so the manifest would name a commit that
   never lands on `main`. Digests are true of the file wherever it sits, survive
   the squash, and can be checked by anyone who clones the repository.
5. **The freeze excludes the documents that change to deliver a day.** The
   ledger gains a PR number and the log gains an entry as part of shipping, so
   pinning either would make the freeze expire in the commit that cuts it.

### Complexity analysis

The verifier is linear in the tree: eleven static audits each read one file, and
`audit_secrets` and `audit_freeze` each stream the 146 pinned files once — two
passes, 0.5 s cold, against 2m08s for the suite it wraps. Hashing dominates at
~700 KB/s of small files; the 824 KB demo GIF is the single largest read and is
deliberately pinned by digest, because an asset that silently changes is exactly
what a freeze exists to catch.

`pinned_paths` is O(files) with one `rglob` per pinned directory and a set
union at the end, which is what keeps the "is this file pinned?" check linear
rather than quadratic — the naive version compared every tree file against every
manifest entry.

### Defects found

1. **The checklist named a file that was never committed.** The plan's §4
   pointed at `Datheon_LinkedIn_Post.md` as the evidence for the walkthrough
   post; the file does not exist and never did — the post was published on
   LinkedIn. Four weeks of gates missed it because nothing had ever read the
   checklist as data. The line now says where the evidence actually is.
2. **`LICENSE` was silently unchecked.** The path extractor only treated a
   backticked token as a file claim when it ended in a known suffix, and the one
   file in the checklist with no suffix at all fell through. Bare filenames are
   now named explicitly.
3. **`--strict` reported PASS over a skipped suite.** The verdict looked only for
   `fail` and `unmeasurable`, so a `--skip-slow` run collected the skip, added it
   to the blocking list and returned `pass` anyway. Found by the test that
   asserted strictness.
4. **`--manifest PATH` wrote a record the audit never read.** Cutting the
   manifest elsewhere produced a file, and the next check looked for the default
   path and reported it missing. The path is now threaded through to the audit.
5. **`--static` graded unrun checks as `unmeasurable`.** A fast claims-only run
   is not a run that could not measure; the checklist says `not run`, which is
   the honest word.

### Edge cases covered by tests

- A ledger whose §2 repeats the day numbers: only §1 is the ledger, so the §2
  table must not be counted as days.
- A `done` row with an em dash in its PR column is not complete — the plan's own
  rule, enforced instead of trusted.
- A gap in the day numbers (`1, 3`) is a finding; a `pending` row is a warning,
  because future work is not a defect.
- A backticked branch name (`feat/day-1`) and a backlog wish (`SECURITY.md` in
  §5) are not file claims; `.gitignore` and `LICENSE` are.
- A `--manifest` cut for 1.1.0 verified against a tree declaring 1.2.0 fails, and
  so does a manifest with an old schema, a deleted pinned file, an edited one,
  and a new file the manifest does not cover.
- A command exiting 2 or timing out is `unmeasurable`, not `fail`: "I could not
  look" is a different answer from "it is wrong".
- The committed tree is verified by the suite itself (`--static`, 0.4 s), so a
  broken freeze or a stale ledger fails `pytest` and not just the last run.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` (projects, tests, datheon, tools, conftest) | clean |
| `flake8 .` | 0 findings |
| `black --check .` | 92 files unchanged |
| `pytest` | 1,653 passed, 1 skipped, 0 failed (+62 tests) |
| `pytest --cov` | 95.80% over 3,368 statements, 770 branches (floor 90%) |
| `python tools/final_verification.py` | 23 checks, 23 green |
| `python tools/readme_audit.py --strict` | PASS |
| `python tools/docs_site.py --strict` | PASS — 42 pages, 15 modules |
| `python tools/release.py --strict` | PASS — 2 releases |
| `python tools/ci_matrix.py --strict` | PASS — 12 cells |
| `python tools/demo_assets.py --check` | PASS — 89 frames, 824 KB |
| `python tools/io_audit.py --strict` | PASS |
| Assertion census | 1,366 test functions / 2,464 assertions (floor 200) |
| Freeze manifest | 146 files pinned at 1.1.0, all digests match |

### Next up

- Nothing in the ledger: every row reads `done` with a PR number. The
  repository is frozen at 1.1.0 + Day 28; the scheduled run switches to
  maintenance mode and takes work from §5 of the plan.
- Still open from Week 3: O1 (the five `main.py` shells at 76–89% coverage) and
  O6 (`tools/qa_report.py` as a non-blocking CI report job).
- Manual, and staying manual: publishing the final post, verifying the
  credential on the Datheon portal, and the certificate itself. A scheduled job
  that could do those would be holding credentials it should not have.

## Day 29 — Maintenance: one JSON document from every tool

**Branch:** `feat/datheon-day-29-json-output` · **PR:** #30
**Scope:** The first backlog item in §5 of the plan. Every ledger row was
already `done`, so the run switched to maintenance mode and gave all five tools
a `--json` mode: the same run, reported as data instead of a table.

### Milestones

- `cli_contract.py` gained the whole mode — `add_json_flag`, `json_requested`,
  `human_output` and `JsonEmitter` — so the five entry points share one
  implementation and one envelope rather than five hand-rolled `json.dumps`
  calls that drift.
- The envelope is `tool`, `schema`, `version`, `command`, `ok`, and then `data`
  on success or `error` (the `DatheonError.to_dict()` payload, catalogue code
  included) on failure. `schema` is `JSON_SCHEMA_VERSION`, so a consumer can
  tell an additive change from a breaking one.
- Each entry point now splits into `main` (parse, wrap, emit) and `_run`
  (the work, returning a `(command, payload, exit_code)` triple). The split is
  what keeps the document off `stdout` while the human output is redirected.
- `hangman`'s guess loop gained an `abortable` round: with `--json` a closed
  input stream unwinds the round so the document still reports the rounds that
  finished, where the non-JSON path deliberately stops the process.
- `docs/cli_contract.md` documents the envelope, the per-command payload table
  and the two behaviours that differ under the flag.
- 22 new test functions / 116 new assertions in `tests/test_cli_json.py`.

### Architectural decisions

1. **The contract module, not a new module.** A `json_output.py` would have
   been tidier to read and worse to ship: it would need its own API page, its
   own nav entry and its own audit exemptions. The `--json` mode *is* part of
   the command-line contract — it changes how every tool reports, and nothing
   about what it computes — so it lives with `build_parser` and `run_cli`,
   where a tool cannot add the flag without also getting the envelope.
2. **Redirect the human output, do not silence it.** Deleting the tables would
   have made `--json` a different program. `contextlib.redirect_stdout` moves
   the existing prints to `stderr` for the duration of the run, so a person who
   adds the flag still sees the banner, the prompts and the report — and a
   script that adds it gets a clean pipe. The logger already wrote to `stderr`,
   so nothing about diagnostics changed.
3. **Emit outside the redirect.** The first cut emitted the document from
   inside the redirected block and the JSON landed on `stderr`. That is the
   whole bug the design now prevents structurally: `_run` returns the payload
   and `main` emits it after the `with` block exits, so no future edit can
   interleave the two streams by calling `print` in the wrong place.
4. **Failure is a document too.** A `--json` run that raises emits
   `{"ok": false, "error": {...}}` and then re-raises, so `run_cli` still
   prints the human message and returns the documented exit code. Making the
   JSON path swallow the error would have given scripts a second, silent
   contract to learn.
5. **`"ok": true` on a rejected dataset.** `--validate` on a corrupt file is a
   *successful* validation that found problems: the document says
   `"valid": false` with the offending line numbers and the process still exits
   `1`. Conflating "the tool broke" with "the data is wrong" would make the
   document useless for the one job it exists to do.
6. **Exit codes are untouched.** `$?` remains the contract; `--json` adds a
   payload, never a new way to fail. That is also why the emitter is a no-op
   when the flag is absent — the entry points carry no `if json:` branches
   around their reporting.

### Complexity analysis

The mode is O(size of the payload) and adds one `json.dumps` per run; every
document is built from data the tool already had, so no tool does extra I/O to
report itself. `sort_keys=True` keeps two runs byte-identical for the same
input, which is what makes the output diffable in a test without normalising
anything.

`human_output` costs one context-manager entry and one attribute swap on
`sys.stdout` — the redirect is a `try/finally` around the block, not a wrapper
around every `print`, so the human path pays nothing measurable. The `assistant`
grows a `turns` list, which is O(turns) memory in a session that already keeps
its transcript on disk; the `organizer` and `portfolio` payloads reuse
`OrganizeReport.to_dict()` and `Holding.as_row()` rather than re-deriving them,
so the JSON and the CSV cannot disagree.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | 93 files unchanged |
| `pytest` | 1,678 passed, 2 skipped, 0 failed (+22 test functions) |
| `pytest --cov` | 95.89% over 3,499 statements, 780 branches (floor 90%) |
| `python tools/final_verification.py --static` | green — freeze re-cut for this day |
| `python tools/docs_site.py --strict` | PASS — 42 pages, 15 modules |
| `python tools/io_audit.py --strict` | PASS |
| Assertion census | 1,388 test functions / 2,580 assertions (floor 200) |

---

## Day 30 — Maintenance: a benchmark that can fail a build

**Branch:** `feat/datheon-day-30-benchmarks` · **PR:** #31
**Scope:** The second backlog item in §5 of the plan. Every ledger row was
already `done`, so the run stayed in maintenance mode and took the benchmark
harness: eight timings of the four hot paths Day 12 profiled, a committed
budget, and a gate that turns the numbers into a verdict.

### Milestones

- `benchmarks/bench_core.py` times complete calls of the real public API —
  `load_words_from_file` cold and warm, `load_symbols_from_csv`,
  `validate_symbol` over 200 tickers, a thousand `DatasetCache` hits,
  `atomic_write_json`, and one `describe_code` per catalogue code. Nothing
  re-implements the code it measures.
- `bench_calibration` is a pure-arithmetic loop and exists only to measure the
  machine: `tools/benchmark_budget.py` divides this run's calibration by the
  budgeted one and scales every ceiling by that factor.
- `tools/benchmark_budget.py` — parse, scale, compare, report. Exit `0` within
  budget, `1` on any finding, `2` when no verdict is reachable. `--update`
  re-cuts the budget; `--list` and `--json` make it readable to a person and to
  a script.
- `benchmarks/budget.json` was cut by the gate itself (`--update`), so the
  format and the reader cannot drift: 2× headroom, 0 tolerance, a recorded
  date, the interpreter, and the calibration.
- `.github/workflows/benchmarks.yml` runs the gate on a path-filtered pull
  request, weekly, and on demand; the report is uploaded as an artefact.
- `docs/benchmarking.md` documents the contract, including the honest
  limitation: the calibration measures CPU speed while three benchmarks are
  dominated by I/O.
- 80 new test functions (373 cases) across `tests/test_benchmark_budget.py` and
  `tests/test_benchmarks.py`.
- Found and fixed a real defect on the way: the freeze pinned a git-ignored
  runtime artefact, so a clean clone failed the audit. `pinned_paths()` now
  honours `.gitignore`.

### Architectural decisions

1. **A budget without a scale is a budget for one machine.** The obvious
   implementation stores microseconds and compares them, which is wrong the
   moment the code runs anywhere else: CI runners are slower than laptops, and
   a shared runner is slower again on a busy minute. Storing each ceiling next
   to a calibration median makes the budget *relative*, so a slow machine gets
   a slow budget. The alternative — disabling the gate on CI — would have made
   it a decoration.
2. **Clamp the factor, and say when you clamped.** A runner 10× slower than the
   reference is not measuring the same thing, and silently scaling by 10 would
   excuse a genuine 9× regression. The band is 0.25×–4×, and a clamped run
   prints a note on `stderr`: an approximate verdict that announces itself is
   useful, a confident one that is wrong is not.
3. **Headroom in the file, not in the code.** `headroom: 2.0` and
   `tolerance: 0.0` mean one visible allowance. Two stacked multipliers — a
   hidden one in the tool and another in the budget — is how a gate ends up
   unable to fail anything, and nobody can tell by reading it.
4. **Both directions are findings.** An unbudgeted benchmark is a finding, so a
   new timing cannot arrive unprotected. A ceiling with no measurement is a
   finding too, so a deleted benchmark cannot leave a gate that measures less
   each month while still printing "pass". The second one is the failure mode
   nobody notices: the gate keeps working, on less and less.
5. **Exit 2 exists for a reason.** "No report" and "a regression" are different
   facts, and folding them together teaches people to ignore exit 1. The gate
   refuses to grade what it cannot read — the same rule as the coverage gate
   and the docs audit.
6. **The timings stay out of `testpaths`.** A timing in the correctness suite
   would fail on a busy machine and pass on a quiet one, which is the definition
   of a flaky test. `pytest` runs the hermetic suite; `pytest benchmarks/` runs
   the timings; `benchmarks/*` is omitted from the coverage scope so an
   unexecuted harness cannot penalise the 90% floor.

### Performance notes

The budget records the reference run: calibration 2,801.8 µs; the cold word-list
load at 9,641.5 µs, the constituents parse at 5,165.1 µs, the atomic write at
6,755.6 µs, the warm word-list hit at 480.2 µs, a thousand cache hits at
1,677.6 µs, the validator batch at 75.6 µs. Those are the numbers the gate will
hold the next change to, scaled by whatever machine runs it.

The suite costs about 25 seconds on this machine, which is why it is a
path-filtered pull-request job and a weekly schedule rather than a step in
`ci.yml`.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | 98 files unchanged |
| `pytest` | 1,758 passed, 2 skipped, 0 failed (+80 test functions) |
| `pytest --cov` | 95.9% over 3,499 statements, 780 branches (floor 90%) |
| `python tools/benchmark_budget.py` | 7 benchmarks within budget, exit 0 |
| `python tools/final_verification.py --static` | green — freeze re-cut for this day |
| `python tools/docs_site.py --strict` | PASS — 43 pages, 15 modules |
| `python tools/io_audit.py --strict` | PASS |
| `python tools/readme_audit.py` | submission-ready |
| `python tools/ci_matrix.py` | 12 cells, 0 warnings |
| Assertion census | 1,465 test functions / 2,685 assertions (floor 200) |

## Day 31 — Maintenance: a type checker that can fail a build

**Branch:** `feat/datheon-day-31-typecheck` · **PR:** #32
**Scope:** The fourth backlog item in §5 of the plan — "add type checking
(`mypy`/`pyright`) to CI once annotations are complete". Every ledger row was
already `done`, so the run stayed in maintenance mode and took the item that
asks a question no other gate in this repository asks: *can a call be wrong
without a test ever running?*

### Milestones

- `tools/typecheck.py` — six phases: the thirteen core modules plus the
  `datheon` package in place, then one phase per task pack. 33 targets, one
  verdict. Exit `0` clean, `1` a type error or a declaration finding, `2` when
  mypy is absent or a phase fails to run.
- **The shadow tree.** `projects/01_hangman_game` is not a valid package name,
  so mypy refuses to derive a module name for the files inside it. Excluding the
  five projects would have left the largest part of the codebase untyped, so the
  gate copies the core modules next to each project's files and checks that
  directory — the same flat module graph the CLIs build at runtime with
  `sys.path`. `--explicit-package-bases` is what makes mypy name those files
  after the directory rather than "found twice under different module names".
- `[tool.mypy]` in `pyproject.toml` carries the declaration: `strict = true`,
  `python_version = "3.10"` (the floor from `requires-python`), and `files`
  naming the scope. The gate compares `files` against `[tool.setuptools]
  py-modules`, so a fourteenth core module cannot ship untyped.
- Seven finding codes — `typecheck.config`, `.strict`, `.python`, `.scope`,
  `.pytyped`, `.ci`, `.requirement` — each proved by a test that breaks exactly
  one thing in a synthetic `pyproject.toml`, workflow or requirements file.
- `.github/workflows/ci.yml` gains a `type-check` job on one runner and one
  interpreter, listed in the `CI status` aggregate; `mypy>=1.11` joins
  `requirements.txt` and the `dev` extra; `docs/type_checking.md` documents the
  contract.
- `tests/test_typecheck.py` — 76 test functions. The phases are driven by a
  three-line stub checker, so no test needs mypy installed and none of them
  type-checks the repository a second time; two integration tests do read the
  real declaration, because "the scope matches what ships" is worth exactly as
  much as its weakest run.

### What the first run found

39 errors in 15 files. Six were defects rather than missing annotations:

1. **`asyncio.run(factory())` in `run_coroutine_sync`.** The parameter is
   annotated `Callable[[], Awaitable[T]]`; `asyncio.run` accepts a coroutine and
   nothing else, so a `Future` or a task raised `ValueError` before the work
   started. The fix is a four-line coroutine that awaits whatever the factory
   returns — the contract now matches the body.
2. **A JSON string iterated as a list.** `"fallbacks": "sorry"` became
   `["s", "o", "r", "r", "y"]` in `IntentEngine.from_json`, and the same shape
   in `greetings`. `_string_list` now wraps a string and rejects anything that
   is neither a string nor a sequence.
3. **`len()` on an `Optional`.** The inventory demo formatted
   `manager.get("B002")` as if it could not be `None`.
4. **A callback contract no caller met.** `atomic_write_with` asked for
   `Callable[[TextIO], None]`; every writer in the tree returns something.
   `Callable[[TextIO], object]` is the honest type — the return value was always
   ignored.
5. **An import that was never a re-export.** `inventory.main` imported
   `InventoryError` from `inventory`, which only imported it from `errors`.
   `--no-implicit-reexport` turns that accident into a declaration.
6. **A `type: ignore` that hid the wrong code.** `int(priority)  # type:
   ignore[arg-type]` suppressed nothing (the code was `call-overload`), so the
   suppression was dead and the error was live. Replaced by an explicit cast.

### Lessons

1. **A type checker is a test that runs over the code you did not think to
   test.** 1,758 passing tests, 95.8% coverage, a 100% mutation score on the
   catalogue and a fuzzer over 16 targets — and none of them could see that a
   JSON string was being iterated character by character, because no test had
   ever fed the loader a string where a list belonged.
2. **The scope is the whole gate.** A checker that skips the five projects
   would have found 17 of the 39 errors and none of the interesting ones. The
   shadow tree exists so that "mypy cannot name these directories" does not
   quietly become "these directories are not checked".
3. **A declaration compared against another declaration is a real check.**
   `files` against `py-modules` is not redundant: it is the difference between a
   scope that grows with the codebase and one that is frozen at whatever it was
   on the day it was written.
4. **`strict` earns its keep in the boring settings.** `warn_unused_ignores`
   found the dead suppression; `no-implicit-reexport` found the accidental
   import; `disallow_any_explicit` is why the fixes use `cast(...)` with a
   comment instead of `Any`.
5. **A cast is a claim, so it gets a comment.** There are exactly three in the
   tree now — the cache's `T`, the compiled pattern, and `pstats.Stats.stats`,
   which typeshed does not declare. Each says which invariant makes it safe;
   an unexplained cast is an `Any` with better manners.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | 100 files unchanged |
| `pytest` | 1,834 passed, 2 skipped, 0 failed (+76 test functions) |
| `pytest --cov` | 95.8% over 3,517 statements, 788 branches (floor 90%) |
| `python tools/typecheck.py` | PASS — 6 phases, 33 targets, 0 errors |
| `python tools/final_verification.py --static` | green — freeze re-cut for this day |
| `python tools/docs_site.py --strict` | PASS |
| `python tools/io_audit.py --strict` | PASS |
| `python tools/readme_audit.py` | submission-ready |
| `python tools/ci_matrix.py` | 12 cells, 0 warnings |
| Assertion census | 1,532 test functions / 2,810 assertions (floor 200) |

## Day 32 — Live demos: the five tools, playable on the site

**Branch:** `feat/datheon-day-32-live-demos` · **PR:** #33
**Scope:** A direct request from the intern rather than a plan row: *make the
five projects visible, live, on the GitHub Pages site*. Every ledger row was
already `done`, so the run took it as a maintenance row of its own.

### Milestones

- `docs/demos/` — a hub page and one page per tool. Each page replays a **real
  captured session** in an animated terminal: play, pause, replay, 1×/2×/4×, and
  typed input rendered character by character.
- `tools/live_demos.py` — capture, sync and audit. `--capture` runs the five
  `main.py` files with real stdin in a scratch directory of their own and writes
  both `docs/assets/demos/<tool>.json` and the page block; `--check` fails when
  a page and its session disagree, when a host path leaks, when an external
  asset appears, or when the nav has lost a page; `--verify` re-runs each tool
  and fails if its output no longer carries the markers the session promises.
- `docs/javascripts/terminal-player.js` + `docs/stylesheets/live-demos.css` —
  two local files, no CDN, no build step. Every page ships the full transcript as
  static HTML, so it reads without JavaScript, in a feed reader and for a screen
  reader; the player only enhances it. `prefers-reduced-motion` renders the whole
  session at once with the replay control still available.
- `mkdocs.yml` — a "Live demos" nav group and the two `extra_*` asset lists,
  which `--check` also audits, so a page cannot be added without being reachable.
- `tests/test_live_demos.py` — 69 test functions. The four deterministic captures
  are re-run and compared with the committed transcripts byte for byte, so a
  change in any tool's output fails the suite instead of ageing the site.

### Two real defects, found by building it

1. **A shared scratch directory.** The first capture ran all five tools in one
   temporary directory, so the portfolio's `portfolio_summary.csv` was still
   there when the organizer swept it: the demo showed nine files, including a
   CSV no visitor would have, and the session never reproduced. One directory
   per tool fixed it — and the reproducibility test is what caught it.
2. **`<SCRATCH>` substituted only when it was a whole argument.** The portfolio
   recipe passes `--output <SCRATCH>/portfolio_summary.csv` as a single
   argument, so the token survived and the summary was written into the
   *checkout* under a directory literally named `<SCRATCH>`. Substituting the
   token wherever it appears fixed it; the stray directory was removed.

Both are the same lesson in different clothes: **a demo that runs somewhere you
are not looking is a demo that is wrong in a way nobody notices.**

### Lessons

1. **"Live" does not have to mean "re-executed in the browser".** Pyodide would
   have run Python in the page, at the cost of a multi-megabyte CDN dependency
   and a demo that breaks when the CDN does. A replay of real captured output is
   honest, offline, and 12 KB — and it is what `--verify` can actually prove.
2. **A transcript is an artefact, so it gets a generator and a gate.** Hand-typed
   transcripts rot in a week. Here the page block is generated from the JSON,
   `--check` compares them byte for byte, and `--verify` re-runs the tool. Three
   layers, each cheap, and the page cannot silently lie.
3. **The no-JS path is the audit path.** Because the transcript is in the HTML,
   the page is greppable, testable and readable by a crawler — the animation is
   a bonus rather than the content.
4. **Real browsers catch what static checks cannot.** The player looked correct
   and passed `node --check`; loading it in headless Chromium under the Material
   bundle showed that `document$` never emitted on first paint, so the terminal
   stayed on its static fallback. The fix (subscribe *and* wire the document
   lifecycle, with an idempotent init) came from the render, not the review.
5. **Scrub aggressively.** Paths, durations and dates all leaked into a first
   draft. The gate now refuses a page containing `/tmp/`, `/home/` or a drive
   letter, which is the Day 27 lesson applied before it could bite.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | 105 files unchanged |
| `pytest` | passing, 0 failed (+69 test functions) |
| `pytest --cov` | at or above the 90% floor |
| `python tools/live_demos.py --check` | PASS — 5 pages match their sessions |
| `python tools/live_demos.py --verify` | PASS — every tool still prints its markers |
| `python tools/typecheck.py` | PASS — 6 phases, 33 targets, 0 errors |
| `mkdocs build --strict` | clean — 50 pages |
| `python tools/docs_site.py --strict` | PASS — 50 pages, 15 modules |
| `python tools/readme_audit.py` | submission-ready |
| `python tools/io_audit.py --strict` | PASS |
| `python tools/ci_matrix.py` | 12 cells, 0 warnings |
| headless Chromium | player renders all 144 lines, controls present, reduced-motion and no-JS paths verified |

---

## Day 33 — Maintenance: the organizer in a container, on a schedule

**Branch:** `feat/datheon-day-33-docker` · **PR:** #36
**Scope:** Backlog §5 — *add Docker packaging for the organizer as a
cron-friendly container*. Every ledger row was `done`, so the run took the
highest-value backlog item and made it a ledger row of its own.

### Milestones

- A two-stage `Dockerfile`: `builder` compiles the wheel with
  `pip wheel --no-cache-dir --no-deps`, `runtime` installs it with `--no-index`
  from the wheel beside it and deletes the wheels. Nothing else crosses the
  stage boundary, so the final image carries no compiler, no `apt` package and
  no pip cache.
- Both stages pin a **minor** Python version and a Debian release
  (`python:3.12-slim-bookworm`), and the image carries the five required OCI
  labels, including the source URL and the licence.
- The container runs as the fixed uid/gid `10001:10001`, created with
  `--shell /usr/sbin/nologin`, so a bind mount can be chowned once on the host
  and the account cannot be used to get a shell.
- `ENTRYPOINT ["organizer"]` in exec form and `CMD ["/data"]`, so `docker run`
  returns the tool's own exit code (`0`/`1`/`2` — the Day 3 contract) and
  `docker stop` delivers `SIGTERM` to Python rather than to a `sh -c` wrapper.
- `PYTHONUNBUFFERED=1` for cron's log capture, `DATHEON_LOG_DIR=/state/logs` so
  the rotating log lands on a mounted state volume, and `WORKDIR /data` so a run
  with no argument organizes the mount instead of the image.
- `.dockerignore` keeps history, caches, the developer trees (`tests/`, `docs/`,
  `tools/`, `benchmarks/`) and credentials out of the build context — the tar
  that is sent to the daemon before the first `RUN`.
- `docker/crontab.example`: one physical line with `flock -n`, `--rm`,
  `--network none`, `--read-only --tmpfs /tmp`, two absolute mounts and a
  `2>&1` redirect — each flag commented with the failure it prevents.
- `.github/workflows/docker.yml` builds the image and then asserts what a
  successful build does not: `--version` runs, `id -u` is `10001`, a mounted
  directory is actually organized, and a bad flag exits `2` while a missing
  directory exits `1`.
- `tools/docker_packaging.py`: a static audit of the four files — 40 finding
  codes, no daemon needed, `--json`, exit `1` on a finding and exit `2` when it
  cannot measure. `--build` adds the one check that does need a daemon and
  reports *unmeasurable* when there is none.
- `docs/docker.md` documents the image, the volumes, the uid, the schedule and
  the audit's code table; 88 test functions in `tests/test_docker_packaging.py`
  prove every code is reachable and that the committed tree is clean.

### Architectural decisions

1. **Two stages, one artefact.** The single-stage version of this Dockerfile is
   three lines shorter and ships setuptools, a pip download cache and the wheel
   itself. Building the wheel in `builder` and copying only `/wheels` into
   `runtime` makes "no compiler in the image" a property of the layering rather
   than a promise in a comment — and `docker.runtime.build_tools` fails if an
   `apt-get install` ever appears in the final stage.
2. **`--no-index` is the line that matters.** Without it the runtime stage
   installs from PyPI, which means the *build* needs the network in the stage
   that was supposed to need nothing, and the image can be built differently on
   a day PyPI is unreachable. Installing from the local wheel is what makes
   "the run needs no network" true rather than likely.
3. **Exec form, because exit codes are the deliverable.** The Day 3 contract
   stops at the container boundary unless PID 1 is the tool. `ENTRYPOINT
   organizer` puts `/bin/sh` there; `ENTRYPOINT ["organizer"]` does not. The
   workflow asserts `2` and `1` from `docker run` so the contract is tested
   where it is easiest to lose.
4. **Cron is a hostile environment, so the example is defensive.** No TTY, no
   terminal, no `$PWD`, no notion of how long the last run took. Hence `flock
   -n`, absolute mounts, `--rm`, and a redirect — four properties, each one
   checkable as text, each one a way a nightly job fails silently.
5. **A static audit, because a daemon is not always there.** The interesting
   defects in a Dockerfile are textual: a floating tag, a root user, a shell
   form, a `COPY` of an ignored path. All of them are decidable without
   building, which is why this gate runs in the normal `pytest` suite on any
   machine and the daemon-dependent half is opt-in.

### Defects found

| Defect | Where | What it would have done |
| --- | --- | --- |
| A `COPY --from` flag parsed as a source path | `tools/docker_packaging.py`, `parse_dockerfile` | `COPY --from=builder /wheels /wheels` was read as three sources — `--from=builder`, `/wheels`, `/wheels` — so the audit reported two missing files against a correct instruction, and the flag would have been invisible to the stage check. Instructions now split flags out before arguments. |
| A wrapped crontab line that hid its own redirect | `docker/crontab.example`, and the audit's reader | The example was written across four backslash-continued lines. Cron has **no** line continuation, so the installed entry would have run `docker run ... \` and nothing else — and the audit, which took only the physical line containing `docker run`, would have reported `cron.no_log` for a file that looked correct. The example is now one physical line, and the reader joins continuations so a wrapped file is judged whole. |

### Lessons

1. **The artefact nothing executes is the artefact that rots.** Every other file
   in this repository is imported, linted, formatted or type-checked by
   something. A Dockerfile is read by a daemon that a contributor may not have.
   Turning its claims into a text audit was the only way to make them fail a
   build.
2. **A gate should catch what the tool it gates cannot.** `docker build` fails on
   a missing file; it does not fail on a file excluded by `.dockerignore` — that
   layer is simply empty, and the image breaks at run time. `docker.copy.ignored`
   exists because the build is silent exactly where the mistake is expensive.
3. **Cron's grammar is narrower than it looks.** A backslash at the end of a
   crontab line is part of the command, not a continuation. The first draft of
   the example was a four-line job that would have installed as a truncated one,
   which is the kind of defect that shows up as "the job runs but does nothing"
   at 02:15.
4. **Pin what a schedule depends on.** `latest` is convenient for a person who
   types `docker run` and hostile to a job that runs at 02:15 unattended: the
   image changes under the host without a commit here. Both base images carry a
   minor version and a Debian release, and the audit rejects anything without a
   version in its tag.
5. **Say what the gate cannot prove.** A GitHub runner has no cron daemon, so
   the schedule is audited as text, not executed. The documentation says so
   instead of implying otherwise — a limit stated is a limit a reader can work
   around.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | 104 files unchanged |
| `pytest` | passing, 0 failed (+88 test functions) |
| `pytest --cov` | at or above the 90% floor |
| `python tools/docker_packaging.py` | PASS — 2 stages, 0 findings |
| `python tools/docker_packaging.py --json` | one document, `ok: true`, 40 codes documented |
| `python tools/typecheck.py` | PASS — 6 phases, 33 targets, 0 errors |
| `python tools/final_verification.py` | PASS — freeze re-cut over the new files |

---

## Day 34 — Maintenance: the gates arrive before the commit, not after it

**Branch:** `feat/datheon-day-34-precommit` · **PR:** #38
**Scope:** Backlog §5 — *add a `pre-commit` configuration (black, flake8,
end-of-file-fixer)*. Every ledger row was `done`, so the run took the
highest-value backlog item and made it a ledger row of its own.

### Milestones

- `.pre-commit-config.yaml` installs the three gates the plan names —
  `black` @ `24.10.0`, `flake8` @ `7.1.1`, `end-of-file-fixer` @ `v5.0.0` — and
  the four hygiene hooks that make the first patch on a file a patch about that
  file: `trailing-whitespace` with `--markdown-linebreak-ext=md`,
  `mixed-line-ending --fix=lf`, `check-yaml`, `check-toml`,
  `check-added-large-files --maxkb=1024` and `check-merge-conflict`.
- Both formatter pins satisfy the floor `pyproject.toml` already declared
  (`black>=24.1`, `flake8>=6.1`), and **neither hook is passed a line length**:
  `black` reads `[tool.black] line-length = 100`, `flake8` reads
  `setup.cfg`'s `max-line-length = 100` — the same two declarations CI reads.
- `tools/precommit_config.py`: a static audit of the declaration, 12 finding
  codes, no network and no hook installation — floating revisions, pins below
  the declared floor, arguments that contradict the project's settings,
  `files`/`exclude` patterns that hide shipped code, unknown stages,
  token-shaped strings, the whitespace the hygiene hooks would rewrite (read
  off the git index, which is the set the hooks see), and a page that stops
  documenting a code the tool can emit.
- `docs/precommit.md` documents the hook table, the twelve codes and the two
  datasets the first run repaired; it is wired into the `mkdocs.yml` nav under
  *Continuous integration*, and `pre-commit>=3.7` joins the `dev` extra.
- 129 test functions in `tests/test_precommit_config.py`: every finding code is
  fed a tree that breaks exactly one rule, the requirement/revision/argument
  parsers get their own tests, and the committed tree is audited as it stands.

### Architectural decisions

1. **The gate is a declaration, so the declaration needs a gate.** YAML does not
   validate a hook configuration: a `rev` that points at a branch, a hook scoped
   out of the code it exists to check, or a `--line-length` that overrides the
   project's setting all leave a configuration that exits `0` and checks less
   than it appears to. Auditing the file as data is what turns those into
   failures.
2. **One declaration, not two.** Passing `--line-length 100` to the `black` hook
   would work today and drift the first time `[tool.black]` changes. The
   configuration passes no such argument, and `precommit.args` fails if one is
   ever added that disagrees with the file it duplicates.
3. **Pins must be comparable, not merely present.** `rev: v5.0.0` and
   `rev: 24.10.0` are two spellings of the same idea, so the audit parses the
   version out of either and compares it with the floor `pyproject.toml`
   declares — a hook older than the CI job formats files the runner then
   rejects.
4. **Check the hygiene hooks without running them.** `end-of-file-fixer`,
   `trailing-whitespace` and `mixed-line-ending` are pure functions of a file's
   bytes, so the audit reimplements their verdict over the git index in-process.
   That is why the two defects below were found by the normal `pytest` run, on a
   machine with no `pre-commit` installed and no network.
5. **Markdown's two-space break is a feature, not noise.** A naive whitespace
   hook reflows every paragraph in `docs/`. The hook is given
   `--markdown-linebreak-ext=md` and the local check applies the same rule, so
   the gate cannot quietly reformat the documentation it is protecting.

### Defects found

| Defect | Where | What it would have done |
| --- | --- | --- |
| Two shipped datasets ended without a final newline | `projects/04_terminal_assistant/intents.json`, `sample_faq.json` | No test noticed, because `json.load` does not care. The first patch to touch either file would have carried a one-line "no newline at end of file" diff, which is exactly the noise the hook exists to keep out of a review. Both files now end in a single newline, and `precommit.whitespace` fails if a third one stops doing so. |
| The file count in the audit's own report was wrong when git was absent | `tools/precommit_config.py`, `audit_tree` | The hygiene scan fell back to walking the tree but the report still said `files: 0`, because the count came from the git listing that had failed. The audit now resolves the file list once and reports what it actually read — a report that undercounts is a report that hides how much was checked. |

### Lessons

1. **A gate that runs late teaches late.** Every rule here already existed; the
   only thing that changed is *when* a contributor learns about it. Moving a
   check from the runner to the commit costs nothing and removes a whole class
   of review comment.
2. **The hooks see the index, not the tree.** Pre-commit checks tracked files,
   so the audit reads `git ls-files` rather than walking the directory — which
   is also why the git-ignored `portfolio_summary.csv` (CRLF, written by the
   portfolio demo) is correctly not a finding.
3. **Pin the tool that decides your diff.** `rev: main` on a hook repository
   means the gate changes without a commit in this repository. A pin is the
   cheapest kind of reproducibility and the easiest to leave out.
4. **Let the documentation fail the build.** `precommit.docs` fails when
   `docs/precommit.md` stops naming a code the tool can emit, so the table of
   codes cannot fall behind the checks — the same trick the Docker audit uses
   with its own page.
5. **Say what the gate cannot prove.** The audit never installs a hook and never
   touches the network, so it proves the declaration agrees with the repository,
   not that a hook resolved on PyPI. The page says so instead of implying
   otherwise.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | unchanged |
| `pytest` | passing, 0 failed (+129 test functions) |
| `python tools/precommit_config.py` | PASS — 3 repos, 9 hooks, 0 findings |
| `python tools/precommit_config.py --json` | one document, `ok: true`, 12 codes documented |
| `python tools/final_verification.py` | PASS — freeze re-cut over the new files |

---

## Day 35 — Maintenance: the two documents no gate was reading

**Branch:** `feat/datheon-day-35-community-health` · **PR:** #39
**Scope:** Backlog §5 — *add a `SECURITY.md` and a `CODE_OF_CONDUCT.md`*. Every
ledger row was `done`, so the run took the highest-value item still open in the
backlog and made it a ledger row of its own. The Codecov item needs an external
account and a network round trip that no local gate can verify, and the demo
video is not something a scheduled run can record; this one could be built,
checked and merged in a single run.

### Milestones

- `SECURITY.md`: the support matrix, the private reporting route (GitHub's
  security-advisory form), what to include in a report, a response commitment in
  days, scope in and out, the rule for a committed credential (**rotate, do not
  open a cleanup PR** — the value stays in the history either way), and a safe
  harbour statement.
- `CODE_OF_CONDUCT.md`: an adaptation of the **Contributor Covenant 2.1** with
  the attribution the licence requires, a named enforcement contact, a
  five-day acknowledgement commitment, and the covenant's four-tier enforcement
  ladder (correction, warning, temporary ban, permanent ban) written out.
- `tools/community_health.py`: a static audit of both documents — **11 finding
  codes**, standard library only. Location (root, `.github/`, `docs/`), required
  sections, a private channel, the support matrix against `pyproject.toml`, a
  response commitment, the covenant declaration, an enforcement contact,
  placeholders, token shapes, and reachability from `README.md` and
  `CONTRIBUTING.md`.
- `docs/community_health.md` documents every code, is wired into the `mkdocs.yml`
  nav under *Continuous integration*, and is itself checked: the tool fails when
  the page stops naming a code it can emit.
- 40 test functions in `tests/test_community_health.py`: every code is fed a
  checkout that breaks exactly one rule, the parsers (table rows, covenant
  window) are tested on their own, and the committed policies are audited as
  they stand.
- The audit runs in CI on the designated cell, next to the CI-matrix and I/O
  audits, with `--strict`.

### Architectural decisions

1. **A policy is a declaration, so the declaration needs a gate.** Nothing in
   this repository read `SECURITY.md` or `CODE_OF_CONDUCT.md`. A support matrix
   goes stale on the next version bump; a placeholder survives review because a
   reviewer reads intent rather than text. Reading both documents as data is
   what turns those into failures instead of prose nobody re-reads.
2. **The version check reads table rows, never prose.** A version mentioned in a
   sentence is not a support claim. Counting prose would let the matrix rot while
   the audit stayed green — the exact failure the check exists to catch.
3. **The covenant version is read in a window around its name.** A `3.10`
   elsewhere in a code of conduct is a Python version. Reading the first
   `major.minor` in the file would accept a document that never declared
   anything, which is worse than no check at all.
4. **`2` for "I could not measure".** If the root is not a directory, or neither
   policy exists anywhere, the tool says so and exits `2`. "Not written yet" and
   "wrong path" are indistinguishable from inside the audit, and a gate that
   reports success on either is not a gate.
5. **The unreadable version is a warning, not an error.** A checkout with no
   `pyproject.toml` is a partial checkout, not a broken policy; `--strict` is
   where that becomes a failure.

### Defects found

| Defect | Where | What it would have done |
| --- | --- | --- |
| The first `health.link` test expected one finding, not two | `tests/test_community_health.py` | A `CONTRIBUTING.md` that links neither policy produces two findings, one per policy. The assertion was written for the first one only — and it failed, which is the point of writing the test before trusting the tool. The test now pins both codes *and* their order. |
| A covenant check that accepted any number in the file | `tools/community_health.py`, `covenant_version` | The fallback scanned the whole document for `major.minor`, so "Runs on Python 3.10" declared a covenant version. The check now reads a 120-character window around the words "Contributor Covenant", and a test feeds it a file whose only numbers are a Python version. |

### Lessons

1. **The files with no tests are the files with no reviewer.** Every other
   artefact here is measured by something; these two were measured by nothing,
   and they are the two a stranger reads first.
2. **A promise needs a number in it.** "We will respond promptly" cannot be
   checked, by the reporter or by the audit. "Within 3 business days" can be.
3. **A policy that names no channel is a policy that points at the issue
   tracker.** For a security report that is a disclosure, which is why
   `health.channel` fails rather than warns.
4. **Do not ship a cleanup PR for a leaked credential.** The value stays in the
   history; the fix is rotation, which only the owner can do. The policy says so
   explicitly, because the intuitive fix is the wrong one.
5. **Audit the document that documents the audit.** `health.docs` fails when
   `docs/community_health.md` stops naming a code, the same trick the pre-commit
   audit uses on its own page.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | unchanged |
| `pytest` | passing, 0 failed (+40 test functions) |
| `python tools/community_health.py` | PASS — both policies, support matrix names 1.1.0, 11 codes documented |
| `python tools/community_health.py --json` | one document, `ok: true` |
| `python tools/docs_site.py` | PASS — new page is in the nav |
| `python tools/ci_matrix.py` | PASS — the new step leaves the matrix contract intact |
| `python tools/readme_audit.py` | PASS — the new README section links resolve |
| `python tools/final_verification.py` | PASS — freeze re-cut over the new files |

## Day 36 — Maintenance: publishing the number the gate already computes

**Branch:** `feat/datheon-day-36-coverage` · **PR:** #40
**Scope:** Backlog §5 — *ship a GitHub Actions workflow that publishes coverage
to Codecov*. Every ledger row was `done`, so the run took the highest-value item
still open. Day 35's log deferred this one because it "needs an external account
and a network round trip that no local gate can verify" — true of the *upload*,
false of the *declaration*: the workflow, the Codecov config and their agreement
with `pyproject.toml` are all files, and files can be audited without an account
or a network. The upload itself is tokenless (GitHub OIDC) and non-blocking, so
nothing about it can make a green build red.

### Milestones

- `.github/workflows/coverage.yml`: one run of the suite producing both reports
  (`--cov-report=xml:coverage.xml`, `--cov-report=json:coverage.json`,
  `--cov-fail-under=0` so the gate owns the verdict), the same 90% floor applied
  through `tools/coverage_gate.py --report-only --from-json coverage.json`, both
  reports kept as a fourteen-day artefact under `if: always()`, and the XML
  uploaded with `codecov/codecov-action@v5` — `use_oidc: true`,
  `fail_ci_if_error: false`, `files: ./coverage.xml`. `permissions:` is
  `contents: read` plus `id-token: write`; a `concurrency` group cancels a
  superseded push so a stale report cannot land after a newer one.
- `codecov.yml`: project target `90` (equal to `fail_under`), a `1%` threshold
  that absorbs rounding rather than a real drop, a stricter `85%` patch target so
  a small change cannot ride in on the coverage of the files around it, an
  `ignore` list mirroring `[tool.coverage.run] omit`, and the `unittests` flag
  with `carryforward: false`.
- `tools/coverage_report.py`: the audit. **14 finding codes**, standard library
  plus PyYAML, no network, no Codecov account — it reads the workflow,
  `codecov.yml`, `pyproject.toml`, `.gitignore` and its own page as data. Exit
  `1` on a finding, `2` when it cannot measure (no root, no PyYAML, unparsable
  YAML, or no `fail_under` to compare against).
- `docs/coverage_reporting.md` documents every code, joins the site nav under
  *Quality gates*, and is itself checked: the tool fails when the page stops
  naming a code it can emit.
- 69 test functions in `tests/test_coverage_report.py`: every code is fed a
  checkout that breaks exactly one rule, the parsers (trigger forms, produced
  report paths, glob bases, the TOML reader) are tested on their own, the
  false positive that would teach a reader to ignore the token scan (a commit SHA
  pinned as `@<40 hex>`) is pinned as a non-finding, and the committed pipeline
  is audited as it stands.
- The audit runs in CI on the designated cell with `--strict`, next to the
  CI-matrix, I/O and community-health audits.

### Architectural decisions

1. **Audit the declaration, not the upload.** A test suite cannot reach Codecov,
   and a check that needed to would be unrunnable on a fork. Every rule here is
   about files: the workflow names the report the job writes, the action carries
   a version, the target equals the floor, the ignore list mirrors `omit`. Those
   are the failures that actually happen, and all of them are visible offline.
2. **The upload may not decide the build's colour.** `fail_ci_if_error: false`
   is a rule, not a preference. Codecov being down is not a fact about this code,
   and the local gate has already produced the verdict that matters.
3. **Tokenless by default.** `id-token: write` plus `use_oidc: true` means a
   public repository stores no credential for this pipeline. The audit accepts
   either form — OIDC or `${{ secrets.CODECOV_TOKEN }}` — and fails on a literal,
   because the one thing that must never reach the file is the token itself.
4. **`auto` is not a target.** A Codecov project target of `auto` is read off the
   previous commit, so it can never equal a declared floor and no local gate can
   predict it. The audit requires a number, and that number has to be `90`.
5. **A missing `fail_under` is exit 2, not exit 0.** With no floor there is
   nothing to compare a target against, and "the target agrees with the floor"
   would be vacuously true. Unmeasurable and passing must not look alike.
6. **An unfiltered trigger is a warning.** `push:` with no `branches` filter runs
   on every branch. That is noisy — a feature branch publishes a number a reader
   expects from `main` — but it is not wrong, so `--strict` is where it fails.

### Defects found

| Defect | Where | What it would have done |
| --- | --- | --- |
| The shipped-module guard compared a filename with its stem | `tools/coverage_report.py`, `audit_config` | The guard checked `_base_of(entry) in {"projects", "datheon", *modules}`, so an ignore entry of `"caching.py"` produced the base `caching.py`, which is not in a set containing `caching` — a core module could be hidden from the badge and the audit stayed green. The test written for it failed, which is the point of writing the test before trusting the tool; the guard now strips a `.py` suffix before comparing. |
| The first literal-token test expected one finding | `tests/test_coverage_report.py` | A literal written into the `token:` input breaks two rules — the input is not a secret reference, and the literal is a credential — so the audit reported two findings where the test asserted one. The test now pins both, and asserts that the report masks the value rather than reprinting it. |
| The `coverage.trigger` row documented one behaviour, the code has two | `docs/coverage_reporting.md` | An unfiltered trigger is a warning while a filter excluding `main` is an error; the table described only the error. One row, both behaviours, now written down — the same drift `coverage.docs` exists to catch. |

### Lessons

1. **"Needs an external account" is usually "needs a file".** The upload needs
   Codecov; the *claim* the upload makes is declared in two files that are right
   here. Auditing the declaration is what makes the pipeline reviewable on a
   fork with no credentials at all.
2. **A report that dies with the log is a report nobody reads.** The Day 20 gate
   was correct and invisible. Publishing the number is what turns it into
   something a reviewer can compare between two pull requests.
3. **Two floors is no floor.** The single most valuable check here is that
   Codecov's project target equals `fail_under`: the failure mode is a green
   badge on a build the local gate failed, which no amount of CI watching catches.
4. **Only scan for secrets where a secret can be written.** The token scan reads
   lines that mention a token, so a commit SHA pinned as `@<40 hex>` — which this
   repository may well adopt — does not trip it. A check with false positives is
   a check people learn to ignore.
5. **Non-blocking uploads need a local artefact.** With
   `fail_ci_if_error: false`, a broken upload is silent by design. Keeping
   `coverage.xml` as an artefact is what makes that silence debuggable.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | unchanged |
| `pytest` | passing, 0 failed (+69 test functions) |
| `python tools/coverage_report.py` | PASS — target matches `fail_under` 90%, XML kept and uploaded, 14 codes documented |
| `python tools/coverage_report.py --strict` | PASS — no warnings |
| `python tools/docs_site.py` | PASS — new page is in the nav |
| `python tools/ci_matrix.py` | PASS — the new step leaves the matrix contract intact |
| `python tools/release.py` | PASS — the `[Unreleased]` entry parses |
| `python tools/coverage_gate.py --minimum 90` | PASS — floor met with the new test file |
| `python tools/final_verification.py` | PASS — freeze re-cut over the new files |

---

## Day 37 — Maintenance: a gate that honours the declaration it audits

**Branch:** `fix/datheon-day-37-gitattributes` · **PR:** #41
**Date:** 2026-11-29 · **Mode:** maintenance (§5 backlog — every ledger row is `done`)
**Scope:** Backlog §5 — *fix the Windows cells*. `tests/test_precommit_config.py`
has been red on all four `windows-latest` cells since Day 34. The cause was one
line in the audit, not nine defects in the tree: `audit_whitespace` reported
`CRLF line endings` for any tracked file whose bytes contained `\r\n`, without
asking whether git had put them there. On Windows the checkout does, so the
audit failed a tree that was correct on every platform and the Day 24 matrix —
the only place it shows — carried four red cells that said nothing about the code.

### Milestones

- `tools/precommit_config.py` grew a small `.gitattributes` reader:
  `parse_gitattributes` (ordered rules, `attr`, `attr=value`, `-attr`, `!attr`),
  `AttributeRule.matches` (git's precedence: a bare pattern matches a basename at
  any depth, a pattern with a slash matches the whole path, a leading slash
  anchors at the root, `a/**/b` also covers `a/b`), `path_attributes` (last
  matching rule wins, `!attr` clears), `declares_binary` (`binary` or `-text`)
  and `normalises_newlines` (`eol=lf`, `eol=crlf`, `text`, `text=auto`).
- `audit_whitespace` reads those rules once per run, skips a path declared
  binary *before* decoding it, and withholds the CRLF finding from a path whose
  endings git converts. The trailing-whitespace and final-newline checks still
  run on every text file, so the fix removes one false positive and nothing else.
- `docs/precommit.md` gains a section on the three readings — binary, converting,
  and uncovered — with the table a reader can check a path against.
- 20 new test functions in `tests/test_precommit_config.py`: the parser on
  comments, blank lines and the three attribute markers; the matcher on basenames,
  slashed patterns, anchors and `**`; the audit on a CRLF file that is covered
  (clean), uncovered (a finding), and explicitly unspecified (a finding again);
  and one test that walks the real index and asserts the committed
  `.gitattributes` governs every tracked file that is not declared binary.
- `CHANGELOG.md` records the fix under `[Unreleased] → Fixed`; the §5 backlog
  item is struck through in `docs/internship_milestones_plan.md`.

### Architectural decisions

1. **A declaration outranks an observation.** Every other check in this module
   compares two files. This one compares a file to the working tree, which is
   the one thing in a repository that is *supposed* to differ between runners —
   `.gitattributes` exists precisely to describe how. Reading it is not leniency;
   it is the only way the check can mean the same thing on three operating
   systems.
2. **The fix narrows one finding, not the gate.** The alternative — stop checking
   CRLF altogether — would have made the matrix green by deleting the check. A
   path no rule covers still fails, and the tests pin that case next to the case
   that passes, so a future "simplification" that widens the tolerance breaks a
   test rather than a reviewer's trust.
3. **Binary is decided before the bytes are read.** A `binary` declaration now
   short-circuits the suffix list and the null-byte probe, which is both faster
   and more honest: the file was never text, so decoding it was never meaningful.
4. **`-text` is not a line-ending rule.** It marks a file binary. `normalises_newlines`
   therefore answers `False` for it, and `declares_binary` removes the path
   first — two questions with one owner each, rather than one predicate that
   returns "yes" for two different reasons.
5. **The regression guard lives on the real index.** A fixture tree proves the
   parser; only the committed tree proves the repository is covered by its own
   rule. That test would have caught the Day 34 breakage on the day it landed.

### Defects found

| Defect | Where | What it would have done |
| --- | --- | --- |
| The CRLF finding ignored `.gitattributes` | `tools/precommit_config.py`, `audit_whitespace` | Reported nine correct files as defects on every `windows-latest` cell — four red cells out of twelve, for a tree that was identical to the one that passed on Linux. |
| `normalises_newlines` answered for two questions at once | the same module | The first draft returned `True` for `-text` (binary) as well as for `eol=lf`, which made the predicate unreadable and would have hidden a genuinely uncovered CRLF file if the skip order ever changed. The test written against it failed, and the predicate now answers only the line-ending question. |

### Lessons

1. **A gate that is red on a platform is a gate people skip.** Nine failures with
   one cause is not nine times the signal — it is a lesson in ignoring the tool.
   The cost of the false positive was paid by every later run on that platform.
2. **Test the declaration, not the checkout.** Anything that reads the working
   tree has to ask what the working tree is *supposed* to look like; the answer
   is already committed, two directories up.
3. **Write the negative case in the same test file.** "CRLF is tolerated" is half
   a specification. "CRLF is tolerated where declared and reported where it is
   not" is the whole of it, and it is the half that keeps the check alive.
4. **Fix the cause the matrix names.** The four red cells pointed at line endings;
   the tempting fix was to make the test skip on Windows. That would have moved
   the failure into the place nobody looks.

### Verification

| Check | Result |
| --- | --- |
| `python -m compileall` | clean |
| `flake8 .` | 0 findings |
| `black --check .` | unchanged, 110 files |
| `pytest` | passing, 0 failed (149 test functions in `tests/test_precommit_config.py`) |
| `python tools/precommit_config.py` | PASS — 3 repos, 9 hooks, every tracked file clean |
| `python tools/final_verification.py` | PASS — 23/23 checks green, freeze re-cut over the changed files |
