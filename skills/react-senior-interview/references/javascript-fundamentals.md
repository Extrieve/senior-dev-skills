# F. JavaScript runtime fundamentals

Use these principles for behavior, correctness, resource lifetime, and measured
performance. Do not flag syntax preferences or trivia. In interviews, test the
rule through a concrete trace, bug, or implementation choice.

## Execution and scheduling

1. **Run-to-completion and queue order.** Synchronous code on the current stack
   finishes before queued work runs. At a microtask checkpoint, Promise
   reactions and `queueMicrotask` callbacks run FIFO, including microtasks added
   during the drain, before the browser reaches a later task such as a timer.
   Do not promise exact ordering between unrelated task sources.
2. **Microtasks are not background work.** An `async` function runs
   synchronously until its first suspension. Recursive Promise/microtask work can
   starve rendering, input, timers, and stream callbacks just like a long loop.
   Yield to a later task, chunk work, or move measured CPU-heavy work to a Worker.
3. **Rendering has its own opportunity.** `requestAnimationFrame` schedules
   visual work before a rendering opportunity; it is not a general background
   queue. Batch layout reads before writes and avoid assuming the browser paints
   between individual microtasks.

## Scope, functions, and values

4. **Closures capture bindings.** A closure retains access to its lexical
   environment, not a frozen copy of each value. This enables factories and
   callbacks but can also retain large object graphs or expose stale React values.
   `let` creates a per-iteration binding in a loop; `var` does not.
5. **Hoisting is not early initialization.** Function declarations are callable
   before their declaration. `var` is initialized to `undefined`; `let`, `const`,
   and `class` are unavailable in the temporal dead zone until evaluation reaches
   their declaration. Prefer declarations that make lifetime and mutability clear.
6. **`this` follows the call site.** For ordinary functions, distinguish
   constructor calls, explicit `call`/`apply`/`bind`, method calls, and plain
   calls. Extracting a method can lose its receiver. Arrow functions have no own
   `this`; they close over the enclosing value and cannot be rebound with `bind`.
7. **Defaulting must preserve valid falsy data.** Use `??` when only `null` and
   `undefined` mean missing. `||` also replaces `0`, `false`, and `""`. Use
   strict equality by default, and discuss coercion only when it is intentional.

## Identity, mutation, and collections

8. **Copies are shallow unless proven otherwise.** Object/array spread copies
   only one level. Nested objects retain identity. `sort`, `reverse`, `splice`,
   and similar methods mutate their receiver; never apply them directly to props,
   state, or shared cached data. Copy the changed path and preserve unchanged
   identities so selectors and memoized consumers can bail out.
9. **Choose collections by semantics.** Use `Map` for dynamic key/value
   collections, arbitrary key types, explicit `size`, and frequent insertion or
   deletion. Use an object/`Record` for record-shaped string/symbol fields and
   straightforward serialization. Use `Set` for membership and uniqueness.
   `Map#get` returning `undefined` does not distinguish absence from a stored
   `undefined`; use `has` when that distinction matters.
10. **Know the iteration and cost traps.** `for...of` consumes iterable values;
    `for...in` enumerates property keys and is rarely right for arrays. Default
    `Array#sort` compares strings unless given a comparator. Repeated `shift` or
    `unshift` can make a queue or traversal quadratic; prefer an array plus a head
    index, a stack with `push`/`pop`, or a suitable deque.

## Promises, cancellation, and resource lifetime

11. **Track the fulfilled channel through a chain.** Promise executors run
    synchronously; reactions run in microtasks. A `then` callback's return becomes
    the next fulfillment, a thrown error becomes rejection, returned Promises are
    adopted rather than nested, `catch` can recover, and a normal `finally` return
    does not replace the prior settlement.
12. **Concurrency combinators do not cancel work.** Sequential `await`s serialize
    starts. `Promise.all` starts no work by itself, preserves input order, rejects
    when an input rejects, and does not stop already-running operations.
    `allSettled` fits partial-result collection. State failure semantics explicitly.
