# FocusCaseX CLI — MASTER-NPM Improvement Report

**Package:** `focuscasex` (npm) · **Source:** `cli/` @ v3.3.1 · **Date:** 2026-12-02

Companion to MASTER-NPM-BUG-REPORT.md. 68 improvement proposals from 10 parallel audit agents, deduplicated and routed to fix owners.

## Theme analysis

1. **Durability of state writes.** Config, licence, catalog cache, installed-registry and pending-request files are written with plain `writeFileSync`. A torn write loses settings, breaks `login --resume` or wipes the installed registry. Fix theme: one shared `writeJsonAtomic` (tmp + rename) adopted across core.
2. **Terminal-state hygiene.** Spinners, alt-screen transitions and raw mode can leak (hidden cursor, unreadable menu action output, desynced wizard frames) when a command errors mid-render. Fix theme: try/finally at call sites plus one global restore-on-exit safety net in the screen layer.
3. **Input validation at trust boundaries.** Pack manifests/zip entries, config keys (prototype-chain), bundle ids used as directory names, registry responses — all parsed too trustingly. Fix theme: validate shape, cap decompression, sanitize ids, reject dangerous keys.
4. **Docs drift.** Help text and README lag actual flags (`uninstall --yes`, `install --list`, `q` behavior, alias list, Files layout). Fix theme: docs owned together with the router, checked against implemented flags.
5. **Consistency.** Color gates, Ctrl+C/exit-code policy, width fallbacks and duplicated helpers (semver, slugify, time formatting) diverged between files. Fix theme: single source of truth per concern.

## Per-partition improvements (verbatim)


---

## 1a — Entry, router, help, output (fix owner: 2-a)

### 1a-I1 [P3] parseArgs never rejects unknown/typo'd flags
- Area: src/out.mjs:58-99; every command module
- Rationale: `fcx status --jsno` (typo) silently ignores the flag and prints the human card with exit 0 — a clinic script expecting JSON parses garbage. Verified: `fcx vitals -x --offline` runs normally; `fcx catalog -5` treats `-5` as boolean flag "5" and lists the whole catalog.
- Change: give parseArgs an optional `knownFlags` list (or a `strict` option) and throw `FcxError("Unknown option --jsno — run fcx <cmd> --help.")` on anything unrecognized; adopt it per command alongside the existing `valuedFlags`.

### 1a-I2 [P3] Negative-number / flag-looking values are unreachable without `--`, and the resulting error is misleading
- Area: src/out.mjs:84-95 + src/commands/config.mjs:125-130
- Rationale: `fcx config set keepalive.intervalMinutes -5` → parseArgs turns `-5` into a boolean flag, `set` sees no value and answers "Provide a key and a value." — the user *did* provide one. Verified; `fcx config set k -- -5` is the only workaround and is undocumented.
- Change: see 1a-B2's number-aware fix; additionally make `config set` hint "…(for values that start with '-', put '--' before the value)".

### 1a-I3 [P3] "Needs a terminal" is handled three different ways — exit codes and streams disagree
- Area: src/commands/menu.mjs:263-266 (hint on stdout, exit 0) vs src/commands/marketplace.mjs:450-452 (FcxError on stderr, exit 1) vs src/commands/install.mjs:255-261 (usage lines on stdout, exit 0)
- Rationale: a clinic script that runs `fcx menu || fcx catalog` can't rely on `$?` to fall back, and the same situation is an "error" for one command and a "note" for the others.
- Change: pick one policy (suggest: hint on stderr + exit 1 for every interactive-only command, like marketplace) and state it in help.mjs/README.

### 1a-I4 [P3] Error text on stdout vs stderr for usage errors is inconsistent across commands
- Area: src/commands/uninstall.mjs:89-93 (error → stderr, full help → **stdout**) vs src/commands/workbench.mjs:378-380 (error + help both → stderr)
- Rationale: piping `fcx uninstall` 2>/dev/null still dumps help into the data stream; piping `fcx workbench bogus` loses the help entirely. Both exit 1, so only the streams differ.
- Change: route the usage-help block to the same stream as the error line (stderr for usage failures, stdout only for explicit `--help`).

### 1a-I5 [P3] Per-command help has two sources of truth that already drifted (setup)
- Area: src/commands/setup.mjs:36-47 (`SETUP_USAGE`) vs src/help.mjs:93-112 (`HELP_SETUP`)
- Rationale: `fcx help setup` describes the 4 wizard steps and says `--yes` = "no prompts"; `fcx setup --help` says `--yes` = "print the manual steps and exit" and omits the piped-input note. Same command, two different explanations.
- Change: delete SETUP_USAGE and print `COMMAND_HELP.setup` (the `flags.help` block at setup.mjs:476-479), keeping help.mjs as the single source.

### 1a-I6 [P3] Dead alias modules and stale comments invite drift
- Area: src/commands/doctor.mjs (never imported anywhere — implements only 4 checks vs the 8 that vitals/help/README promise); src/commands/activate.mjs `run()` (router aliases activate→login, so its run/help path is unreachable); src/help.mjs:4-6,365,371 comment "the legacy alias modules still print help" no longer matches dispatch (src/index.mjs:68 resolves aliases before any module runs)
- Rationale: doctor.mjs is a fork of vitals' checks that will rot (its marketplace check already lacks the snippet count vitals prints); a future "fix doctor" PR would fix code nobody runs.
- Change: delete doctor.mjs and activate.mjs's `run()`/help keys, or re-point the alias keys in COMMANDS at them; update the help.mjs header comment.

