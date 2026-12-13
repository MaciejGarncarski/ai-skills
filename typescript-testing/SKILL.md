---
name: typescript-testing
description: Writes and reviews unit tests and integration tests for TypeScript (Vitest, Jest, node:test). Use this skill whenever you write, add, update, fix, or review tests, check coverage, deal with flaky tests or mocks, or are asked whether something needs a test, even if the user never says "unit" or "integration". Enforces useful tests only, keeps unit tests free of mocks and fakes, and says an explicit NO when a test would be useless or would test implementation details.
---

# TypeScript Testing

A test is worth writing only if it fails when behavior breaks and stays green when the code is refactored without changing behavior. Everything else is noise that slows down refactoring.

There are two kinds of tests here, and they have different rules:

- **Unit test:** input in, output out. No mocks, no fakes, no stubs, no spies, no fake timers, no I/O. See section 4.
- **Integration test:** real pieces working together, with fakes only at the edge of your system. See section 5.

Pick the level (section 2), then follow the matching section (4 or 5).

## 1. The gate: default to NO

Derive expected values from the requirement, spec, or worked examples — independently of the implementation. If you computed the expected value by reading the code under test, stop: find an independent source (spec table, hand calculation) or don't write the test. Tests generated from the implementation mirror it by construction.

Before writing any test, ask:

1. **Would this fail if the behavior broke?** If not, it's useless.
2. **Would this fail if I refactored internals without changing behavior?** If yes, it tests implementation details.

If either answer is wrong, don't write the test and say so in this form:

> No test for `X`: <reason>.

When several things are skipped, group them in one short list at the end of the response instead of interrupting the work with one NO per item.

### Default to NO for

- **Tests that mirror the implementation.** Recomputing the expected value with the same logic as the code (`expect(add(a, b)).toBe(a + b)`).
- **Trivial code.** Getters, setters, constants, plain object construction. Pass-through wrappers are trivial only if they forward arguments unchanged; a wrapper that maps, renames, reorders, or defaults arguments can hide real bugs and may deserve a test.
- **App types.** Compile-time guarantees need no runtime test. (Library or utility-type code is different: `expectTypeOf` / `tsd` tests are legitimate there.)
- **Third-party libraries and the language.** Don't test that `Array.map` or Zod works.
- **Private functions, internal state, call order.** Test through the public API.
- **Mock-only tests.** If everything is mocked and the test asserts the mocks were called, it proves nothing.
- **Large snapshots.** Nobody reviews them and they break on any change. Assert on the fields that matter.
- **Duplicates.** If another test already covers the behavior at any level, don't add a second one.
- **Vague assertions** like `toBeTruthy()`, `toBeDefined()`, or "doesn't throw" when a specific value can be checked.

Chasing a coverage number is not a reason to write a test.

**The user's explicit request wins.** If the user directly asks for a test of something the gate rejects, write it, keep it minimal, and add one line saying why it's low value.

## 2. Choose the level

Ask one question: **can I test this with only input and output?**

| Situation | Level |
| --- | --- |
| Pure logic: parsing, calculations, transformations, validation, business rules, state machines | **Unit** |
| Logic is tangled with a clock, randomness, a database, HTTP, or the filesystem | **Refactor, then unit + integration** (see below) |
| Behavior depends on wiring: routes, middleware, serialization, queries, config, DI | **Integration** |
| UI component behavior | **Integration**, only if the project already tests components (see end of section 5) |

**If you reach for a mock or fake in a unit test, stop.** That means the code is not unit-testable as written. Do one of these:

1. **Extract the pure part** and unit test it with plain values (functional core, imperative shell). Pass the time, random value, or fetched data in as an ordinary argument: `isExpired(token, now)` instead of `isExpired(token)` reading `Date.now()`. A plain value is not a fake.
2. **Cover it with an integration test** instead, and say so: `No unit test for X: needs a database, covered by the integration test for Y.`

Suggest the refactor when it is small. Don't write a mock-heavy test as a workaround.

Don't cover the same behavior at both levels. Put detailed cases in unit tests, and one or two tests in integration proving the wiring.

## 3. Project conventions

Use the project's existing test runner, assertion style, file naming, and helpers. Check `package.json` scripts and the runner config first. Don't add a new test library.

### Finding and naming test files

Look for all of these before deciding where a new test goes:

