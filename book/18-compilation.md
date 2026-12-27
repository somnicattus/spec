# 18. How Emela is compiled

> **Note:** Everything in this chapter describes the *current implementation* of the Emela compiler and its bundled runtime (`[target.impl-hint]`, `[lib.layers]`). None of these internal representations, optimization passes, or `Rootstock` modules are guarantees of the language specification, and any of them may change in future releases.

Chapter 16 showed that the same Emela program produces the same observable results across JavaScript, WebAssembly, and native code, even for cooperative fibers, interruption, `release` unwinding, and local `deadlock` detection. This chapter opens the hood to show how the compiler achieves that: the pipeline from source to target code, how effects and polymorphism are compiled, how suspension is lowered on each target, how Perceus-style reference counting manages memory without a garbage collector on WASM and native, and how the concurrency runtime itself is written once in Emela under `Rootstock`.

## The compilation pipeline

All optimization in Emela happens at compile time — there is no JIT compiler, no runtime profiler feedback, and no self-modifying code. The compiler lowers a program through a sequence of intermediate representations:

```text
Source (.emel) + bundled core / Rootstock / std
   │
   ▼  parsing, name resolution, type & effect checking
Core IR  (target-neutral, polymorphic)
   │  reductions, collection/string fusion, loop transforms, analyses
   │
   ├──► JS backend (specialization of suspending copies → ES modules)
   │
   ▼  monomorphization + compile-time handler specialization + ceval
Monomorphic Core IR
   │
   ▼  lowering + reference counting + borrow / reuse / loop passes
LIR  (low-level IR shared by WASM and native)
   │
   ├──► WASM backend (value records, state machines → WASI 0.3 component)
   └──► C backend    (value records, state machines → C11 + POSIX executable)
```

Because WASM and native share the same low-level IR (LIR), reference counting, state-machine generation for suspending functions, and heap optimizations are implemented once for both targets.

## Effects, specialization, and monomorphization

### Evidence passing for effects (`[target.impl-hint]`)

At run time, effect handling is compiled without searching a dynamic call stack:

- **Pure functions** compile to ordinary functions with no extra parameters.
- **Effectful functions** receive an *evidence table* (`ev`) mapping each effect in `R` to its active handler object. Calling a `fn` operation looks up the handler in the table and calls its operation function directly.
- **`Async` and `Io` carry no handler value**, so they occupy no slot in the evidence table. A `main` or test function whose `R` contains only `Async`, `Io`, and host kinds is called with no evidence argument at all.
- **Function values** always accept the evidence table as their last argument regardless of `R`. A function whose `R` needs no table is passed as a value through a small wrapper that ignores the table, while a direct call passes none. That lets a pure function sit in the same `List` or `Endpoint[E, R]` alongside an effectful function (containment, chapter 15) with a uniform calling convention.

### Specialization on JS vs. monomorphization on WASM and C

Functions polymorphic over an effect set `R` — such as `List.map(xs, f)` — might be called with a pure callback in one place and a suspending callback in another:

- **On JS:** the compiler emits the original function as a plain non-suspending JS function so non-suspending callers pay zero generator overhead, and emits a separate *suspending copy* (for example `List.map$suspend8`) only when a call passes a suspending function.
- **On WASM and C:** effect-polymorphic functions are monomorphized together with generic type parameters on Core IR, producing concrete copies for each combination of types and suspension behavior.

### Compile-time handler specialization and compile-time evaluation

On monomorphic Core IR, two passes eliminate much of the abstraction cost of effects and pipelines before code generation:

- **Static handler specialization.** When a `with` installs a handler whose concrete type is known at compile time (such as `with State(0)` or a concrete logger handler), the compiler traces the evidence table through direct calls and copies the callees for that handler. In the copy, table lookups vanish, operation calls become direct calls, the function takes only the handler's captured state, and small operations inline into their callers.
- **Fusion and compile-time evaluation.** Core IR fuses chained `List` and `Array` pipelines (`map`, `filter`, `fold`, element-wise array chains) into single loops without intermediate collections, and a fuel-bounded compile-time evaluator folds closed pure expressions into constants before emission.

## Suspension: JS generators vs. WASM and C state machines

Only functions that can actually reach a `suspend fn` (or `@external suspend fn`) are compiled with suspension support; all other functions stay ordinary stack calls (`[target.impl-hint]`).

- **On JS:** a suspending function compiles to a JavaScript generator function (`function*`), yielding when a fiber stops and resuming when the scheduler steps it again.
- **On WASM and C:** both backends compile suspending functions from LIR into explicit state machines. When code stops, each active suspending function on the way out pushes a heap-allocated *suspension frame* holding:
  - the resume function pointer (or WASM table index),
  - the integer resume point inside the function,
  - the link to the outer frame, and
  - the live locals needed after the suspension point.

  When the fiber resumes, the runtime invokes the innermost frame's resume function with the incoming value (or pending failure/defect), unwinding or advancing the chain of frames step by step. (On WASM, this explicit state-machine lowering is designed to be replaced once WebAssembly Stack Switching becomes available.)