### 1a-I7 [P3] README/help-text accuracy nits
- Area: cli/README.md, src/help.mjs
- Rationale: docs are the clinic's first touchpoint; each item below disagrees with the code:
  1. README "Commands" table gives `fcx open` alias "—", but `open` has alias `qlp` (index.mjs:68; `fcx help qlp` works — verified).
  2. README env-var table omits `FCX_REGISTRY_PAGES` (used by src/registry.mjs:25, documented in TOP_HELP help.mjs:69).
  3. TOP_HELP "Files" section omits `~/.focuscasex/activation.json` and `~/.focuscasex/device.uuid`, which README documents (README:114-115) — the licence file is the most important file on disk.
  4. README interactive-console art shows "v3.0.0" (README:152) while `fcx --version` reports 3.3.1.
  5. TOP_HELP Options row documents only `--version`; the `-v`/`-V`/`version` forms implemented at index.mjs:113 are undocumented (all four verified working).
- Change: sync the tables above; generate the Files/Env sections from the same constants the code uses where practical.

### 1a-I8 [P3] Cosmetic: `fcx vitals` prints the version twice in a row
- Area: src/commands/vitals.mjs:243-244
- Rationale: output shows `▐ FocusCaseX Console · v3.3.1` (bannerSmall already embeds the version) immediately followed by `focuscasex v3.3.1`; stats/device show the banner alone. Noise on every health check.
- Change: drop the `color.dim(\`focuscasex v${VERSION}\`)` line, or print a distinct subtitle.

### 1a-I9 [P3] Router treats an empty first argument as bare `fcx`
- Area: src/index.mjs:89
- Rationale: `fcx ""` (accidental empty shell variable, e.g. `fcx "$CMD"`) silently prints the whole help and exits 0 instead of reporting a missing command.
- Change: distinguish `first === undefined` (bare fcx) from `first === ""` (unknown command, exit 1).

---

## 1b — Setup, login, logout, whoami (fix owner: 2-b)

### 1b-I1 [P2] Non-atomic credential/config writes; a torn write silently resets settings
- Area: src/core/config.mjs:68-78, src/core/store.mjs:16-26, src/registry.mjs:59-73
- Rationale: `writeFileSync` in place means a crash/power cut mid-write leaves config.json or activation.json half-written; the readers then silently fall back to defaults ("corrupt → null") — the workspace folder and `setupDone` vanish without any warning, and the licence turns into `__unreadable`.
- Change: write to `file.tmp` + `fs.renameSync` (same directory, mode 0600) in the three writers; on read, keep the last-good file if the parse fails and warn once.

### 1b-I2 [P2] Wizard claims "Syncing the marketplace catalog" but `loadCatalog()` is cache-first
- Area: src/commands/setup.mjs:304-314 + src/market.mjs:78-101
- Rationale: On a machine with a stale cache, setup step 2 always reports success from cache and never refreshes, so a clinic sees old workbenches and "Catalog ready" while the marketplace moved on; the copy is also misleading.
- Change: pass a force-sync (or `fcx sync` semantics) in the wizard, and word the line according to what happened ("Catalog ready (cached, last synced …)" / warn with the cache age when offline).

### 1b-I3 [P3] Denied-request copy for `fcx login` diverges from `fcx activate`
- Area: src/commands/login.mjs:223-229 vs src/commands/activate.mjs:51-57
- Rationale: login shows "Request not approved — <reason>" and then repeats the reason; activate shows "The owner declined this request." plus the reason. Two commands that share one backend emit different words for the same event — confusing for clinic staff and for support.
- Change: reuse `handleDecisionResult` from activate.mjs (it is already imported but unused in login.mjs) or port its denied/pending branches into `handleDecision`.

### 1b-I4 [P3] `browseFolders` cannot enter symlinked directories
- Area: src/commands/setup.mjs:141-156 (`entries.filter(e => e.isDirectory())`)
- Rationale: Clinics commonly symlink workspace folders (network mounts, NAS); those targets are invisible in the folder navigator, so the picker silently offers only real dirs.
- Change: accept `e.isDirectory() || (e.isSymbolicLink() && fs.statSync(path.join(d, e.name)).isDirectory())` (guarded by try/catch).

### 1b-I5 [P3] Headless `setup --dir … --yes` marks `setupDone: true` even when the catalog sync failed and no licence exists
- Area: src/commands/setup.mjs:450-465
- Rationale: `setupDone` is the machine's "this clinic is onboarded" flag (config doc + help copy); writing it while Catalog says "offline" and Licence says "not signed in" overstates readiness and may suppress later onboarding nudges.
- Change: set `setupDone` only when the catalog loaded and (unless `--skip-login`) a licence is present; otherwise keep it false and say so in the summary.

