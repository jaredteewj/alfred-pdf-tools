# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Alfred PDF Tools is an [Alfred](http://www.alfredapp.com/) workflow (macOS) that
optimizes, encrypts and manipulates PDF files via Alfred file actions. The
actual logic lives in `src/alfred_pdf_tools.py`, a docopt-based CLI script that
Alfred invokes with flags like `--optimize`, `--encrypt`, `--mrg`, `--slice-multi`,
etc. (see the docstring at the top of that file for the full list of actions).

## Commands

Run all commands from the repository root.

### Tests

```bash
python -m unittest discover tests
```

Run a single test case or method:

```bash
python -m unittest tests.test_alfred_pdf_tools.AlfredPdfToolsTests.test_merge
```

Tests live in `tests/test_alfred_pdf_tools.py`, add `./src` to `sys.path` to
import `alfred_pdf_tools` directly, and exercise the file-action functions
against sample PDFs in `resources/`. Some tests write/overwrite files in
`resources/` (e.g. `merge`, `split_count`/`split_size` produce derived PDFs
there), so re-running tests can mutate that directory's contents.

### Linting

```bash
pylint $(git ls-files '*.py')
bandit -c .bandit src/alfred_pdf_tools.py src/workflow/*.py tests/*.py
```

Both are run in CI (`.github/workflows/python-app.yml`) on `macos-latest` with
Python 3.9, alongside the unittest suite. Code style follows
[Black](https://github.com/psf/black).

## Architecture

### Entry point and dispatch

`src/alfred_pdf_tools.py` is the single entry point. `main()` parses CLI args
with `docopt` (the docstring at the top of the file *is* the CLI spec — keep it
in sync with `main()`'s `if/elif` dispatch when adding/changing actions), reads
the selected file paths from the `abs_path` environment variable (tab-separated
paths injected by the Alfred workflow), and dispatches to the corresponding
file-action function (`optimize`, `deskew`, `encrypt`, `decrypt`, `merge`,
`split_count`, `split_size`, `slice_`, `crop`, `scale`, `get_progress`).

### Error handling

File-action functions are wrapped with the `@handle_exceptions` decorator,
which catches a fixed set of exceptions (`ValueError`, `pypdf.errors.PdfReadError`,
and the workflow-specific `DoubleQuotesPathError`, `SelectionError`,
`MultiplePathsError` defined at the top of the module) and turns them into
user-facing Alfred notifications via `workflow.notify`. New failure modes that
should surface to the user need both a custom exception (subclassing
`AlfredPdfToolsError`) and a corresponding branch in `handle_exceptions`.

### Vendored dependencies

`src/` vendors its third-party dependencies rather than relying on a package
manager at runtime (Alfred workflows ship as self-contained bundles):

- `src/pypdf/` — vendored copy of the [pypdf](https://github.com/py-pdf/pypdf)
  library used for all PDF reading/writing/manipulation.
- `src/workflow/` — vendored copy of the
  [Alfred-Workflow](https://github.com/deanishe/alfred-workflow) helper library
  (`Workflow`, `notify`, icons, background helpers, self-update via
  `UPDATE_SETTINGS`/`wf.start_update()`).
- `src/docopt.py`, `src/typing_extensions.py` — single-file vendored deps.
- `src/bin/k2pdfopt` — the bundled [k2pdfopt](http://www.willus.com/k2pdfopt/)
  binary, invoked via `subprocess` for the `optimize`/`deskew` actions
  (`run_k2pdfopt`).

When bumping a vendored dependency's version, replace the vendored source
directly (see commit history for examples like "Bump pypdf version to x.y.z").

### Progress tracking

`optimize`/`deskew` shell out to `k2pdfopt` and parse its stdout in
`run_k2pdfopt` to cache page-count/page-number progress via `wf.cache_data`.
The `--progress` action (`get_progress`) reads that cache and renders an Alfred
Script Filter feedback item with a spinner (`progress_bar`), re-running itself
(`wf.rerun`) until the job completes.

### Alfred workflow packaging

`src/info.plist` defines the Alfred workflow itself (objects, connections,
variables, the `suffix`/`abs_path` variables passed to the script). `src/icon.png`,
`src/checkmark.png`, and `src/prefs.plist` are workflow assets. `src/diagnosis.sh`
is a standalone diagnostics script users can run to report their environment
(Alfred/Python/PyCryptodome/macOS versions) when filing bug reports.
