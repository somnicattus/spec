# The Emela Programming Language

**English** | [日本語](ja/README.md)

A book that teaches Emela from the first program to the boundary with the host. It describes the 0.30 series of the language, as specified in [`spec/`](../spec/README.md).

The book is informative. Where it and the specification disagree, the specification is right, and the book is to be fixed.

## How the book is organized

- **One path through the language.** The chapters build on each other in order. Readers who already know some of the ideas skip ahead with the reading paths below, instead of reading a separate book.
- **The two levels of the language are the first two parts.** Part I covers what people who write applications use; Part II covers what people who write libraries and runtime boundaries use (`[intro.layers]`). Part I does not depend on Part II.
- **Effects and handlers are the hub.** Resources, generators, structured concurrency, designing with interfaces, and external functions are all built from handlers, so they come after the chapter that defines them.

## Contents

Chapters without a link are not written yet.

[Introduction](00-introduction.md): the three pillars and the fixed premises, the two levels, installing Emela, a first program run on JS and WASM and tested, and how to read the book. (`[intro]`)

### Part I. Everyday Emela

1. [Data](01-data.md): basic types, `type`, `enum`, tuples, type parameters, `const`, using `derive`. (`[data]`, `[trait.derive]`)
2. [Functions and expressions](02-functions.md): `fn`, argument names, type parameters, blocks and bindings, operators, `if`, `match` and patterns, and experimental `ensure`. (`[fn.decl]`, `[fn.args]`, `[fn.block]`, `[fn.operator]`, `[fn.if]`, `[fn.match]`, `[fn.ensure]`)
3. [Functions as values](03-functions-as-values.md): passing functions, anonymous functions and what they capture, function types, the pipe `|>`, method calls `x.f(a)`, local functions. (`[fn.decl]`, `[type.fn]`, `[fn.pipe]`, `[type.rules]`, `[fn.local]`)
4. [Repetition without changing values](04-repetition.md): the functions that go over a list, `List.fold`, recursion, the guarantee for tail calls, `loop` expressions, building a list, and immutability. (`[fn.loop]`, `[api.list]`, `[dyn.memory]`)
5. [Errors](05-errors.md): `error`, `fail`, the `fails` clause, `escape`, errors of functions passed as arguments, choosing between an Option and an error, errors that reach `main`, and defects. (`[error]`, `[dyn.error]`, `[lib.api-rules]`)
6. [Using effects](06-using-effects.md): effect aliases `x <- E` and operations, `uses`, `with`, the host effect `Io`, the handlers and the layers `Platform()` and `Process()` of the standard library, replacing a handler, effects of function values, and calls that wait. (`[effect.use]`, `[effect.with]`, `[effect.host-access]`, `[lib.layers]`)
7. [Modules and packages](07-modules.md): files as modules, `import`, `pub`, `opaque`, Pomes, dependencies and the lock, `@external` permissions, and checking the versions of a library. (`[module]`, `[pome.overview]`, `[cmd.pome]`)
8. [Testing](08-testing.md): `@test`, `assert` and its report, testing failures, test handlers with `State`, virtual time, the test root, and `emela test`. (`[test]`, `[cmd.test]`, `[api.test-handlers]`)

### Part II. The foundation