### 1b-I6 [P3] Pending-request `requestId` is used unvalidated as a string
- Area: src/commands/login.mjs:331 (`pending.requestId.slice(0,8)`), src/registry.mjs:75-82
- Rationale: `readPendingRequest` only checks truthiness; a hand-edited or corrupted file with a numeric requestId crashes `fcx login --resume` with a TypeError instead of a friendly error.
- Change: validate `typeof requestId === "string" && typeof requestSecret === "string"` in `readPendingRequest` (return null otherwise, and delete the bad file).

---

## 1c — Activate, device, status, codes (fix owner: 2-c)

### 1c-I1 [P3] Retire the duplicated device-identity code
- Area: src/commands/activate.mjs:82-139 vs src/core/device.mjs:17-199 (machineUuid/deviceUuidPath/deviceInfo copied verbatim; core/alive.mjs and login.mjs already import from core)
- Rationale: the two copies must agree byte-for-byte or the registry stops recognizing activated devices (core/device.mjs:4-6 begs for it); drift means re-activation counts as a new device against the licence's device limit.
- Change: delete the copies in commands/activate.mjs and re-export from `../core/index.mjs`; keep the machineHash formula string in exactly one file (a shared const would do).

### 1c-I2 [P3] Drop the dead import of handleDecisionResult in login.mjs
- Area: src/commands/login.mjs:20
- Rationale: imported, never called — noise that suggests the legacy activate flow is still wired in (it is not; see 1c-B2).
- Change: remove `handleDecisionResult` from the import list once 1c-B2/B3 land.

### 1c-I3 [P3] Don't print "still waiting for approval (0 min)…" at second zero
- Area: src/commands/login.mjs:177-179 (`sec % 30 === 0` is true at 0); same cosmetic in activate.mjs:421-427
- Rationale: observed in every piped login run — the user sees "still waiting" immediately after "Request sent", which reads like something already went wrong.
- Change: gate on `sec > 0 && sec % 30 === 0` (spinner path is unaffected).

### 1c-I4 [P3] Friendly copy for the NOT_FOUND poll outcome
- Area: src/commands/login.mjs:224-226 (+ activate.mjs:58-64 once 1c-B1 routes errors there)
- Rationale: a clinic user whose request expired/ vanished sees the technical string "Request not approved — NOT_FOUND".
- Change: map NOT_FOUND to e.g. "The request is no longer in the owner's console — it may have been cleared. Send it again with fcx login."

### 1c-I5 [P3] Distinguish "licence record has no deviceId" from "registry has no record"
- Area: src/commands/status.mjs:113-118 + src/registry.mjs:147 (`verifyDevice` returns unknown for `!rec.deviceId` without any network call)
- Rationale: a pre-deviceId licence file makes status claim the registry "has no record of this device" and exit 1, pointing users at a code they may not need.
- Change: verdict `{verdict:"unknown", reason:"no-deviceId"}` → "This stored licence predates device registration — run fcx login to refresh it."

### 1c-I6 [P3] Piped login ignores an already-trusted device
- Area: src/commands/login.mjs:352-401 (`runPipedLogin` never calls the `checkStoredDevice` shortcut used by the TTY flow, login.mjs:76-112)
- Rationale: scripted `fcx login` on an already-licensed machine sends a fresh request to the owner's console and makes them approve the same device twice.
- Change: at the top of `runPipedLogin`, verify the stored licence (`verifyDevice`) and short-circuit with the "Welcome back" card when ok (fall through when revoked/unknown; trust it when unreachable, mirroring the TTY rule).

### 1c-I7 [P3] Close the machineUuid first-write race
- Area: src/core/device.mjs:32-42 / src/commands/activate.mjs:101-111
- Rationale: two fcx processes starting on a fresh machine (e.g. login + alive start in a provisioning script) can each generate a uuid; the last writer wins and the loser's machineHash differs, registering a phantom device.
- Change: generate to a temp file with `'wx'` flag, read back after write; if the read disagrees, adopt the file's value (first writer wins).

### 1c-I8 [P3] Say "timed out" when the activation call timed out
- Area: src/commands/activate.mjs:250-261 (`postJson` catch collapses AbortSignal.timeout into "Activation service unreachable — check your connection.")
- Rationale: a slow registry and a dead network look identical to the clinic user; the hint ("check your connection") is misleading when the connection worked and the service hung.
- Change: catch the abort reason (`err?.name === "TimeoutError"`) and emit "The activation service did not answer within 15 s" with the same FCX_ORIGIN hint.

---

## 1d — Install / uninstall / update / sync lifecycle (fix owner: 2-d)

### 1d-I1 [P2] Atomic tmp+rename writes for every JSON state file
- Area: src/core/installed.mjs, src/market.mjs (saveCatalog), src/core/store.mjs (saveActivation), src/core/config.mjs
- Rationale: A crash/power-cut mid-write on a clinic machine silently resets installed.json (full registry loss), the catalog cache or the licence record; these are the CLI's only persistent state.
- Change: Shared `writeJsonAtomic(file, data)` helper: write `<file>.tmp-<pid>` then `fs.renameSync`. 

### 1d-I2 [P2] Lockfile around registry/store mutations
- Area: src/core/installed.mjs (recordInstalled/removeInstalled), cross-cutting with sync
- Rationale: Two terminals on a shared FCX_HOME (front desk + optometrist) can run install/uninstall/sync concurrently; the read-modify-write race silently drops entries (see 1d-B5).
- Change: Acquire `FCX_HOME/.fcx.lock` via exclusive create with a stale-lock timeout (e.g. 30s) around registry mutations and catalog writes.

