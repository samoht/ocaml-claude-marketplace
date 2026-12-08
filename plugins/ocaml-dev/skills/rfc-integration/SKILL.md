---
name: rfc-integration
description: Working with IETF RFCs in OCaml projects. Use when mentioning RFC numbers, implementing internet standards, adding specification documentation, or discussing protocol compliance.
---

# RFCs in OCaml projects

## When to use

Use this skill when the user implements an RFC or discusses internet protocol
standards. Use it also to fetch or cite an RFC, and to check code against an
RFC's requirements.

## Fetching and storing RFCs

Always fetch an RFC as **plain text**, with the `.txt` extension, never `.html`:
```
https://datatracker.ietf.org/doc/html/rfcXXXX.txt
```

Save it under `spec/` at the project root, and create `spec/` if it is missing:
```
spec/rfc6265.txt
spec/rfc3492.txt
```

## Citing an RFC in ocamldoc

A link to the RFC:

```ocaml
{{:https://datatracker.ietf.org/doc/html/rfcXXXX}RFC XXXX}
```

A link to one section:

```ocaml
{{:https://datatracker.ietf.org/doc/html/rfcXXXX#section-N.M}RFC XXXX Section N.M}
```

Anchors:

- `#section-N`: numbered section
- `#section-N.M`: subsection
- `#appendix-X`: appendix (A, B, C, etc.)

## Examples

A citation is the one place where a doc comment carries a reference instead of
behaviour. The prose around it follows the `doc-style` skill: load it first.

### Module

```ocaml
(** Punycode encoding for internationalised domain names.

    Punycode represents Unicode labels in the ASCII subset permitted in host
    names. This module implements
    {{:https://datatracker.ietf.org/doc/html/rfc3492}RFC 3492}.

    {2 References}
    {ul
    {- {{:https://datatracker.ietf.org/doc/html/rfc3492}RFC 3492} - Punycode}
    {- {{:https://datatracker.ietf.org/doc/html/rfc5891}RFC 5891} - IDNA}} *)
```

### Function

```ocaml
val adapt : delta:int -> numpoints:int -> firsttime:bool -> int
(** [adapt ~delta ~numpoints ~firsttime] is the new bias value.

    Implements the bias adaptation algorithm from
    {{:https://datatracker.ietf.org/doc/html/rfc3492#section-6.1}RFC 3492 Section 6.1}. *)
```

### Type

```ocaml
type error =
  | Overflow of position
      (** Arithmetic overflow. See
          {{:https://datatracker.ietf.org/doc/html/rfc3492#section-6.4}
          RFC 3492 Section 6.4}. *)
  | Invalid_digit of position * char
      (** Invalid Punycode digit. See
          {{:https://datatracker.ietf.org/doc/html/rfc3492#section-5}
          RFC 3492 Section 5}. *)
```

### Constant or parameter

```ocaml
val base : int
(** The base of the Punycode digit encoding. It is [36].
    See {{:https://datatracker.ietf.org/doc/html/rfc3492#section-5}
    RFC 3492 Section 5}. *)
```

### An RFC that obsoletes another

```ocaml
(** Implements {{:https://datatracker.ietf.org/doc/html/rfc6265}RFC 6265}
    which obsoletes {{:https://datatracker.ietf.org/doc/html/rfc2965}RFC 2965}. *)
```

### Several RFCs

```ocaml
(** IDNA-compatible encoding combining
    {{:https://datatracker.ietf.org/doc/html/rfc5891}RFC 5891} (IDNA Protocol)
    with {{:https://datatracker.ietf.org/doc/html/rfc3492}RFC 3492} (Punycode). *)
```

## Reading an RFC

An RFC opens with a header (number, title, authors, date), a table of contents
and an abstract. Numbered sections follow, then lettered appendices and the
references.

Extract four sections. The Introduction gives the background. The Terminology
defines MUST, SHOULD and MAY. The algorithm section is the specification
itself. The Security Considerations give the security implications.

## Checking code against an RFC

1. Read the RFC from `spec/`.
2. List its requirements (MUST, SHOULD, MAY).
3. Read the implementation.
4. Check that each requirement is implemented.
5. Check that error handling matches the RFC.
6. Report each gap or inconsistency.

## Rules

Do:
- fetch every RFC as text and save it to `spec/`;
- link to the section, not only the RFC, where you can;
- link each error type to the RFC requirement it enforces;
- document the RFC's parameters and constants;
- cite the same way across related functions.

Do not:
- link to the HTML version of an RFC;
- cite a section without checking it in the text;
- leave out section numbers;
- copy RFC text verbatim; summarise it.