13. **Cancellation is cooperative and stale results must be gated.** Thread an
    `AbortSignal` through cancellable APIs and abort superseded work. When work
    cannot be cancelled, use a request generation/token so an old completion
    cannot commit. Treat abort differently from operational failure.
14. **Every long-lived resource needs an owner.** Timers, DOM listeners,
    subscriptions, sockets, observers, caches, and queues need explicit cleanup or
    bounds. Match removal options to listener registration, make unsubscribe
    idempotent, and prevent reconnect logic from multiplying handlers.
15. **Rate control has semantics.** Debounce waits for quiet; throttle caps
    frequency during continuous activity; animation-frame coalescing aligns visual
    updates with display cadence. State leading/trailing behavior, cancellation,
    argument/result semantics, and whether semantically critical events may be
    coalesced.

## Browser and React bridge

16. **Events propagate through phases.** Distinguish `target` from
    `currentTarget`, capture from bubble, `preventDefault` from
    `stopPropagation`, and passive listeners from cancellable ones. Event
    delegation is useful for dynamic repeated children when selector matching and
    cleanup are explicit.
17. **JavaScript identity drives React behavior.** React render callbacks close
    over one render's snapshot. Use correct dependencies, functional state
    updates, or an intentionally synchronized ref. Batching reduces render count;
    it does not repair stale value-form updates. Fresh objects/functions defeat
    shallow memoization, and ref mutation does not notify React.
18. **Optimize the measured layer.** Separate producer/update rate, JavaScript
    computation and allocation, React propagation, and DOM/layout/paint. A hook
    optimization cannot fix an expensive sort on every update; virtualization
    cannot fix unbounded stream processing. Measure before selecting the layer's
    fix.

## Modules and object model

19. **Keep module shape statically analyzable.** Static ESM imports and exports
    support dependency analysis, tree shaking, and deliberate dynamic-import split
    points. Top-level side effects and mixed CommonJS/ESM export shapes can defeat
    those properties. Treat module initialization order and dual-package behavior
    as explicit compatibility concerns, not folklore.
20. **Distinguish own properties from inherited behavior.** Property lookup walks
    the prototype chain. `class` is syntax over that model, not a separate object
    system. Use `Object.hasOwn` when ownership matters, avoid unguarded `for...in`
    over untrusted objects, and do not confuse reference identity with structural
    equality.

## Implementation fluency

21. **Lead with an invariant.** Before live implementation, state input/output,
    mutation policy, invariant, necessary state, and complexity target. Prefer the
    ordinary explicit solution, compile after a coherent unit, and test empty,
    minimal, duplicate/tie, boundary, and mutation cases.
22. **Practice retrieval, not recognition alone.** For an output trace, answer
    `result -> rule -> trace`. For code, begin from a blank editor and rewrite the
    smallest failed helper after feedback. Distinguish a syntax/API miss from a
    mental-model, data-structure, boundary, type, or testing miss.

## Review severity guidance

- **CRITICAL:** reachable state corruption, stale completion committing unsafe
  state, multiplying subscriptions, or an unbounded resource path already active.
- **MAJOR:** mutation of shared/React data, missing cleanup or cancellation,
  main-thread starvation on a real path, or a repeated quadratic hot path.
- **MINOR:** a safer collection/API or clearer scheduling structure with limited
  current harm.
- **NIT:** do not use this catalog for stylistic preferences or trivia.

## Canonical references

- [HTML Standard: event loops](https://html.spec.whatwg.org/multipage/webappapis.html#event-loops)
- [MDN: JavaScript execution model](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)
- [MDN: closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures)
- [MDN: `this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
- [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [MDN: event bubbling](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Event_bubbling)
- [web.dev: optimize long tasks](https://web.dev/articles/optimize-long-tasks)
