# Deep bug check — blood-pulse on Blood 0.0.26

Environment: `blood 0.0.26 (#9278c48e, store vintage #33f2e756)`,
Linux x86_64, Ubuntu clang 23.1.8. Installed with the official installer
(script inspected first; SHA-256 verified by installer).

## Result summary

- **Confirmed new Blood bugs: none.** Everything suspicious traced back to
  either our code (fixed, below), documented behavior, or an already-filed
  upstream issue (duplicate, below). No issue drafts are ready to file
  because there is nothing new and confirmed to file.
- Our-code bugs found and fixed: 4 (below).
- Fuzz: 300 random malformed fixture runs (binary garbage, NUL, invalid
  UTF-8, unicode, quotes) — all exit 0 with valid JSON. Plus a seeded
  property test in the suite (`--seeds 0:64` passes).

## Our bugs found and fixed (development history)

Note: items below describe bugs in earlier iterations. Current code uses `round1` in `src/formatters.blood`; `fmt0` no longer exists.

1. **Negative zero formatting** — `fmt0(-0.4)` produced `"-0"`.
   Fixed: sign only when the rounded value is non-zero. Caught by test.
2. **Tab-separated loadavg** — parser split only on spaces, so
   `1.5\t2.5\t3.5` parsed as all zeros. Fixed: normalize tabs/newlines.
3. **Negative meminfo parsed as positive** — `MemTotal: -1000 kB` gave
   1000 (digit scanner skipped `-`). Fixed: leading `-` is malformed → 0.
4. **Unbounded file read hang** — `--mem-path /dev/zero` (or
   `/dev/urandom`) hung forever in `Fs.read_text`. Fixed: collectors use
   `Fs.read_regular_bounded(path, 1 MiB)`; works on `/proc`, rejects
   device files to the zero fallback, verified under `timeout`.

## Edge cases verified (all exit 0, valid JSON, safe fallbacks)

Empty files; no trailing newline; CRLF; duplicate keys (last wins);
available > total (0%); huge/overflow numbers (→0); decimal meminfo
(truncates); unicode/emoji content; load `inf`/`nan`/`1e999`/negative
(→0); extra load fields ignored; temp 0/negative (−5.0 kept)/huge (→0)/
`+54000`/surrounding spaces/`54.0` (→0); non-UTF-8 file (whole-file
fallback); missing colon; lowercase keys (→0, kernel keys are exact);
leading zeros; directory as path; missing files; 5 MB meminfo (0.01 s);
100k-char path argument; `/dev/stdin` as mem path.

CLI: unknown arg / missing value / bad format / `--format=jsonl` /
positional / `--` all exit 2 with usage on stderr; `--help`/`-h` exit 0;
repeated `--format` last wins; `--help --bogus` exits 2 (error wins).

## Compiler / language behavior probed (scratch packages in /tmp)

- **Effect boundary enforced**: a pure fn (or one with only
  `needs { std.sys.Stdio }`) calling `Fs.read_text` is rejected with
  `service_wiring` and a clear hint. The effect-boundary claim is real for Net/Process/Env; `.Fs` itself is all-or-nothing read/write with no read-only or path allowlist, so read-only behaviour is by construction only.
- **Determinism**: two `--release` builds byte-identical (same SHA-256).
- **Test cache**: changing an assertion to a wrong value is caught on
  rerun (cache invalidates; 10 cached / 4 re-executed). No stale pass.
- **Traps are clean**: integer overflow, division by zero, UTF-8 slice
  boundary, and index out of bounds all trap with location + backtrace,
  exit 101. Slice trap includes a helpful hint.
- **Parsing corners sane**: `parse_f64` accepts `.5`, `5.`, `+1.5`,
  `inf`, `NaN`, `-inf`, `1e-999`→0; rejects spaces/underscores/hex.
  `parse_i64` accepts `+1`, `007`; rejects spaces/hex/underscores.
  Overflow boundaries exact (u64 max ok, max+1 fails; i64 min ok).
- **Conversions saturate**: `1e30.to_u64()` = u64 max, `(-1.5).to_u64()` = 0,
  `NaN.to_u64()` = 0, `inf.to_i64()` = i64 max. No traps.
- **`from_scalar`** of surrogate / >U+10FFFF / u32 max gives U+FFFD,
  as documented.
- **Float Show**: `0.1+0.2` → `0.30000000000000004`, `1/3` →
  `0.3333333333333333`, `1e20`, `NaN` — standard shortest-roundtrip.
- **MemFs isolation**: fresh `provide { std.sys.MemFs }` does not see a
  previous block's files. Nested write needs `make_dir_all` first
  (same as real Fs). `../`, absolute, directory, and empty paths all
  error to fallback.
- **JSON derive**: `@derive(std.Json)` encode escapes quotes, backslash,
  newline; keeps `°` as UTF-8.
- **Unicode strings**: byte `len()`, `chars()` count, `find` byte offset
  all correct on `"a°C🔥b"`.
- **Split/lines**: `"a,,b,".split(",")` = 4 parts, `"".split(",")` = 1,
  CRLF lines = 2, lone CR not a line break.
- **Guard mode**: `blood test --guard` 15/15 pass.
- **ASan build**: clear error (no libclang_rt.asan in this VM), not a
  compiler crash.

## Known upstream issue reproduced (duplicate — do not refile)

`blood test --engine vm` refuses the 4 MemFs tests with
"host effects require native execution" (10 pass, 4 refused). This is
already reported upstream (MemFs/VM refusal + misleading hint, filed
against 0.0.20/0.0.21; related #8116 for `scope_cancelled`). Reproduced
on 0.0.26, but filing again would be a duplicate. If contributing,
commenting "still reproduces on 0.0.26 with a real project" on the
existing issue is the right move — needs user approval first.

## Unconfirmed suspicions (not bugs on current evidence)

- `parse_f64("1e999")` returns `inf` rather than failing `Malformed`.
  Matches Rust/Python behavior; no doc says otherwise. Our `sane_load`
  guards it. Not filing.
- Non-UTF-8 meminfo discards the whole file instead of salvaging ASCII
  lines. Safe fallback by design (`read_text` fails `Malformed`);
  bounded-bytes + lossy decode could salvage, but that is our choice,
  not a Blood bug.
- Decimal meminfo truncates (`1000.9` → 1000). Kernel never emits this.

## Final gate

- Merged version (derive CLI/JSON + bounded collectors/guards):
  `blood check` ok, `blood lint` 0 findings, `blood test` 16/16
  (incl. tab/negative regression, non-finite sanitize, CLI derive
  defaults/rejection, seeded property 8 cases),
  `blood test --release` 16/16, `--guard` 16/16.
- Derive notes: `@derive(cli.Command)` gives `--help`/`-h` exit 0,
  unknown arg/missing value/positional exit 2, `--format=waybar` works.
  `std.json.encode` turns inf/nan into `null`, so formatters sanitize
  and round floats before encoding (stable types, never null).
- `blood build --release` ok; binary verified on real `/proc`, mock
  fixtures, both formats, JSON validated with `python3 -m json.tool`
  (verification only, outside the project).