9. [Traits](09-traits.md): `trait`, `impl`, parameter patterns and delegation with `by`, bounds, and the details of `derive`. (`[trait]`)
10. [Defining effects and handlers](10-effects-and-handlers.md): `effect`, `handler` with fields and state, `with` item parentheses, named `with` items and capability types `use E`, `captures(H)`, handler members, `layer` with parameters and handler members, `Io` and `External`, `State`, and why capabilities cannot leak. (`[effect]`, `[effect.layer]`, `[effect.host-access]`)
11. [The lifetime of resources](11-resources.md): `init` and `release`, the scope of a `with`, release on failure, and the order of release. (`[effect.handler]`, `[dyn.with]`, `[dyn.memory]`)
12. [Generators and `for`](12-generators.md): `for` and `break`, `Std.Seq`, `Yield` and `Generator`, how `for` desugars, closing and `release`, and local exhaustion. (`[fn.loop]`, `[api.std.generator]`, `[api.std.seq]`, `[dyn.suspend]`)
13. [Suspension and structured concurrency](13-concurrency.md): `suspend fn` operations without `resume`, `Async` and `Immediate`, cooperative fibers in FIFO order without fairness yields, `Tasks` and `Task.Background`, the combinators, `Exit.attempt` and `Cause`, interruption and exhaustion (`deadlock` and host non-completion), `Semaphore` and `Queue`. (`[effect.decl]`, `[effect.async]`, `[type.effect-bound]`, `[task]`, `[dyn.suspend]`)
14. [Designing with composition](14-composition.md): hiding representation with `opaque`, traits as interfaces, effects as interfaces with handlers as their implementations, distinct roles via named items or forwarding handlers, wiring with parameterized layers, and delegating with `by` to a capability held in a field.
15. [What the types rule out](15-what-types-rule-out.md): what `E` and `R` (including `Io`, `Async`, `External`, and host kinds) record, the containment of `E` and `R`, `Immediate` and `Pure`, capabilities that cannot leak (`captures(H)`), and exhaustiveness. (`[type]`, `[effect.host-access]`, `[effect.host-kind]`)

### Part III. Hosts and targets

16. [One program, three targets](16-targets.md): what the specification makes the same on JS, WASM and native, what is implementation-defined, `EMELA_CC_ARGS`, exhaustion across targets, and what each target does not support yet. (`[target]`)
17. [External functions](17-external.md): `@external`, `pure fn`, host types, boundary types, `Io` and `External`, `Async`, `@export` and entry adapters, and `Rootstock`. (`[ext]`, `[effect.host-access]`, `[effect.external]`, `[lib.layers]`)
18. [How Emela is compiled](18-compilation.md): specialization and monomorphization, state machines and generators, reference counting, and the shared runtime written in Emela (`Rootstock.Kernel`, `Scheduler`, `Runtime`). This chapter describes the current implementation, not a guarantee of the language. (`[target.impl-hint]`)

### Part IV. Tools

19. The commands (including `emela compiler`), Pome, the formatter, the test runner, the profiler and the language server, as a reference. Each tool is first introduced in Part I where it is first used. (`[cmd]`, `[cmd.compiler]`, `[pome.overview]`, `[fmt]`, `[cmd.test]`, `[lsp]`)

### Appendices

- A. Coming from another language: Java; Go; Haskell; Rust; Gleam; ZIO and Effect-TS; Koka, OCaml 5 and Effekt; languages with `async` and `await`; C, WASM and JS as targets; languages with similar aims. Each guide covers data, errors, effects, and suspension and concurrency.
- B. What Emela does not have, and why. (`[intro.premises]`, `[error.not]`, `[type.not]`, `[trait.not]`)
- C. Index of the sections of the specification that each chapter relies on.

## Reading paths

