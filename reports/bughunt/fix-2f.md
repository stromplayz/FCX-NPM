# 2f fix log

Partition 1f (vitals / doctor / alive / stats). Files touched: `src/commands/vitals.mjs`,
`src/commands/doctor.mjs`, `src/commands/alive.mjs`, `src/commands/stats.mjs`,
`src/core/alive.mjs`, `src/core/stats.mjs`. All verified with
`FCX_HOME=/tmp/fcx-fix-2f timeout 25 node cli/src/index.mjs …`; throwaway home,
stub registry and helper processes were removed afterwards (no `__alive-loop`
process left, no pid files left).

## Bugs

### 1f-B1: FIXED — recycled/planted pid is never trusted or signalled
- `core/alive.mjs:156-167` (`procStartTime` — /proc/<pid>/stat field 22), `:170-177`
  (`procArgv`), `:181-190` (`psArgsOf` — portable fallback for platforms without /proc),
  `:196-223` (`identityMatches` — argv marker `__alive-loop` + recorded start time must
  match the live process), `:242-266` (`isAliveRunning` now verifies identity before
  reporting running; on mismatch it removes the pid file and reports off, never signals),
  `:385-417` (`stopAliveDaemon` verifies identity before SIGTERM; mismatch → stale cleanup,
  report off, no signal). The pid file now records `marker` + `procStartTime`
  (`core/alive.mjs:355-364`). Legacy pid files without a fingerprint are still accepted on
  Linux via the /proc cmdline marker (upgrade compatible).
- Same check flows into vitals (`commands/vitals.mjs` checkKeepalive via `isAliveRunning`)
  and stats, so health checks cannot false-pass.
- Verification: planted `alive.pid` on a `sleep 300` process → `alive status` printed
  "stale pid file cleaned / Keepalive is off." (no keepalive card), `alive stop` printed
  "Keepalive is not running." and the sleep survived (`kill -0` ok), `vitals --offline`
  keepalive line = WARN off. Positive case: real daemon → status shows the Keepalive card;
  forged `procStartTime` on a live daemon → treated as stale.

### 1f-B2: FIXED (vitals/alive/stats side) — no more hang on ENOENT-answering homes
- Added bounded, non-recursive mkdir and used it everywhere these files touch the home:
  `commands/vitals.mjs:108-152` (`ensureHomeDir`) used by `checkHome` (`:154-170` — fails
  fast with FAIL "FCX home not writable" + exit 1), `core/alive.mjs:55-101`
  (`ensureDirBounded`) used by `writePidFile`/`appendAliveLine`/`assertHomeWritable`,
  `core/stats.mjs:33-79` (same) used by `appendLine` — the shared `ensureDir` in
  `paths.mjs` is NOT mine (see coordinator notes).
- Verification: `FCX_HOME=/proc/1f-nope vitals --offline` → instant FAIL, exit 1, 89 ms
  wall (was exit 124 after 25 s). `FCX_HOME=/proc/1f-nope stats` → exit 0 in 88 ms (was
  exit 124; the hang lived in `appendLine` → `ensureDir`, which is in my file).

### 1f-B3: FIXED — pid-file write failure cannot orphan the daemon
- `core/alive.mjs:105-110` (`assertHomeWritable` — bounded mkdir + probe write BEFORE the
  spawn), `:291-300` (clear FcxError before anything is spawned), `:335-354` (spawn wrapped;
  `child.unref()` retained; `child.on("error")` removes the pid file on async spawn
  failure), `:356-377` (finalize pid write in try/catch — on failure the just-spawned child
  gets SIGTERM, the pid file is removed, and a clear FcxError is thrown).
- Verification: read-only home (chmod 555) with a valid activation → "Keepalive not
  started — cannot write the pid file in …" + hint, exit 1, `pgrep -f __alive-loop` empty,
  status reports off. (The audited spawn-then-fail path is now unreachable; the
  kill-the-child-on-finalize-failure branch covers residual races.)

### 1f-B4: FIXED — vitals --offline makes zero registry calls
- `commands/vitals.mjs:252-266` (`checkLicenceOffline` — reads the stored activation, OK
  "Device licence stored — not re-checked (offline)" / WARN without network), wired in
  `run()` at `:333-351` (`licenceCheck = () => flags.offline ? checkLicenceOffline() :
  checkLicence()`). Help fallback text updated (`--offline skips marketplace + licence
  registry re-check`).
- Verification: stub registry logging every request; `vitals --offline` → registry log
  stayed empty (0 requests), licence line OK (stored, not re-checked).

### 1f-B5: FIXED — non-REVOKED registry errors reported distinctly
- `commands/vitals.mjs:196-249`: known codes map through `FRIENDLY_ERRORS`
  (imported from `activate.mjs`), unknown codes render as "The licence registry rejected
  the licence check — <error>" with a `code X, HTTP N` note; REVOKED stays FAIL and also
  uses the friendly text; the catch branch now says "Licence registry unreachable —
  licence not re-checked" so network trouble is distinct from a registry rejection.
- Verification (stub): DEVICE_LIMIT → "This licence reached its device limit — contact
  FocusCaseX support to move a device." (warn, code+HTTP note); DEVICE_REVOKED → FAIL,
  CLI exit 1; SOME_WEIRD_CODE → "registry rejected the licence check — SOME_WEIRD_CODE";
  closed port → "Licence registry unreachable — licence not re-checked". The old
  "registry has no record of this device" message is gone.