### 1d-I3 [P3] Catalog cache never expires — stale cache is used forever until a manual `fcx sync`
- Area: src/market.mjs:78-101 (loadCatalog)
- Rationale: If the registry renames/moves an item's files, installs keep failing with 404 until the user thinks to run `fcx sync`; a clinic user has no signal that the cache is old.
- Change: Store a fetchedAt timestamp in the cache (or sidecar) and auto-resync when older than e.g. 24h, and/or auto-resync once when an install gets an HTTP 404 before surfacing the error.

### 1d-I4 [P3] `fcx update` reconstructs the install command instead of using the registry-published one
- Area: src/commands/update.mjs:33-38
- Rationale: The real catalog already carries `cli.install` (`curl -fsSL …/install.sh | bash`); if the registry ever moves the installer, the CLI prints a dead line. The curl|bash line also has no checksum guidance.
- Change: Prefer `cat.cli.install` when present, fall back to `registryInstallCommand()`; consider printing the published `cli.registry` URL so users can verify the script.

### 1d-I5 [P3] Catalog "extra files" installs collide on basename
- Area: src/core/install-core.mjs:91-94,145-167 (fetchFileInto / installBundled)
- Rationale: Extensions listing e.g. `assets/logo.png` and `lib/logo.png` both land as `logo.png` — the second silently overwrites the first and the written list shows duplicates.
- Change: Keep the relative path for extra files (or detect duplicate basenames and fail with a clear message).

### 1d-I6 [P3] Warn at install time when `--dir` targets a folder that already holds other items
- Area: src/commands/install.mjs (installOne/installWorkbench/installPackFile)
- Rationale: The 1d-B1 data-loss scenario starts with an innocent-looking `--dir` reuse; a warning ("this folder is also used by item Y — uninstalling either removes both") would prevent it.
- Change: Before recording, compare the resolved `--dir` against other entries' `dir` values and print a warning (or require `--force` when the target is the workspace root itself).

---

## 1e — Marketplace, catalog, packs (fix owner: 2-e)

### 1e-I1 [P3] manifest.json containing a JSON array is accepted as a valid pack manifest
- Area: src/core/pack.mjs:149–151 (`typeof manifest !== "object"` — arrays pass)
- Rationale: a clinic staffer renaming a wrong zip still gets a "successful" install with the id
  and name silently derived from the filename; `readPack()` reported OK for a `[{"id":"arr"}]`
  manifest (VERIFIED). Wrong-type fields fail late or nonsensically (e.g. `manifest.name` object →
  name "[object Object]").
- Change: reject with `if (!manifest || typeof manifest !== "object" || Array.isArray(manifest))`,
  and validate the field types (id/name/version must be string/number) before deriving fallbacks.

### 1e-I2 [P3] `fcx catalog workbenches` (plural) matches nothing while every other plural works
- Area: src/commands/catalog.mjs:37–47 (`normalizeKindQuery` strips only a trailing "s")
- Rationale: the code comment promises "(and plurals)" and all other plurals resolve
  (bundles/capsules/themes/templates/snippets/extensions VERIFIED), but "workbenches" →
  "workbenche" → `No items with kind "workbenches"` (VERIFIED) even though one exists — misleading
  for the most natural plural in an optometry CLI.
- Change: also try stripping "es" (`workbenches` → `workbench`), or match `kind.startsWith(q.slice(0,-1))`
  as a last resort.

### 1e-I3 [P3] Storefront header prints "1 categories"; unknown-kind message gives no alternatives
- Area: src/commands/marketplace.mjs:146–150 (`headerBar`); src/commands/catalog.mjs:91
- Rationale: VERIFIED in a pty session with the wide catalog: "5 items · 1 categories". Similarly
  `fcx catalog zzz` says only `No items with kind "zzz"` when the seven valid kinds could be listed.
  Small polish, but these lines are the first thing a new clinic user reads.
- Change: pluralize the count in `headerBar` (`${n} categor${n===1?"y":"ies"}`), and append the
  accepted kind list to the catalog unknown-kind message.

### 1e-I4 [P3] Storefront offers install on kinds the CLI can never install (bundle)
- Area: src/commands/marketplace.mjs:157–192 (`installFromStore`) + src/core/install-core.mjs:196–203
- Rationale: `allCatalogItems` includes the 4 catalog bundles, so the detail card shows "i install ·
  enter install" for them and every attempt ends in the same guaranteed error ("fcx install does not
  support kind "bundle" yet", VERIFIED offline). Wasted taps for a front-desk user.
- Change: in `detailView`, for `kind === "bundle"` render a "install inside the app — Marketplace →
  Bundles" note instead of the install affordance (the error hint text is already good).

### 1e-I5 [P3] Pack reader ignores CRC32 entirely and reads the whole pack with no size cap
- Area: src/core/pack.mjs:69–104 (`readZipEntries` never reads the CD CRC at p+16), :127
- Rationale: with CRC checks, the silent junk-append corruption in 1e-B3 (and bit-rot from USB /
  shared-folder transfers, the documented pack transport) would fail loudly instead of installing
  garbage. The uncapped `readFileSync` is the same family of "oversized input" gaps as 1e-B4.
