# cli

Command-line argument parsing for HTPL programs.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install cli
htpl pm install cli@0.1.1
```

## Usage

```html
<import src="gadgets/cli/gadget.htpl" />
```

## API

- `parse_args(args, spec) -> object`
- `help_text(spec, prog) -> string`

## Demo

`argv-demo.htpl` exercises the gadget against the real `argv()` builtin.
Run it from this folder:

```sh
htpl run argv-demo.htpl --name Asha --count 3 --verbose pos1
```

Expected output (one JSON line):

```json
{"values": {"name": "Asha", "count": 3, "verbose": true}, "positional": ["pos1"], "error": null}
```

## Notes from the source

cli - command-line argument parsing (HTPL v1.0 Phase 12).
      Self-contained: builtins only, no <import>.

      ARGV: the language has an argv() builtin - the command-line
      arguments after the script filename (htpl run app.htpl
      --name Asha → argv() == ["--name", "Asha"]; --port N is
      consumed by the CLI and never appears in argv(); argv() is
      [] in eval/REPL/WASM). The one-line form is
      parse_args(argv(), spec) - see argv-demo.htpl in this
      folder, which does exactly that and prints the result.
      parse_args itself still takes an EXPLICIT args array, so it
      is also testable offline with a literal array.

      Public API:
      - parse_args(args, spec) -> object {values, positional, error}
          spec is an object keyed by value name; each entry is an
          object {"flag": "--name", "short": "-n",
          "type": "string"|"int"|"bool", "default": ..., "required": true}.
          "flag" defaults to "--" + the key when omitted; "short" and
          "default" are optional; "type" defaults to "string".
          Returns values (one key per spec entry, in spec order:
          parsed value, else the default, else null), positional (the
          non-flag arguments, in order) and error (null on success, or
          a message string on bad input - never throws). A flag given
          twice keeps its LAST value. "--" ends flag parsing: everything
          after it is positional. A lone "-" is positional.
          Long flags: --flag value, --flag=value. Short flags: -n value,
          -n=value. Bool flags: --verbose sets true; --no-verbose sets
          false; --verbose=true/false/1/0/yes/no/on/off also work. A
          value that starts with "-" is treated as a missing value,
          except a negative integer for an "int" flag. Attached short
          values (-nAsha) are NOT supported. A spec flag literally
          named --no-x is unreachable: the --no- negation wins.
      - help_text(spec, prog) -> string
          "Usage: <prog> [options]" plus one line per spec entry:
          "  --name, -n <string> (default: \"anon\") (required)".
          Bool flags show no <type>; entries without a default show
          none; entries without "short" show no short form.

      Ownership note (SPEC §16): strings/arrays/objects are Move
      types, so this file never passes a bare string/array/object
      variable to a user function and never re-uses one after a bare
      initialisation - temporaries are re-assigned from computed
      values only. Values are assembled as JSON text and parsed once
      at the end (there is no builtin that sets an object key by a
      computed name), so the returned keys are always in spec order.

## License

MITNC-1.0. See [LICENSE](LICENSE).