| If you know | Already familiar | New in Emela | Read |
|---|---|---|---|
| Java | Interfaces, dependency injection, checked exceptions | Immutable algebraic data types without `null`, classes, or inheritance; no `while` or mutating loops (`for` iterates over generators); typed effects and handlers instead of DI containers | Introduction, all of Part I, then 9 to 14 |
| Go | Composition without inheritance, explicit errors without exceptions, no implicit conversions or operator overloading, no `async`/`await` coloring, integrated toolchain (`fmt`, `test`, `doc`) | No `nil`, zero values, pointers, or mutable variables; algebraic data types and exhaustive `match`; errors in a separate type channel instead of a single `error` value; typed effects and handlers instead of `context.Context` and `defer`; single-threaded cooperative fibers | Introduction, all of Part I, then 9 to 14 |
| Haskell | Algebraic data types, closures, type classes | Strict evaluation, effects in place of monads, `Io` for host access, no higher-kinded types, errors outside the return type (no `Result` by default; experimental `option-error-operators` adds local conversion) | Introduction, 5, 6, Part II, Appendix B |
| Rust | Enums with data, `match`, traits and `derive`, `Option` | Errors outside the return type (no `Result` or `?` by default; experimental `option-error-operators` adds local conversion), automatic memory management (no ownership, borrowing, or mutable variables), effects and handler `init`/`release` instead of `Drop` | Introduction, 4 to 6, 9 to 13, 18 |
| Gleam | Immutable values, no `while` or mutating loops, the pipe, custom types, a JS target | Errors outside the return type, effects and handlers (`init`/`release`), traits, generators and `for` | Introduction, 5, 6, 9 to 13 |
| JavaScript, TypeScript, Python, C#, Kotlin, Swift | `async` and `await` or `suspend fun`, generators, promises or tasks, cancellation | Suspension without marks on functions or calls, immutable values without mutating loops, typed errors, effects and handlers | Introduction, all of Part I, then 10 to 13 |
| ZIO, Effect-TS | Typed error and requirement channels, layers, fibers | Direct style, handlers as part of the language, capabilities statically scoped to `with` | Introduction, 5, 6, 10 to 14 |
| Koka, OCaml 5, Effekt | Effect handlers | No exposed continuations or `resume` in user handlers (built-in `Generator` and `Tasks` instead), errors apart from effects, `init` and `release`, `Io` for host access, and (unlike OCaml 5) statically tracked effects and capability scoping | Introduction, 5, 10 to 13, 18 |
| C, WASM, JS as targets | Output formats, host interfaces | How effects meet the host | Introduction, 1 to 6, Part III |

### Suspension and concurrency

Most readers arrive with a model of waiting and concurrency that differs from Emela's more than anything else does, so the guides of Appendix A compare it on its own. What every guide starts from:

- There is no syntax for asynchrony. Only the declaration of an effect operation (`suspend fn`), a `suspend handler` member, or an `@external suspend fn` says that something may suspend; function signatures and calls carry no mark. Whether a function may suspend shows in its `R`, which is inferred.
- User handlers implement `suspend fn` operations just like `fn` operations, by returning a value — there is no `resume` parameter and no exposed continuation. A handler that calls nothing suspending removes its effect without adding `Async`, leaving `R` `Immediate`. Only `@external suspend fn` requires the host effect `Async`; built-in `Tasks`, `Task.Background`, `Semaphore`, `Queue`, and `Generator` do not require `Async`. Where suspending would be wrong, such as in a callback given to the host, the type asks for `Immediate` (or `Pure` for a `pure fn` callback).
- Tasks run on fibers that switch cooperatively on one thread, only when a task waits for something that is not ready yet or for a completion of the host. There is no yield for fairness: a task runs until it waits, and runnable tasks run in the order in which they became able to run. A stretch with no call that can suspend runs as one step. There is no parallelism, and no threads or locks.
- A task is started only in `Tasks` or `Task.Background`, and ends before the `with` that started it does. There is no function that interrupts a single task.
- Closing code that is no longer needed interrupts it (`interrupted`). When nothing can run and nothing can wake what waits, it is *exhaustion*, a defect (`deadlock` detected locally by the innermost `with`, or host non-completion detected globally by the runtime) that lists what each task waits for.

#### Lightweight threads vs. cooperative execution

Readers coming from Go (goroutines), Java (virtual threads), Haskell (`forkIO`), or Gleam on the BEAM (processes) are already used to concurrency without `async`/`await` coloring and to runtime-managed lightweight execution units. Emela's fibers share that lack of syntax, but differ in how they execute:

