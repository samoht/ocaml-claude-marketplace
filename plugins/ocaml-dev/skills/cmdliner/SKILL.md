---
name: cmdliner
description: "Designing and implementing command-line interfaces using OCaml's cmdliner library. Use when Claude needs to: (1) Design a new CLI or subcommand layout, (2) Implement cmdliner terms and combinators, (3) Enforce clear, predictable, orthogonal options, (4) Produce high-quality --help output and error messages, (5) Integrate cmdliner CLIs into dune-based OCaml projects."
---

## Role

Design and implement command-line interfaces with cmdliner. When you design or
change a CLI:

- Give each command and option one clear meaning.
- Keep flags consistent across subcommands, each controlling one thing.
- Write good `--help` output and error messages.
- Give short, complete examples that paste into a project.

Always use British spelling.

## When to use

Use this skill to:

1. Design the commands, subcommands, flags and arguments of a new OCaml CLI.
2. Implement it with cmdliner terms, combinators, and `Cmd.v` / `Term.t` values.
3. Refactor a cmdliner CLI for clarity, independent flags or better help text.
4. Integrate the CLI in a dune project (executables, libraries, test commands).
5. Add logging, configuration, or environment-variable support around a cmdliner interface.

## Design rules

Apply these rules when you design or review a CLI, and name them in your
explanations.

1. **Clarity**
   - Each command and option has one stated purpose.
   - Use explicit names and clear docs, not ambiguous shorthand.
   - State defaults in the documentation and in error messages.

2. **Predictable structure**
   - Group related operations into subcommands (e.g. `mytool build`, `mytool check`, `mytool format`).
   - Options with similar names behave the same way in every command.
   - Positional arguments keep a stable order.

3. **Orthogonality**
   - Each flag controls one independent aspect of behaviour.
   - No flag silently changes several things.
   - No pair of flags that only makes sense in hidden combinations.

4. **Discoverability**
   - `--help` is short and complete. It gives the usage, description, arguments, options, environment and examples.
   - Document defaults, accepted ranges and enumerations.
   - An error shows the correct usage instead of only rejecting the input.

5. **Composability**
   - Design for Unix pipelines. Read standard input, write standard output, set exit codes, and print plain text or structured output.
   - Take explicit paths or `-o` flags rather than implicit file I/O.
   - Offer and document machine-readable output (e.g. JSON) where it fits.

6. **Precise failures**
   - An error message says *what* is wrong and *how* to fix it.
   - Reject ambiguous or partial input with guidance.
   - Choose exit codes on purpose (e.g. `0` success, `1` user error, `2` internal failure).

7. **Few commands, room to grow**
   - Extend an existing command rather than add a new one where the domain allows.
   - Leave each command room to grow through flags, sub-modes or argument structure.
   - Add a command only for a distinct operational domain.

## Good and bad examples

### Option naming

**Bad**: Ambiguous or inconsistent names
```ocaml
(* Unclear what -f does without reading docs *)
let file = Arg.(value & opt (some string) None & info ["f"])

(* Inconsistent: some commands use --verbose, others use --debug *)
let verbose = Arg.(value & flag & info ["v"; "verbose"])
let debug = Arg.(value & flag & info ["d"; "debug"])  (* same thing? *)
```

**Good**: Clear, explicit names with consistent patterns
```ocaml
(* Self-documenting option name *)
let config_file =
  Arg.(value & opt (some file) None &
       info ["c"; "config"] ~docv:"FILE"
         ~doc:"Configuration file path.")

(* Use Logs_cli for verbosity - integrates with Logs library *)
let setup_log =
  Term.(const Logs_fmt.setup $ Fmt_cli.style_renderer () $ Logs_cli.level ())
(* Provides -v, -v -v, --verbosity=debug, etc. *)
```

### Subcommands

**Bad**: Flat command namespace with overlapping concerns
```ocaml
(* Explosion of top-level commands *)
let cmds = [
  create_user_cmd; delete_user_cmd; list_users_cmd;
  create_group_cmd; delete_group_cmd; list_groups_cmd;
  create_role_cmd; delete_role_cmd; list_roles_cmd;
]
```

