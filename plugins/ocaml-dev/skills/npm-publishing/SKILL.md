---
name: npm-publishing
description: Publishing OCaml to npm via js_of_ocaml and wasm_of_ocaml. Use when discussing browser targets, JavaScript compilation, WASM output, npm packages, or the two-branch workflow.
---

# Publishing OCaml to npm

## When to use

Use this skill to publish an OCaml project to npm or to create its npm branch.
It also covers js_of_ocaml and wasm_of_ocaml configuration, and browser targets
for OCaml.

## Two branches

```
main branch     - OCaml source code, dune build files, opam packages
npm branch      - Built JavaScript/WASM assets, package.json, README for npm
```

The `npm` branch is an orphan branch: it shares no history with `main`.

## Dune rules

### Library with browser bindings

In `lib/js/dune`:

```dune
; Library compiled to bytecode (required for js_of_ocaml)
(library
 (name mylib_js)
 (public_name mylib-js)
 (libraries mylib brr)
 (modes byte)
 (modules mylib_js))

; Executable compiled to both JS and WASM
(executable
 (name mylib_js_main)
 (libraries mylib_js)
 (js_of_ocaml)
 (modes js wasm)
 (modules mylib_js_main))

; Friendly filename for JS
(rule
 (targets mylib.js)
 (deps mylib_js_main.bc.js)
 (action (copy %{deps} %{targets})))

; Friendly filename for WASM
(rule
 (targets mylib.wasm.js)
 (deps mylib_js_main.bc.wasm.js)
 (action (copy %{deps} %{targets})))

; Install web assets
(install
 (package mylib-js)
 (section share)
 (files
  mylib.js
  mylib.wasm.js
  (glob_files_rec (mylib_js_main.bc.wasm.assets/* with_prefix mylib_js_main.bc.wasm.assets))))
```

### dune-project package

```dune
(package
 (name mylib-js)
 (synopsis "Browser library via js_of_ocaml/wasm_of_ocaml")
 (depends
  (ocaml (>= 5.1.0))
  (mylib (= :version))
  (js_of_ocaml (>= 5.0))
  (js_of_ocaml-ppx (>= 5.0))
  (wasm_of_ocaml-compiler (>= 5.0))
  (brr (>= 0.0.6))))
```

## Creating the npm branch

```bash
# Create orphan branch
git switch --orphan npm

# Add npm-specific files
git add package.json README.md LICENSE release.sh .gitignore
git commit -m "Initial npm package setup"

# Switch back
git checkout main
```

## Files on the npm branch

The templates are `templates/package.json.template` and
`templates/release.sh.template`.

### package.json

```json
{
  "name": "mylib-jsoo",
  "version": "1.0.0",
  "description": "Description here",
  "browser": "mylib.js",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/user/repo.git#npm"
  },
  "files": [
    "mylib.js",
    "mylib.wasm.js",
    "mylib_js_main.bc.wasm.assets/",
    "README.md",
    "LICENSE"
  ]
}
```

- Use `"browser"`, not `"main"`: js_of_ocaml output runs only in a browser.
- Point the repository URL at the `#npm` branch.
- Include the WASM assets directory.

### release.sh

`release.sh` copies the built assets from the main branch to the npm branch.

## Release steps

1. Develop on the `main` branch (OCaml source).
2. Build: `dune build @install`.
3. Switch to the `npm` branch.
4. Run `./release.sh` to copy the built assets.
5. Update the version in `package.json`.
6. Commit and run `npm publish`.

## README for npm

The npm README is about browser use. It has, in order:
1. a notice that the package runs only in a browser;
2. installation with npm;
3. browser usage with `<script>` tags;
4. a JS example and a WASM example;
5. the browser requirements.
