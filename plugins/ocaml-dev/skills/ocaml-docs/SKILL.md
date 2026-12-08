---
name: ocaml-docs
description: "Fixing odoc documentation warnings and errors. Use when running dune build @doc, resolving reference syntax issues, cross-package references, ambiguous references, hidden fields, or @raise tags in OCaml documentation."
---

# OCaml documentation (odoc)

## When to use

Use this skill to fix odoc warnings, usually from `dune build @doc`.

It covers odoc mechanics only. Load the `doc-style` skill as well whenever you
write or reword the prose of a doc comment.

**Prerequisites:** this skill covers odoc v3 syntax, which no released dune or odoc has yet. Pin:
- dune to https://github.com/jonludlam/dune/tree/odoc-v3-rules-3.21
- odoc to https://github.com/jonludlam/odoc/tree/staging

## Reference syntax

Disambiguate in the path, `{!Path.To.kind-Name}`, not with `{!kind:Path.To.Name}`:

```ocaml
(* Correct *)
{!Jsont.exception-Error}
{!Proto.Incoming.t.constructor-Message}
{!module-Foo.module-type-Bar.exception-Baz}

(* Incorrect *)
{!exception:Jsont.Error}
{!constructor:Proto.Incoming.t.Message}
```

The path form can disambiguate at any position in the path.

## Reference kinds

- `module-` for modules
- `type-` for types
- `val-` for values
- `exception-` for exceptions
- `constructor-` for variant constructors
- `field-` for record fields
- `module-type-` for module types

## Cross-package references

When odoc cannot resolve a reference to another package, add a documentation dependency in `dune-project`:

```lisp
(package
 (name mypackage)
 ...
 (documentation (depends other-package)))
```

Do NOT turn a doc reference `{!Foo}` into code markup `[Foo]`: that loses the hyperlink.

## Cross-library references (same package)

To reference a module of another library in the same package, use the full path through the re-exported modules.

If `claude.mli` has `module Proto = Proto`, write `{!Proto.Incoming}` and never `{!Incoming}`.

## Missing module exports

If odoc reports "Couldn't find X" where X is the last path component:

1. Check whether the parent module's `.mli` re-exports the module.
2. If not, add `module X = X` to the parent's `.mli`.

## Ambiguous references

When odoc reports an ambiguity (e.g., an exception and a module both named `Error`):

```ocaml
{!Jsont.exception-Error}  (* for the exception *)
{!Jsont.module-Error}     (* for the module *)
```

## @raise tags

In a `@raise` tag, use the disambiguated exception path:

```ocaml
@raise Jsont.exception-Error
@raise Tomlt.Toml.Error.exception-Error
```

## Escaping @

odoc reads `@` as a tag marker. Escape a literal `@` in text (e.g., for @-mentions) with a backslash:

```ocaml
(* Correct - escaped @ *)
(** User was \@-mentioned *)
(** Mentioned via \@all/\@everyone *)

(* Incorrect - will produce "Stray '@'" or "Unknown tag" warnings *)
(** User was @-mentioned *)
(** Mentioned via @all *)
```

## Hidden fields warning

"Hidden fields in type 'Foo.Bar.t': field_name" means a record field has a type that odoc cannot resolve in the documentation.

**Diagnosis:**
1. Find the field definition in the `.mli` file.
2. Find the field's type (e.g., `uri : Uri.t`).
3. Check whether the wrapper `.mli` re-exports that type's module.

**Fix 1:** re-export the module in the wrapper `.mli`:
```ocaml
(** RFC 3986 URI parsing *)
module Uri = Uri
```

**Fix 2:** to expose the type alone, use `@canonical`:

1. Add a type alias in the wrapper `.mli`:
   ```ocaml
   type uri = Uri.t
   ```

2. Add `@canonical` to the original type's documentation:
   ```ocaml
   (* In uri.mli *)
   type t
   (** A URI. @canonical Requests.uri *)
   ```

odoc then links `Uri.t` to `Requests.uri` in the generated documentation.

## Error messages

| Error Pattern | Meaning | Fix |
|--------------|---------|-----|
| `unresolvedroot(X)` | X not found as root module | Check library dependencies, add documentation depends |
| `Couldn't find "Y"` after valid path | Y doesn't exist at that location | Verify module structure, check exports |
| `Reference to 'X' is ambiguous` | Multiple items named X | Add kind qualifier (e.g., `exception-X`) |
| `Hidden fields in type ... : field` | Field's type not resolvable | Re-export the type's module in wrapper `.mli` |

## Debugging

1. Run `dune clean` before `dune build @doc`, so the build starts fresh.
2. Read the library's `.mli` to see which modules it exports.
3. For a cross-library reference, follow the module path through the re-exports.
