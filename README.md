# TanStack Start Server Core unsafe assignment repro

## Issue

Calling `getRequestHeaders()` from `@tanstack/start-server-core` is reported by oxlint as `typescript-eslint(no-unsafe-assignment)`.

## Versions

- `@tanstack/start-server-core`: `1.167.26`
- `oxlint`: `1.62.0`
- `oxlint-tsgolint`: `0.22.1`

## Repro

```ts
import { getRequestHeaders } from '@tanstack/start-server-core'

const headers = getRequestHeaders()
```

Run:

```sh
pnpm repro
```

## Result

```text
typescript-eslint(no-unsafe-assignment): Unsafe assignment of an error typed value.
```
