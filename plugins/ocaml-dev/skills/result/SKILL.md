---
name: result
description: "OCaml Result type patterns using OCaml 5.x stdlib. Use when Claude needs to: (1) Handle errors with Result types, (2) Chain Result operations with let*, (3) Extract values from Ok/Error, (4) Refactor code using local let* bindings to use Result.Syntax"
---

# OCaml Result patterns

OCaml 5.x has `Result.Syntax` for chaining and `Result.get_ok`/`Result.get_error` for extraction.

## Result.Syntax

`open Result.Syntax` gives `let*` and `let+`:

```ocaml
open Result.Syntax

let process request =
  let* req = validate request in
  let* auth = authenticate req in
  let* _ = authorize auth in
  execute req
```

**Never** define a local `let ( let* ) = Result.bind`. Use `open Result.Syntax`.

## Extracting values

| Function | Behavior on Error |
|----------|-------------------|
| `Result.get_ok r` | Raises `Invalid_argument` |
| `Result.get_error r` | Raises `Invalid_argument` |
| `Result.value r ~default` | Returns default |

Use `Result.get_ok` only where failure is a programming error:

```ocaml
(* Startup/config - crash on failure is intentional *)
let config = Result.get_ok (Config.load ())

(* Test setup - failure means test bug *)
let client = Result.get_ok (Tls.Config.client ~authenticator ())
```

## Custom get_ok

Define your own `get_ok` only to raise a different exception:

```ocaml
(* Raises domain-specific Protocol_error instead of Invalid_argument *)
let get_ok = function
  | Ok x -> x
  | Error e -> raise (Protocol_error e)
```

For `Invalid_argument`, use `Result.get_ok`.