- Change: compute crc32 (table is ~10 lines, zero-dep friendly) and compare against the CD field;
  stat the pack and refuse > some MB before `readFileSync`.

### 1e-I6 [P3] Width tables miss emoji-presentation symbols, so right-aligned columns drift on emoji names
- Area: src/ui/ansi.mjs:64–83 (`charWidth`) used by marketplace `itemRow` (marketplace.mjs:129–144)
- Rationale: catalog items with names like "Eye Exam 👁️✨ Pro" (real catalog has emoji/₹ taglines)
  measure ✨ (U+2728) as 1 cell while most terminals paint 2, shifting the right-aligned install
  code/rating column by a cell and occasionally wrapping a row in the alt screen.
- Change: add U+2600–U+27BF (misc symbols/dingbats) and U+1F680–U+1F6FF etc. to the wide ranges, or
  use `Intl.Segmenter` + a small east-asian-width table.

### 1e-I7 [P3] `catalog --json` emits the display kind, not the internal kind
- Area: src/commands/catalog.mjs:70–84 (`kind: kindLabel(it.kind)`)
- Rationale: scripts that feed ids/kinds back into `fcx install` see `kind: "extension"` while the
  resolvable ids are `plugin:…` and the internal token is `plugin`; the non-JSON table shows the
  same labels, so JSON adds no machine-usable information over the human view.
- Change: emit both `kind: it.kind` and `displayKind: kindLabel(it.kind)`.

## Notes on what checked out (so the fix agent doesn't re-chase)
- Alias wiring: `fcx market` → marketplace, `fcx market --help` and `fcx help market` all print the
  right text (VERIFIED).
- Non-TTY: `fcx marketplace`/`fcx market` piped refuse cleanly with the `fcx catalog` hint, exit 1;
  `fcx install` with no args prints usage instead of opening the TUI (VERIFIED).
- Search: case-insensitive ("SUPER" → 1 hit), empty query stays put, special characters are literal
  (`includes`), ctrl+u/esc/enter all behave; the empty-result screen renders correctly (VERIFIED via pty).
- Pagination: categories and items windows scroll correctly, ↑/↓ more indicators appear, cursor
  position survives detail→esc round trips (VERIFIED via pty with the 135-item catalog).
- marketplace `itemRow` math fits cols=80 exactly for long/CJK/emoji names (VERIFIED via pty).
- market.mjs: corrupt cache + dead mirror, empty home + dead mirror, non-array items, invalid JSON,
  `{"items":[]}` all produce correct FcxError messages and exit codes (VERIFIED against a local
  fixture server).
- pack.mjs happy paths: flat and folder-wrapped .fcxext, .fcxwb through the workbench installer
  (pages written, installed.json recorded with matching code/dir), `../../` traversal entries
  refused by safeJoin, garbage/bad-JSON/no-manifest/corrupt-CD packs all rejected with clear
  messages (VERIFIED).

---

## 1f — Vitals, alive daemon, stats (fix owner: 2-f)

### 1f-I1 [P2] Time-only columns hide dates — mislead across days and with skewed clocks
- Area: src/commands/stats.mjs:17-34 (clockOf/ageOf), src/commands/alive.mjs:29-34 (clockOf) — "Recent activity", "Top commands" and the alive ping table show only HH:MM:SS
- Rationale: a clinic user reviewing usage/pings sees yesterday's (or last month's) rows rendered as if they happened today; a seeded future-dated event displayed as `00:00:00` looks like a plausible current timestamp. Wrong-time diagnostics erode trust in the dashboard.
- Change: render `MM-DD HH:MM` (or full date) when the event is not from today; optionally add `at` to `stats --json` rows (already present) and surface date in the ping table.

### 1f-I2 [P3] `fcx alive run` has no guard against an already-running daemon
- Area: src/commands/alive.mjs:167-181 (runSubcommand)
- Rationale: verified that `alive run` alongside a detached daemon produces two concurrent loops pinging the registry ~300ms apart (two `POST /verify` on start); the admin Devices page gets doubled traffic and `alive stop` only ends the detached one.
- Change: in runSubcommand, check `isAliveRunning()` and either refuse with the same hint as start or print "another daemon (pid N) is also running".

### 1f-I3 [P3] commands/doctor.mjs is dead code that can never run
- Area: src/commands/doctor.mjs (whole file); src/index.mjs:68 maps `doctor → vitals`
- Rationale: `fcx doctor` dispatches to vitals (verified: output is vitals' 8-check banner output, not doctor's "FocusCaseX doctor" 4-check output), and nothing imports doctor.mjs. A future editor "fixing doctor" would change nothing — drift risk between two health-check implementations.
- Change: delete doctor.mjs (alias already handled at dispatch + help), or make it a real thin re-export of vitals.run.

### 1f-I4 [P3] startAliveDaemon concurrency hardening
- Area: src/core/alive.mjs:109-138
- Rationale: the double-start guard is check-then-spawn with no lock; two concurrent `alive start` calls can both pass `isAliveRunning()` and spawn two children, the second pid file overwriting the first → one orphaned, unkillable loop (same symptom class as 1f-B3).
- Change: create the pid file atomically with `open(..., "wx")` (O_EXCL) *before* spawning and let a losing racer detect it; keep the stale-cleanup path. (Also see 1f-B3 fix for the spawn-error listener.)