- Suffixes: `*.test.ts`, `*.spec.ts`, `*.test.tsx`, `*.spec.tsx`, `*.test.mts`, `*.test.cts`, `*.spec.mts`, `*.spec.cts`, and the `.js`/`.jsx` equivalents in mixed repos
- Integration/e2e suffixes: `*.integration.test.ts`, `*.integration.spec.ts`, `*.int.test.ts`, `*.e2e.test.ts`, `*.e2e-spec.ts` (common in NestJS)
- Folders: `__tests__/`, `test/`, `tests/`, `spec/`, `e2e/`, `integration/`
- Shared helpers: `test-utils/`, `testing/`, `__mocks__/`, `fixtures/`, `factories/`, `setup.ts`, `vitest.setup.ts`, `jest.setup.ts`
- Config that decides what runs: `vitest.config.*`, `jest.config.*`, `vitest.workspace.*`, the `"jest"` key in `package.json`, and the `include`/`exclude`/`testMatch` patterns in them

Match the pattern the project already uses: colocated next to the source file, or a mirrored `tests/` tree. If both exist, follow the one used for the same kind of code. Make sure a new file's name matches the runner's `include`/`testMatch`, or it will silently never run. Keep unit and integration tests separable (own folder, suffix, or script) so unit tests stay fast.

### When existing tests break these rules

- **New tests follow this skill.** Match the project's runner, naming, folders, and helpers, but not its bad habits (big snapshots, call-count asserts, mocks of its own code).
- **Don't rewrite old tests** unless asked or unless they are in the way of the change.
- **Flag them in one line at the end**, for example: `Existing tests in orders.test.ts mock OrderService; left as is.`

## 4. Unit tests: input in, output out

A unit test calls a function with input and checks the output. That's it.

### The rule: no test doubles

A unit test uses **no mocks, no fakes, no stubs, no spies, no fake timers, and no I/O** (network, filesystem, database, real clock, real randomness). If the test needs any of these, the code under test is not a unit, or the test belongs at the integration level. See section 2 for what to do.

What is allowed:

- Plain values, objects, and arrays as input.
- Plain functions passed as arguments when they are simple and local to the test, such as a comparator or a callback that returns a constant. If you are asserting on how it was called, it is a spy: don't.
- Builders and factories that create input data.

#### Making code testable without doubles

Move the impure part to the edge and pass its result in as a value.

```ts
// Hard to unit test: hidden clock
export function isExpired(token: Token): boolean {
  return token.expiresAt < Date.now();
}

// Pure: time is just an argument
export function isExpired(token: Token, now: number): boolean {
  return token.expiresAt < now;
}
```

```ts
it.each([
  { expiresAt: 999, now: 1000, expected: true },
  { expiresAt: 1000, now: 1000, expected: false },
  { expiresAt: 1001, now: 1000, expected: false },
])("expiresAt $expiresAt at now $now gives $expected", ({ expiresAt, now, expected }) => {
  expect(isExpired({ expiresAt }, now)).toBe(expected);
});
```

The same applies to randomness (pass the random number or a seed), IDs (pass the ID), config (pass the settings object), and fetched data (pass the data, test the transformation).

If the refactor is too big for the current task, don't write a mock-based unit test. Write: `No unit test for X: depends on <thing>; covered by integration test Y` (or suggest the extraction).

### What to test

- Behavior from the caller's point of view: given input, expect output.
- **Edge cases and boundaries:** empty input, zero, negative, max values, off-by-one, duplicates, unicode, null/undefined where the types allow them.
- **Failure paths:** assert a specific failure, not just that something threw.
- Fixed bugs: add a regression test named after the scenario.

### How to write them

