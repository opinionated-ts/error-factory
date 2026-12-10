---
name: create-error
description: Create and use reusable, exactly typed application errors with `@opinionated-ts/error-factory`.
trigger: When designing, creating, reviewing, or using application errors with `createError` or `BaseError`.
---

# Creating typed application errors

Use `createError` to define reusable error factories. Each factory produces native `Error` instances with a stable name, code, optional message, cause, structured context, and precise inferred types.

Prefer a factory over manually maintaining a custom error class and a parallel error type when the error only needs structured data. Keep factories close to the domain that owns the errors.

## Create and use a factory

Import `createError` from the package. Call the returned factory directly; do not use `new`.

```ts
import { createError } from "@opinionated-ts/error-factory";

export const UserNotFoundError = createError({
  name: "UserNotFoundError",
  fixed: {
    code: "USER_NOT_FOUND",
  },
  defaults: {
    message: "The requested user was not found.",
  },
});

const error = UserNotFoundError({
  context: {
    public: {
      userId: "user-123",
    },
  },
});

throw error;
```

The returned value is callable and can also be used with `instanceof`:

```ts
error instanceof UserNotFoundError; // true
error instanceof Error; // true
```

The factory name defaults to `"Error"`. Every created error must resolve a `code`; `message` is optional.

## Choose defaults and fixed values deliberately

Factory options have three levels of precedence:

`fixed` → per-error options → `defaults`

- Put shared, overridable values in `defaults`.
- Put values that must never vary for that factory in `fixed`.
- Pass request-specific or otherwise variable values when creating the individual error.

Use `fixed` sparingly. Do not fix values such as request IDs, resource identifiers, or messages that legitimately vary between calls.

Every error needs a final `code`. Supply it through `fixed.code`, `defaults.code`, or the individual call. When neither factory option provides it, TypeScript requires the call to provide it. A factory can be called without arguments only when its defaults or fixed options already provide a code.

Fixed properties are removed from the caller's TypeScript options, including fixed nested properties. Unrelated nested properties remain configurable. The runtime also applies fixed values last, so they win if conflicting values bypass normal type checking.

## Preserve the inferred error shape

Let `createError` infer the factory and instance types from their configuration and calls.

- Keep literal names, codes, messages, and context values intact.
- Avoid manually declaring a parallel error type or widening inferred values to `string` without a reason.
- Avoid type assertions that hide an invalid factory configuration.
- Use explicit types only when a public contract genuinely needs them.

The resulting instance exposes its configured `name`, `code`, `message`, `cause`, `context`, and `createdAt`. Context is inferred from the recursive combination of defaults, per-error options, and fixed values.

## Merge context without losing shared data

Use `context.public` for information intended to be included in serialized errors. Use `context.internal` for operational details that must remain available on the error instance but should not be part of its JSON representation.

Context objects are merged recursively in precedence order. A call can add fields while preserving defaults; fixed nested fields take precedence over conflicting values and are not caller-configurable.

Do not treat `context.internal` as secure storage. It remains readable on the error instance, and omitting it from JSON is not sanitization or a confidentiality boundary. Never place secrets or data unsafe to expose in either context section.

## Preserve causes

Pass the original value through `cause` when wrapping an existing failure:

```ts
throw UserNotFoundError({
  cause,
  context: {
    public: {
      userId,
    },
  },
});
```

`cause` accepts `unknown`. An explicit `null` is a valid cause and is preserved; only `undefined` is treated as absent when factory options are merged. Do not use nullish coalescing when selecting a cause.

## Understand serialization

`BaseError.toJSON()` returns:

- `code`
- `message`
- `context`, containing only `context.public`
- `createdAt`

It omits `name`, `cause`, `stack`, and `context.internal`. `JSON.stringify(error)` uses this representation. These omissions do not sanitize the error instance or make internal context secret.

The package captures a factory-aware stack trace when the runtime exposes a compatible `Error.captureStackTrace`; do not assume that optional runtime API exists in every environment.

## Choose the appropriate API

- Use `createError` for reusable, structured error definitions with inferred types.
- Use `BaseError` directly or extend it only when a custom error class or constructor behavior is actually needed.
- Use the native `Error` API and its `cause` option when the package's factory configuration is unnecessary.
- Do not instantiate a factory with `new`, fix values that should vary, or maintain redundant handwritten types.

## Public API

The package exports `createError`, `BaseError`, and the related option and factory types: `BaseErrorOptions`, `BaseErrorOptionsWithoutCode`, `ErrorContext`, `ErrorOptions`, `CreateErrorOptions`, and `ErrorFactory`.
