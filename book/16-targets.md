# 16. One program, three targets

Part I and Part II described Emela without asking where a program runs. The reason that works is a central rule of the specification: the same program MUST produce the same observable results on every target (`[target]`). Whether you build for JavaScript, WebAssembly, or native code, numbers wrap the same way, strings count the same characters, tail recursion stays in constant stack space, and tasks switch in the same deterministic FIFO order.

This chapter explains what the three targets have in common, what the specification leaves implementation-defined, how each target builds and runs, how exhaustion behaves on each host, and which features each target does not support yet (`[target]`, `[target.js]`, `[target.wasm]`, `[target.native]`).

## The three targets and their tiers

Emela compiles to three targets, selected with `--target` on `emela build`, `emela run`, or `emela test`, or with `[build].target` in `Pome.toml`:

| Target | Tier | Output | Supported hosts |
|---|---|---|---|
| `js` | Tier 1 | ES modules (`main.mjs`, `emela_runtime.mjs`, and copied host files) | Server JS hosts: Node 22 or later, or Bun 1.4.3 or later (browsers are not a target) |
| `wasm` | Tier 1 | A single WASI 0.3 component (`main.wasm`) | Wasmtime 49 or later (`-S p3=y`) |
| `native` | Tier 2 | A native executable (`main`) compiled via emitted C and the machine's C compiler | macOS on arm64 and Linux on x86_64 with glibc (Windows is not supported) |

A Tier 2 target obeys the same specification and passes the same test suite as Tier 1 targets; the difference is only that new features may arrive on Tier 2 later than on Tier 1 (`[target]`). The native target always builds for the machine that runs the compiler and does not cross-compile (`[target.native]`).

```emel
import Std.Console.{Console}
import Std.Platform.{Platform}

fn main() {
  with Platform() {
    console <- Console
    console.print_line("wrap: #{2147483647 + 1}")
    console.print_line("div: #{-7 / 2}, rem: #{-7 % 2}")
    console.print_line("round: #{Float.round(-2.5)}")
    console.print_line("len: #{String.length("👍")}, bytes: #{String.byte_size("👍")}")
  }
}
```

Running the same source on all three targets prints the exact same output:

```console
$ emela run
wrap: -2147483648
div: -3, rem: -1
round: -3
len: 1, bytes: 4
$ emela run --target wasm
wrap: -2147483648
div: -3, rem: -1
round: -3
len: 1, bytes: 4
$ emela run --target native
wrap: -2147483648
div: -3, rem: -1
round: -3
len: 1, bytes: 4
```

## What is guaranteed to be identical

To keep observable behavior identical across JS numbers, WebAssembly linear memory, and C's machine types, the specification defines the semantics of core operations independently of any host (`[target.number]`, `[target.string]`, `[target.tail-call]`):

### Numbers (`[target.number]`)

- **Fixed widths and wrapping overflow.** `Int` is signed 32-bit, `Int64` is signed 64-bit, and `UInt8`, `UInt`, and `UInt64` are unsigned 8-, 32-, and 64-bit integers. Overflow on `+`, `-`, `*`, and unary `-` wraps in two's complement for signed types and modulo 2ⁿ for unsigned types; it is never undefined behavior and never a defect. Even `-2147483648 / -1` wraps to `-2147483648` (with remainder `0`), and `abs` of the minimum signed value wraps to that minimum value. Use `checked_add` and `checked_sub` to detect overflow explicitly.
- **Division and remainder.** Integer division truncates toward zero, and the sign of `%` follows the dividend (`-7 / 2 == -3`, `-7 % 2 == -1`). Division or remainder by zero on any integer type is a defect.
- **Floating-point (`Float`).** `Float` is IEEE 754 binary64. Division by zero produces `Infinity`, `-Infinity`, or `NaN`, and `%` is `fmod` (following the sign of the dividend).
- **Explicit conversions.** Converting `Float` to `Int` with `Float.floor`, `ceil`, `round` (halfway values round away from zero: `2.5` → `3`, `-2.5` → `-3`), or `truncate` is a defect if the result is out of `Int` range, `NaN`, or ±`Infinity` — never wrapping or saturating. `Int64.to_int` wraps to the low 32 bits.
- **Total order for `compare`, `min`, and `max`.** `Float.compare`, `Float.min`, and `Float.max` use a total order that differs from `<`: `NaN` is the largest value, two `NaN` values are `Equal`, and `0.0` and `-0.0` are `Equal`. When equal, `min` and `max` return their first argument; when one argument is `NaN`, `Float.min(NaN, 1.0)` returns `1.0` and `Float.max(NaN, 1.0)` returns `NaN`.

### Strings (`[target.string]`)

