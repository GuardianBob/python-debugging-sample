# Python Error Tracing & Debugging Utilities

Extracted from `ISMain/utils.py`. These four cooperating functions form a lightweight,
zero-dependency tracing toolkit that pinpoints **the exact file, function, and line
number** responsible for any log message or exception — without manually threading
context through your code.

| Function | Line | Role |
|----------|------|------|
| `log_message` | 14 | Core engine — prints a message tagged with the **caller's** line number and optionally logs it with the function name. |
| `print_line` | 35 | Thin wrapper around `log_message` for always-on output. |
| `debug` | 38 | Gated wrapper — only fires when the `DEBUGGING` environment variable is `True`. |
| `trace_error` | 333 | Exception handler — unwinds the traceback to report the precise file, line, and source text where an error was raised. |

---

## 1. `log_message` — the tracing engine (line 14)

```python
def log_message(message, log=False, log_level="debug", pause=False):
	try:
		# Get the previous frame in the stack (caller of the function that called log_message)
		caller_frame = inspect.currentframe().f_back.f_back
		line_number = caller_frame.f_lineno
		func_name = caller_frame.f_code.co_name
		filename = caller_frame.f_code.co_filename

		# Print the message with line number
		print(f"[ {line_number} ]: {message}")
		if pause:
			input("Press Enter to continue...")

		# Log the message if logging is enabled
		if log:
			log_func = getattr(logger, log_level, logger.debug)
			log_func(f"{message} - {func_name}() : line {line_number}")

	except Exception as e:
		print(f"Log function error: {e}")
```

### How it works

The key line is the **double frame walk**:

```python
caller_frame = inspect.currentframe().f_back.f_back
```

- `inspect.currentframe()` → the frame of `log_message` itself.
- `.f_back` → the frame of the function that *called* `log_message` (usually `debug` or `print_line`).
- `.f_back` (again) → the frame of **your actual application code** — the line you care about.

By walking back **two** frames, it skips past the wrapper layer (`debug`/`print_line`)
and reports the location in *your* code, not inside `utils.py`. From that frame it pulls:

| Attribute | Meaning |
|-----------|---------|
| `f_lineno` | The line number currently executing in the caller |
| `f_code.co_name` | The enclosing function name (e.g. `generate_date_ranges`) |
| `f_code.co_filename` | The absolute source file path |

### Parameters

- **`message`** — the text to surface.
- **`log=False`** — when `True`, also writes to the `DatabaseLogging` logger (persisted), not just stdout.
- **`log_level="debug"`** — selects the logger method dynamically via
  `getattr(logger, log_level, logger.debug)`, so the same call can emit `info`,
  `warning`, `error`, etc. with a safe fallback to `debug`.
- **`pause=False`** — when `True`, blocks on `input("Press Enter to continue...")`,
  turning any log point into an ad-hoc breakpoint for stepping through a run.

### Output shape

```
[ 524 ]: ranges built for quarter
```

and, when `log=True`, the persisted record reads:

```
ranges built for quarter - generate_date_ranges() : line 524
```

---

## 2. `print_line` — always-on wrapper (line 35)

```python
def print_line(message, log=False):
	log_message(message, log=log)
```

A convenience pass-through for output that should appear in **every** run regardless of
the debug flag. Because it adds exactly one frame between your code and `log_message`,
the engine's `.f_back.f_back` walk still resolves to your line — the wrapper stays invisible
in the reported location.

---

## 3. `debug` — environment-gated tracing (line 38)

```python
def debug(message, log=False, pause=False):
	if os.environ.get('DEBUGGING') == 'True':
		log_message(message, log=log, pause=pause)
```

`debug` is the everyday workhorse. It defers entirely to `log_message` but **only when the
`DEBUGGING` environment variable is set to `'True'`**. This means you can leave `debug(...)`
calls scattered throughout production code at zero runtime cost — they short-circuit
instantly when debugging is off, and light up with full file/function/line context the
moment you flip one environment variable.

### Real usages from the codebase

```python
# utils.py:497  (update_db_table)
debug('Updating model class table name to: ' + model_class._meta.db_table)

# utils.py:516  (generate_date_ranges_from_str)
debug(f"generate_date_ranges")

# utils.py:546  (check_dataframe_duplicates)
debug(f"Duplicate records found in column '{column}':")

# utils.py:549
debug("No duplicates found.")
```

When `DEBUGGING=True`, each of these prints with its **own** call-site line number
automatically — no need to hand-write line numbers or function names into the message.

---

## 4. `trace_error` — pinpoint where exceptions are raised (line 333)

```python
def trace_error(e, log=True):
	try:
		print(f"Error: {str(e)}")
		exc_type, exc_value, exc_traceback = sys.exc_info()
		filename, line_number, func_name, text = traceback.extract_tb(exc_traceback)[0]
		error_message = f"An error occurred in file {filename} on line {line_number} in {func_name}(): \n{text}"
		if log:
			logger.error(f"Error: {str(e)}")
			logger.error(error_message)
		print(f"{filename}:{line_number}: Error in {func_name}(): \n{text}")
	except Exception as e:
		print(f'trace_error Error: {e}')
```