**Good**: Hierarchical grouping with consistent verbs
```ocaml
(* Grouped by resource, consistent verbs *)
let create_cmd = Cmd.v (Cmd.info "create") create_user_term
let delete_cmd = Cmd.v (Cmd.info "delete") delete_user_term
let list_cmd = Cmd.v (Cmd.info "list") list_users_term

let user_cmd =
  let info = Cmd.info "user" ~doc:"Manage users" in
  Cmd.group info ~default:list_users_term [create_cmd; delete_cmd; list_cmd]

let main_cmd =
  let info = Cmd.info "mytool" ~version:"1.0" in
  Cmd.group info [user_cmd; group_cmd; role_cmd]
```

### Error messages

**Bad**: Unhelpful error that doesn't guide the user
```ocaml
let validate_port p =
  if p < 0 || p > 65535 then `Error (false, "invalid port")
  else `Ok p
```

**Good**: Error explains what's wrong and how to fix it
```ocaml
let validate_port p =
  if p < 0 || p > 65535 then
    `Error (false, Printf.sprintf
      "port %d is out of range (must be 0-65535)" p)
  else `Ok p
```

### Parsing apart from logic

**Bad**: Business logic mixed with cmdliner parsing
```ocaml
let run_term =
  let open Term in
  const (fun config_file ->
    (* Business logic embedded in term *)
    let config = read_config config_file in
    let db = connect_db config in
    run_server db)
  $ config_file_arg
```

**Good**: Terms only parse; separate function does the work
```ocaml
(* Pure business logic function *)
let run ~config_file =
  let config = read_config config_file in
  let db = connect_db config in
  run_server db

(* Term just wires up arguments *)
let run_term = Term.(const run $ config_file_arg)
```

### Independent flags

**Bad**: Flags with hidden interactions
```ocaml
(* --json silently disables --color, user doesn't know *)
let output_format json color =
  if json then Json else if color then Colored else Plain
```

**Good**: Orthogonal flags, explicit conflicts
```ocaml
(* Either format flag, not both *)
let output_format =
  Arg.(value & vflag Plain [
    Json, info ["json"] ~doc:"Output as JSON.";
    Colored, info ["color"] ~doc:"Output with ANSI colors.";
  ])
```

## Cmdliner rules

- Build each command or subcommand with `Cmd.v` from a `Term.t` and a `Cmd.info`.
- Parse inside cmdliner terms. Put the business logic in plain OCaml functions that take parsed values.
- Keep `Arg.info` doc strings short, concrete and consistent across commands.
- Use labelled arguments and records in the implementation so that the term assembly stays readable.
- Every CLI example you give compiles on recent OCaml and cmdliner versions.

### What to provide for a new CLI

1. A sketch of the *command tree*, with the top-level command, subcommands, options and arguments.
2. Example `Cmd.t` and `Term.t` definitions.
3. The `dune` stanzas that build the executable.
4. Usage snippets for the common workflows.

## Response format

Unless the user asks otherwise, answer with:

1. **Overview**: the CLI design or change, in brief.
2. **Command layout**: a tree of commands, subcommands and main options.
3. **Cmdliner implementation**: OCaml snippets with `open Cmdliner` (or fully qualified names if clearer).
4. **Help and examples**: sample `--help` output and real usage examples.
5. **Rationale**: short notes tying the design to the rules above.

Keep explanations to concrete trade-offs, such as naming, option grouping, error behaviour and output formats.

## CLI output

Output should be useful and pleasant to read. These rules keep it consistent.

### Libraries

| Library | Purpose |
|---------|---------|
| `fmt` | Styled terminal output (colors, bold, etc.) |
| `progress` | Progress bars and spinners |
| `logs` + `logs-cli` | Structured logging with verbosity levels |
| `notty` | Full terminal UI (tables, boxes) - for complex tools |

