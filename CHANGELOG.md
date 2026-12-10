# Changelog

## 1.0.0 - 2026-12-10

### Added
- Constructors `ok(v)` and `err(msg)`.
- Predicates `is_ok(r)` and `is_err(r)`.
- Transforms `map_res`, `and_then_res`, `or_else_res` with function arguments.
- Conversions `unwrap_or`, `to_optional` and the aborting `expect_res`.
- Structured `{ok: false, error: ...}` validation errors on every public function.
