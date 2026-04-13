# UNIX Philosophy Anti-Patterns

A catalogue of common violations, their symptoms, and their canonical fixes.
Read this file when reviewing code and you want concrete names for what you're
seeing, or when suggesting a refactor.

## Table of contents

- [God function / God object](#god-function--god-object)
- [Flag arguments that change behavior](#flag-arguments-that-change-behavior)
- [Mixed concerns in one function](#mixed-concerns-in-one-function)
- [Implicit / global state](#implicit--global-state)
- [Hardcoded logic that belongs in data](#hardcoded-logic-that-belongs-in-data)
- [Noisy output on success](#noisy-output-on-success)
- [Silent failure](#silent-failure)
- [Premature abstraction](#premature-abstraction)
- [Tight coupling to a specific sink or source](#tight-coupling-to-a-specific-sink-or-source)
- [Leaky interface](#leaky-interface)
- [Premature optimization](#premature-optimization)

---

## God function / God object

**Principle violated:** Modularity, Simplicity, Separation

**Symptoms:**
- A function longer than ~40 lines doing multiple distinct tasks.
- A class with many unrelated methods.
- The name is vague: `process()`, `run()`, `handle()`, `Manager`, `Controller`.
- High cyclomatic complexity (deeply nested branches).

**Fix:** Split along axes of change. Each function should have one reason to
change. Name each piece precisely. If the pieces share state, a small struct or
dataclass may help, but be wary of replacing a god function with a god class.

---

## Flag arguments that change behavior

**Principle violated:** Least Surprise, Modularity

**Symptoms:**
```python
def render(data, mode="html"):   # mode can be "html", "json", "csv"
    if mode == "html": ...
    elif mode == "json": ...
    elif mode == "csv": ...
```

**Why it's a problem:** Each branch is effectively a separate function with a
shared name. The caller must know the flag values. Adding a new mode requires
editing the function body.

**Fix:** Separate functions, or a strategy/dispatch pattern:
```python
def render_html(data): ...
def render_json(data): ...
def render_csv(data):  ...

RENDERERS = {"html": render_html, "json": render_json, "csv": render_csv}
render = RENDERERS[mode]
```

---

## Mixed concerns in one function

**Principle violated:** Separation, Modularity

**Symptoms:** A single function that:
- Validates input AND transforms data AND writes to a database AND sends a
  notification.
- Reads from disk AND parses AND applies business logic.

**Fix:** Each concern becomes its own function. The orchestration is done by a
thin top-level function that calls them in sequence. Side effects (I/O, logging,
notifications) are pushed to the edges; pure transforms live in the middle.

---

## Implicit / global state

**Principle violated:** Transparency, Modularity, Composition

**Symptoms:**
- Functions read from or write to global variables.
- Behavior depends on the order in which functions are called.
- Two instances of the same function interfere with each other.
- Tests require extensive setup/teardown to reset shared state.

**Fix:** Pass state explicitly as parameters. Return new state rather than
mutating shared state. Use dependency injection so callers control what state
the function operates on.

---

## Hardcoded logic that belongs in data

**Principle violated:** Representation, Extensibility

**Symptoms:**
```python
def priority(severity):
    if severity == "critical": return 1
    if severity == "high":     return 2
    if severity == "medium":   return 3
    if severity == "low":      return 4
```

**Fix:** Move the knowledge to data:
```python
PRIORITY = {"critical": 1, "high": 2, "medium": 3, "low": 4}
def priority(severity): return PRIORITY[severity]
```

Adding a new severity level now requires only a data change, not a code change.
This matters even more when the mapping comes from configuration or a database.

---

## Noisy output on success

**Principle violated:** Silence, Composition

**Symptoms:**
- A CLI tool prints "Success!", "Done.", progress bars, or banners when it
  completes normally.
- A library function prints to stdout as a side effect.
- Output mixes data with status messages, breaking downstream parsing.

**Fix:**
- On success, output nothing (or only the data the caller asked for).
- Status messages go to stderr.
- Progress output is gated on a `--verbose` flag or a TTY check.
- Libraries never write to stdout; callers log if they want to.

---

## Silent failure

**Principle violated:** Repair, Robustness, Transparency

**Symptoms:**
```python
try:
    result = do_something()
except Exception:
    pass   # ← silent failure
```
- A function returns `None` or an empty result on error without indicating why.
- A pipeline stage fails but downstream stages proceed on empty/corrupt input.

**Fix:** Fail loudly. Raise an exception, return an error value the caller is
forced to handle, or exit non-zero. Include enough context to diagnose the
failure without re-running with a debugger.

---

## Premature abstraction

**Principle violated:** Simplicity, Parsimony, Optimization

**Symptoms:**
- An abstraction layer exists for a single implementation.
- A generic framework was built before the second use case arrived.
- The abstraction is harder to understand than what it abstracts.

**Fix:** Write the concrete thing first. Abstract only when you have two or
more instances and you can see the true shape of the abstraction. The Rule of
Three: three occurrences of the same pattern justify an abstraction.

---

## Tight coupling to a specific sink or source

**Principle violated:** Composition, Separation

**Symptoms:**
```python
def generate_report(data):
    with open("report.pdf", "wb") as f:
        f.write(render_pdf(data))
```
The function decides where the output goes. The caller has no say.

**Fix:** Return the output; let the caller route it:
```python
def generate_report(data) -> bytes:
    return render_pdf(data)

# caller decides:
with open("report.pdf", "wb") as f:
    f.write(generate_report(data))
```

This also makes testing trivial — no temp files, no filesystem mocks.

---

## Leaky interface

**Principle violated:** Modularity, Least Surprise, Transparency

**Symptoms:**
- Callers must know internal implementation details to use the module correctly.
- The module exposes internal types that callers should not depend on.
- Changing the implementation requires changing every caller.

**Fix:** Define the interface in terms of what the caller needs, not what the
implementation finds convenient. Use stable, narrow types at the boundary
(strings, integers, simple structs). Hide implementation types behind the
interface.

---

## Premature optimization

**Principle violated:** Optimization, Clarity, Economy

**Symptoms:**
- Complex caching added before a performance problem was measured.
- Bit manipulation used where a readable integer expression would do.
- A simple linear scan replaced with a trie before any profiling.

**Fix:** Write the simple, readable version first. Profile before optimizing.
Add complexity only where measurements show it is needed, and document *why*
the optimization is there.
