# Built-in reference

Every builtin function and command of TinyFugue, plus the macros that tf's
standard library (`lib/tf/stdlib.tf`) defines, grouped by what you use them for.
Each entry says what the item is for, its syntax, a verified example, gotchas,
and points at [Status](Reference-Status) for what this build of the engine supports.

Status is **generated from the code** (`go run ./cmd/gtfdoc > docs/reference/Status.md`),
so it stays correct as features land; the per-entry prose describes what the
command does in tf and does not claim support either way.

## Functions

| Page | Contents |
|---|---|
| [Functions-Strings](Reference-Functions-Strings) | strlen, substr, strcat, strstr, strchr, strrchr, strcmp, strncmp, strrep, replace, pad, tolower, toupper, ascii, char |
| [Functions-Math](Reference-Functions-Math) | abs, sqrt, pow, exp, ln, log10, trig, mod, trunc, rand |
| [Functions-Time](Reference-Functions-Time) | time, ftime, mktime, cputime, idle, sidle |
| [Functions-Regex-and-Eval](Reference-Functions-Regex-and-Eval) | regmatch, eval, test, getopts, substitute |
| [Functions-Files-and-Streams](Reference-Functions-Files-and-Streams) | tfopen, tfclose, tfread, tfreadable, tfwrite, tfflush, fwrite, filename |
| [Functions-World-and-Connection](Reference-Functions-World-and-Connection) | fg_world, is_connected, is_open, world_info, addworld, nactive |
| [Functions-Terminal-and-Input](Reference-Functions-Terminal-and-Input) | kb* functions, keycode, columns, lines, status_fields, status_width, moresize |
| [Functions-Attributes](Reference-Functions-Attributes) | decode_attr, encode_attr, decode_ansi, encode_ansi, strip_attr, strcmpattr |
| [Functions-Protocol](Reference-Functions-Protocol) | gmcp, msdp, atcp, option102 |
| [Functions-Misc](Reference-Functions-Misc) | everything else |

## Commands

| Page | Contents |
|---|---|
| [Commands-Macros-and-Variables](Reference-Commands-Macros-and-Variables) | /def, /undef, /list, /set, /let, /export, /trigger, /hook, /bind ... |
| [Commands-Control](Reference-Commands-Control) | /if, /while, /for, /eval, /return, /result, /break, /exit, /test, /shift ... |
| [Commands-Output-and-Input](Reference-Commands-Output-and-Input) | /echo, /send, /input, /beep, /localecho ... |
| [Commands-Files](Reference-Commands-Files) | /load, /require, /save, /log, /lcd, /sh ... |
| [Commands-Worlds-and-Connections](Reference-Commands-Worlds-and-Connections) | /connect, /dc, /fg, /listworlds, /addworld ... |
| [Commands-History-and-Display](Reference-Commands-History-and-Display) | /recall, /recordline, /histsize, /limit, /more, /status_add ... |
| [Commands-Processes](Reference-Commands-Processes) | /repeat, /quote, /ps, /kill, /at |
| [Commands-System](Reference-Commands-System) | /restrict, /suspend, /quit, /watchdog, /features, /help, /version ... |

## Other pages

- [Status](Reference-Status): generated table of every builtin and what this build supports.
- [FINDINGS](Reference-Known-Differences): known differences from real tf (open bugs and deliberate differences).

## Entry conventions

- `s`, `i`, `r`, `n`, `f` in a signature mean string, integer, real, any number, flag (0/"off" or 1/"on").
- **Library** marks a macro defined by tf's own standard library rather than a C builtin;
  it is available when the library is loaded.
- Examples are a `tf` block followed by an `output` block holding exactly what the lines echo.
  `scripts/doccheck.py` runs them: `go build -o /tmp/gtfrun ./cmd/gtfrun && python3 scripts/doccheck.py --lib $TF_LIB docs/reference`.
  Examples tagged `tf-noverify` are not run (for builtins that are not yet supported).
- Where the engine deliberately matches an oddity of real tf, the entry says so under **Gotchas**.
