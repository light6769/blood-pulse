# blood-pulse

**Zero-overhead Linux telemetry in [Blood](https://github.com/anomalyco/blood) — RAM, load, and temperature as nested JSON or Waybar output, with compiler-enforced effect boundaries.**

`blood-pulse` is a tiny log/metrics collector (a mini observability agent) written 100% in Blood: the collectors, CLI parser, JSON formatters, and tests are all `.blood` files. There is no Python, Bash, Rust, or C glue code.

It reads RAM from `/proc/meminfo`, load averages from `/proc/loadavg`, and temperature from `/sys/class/thermal/thermal_zone0/temp`, then prints a single line of JSON. Status becomes `warn` when RAM use exceeds 85% or temperature exceeds 85 °C.

## Output

```console
$ blood-pulse
{"mem":{"total_kb":16384000,"available_kb":8192000,"used_pct":50},"load":{"one_min":1.3,"five_min":0.5,"fifteen_min":0.3},"thermal":{"temp_c":54},"status":"ok"}

$ blood-pulse --format waybar
{"text":"RAM 50% | 54°C","tooltip":"RAM 50% (8192000/16384000 kB free) | Load 1.3 0.5 0.3 | Temp 54C | Status: ok","class":"normal"}
```

## Features

- **Nested, stable JSON schema** — `{"mem": {...}, "load": {...}, "thermal": {...}, "status": "..."}`. RAM percentage and temperature are whole numbers; load averages are rounded to one decimal place.
- **Waybar-ready** — `--format waybar` emits `text`, `tooltip`, and `class` (`normal` / `warning`) for a custom Waybar module.
- **Compiler-enforced effect boundaries** — collectors declare `needs { std.sys.Fs }` and nothing else; metrics and formatters are pure. The compiler guarantees collectors cannot open sockets, spawn processes, or read the environment. Note: Blood's `.Fs` capability is all-or-nothing (read/write, any path) — there is no compiler-enforced read-only mode or `/proc` allowlist. Read-only behaviour is by construction: the only filesystem call used is `read_regular_bounded`. OS-level confinement would need Landlock/seccomp.
- **Hardened parsing** — bounded 1 MiB regular-file reads (a pathological path such as `/dev/zero` cannot hang it), tab/CRLF-tolerant parsing, and safe zero fallbacks for missing files, malformed content, negative/overflow values, and `inf`/`nan` inputs. It never panics on bad input.
- **Always-valid JSON** — floats are sanitized and rounded before encoding, so output never contains `NaN`, `Infinity`, or `null`.
- **Derived CLI and JSON** — `@derive(cli.Command)` for argument parsing and `@derive(std.Json)` + `std.json.encode` for serialization, with host access limited by `caps: [.Fs, .Env, .Stdio]` in `package.blood`.

## Architecture

| File | Role | Effects |
| --- | --- | --- |
| `src/metrics.blood` | Data types (`MemMetrics`, `LoadMetrics`, `ThermalMetrics`, `SystemSnapshot`) and threshold logic (`ok` / `warn`) | Pure — no `needs` |
| `src/collectors.blood` | Reads and parses `/proc/meminfo`, `/proc/loadavg`, and the thermal sysfs file; parsers are pure functions | `needs { std.sys.Fs }` only |
| `src/formatters.blood` | Nested JSONL and Waybar serializers | Pure — no `needs` |
| `src/main.blood` | CLI entrypoint (`@derive(cli.Command)` args, format validation, exit codes) | `Fs`, `Stdio`, `Env` |
| `tests/pulse_test.blood` | Deterministic tests using `provide { std.sys.MemFs }` in-memory fixtures, edge cases, and a seeded property test | Test-only |
| `package.blood` | Pins `toolchain: "0.0.26"` and limits host access with `caps` | — |

## Requirements

- Blood 0.0.26 (pinned in `package.blood`)
- Clang 16+
- Linux (`/proc` and `/sys` are the data sources)

Install Blood from [blood-lang.org](https://blood-lang.org), then:

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Build and run

```sh
git clone https://github.com/light6769/blood-pulse.git
cd blood-pulse
blood build --release -o blood-pulse
./blood-pulse
./blood-pulse --format waybar
./blood-pulse --help
```

## Configuration

```text
--format <FORMAT>       Output format: jsonl or waybar [default: jsonl]
--mem-path <MEM_PATH>   Path to /proc/meminfo [default: /proc/meminfo]
--load-path <LOAD_PATH> Path to /proc/loadavg [default: /proc/loadavg]
--temp-path <TEMP_PATH> Path to thermal_zone temp
                        [default: /sys/class/thermal/thermal_zone0/temp]
-h, --help              Print help
```

Unknown arguments, missing values, and unknown formats exit with status 2. Custom paths make it easy to test against fixtures or alternative thermal zones:

```sh
./blood-pulse --temp-path /sys/class/thermal/thermal_zone1/temp
```

## Waybar

Add a custom module to your Waybar config:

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

## Testing

```sh
blood check
blood lint
blood test
blood test --release
blood test --guard
```

Tests cover MemFs fixtures for all three collectors, missing/corrupted files, tab-separated load averages, negative and overflowing meminfo values, `inf`/`nan` loads, threshold boundaries (85% / 85 °C), nested JSON and Waybar shape, non-finite sanitization, CLI defaults/overrides/rejections, and a seeded property test asserting parsers never panic on generated garbage.

See `BUG-CHECK.md` for the deep edge-case, fuzz, and compiler-behavior audit performed during development.

## Design decisions

- **Integer percentage and temperature** — whole numbers keep JSON types stable and match Waybar display precision; sub-degree/sub-percent precision is noise for a status indicator.
- **Nested JSON** — grouping by source (`mem` / `load` / `thermal`) mirrors the collector architecture and leaves room to add fields without flattening collisions.
- **Bounded reads over `read_text`** — `/proc` and `/sys` files are a few KiB; capping reads at 1 MiB and requiring regular files removes a hang/DoS class entirely.
- **Fallbacks, not failures** — a metrics collector should degrade to zeros and keep reporting rather than crash a status bar.
- **Effects as documentation** — `needs` signatures show exactly which host services each module may use; filesystem read-only behaviour is by construction (only `read_regular_bounded` is called), not compiler-enforced.

## Limitations

- Linux only; thermal zone path and availability vary by hardware (missing sensor reports `0`).
- Single snapshot per run — scheduling/interval is left to Waybar, cron, or your init system.
- Filesystem access is read-only by construction, not OS-confined; for hard confinement run it under Landlock/seccomp or a systemd sandbox.
- Blood is pre-alpha; the pinned toolchain (`0.0.26`) may need updating as the language evolves.

## License

MIT — see [LICENSE](LICENSE).