## Errors and defects

Emela keeps recoverable errors (`fail`) and unrecoverable defects (`panic`, division by zero, exhaustion) distinct at run time as well (`[target.impl-hint]`):

- **Typed errors (`fail`)** are returned as ordinary values on every target — never thrown as exceptions. On JS, `fail e` returns a lightweight `$Fail` wrapper recognized at `escape` sites and at the host boundary via `Symbol.for("emela.fail")`. On WASM and C, fallible calls report failure through a dedicated return/pending failure slot that callers check right after the call.
- **Defects** throw a dedicated `$Defect` class on JS, and propagate explicitly without exceptions on WASM and C (via pending defect slots checked on return and cleared at `Exit.attempt` or `release` boundaries). Interruptions travel along the same unwinding path as defects, distinguished internally by the runtime so `escape` and `Exit.attempt` never catch them.

## Memory management and Perceus-style reference counting

- **On JS:** Emela values are managed by the host's garbage collector. To keep immutable `Array.set` loops linear instead of copying on every iteration, the JS backend detects arrays used linearly across a loop variable, copies on the first write, and mutates the private copy in place thereafter.
- **On WASM and C:** Emela uses single-threaded, Perceus-style reference counting in linear/heap memory, with no garbage-collector pauses and no atomic instructions (because Emela fibers run cooperatively on one thread):
  - **16-byte object header (native):** every heap object carries a `uint32_t rc`, an auxiliary 32-bit field, and a descriptor pointer specifying its kind and which slots hold references.
  - **Static data costs zero counting:** string literals, nullary enum constructors, and closures with no captures carry a static reference count of `0`; `dup` and `drop` skip them with a single check.
  - **Non-recursive freeing:** when a count drops to zero, freeing links children through an explicit free list inside the object header rather than recursing on the C/WASM stack, so dropping a million-element `List` never overflows the stack.
  - **Borrowing, reuse, and in-place mutation:** LIR runs borrow and escape analyses to omit redundant `dup`/`drop` pairs. When a value's reference count is `1` (uniquely owned):
    - `Array.set` writes in place instead of allocating a copy (`[target.impl-hint]`);
    - a reuse pass moves fields out of a uniquely owned matched value and writes the next constructor of the same size directly into its cell;
    - on native, `String.append` followed by dropping the left string grows the buffer geometrically in place.
  - **Unboxed aggregates:** records and tuples whose leaves are all scalars are held by value across locals and parameters, and boxed on the heap only when stored in a polymorphic or reference slot (such as a `List` element, enum payload, or closure capture).

## The shared runtime written in Emela (`Rootstock`)

The hardest part of maintaining three compilation targets is keeping concurrency semantics identical across JS, WASM, and native: FIFO task ordering, deferred start until the starter next suspends, `Tasks` failure propagation with multi-failure notes, `Task.Background` `on_failure`, `release` interruption holding, `Queue` / `Semaphore` / `Generator` fairness, and local `deadlock` detection.

Emela solves this by **writing the scheduler and all concurrency primitives once in Emela itself**, inside the bundled `Rootstock` modules introduced in chapter 17:

```text
Std.Task / Std.Queue / Std.Semaphore / Std.Generator   (public @intrinsic APIs)
        │  compiler lowering
        ▼
Rootstock.Runtime      (Queue, Semaphore, Generator; unified waiting via now_or_wait)
        │
        ▼
Rootstock.Scheduler    (fibers, FIFO queue, interruption, local/global exhaustion,
        │               Scope for Tasks/Background, Owner for Generator, in_place)
        ▼
Rootstock.Line         (amortized O(1) two-list FIFO queue)
Rootstock.Kernel       (minimal target-dependent @intrinsic primitives)
        │
        ├──► JS runtime (generators, Promise/AbortSignal, beforeExit)
        ├──► WASM runtime (LIR frames, WASI 0.3 waitable-set)
        └──► C runtime (LIR frames, POSIX event loop, emela.h)
```

### 1. `Rootstock.Kernel`: the minimal target boundary

Each target backend only has to implement the small set of primitives declared in `Rootstock.Kernel`:

- **Mutable storage:** `Cell[A]` (`cell`, `read`, `write`).
- **Stoppable code:** `Code` (`code` to wrap a thunk, `run_code` to step it until it stops or finishes, `stop` to suspend the running code). On JS this is a generator; on WASM and C it is a suspension-frame chain.
- **Launch context:** `launch` and `enter` to read and switch the active launch state.
- **Outcomes and causes:** `capture` (turns return, `fail`, defect, or interruption into `Exit`), `raise`, `interruption`, `is_interruption`, `add_note`, and `marks` (attaches scheduler metadata to a cause).
- **Host waits:** `HostCall` (`when_done`, `cancel`, `later`) to register a host completion callback, request cancellation, and yield a turn to the host event loop.

