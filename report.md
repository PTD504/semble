# Candidate Issues for `semble` Upstream First Contribution

I have reviewed the `semble` repository, which is a fast, token-efficient code search tool for AI agents running completely locally.

I observed the rules in `CONTRIBUTING.md`, executed checks (`make test`, `make lint`, `make typecheck`, `make pre-commit`), and reviewed the core functionality across `index`, `search`, and `cli`.

I propose the following three focused, contribution-friendly issues.

---

## Issue Candidate 1: Missing serialization of `_content` field in index metadata (Bug)

- **Title**: `SembleIndex.load_from_disk` loses `content` configuration due to missing serialization
- **Severity**: Medium
- **Affected files**: `src/semble/index/index.py`
- **Evidence**: `SembleIndex` instances instantiated via `SembleIndex.from_path` (or `from_git`) take a `content` configuration parameter specifying whether it includes code, docs, and/or configs. However, when `index.save(out_path)` is called, the list of indexed `ContentType` instances is *not* saved to `metadata.json`. Later, when `SembleIndex.load_from_disk()` is used, it sets `content=_DEFAULT_CONTENT` (via default `__init__` kwargs) effectively ignoring the fact that it may have been created for docs/config as well. This causes the `search` function to fallback to the `ContentType.CODE` behavior (which implies `rerank=True`) regardless of how the index was created.
- **Minimal reproduction**:
  ```python
  from semble.index.index import SembleIndex
  from semble.types import ContentType
  index = SembleIndex.from_path(".", content=[ContentType.DOCS])
  index.save("my_index")
  loaded = SembleIndex.load_from_disk("my_index")
  print(loaded._content) # Prints: (<ContentType.CODE: 'code'>,) instead of DOCS
  ```
- **Why this belongs in semble**: Persisting and accurately reloading search indexes is a core feature for the CLI and library usage. Losing the `content` type on load changes query reranking behavior.
- **Upstream GitHub Issue Body**:
  ```markdown
  When saving and subsequently loading a pre-built index, the `SembleIndex._content` configuration isn't persisted in the metadata.

  Currently, `SembleIndex.save()` writes only `root_path`, `time`, and `model_path` to `metadata.json`. When `SembleIndex.load_from_disk()` is called, it initializes the index using the default content `(_DEFAULT_CONTENT)` which is `ContentType.CODE`.

  If the user created an index with `--content docs`, saved it, and then reloaded it, the loaded index behaves as if it's indexing code, incorrectly applying `rerank=True` to non-code searches in `search()` which is sub-optimal for documentation searches.

  We should add `content` to the saved `metadata.json` dictionary and read it during `load_from_disk`.
  ```
- **Suggested Implementation Plan**:
  1. Modify `SembleIndex.save` to write `[c.value for c in self._content]` to the `metadata.json` under key `content`.
  2. Modify `SembleIndex.load_from_disk` to read `metadata.get("content")`, map them back to `ContentType`, and pass `content` to the `__init__` constructor.
- **Tests to add/update**: Add a test in `tests/index/test_index.py` that asserts that `index._content` matches after a `save` and `load_from_disk` roundtrip when initialized with non-default contents like `ContentType.DOCS`.
- **Risk Level**: Low.

---

## Issue Candidate 2: CLI traceback instead of clean error for missing index (Bug)

- **Title**: CLI commands emit raw Python traceback instead of clean error when `--index` path doesn't exist
- **Severity**: Low
- **Affected files**: `src/semble/cli.py`
- **Evidence**: If a user runs `semble search "foo" --index missing_dir` or `semble find-related src/file 1 --index missing_dir`, the command crashes with a raw `FileNotFoundError` from `SembleIndex.load_from_disk()`.
- **Minimal reproduction**: `uv run semble search "query" --index missing_directory`
- **Why this belongs in semble**: CLI tools should handle common user errors (like providing wrong paths to an index) with friendly stderr messages rather than crashing with raw stacktraces, leading to better developer experience.
- **Upstream GitHub Issue Body**:
  ```markdown
  If a user runs `semble search` or `semble find-related` with an `--index` path that does not exist, the CLI crashes with a raw Python stacktrace.

  ```
  Traceback (most recent call last):
    ...
    FileNotFoundError: Index not found at missing_directory
  ```

  To improve the CLI user experience, we should catch `FileNotFoundError` (and potentially other generic file errors) when loading the index in `cli.py` and print a clean error message to `sys.stderr`, then exit the process gracefully with code 1.
  ```
