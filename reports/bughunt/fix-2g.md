# 2g fix log

Partition: src/commands/{serve,mcp,open,workbench,menu,config}.mjs (focuscasex 3.3.1).
All fixes verified against the repros from 1g.md / 1a.md / 1j.md with
`FCX_HOME=/tmp/fcx-fix-2g` and a local fixture marketplace (FCX_MARKET_URL=http://127.0.0.1:4711,
catalog with malformed/traversal/ambiguous workbench bundles). `node --check` passes on all six files.

## Bugs

### 1g-B1: FIXED — `workbench show` no longer crashes on bundle entries without name/id
- workbench.mjs:83 `nameFor` now ends its chain with `|| "(unnamed)"`, so an entry like `{}` renders
  instead of returning undefined.
- workbench.mjs:169-178 `printWorkbenchDetail` measures/slices `String(e.name || "(unnamed)")`; the
  header also guards `item.name || bundle.name || "(unnamed)"`.
- workbench.mjs:86 + 133 snippets/extensions/capsules/templates omit the install code (null) when the
  entry has no id/name, instead of hashing `"extension:undefined"` into a garbage FCX code.
- Verify: `workbench show workbench:crashy` (bundle has `"extensions":[{}]`, `"snippets":[{}]`) prints
  EXTENSIONS/SNIPPETS rows as `(unnamed)`, exit 0; install of the same bundle renders `-` rows, exit 0.

### 1g-B2: FIXED — config get/set reject prototype-chain keys
- config.mjs:39-56 new `checkConfigKey` refuses any dotted key containing `__proto__` / `constructor` /
  `prototype` with `"<part>" is not a config key — keys like that are refused.` (exit 1).
- config.mjs:58-70 `defaultValueAt` walks with `Object.hasOwn`, so inherited Object.prototype members
  never look like defaults; `get` additionally requires the key to be a declared default before it
  calls the (unowned) core `getNested`, closing the `part in cursor` leak from the command surface.
- Verify: `config get __proto__.toString` / `config set __proto__.toString 15` / `config get toString`
  / `config get constructor.prototype` all exit 1 with the clear message; config.json untouched.

### 1g-B3: FIXED — config set coerces to the declared type of the key
- config.mjs:72-97 `parseValue` replaced by `coerceValue(raw, fallback, key)`: boolean keys accept only
  true/false, number keys accept plain numbers, string keys keep the raw text; mismatches throw with an
  example hint instead of silently storing the wrong type.
- Verify: `config set appearance.accent 5` stores the string `"5"` (config.json quoted; the number-only
  regression that made `workspaceDir` self-disable can no longer happen); `config set setupDone maybe`
  and `config set keepalive.intervalMinutes abc` exit 1 with hints; `true` / `15` store correctly.

### 1g-B4: FIXED — Ctrl+C on the menu's "Host LAN mirror" no longer kills the console
- serve.mjs:221-246 `shutdown` mirrors open.mjs: `server.close()` + `closeAllConnections`, then
  `process.exit(0)` only when `!process.env.FCX_MENU`; in menu mode it removes its SIGINT/SIGTERM
  listeners and returns control (also fixes the stale-listener half of 1g-I3 for serve).
- serve.mjs:85-103 + 190-200 the old `server.on("error") -> process.exit(1)` was replaced with a
  rejecting `listen()` helper: EADDRINUSE now throws FcxError — standalone prints the same message and
  exits 1, menu mode surfaces the error card and the console keeps running.
- Verify: differential driver (`process.exit` instrumented) with FCX_MENU=1: SIGINT -> exitCalls=0,
  SIGINT listener count 2 -> 1, second SIGINT does not re-trigger shutdown. Standalone SIGINT: prints
  "Registry server stopped.", exit code 0. FCX_MENU serve on a busy port: caught
  "Port 4722 is already in use — try fcx serve --port 4723.", driver continues.

