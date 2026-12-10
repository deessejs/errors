---
name: typescript-domain-modeling
description: Model TypeScript domain unions, results, transitions, and Errors API boundaries
---

# TypeScript domain modeling in `deessejs/errors`

Use this guidance for changes in this standalone repository. These examples are teaching patterns, not new `@deessejs/errors` exports. Keep domain modeling independent from the error package unless an actual error boundary needs it.

## Tagged unions and exhaustiveness

Give every variant a literal tag, keep variant-specific data on that variant, and narrow on the tag. Use `never` at the boundary where all variants must be handled:

```ts
type Payment =
  | { kind: 'card'; last4: string }
  | { kind: 'bank'; iban: string };

function assertNever(value: never): never {
  throw new Error(`Unhandled value: ${String(value)}`);
}

function paymentLabel(payment: Payment): string {
  switch (payment.kind) {
    case 'card':
      return `Card ending ${payment.last4}`;
    case 'bank':
      return `Bank transfer to ${payment.iban}`;
    default:
      return assertNever(payment);
  }
}
```

Adding a variant should make incomplete consumers fail type checking. Avoid broad string tags, optional fields that blur variants, and casts that silence the missing case.

## ADTs and `Result`-like composition

TypeScript unions can represent algebraic data types. Keep success and failure payloads explicit, and make composition propagate failures without throwing:

```ts
type Result<E, A> =
  | { ok: true; value: A }
  | { ok: false; error: E };

function mapResult<E, A, B>(
  result: Result<E, A>,
  f: (value: A) => B
): Result<E, B> {
  if (!result.ok) return result;
  return { ok: true, value: f(result.value) };
}

function flatMapResult<E, A, F, B>(
  result: Result<E, A>,
  f: (value: A) => Result<F, B>
): Result<E | F, B> {
  if (!result.ok) return result;
  return f(result.value);
}

function parsePort(text: string): Result<'invalid-port', number> {
  const value = Number(text);
  if (Number.isInteger(value) && value >= 1 && value <= 65535) {
    return { ok: true, value };
  }
  return { ok: false, error: 'invalid-port' };
}

const result = flatMapResult(parsePort('8080'), (port) => {
  if (port < 1024) return { ok: false, error: 'privileged-port' as const };
  return { ok: true, value: { port } };
});
```

Do not imply this `Result` is supplied by `@deessejs/errors`. For fallible boundary work, model expected failures explicitly when callers should branch; use exceptions when an exceptional failure is appropriate. Keep the two semantics intentional.

## Explicit states, events, and invariants

Represent each valid state with its own fields. A pure transition function returns the next state or a typed rejection; it does not perform I/O:

```ts
type Order =
  | { tag: 'draft'; items: readonly string[] }
  | { tag: 'submitted'; items: readonly string[]; orderId: string }
  | { tag: 'cancelled'; reason: string };

type OrderEvent =
  | { type: 'submit'; orderId: string }
  | { type: 'cancel'; reason: string };

type TransitionError = 'empty-order' | 'already-final';
type Transition<A> = Result<TransitionError, A>;

function transition(order: Order, event: OrderEvent): Transition<Order> {
  switch (order.tag) {
    case 'draft':
      if (event.type === 'cancel') {
        return { ok: true, value: { tag: 'cancelled', reason: event.reason } };
      }
      if (order.items.length === 0) return { ok: false, error: 'empty-order' };
      return { ok: true, value: { ...order, tag: 'submitted', orderId: event.orderId } };
    case 'submitted':
      if (event.type === 'cancel') {
        return { ok: true, value: { tag: 'cancelled', reason: event.reason } };
      }
      return { ok: false, error: 'already-final' };
    case 'cancelled':
      return { ok: false, error: 'already-final' };
    default:
      return assertNever(order);
  }
}
```

Write invariants next to the transition they constrain: a submitted order has at least one item and an identifier; cancelled orders cannot be submitted again. Check illegal transitions explicitly. Keep clocks, network calls, persistence, randomness, and logging at the boundary; pass their results into pure domain functions or interpret a returned command after transition.

