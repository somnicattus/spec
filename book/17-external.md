# 17. External functions

Most Emela programs reach the outside world only through the platform effects of the standard library (`Std.Console`, `Std.Clock`, `Std.FileSystem`, `Std.Tcp`, `Std.Http`), so they stay portable across targets without touching host code directly. When you need a host capability that the standard library does not provide — a native C library, a Node/Bun API, or exposing Emela functions to a host — you cross the boundary with `@external` and `@export` (`[ext]`).

External functions are treated as a last resort and kept behind strict boundaries:

- Every host-side-effecting external function adds two compiler-defined effects to `R`: the module's own `External` (removed only by handlers in that module) and the host effect `Io` (provided only by the entry).
- A dependency Pome that uses `@external` cannot be used unless the depending project explicitly allows it in `[external]` of `Pome.toml` (chapter 7, `[module.pome]`).

This chapter explains `@external`, `pure fn`, host and boundary types, `Io` and `External`, asynchronous host calls on JS and C, `@export` and entry adapters, and the `Rootstock` layer used inside the standard library (`[ext]`, `[effect.host-access]`, `[effect.external]`, `[lib.layers]`).

## Declaring external functions

An external function is declared as an `fn` with `@external` and no body (`[ext.decl]`):

```emel
@external(js, "Math.sin")
@external(c, "sin")
pure fn sin(x: Float) -> Float

@external(js, "./audit.mjs", "writeLine")
@external(c, "./audit.c", "audit_write_line")
fn write_line(msg: String) -> () uses { ProcessHost }

@external(js, "./timer.mjs", "sleepMs")
@external(c, "./timer.c", "host_sleep")
suspend fn host_sleep(ms: Int) -> ()
```

- **Explicit signatures.** Parameter types and the return type are always written, because the compiler cannot inspect the host implementation.
- **Languages and build targets.** Each `@external` names a host language — `js`, `wasm`, or `c` — matching the build targets `js`, `wasm`, and `native` respectively. At most one annotation per language is allowed on a function (E1302).
- **Two argument forms.**
  - `(language, "name")` refers to a host symbol directly: on JS, a dot-separated path from `globalThis` (`"Math.sin"` → `globalThis.Math.sin`, `[target.js.external]`); on C, a symbol resolved at link time (`"sin"`).
  - `(language, "file", "name")` refers to a companion file (or JS module specifier such as `"node:fs"`): a path starting with `./` or `../` is resolved relative to the `.emel` file containing the declaration. On JS, companion files under the source root are copied into the output directory (`emela_project/`, `emela_pomes/...`); on native, the `.c` file is compiled and linked alongside the emitted C (`[target.native.cc]`).
- **Reachability checking.** Missing an annotation for the active build target is a compile error (E5001) only if the function is *reachable* from the entry point (`main`, tests, or public functions of a library) during `emela build`, `run`, or `test`. `emela check` and the language server do not choose a target and do not run this check.

### `pure fn`: external functions without host side effects

Placing `pure` before `fn` declares that the external function reads and mutates nothing outside the program and depends only on its arguments (`[ext.decl]`, `[ext.call]`):

- Calling a `pure fn` adds **nothing** to `R`, so it can be called anywhere — including `const` initializers and pure `trait` implementations — and can be made `pub` for other modules to call directly.
- `pure` is allowed only on a non-`suspend` `@external` function (E5005), and a `pure fn` cannot have a `uses` clause, not even `uses {}` (E5002).
- The compiler cannot verify purity inside host code; declaring `pure fn` is a commitment by the author of the declaration.
- Any callback passed to a `pure fn` must have a `Pure` effect set (only host kinds, no `Io`, no `External`, no capabilities — even if `@borrowed` is written, which produces warning W5002).

## `Io`, `External`, `Async`, and host kinds

Every non-`pure` external function records in `R` both *which module* owns the host call and *what kind of host interaction* it performs (`[ext.call]`):

| Declaration | Meaning | What a call adds to `R` |
|---|---|---|
| `pure fn` | Pure host computation | Nothing |
| `fn` (no `uses`) | Host side effect on any host | `Io`, module's `External` |
| `fn ... uses { ProcessHost }` | Host side effect needing a host kind | `Io`, module's `External`, `ProcessHost` |
| `suspend fn` | Asynchronous host operation | `Async`, `Io`, module's `External`, plus any host kinds in `uses` |

