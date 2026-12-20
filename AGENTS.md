# Project Guidance

## Observable Behavior

- `BaseError` extends the native `Error` class and exposes `code`, `message`, `cause`, `context`, and `createdAt`.
- `BaseError.toJSON()` returns `code`, `message`, `context` (only `context.public`), and `createdAt`. It excludes `name`, `cause`, `stack`, and `context.internal`.
- `context.internal` remains accessible on the error instance. Its omission from JSON is not a security boundary or sanitization mechanism.
- `createError()` returns a callable factory whose errors are instances of both the native `Error` and the factory.
- Option precedence is `fixed` over per-error options over `defaults`. Context objects are merged recursively.
- `cause` is typed as `unknown`; `null` is a valid explicit cause. Only `undefined` means no cause was supplied during option merging.

## Side Effect

- Creating an error assigns its UTC ISO timestamp and captures a stack trace where the runtime supports the relevant API.
- JSON serialization uses `toJSON()` and therefore omits the non-public context, cause, stack, and name.

## Constraints

- Do not pass a per-error value for a property fixed by its factory; TypeScript rejects that usage and runtime merging applies the fixed value last.
- Preserve explicit `cause: null`; do not use nullish coalescing when selecting among `unknown` cause values.
- Do not treat `context.internal` as secure storage. Only place data safe to expose in `context.public`.
- Keep the inferred literal types and nested context contract aligned with the runtime merge behavior.

## Why

The factory centralizes reusable application error configuration while keeping the resulting errors compatible with standard JavaScript error handling and precise in TypeScript.

## Additional Info

- `docs/how-to-create-errors.md` explains defaults, fixed values, context, causes, and serialization.
- `docs/type-inference.md` explains the factory's literal and nested type inference.
- `skills/create-error/SKILL.md` mirrors the public API guidance for coding agents.
