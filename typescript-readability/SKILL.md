---
name: typescript-readability
description: Makes TypeScript code easy to read and maintain. Use this skill whenever you write, modify, refactor, clean up, simplify, or review TypeScript (.ts, .tsx, .mts, .cts), even for small edits or when the user only says "make this better" or "review my code". Covers early returns and braces, naming, function shape, control flow, async code, comments, abstraction level, and type-level clarity, with concrete before/after patterns.
---

# TypeScript Readability

The goal: a competent reader understands each function on the first pass, without scrolling or decoding.

These are defaults, not laws. If a rule makes a specific piece of code *less* clear, prefer clarity. Apply them to the code you write or change, and don't rewrite code you weren't asked to touch.

Order of authority when rules conflict: (1) preserve behavior, (2) follow existing project conventions, (3) clarity, (4) these defaults. Examples below are illustrative — never copy one over different logic. Keep the pass proportional: for a micro-edit (≲10 lines) just glance at the diff; don't add constants, helpers, or types the change doesn't need. A readability pass that makes a diff longer needs justification.

Refactoring logic you don't fully understand? Capture current behavior first — existing tests, or a few characterization cases over boundary inputs — and keep behavior changes separate: flag a bug you spot, don't silently fix it during a readability pass.

Before finishing any TypeScript change, do a **readability pass**: reread your diff as a reviewer seeing it cold and fix what stands out. Keep it proportional: a one-line edit needs a glance, not an audit.

## 1. Flatten control flow

- Use early returns and guard clauses instead of nesting. Aim for max 2 levels of indentation inside a function.
- **Always use braces, with the body on its own line**, even for a single-statement `return`, `continue`, or `throw`. `if (!x) return;` is easy to misread and easy to break when a second statement is added.
- No nested ternaries. Use `if`/`else`, a lookup object, or a small function.
- Put the happy path at the lowest indentation.
- Name complex conditions. When an `if` combines three or more checks, give the result a name that says what it means.
- Prefer positive names and avoid double negatives (`!isNotReady`).

```ts
// Hard to read
function getDiscount(user: User | null) {
  if (user) {
    if (user.isActive) {
      if (user.orders > 10) {
        return 0.2;
      }
    }
  }
  return 0;
}

// Easy to read
const LOYALTY_ORDER_THRESHOLD = 10;
const LOYALTY_DISCOUNT = 0.2;

function getDiscount(user: User | null) {
  if (!user?.isActive) {
    return 0;
  }

  if (user.orders <= LOYALTY_ORDER_THRESHOLD) {
    return 0;
  }

  return LOYALTY_DISCOUNT;
}
```

```ts
// The reader must decode the whole condition
if (user.isActive && !user.isBanned && (user.plan === "pro" || user.trialDaysLeft > 0)) {
  startExport(user);
}

// The condition explains itself
const hasValidPlan = user.plan === "pro" || user.trialDaysLeft > 0;
const canExport = user.isActive && !user.isBanned && hasValidPlan;

if (canExport) {
  startExport(user);
}
```

## 2. Name things for what they mean

- Name by purpose, not type or mechanism: `unpaidInvoices`, not `filteredData` or `list2`.
- Booleans read as questions: `isExpired`, `hasAccess`, `canRetry`.
- Functions are verbs, values are nouns. Avoid `handle`, `process`, `doStuff`, `data`, `info`, `util` when something specific fits.
- Put units in names when a number has one: `timeoutMs`, `maxSizeBytes`, `ttlSeconds`.
- Replace magic numbers and strings with named constants, or string-literal unions.
- Don't abbreviate unless the abbreviation is universal (`id`, `url`). Short names (`i`, `e`, `acc`) only for tiny scopes of 3 lines or fewer.

## 3. Keep functions the right size

- One function, one job, describable without "and".
- Don't split into many tiny one-use helpers either. If a reader must jump between 5 functions to follow one idea, inline some.
- Extract a function when it has a clear name that is easier to read than the code it replaces.
- Max about 3 parameters. Beyond that, take one options object with named fields.
- Avoid boolean flag parameters. `render(true, false)` is unreadable. Use an options object or two functions.
- Use blank lines to separate the steps of a longer function, the way paragraphs separate ideas.

```ts
// Unreadable at the call site
createUser(name, true, false);

// Readable
createUser({ name, isAdmin: true, sendWelcomeEmail: false });
```

## 4. Prefer declarative over imperative

- Prefer array methods (`map`, `filter`, `flatMap`, `find`, `some`, `every`, `reduce`) and `Object.fromEntries` / `Object.entries` for objects over `for`, `while`, or `do...while` loops.
  - **Exception: test files.** Loops are fine there when they remove duplicated test code (see the `typescript-testing` skill).
  - **Exception: building a Map/Set with conditional logic.** A `for...of` is clearer than a `reduce` that checks membership, skips duplicates, or accumulates into a mutable collection.
  - **Exception: awaiting in order.** When each step must wait for the previous one, a `for...of` with `await` is clearer than a chain of promises.
