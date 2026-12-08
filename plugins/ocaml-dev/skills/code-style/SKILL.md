---
name: code-style
description: "OCaml coding style and refactoring patterns. Use when the user asks to tidy, clean up, refactor, or improve OCaml code, reviewing code quality, enforcing naming conventions, or reducing complexity."
---

# OCaml code style

## Principles

1. **Interface first**: design the `.mli` first. A clean interface matters more than a clever implementation.
2. **Small modules**, each with one purpose. Build larger systems by composing them.
3. **Simple code** (KISS, "keep it simple"): prefer clear to concise. Avoid obscure constructs.
4. **Explicit control flow and error handling.** No exceptions for recoverable errors.
5. **Prefer pure functions** and keep side effects at the edges.
6. **NEVER use Obj.magic.** It breaks type safety, and there is always a better solution.

## Names

| Element | Convention | Example |
|---------|------------|---------|
| Files | `lowercase_underscores` | `user_profile.ml` |
| Modules | `Snake_case` | `User_profile` |
| Types | `snake_case`, primary type is `t` | `type user_profile`, `type t` |
| Values | `snake_case` | `find_user`, `create_channel` |
| Variants | `Snake_case` | `Waiting_for_input`, `Processing_data` |

- `find_*` returns an `option`: the value may not exist.
- `get_*` returns the value directly: it must exist.

Avoid long names with many underscores (`get_user_profile_data_from_database_by_id`).

## Refactoring patterns

### Option and Result combinators

```ocaml
(* Before *)
match get_value () with Some x -> Some (x + 1) | None -> None

(* After *)
Option.map (fun x -> x + 1) (get_value ())
```

Prefer `Option.map`, `Option.bind`, `Option.value`, `Result.map` and `Result.bind`.

### Monadic syntax (let*/let+)

```ocaml
(* Before - nested matches *)
match fetch_user id with
| Ok user -> (match fetch_perms user with Ok p -> Ok (user, p) | Error e -> Error e)
| Error e -> Error e

(* After *)
let open Result.Syntax in
let* user = fetch_user id in
let+ perms = fetch_perms user in
(user, perms)
```

### Pattern matching over conditionals

```ocaml
(* Before *)
if x > 0 then if x < 10 then "small" else "large" else "negative"

(* After *)
match x with
| x when x < 0 -> "negative"
| x when x < 10 -> "small"
| _ -> "large"
```

## Functions

- **Under 50 lines**, with one purpose.
- **At most 4 levels** of nested `match` or `if`. Extract helpers beyond that.
- **Many branches** mean the function should be split into focused helpers.

```ocaml
(* Bad - high complexity *)
let check x y z =
  if x > 0 then if y > 0 then if z > 0 then ... else ... else ... else ...

(* Good - factored *)
let all_positive x y z = x > 0 && y > 0 && z > 0
let check x y z = if not (all_positive x y z) then "invalid" else ...
```

## Errors

**Use `result` for recoverable errors.** Raise exceptions only for programming errors.

**Never catch every exception:**
```ocaml
(* Bad *)
try f () with _ -> default

(* Good *)
try f () with Failure _ -> default
```

**Never silence a warning** with `[@warning "-nn"]`. Fix its cause.

## Libraries

| Instead of | Use | Why |
|------------|-----|-----|
| `Str` | `Re` | Better API, no global state |
| `Printf` | `Fmt` | Composable, type-safe |
| `yojson` (manual) | `jsont` | Type-safe codecs |

## Modules

**Keep `type t` abstract** and expose constructors that check their input.

```ocaml
(* Good - .mli *)
type t
val create : name:string -> t
val name : t -> string
val pp : t Fmt.t
```

**Name modules by what they hold**: `String_ext` or `Json_codec`, never `Util` or `Helpers`.

## APIs

**Never pass bare booleans** whose meaning the call site cannot show:
```ocaml
(* Bad *)
let create_widget visible bordered = ...
let w = create_widget true false  (* What does this mean? *)

(* Good *)
type visibility = Visible | Hidden
let create_widget ~visibility ~border = ...
```

## Comments and documentation

Write documentation in the voice of a POSIX manual page. Leave out
implementation comments where the code speaks for itself. Load the `doc-style`
skill before writing or rewording any comment. It is the full standard, and
this section only summarises it.

- A function's doc opens `[f x y] is ...`, on the line after the `val`.
- Write full sentences ending in a full stop, never fragments.
- No colons or em dashes joining clauses. Use separate sentences.
- Nothing about the implementation. Only what the caller can observe.
- No `This function`, `Note that`, `simply`, `helper for`, `internally`.
- Every optional argument states its default.
- Delete implementation comments that restate the code, section banners, and
  commented-out code.
- Documentation lives in the `.mli`. An `.ml` with an `.mli` carries no
  `(** ... *)` comments.

```ocaml
(* Bad *)
(** Parses the string: splits on commas and builds the record — fast. *)
val parse : string -> t

(* Good *)
val parse : string -> t
(** [parse s] is the record encoded in [s]. Parsing is linear in the length of
    [s]. *)
```

## What to look for

- A match that only rewraps: `Some v -> Some (f v) | None -> None`
- Nested Result or Option matches: use let*/let+
- Deep if/then/else: use pattern matching
- A type with no `pp` function
- Unlabelled boolean parameters
- `Obj.magic` anywhere
- Doc comments that describe the implementation instead of the behaviour
- Comments inside an implementation that restate the code
- A colon or em dash joining clauses in a doc comment
- An exported value with no doc comment
