---
name: ocaml
description: "OCaml development guidance for building type-safe applications. Use when Claude needs to: (1) Write OCaml code following modern best practices, (2) Design module interfaces (.mli files), (3) Handle errors with result types, (4) Work with dune build system, (5) Use common OCaml libraries (eio, fmt, logs, cmdliner, yojson, cohttp-eio), or any other OCaml development tasks"
---

# OCaml development

## Principles

1. **Interface first**: write the `.mli` first. A clean interface matters more than a clever implementation.
2. **Small modules**: each module does one thing. Compose them into larger systems.
3. **Simplicity (KISS, keep it simple)**: prefer clarity to concision. Avoid obscure constructs.
4. **Explicitness**: make control flow and error handling explicit. Do not use exceptions for recoverable errors.
5. **NEVER use Obj.magic**: it breaks type safety, and there is always another way.

## Build and tools

- **Build**: `dune` only.
- **Formatting**: run `dune fmt` (ocamlformat) before committing.
- **Libraries**:
  - Concurrency: `eio`
  - Structured output: `fmt`
  - Logging: `logs`
  - CLI parsing: `cmdliner`
  - JSON: `jsont`
  - HTTP: `cohttp-eio`

## Module interfaces

### Doc comments

Write ocamldoc in the voice of a POSIX manual page. Use full sentences and no
extra detail. Never join clauses with colons or em dashes, and say nothing
about the implementation. Load the `doc-style` skill before writing or changing any
comment. It is the full standard; this section summarises it.

Every `.mli` file starts with a synopsis, a blank line, then the description.

```ocaml
(** User accounts and profiles.

    Users are workspace members. A user is identified by an {!type:id} that is
    stable for the lifetime of the account. *)
```

### Functions

Open with the function applied to its arguments, then `is`:

```ocaml
val is_bot : t -> bool
(** [is_bot u] is [true] if [u] is a bot user. *)

val find : id -> t -> user option
(** [find id t] is the user of [t] with identifier [id], or [None] if [t] has
    no such user. *)
```

Use an active verb only for a function called for its effect:

```ocaml
val flush : out_channel -> unit
(** [flush oc] writes the buffered bytes of [oc] to its underlying file. *)
```

For a type, say what its values represent, never how they are represented:

```ocaml
type id = string
(** The type for user identifiers. An identifier is unique within a workspace
    and stable across renames. *)
```

### Implementation comments

Do not comment what the code already says. Write a comment only for a spec
citation, a non-local invariant, a deliberate workaround, or the reason an
unsafe operation is safe. Documentation lives in the `.mli`, so an `.ml` with
an `.mli` has no `(** ... *)` comments.

### Standard functions for a data type

A module with a central type `t` provides these where they apply:

| Function | Purpose |
|----------|---------|
| `val v : ... -> t` | Pure smart constructor (no I/O) |
| `val create : ... -> (t, Error.t) result` | Constructor with side-effects |
| `val pp : t Fmt.t` | Pretty-printer for logging/debugging |
| `val equal : t -> t -> bool` | Structural equality |
| `val compare : t -> t -> int` | Comparison for sorting |
| `val of_json : Yojson.Safe.t -> (t, string) result` | Parse from JSON |
| `val to_json : t -> Yojson.Safe.t` | Serialize to JSON |
| `val validate : t -> (t, string) result` | Validate data integrity |

### Abstract types

Keep types abstract (`type t`) where you can. Expose smart constructors and
accessors, not record fields, so invariants hold.

## Errors

Use the `result` type for recoverable errors. Keep exceptions for programming
errors (e.g., `Invalid_argument`).

### One error type

Define the error type in `lib/error.ml`:

```ocaml
(* In lib/error.mli *)
type t = [
  | `Api of string * Yojson.Safe.t
  | `Json_parse of string
  | `Network of string
  | `Msg of string
]

val pp : t Fmt.t
```

### Error helpers

```ocaml
let err_api code fields = Error (`Api (code, fields))
let err_parse msg = Error (`Json_parse msg)

let find_user_id json =
  match Yojson.Safe.Util.find_opt "id" json with
  | Some (`String id) -> Ok id
  | Some _ -> err_parse "Expected string for user ID"
  | None -> err_parse "Missing user ID"
```

### Rules

- **Never** write `try ... with _ -> ...`. Match specific exceptions.
- For an unrecoverable startup error, use `Fmt.failwith`:

```ocaml
let tls_config =
  match Tls.Config.client ~authenticator () with
  | Ok config -> config
  | Error (`Msg msg) -> Fmt.failwith "Failed to create TLS config: %s" msg
```

## Functions

- **Small**: one function, one purpose. Split complex logic.
- **Shallow**: more than 2-3 levels of `match`/`if` calls for a refactor.
- **Pure where possible**: keep side-effects at the edges (`bin/`, `lib/ui/`).
- **Concrete**: prefer small concrete functions to deep abstractions.
- **Data first**: work on simple, immutable data structures.
- **No premature generalization**: solve the problem at hand.

## Logging

Use the `logs` library with one log source per module:

```ocaml
let log_src = Logs.Src.create "project_name.module_name"
module Log = (val Logs.src_log log_src : Logs.LOG)
```

### Log levels

| Level | Use Case |
|-------|----------|
| `Log.app` | Messages always shown to user (startup) |
| `Log.err` | Handled but critical errors |
| `Log.warn` | Potential issues, operation continues |
| `Log.info` | Informational state messages |
| `Log.debug` | Verbose debugging details |

### Structured logging

```ocaml
Log.info (fun m ->
    m "Received event: %s" event_type
      ~tags:(Logs.Tag.add "channel_id" channel_id Logs.Tag.empty))
```

## Naming

| Element | Convention | Example |
|---------|------------|---------|
| Files | lowercase_underscores | `user_profile.ml` |
| Modules | lowercase_underscores | `user_profile` |
| Primary type | `t` | `type t` |
| Identifiers | `id` | `type id = string` |
| Values | short_descriptive | `find_user`, `create_channel` |

### Labels

Add a label only when it clarifies the argument. Avoid `~f` and `~x`.

## CLI applications

For `bin/` applications with `cmdliner`:

- Put shared code (auth, logging setup) in `bin/common.ml`.
- Provide one shared `run` function that sets up the main loop and environment (e.g., the Eio loop).
- Every command calls it, so all commands get the same environment.

## Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

**Format**: `type(scope): subject`

| Type | Purpose |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `style` | Formatting |
| `refactor` | Code restructuring |
| `test` | Tests |
| `chore` | Maintenance |

**Examples**:
- `feat(api): add support for file uploads`
- `fix(ui): correct channel list rendering bug`
- `test(user): add tests for user profile updates`
