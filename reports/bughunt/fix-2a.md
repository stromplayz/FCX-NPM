# 2a fix log

Scope: src/index.mjs, src/version.mjs, src/out.mjs, src/help.mjs, cli/package.json, cli/README.md.
All fixes verified from source with `FCX_HOME=/tmp/fcx-fix-2a` after the final tree state (see Coordinator notes 1 about a transient cross-agent breakage during verification).

## Bugs

### 1a-B2: FIXED — parseArgs no longer lets a valued flag swallow the next flag
- src/out.mjs:64-75 (`isFlagLike` + `NEGATIVE_NUMBER_RE`), out.mjs:114-121 and 133-140 (both valued-flag branches).
- A valued flag whose next token is flag-looking (dash-prefixed, len > 1, not a plain negative number) now throws `Option --X needs a value.` Callers that genuinely want flag-looking values can pass `opts.flagValues` (backward-compatible third parameter).
- Verified: `install FCX-NX338Z --dir --json` → `fcx: Option --dir needs a value.` exit 1 (was: wrote files to `--json`); `serve --port --json` → `fcx: Option --port needs a value.` exit 1; `serve --port -1` still delivers `-1` to serve's own validator → `Invalid port "-1" — use 1-65535.` (the clearer downstream message the report asked to keep).

### 1a-B4: FIXED — `fcx help <typo>` now exits 1
- src/index.mjs:128-134. A set-but-unresolved help target writes `fcx: no help topic for "<target>"` to stderr, prints TOP_HELP on stdout, and sets exit 1 — mirroring the unknown-command block. Bare `fcx help` and `fcx help version` unchanged.
- Verified: `help setuo` → exit 1, 32 bytes on stderr (`fcx: no help topic for "setuo"`), TOP_HELP on stdout; `fcx help` → exit 0, nothing on stderr.

### 1a-B5: FIXED (docs side) — HELP_STATUS documents the full exit-code contract
- src/help.mjs HELP_STATUS: now reads "Exit code 1 when the device was revoked by the owner, or when the registry has no record of the device (for example a re-imaged machine or a licence that was reassigned)." Matches status.mjs:84 (`revoked || unknown` → exit 1). Verified: `fcx help status` shows the sentence. The alternative (stop exiting 1 for `unknown`) is a status.mjs change — not owned here; see Coordinator notes 5.

### 1a-B6 / 1j-B4: FIXED — functional flags documented
- src/help.mjs HELP_UNINSTALL: usage line is now `fcx uninstall <id-or-code> [--yes]` plus an options row `--yes  Remove without the confirmation prompt (for scripts)` (matches uninstall.mjs:110). HELP_INSTALL: added `--list  Same as fcx install list` (matches install.mjs:251). README uninstall row mentions `--yes`.
- Verified: `fcx help uninstall` shows `--yes`; `fcx help install` shows `--list`; `fcx install --list` still runs (exit 0, "Nothing installed yet").

### 1a-B7: FIXED — shebang added
- src/index.mjs:1 is now `#!/usr/bin/env node` (verified with head). `node --check src/index.mjs` passes; package.json `bin` entries keep pointing at src/index.mjs, which now execs directly.

### 1j-B5 + 1j-I3: FIXED — out.mjs color gate is dynamic and matches ui/ansi.mjs policy
- src/out.mjs:1-16. Replaced the import-time `useColor` constant with `colorEnabled()`, evaluated per `paint()` call: `FCX_FORCE_COLOR` → on (beats NO_COLOR, same as ansi.mjs supportsColor), `NO_COLOR` → off, `TERM=dumb` (case-insensitive) → off, else stdout isTTY. ui/ansi.mjs untouched (owned by 2-i).
- Verified with an in-process matrix (booleans, since the harness strips escapes): TERM=dumb+TTY → no ESC; TERM=DUMB+TTY → no ESC; TERM=xterm+TTY → ESC; NO_COLOR+TTY → no ESC; piped → no ESC; piped+FORCE → ESC; FORCE+NO_COLOR → ESC (FORCE wins, identical to ansi.mjs); runtime env toggles between calls are honored. End-to-end: `FCX_FORCE_COLOR=1 fcx vitals --offline | od -c` shows ESC bytes, plain piped run shows none.

### 1j-B9: FIXED — help text about `q` now matches the menu
- src/help.mjs HELP_MENU: "esc steps back one level; away from the top level q (and ctrl+c) do the same, and quit there." — matches ui/menu.mjs:65-77 (q/ctrl+c quit at root, behave like esc in submenus). HELP_MARKETPLACE checked and left as-is: marketplace's own loop (marketplace.mjs:357,429) really does quit on q from every level, so its "esc steps back one level, q quits" is accurate. README console art footer updated to the real default footer (`esc back · q quit`), box width preserved (all art lines still 58 chars).

### 1a-B1: SKIPPED — commands/menu.mjs --help is owned by 2-g per assignment. (Observation: 2-g's fix has already landed; `fcx menu --help` now prints the help page.)

### 1a-B3: SKIPPED — the `flags.port` presence test belongs in serve.mjs/open.mjs (2-g). parseArgs itself is not wrong for `--port=`: storing `""` for an explicit `--flag=` is correct parser behavior; only the falsy-truthiness consumers need the fix. Not touched; recorded for 2-g.

## Improvements

### 1a-I1: APPLIED (capability) — parseArgs accepts opt-in strict known flags
- src/out.mjs:89-95,107-108,112-113,131-132: `parseArgs(argv, valuedFlags, opts)` with `opts.strict` + `opts.knownFlags` throws `Unknown option --jsno — run fcx <cmd> --help.` (FcxError) on unrecognized long/short flags, including the `--flag=value` form. Default behavior unchanged (no caller passes opts yet).
- Verified by unit probe: strict rejects `--jsno`, accepts known flags; unknown flags stay booleans without opts. Per-command adoption is a follow-up for the command owners (see Coordinator notes 2).