### 1g-B5: FIXED — malformed percent-encoding answers 400, not 502
- serve.mjs:153-162 and open.mjs:310-319: `decodeURIComponent` wrapped in try/catch answering
  `{"ok": false, "error": "Bad workbench id encoding"}` with HTTP 400; the 502 catch-all now only sees
  genuine upstream failures. Applied to both servers.
- Verify: `curl --path-as-is .../api/workbenches/%zz` -> HTTP 400 on serve:4720 and open:4730.

### 1g-B6: FIXED — one bad starter-page path can no longer leave a partial install dir
- workbench.mjs:255-296 new `bundleDest()` pre-flight: every starter-page, theme and referenced-file
  destination is resolved through safeJoin BEFORE `ensureDir(baseDir)` / any write; a traversal path
  aborts with `Refusing to write outside <dir>/pages — the bundle's starter page "../../evil.txt"
  escapes the install folder.` + hint "Nothing was written". Network failures on refs stay fail-soft
  (fetch still in try/catch); only the path validation moved up-front.
- Signature/return shape unchanged — install.mjs, marketplace.mjs, setup.mjs and core/pack.mjs callers
  keep working (verified with `fcx install workbench:good` and `fcx workbench install workbench:good`).
- Verify: bundle `pages: ["pages/hello.md", "../../evil.txt"]` -> exit 1, NO `/tmp/.../evilinst` dir,
  no `/tmp/evil.txt`, same for the default workspace location; control bundle installs cleanly
  (workbench.json + pages + theme + settings).

### 1a-B1 (cross-assigned): FIXED — `fcx menu --help` / `-h` print the menu help
- menu.mjs:262-294 `run(argv)` now parses argv first and prints COMMAND_HELP.menu for `--help`/`-h`
  before the terminal check (piped input included), instead of opening the console or refusing.
- 1j-B6 alignment for the menu command: no change needed — runHome restores the terminal in a finally
  block and index.mjs maps "Cancelled." to exit 0 (already the agreed policy).
- Verify: `menu --help </dev/null` and `menu -h` print "Usage: fcx menu", exit 0, console NOT started;
  plain piped `menu` still prints the terminal hint, exit 0.

### 1a-B3 (cross-assigned): FIXED — `--port=` and non-numeric ports are rejected
- serve.mjs:124-129 and open.mjs:264-270: presence check (`flags.port !== undefined`) instead of
  truthiness, so `--port=` (Number("") = 0) fails the range check with `Invalid port "" — use 1-65535.`
  instead of silently starting on the default port.
- Verify: `serve --port=` / `serve --port abc` / `open --port=` / `open --port abc` all exit 1 with the
  message; `serve --port 4720` starts normally.

### 1j-B6 (cross-assigned): FIXED for serve/open — interactive cancel is a clean exit 0
- Standalone SIGINT/SIGTERM: both servers print a stopped line and exit 0 (serve previously exited 0
  but via a 500 ms hard timer; now drain + 300 ms exit, no error path). Terminal restore is the
  caller's (neither command enters the alt screen; under the menu runPlain restores it). Menu-command
  and prompt sides live in other partitions (see 1j-B6 note above).
- Verify: `kill -INT` on both standalone servers -> exit code 0, "Registry server stopped." /
  "Local workspace stopped.".

## Improvements

### 1g-I2: APPLIED — ambiguous workbench names are no longer silently narrowed
- serve.mjs:105-116 + 163-171 and open.mjs:214-225 + 320-328: `findWorkbench` returns
  `{ item } | { matches } | null`; the handlers answer HTTP 300 with
  `{ ok:false, error: "Multiple workbenches match \"x\" — use an exact id or install code", matches:[ids] }`.
  Exact ids/codes/1-hit name matches behave exactly as before (client-compatible shapes preserved).
- Verify: `/api/workbenches/solo` (two "Solo *" fixtures) -> 300 with both ids; exact id -> 200.