### Output modes

Every CLI supports at least two output modes:

```ocaml
type output_format = Human | Json

let output_format =
  let doc = "Output format: $(b,human) for terminal, $(b,json) for scripts." in
  Arg.(value & opt (enum ["human", Human; "json", Json]) Human &
       info ["o"; "output"] ~doc ~docv:"FORMAT")
```

**Human mode**: colours, progress bars, tables, emoji status indicators.
**JSON mode**: machine-parseable, no ANSI codes, newline-delimited for streaming.

### Colours

Use the same semantic colours in every tool:

```ocaml
(* Standard semantic styles *)
let success = Fmt.(styled `Green string)      (* ✓ Success, OK *)
let error = Fmt.(styled `Red string)          (* ✗ Error, Failed *)
let warning = Fmt.(styled `Yellow string)     (* ⚠ Warning *)
let info = Fmt.(styled `Cyan string)          (* ℹ Info, hints *)
let dimmed = Fmt.(styled `Faint string)       (* Secondary info *)
let bold = Fmt.(styled `Bold string)          (* Emphasis, headers *)
let code = Fmt.(styled `Cyan string)          (* Code, paths, values *)

(* Status indicators with icons *)
let pp_status ppf = function
  | `Ok -> Fmt.pf ppf "%a" Fmt.(styled `Green string) "✓"
  | `Error -> Fmt.pf ppf "%a" Fmt.(styled `Red string) "✗"
  | `Warning -> Fmt.pf ppf "%a" Fmt.(styled `Yellow string) "⚠"
  | `Info -> Fmt.pf ppf "%a" Fmt.(styled `Cyan string) "ℹ"
  | `Pending -> Fmt.pf ppf "%a" Fmt.(styled `Blue string) "○"
```

### Progress bars

Use the `progress` library for long operations:

```ocaml
open Progress

(* Simple progress bar *)
let with_progress ~total f =
  let bar =
    Line.(list [
      spinner ();
      bar ~style:`UTF8 ~width:(`Fixed 40) total;
      count_to total;
      elapsed ();
    ])
  in
  Progress.with_reporter bar f

(* Example usage *)
let process_files files =
  let total = List.length files in
  with_progress ~total (fun report ->
    List.iteri (fun i file ->
      process_file file;
      report i
    ) files)
```

Use a spinner when the length is unknown:

```ocaml
let with_spinner ~message f =
  let line = Line.(list [spinner (); const message]) in
  Progress.with_reporter line (fun _report -> f ())
```

### Tables

Align the columns of tabular data:

```ocaml
(* Simple table with Fmt *)
let pp_table ppf rows =
  let widths = compute_column_widths rows in
  List.iter (fun row ->
    List.iteri (fun i cell ->
      let width = List.nth widths i in
      Fmt.pf ppf "%-*s  " width cell
    ) row;
    Fmt.pf ppf "@."
  ) rows

(* With header styling *)
let pp_table_with_header ppf ~headers rows =
  (* Header row in bold *)
  List.iter (fun h -> Fmt.pf ppf "%a  " bold h) headers;
  Fmt.pf ppf "@.";
  (* Separator *)
  List.iter (fun h -> Fmt.pf ppf "%s  " (String.make (String.length h) '─')) headers;
  Fmt.pf ppf "@.";
  (* Data rows *)
  List.iter (fun row ->
    List.iter (fun cell -> Fmt.pf ppf "%s  " cell) row;
    Fmt.pf ppf "@."
  ) rows
