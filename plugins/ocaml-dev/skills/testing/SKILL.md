---
name: testing
description: Testing strategies for OCaml libraries. Use when discussing tests, alcotest, eio mocks, test structure, or test-driven development in OCaml projects.
---

# OCaml testing

## Layout

Put tests in `test/`:
- `test.ml`: the main runner. It controls the initialization order.
- `test_x.ml`: one file per module `x.ml`. It exports `suite`.

```
lib/
├── foo.ml
└── bar.ml
test/
├── dune
├── test.ml          # Main runner
├── test_foo.ml      # suite : (string * unit Alcotest.test_case list) list
└── test_bar.ml
```

A library with one module may use `test_foo.ml` as its runner.

## Dune

```dune
(test
 (name test)
 (libraries mylib alcotest logs logs.fmt fmt.tty))
```

## The main runner (test.ml)

`test.ml` fixes the order of side effects:

```ocaml
(* 1. Initialize RNG before any test module is loaded *)
let () = Crypto_rng_unix.use_default ()

(* 2. Set up logging *)
let () = Fmt_tty.setup_std_outputs ()
let () = Logs.set_reporter (Logs_fmt.reporter ())
let () = Logs.set_level (Some Logs.Debug)

(* 3. Run all test suites *)
let () = Alcotest.run "mylib" Test_foo.suite
```

With several modules:

```ocaml
let () = Crypto_rng_unix.use_default ()
let () = Alcotest.run "mylib" (Test_foo.suite @ Test_bar.suite)
```

## A module's test file (test_x.ml)

Each test file exports a `suite` value. **Never initialize the RNG or run
Alcotest there.**

```ocaml
(** Tests for Foo module. *)

let test_basic () =
  let result = Foo.process "input" in
  Alcotest.(check string) "expected output" "output" result

let test_empty () =
  let result = Foo.process "" in
  Alcotest.(check string) "empty input" "" result

let suite =
  [
    ( "process",
      [
        Alcotest.test_case "basic" `Quick test_basic;
        Alcotest.test_case "empty" `Quick test_empty;
      ] );
  ]
```

## Module-level values that need the RNG

Make them lazy:

```ocaml
let key = lazy (Crypto_rng.generate 32)
let key () = Lazy.force key

let test_encrypt () =
  let ciphertext = Foo.encrypt ~key:(key ()) plaintext in
  ...
```

The RNG is then used only when the tests run, after `test.ml` has initialized it.

## Alcotest

### Custom testables

```ocaml
let result_testable ok_t =
  Alcotest.result ok_t Alcotest.string

let my_type_testable =
  Alcotest.testable My_type.pp My_type.equal
```

### Checks

```ocaml
Alcotest.(check int) "count" 42 actual
Alcotest.(check string) "name" expected actual
Alcotest.(check bool) "flag" true actual
Alcotest.(check (list int)) "items" [1;2;3] actual
Alcotest.(check (option string)) "maybe" (Some "x") actual
Alcotest.(check (result int string)) "result" (Ok 42) actual
```

### Exceptions

```ocaml
let test_raises () =
  Alcotest.check_raises "should fail" (Invalid_argument "bad")
    (fun () -> Foo.parse "bad")
```

## Initialization order

Initialize in `test.ml`, before `Alcotest.run`, in this order:

1. **RNG**: `Crypto_rng_unix.use_default ()` or `Mirage_crypto_rng_unix.use_default ()`
2. **Logging**: `Logs.set_reporter` and `Logs.set_level`
3. **Other global state**: environment, temporary directories

The tests and their side effects then run in the same order every time.

## Logging

Use the `Logs` library:

```ocaml
let () = Fmt_tty.setup_std_outputs ()
let () = Logs.set_reporter (Logs_fmt.reporter ())
let () = Logs.set_level (Some Logs.Debug)
```

Log at Debug level by default. Alcotest writes test output to a file and shows
it only when a test fails, so the terminal stays clean and a failure already
carries all the debug output, with no need to re-run.

Set per-source levels after the reporter:

```ocaml
let () = Logs.Src.set_level Conpool.src (Some Logs.Debug)
let () = Logs.Src.set_level Requests.src (Some Logs.Warning)
```

## Rules

1. **Unit tests first**, for each module and function.
2. **One test module per module**: every module in `lib/` has one in `test/`.
3. **Isolated tests**: a test depends on no other test and no external state.
4. **Names say what a test checks**, not how.
5. **The main runner includes every suite.**
6. **A test runs in under ten seconds.** A package's suite, `dune test <dir>`
   from a warm build, finishes in under ten seconds. A slower test is a defect
   of the test or of the code under it. Find the cause in the build's own
   trace, then fix it or file it; never leave it. Run `dune build <dir>` first,
   since the build does not count towards the test's time, then
   `timeout 10 dune test <dir>`. Exit 124 means the suite is over its bound.

## Names

A suite name is one lowercase word, such as `"users"`, `"commands"` or
`"process"`. A test case name is short and lowercase with underscores, such as
`"basic"`, `"empty_input"` or `"parse_error"`.

## What to test

Test every public function in the `.mli` files, with its success, error and
edge cases.

Build test data with helper functions:

```ocaml
let make_user ?(name = "test") ?(id = 1) () = User.v ~name ~id
```

For complex logic, add property-based tests with QCheck:

```ocaml
let test_roundtrip =
  QCheck.Test.make ~count:1000
    ~name:"encode then decode is identity"
    QCheck.string
    (fun s -> Codec.decode (Codec.encode s) = s)
```

## End-to-end tests with Cram

Cram tests check the behaviour of a CLI executable.

- Make every Cram test a directory ending in `.t`, such as `my_feature.t/`.
- Put real source files in that directory. Do not embed code in `run.t` with
  heredocs.

```
test/
└── my_feature.t/
    ├── run.t           # The cram test script
    ├── input.txt       # Test input file
    └── expected.json   # Expected output
```

## Running tests

```bash
# Run all tests
dune test

# Run tests and watch for changes
dune test -w

# Run a specific test
dune exec test/test.exe -- test "suite_name"

# Run tests with coverage
dune test --instrument-with bisect_ppx
bisect-ppx-report summary
```