- **Unicode scalar values.** A `String` is a sequence of Unicode scalar values (never containing unpaired surrogates or invalid UTF-8). Its internal encoding cannot be observed, and strings crossing from a host are normalized at the boundary (chapter 17).
- **Grapheme clusters vs. code points.** `String.length`, `String.chars`, and `String.split(s, "")` operate on grapheme clusters (`String.length("👍")` is `1`), whereas `String.contains`, `starts_with`, `ends_with`, non-empty `split`, and `Ord` comparison operate on code points. `String.byte_size` always returns the UTF-8 byte count (`4` for `"👍"`). `String.from_code_point(n)` returns `None` outside `0..=0x10FFFF` or for surrogates.
- **Fixed whitespace table.** `String.trim` removes a fixed set of 25 Unicode `White_Space` characters (excluding U+FEFF and U+200B).
- *Note on Unicode versions:* the specification intends all targets to agree on a fixed Unicode version for grapheme cluster boundaries (`[target.string]`), which is still an open question (`[open.list]` #18). On JS today, `String.length` and grapheme splitting delegate to the host's `Intl.Segmenter` (`[target.js.string]`).

### Tail calls, scheduling, and errors

- **Self tail calls (`[target.tail-call]`).** Every target guarantees that a tail call to the enclosing function itself does not consume stack (chapter 4). The recursion limit for non-tail calls is implementation-defined.
- **Exit codes and failure display (`[dyn.error]`, `[error.defect]`).** Unhandled errors print `error: <value>` to standard error and exit with status `1`; unhandled defects print `defect: <message>` and exit with status `101`; returning an `ExitCode` from `main` exits with that code.
- **Cooperative FIFO scheduling and local exhaustion (`[task.basic]`, `[dyn.suspend]`).** Task ordering, interruption at suspension points, deterministic `release` unwinding, and local `deadlock` detection follow the exact same rules on all three targets.

## What is implementation-defined

The specification deliberately leaves a small set of internal properties unspecified so targets can use the representation that fits them best (`[target.unspecified]`, `[dyn.memory]`):

- The in-memory layout of values, and when memory is freed (Emela has no destructors tied to freeing memory; cleanup always belongs in a handler's `release`, chapter 11).
- How traits are compiled (dictionary passing or monomorphic copies).
- What happens when a program cannot obtain the memory it needs — including whether it raises a defect, whether `release` blocks run, whether `Exit.attempt` can observe it as `Die`, what is printed, and the exit status.

Programs MUST NOT depend on any of these.

## How each target builds and runs

### The JS target (`[target.js]`)

`emela build` and `emela run` (defaulting to `--target js`) emit ES modules into `target/emela/js/` (`[target.js.module]`):

- `main.mjs`: the entry module. Only `@export(js, ...)` functions and `@entry` adapters are exported for the host (`pub` only controls visibility between Emela modules). When started directly as the host's entry script, `main.mjs` runs `main`; when imported by another JS module, it does not.
- `emela_runtime.mjs`: the JS runtime, from which `main.mjs` imports only what it uses.
- `emela_core/`, `emela_project/`, `emela_tests/`, and `emela_pomes/<name>@<version>/`: non-`.emel` host files referenced by `@external(js, "./...", ...)` so the output directory remains self-contained if moved.
- `serve.mjs`: emitted only for an HTTP service (`@entry(Http.serve)`), wiring `node:http` to the `fetch` method on `main.mjs`'s default export.

For concurrency, the JS target runs on the host's event loop (`[target.js.event-loop]`, `[target.js.abort]`):

- Every `@external(js, ...)` `suspend fn` receives an extra `AbortSignal` as its final argument, which the runtime aborts when the waiting fiber is interrupted, globally exhausted, or the launch ends.
- When switching tasks, the runtime yields periodically to the host event loop (`setImmediate`, or `setTimeout(..., 0)` if unavailable) so delivered completions are not starved.
- The host's `beforeExit` notification signals that the event loop is empty — used both to wake the earliest `TestClock` sleeper and to report global exhaustion (`[target.js.host]`).

### The WASM target (`[target.wasm]`)

`emela build --target wasm` produces a single self-contained WASI 0.3 component, `target/emela/wasm/main.wasm`, with no external toolchain required (`[target.wasm.output]`):

- The runtime — and, when `SystemTcp.upgrade_tls` is reachable, a bundled TLS implementation and Mozilla root certificate set — is compiled directly into `main.wasm`.
- A normal program exports `wasi:cli/run@0.3.0`; an HTTP service (`@entry(Http.serve)`) exports `wasi:http/handler@0.3.0` in the `wasi:http/service@0.3.0` world.
- Imports are minimal and demand-driven: `main.wasm` always imports `wasi:cli/stdout`, `stderr`, and `exit` (`@0.3.0`), and only imports environment, random, system-clock, sockets, or HTTP interfaces when reachable code actually uses them.
- `emela run --target wasm` invokes `wasmtime run -S p3=y main.wasm` (or `wasmtime serve -S p3=y,cli=y main.wasm` for HTTP services), adding `-S inherit-network=y,allow-ip-name-lookup=y` only when the component imports sockets (`[target.wasm.run]`). You can point to a specific Wasmtime 49+ binary with `EMELA_WASMTIME`.

### The native target (`[target.native]`)

`emela build --target native` emits C11 + POSIX.1-2008 source and invokes the local C compiler once to build and link `target/emela/native/main` along with `emela.h` (`[target.native.output]`, `[target.native.cc]`):

- **Choosing the C compiler and flags.** By default Emela runs `cc` from `PATH`. Set `EMELA_CC` to select a different compiler executable (GCC and Clang are supported; `EMELA_CC` names only the executable and is not split on spaces). Set `EMELA_CC_ARGS` to pass extra whitespace-separated flags at the end of the compiler command line — for example `-O2` or `-l<lib>` to link a system library.
- **Caveat on `EMELA_CC_ARGS`.** Because flags in `EMELA_CC_ARGS` are appended at the end, they override earlier flags. A flag that alters arithmetic, floating-point rounding (such as enabling fused multiply-add contraction), or linkage can cause the executable to disagree with the other targets or fail abnormally; the cross-target equivalence guarantee of `[target]` does not apply when such flags are used (`[target.native.cc]`).
- **Event loop and OS behavior.** Asynchronous host calls run on the runtime's own event loop (`[target.native.event-loop]`), which waits on registered timers (`em_after`), file descriptors (`em_on_readable`, `em_on_writable`), and completions arriving from other threads. The executable ignores `SIGPIPE`: writing to a closed standard output unwinds cleanly and exits with `141`, while writing to a closed standard error is discarded (`[target.native.run]`).
- **Leak checking.** Because the native runtime manages memory with reference counting, setting `EMELA_LEAK_CHECK` to any non-empty value checks at process exit whether any heap allocations remain live; if so, it prints `emela: leak check: <count> allocations are still live` to standard error and exits with status `99` (`[target.native.run]`).

## Exhaustion across targets

Chapter 13 distinguished two kinds of exhaustion (`[dyn.suspend]`):

- **Local exhaustion (`deadlock`)** is detected entirely inside Emela's scheduler whenever every fiber inside a `with` waits on objects created inside that `with`. It behaves identically on JS, WASM, and native.
- **Global exhaustion (`the host will not complete ...`)** depends on the host reporting that no further completions can arrive:
  - **JS:** detected via the host's `beforeExit` event (`[target.js.host]`).
  - **Native:** detected by the runtime's event loop when no fiber can run, no timer or file descriptor is registered, and no cross-thread completion is pending (`[target.native.event-loop]`).
  - **WASM:** **not detected** (`[target.wasm.run]`). WASI 0.3 has no notification that no further completions will arrive (`waitable-set.wait` simply blocks), so a globally stalled component keeps waiting. (Because user `@external(wasm, ...)` is not supported yet, a program cannot currently write an external function that drops its completion on WASM anyway.)

On all three targets, `TestClock` sleepers advance virtual time before global exhaustion is considered.

## What each target does not support yet

Only code *reachable* from the entry point (`main`, tests, or public functions of a library) is checked for target-specific support (`[ext.decl]`). Writing `with Platform()` in a WASM or native build succeeds as long as unreachable operations such as `Http.send` are not called.

| Feature | `js` | `wasm` | `native` |
|---|---|---|---|
| Core language, `Tasks`, `Queue`, `Semaphore`, `Generator` | Supported | Supported | Supported |
| `SystemConsole`, `SystemStdout`, `SystemStderr`, `SystemArgs`, `SystemEnv`, `SystemRandom`, `SystemClock.now` | Supported | Supported | Supported |
| `SystemClock.sleep` | Supported | Not yet | Supported |
| `SystemStdin`, `Std.FileSystem` | Supported | Not yet | Supported |
| `SystemTcp` (`connect`, `read`, `write`, `close`) | Supported | Supported | Supported |
| `SystemTcp.upgrade_tls` | Supported | Supported (bundled TLS) | Not yet |
| `SystemHttp` (HTTP client) | Supported | Not yet | Not yet |
| `@entry(Http.serve)` (HTTP service) | Supported (`serve.mjs`) | Supported (`wasi:http/service@0.3.0`) | Not yet (E5203) |
| User `@external` functions | Supported | Not yet (no user WIT world yet) | Supported (`@external(c, ...)`; callbacks E5201, `Array` E5204 not yet) |
| User `@export` functions | Supported (sync and `Async`) | Not yet (only bundled entry adapters) | Supported (sync only; `Async` E5202, callbacks, `Array` E5204 not yet) |

## Summary

- Emela targets `js` (Tier 1), `wasm` (Tier 1, WASI 0.3 component), and `native` (Tier 2, emitted C11 + POSIX.1-2008), with identical observable semantics for numbers, strings, self-tail calls, errors, scheduling, and local exhaustion.
- Memory representation, when values are freed, trait compilation strategy, and out-of-memory behavior are implementation-defined.
- Each target integrates with its host in the host's native model: ES modules and `AbortSignal` on JS, a single WASI 0.3 component on WASM, and a C-compiled executable with its own event loop, `EMELA_CC` / `EMELA_CC_ARGS`, and `EMELA_LEAK_CHECK` on native.
- Local `deadlock` detection works identically across all three targets; global exhaustion is detected on JS and native, and not on WASM.
- Reachability-based checking lets programs share `Platform()` or `Process()` and cross-target modules even when some platform handlers are not yet available on every target.

Chapter 17 looks closely at the boundary itself: `@external`, `pure fn`, host and boundary types, `Io` and `External`, `@export`, entry adapters, and the `Rootstock` layer.