### How it works

Where `log_message` walks the *call* stack, `trace_error` unwinds the **exception**
traceback:

1. `sys.exc_info()` returns the active exception's type, value, and traceback object.
2. `traceback.extract_tb(exc_traceback)` flattens that traceback into a list of frames.
3. Indexing `[0]` grabs the **origin frame** — the deepest point where the error was
   first raised — and unpacks it into `filename, line_number, func_name, text`, where
   `text` is the **actual source line** that failed.

### Output shape

```
Error: invalid literal for int() with base 10: 'abc'
C:\Coding\...\ISMain\utils.py:518: Error in generate_date_ranges_from_str():
current_start = start_date = datetime.strptime(start_date, '%Y-%m-%d')
```

That single line is formatted as `path:line:` — the exact format editors and terminals
recognize as a clickable jump target.

### Real usages from the codebase

```python
# utils.py:414  (write_csv)
except Exception as e:
	print(f"Error writing to CSV: \n{e}")
	return trace_error(e, True)

# utils.py:435  (save_dataframe_to_csv)
except Exception as e:
	return trace_error(e, True)

# utils.py:462  (save_to_csv)
except Exception as e:
	return trace_error(e, True)

# utils.py:529 / 541  (generate_date_ranges*)
except Exception as e:
	trace_error(e)

# redis.py:15, 29, 41, 50, 57
except Exception as e:
	return trace_error(e)
```

The pattern is consistent: every `try/except` in the data-loading and Redis layers
funnels its exception through `trace_error`, so **one line** in the logs tells you exactly
which source line blew up — even across files.

---

## How they trace errors across the whole application

These utilities give you two complementary lenses, both resolving down to
**file → function → line**:

```
                         ┌─────────────────────────────┐
   Your app code  ──────▶│ debug() / print_line()      │  (call-stack tracing)
   (any file)            │   └─▶ log_message()         │
                         │        inspect frame walk    │──▶ [ line ]: message
                         └─────────────────────────────┘     + func() : line N

                         ┌─────────────────────────────┐
   except blocks  ──────▶│ trace_error(e)              │  (exception tracing)
   (any file)            │   traceback.extract_tb()     │──▶ file:line: in func():
                         └─────────────────────────────┘     <source line>
```

1. **Flow tracing (proactive).** Sprinkle `debug(...)` through any function in any module.
   Each call self-reports its own line and function via the frame walk in `log_message`,
   so you can watch execution move through the codebase with accurate coordinates — and
   silence it all with a single environment variable.

2. **Error tracing (reactive).** Wrap risky operations in `try/except` and call
   `trace_error(e)`. No matter how deep the call chain, the traceback's origin frame is
   reported, pointing straight at the failing source line in the failing file.

3. **Unified persistence.** Both paths share the same `DatabaseLogging` logger
   (`logger = DatabaseLogging(__name__)`). With `log=True`, messages and errors are
   persisted with their function/line context, building a searchable history of *where*
   things happen — not just *what* happened.

4. **Dynamic severity.** `log_message`'s `getattr(logger, log_level, logger.debug)` lets a
   single helper emit at any log level, while `trace_error` always logs at `error`,
   cleanly separating routine traces from genuine failures.

---

## Time-saving benefits — jump straight to the failing line

- **Zero hunting through stack traces.** `trace_error` collapses a multi-frame Python
  traceback into one `file:line:` line. Instead of reading 20 lines of traceback to find
  the origin, you read one — and it's already the deepest, most relevant frame.

- **Editor/terminal click-to-jump.** The `f"{filename}:{line_number}:"` format is exactly
  what VS Code, PyCharm, and most terminals parse as a hyperlink. One click (or `Ctrl`+click)
  opens the file at the offending line. No manual scrolling, no copy-pasting line numbers.

- **No print-statement archaeology.** Traditional `print("here 1")`, `print("here 2")`
  debugging requires you to remember which message maps to which line. Here, `[ 524 ]:`
  prints the line number *for* you — the messages are self-locating, so you never lose
  track of which output came from where.

- **Leave-in, switch-on debugging.** Because `debug` is gated by `DEBUGGING`, trace points
  can live permanently in the code. Reproducing a production issue is `export DEBUGGING=True`
  and re-run — no editing, no redeploying instrumentation, no risk of forgetting to remove
  debug prints before commit.

- **Inline breakpoints without a debugger.** `pause=True` turns any `debug`/`log_message`
  call into a stop-and-inspect point via `input()`. On servers or environments where
  attaching `pdb` is awkward, you still get controlled, step-by-step execution.

- **Self-documenting logs.** Persisted records carry `func() : line N`, so when an error
  surfaces hours later in the database log, the fix location is already recorded — turning a
  multi-minute "where did this come from?" investigation into a few-second lookup.

- **Consistency across modules.** The same two calls (`debug`, `trace_error`) are used
  identically in `utils.py`, `redis.py`, and elsewhere. One mental model covers the entire
  codebase — every error report looks the same and points the same way.

**Net effect:** the typical "read the traceback → guess the file → open it → scroll to the
area → re-run with prints" loop is replaced by **read one line → click → you're on the bug.**
