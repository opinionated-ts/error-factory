# Creating Errors

Use `createError` when multiple errors share a common configuration.

[Documentation index](./index.md)

## Create a reusable factory

```ts
import { createError } from "@opinionated-ts/error-factory";

export const ValidationError = createError({
  name: "ValidationError",

  defaults: {
    message: "Validation failed.",
  },

  fixed: {
    code: "INVALID_EMAIL",
  },
});
```

Create individual errors by calling the factory:

```ts
const error = ValidationError({
  message: "The email address is invalid.",
});
```

Factories are callable functions. Do not use `new` with them.

## Share defaults

Use `defaults` for values that should be provided automatically but can still be overridden:

```ts
const ApiError = createError({
  defaults: {
    code: "API_ERROR",
    message: "An API error occurred.",
  },
});

ApiError({
  code: "REQUEST_FAILED",
  message: "The request could not be completed.",
});
```

The per-error value takes precedence over the default.

## Control fixed values

Use `fixed` for values that belong to the factory and must not be changed by individual errors:

```ts
const ApiError = createError({
  name: "ApiError",

  fixed: {
    code: "API_ERROR",
  },
});
```

The caller does not need to provide `code`:

```ts
const error = ApiError({
  message: "The request failed.",
});
```

Trying to provide another `code` is rejected by TypeScript.

### Combine defaults and fixed values

```ts
const ApiError = createError({
  name: "ApiError",

  defaults: {
    message: "An API error occurred.",
    context: {
      internal: {
        source: "api",
      },
    },
  },

  fixed: {
    code: "API_ERROR",
  },
});
```

Individual errors can still provide their own details:

```ts
const error = ApiError({
  message: "The request could not be completed.",
  context: {
    internal: {
      requestPath: "/users",
    },
  },
});
```

When the same value is set in more than one place, the factory resolves it like this: `defaults` supplies the starting value, and an individual call can replace it. A value in `fixed` is controlled by the factory, so it wins over both the default and the value passed to a call.

For example, the message in the call above replaces the default message. If the factory also set `message` in `fixed`, the fixed message would be used instead. TypeScript rejects attempts to pass a different value for a fixed property, but the runtime implementation still applies the factory's fixed value last.

For `context`, this rule applies to matching properties: objects are merged recursively, so a call can add context without losing shared values, while a fixed property takes precedence over a conflicting one.

## Error codes

Every created error needs a final `code`.

When every error from a factory shares the same code, prefer setting it in `fixed`. Use a per-error code when calls to the same factory need different codes.

It can come from:

```ts
const AppError = createError({
  fixed: {
    code: "APP_ERROR",
  },
});

AppError();
```

or:

```ts
const AppError = createError({
  defaults: {
    code: "APP_ERROR",
  },
});

AppError();
```

or from the individual error:

```ts
const AppError = createError({});

AppError({
  code: "APP_ERROR",
});
```

## Context

Use `context.public` for information intended for error consumers:

```ts
const error = ValidationError({
  context: {
    public: {
      field: "email",
    },
  },
});
```

Use `context.internal` for operational information that should remain available on the error instance:

```ts
const SaveError = createError({
  name: "SaveError",
  fixed: {
    code: "SAVE_FAILED",
  },
});

const error = SaveError({
  context: {
    internal: {
      requestId: "req_123",
      requestPath: "/users",
    },
  },
});

error.context.internal.requestId;
```

`BaseError.toJSON()` returns an object with `code`, `message`, `context`, and `createdAt`. The `context` value is only `context.public` when present. `JSON.stringify(error)` uses this representation.

The serialized representation does not include `name`, `cause`, `stack`, or `context.internal`. When there is no public context, `context` is `undefined` in the `toJSON()` result and is omitted by `JSON.stringify()`.

> [!WARNING]
>
> Omitting `internal` from JSON is not a security or confidentiality guarantee. The package does not sanitize context values. Only put information in `context.public` when it is safe to expose, and do not store secrets in `context.internal`.

## Causes

Use `cause` when wrapping an existing error:

```ts
try {
  await repository.save(user);
} catch (cause) {
  throw ValidationError({
    cause,
  });
}
```

The original cause remains available through the standard `Error` API. `cause` accepts `unknown`, so an explicit `null` is preserved; only `undefined` is treated as absent during factory option merging.

## `instanceof`

Factory-created errors can be recognized with their factory:

```ts
const error = ValidationError();

error instanceof ValidationError; // true
error instanceof Error; // true
```

This makes factories useful when errors need to be handled by their specific type.

## Related guides

**Recommended next:**

- [Type Inference](./type-inference.md) — see how the factory configuration shapes each error's type.

**Other guides:**

- [Getting Started](./getting-started.md) — install the package and create your first factory.