### 1g-I3: APPLIED — stale SIGINT handler after the menu hand-back
- open.mjs:387-411: in FCX_MENU mode the shutdown now removes its SIGINT/SIGTERM listeners and resets
  `closing` before returning, so a later Ctrl+C belongs to the menu again. Same pattern in serve.mjs
  (see 1g-B4). Verified with listenerCount before/after in the drivers.

### 1g-I4: APPLIED — open's dashboard/status no longer frozen at start
- open.mjs:287-294: `readInstalled()` + `workspaceStatus()` recomputed per request (cheap local reads);
  catalog/list stay start-time snapshots.
- Verify: with `open` running, `fcx install workbench:good` bumped /health and /api/status
  "installed" from 0 to 1 without a restart.

### 1g-I5: APPLIED — `fcx mcp --json`
- mcp.mjs:80-97 `mcpJson()` (exported) emits `{ serverUrl, pairingUrl, agents:[8 names] }` from the
  same MCP_URL/PAIR_URL constants; `run` prints it for `--json`. Prose output byte-identical without
  the flag.
- Verify: `fcx mcp` unchanged; `fcx mcp --json` prints the JSON; `fcx mcp --help` unchanged.

### 1g-I6: APPLIED — `fcx menu` no longer ignores its arguments
- menu.mjs:277-284: positionals throw `Unknown menu argument "x".` + hint (exit 1); unknown flags
  (anything but help/h) throw `Unknown option --x — fcx menu takes no options.`.
- Verify: `menu bogus` and `menu --json` exit 1 with the messages; `menu` and `menu --help` unaffected.

### 1g-I1: PARTIAL — account email hidden from non-loopback requests; `--bind` not added
- open.mjs:227-233 `isLoopbackRequest` (127.x / ::1 / ::ffff:127.x): open.mjs:294 + 339 serve
  `/api/status` and the dashboard HTML with `account: ""` to non-loopback (LAN) clients. The email is
  PII on a clinic Wi-Fi; loopback clients see no change.
- SKIPPED part: a `--bind 127.0.0.1|lan` option. Reasons: the menu's "Host LAN mirror" row and the
  documented behaviour depend on the 0.0.0.0 default, and the option cannot be documented from this
  partition (help.mjs is not owned by 2-g). Coordinator call needed (see notes).

## Coordinator notes
1. help.mjs (agent 2-a): please document `fcx mcp --json` in HELP_MCP. If 1g-I1's `--bind` option is
   wanted, it needs a HELP_SERVE/HELP_OPEN row plus a decision on the default (I deliberately kept
   `0.0.0.0` — the console's "Host LAN mirror" row breaks under a localhost default).
2. Parallel-edit collision observed and handled: while testing, another agent refactored
   src/core/config.mjs mid-flight (setNested temporarily removed, DEFAULTS gained `version: 1`,
   `getNested("workspaceDir")` now returns the effective folder, writes are atomic). My
   commands/config.mjs is compatible with the final state (setNested signature unchanged; the
   `config get workspaceDir` output change comes from core, not from this partition). Note their
   core `getNested` still walks with `part in cursor` — my known-key pre-check blocks the leak for
   `fcx config`, but other core/getNested callers may want the same `Object.hasOwn` treatment (1g-B2
   suggested fixing core/config.mjs too).
3. ui/screen.mjs (agent 2-i) now installs global SIGINT/SIGTERM restore handlers at import. Verified
   compatible with the new serve/open shutdowns (their "foreign handler" re-raise logic sees ours and
   does not double-kill).
4. `workbench show` deliberately still DISPLAYS a traversal page path (e.g. `../../evil.txt`) — it is
   informational; the guard enforces at install time, where the pre-flight now fails before any write.
5. Pre-existing oddity left untouched (out of scope, no audit item): bundle page paths like
   `pages/index.md` land under `<dir>/pages/pages/index.md` (pages are joined under a fixed
   `pages/` root). Changing that would move users' files.