- One behavior per test. Name tests as behavior, not method names: `"returns 0 discount for inactive users"`, not `"test getDiscount"`.
- Arrange, act, assert. Keep each section visible, and keep the test short enough to read at a glance.
- Assert on **literal expected values**. Don't compute them.
- **Money and floats:** use integer cents (or the project's decimal type); never `toBe` on a computed float — use `toBeCloseTo` or an exact integer comparison.
- **Dates:** pin the timezone; assert on instants (epoch/ISO), not formatted local strings, unless formatting is the contract.
- Each test is independent: no shared mutable state, no order dependence.
- Be deterministic by construction (no clock, no randomness), not by faking them.

#### Asserting on errors

- Prefer matching a **stable contract**: error class, error code, or a typed result (`{ ok: false, field: "name" }`).
- Match the message text only when the message *is* the contract (user-facing validation text). Otherwise a reworded message breaks the test for no reason.
- Use `toThrow(ErrorClass)` or check `error.code` instead of long exact strings.

#### Snapshots

Default to no. A small **inline** snapshot (a few lines) is acceptable when the exact serialized output is the contract, such as a formatter or a generated config. For anything bigger, assert on the specific fields.

#### Types

For app code, no runtime test for types. For library or utility-type code, `expectTypeOf` / `tsd` tests are legitimate because the type *is* the public behavior.

### Avoid duplicated test code

Repeating the same arrange/act/assert shape with different values is a smell. Remove it, but keep each test readable on its own.

- **Same behavior, many inputs:** `it.each` / `test.each` / `describe.each`, or a typed array of cases.
- **Generating cases from data:** `map`, `flatMap`, `filter`, `Object.entries` are fine for building case lists from a source of truth (one test per enum member, per route). A `for...of` loop that registers `it(...)` blocks is fine when `it.each` doesn't fit.
- **Checking many items in one test:** use `every`, `some`, `map`, or `expect.arrayContaining` / `toEqual` on a mapped array.
- **Repeated setup:** extract a builder (`buildUser({ isActive: false })`) with defaults and per-test overrides. Use `beforeEach` only for setup *every* test in the block needs.
- **Repeated assertions:** extract a small, well-named helper (`expectValidationError(result, "email")`).
- **Don't over-DRY.** A reader should understand a test without chasing helpers. Keep the interesting input and expected value visible inside the test. If a loop contains `if`s, split it into separate tests.
- **Don't compute expectations in the loop.** Cases carry literal expected results. Generating the *cases* from data is fine; generating the *expected result* with the code's own logic is the mirrored-implementation problem.

```ts
// Bad: copy-paste
it("rejects empty name", () => {
  expect(validate({ ...valid, name: "" })).toEqual({ ok: false, field: "name" });
});
it("rejects empty email", () => {
  expect(validate({ ...valid, email: "" })).toEqual({ ok: false, field: "email" });
});

// Good: one parameterized test
it.each(["name", "email", "phone"] as const)("rejects empty %s", (field) => {
  expect(validate({ ...valid, [field]: "" })).toEqual({ ok: false, field });
});
```

### Examples

```ts
// Bad: mirrors implementation, vague name, computes expected value
it("works", () => {
  const price = 100;
  expect(applyDiscount(price, 0.2)).toBe(price - price * 0.2);
});

// Good: behavior names, literal values, one table of cases
describe("applyDiscount", () => {
  it.each([
    { price: 100, rate: 0.2, expected: 80 },
    { price: 100, rate: 0, expected: 100 },
    { price: 0, rate: 0.5, expected: 0 },
  ])("$price at rate $rate gives $expected", ({ price, rate, expected }) => {
    expect(applyDiscount(price, rate)).toBe(expected);
  });

  it("rejects a rate above 1", () => {
    expect(() => applyDiscount(100, 1.5)).toThrow(RangeError);
  });
});
```

```ts
// Bad: a unit test full of doubles. Wrong level.
it("registers a user", async () => {
  const repo = { save: vi.fn() };
  await new UserService(repo).register(input);
  expect(repo.save).toHaveBeenCalledTimes(1);
});

// Good: pull the decision out and test it with plain values
it("normalizes the email and flags admins", () => {
  expect(buildNewUser({ email: " A@Example.com ", domain: "corp.com" })).toEqual({
    email: "a@example.com",
    role: "member",
  });
});
// The save itself belongs in an integration test.
```

## 5. Integration tests: real pieces together

An integration test checks that real pieces work *together*: route → handler → service → database, a module with its real dependencies, or a component with its real children. They catch wiring, configuration, query, serialization, and rendering bugs that unit tests can't.

Unit tests (section 4) handle input/output logic with no doubles. Integration tests handle everything that needs more than input and output.

### What to test

- **Key flows, not every permutation.** For each flow: the happy path plus the important failure paths (validation error, not found, unauthorized, conflict). Detailed edge cases belong in unit tests.
- Enter through the real public entry point (HTTP handler, CLI command, exported service function, rendered component), not internals.
- Assert on **outcomes**: response status and body, persisted state, emitted side effects, what the user sees.
- Keep the number small. Each one is slower and costlier to maintain than a unit test. Don't repeat cases already covered by unit tests.

### What to fake, and what not to

- **Never fake your own code.** Real handlers, real services, real modules. Mocking `OrderService` in an integration test makes it a unit test with extra steps.
- Use a real database or the realistic stand-in the project already uses (test container, in-memory driver).
- **Fake only what you don't own and can't run:** third-party HTTP APIs, payment providers, email. Fake at the **network boundary** with the project's existing tool (`msw`, `nock`, `undici` MockAgent), not by stubbing internal functions.
- Prefer a real thing over an in-memory fake of your own repository. If a fake is the only option, keep it honest:
  - reuse an existing fake instead of writing a new one, and
  - where a fake and a real implementation both exist, run one shared contract test against both so the fake can't drift.
- Don't assert that a collaborator was called unless the call *is* the behavior (e.g. "sends exactly one welcome email").

### How to write them

- **Isolate every test:** fresh or reset data per test (transaction rollback, truncate, unique IDs). No test depends on another's data or order.
- Create data with small factory/builder functions instead of copying big fixtures. Reuse request and auth helpers instead of repeating setup.
- When many endpoints or roles share one check ("returns 401 without a token"), loop with `it.each`.
- **No `sleep` or fixed timeouts.** Await the real condition, or poll with a timeout (`vi.waitFor`, `waitFor`, `findBy*`). Fake timers are banned in unit tests (§4) but legitimate here for genuinely time-driven behavior — advance timers *and* flush promises, and restore real timers in `afterEach`.
- Clean up in `afterEach` / `afterAll`: servers, connections, temp files, timers.
- Name tests as behavior: `"creates an order and persists it"`.
- Assert on specific fields. Avoid large snapshots of responses.
- Assert on stable error contracts (status code, error code, error class), not full message strings, unless the message is the contract.

```ts
describe("POST /orders", () => {
  it("creates an order and persists it", async () => {
    const customer = await createCustomer(db);

    const res = await request(app)
      .post("/orders")
      .send({ customerId: customer.id, items: [{ sku: "A1", qty: 2 }] });

    expect(res.status).toBe(201);
    expect(await db.orders.findById(res.body.id)).toMatchObject({
      customerId: customer.id,
      status: "pending",
    });
  });

  it("returns 404 when the customer does not exist", async () => {
    const res = await request(app)
      .post("/orders")
      .send({ customerId: "missing", items: [{ sku: "A1", qty: 1 }] });

    expect(res.status).toBe(404);
  });

  it.each(["/orders", "/orders/123"])("rejects %s without a token", async (path) => {
    expect((await request(app).get(path)).status).toBe(401);
  });
});
```

### Components (only if the project already tests them)

Don't set up component testing in a project that has none, and don't add a new library for it. If the project already uses Testing Library or similar, a component test is an integration test:

- Render the real tree, with no shallow rendering or mocked child components.
- Query like a user (`getByRole`, `getByLabelText`) and interact with `userEvent`.
- Assert on what the user sees or what leaves the component, not on state, hooks, or props.
- Fake the network at the boundary (`msw`), not the data-fetching hook.
- Logic extracted from a component (formatters, reducers, selectors) is a pure function: unit test it.

## 6. Review mode

When asked to review tests, don't rewrite them. Report findings grouped by category, each with the location and a one-line fix:

1. **Gate violations:** useless, mirrored, mock-only, implementation-detail tests (suggest delete or rewrite).
2. **Wrong level:** unit tests using mocks/fakes; integration tests that fake their own code.
3. **Flakiness risks:** sleeps, shared state, order dependence, real clock/network.
4. **Duplication and over-DRY:** copy-paste tests, or loops/helpers that hide what is checked.
5. **Missing coverage that matters:** untested failure paths, boundaries, regressions.

End with a short verdict: what to keep, what to delete, what to add.

## 7. Before finishing

- Run the new tests and the existing suite. If you couldn't run them, say so.
- Confirm each new test can fail: name the one-line mutant it kills (e.g. `<` → `<=`, `price * (1 - rate)` → `price * rate`) and, when cheap, actually run it. If you can't name the mutant, the test is probably decorative.
- Checklist:
  - [ ] Does every test pass the gate in section 1?
  - [ ] Did I report what I skipped as `No test for X: reason`?
  - [ ] Does any unit test use a mock, fake, spy, or fake timer? If so, refactor or move it to integration.
  - [ ] Do integration tests fake only things outside my system?
  - [ ] Are names behavior descriptions and expected values literal?
  - [ ] Any call-count asserts, large snapshots, sleeps, shared state, or order dependence?
  - [ ] Any copy-paste with only values changed? Over-DRY loops with branching?
  - [ ] Does the new file's name and location match what the runner picks up?