### 1f-B6: FIXED — SIGTERM exits without a final registry ping
- `core/alive.mjs:566-590` (`aliveLoop`): `if (stop) break;` immediately after the sleep
  (a SIGTERM during sleep no longer loops into `pingOnce`), plus `cleanOwnPidFile()`
  (`:552-561`) on stop — it removes alive.pid only when the file's pid is our own process.
- Verification: daemon started against the logging stub → exactly 1 POST total after
  `alive stop`; daemon gone, pid file gone. Also applies to the foreground `alive run`
  (SIGTERM during sleep exits without another ping).

### 1f-B7: FIXED (code) — EPERM on stop keeps the pid file and reports permission
- `core/alive.mjs:401-411` (stopAliveDaemon): SIGTERM throwing EPERM →
  `{ stopped:false, pid, permissionDenied:true }` and the pid file is KEPT; ESRCH → stale
  cleanup. `commands/alive.mjs:173-189` (stopSubcommand): prints "Keepalive running
  (pid N) but owned by another user — cannot stop (permission)." with a hint line.
- Verification: live repro impossible in this sandbox (no passwordless sudo — a daemon
  owned by another user cannot be started); verified by code review + the audited flow.
  Audit marked it STATIC; unchanged status.

## Improvements

### 1f-I1: APPLIED — dates in time columns
- `commands/stats.mjs:19-30` and `commands/alive.mjs:30-41` (`clockOf`): HH:MM:SS for
  today, `MM-DD HH:MM` for anything older — in "Top commands", "Recent activity" and the
  alive ping table. Verified with a seeded 2026-01-15 event next to a today event.

### 1f-I2: APPLIED — `alive run` refuses next to a running daemon
- `commands/alive.mjs:197-205`: `isAliveRunning()` check before the loop; error
  "Keepalive is already running as a daemon (pid N)." + hint. Verified against a live
  daemon (refused); without a daemon the foreground loop still runs as before.

### 1f-I3: APPLIED — doctor.mjs is a thin re-export of vitals.run
- `commands/doctor.mjs` (whole file) is now 5 lines: `export { run } from "./vitals.mjs";`
  with a comment. Dispatch/help already alias doctor → vitals; verified
  `import("commands/doctor.mjs").run` is vitals' run and `fcx doctor` prints the vitals
  output. One health-check implementation, no drift.

### 1f-I4: APPLIED — startAliveDaemon concurrency hardening
- `core/alive.mjs:302-335`: the pid file is CLAIMED with `fs.writeFileSync(..., {flag:"wx"})`
  (O_EXCL) before spawning; a losing racer gets EEXIST → "already running / another start
  may be in progress"; a leftover pending claim older than CLAIM_STALE_MS (60 s,
  `:26-27`, `:148-151`) is treated as a crashed start and replaced. Pending claims are
  reported as "off" by status (`:245-250`) and never removed while fresh.
- Verified: fresh claim blocks a second start (clear error, claim kept, status off);
  stale claim is replaced and the daemon starts.

### 1f-I5: APPLIED — stats/alive log trim without a full re-read per event
- `core/stats.mjs:81-106` (`appendLine`) and `core/alive.mjs:420-453`
  (`trimLogFile`/`appendAliveLine`): the full re-read/trim now happens only once the file
  size exceeds `maxLines * MIN_LINE_BYTES` (20 B — every real line is longer), and the
  trim keeps the newest `maxLines` lines instead of dropping half the history. Verified:
  normal appends unchanged; cap semantics still best-effort and never fatal.

## Coordinator notes

- Shared helper (NOT fixed by me): `ensureDir` in `src/paths.mjs:23-26` still calls
  `mkdirSync(dir, { recursive: true })` and still spins forever on procfs/sysfs-style
  mounts. My three owned call sites (stats append, alive pid/log, vitals checkHome) now
  use bounded local copies (`ensureDirBounded`/`ensureHomeDir`); every OTHER caller
  (core/config.mjs writeStoredConfig, core/store.mjs, core/device.mjs,
  core/installed.mjs, market.mjs, registry.mjs, workbench/install paths) still needs the
  2-h hardening, otherwise those commands can hang the same way on a bad FCX_HOME.
  Suggested shared fix: stat-first return, then a bounded loop of non-recursive mkdirs,
  throwing on unexpected failures (same shape as `core/stats.mjs:33-79`).
- `src/help.mjs` (not mine): the vitals help text still documents `--offline` as
  "Skip the marketplace check" — it now also skips the licence registry re-check. The
  in-file HELP_FALLBACK in vitals.mjs already says so.
- Cross-file churn observed mid-fix: `core/config.mjs` (2-h) dropped `setNested` while I
  was testing, which briefly broke `commands/alive.mjs`'s import. I migrated
  `commands/alive.mjs:155-163` to `writeConfig({ keepalive: { intervalMinutes } })`
  (clamped 5..1440 before storing, same behavior as the old setNested clamp).
  `commands/config.mjs` still imported `setNested` at that moment — if it still does,
  that is its owner's action item (index.mjs statically imports it, so a missing export
  breaks every command).
- `alive start` regression caught during verification: my first cut dropped
  `child.unref()`, which kept the parent hanging until the daemon exited; restored at
  `core/alive.mjs:353`. Roundtrip re-verified (start exits in ~90 ms).
- 1f-B7 (EPERM stop) needs a live check on a machine that can run a daemon as another
  user (e.g. `sudo -u other fcx alive start`, then `alive stop` as the first user):
  expect the WARN "cannot stop (permission)" and alive.pid retained.