## Errors library boundaries

Keep three concepts separate:

- **Identity:** an error factory/name identifies a category and participates in inheritance checks.
- **Payload schema:** `error({ name, fields, message })` validates input through Standard Schema and exposes validated output on `fields`.
- **Cause:** `.from(cause)` records the direct underlying failure; `.cause` is the singular direct cause to inspect.

Use only the current package root API: `error`, `ArgsValidationError`, `raise`, `is`, `causes`, and the exported types `StandardSchemaV1`, `ErrorFactory`, `ErrorInstance`, `ErrorInstanceCore`. The package export map exposes only `"."`; do not import source subpaths or propose illustrative helpers as published APIs. Exact type guard syntax is `is(value, Factory)`, not a chained `.of(...)` form.

```ts
import { error, is } from '@deessejs/errors';
import { z } from 'zod';

const InvalidPort = error({
  name: 'InvalidPort',
  fields: z.object({ input: z.string() }),
  message: ({ input }) => `Invalid port: ${input}`,
});

function handleFailure(value: unknown): string {
  if (is(value, InvalidPort)) return value.fields.input;
  return 'unknown failure';
}
```

The schema-backed form is preferred for validated structured payloads. Preserve working schema-less legacy forms: `error({ name, message: '...' })` remains accepted; placeholder templates are accepted but deprecated and warn. Do not silently remove or rewrite compatibility paths while changing adjacent types. `ErrorInstance` exposes `name`, `message`, `stack`, `fields`, `notes`, `addNote`, `from`, `cause`, `context`, and optional `inherits`; `context` initializes to `null`, and how it may be populated is unspecified. Do not promise serialization shape, redaction behavior, or context population semantics.

## Type and public API review

Before changing types or examples:

1. Read `packages/errors/src/index.ts`, `packages/errors/package.json`, and the owning source signature. Treat those as the API truth; internal source symbols are not public merely because they exist.
2. Check assignability and inference for both input and output types, unions, `unknown`, and strict exhaustiveness. Avoid `any`, unsafe assertions, and unnecessary widening.
3. Consider source and declaration compatibility: exported names, overloads, generic inference, ESM imports, and the package's single `"."` export path.
4. Preserve schema-less legacy `error()` compatibility unless a separately approved breaking change says otherwise.
5. Keep examples on the repository's Node minimum of `>=24.0.0` (root and package manifests). PR #120 already established this baseline; do not reintroduce Node 20 or 22.
6. For code changes, follow the applicable repository workflow and CI. Do not claim checks ran unless they actually ran. Documentation examples should use actual package API syntax and label teaching-only types clearly.

## Sources

- Upstream inspiration discovered at [skills.sh `typescript-advanced-types`](https://www.skills.sh/wshobson/agents/typescript-advanced-types), resolving to [`wshobson/agents` skill source](https://github.com/wshobson/agents/blob/31c8c6b062bfdd68486c5af0792d050ea0157213/plugins/javascript-typescript/skills/typescript-advanced-types/SKILL.md), observed revision `31c8c6b062bfdd68486c5af0792d050ea0157213` on 2026-12-10. Its coverage is advanced type utilities, not functional tagged/union modeling; this repo-local guidance is original and scoped to Errors.
- Upstream [`LICENSE`](https://github.com/wshobson/agents/blob/31c8c6b062bfdd68486c5af0792d050ea0157213/LICENSE) identifies MIT licensing, copyright Seth Hobson, 2024. No source text or install scripts are copied or run.
- [TypeScript Handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) documents discriminated union narrowing and `never` exhaustiveness.
- The package source of truth is [`packages/errors/src/index.ts`](../../../packages/errors/src/index.ts), [`packages/errors/src/error/types.ts`](../../../packages/errors/src/error/types.ts), [`packages/errors/src/is/index.ts`](../../../packages/errors/src/is/index.ts), and [`packages/errors/package.json`](../../../packages/errors/package.json).
