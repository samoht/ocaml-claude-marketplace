---
name: tutorials
description: Creating OCaml library tutorials using .mld documentation format with MDX executable examples. Use when discussing tutorials, documentation, .mld files, MDX, or interactive documentation.
---

# Writing OCaml tutorials

## When to use

Use this skill to write a tutorial for an OCaml library, to work with the .mld
documentation format, to set up MDX for executable examples, or to discuss
interactive documentation.

A tutorial introduces one idea at a time and goes from simple to complex. It
shows practical patterns, and MDX runs every example.

Prose in `.mld` pages, and in the doc comments a tutorial quotes, follows the
`doc-style` skill: load it before writing them. A tutorial may address the
reader and explain motivation, which reference documentation may not. Its
sentences are still complete and free of filler.

## Files

1. a `doc/` directory at the project root;
2. `tutorial.mld`: the tutorial;
3. `index.mld`: the documentation index;
4. `dune`: the build rules.

### doc/dune

```dune
(mdx
 (files tutorial.mld)
 (libraries your_library_name))

(documentation
 (package your_package_name)
 (mld_files index tutorial))
```

### dune-project

Enable MDX:

```dune
(using mdx 0.4)
```

Add MDX as a doc dependency:

```dune
(package
 (name your_package)
 (depends
  ...
  (mdx :with-doc)
  (odoc :with-doc)))
```

## The .mld format

### Headings

```
{0 Topic Name Tutorial}

Introduction text.

{1 Section Title}

Section content.

{2 Subsection Title}

Subsection content.
```

### Executable code

Write executable examples in `{@ocaml[...]}`:

```
{@ocaml[
# let x = 1 + 1;;
val x : int = 2
]}
```

- A line starting with `#` is input.
- The lines after it are the expected output.
- MDX checks the output at build time.
- End each expression with `;;`.

### Verbatim text

Write non-executable text in `{v ... v}`:

```
{v
name: Alice
age: 30
v}
```

### Cross-references

```
{!Library.function_name}          - Function reference
{!Library.Module.type_name}       - Type reference
{{!Library}API reference}         - Link with custom text
```

### Lists

```
{ul
{- Item one}
{- Item two}
}

{ol
{- First item}
{- Second item}
}
```

### Bold and italic

```
{b bold text}
{i italic text}
```

## Content

### Sections, in order

1. **Setup**: how to load the library
2. **Basic Usage**: the simplest examples
3. **Core Concepts**: the main types and functions
4. **Common Patterns**: real-world usage
5. **Advanced Features**: the complex functionality
6. **Error Handling**: how errors work
7. **Summary**: a quick reference

### Setup section

```
{1 Setup}

{@ocaml[
# #require "library_name";;
# open Library;;
]}
```

### Rules

1. **Show the output** of every example.
2. **Keep names consistent**: a variable carries through the examples.
3. **Add one step at a time**: each example builds on the previous one.
4. **Say when to use a feature**, not only its syntax.
5. **Link to the API documentation.**

## Check the result

```bash
dune build @check    # Verify syntax
dune build @doc      # Build documentation
dune runtest         # Run MDX tests (if configured)
```

## Errors and fixes

- **Unresolved reference**: use the fully qualified name, `{!Library.of_string}`
  and not `{!of_string}`.
- **MDX not found**: enable it in dune-project with `(using mdx 0.4)`.
- **Output mismatch**: run the code by hand and update the expected output.
  Write `<abstr>` for an abstract value.
