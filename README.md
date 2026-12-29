# blood-pulse

A tiny log/metrics collector (mini observability agent) written 100% in
[Blood](https://github.com/anomalyco/blood) — collector, CLI, JSON
formatter, and tests are all `.blood` files. No Python, Bash, Rust, or C glue.

It reads RAM from `/proc/meminfo`, load averages from `/proc/loadavg`, and
temperature from `/sys/class/thermal/thermal_zone0/temp`, then prints one
line of JSON (or Waybar JSON). Status is `warn` when RAM use exceeds 85%
or temperature exceeds 85 °C.

```console
$ blood-pulse
{"mem":{"total_kb":16384000,"available_kb":8192000,"used_pct":50},"load":{"one_min":1.3,"five_min":0.5,"fifteen_min":0.3},"thermal":{"temp_c":54},"status":"ok"}

$ blood-pulse --format waybar
{"text":"RAM 50% | 54°C","tooltip":"RAM 50% (8192000/16384000 kB free) | Load 1.3 0.5 0.3 | Temp 54C | Status: ok","class":"normal"}
```

## Features

- Nested JSON schema `{"mem":...,"load":...,"thermal":...,"status":...}`;
  RAM % and temperature are whole numbers, loads one decimal place,
  sanitized before encoding — never `NaN`, `Infinity`, or `null`.
- CLI via `@derive(cli.Command)`: `--help`, `--format=jsonl` style, and
  usage errors (exit 2) come from the derive.
- JSON via `@derive(std.Json)` + `std.json.encode`.
- Hardened collectors: bounded 1 MiB regular-file reads (a pathological
  path like `/dev/zero` cannot hang it), tab/CRLF tolerant parsing,
  negative/overflow/`inf`/`nan` inputs fall back to safe zeros.
  Missing files and malformed content never panic.

## Why Blood: effect boundaries the compiler enforces

- `src/metrics.blood` — pure data and threshold logic. No `needs`.
- `src/collectors.blood` — the only module that touches the filesystem.
  Every reader declares `needs { std.sys.Fs }` and nothing else, so the
  compiler guarantees collectors cannot open sockets, spawn processes, or
  read the environment. Parsers are pure functions.
- `src/formatters.blood` — pure serializers. No `needs`.
- `src/main.blood` — CLI entrypoint (`@derive(cli.Command)` Args).
- `package.blood` — pins `toolchain: "0.0.26"` and limits host access
  with `caps: [.Fs, .Env, .Stdio]`.
- `tests/pulse_test.blood` — deterministic tests that swap the real
  filesystem for `provide { std.sys.MemFs }`, so collector tests run
  against in-memory `/proc` fixtures, plus a seeded property test.

## Build and test

Requires Blood 0.0.26 (see `toolchain` in `package.blood`) and Clang 16+.

```sh
blood check
blood lint
blood test
blood build --release -o blood-pulse
./blood-pulse --help
```

## Options

```text
--format <FORMAT>       Output format: jsonl or waybar [default: jsonl]
--mem-path <MEM_PATH>   Path to /proc/meminfo [default: /proc/meminfo]
--load-path <LOAD_PATH> Path to /proc/loadavg [default: /proc/loadavg]
--temp-path <TEMP_PATH> Path to thermal_zone temp
                        [default: /sys/class/thermal/thermal_zone0/temp]
-h, --help              Print help
```

Unknown arguments, missing values, and unknown formats exit with status 2.

## Waybar

```json
"custom/pulse": {
    "exec": "/path/to/blood-pulse --format waybar",
    "return-type": "json",
    "interval": 5,
    "format": "{}"
}
```

Style the warning state in `style.css`:

```css
#custom-pulse.warning { color: #f38ba8; }
```

## Bug check

See `BUG-CHECK.md` for the deep edge-case/fuzz/compiler-behavior audit.
No confirmed new Blood bugs were found; the one upstream issue reproduced
is already filed upstream (details in `BUG-CHECK.md`).

## License

MIT — see `LICENSE`.