| Aspect | Lightweight threads (Go, Java virtual threads, Haskell, BEAM) | Cooperative fibers in Emela (`[task.basic]`) |
|---|---|---|
| Execution model | Multiplexed onto OS threads (M:N); CPU work runs in parallel across cores | Single-threaded; speeds up overlapping waits, not pure CPU work (`[task.parallel]`) |
| Switching and fairness | Preemptive or fairness-yielding; interleaving is non-deterministic | Strictly cooperative with no fairness yields; switches only on a wait that is not ready, in FIFO order |
| Atomicity and state | Preemption and parallel cores require locks, atomics, channels, STM, or isolated heaps | Any stretch without a suspending call runs atomically; no locks; `Immediate` guarantees atomicity in types |
| Suspension in types | Blocking calls are not distinguished in function types (aside from general `IO` in Haskell) | Whether a call may suspend is tracked in `R` (`Immediate` vs. suspending effects, and `Async` for host waits) without marking calls |
| Lifetime and deadlock | Often unstructured by default (`go`, `forkIO`, `spawn`); deadlocks may hang silently or fail only globally | Always bounded by `Tasks` or `Task.Background`; local and global exhaustion is a defect listing what each task waits for |

#### By language

| If you know | What you use there | What to look for in Emela |
|---|---|---|
| Java | OS threads, virtual threads (M:N parallel), executors, locks | Single-threaded cooperative fibers (no parallelism, no preemption, no locks); tasks always bounded by `with`; local and global exhaustion (`deadlock`) reported as a defect |
| Go | Goroutines (M:N parallel), channels, `select`, mutexes, `context.Context` cancellation | Also no function coloring, but single-threaded cooperative fibers (no parallelism, no preemption, no locks); `Tasks` / `Task.Background` instead of free `go` calls; `join` and `Queue` instead of channels; local and global exhaustion (`deadlock`) as a defect |
| Haskell | `IO`, parallel green threads (`forkIO`), `async`, STM | Waiting as an effect operation, not a monad; single-threaded cooperative fibers instead of parallel green threads, giving atomic stretches between suspension points without transactions |
| Rust | `async fn`, `.await`, futures, multi-threaded executors, `Send`, synchronous `Drop` | No coloring of functions; the runtime is part of the program; single-threaded (no `Send` or cross-thread sharing); interruption runs `release` (which may suspend) instead of dropping futures |
| Gleam | Preemptive parallel processes and mailboxes on the BEAM (or JS promises on the JS target) | Same single-threaded cooperative fiber model on every target; structured tasks joined for their results and `Queue` instead of isolated processes with mailboxes |
| ZIO, Effect-TS | Fibers (parallel on JVM in ZIO, single-threaded in Effect-TS) with fairness yields, `fork`, interruption, scopes, `Deferred`, `Semaphore`, `Queue` | Same tools in direct style (`Tasks`, `Task.Background`, `Semaphore`, `Queue`; no `Deferred`); single-threaded with no fairness yields and FIFO order; no `fork` outside a group, no function to interrupt one fiber |
| Koka, OCaml 5, Effekt | Schedulers and async written as handlers with `resume` (plus OCaml 5 domains for parallelism) | No `resume` in user handlers; `Generator` and `Tasks` are built-in suspending handlers on one thread, and `Async` is only for `@external suspend fn` |
| `async` and `await` languages | `async`/`await` or `suspend fun`, promises or tasks, cancellation tokens or structured scopes | No marks on functions or calls; single-threaded cooperative fibers with no fairness yields; interruption on closing with `release` run on the way out, and exhaustion as a defect |

## Writing the book

- Each chapter states the rules in its own terms. Comparisons with other languages go in Appendix A, not in the chapters.
- Section names of the specification (`[effect.handler]`) are given where a chapter relies on a rule, so that a reader can look up the exact wording.
- Code examples match the output of `emela fmt`. Chapters track the 0.30 specification in `spec/`; examples for features already implemented are checked with the current compiler, and examples for accepted 0.30 proposals whose implementation is still in progress are checked as those implementations land. The output shown is the output of `emela run` on the JS target unless the text says otherwise.
- The current implementation is kept apart from the language. A sentence about what the compiler does today says so.
