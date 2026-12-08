---
name: memtrace
description: "OCaml memtrace profiling for allocation hotspot analysis. Use when Claude needs to: (1) Add memtrace instrumentation to OCaml executables, (2) Run targeted benchmarks with tracing enabled, (3) Identify allocation hotspots from trace output, (4) Optimize code to reduce boxing and allocations, (5) Validate optimizations with before/after comparisons"
---

# Allocation profiling with memtrace

Instrument the code, capture a trace, find the allocation hotspots and propose
concrete fixes.

- Gate tracing behind the MEMTRACE environment variable.
- Trace one test or benchmark at a time, to isolate a hotspot.
- Report which functions allocate, why, and how to fix them.
- `int32` and `int64` are boxed; `int` is not.

## When to use

Use this skill to find why a function allocates more than expected, to find
boxing overhead (int32, int64, floats in arrays), to optimize hot paths in
parsing or serialization code, or to compare allocations before and after a
change.

Do **not** use it for:
- exact allocation counts (memtrace samples);
- timing (use `Sys.time` or benchmarks);
- memory leaks (memtrace shows allocations, not leaks).

## Instrumentation

Add this to the main entrypoint, before any work:

```ocaml
let () =
  Memtrace.trace_if_requested ();
  (* rest of program *)
```

In an Alcotest suite:

```ocaml
(* test/test.ml *)
let () =
  Memtrace.trace_if_requested ();
  Alcotest.run "suite-name" [
    Test_foo.suite;
    Test_bar.suite;
  ]
```

Rules:
- Call it once, at program start.
- Simple cases need no `~context` argument.
- Never enable tracing unconditionally.

## Build configuration

Link memtrace into the test executable:

```lisp
(test
 (name test)
 (libraries memtrace alcotest ...))
```

Or into a standalone executable:

```lisp
(executable
 (name main)
 (libraries memtrace ...))
```

## Running with memtrace

```bash
MEMTRACE=trace.ctf dune exec -- path/to/exe
```

With Alcotest, run one test to isolate its allocations:

```bash
# Run specific test suite
MEMTRACE=trace.ctf dune exec -- test/test.exe test "binary"

# Run specific test by index within suite
MEMTRACE=trace.ctf dune exec -- test/test.exe test "binary" 68

# List available tests first
dune exec -- test/test.exe test list
```

The trace file (`.ctf`) is binary. Its embedded strings hold source file paths
and line numbers, function names and call stacks, and allocation counts and
sizes.

## Analysing traces

**memtrace-viewer (GUI):**

```bash
memtrace-viewer trace.ctf
# Opens browser at http://localhost:8080
```

**memtrace-hotspot (CLI):**

```bash
opam install memtrace-hotspot
memtrace-hotspot trace.ctf
```

**Summary output:** the run prints the total bytes allocated, the top
allocation sites by percentage, and the call stacks that lead to them:
```
76.3 MB total allocations
  30.2% lib/binary.ml:194 Bytes.get_int32_be
  15.1% lib/binary.ml:210 Bytes.get_int64_be
  ...
```

## Common hotspots and fixes

**1. Int32/Int64 boxing**

`Bytes.get_int32_be` returns an `int32`, which is always boxed.

```ocaml
(* SLOW: boxes on every call *)
let v = Bytes.get_int32_be buf off
```

Read the bytes one by one and box once, at the end:

```ocaml
(* FAST: single box at the end *)
let read_uint32_be buf off =
  let b0 = Bytes.get_uint8 buf off in
  let b1 = Bytes.get_uint8 buf (off + 1) in
  let b2 = Bytes.get_uint8 buf (off + 2) in
  let b3 = Bytes.get_uint8 buf (off + 3) in
  Int32.of_int ((b0 lsl 24) lor (b1 lsl 16) lor (b2 lsl 8) lor b3)
```

**2. Closure allocation in loops**

`let*` and partial application create closures.

```ocaml
(* SLOW: closure per iteration *)
List.iter (fun x -> process key x) items
```

Inline, or recurse directly:

```ocaml
(* FAST: no closure *)
let rec loop = function
  | [] -> ()
  | x :: xs -> process key x; loop xs
in loop items
```

**3. Array bounds checking**

Where an index is proven safe, use unsafe access:

```ocaml
(* Lookup table - indices always valid *)
Array.unsafe_get table ((byte lsr 4) land 0xF)
```

## Optimization steps

1. **Baseline**: run the benchmark with memtrace and note the total allocations.
2. **Identify**: find the top allocation sites (>10% of total).
3. **Analyse**: decide whether each allocation is needed.
4. **Fix**: apply the fixes above where they fit.
5. **Validate**: re-run with memtrace and compare the totals.

Example from this codebase:
- Before: 76.3 MB total (Bytes.get_int32_be = 30%)
- After: 53.4 MB total (byte-by-byte reads)
- Reduction: 30%

## int32 and int64 APIs

An API that returns `int32` or `int64` boxes at its boundary. Alternatives:

- **Optint.Int63.t**: unboxed on 64-bit platforms, fits in a native int.
- **Return int**: if values fit in 31/63 bits, avoid boxed types entirely.
- **Streaming APIs**: process data with no intermediate boxed values.

`bytesrw` uses `int` where it can and `int64` only where it must.

## What to produce

1. The instrumentation patch (one `Memtrace.trace_if_requested ()` call).
2. Dune changes, if memtrace is not linked yet.
3. The exact command that runs the targeted benchmark with tracing.
4. An analysis of the trace that names the top hotspots.
5. Code changes that reduce allocations.
6. A before and after comparison.

## Mistakes to avoid

- **Wrong process**: trace the worker, not the test harness.
- **Too broad**: trace one test, not a whole suite.
- **Unequal runs**: compare the same workload at the same sampling rate.
- **Premature optimization**: work only on hotspots >10% of allocations.
- **Breaking APIs**: never change a public signature only to avoid boxing.