The `uses` clause of an external function may contain only host kinds (`ProcessHost`, `PageHost`, `[effect.host-kind]`) or be omitted. Writing `Async`, `Io`, another effect, or a set type parameter in the `uses` clause of an external function is a compile error (E5002): suspension is declared with `suspend fn`, and host side effects by omitting `pure`.

### How `External` and `Io` work together

Every module has its own built-in effect `External` (referred to as `M.External` from another module, `[effect.external]`), and the whole language shares the host effect `Io` (`[effect.host-access]`):

```emel
# src/audit.emel

@external(js, "./audit.mjs", "appendLine")
@external(c, "./audit.c", "audit_append_line")
fn host_append(line: String) -> () uses { ProcessHost }

# Helper inside the same module: R is { External, Io, ProcessHost }
fn write_tagged(tag: String, msg: String) {
  host_append("[#{tag}] #{msg}")
}

pub effect Audit {
  fn record(msg: String) -> ()
}

pub handler FileAudit: Audit {
  # External of this module is removed in handler bodies;
  # Io and ProcessHost remain in R!
  fn record(msg) {
    write_tagged("audit", msg)
  }
}
```

- **Module encapsulation (`External`).** `External` is removed *only* inside the `init`, `release`, and operation bodies of handlers declared in that same module (never by `with`, never by `main`, and never by another module's handler). Even if an `@external fn` is `pub`, another module cannot call it directly outside this module's handlers. All host access is therefore forced through named effects and handlers.
- **Purity preservation (`Io`).** Removing `External` inside `FileAudit` does *not* remove `Io`. Opening `with FileAudit { ... }` still carries `Io` (and `ProcessHost`) in `R` all the way out to `main`, a test, or an `@export` / `@entry` entry point. No function typed `uses {}` can smuggle host access by opening a handler internally.

## Host types and boundary types

### Host types (`[ext.host-type]`)

An opaque handle to a host object is declared with `@external` and no arguments or fields:

```emel
@external
type Handle
```

Emela can store and pass `Handle` values, but cannot inspect or free them. On the native target, an `@external type` crosses the boundary as `void *`. Resources held by a host handle are always released from a handler's `release` block by calling an external cleanup function (chapter 11, `[dyn.memory]`).

### Boundary types (`[ext.boundary]`)

Only the following types may appear in the parameters or return type of an `@external` or `@export` function:

- `Int`, `Int64`, `UInt8`, `UInt`, `UInt64`, `Float`, `Bool`, `String`, `Bytes` (`Std.Bytes`), `()`
- `Array[A]` (`Std.Array`), where `A` is a boundary type other than a function type (`Array[Bytes]` and `Array[Array[Int]]` are allowed)
- Types declared with `@external type`
- Function types (callbacks) whose own parameters and return type are boundary types

`List` and user-defined `type` or `enum` values cannot cross directly; handlers convert them at the boundary.

| Emela type | JS value (`[target.js.value]`) | C parameter (`[ext.boundary]`) | C return value (`[ext.boundary]`) |
|---|---|---|---|
| `Int` / `Int64` | `number` / `bigint` | `int32_t` / `int64_t` | `int32_t` / `int64_t` |
| `UInt8` / `UInt` / `UInt64` | `number` / `number` / `bigint` | `uint8_t` / `uint32_t` / `uint64_t` | `uint8_t` / `uint32_t` / `uint64_t` |
| `Float` / `Bool` | `number` / `boolean` | `double` / `bool` | `double` / `bool` |
| `String` | `string` | `const char *` (NUL-terminated UTF-8) | `char *` (`malloc`, runtime frees) |
| `Bytes` | `Uint8Array` | `const uint8_t *data, size_t len` | `em_bytes` (`malloc`, runtime frees) |
| `Array[A]` | JS `Array` of `A` | Not supported yet (E5204) | Not supported yet (E5204) |
| `()` | `undefined` | Omitted | `void` |
| `@external type` | Host object | `void *` | `void *` |
| Callback (`fn(...) -> ...`) | JS function | Not supported yet (E5201) | Not supported yet (E5201) |

Key safety rules at the boundary:

- **Ownership and copying.** `Bytes` and `Array` values received from the host are copied at the boundary so later host mutations cannot break Emela's immutability; values passed *to* the host must not be mutated by host code. On C, `String` and `Bytes` parameters are owned by the runtime and valid until the host function returns (or completes, for `suspend fn`); passing a `String` containing `U+0000` to C is a defect before the call, and returning `NULL` for a `String` or non-empty `em_bytes` is a defect.
- **Runtime type checks on JS.** Returning a non-`Uint8Array` for `Bytes`, a non-array for `Array`, or an out-of-range value for an unsigned integer raises a defect immediately at the boundary.
- **Callbacks and `@borrowed`.** A callback passed as a parameter to an external function must be `Immediate` (`[type.effect-bound]`, so it cannot require `Async`, E4302). For a non-`pure` external function, its `R` may contain only `Io`, host kinds, and that external function's module `External` (E5003). Capabilities are forbidden by default because the host might store the callback and invoke it after the capability's `with` has ended. Marking a callback parameter `@borrowed` promises that the host uses it only during the call, allowing capabilities in the callback's `R` (E5004 if placed on anything else).

## Exceptions, failures, and asynchronous host calls

### Exceptions become defects (`[ext.exception]`)

External function declarations cannot write a `fails` clause. Instead:

- Any exception thrown by a JS host function (or a rejected Promise from an `@external suspend fn`, or an uncaught exception thrown later in a host timer callback) becomes a **defect** (chapter 5). On C, there are no exceptions; a host error that should be a defect is reported with `em_complete_defect` in a `suspend fn`, while `abort` or a signal terminates the process.
- Recoverable host failures are returned as boundary values (for example an integer status code or an empty string) and converted to `fail` inside the Emela handler.
- Unpaired UTF-16 surrogates from JS and invalid UTF-8 byte sequences from C are replaced with `U+FFFD` at the boundary.
- A defect raised inside an Emela callback propagates out as the original defect rather than being re-wrapped as a host exception.

### Asynchronous host calls (`[ext.call]`, `[target.js.abort]`, `[ext.c-host]`)

Calling an `@external suspend fn` is a three-part exchange between Emela's runtime and the host: starting the operation, notifying cancellation if the waiting fiber is interrupted or globally exhausted, and reporting completion back to resume the fiber.

- **On JS (`[target.js.abort]`):** the host function receives one extra `AbortSignal` after the declared arguments and returns a `Promise` (or a plain value, treated as already resolved). When the task is interrupted, the runtime aborts that `AbortSignal`.

  ```js
  // src/timer.mjs
  export function sleepMs(ms, signal) {
    return new Promise((resolve) => {
      const id = setTimeout(() => resolve(undefined), ms);
      signal.addEventListener("abort", () => {
        clearTimeout(id);
        resolve(undefined);
      }, { once: true });
    });
  }
  ```

- **On C (`[ext.c-host]`):** the host function takes `em_task *task` as its final parameter, returns `void`, and includes `"emela.h"` (emitted into the output directory):

  ```c
  // src/timer.c
  #include "emela.h"

  static void on_done(em_task *task, void *ctx) {
    (void)ctx;
    em_complete_unit(task);
  }

  void host_sleep(int32_t ms, em_task *task) {
    em_on_cancel(task, on_done, NULL);
    em_after(ms, task, on_done, NULL);
  }
  ```

  - `emela.h` provides completion functions per return type (`em_complete_int`, `em_complete_int64`, `em_complete_uint8`, `em_complete_uint`, `em_complete_uint64`, `em_complete_float`, `em_complete_bool`, `em_complete_string`, `em_complete_bytes`, `em_complete_unit`, `em_complete_handle`, and `em_complete_defect`).
  - Completion must be called **exactly once** per `task` — either immediately inside the C function (the fiber continues without suspending) or later from a callback or another thread (completion functions are thread-safe; other `em_*` functions must be called on the runtime thread). A second completion or a mismatched completion type is a defect.
  - `em_after`, `em_on_readable`, and `em_on_writable` register waits on the native runtime's event loop, and `em_on_cancel` registers the cancellation callback. Even after cancellation, the C side calls a completion function once so the runtime can reclaim the task record.

## `@export` and entry adapters

### Exporting functions (`[ext.export]`)

To expose an Emela function to host code, annotate a top-level `fn` in the entry module with `@export`:

```emel
@export(js, "add")
@export(c, "emela_add")
pub fn add(a: Int, b: Int) -> Int {
  a + b
}

@export(js, "default", "greet")
pub fn greet(name: String) -> String {
  "Hello, #{name}!"
}
```

- Parameters and return value must be boundary types (E5101).
- `E` must be empty, and `R` may contain only the host effects `Async` and `Io` (E4301) — never a host kind, because an exported function does not know which kind of host called it.
- Each call from the host runs as its own independent launch. On JS, an exported function that may suspend returns a `Promise` (rejecting on a defect); a non-suspending export returns its value directly and throws on a defect (`[target.js.module]`, `[target.js.outcome]`). On native, only non-`Async` exports are currently supported (E5202), and calling an export re-entrantly while Emela code is already running on the same thread is a defect (`[target.native.export]`).

### Entry adapters (`[ext.entry]`, `[lib.http-service]`)

When a host expects a structured protocol rather than plain boundary values — such as an HTTP server — an *entry adapter* bridges the gap. An entry adapter is an `@export` function (placed in any module, such as `Std.Http.serve`) whose first parameter is a function type. Its first parameter does not have to use boundary types and may declare a host kind such as `ProcessHost`.

An application connects to an adapter with `@entry(...)` in the entry module:

```emel
import Std.Http
import Std.Http.Request
import Std.Http.Request.{Request}
import Std.Http.Response
import Std.Http.Response.{Response}
import Std.Platform.{Platform}

@entry(Http.serve)
pub fn app(request: Request) -> Response {
  with Platform() {
    Response.new(200, "path: #{Request.path(request)}")
  }
}
```

`app` stays an ordinary Emela function that takes a `Request` and returns a `Response`, so tests can call `app(req)` directly without starting a server. At build time, `@entry(Http.serve)` exposes the adapter's `@export` names wired to `app` — producing `serve.mjs` on JS and a `wasi:http/service@0.3.0` component on WASM.

## `Rootstock`: the boundary inside the standard library

The standard library is split into three parts (`[lib.layers]`, `[module.resolution]`):

| Part | Module names | Who can import or use it |
|---|---|---|
| `core` | `Prelude`, `List`, `String`, numbers, ... | Every module, without an import |
| `core` (bundled-only) | Under `Rootstock` (`Rootstock.Runtime`, ...) | Only the bundled `core` and `std` sources, through `import` |
| `std` | Under `Std` (`Std.Console`, `Std.Queue`, ...) | Every module, through `import` |

The modules under `Rootstock` hold the internal machinery that `core` and `std` are built on — such as internal `@intrinsic` declarations and the shared concurrency runtime — without exposing them to user code:

- For any program outside the bundled sources, a module under `Rootstock` does not exist: `import Rootstock.Runtime` is a compile error (E2004, with the note `the modules under Rootstock are only for the standard library`).
- `rootstock.emel` and `rootstock/` under a project's source root, as well as the dependency root name `Rootstock`, are reserved (E2002).
- No public declaration in `core` or `std` that user programs can call may mention a `Rootstock` type in its signature (`[lib.api-rules]`).
- **Not part of the language specification.** What lives inside `Rootstock` is unspecified and may change in any release (`[lib.layers]`). The specification guarantees only the behavior observed through `core` and `Std.*`.

Chapter 18 looks behind that curtain to explain how the current compiler and its `Rootstock` runtime actually implement Emela across all three targets.

## Summary

- `@external` declares host functions per language (`js`, `wasm`, `c`), checked only when reachable from the entry point. Dependencies using `@external` must be explicitly permitted in `[external]` of `Pome.toml`.
- `pure fn` declares a host function with no side effects (adding nothing to `R`); every other `@external` function adds the module's `External` (removed only by handlers in that module) and `Io` (provided only by entries), plus `Async` for `suspend fn` and any declared host kinds.
- Only boundary types (numbers, `Bool`, `String`, `Bytes`, `Array`, `()`, `@external type`, and callbacks) cross the boundary. Host exceptions become defects; recoverable errors are returned as values and turned into `fail` in handlers.
- Asynchronous host calls (`@external suspend fn`) pair start, cancellation, and completion via Promises + `AbortSignal` on JS and `em_task *` + `emela.h` on C.
- `@export` exposes boundary-typed functions as independent launches, while `@entry` adapters such as `Http.serve` bridge host protocols to plain testable Emela functions.
- `Rootstock` is the bundled-only, unspecified layer that hides the standard library's internal primitives and runtime from user programs.

Chapter 18 opens the hood of the current compiler: specialization and monomorphization, state machines and generators, Perceus-style reference counting, and the target-independent runtime written in Emela itself.