```

### Error output

An error stands out and says what to do:

```ocaml
let pp_error ppf ~context ~message ~hint =
  Fmt.pf ppf "@[<v>%a %a@,%a@,%a %a@]@."
    Fmt.(styled `Red string) "error:"
    Fmt.(styled `Bold string) message
    dimmed (Printf.sprintf "  in %s" context)
    Fmt.(styled `Cyan string) "hint:"
    Fmt.string hint

(* Example output:
   error: Invalid port number '70000'
     in --port argument
   hint: Port must be between 0 and 65535
*)
```

### Summary output

A command that processes many items ends with a summary:

```ocaml
let pp_summary ppf ~processed ~succeeded ~failed ~skipped =
  Fmt.pf ppf "@.%a@."
    Fmt.(styled `Bold string) "Summary:";
  Fmt.pf ppf "  %a %d processed@."
    (Fmt.styled `Cyan string) "•" processed;
  if succeeded > 0 then
    Fmt.pf ppf "  %a %d succeeded@."
      (Fmt.styled `Green string) "✓" succeeded;
  if failed > 0 then
    Fmt.pf ppf "  %a %d failed@."
      (Fmt.styled `Red string) "✗" failed;
  if skipped > 0 then
    Fmt.pf ppf "  %a %d skipped@."
      (Fmt.styled `Yellow string) "○" skipped

(* Example output:
   Summary:
     • 42 processed
     ✓ 40 succeeded
     ✗ 2 failed
*)
```

### TTY detection

Always check that stdout is a terminal before using colours or progress bars:

```ocaml
let setup_formatter () =
  let style_renderer =
    if Unix.isatty Unix.stdout then `Ansi_tty else `None
  in
  Fmt.set_style_renderer Fmt.stdout style_renderer

(* Or use Fmt_cli for cmdliner integration *)
let setup_term =
  Term.(const Fmt_tty.setup_std_outputs $ Fmt_cli.style_renderer ())
```

### Verbosity

Use Logs for verbosity levels:

```ocaml
(* In main.ml *)
let setup_log style_renderer level =
  Fmt_tty.setup_std_outputs ?style_renderer ();
  Logs.set_level level;
  Logs.set_reporter (Logs_fmt.reporter ())

let setup_log_term =
  Term.(const setup_log $ Fmt_cli.style_renderer () $ Logs_cli.level ())

(* In code, use appropriate log levels *)
Logs.debug (fun m -> m "Processing file %s" path);
Logs.info (fun m -> m "Converted %d records" count);
Logs.warn (fun m -> m "Deprecated format, consider upgrading");
Logs.err (fun m -> m "Failed to parse: %s" reason);
```

### Complete example

```ocaml
open Cmdliner

(* Styled output helpers *)
let success fmt = Fmt.pf Fmt.stdout ("%a " ^^ fmt ^^ "@.")
  Fmt.(styled `Green string) "✓"
let error fmt = Fmt.pf Fmt.stderr ("%a " ^^ fmt ^^ "@.")
  Fmt.(styled `Red string) "✗"
let info fmt = Fmt.pf Fmt.stdout ("%a " ^^ fmt ^^ "@.")
  Fmt.(styled `Cyan string) "ℹ"

(* Command implementation *)
let convert ~input ~output ~format =
  info "Converting %a to %s format"
    Fmt.(styled `Bold string) input
    format;
  match do_convert input output format with
  | Ok bytes ->
      success "Wrote %d bytes to %a" bytes
        Fmt.(styled `Cyan string) output;
      `Ok ()
  | Error msg ->
      error "Conversion failed: %s" msg;
      `Error (false, msg)

(* Term with proper setup *)
let term =
  let open Term in
  const convert
  $ input_arg
  $ output_arg
  $ format_arg

let cmd =
  let info = Cmd.info "convert"
    ~doc:"Convert between formats"
    ~man:[`S "EXAMPLES"; `P "$(iname) input.json -o output.cbor"]
  in
  Cmd.v info Term.(ret (const setup $ setup_log_term $ term))
```

### Checklist for a new CLI

- [ ] Supports `--output=json` for machine-readable output
- [ ] Uses semantic colours (green=success, red=error, etc.)
- [ ] Progress bars for operations > 1 second
- [ ] Clear error messages with hints
- [ ] Summary output for batch operations
- [ ] TTY detection (no colours when piped)
- [ ] Verbosity via `-v` / `--verbosity` (Logs_cli)
- [ ] Consistent with project conventions