- Pick the most specific method. `some`/`every`/`find` beat `filter(...).length`, and `flatMap` beats `map(...).flat()`.
- Use `reduce` only when you are really folding a collection into one value (sums, grouping). Don't use it to build arrays or objects that `map`, `filter`, or `Object.fromEntries` express more clearly.
- Don't mutate in a callback (`forEach` that pushes into an outer array). Return values instead.
- Keep chains short and readable. When a callback gets long or a chain passes about 3-4 steps, give the steps names: extract a named predicate or mapper, or assign an intermediate result to a well-named `const`.
- Avoid bitwise tricks, comma operators, or `&&` for side effects.
- Avoid over-abstraction. No factory, wrapper, or generic helper until there are at least 2-3 real uses.

```ts
// Dense: one long expression, no names
const total = orders.filter(o => o.status === "paid").reduce((s, o) => s + o.items.reduce((t, i) => t + i.price * i.qty, 0), 0);

// Clear: named steps, still declarative
const isPaid = (order: Order) => order.status === "paid";
const lineTotal = (item: OrderItem) => item.price * item.qty;

const total = orders
  .filter(isPaid)
  .flatMap(order => order.items)
  .reduce((sum, item) => sum + lineTotal(item), 0);
```

## 5. Async code

- Prefer `async`/`await` over `.then()` chains, and don't mix both styles in one function.
- Run independent calls in parallel with `Promise.all` instead of awaiting them one after another.
- Don't leave floating promises. `await` them, return them, or mark the intent with `void`.
- Don't mark a function `async` if it never awaits.

```ts
// Hides that the calls are independent
const user = await fetchUser(id);
const orders = await fetchOrders(id);

// Says so
const [user, orders] = await Promise.all([fetchUser(id), fetchOrders(id)]);
```

## 6. Comments explain why, not what

- Delete comments that restate the code (`// loop over users`, `// increment counter`).
- Write comments for intent, constraints, workarounds, and non-obvious decisions, e.g. why a retry exists or which bug a check avoids.
- Don't write JSDoc that just repeats the TypeScript types. Document exported APIs only when behavior isn't obvious from name and signature.
- If a comment is needed to explain what a block does, first try renaming or extracting instead.
- No commented-out code.

## 7. Make types help the reader

- Give important shapes a named type or interface instead of repeating inline object types.
- Prefer discriminated unions over optional-field bags, so states are explicit.
- Use string-literal unions instead of loose `string` when values are a known set. Prefer them (or `as const` objects) over `enum`, unless the project already uses enums.
- When you `switch` over a union, end with a `never` check in `default` so a new case fails at compile time.
- Let inference handle obvious local types. Annotate exported functions and boundaries so signatures document themselves.
- Use `unknown` instead of `any` for untrusted input, and narrow it. Avoid `as` and `!` unless you add a short comment on why they're safe.
- Use `??` for defaults when `0`, `""`, or `false` are valid values. `||` swallows them.
- Don't build clever generic or conditional types for readability's sake. If the type needs a paragraph to explain, simplify it.

## 8. Error handling that doesn't bury the logic

- Don't wrap large blocks in `try`/`catch`. Wrap only the call that can fail.
- No empty `catch`. Handle, rethrow with context, or let it propagate.
- Throw `Error` objects (or subclasses) with a useful message, never strings.
- Don't add defensive checks for cases the types already rule out.

## 9. Structure and consistency

- Order within a file: imports, types/constants, main exports, then helpers. Keep related things close together.
- One style per file. Follow the surrounding code's naming, formatting, export style (named vs default), and patterns over your own preference.
- Prefer `const`. Avoid mutating arguments or hidden side effects, so a function's inputs and outputs are visible in its signature.
- Remove dead code and unused imports you introduce or leave behind.
- Keep changes focused. Don't reformat or restructure code unrelated to the task.

## 10. Review mode

When asked to review rather than write, report correctness bugs first — uncapped (grouped if many) — then the few readability issues that hurt most (about 3-5), each with the location and a one-line fix. Never let the style cap hide a bug. Skip style nits that the formatter or linter already handles, and say what is already good if it helps the reader trust the rest.

## Readability pass checklist

Before finishing, check your diff for:

- [ ] Any nesting deeper than 2 levels, nested ternaries, or one-line `if (x) return;` without braces?
- [ ] Any long condition that should have a name?
- [ ] Any vague names (`data`, `result`, `handle`, `temp`) or numbers without units or names?
- [ ] Any function doing two jobs, or many tiny helpers used once?
- [ ] Any comment that restates the code?
- [ ] Any `for`/`while` loop where an array method is clearer, or a `forEach` that mutates outside state?
- [ ] Any long chain or dense one-liner that needs named steps?
- [ ] Any sequential `await`s that could run in parallel, or floating promises?
- [ ] Any `any`, `as`, or `!` without a reason?
- [ ] Anything you had to reread to understand? Rewrite it.

If a rule here makes a specific piece of code *less* clear, use judgment and prefer clarity.