None of the rules of tasks, queues, semaphores, generators, interruption, or deadlock detection live in JS, C, or WASM code.

### 2. `Rootstock.Scheduler`: one scheduler for all three targets

`Rootstock.Scheduler` is written purely in Emela on top of `Rootstock.Kernel` and `Rootstock.Line`:

- **Cooperative FIFO execution:** a `Root` holds two `Line` queues — `queue` (ready jobs) and `started` (tasks forked by the currently running fiber). Only when the running fiber waits or finishes does `settle` move `started` into `queue`, implementing `[task.basic]`'s exact ordering rule. After a bounded number of switches (`1000`), `pause` calls `Kernel.later` to give the host event loop a turn.
- **Local exhaustion (`deadlock`):** every `with` that creates a built-in concurrency handler opens a `With` record tracking two counters — `total` (all fibers running inside that `with`, including nested ones) and `blocked` (how many of them wait on objects owned by that `with` or inside it). Because capabilities cannot escape their `with`, whenever `blocked == total` after the running fiber stops, `settle` immediately closes the innermost such `With` and raises `deadlock` with the ordered list of waiting notes.
- **Global exhaustion and `TestClock`:** when the host reports an empty event loop (`stalled`), `Scheduler` first checks `root.sleepers` to wake the earliest `TestClock` waiter (`sleep_until`); only if none remain does it fail each waiting `HostCall` in order.
- **Tasks and `in_place`:** `Tasks` and `Task.Background` share one `Scope` implementation (`scope`, `fork`, `join`). When a suspending operation is called inside an `Immediate` boundary (such as a pure `Generator` or an `Immediate` `with`), `in_place` runs it on a nested temporary `Root` so no outer fiber can interleave.
- **Direct generator driving (`Owner`):** an `Owner` associates a generator body fiber with its enclosing `With` and current caller, letting `begin` and `resume` step the generator directly during `next` without going through the scheduler queue when the body simply yields back.

### 3. `Rootstock.Runtime`: unified waiting for `Queue`, `Semaphore`, and `Generator`

`Rootstock.Runtime` builds `Queue`, `Semaphore`, and `Generator` on a single helper, `now_or_wait`:

1. Check for a pending interruption (`Scheduler.checkpoint`).
2. Try to complete immediately (`now`).
3. If not ready, push a `Waiting` entry onto a `Waits` FIFO line and call `Scheduler.wait_for`.
4. If served by another fiber (`serve`), return the delivered answer (preserving the value even if an interruption arrived afterward).
5. If interrupted while still waiting, remove the entry from the line and run a cleanup callback (`left`) so waiters behind it can proceed (for example, granting freed semaphore permits or serving the next queued `Generator.next` call).

Compiler lowering maps `Std.Queue`, `Std.Semaphore`, and `Std.Generator` handlers directly to calls into `Rootstock.Runtime`, converting boolean/`Option` sentinel results into `QueueClosed` or `NoPermits` errors on the Emela side. As a result, a single fix or rule change in `Rootstock.Scheduler` or `Rootstock.Runtime` applies identically to JS, WASM, and native at once.

## Summary

- Emela compiles through Core IR → monomorphic Core IR → LIR (shared by WASM and native), with all optimizations performed at compile time and no JIT.
- Effects compile to evidence tables passed as hidden arguments; static handler specialization turns known `with` handlers into direct calls.
- Suspending functions compile to JS generators on JS and to explicit LIR state machines with heap frames on WASM and native; non-suspending functions remain plain calls.
- Typed errors return as ordinary values on every target; WASM and native manage memory with single-threaded Perceus-style reference counting, static zero-count literals, non-recursive freeing, reuse, and in-place updates for uniquely owned `Array`s and `String`s.
- Tasks, interruption, local and global exhaustion, `Queue`, `Semaphore`, and `Generator` are implemented once in Emela itself (`Rootstock.Scheduler` and `Rootstock.Runtime`) on top of the minimal target-specific primitives in `Rootstock.Kernel`.

## The end of Part III

Part III crossed the host boundary: the cross-target guarantees and current differences of JS, WASM, and native (chapter 16), `@external`, `pure fn`, `Io` and `External`, `@export`, entry adapters, and `Rootstock` (chapter 17), and how the current compiler and Emela-written runtime implement the language (chapter 18).

Part IV (chapter 19) brings together the command-line tools — `emela`, Pome, the formatter, the test runner, the profiler, and the language server — as a concise reference.