### 1f-I5 [P3] Stats/alive log append re-reads the whole file on every event
- Area: src/core/stats.mjs:26-41 (appendLine), src/core/alive.mjs:163-181 (appendAliveLine)
- Rationale: every tracked command appends and then reads + rewrites the entire jsonl (up to 5000 lines) — O(n) sync I/O per command on the busiest code path; the cap also drops 50% of history in one stroke (5001 → 2501 verified), silently discarding up to 2500 events at the boundary.
- Change: track the line count (sidecar or byte size heuristic) to trim only when actually past the cap and to rewrite less often; consider trimming to maxLines − 1 instead of halving.

---

## 1g — Serve, MCP, open, workbench, menu, config (fix owner: 2-g)

### 1g-I1 [P2] LAN-exposed servers carry clinic data with no binding or auth option
- Area: src/commands/serve.mjs:158 and src/commands/open.mjs:241 (bind `0.0.0.0`), open.mjs:85 (`/api/status` account email)
- Rationale: both servers bind all interfaces by default; any device on the clinic Wi-Fi can read the full catalog, all bundles, and the signed-in account email/hostname (deliberately "display-safe" but still PII on a LAN), and can trigger upstream marketplace fetches. A clinic user has no way to keep it localhost-only.
- Change: add `--bind 127.0.0.1|lan` (default localhost, opt-in LAN) and/or a random one-time token printed in the banner that `/api/*` requires; drop `account.email` from `/api/status` unless the request is loopback.

### 1g-I2 [P3] serve/open resolve ambiguous names by silently taking the first match
- Area: src/commands/serve.mjs:89 and src/commands/open.mjs:218 (`return r.matches[0]`)
- Rationale: `fcx workbench show solo` correctly refuses ambiguous matches, but hitting `/api/workbenches/solo` when two workbenches contain "solo" silently returns the first — an integrating app or browser user gets a bundle they didn't ask for.
- Change: return a 300-style JSON `{ ok:false, matches:[ids] }` (or require the exact id/code) instead of `matches[0]`.

### 1g-I3 [P3] stale SIGINT handler after `fcx open` hands control back to the menu
- Area: src/commands/open.mjs:354-371
- Rationale: in menu mode `shutdown()` returns without exiting but the `process.on("SIGINT", shutdown)` listener stays registered with `closing` permanently true; any later Ctrl+C while the terminal is in cooked mode (e.g. during a long marketplace fetch from another menu item) is swallowed and the user cannot cancel the operation.
- Change: after the FCX_MENU hand-back, `process.removeListener("SIGINT"|"SIGTERM", shutdown)` and reset `closing = false` before returning.

### 1g-I4 [P3] open's dashboard/status snapshot is frozen at server start
- Area: src/commands/open.mjs:271-272 (`readInstalled()`/`workspaceStatus` computed once)
- Rationale: the workspace is a long-running local server; items installed or `fcx login` run after start never appear in `/api/status` or the dashboard until restart — confusing when the page says "0 items installed" right after an install.
- Change: recompute `installed`/`status` inside the request handler (they are cheap local reads).