- **Suggested Implementation Plan**:
  1. In `src/semble/cli.py` where `SembleIndex.load_from_disk(args.index)` is called, wrap it in a `try...except FileNotFoundError as e`.
  2. In the `except` block, print the error as `print(f"Error: {e}", file=sys.stderr)` and exit the program using `sys.exit(1)`.
- **Tests to add/update**: Add a test in `tests/test_cli.py` invoking the search command with a fake index dir and asserting `SystemExit` is raised and `stderr` output contains the clean error.
- **Risk Level**: Low.

---

## Issue Candidate 3: Incomplete deprecation warning usage for `--include-text-files` in CLI (Maintainability)

- **Title**: Unify processing of deprecated `--include-text-files` CLI flag using internal `_apply_include_text_files` helper.
- **Severity**: Low
- **Affected files**: `src/semble/cli.py`
- **Evidence**: `src/semble/cli.py` currently duplicates the logic to issue the `DeprecationWarning` for the deprecated flag `--include-text-files` inside its local `_resolve_content()` function. Meanwhile, `src/semble/index/index.py` already exposes a robust utility function `_apply_include_text_files` that performs the exact same mapping and warning dispatch. By reusing `_apply_include_text_files` in `cli.py` and dropping `_resolve_content`, we can maintain a single source of truth for handling this deprecation behavior.
- **Why this belongs in semble**: Improves internal code reusability, minimizes redundant code, and avoids duplicate string declarations for warnings. This makes the codebase cleaner and easier to maintain.
- **Upstream GitHub Issue Body**:
  ```markdown
  In `semble.cli`, there is a `_resolve_content` function that handles the conversion of `--content` arguments and manually emits a `DeprecationWarning` for the deprecated `--include-text-files` flag.

  The core library (`semble.index.index`) already implements this exact resolution and warning logic internally using `_apply_include_text_files()`. To DRY up the codebase, the CLI should just use the internal module's `_apply_include_text_files` directly instead of maintaining identical redundant logic in `_resolve_content`.
  ```
- **Suggested Implementation Plan**:
  1. Remove `_resolve_content` function from `src/semble/cli.py`.
  2. Import `_apply_include_text_files` from `semble.index.index` into `cli.py`.
  3. Replace calls to `_resolve_content` with `_apply_include_text_files`.
- **Tests to add/update**: Ensure that `tests/test_cli.py` tests involving the `DeprecationWarning` still pass with the new implementation. No new tests strictly necessary since behavior shouldn't change.
- **Risk Level**: Low.

---

## Ranking & Recommendations

1. **Issue 1 (Index `content` loading serialization)**
2. **Issue 2 (CLI missing index traceback)**
3. **Issue 3 (DRYing deprecation warnings)**

**Why this ranking?**
1. **Issue 1** has the highest priority because it is an objective functional bug in how indices reload their configurations, modifying how a search handles rank boosting internally, while being small and easily testable. It's the most useful change here.
2. **Issue 2** is a very low-risk UX improvement for the CLI, ensuring clean messages over random tracebacks. Extremely fast diff and easily testable.
3. **Issue 3** is a codebase clean-up, which is nice but has no user-facing behavioral difference, placing it at the bottom.

**Recommendation:**
I recommend you open **Issue 1**, **Issue 2**, and **Issue 3** (in that order of priority) upstream to `semble`.
