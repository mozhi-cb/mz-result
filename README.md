# mz_result

Ok/error result values for recoverable failures in Mozhi. A result is a map
of the shape `{ok: true, value: v}` or `{ok: false, error: msg}` — the same
shape the Mozhi error-handling convention uses, so results interop naturally
with functions that follow the convention. Build them with `ok()`/`err()`,
inspect with `is_ok`/`is_err`, and chain with `map_res`/`and_then_res`/
`or_else_res`. Every function validates its arguments and returns a
structured `{ok: false, error: ...}` map for invalid input; `expect_res` is
the one deliberate exception (see below).

## Install

```
mz i github:mozhi-cb/mz-result@v1.0.0
```

## Quick start

```mozhi
import mz_result

let good = mz_result.ok(42)
echo(string(mz_result.unwrap_or(good, 0)))    # 42

let bad = mz_result.err("boom")
if mz_result.is_err(bad) {
    echo(bad.error)                           # boom
}
```

## API

### ok(v) -> result
Wraps any value `v` as `{ok: true, value: v}`.
Example: `ok(5)` → `{ok: true, value: 5}`.

### err(msg) -> result | {ok: false, error: string}
Builds `{ok: false, error: msg}` from a string message. Returns an error map
when `msg` is not a string.
Example: `err("boom")` → `{ok: false, error: "boom"}`.

### is_ok(r) -> bool | {ok: false, error: string}
`true` when `r` is an ok result. Returns an error map when `r` is not a
result (a map with a boolean `ok` field).
Example: `is_ok(ok(1))` → `true`.

### is_err(r) -> bool | {ok: false, error: string}
`true` when `r` is an error result. Returns an error map when `r` is not a
result.
Example: `is_err(err("x"))` → `true`.

### map_res(r, f) -> result | {ok: false, error: string}
Applies `f` to the wrapped value when `r` is ok; passes the error result
through unchanged otherwise. Errors when `r` is not a result or `f` is not a
function.
Example: `map_res(ok(2), fn(x) { return x * 2 })` → `{ok: true, value: 4}`.

### expect_res(r) -> value
Returns the wrapped value when `r` is ok. **Aborts the program via `fail()`
when `r` is an error result** (and returns an error map instead of aborting
only when `r` is not a result at all). Use for cases where an error is a bug,
not an expected condition.
Example: `expect_res(ok(5))` → `5`.

### unwrap_or(r, default) -> value | {ok: false, error: string}
Returns the wrapped value when `r` is ok, otherwise `default`. Errors when
`r` is not a result.
Example: `unwrap_or(err("x"), 7)` → `7`.

### or_else_res(r, fallback_fn) -> result | {ok: false, error: string}
Returns `r` when it is ok; otherwise calls `fallback_fn()` and returns its
result. Errors when arguments are invalid or the fallback does not return a
result.
Example: `or_else_res(err("x"), fn() { return ok(7) })` → `{ok: true, value: 7}`.

### to_optional(r) -> option | {ok: false, error: string}
Converts a result into an option (the `{some, value}` shape used by
`mz_optional`): ok becomes `{some: true, value: v}` and err becomes
`{some: false, value: null}`. Errors when `r` is not a result.
Example: `to_optional(err("x"))` → `{some: false, value: null}`.

### and_then_res(r, f) -> result | {ok: false, error: string}
Chains: when `r` is ok, calls `f(value)` and returns the result it produces;
when err, passes the error through. Errors when `f` returns a non-result.
Example: `and_then_res(ok(1), fn(x) { return ok(x + 1) })` → `{ok: true, value: 2}`.

## Testing

```
mz test
```

## License

MIT — see LICENSE.