### 1g-I5 [P3] `mcp` offers no machine-readable output despite being automation-facing
- Area: src/commands/mcp.mjs:80-87
- Rationale: the command only prints prose pairing instructions (no stdio server exists in 3.3.1, despite the command's automation framing); scripts and agent-setup tooling cannot extract the URL/token snippets without screen-scraping.
- Change: add `fcx mcp --json` emitting `{ serverUrl, pairingUrl, agents:[...] }` sourced from the same constants, or document explicitly that no local MCP endpoint ships with the CLI.

### 1g-I6 [P3] `menu.run` silently ignores its arguments
- Area: src/commands/menu.mjs:262-272
- Rationale: `fcx menu workbench` (or any typo) opens the interactive console as if no argument were given; a user expecting a subcommand gets no feedback.
- Change: if `positionals.length`, print `Unknown menu argument` + hint, or accept known subcommand shortcuts that jump straight to the matching menu branch.

---

## 1h — Registry client, paths, core config (fix owner: 2-h)

### 1h-I1 [P2] No retry/backoff on registry requests (one shot, incl. 429/5xx)
- Area: src/registry.mjs fetchGrant / fetchJson / verifyDevice
- Rationale: `fcx status`, `fcx login` and the keepalive poll hit GitHub Pages once; a transient blip or a 429 (Retry-After ignored) immediately degrades to "unknown"/"unreachable", which costs an exit code 1 in scripts and re-prompts for activation codes in clinics on flaky links.
- Change: small helper `fetchWithRetry(url, {retries: 2, backoffMs: 500})` honoring `Retry-After` for 429/503; retry only idempotent GETs, never the activation POSTs.

### 1h-I2 [P3] No conditional requests (ETag / If-None-Match / 304) for registry JSON
- Area: src/registry.mjs (grep: no etag/304 handling anywhere in src)
- Rationale: the keepalive daemon re-downloads `snapshot.json` / grant JSON every 5–10 minutes per device from every clinic machine; 304s would cut most of that traffic and speed up `fcx status`.
- Change: cache `ETag` per URL under `<FCX_HOME>/cache/` (paths.mjs already exports `cacheDir()`), send `If-None-Match`, treat 304 as cache hit.

### 1h-I3 [P2] Corrupt config.json is silently discarded
- Area: src/core/config.mjs readStoredConfig / writeConfig
- Rationale: after a torn write (see 1h-B3) or hand-editing typo, the whole config silently resets to defaults; the clinic's configured workspace folder quietly changes on the next `config set`, which can scatter workbenches into a different directory.
- Change: on JSON.parse failure, keep the bad file as `config.json.bak-<ts>`, print one WARN line ("settings file unreadable — starting from defaults"), and don't overwrite it until the user saves a setting.

### 1h-I4 [P3] No config schema version / migration hook
- Area: src/core/config.mjs DEFAULTS
- Rationale: config has no `version` key; any future key rename (e.g. keepalive units) can only be guessed. Cheap to add now.
- Change: add `version: 1` to DEFAULTS and a `migrate(stored)` step in `readConfig` that upgrades older shapes before merging.

### 1h-I5 [P3] safeJoin is purely lexical — cannot see symlinks
- Area: src/paths.mjs:29-36 (verified STATIC: `path.resolve` + prefix check; sandbox forbids symlink creation so not dynamically reproduced; no CLI code creates symlinks today, so exploit needs a pre-existing symlink inside the target dir, e.g. a user's workspace)
- Rationale: `writeFileSync` follows symlinks, so a `link → /etc` inside an install/workbench target dir would let a pack entry named `link/x` land outside the base, defeating the traversal guard.
- Change: after the lexical check, `fs.realpathSync` on the deepest existing ancestor of `dest` and re-assert the prefix; or open with `O_NOFOLLOW` on POSIX.

### 1h-I6 [P3] `fcx config get workspaceDir` shows the raw stored value, not the effective path
- Area: src/core/config.mjs getNested (VERIFIED: after `config set workspaceDir '~/clinic'`, `config get` prints `~/clinic`)
- Rationale: the effective directory is `os.homedir()/clinic` (workspaceDir()), but the user sees an unexpanded `~` and may misjudge where workbenches land.
- Change: in the `config get` command, special-case `workspaceDir` to print `workspaceDir()`'s resolved value (or print both raw and effective).

### 1h-I7 [P3] 20 s hard block per registry check on black-holed networks
- Area: src/registry.mjs fetchGrant/fetchJson timeouts (VERIFIED: black-hole server → `fetchGrant` threw after 20004 ms)
- Rationale: `fcx status` (and the plan-picker in `fcx login`) sit frozen for 20 s on a dead uplink before degrading to the offline-first verdict — feels hung in a clinic.
- Change: allow a per-call timeout override (e.g. 8 s for interactive status) or race the fetch against a "still checking…" printer; keep 20 s for the daemon.

## Verification notes
- Harness: throwaway `FCX_HOME=/tmp/fcx-bhunt-1h`, local `node:http` test server on 127.0.0.1:8765 switched by `MODE` (grant `{}` / active / `ACTIVE` / 404 / 500 / HTML-200 / truncated / black-hole; snapshot string/array/ok; origin api-ok/api-revoked/500/weird). Full matrix of `verifyDevice`/`fetchGrant`/`fetchSnapshot` outcomes above.
- Paths: relative `FCX_HOME` (resolves against cwd, auto-creates), trailing `///` (normalized), read-only home and file-as-home (clean one-line `fcx: EACCES/EEXIST …` messages, exit 1), config corrupt→defaults→recover-on-set, clamp 2→5 / 5000→1440 / abc→error+hint, `setNested` through a scalar stored value preserves siblings (re-tested after fixing my first harness mistake), star-export barrels (`core/index.mjs`, `ui/index.mjs`) have no name collisions.
- Not reproduced: cross-platform win32 joins and backslash traversal (Linux sandbox) — code reads correct (`path.sep` prefix, `~/`+`~\` handled); concurrency lost-update is possible by construction (read-modify-write, no lock) but did not reproduce in 10 parallel `config set` rounds.

---

## 1i — TUI primitives (screen, ansi, box, banner, table) (fix owner: 2-i)

### 1i-I1 [P2] Terminal resize is a silent no-op — Screen.onResize exists but no view ever subscribes
- Area: src/ui/screen.mjs:190-204; consumers ui/menu.mjs, commands/marketplace.mjs, commands/setup.mjs
- Rationale: clinic staff resize windows mid-session; after a shrink the stale diff frame paints at stale offsets (compounding 1i-B2) and the console shows mixed old/new rows until the next full repaint trigger.
- Change: in runMenu (and marketplace/setup view loops) do `const off = sc.onResize(draw)` with cleanup, or have Screen snapshot its last frame and auto-repaint it on resize.

### 1i-I2 [P3] Width fallbacks inconsistent and COLUMNS env ignored
- Area: src/ui/screen.mjs:37-39 (fallback 80) vs commands/install.mjs:72 (fallback 100)
- Rationale: piped/CI runs and terminal multiplexers where `stdout.columns` is undefined get different table caps per command; `COLUMNS=...` exported by users is ignored (Node does not read it).
- Change: one shared helper `termCols(out)` → `out.columns || Number(process.env.COLUMNS) || 80`, used by both; keeps piped layouts predictable.

### 1i-I3 [P3] bannerBig printed without a narrow-terminal guard outside the menu
- Area: commands/setup.mjs:251 (`sc.render([...bannerBig(), ...])`) and commands/open.mjs:336 (`console.log(line)` loop)
- Rationale: the art is 42 columns; ui/menu.mjs:41 correctly requires `cols >= ART_COLS + 2` and `rows >= ART_ROWS + 16`, but setup's wizard intro and `fcx open`'s server banner print it unconditionally — below 44 columns the block letters wrap into garbage.
- Change: extract a `banner({ cols, rows })` helper (big when `cols >= ART_COLS + 2`, else `bannerSmall`) and use it in all three places.

### 1i-I4 [P3] stats.mjs hardcodes maxWidth: 96
- Area: commands/stats.mjs:149
- Rationale: on terminals narrower than ~100 columns the Recent-activity table always overflows (measured 100-wide in an 80-col intent); on very wide terminals it pointlessly truncates at 96.
- Change: derive from `process.stdout.columns || 80` (minus the +4 chrome once 1i-B1 is fixed), same as install.mjs attempts.

---

## 1j — Prompt / menu + cross-cutting sweep (fix owner: 2-j (split: screen/prompt items to 2-i/2-j, docs to 2-a))

### 1j-I1 [P3] Destructive confirms should default to Yes
- Area: logout / uninstall / config reset confirmation prompts
- Change: default to the safe-but-fast choice for single-device solo users; keep explicit y/N for mass operations.

### 1j-I2 [P3] Dedupe diverged helper copies
- Area: windowStart / kvFilled / formatWhen / clockOf duplicated across files
- Change: move to one shared module and import everywhere.

### 1j-I3 [P3] Honor TERM=dumb
- Area: output color gates (out.mjs / ansi.mjs)
- Change: treat TERM=dumb as no-color, consistent with NO_COLOR.

### 1j-I4 [P3] Number the visible select rows
- Area: ui/menu.mjs select lists
- Change: show 1-9 hotkeys mapped to absolute rows so long lists are navigable.

### 1j-I5 [P3] Redraw menu on terminal resize
- Area: ui/menu.mjs (onResize exists, unused)
- Change: wire onResize to a redraw with debounce.

### 1j-I6 [P3] Delete the dead activate.run() that posts the plaintext password
- Area: src/commands/activate.mjs (unreachable code path)
- Change: remove the dead function; the live login flow hashes the password (pbkdf2). (Owned by 2-c; same finding as 1c-B2.)

### 1j-I7 [P3] Setup wizard console.log inside alt screen desyncs render
- Area: src/commands/setup.mjs
- Change: route wizard output through Screen so frames stay in sync. (Owned by 2-b.)

### 1j-I8 [P3] Spinner interval .unref() + global cursor-show on exit
- Area: spinner implementation + process exit path
- Change: .unref() the spinner timer; show cursor unconditionally on process exit. (Spinner internals by 2-j; global exit hook by 2-i.)

### 1j-I9 [P3] pause() ignores Ctrl+C
- Area: pause helper
- Change: let Ctrl+C cancel the pause with terminal restore, consistent with B6 policy.

### 1j-I10 [P3] Piped login prints "Email: fcx: …" on one line
- Area: login.mjs piped-input path
- Change: write prompts to stdout with an explicit newline when stdin is not a TTY. (Owned by 2-b.)

## Cross-cutting sweep — clean bill
Every help-advertised flag is handled (except 1j-B4); exit-code battery (whoami/stats/device/config/alive/vitals --offline/mcp/install list/update = 0, unknown cmd/opt/uninstall-noargs/login-EOF = 1) consistent; NO_COLOR honored; piped EOF on login exits fast (no hang); menu esc/ctrl+c/Exit row all restore the terminal and exit 0 (PTY-verified).

## Rollout plan

1. Batch 2 fix agents apply bugs + safe improvements under strict file ownership (`2-a` … `2-j`), each verifying with `node --check` + repro probes and logging to `bughunt/fix-2*.md`.
2. Coordinator resolves residual cross-file notes, runs the full verification battery (`node --check` on every file, `fcx help`, login/logout/install lifecycle smoke, pty spot checks), rebuilds `cli-dist/fcx.mjs`.
3. Version bump to **3.4.0** in `cli/package.json`, commit `cli/` + `cli-dist/` to the source repo, dispatch `cli-release` -> FCX-NPM rebuilds dist, tags v3.4.0, publishes to npm.

## Fix outcome (batch 2)

| Fix agent | FIXED | PARTIAL | SKIPPED | APPLIED |
|---|---|---|---|---|
| 2a | 5 | 0 | 4 | 7 |
| 2b | 5 | 1 | 0 | 3 |
| 2c | 7 | 0 | 1 | 6 |
| 2d | 9 | 0 | 1 | 5 |
| 2e | 4 | 0 | 1 | 6 |
| 2f | 7 | 0 | 0 | 5 |
| 2g | 6 | 1 | 0 | 5 |
| 2h | 4 | 0 | 0 | 0 |
| 2i | 11 | 0 | 0 | 0 |
| 2j | 1 | 0 | 1 | 3 |