### 1a-I2: APPLIED (parser side) — negative numbers are values, not flags
- src/out.mjs:126-130: a short argument matching `^-(\d+\.?\d*|\.\d+)$` is pushed as a positional instead of becoming a boolean flag.
- Verified: `fcx config set keepalive.intervalMinutes -5` no longer says "Provide a key and a value." — the value reaches config, which clamps it into its 5..1440 range (`OK keepalive.intervalMinutes = 5`). The hint-text addition in config.mjs belongs to that file's owner.

### 1a-I3: SKIPPED — unifying the three "needs a terminal" treatments (menu exit 0 vs marketplace exit 1 vs install usage) requires editing menu.mjs/marketplace.mjs/install.mjs, none owned here. No policy line was written into help/README because there is no single policy to document yet. Coordinator notes 4.

### 1a-I4: SKIPPED — uninstall.mjs/workbench.mjs stream routing not owned here. Coordinator notes 4.

### 1a-I5: APPLIED (help.mjs side) — HELP_SETUP now describes `--yes` accurately
- src/help.mjs HELP_SETUP options row: `--yes  Headless: print the manual steps and exit` — matching the actual headless path (setup.mjs:480-482, runHeadless/printManualSteps) and SETUP_USAGE's wording. Deleting SETUP_USAGE and printing COMMAND_HELP.setup is setup.mjs work (2-b) — Coordinator notes 7.

### 1a-I6: APPLIED (help.mjs side) — stale comments corrected
- src/help.mjs:1-7 header now states the truth: alias keys (doctor, activate) exist so `fcx help <alias>` resolves; the router maps aliases before any module runs, so no alias module prints help. Inline comments at the `activate:`/`doctor:` keys updated the same way. Deleting the dead doctor.mjs/activate.mjs modules is not owned here — Coordinator notes 4.

### 1a-I7: APPLIED — README/TOP_HELP accuracy sync
- Item 1: README `fcx open` alias is now `qlp` (index.mjs:68 ALIASES). Item 2: README env table gained `FCX_REGISTRY_PAGES` ("Public registry pages base URL", matching registry.mjs:22-27) and `FCX_FORCE_COLOR`. Item 3: TOP_HELP Files list now leads with `~/.focuscasex/activation.json` (device licence, mode 0600) and `~/.focuscasex/device.uuid`. Item 5: TOP_HELP version row is now `--version, -v, -V, version` (all four forms implemented at index.mjs). Item 4 (art shows v3.0.0 vs `fcx --version` = 3.3.1): version string — left untouched per constraint; recorded here and in Coordinator notes 6. The "generate Files/Env from code constants" idea was skipped: it would couple help.mjs to core modules for marginal value; the static lists are now accurate.
- Verified: `fcx help` contains activation.json, device.uuid, FCX_FORCE_COLOR and the extended version row; README tables/art render correctly (art box width re-measured: consistent).

### 1a-I9: APPLIED — empty first argument is no longer "bare fcx"
- src/index.mjs:90: gate is `first === undefined` (was `!first`), with a comment noting `fcx ""` falls through. Empty string now reaches the unknown-command path.
- Verified: `fcx ""` → `fcx: unknown command ""` on stderr, exit 1; bare `fcx` piped still prints TOP_HELP, exit 0.

### 1j-I3: APPLIED — see 1j-B5 above (TERM=dumb honored in the same gate).

## Coordinator notes

1. **Transient cross-agent breakage observed while verifying.** Mid-session, `core/config.mjs` stopped exporting `setNested` while `commands/alive.mjs:11` and `commands/config.mjs:16` import it from `core/index.mjs` — every `fcx` invocation crashed with a SyntaxError for a few minutes. It recovered when the parallel edit landed; the full battery was re-run clean afterward. Whoever owns core/config.mjs must keep `setNested` exported (or update both importers in the same change).
2. **parseArgs strict adoption (1a-I1).** Command modules can opt in with `parseArgs(argv, valuedFlags, { strict: true, knownFlags: [...] })` — signature is fully backward compatible. Recommend adopting per command in each owner's pass.
3. **1a-B3 remainder for 2-g:** in serve.mjs:100-103 and open.mjs:252-256 use `if (flags.port !== undefined)` (presence, not truthiness) so `--port=` errors as `Invalid port ""`. parseArgs intentionally still stores `""`.
4. **Still with command owners:** 1a-I3 (one terminal-policy for menu/marketplace/install — once picked, add a line to TOP_HELP/README), 1a-I4 (route usage help to stderr for usage failures), 1a-I6 (delete dead doctor.mjs / activate.mjs run paths), 1a-I8 (vitals double version line, vitals.mjs:243-244).
5. **status.mjs (1a-B5):** I documented the code's actual behavior. If the status owner instead stops exiting 1 for `registry === "unknown"`, revert the HELP_STATUS sentence to the revoked-only wording in the same change.
6. **README art version:** the console art shows `v3.0.0` while the CLI reports 3.3.1 — left as-is per the version-string constraint; worth refreshing when the coordinator bumps the version at release.
7. **setup.mjs (2-b):** `fcx setup --help` still prints the local SETUP_USAGE (setup.mjs:36-47,476-478). HELP_SETUP in help.mjs is now the accurate text; print `COMMAND_HELP.setup` there and drop SETUP_USAGE to keep one source of truth.
