# FocusCaseX CLI — MASTER-NPM Bug Report

**Package:** `focuscasex` (npm) · **Source:** `cli/` @ v3.3.1 · **Distribution repo:** stromplayz/FCX-NPM · **Date:** 2026-12-02

**Method:** 2-batch campaign, batch 1 = 10 parallel read-only audit agents (Task IDs 1a-1j), one disjoint file partition each, every finding evidence-backed (VERIFIED by execution where possible) and written to its own report; batch 2 = 10 parallel fix agents applying the fixes.

## Executive summary

| Severity | Count |
|---|---|
| P0 (crash / data loss / security) | 0 |
| P1 (feature broken / wrong behavior) | 13 |
| P2 (robustness / UX polish) | 36 |
| P3 (minor) | 20 |
| **Total bugs** | **69** |

Improvement proposals: **68** (see MASTER-NPM-IMPROVEMENT-REPORT.md). Evidence: 54 bugs VERIFIED by running the CLI; the rest STATIC with line references.

### All P1 findings (must-fix)

| Bug | Partition | Title | Fix owner |
|---|---|---|---|
| 1b-B1 | 1b | Interactive `fcx login` always crashes with ReferenceError on a device that holds a licence | 2-b |
| 1b-B2 | 1b | Setup wizard hangs forever after the summary when sign-in fails (leaked spinner interval) | 2-b |
| 1b-B3 | 1b | Pasted / fast-burst input loses every character after the first in all Screen prompts (login email/password/code, setup, menu) | 2-b |
| 1b-B4 | 1b | `fs.mkdirSync(dir, {recursive:true})` hangs forever on nonexistent paths under /proc — `fcx setup --dir …` never returns | 2-b |
| 1c-B1 | 1c | Poll loop ignores contract error codes — only NOT_FOUND aborts the 20-minute wait | 2-c |
| 1d-B1 | 1d | Uninstalling an item whose dir is the workspace root (or any shared folder) deletes the whole workspace and leaves registry ghosts | 2-d |
| 1d-B2 | 1d | Path traversal: .fcxwb pack (or marketplace bundle) `id`/`bundle.id` is used as an unsanitized directory name — writes land outside FCX_HOME | 2-d |
| 1f-B1 | 1f | Recycled pid is trusted: `fcx alive stop` SIGTERMs an unrelated process; status + vitals false-pass "running" | 2-f |
| 1f-B2 | 1f | `fcx vitals` — and every command — hangs forever when FCX_HOME is on a filesystem whose mkdir answers ENOENT (e.g. /proc, sysfs, cgroupfs) | 2-f |
| 1h-B1 | 1h | Malformed or non-conforming published grant is reported as REVOKED | 2-h |
| 1i-B1 | 1i | table() maxWidth contract broken — rendered table is always 4 columns wider than the cap; several tables pass no cap at all | 2-i |
| 1j-B1 | 1j | `fcx login` crashes: verifyDevice is not defined | 2-j (split: screen/prompt items to 2-i/2-j, docs to 2-a) |
| 1j-B2 | 1j | Menu action output unreadable: runPlain re-enters alt screen before the pause | 2-j (split: screen/prompt items to 2-i/2-j, docs to 2-a) |

### Per-partition overview

| Audit | Scope | Files | Bugs (P0/P1/P2/P3) | Verified | Improvements |
|---|---|---|---|---|---|
| 1a | Entry, router, help, output | src/index.mjs, src/version.mjs, src/out.mjs, src/help.mjs, package.json, README.md | 0/0/3/4 | 4 | 9 |
| 1b | Setup, login, logout, whoami | src/commands/setup.mjs, login.mjs, logout.mjs, whoami.mjs | 0/4/3/2 | 9 | 6 |
| 1c | Activate, device, status, codes | src/commands/activate.mjs, device.mjs, status.mjs, src/codes.mjs, src/core/device.mjs | 0/1/3/4 | 4 | 8 |
| 1d | Install / uninstall / update / sync lifecycle | src/commands/install.mjs, uninstall.mjs, update.mjs, sync.mjs, src/core/install-core.mjs, core/installed.mjs, core/store.mjs | 0/2/5/1 | 8 | 6 |
| 1e | Marketplace, catalog, packs | src/commands/marketplace.mjs, catalog.mjs, src/market.mjs, src/core/pack.mjs | 0/0/4/0 | 4 | 7 |
| 1f | Vitals, alive daemon, stats | src/commands/vitals.mjs, doctor.mjs, alive.mjs, stats.mjs, src/core/alive.mjs, core/stats.mjs | 0/2/3/2 | 6 | 5 |
| 1g | Serve, MCP, open, workbench, menu, config | src/commands/serve.mjs, mcp.mjs, open.mjs, workbench.mjs, menu.mjs, config.mjs | 0/0/6/0 | 5 | 6 |
| 1h | Registry client, paths, core config | src/registry.mjs, src/paths.mjs, src/core/config.mjs, core/index.mjs, src/ui/index.mjs | 0/1/2/1 | 3 | 7 |
| 1i | TUI primitives (screen, ansi, box, banner, table) | src/ui/screen.mjs, ansi.mjs, box.mjs, banner.mjs, table.mjs | 0/1/2/3 | 5 | 4 |
| 1j | Prompt / menu + cross-cutting sweep | src/ui/prompt.mjs, ui/menu.mjs + all-command cross-check | 0/2/5/3 | 6 | 10 |

## Partition reports (verbatim)


---

<!-- PART:1a -->
# 1a — Entry, router, help, output

Scope audited: src/index.mjs (router), src/version.mjs, src/out.mjs (parseArgs/FcxError/printError), src/help.mjs, cli/package.json, cli/README.md — plus the flag-parsing blocks of every command module (read for help-accuracy cross-check). All commands were exercised from source with `FCX_HOME=/tmp/fcx-bhunt-1a`.

## Bugs

### 1a-B1 [P2] `fcx menu --help` / `-h` is silently ignored — opens the console instead of showing help
- File: src/commands/menu.mjs:262-272 (promise broken: src/help.mjs:62)
- Status: VERIFIED
- Evidence: TOP_HELP Options row says "`--help, -h` … Show help (per command: `fcx <command> --help`)". `menu.mjs run(argv)` never reads `argv` — no `flags.help` check (it is the only command module without one; grep of `flags.help` across src/commands lists all 22 other modules). On a piped stdin `fcx menu --help` prints "The console needs a terminal — run fcx --help for commands." and exits 0; on a real TTY it opens the full interactive console. `fcx help menu` does print COMMAND_HELP.menu, so the help text exists but is unreachable via the documented flag.
- Repro: `FCX_HOME=/tmp/fcx-bhunt-1a timeout 25 node src/index.mjs menu --help </dev/null` → "The console needs a terminal…", exit 0. Expected: the `fcx menu` help page, exit 0.
- Fix: in `menu.mjs run(argv)`, parse argv first (`const { flags } = parseArgs(argv);`) and print `COMMAND_HELP.menu` when `flags.help || flags.h` before the terminal check — same pattern as every other command.

### 1a-B2 [P2] parseArgs: a valued flag silently swallows the next token even when it is a flag — `fcx install <id> --dir --json` installs into a folder literally named `--json`
- File: src/out.mjs:74-78 (long form) and 86-92 (short form); consumer src/commands/install.mjs:245,337
- Status: VERIFIED
- Evidence: for a valued flag (`valuedFlags`), parseArgs unconditionally takes `argv[i+1]` as the value without checking whether it looks like a flag. The second flag is then consumed and lost, and the value flows into path handling.
- Repro: `cd /tmp/fcx-bhunt-1a && FCX_HOME=/tmp/fcx-bhunt-1a node /home/z/my-project/cli/src/index.mjs install FCX-NX338Z --dir --json` → exit 0, files written to `/tmp/fcx-bhunt-1a/--json` ("Where /tmp/fcx-bhunt-1a/--json" in the output). Expected: either an error ("Option --dir needs a value") or, if the value is accepted, `--json` still parsed as a flag. Also verified with `fcx serve --port --json` → `Invalid port "--json"` (value swallowed).
- Fix: in both valued-flag branches, before consuming `argv[i+1]`, throw `new FcxError("Option --X needs a value.")` when the next token starts with `-` and length > 1 **unless** it parses as a number (so `--port -1` keeps failing validation downstream with its clearer message) or the caller opts into flag-looking values.

### 1a-B3 [P2] `--port=` (explicit empty value) silently falls back to the default port instead of erroring
- File: src/commands/serve.mjs:100-103 and src/commands/open.mjs:252-256
- Status: VERIFIED (serve) / STATIC (open — identical expression)
- Evidence: parseArgs accepts `--port=` and stores `""` (out.mjs:69-71). Both commands use `flags.port ? Number(flags.port) : DEFAULT` — a falsy `""` selects the default, so the user's explicit (mistyped) value is ignored without any warning.
- Repro: `FCX_HOME=/tmp/fcx-bhunt-1a timeout 4 node src/index.mjs serve --port= </dev/null` → server starts on `http://localhost:4319` (the default), exit via timeout. Expected: `Invalid port ""` error, exit 1 (same treatment as `--port abc`).
- Fix: test presence, not truthiness: `if (flags.port !== undefined) { const port = Number(flags.port); …validate… }`. Same one-line change in open.mjs (`fcx open --port=` also opens the browser on the default port).

### 1a-B4 [P3] `fcx help <unknown-command>` exits 0 and prints the full help — a typo'd help target cannot be detected by scripts
- File: src/index.mjs:118-129
- Status: VERIFIED
- Evidence: `resolveName()` only resolves known aliases; any other target that is not in `COMMAND_HELP` falls through to `process.stdout.write(TOP_HELP)` with exit 0 (0 bytes on stderr).
- Repro: `… node src/index.mjs help setuo </dev/null` → TOP_HELP on stdout, exit 0, nothing on stderr. Expected (convention, cf. `git help setuo`): `fcx: unknown command "setuo"` on stderr + exit 1, while `fcx help` with no argument still prints TOP_HELP with exit 0.
- Fix: when `target` is set but unresolved, write `fcx: no help topic for "<target>"` to stderr, print TOP_HELP, and set `process.exitCode = 1` (mirror the unknown-command block at index.mjs:137-142).

### 1a-B5 [P3] `fcx status` exit-code contract in help is narrower than the code: registry verdict "unknown" also exits 1
- File: src/commands/status.mjs:84 vs src/help.mjs:195-197
- Status: STATIC
- Evidence: HELP_STATUS says "Exit code 1 when the device was revoked by the owner." but the code sets `process.exitCode = 1` for `check.registry === "revoked" || check.registry === "unknown"`. A device the registry has no record of (e.g. re-imaged machine, stale licence) exits 1 too — undocumented behaviour that scripts wrapping `fcx status` will trip on.
- Repro: n/a (needs a licence + registry).
- Fix: either document it ("Exit code 1 when the device was revoked or the registry has no record of it") or stop exiting 1 for `unknown` (return a WARN row like vitals does).

### 1a-B6 [P3] Two functional flags are undocumented: `fcx uninstall --yes` and `fcx install --list`
- File: src/commands/uninstall.mjs:110 (`flags.yes` skips the confirmation) and src/commands/install.mjs:251 (`flags.list` = `install list`)
- Status: STATIC (both flags exercised: `fcx install --list` ran and printed "Nothing installed yet"; `--yes` bypass at uninstall.mjs:110)
- Evidence: HELP_UNINSTALL (help.mjs:289-298) documents only `--help, -h`; HELP_INSTALL documents `--dir`/`--json` but not `--list`. `--yes` matters most: it is the documented-safe way to script a removal without relying on the "piped input removes without prompting" side effect.
- Repro: `… node src/index.mjs install --list </dev/null` → exit 0 "Nothing installed yet — fcx marketplace to browse."
- Fix: add `--yes    Skip the removal confirmation (scripts)` to HELP_UNINSTALL and `--list    Same as fcx install list` to HELP_INSTALL.

### 1a-B7 [P3] cli/package.json `bin` entries point at src/index.mjs, which has no shebang — npm-installed bins would fail to exec
- File: cli/package.json:8-10; src/index.mjs:1
- Status: STATIC
- Evidence: `src/index.mjs` starts with `// FocusCaseX CLI…` (od-verified: no `#!`). `scripts/build-cli.mjs:68-74` adds a shebang **only** to `cli-dist/fcx.mjs` ("Guarantee a single shebang so npm bin shims can execute the file directly"), but package.json's `bin.fcx`/`bin.focuscasex` reference `src/index.mjs`. Any `npm i -g <this folder>` / `npm link` creates bin links that exec a shebang-less file → ENOEXEC/sh-syntax garbage on Unix. Mitigated today by `"private": true` and the install.sh distribution path, but it is a latent packaging trap.
- Repro: n/a (would require a global install).
- Fix: add `#!/usr/bin/env node` as line 1 of src/index.mjs (esbuild keeps entry banners; the build script's guard then no-ops), or point `bin` at `cli-dist/fcx.mjs`.

## Improvements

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

<!-- PART:1b -->
# 1b — Setup, login, logout, whoami

Scope: `src/commands/setup.mjs`, `login.mjs`, `logout.mjs`, `whoami.mjs` (+ ui/screen, ui/prompt, core/config, core/store, core/alive, registry, activate read for context). All repros used `FCX_HOME=/tmp/fcx-bhunt-1b*` and fake credentials against a local mock activation console (`FCX_ORIGIN=http://127.0.0.1:<port>`), never the real registry.

## Bugs

### 1b-B1 [P1] Interactive `fcx login` always crashes with ReferenceError on a device that holds a licence
- File: src/commands/login.mjs:81 (imports at 16-33 omit it; it is exported by src/registry.mjs:146)
- Status: VERIFIED
- Evidence: `checkStoredDevice()` calls `verifyDevice(rec)` but `verifyDevice` is never imported into login.mjs (it lives in `../registry.mjs`; login imports only `pbkdf2HashPassword, savePendingRequest, readPendingRequest, clearPendingRequest, fetchSnapshot, newRequestHandle`). Every interactive login on an activated device throws `ReferenceError: verifyDevice is not defined` and exits 1 — the advertised "trusted device signs in without a code" flow can never run. Piped login is unaffected (it skips `checkStoredDevice`).
- Repro: with a stored licence in `activation.json`:
  `(sleep 3) | timeout 25 script -qec "env FCX_HOME=/tmp/fcx-bhunt-1b-a node src/index.mjs login" /dev/null` →
  `⠋ Checking this devicefcx: verifyDevice is not defined` + stack `at checkStoredDevice (src/commands/login.mjs:81:15)`, exit 1. Expected: "Licence verified — Welcome back".
- Fix: add `verifyDevice` to the import list from `../registry.mjs` in login.mjs (or import from core index if re-exported). Add a regression test that runs `runLoginInteractive` with a stored record.

### 1b-B2 [P1] Setup wizard hangs forever after the summary when sign-in fails (leaked spinner interval)
- File: src/commands/setup.mjs:331 (catch swallows the error) + src/commands/login.mjs:80-112 (spinner never stopped on throw)
- Status: VERIFIED
- Evidence: In the wizard's step 3, `checkStoredDevice()` creates a spinner then throws (today: 1b-B1's ReferenceError). setup.mjs catches non-FcxError and continues, but nobody stops the spinner — its `setInterval` keeps the event loop alive, so after the summary card is printed the process never exits. The spinner repaints "Checking this device" over the finished output indefinitely.
- Repro: `fcx setup --skip-workbench` via pty on a home with `activation.json`, answer Yes to "Sign in now?": wizard prints `! Sign-in is not available right now`, then the full summary with `setupDone: true`, then an endless "Checking this device" spinner; `timeout 25` kills it (exit 124). Expected: exit ~0 right after the summary.
- Fix: in `checkStoredDevice`, wrap the verify in `try { … } finally { /* ensure spin.fail/stop on any throw */ }`, or stop the spinner in setup.mjs's catch (e.g. have `runLoginInteractive` accept an `onError` cleanup, or create the spinner inside a try/finally in login.mjs).

### 1b-B3 [P1] Pasted / fast-burst input loses every character after the first in all Screen prompts (login email/password/code, setup, menu)
- File: src/ui/screen.mjs:139-146 (`waitKey` one-shot handler) consumed by src/ui/prompt.mjs:235-305 (`textInput` loop); directly hits login.mjs:292-311 and the setup wizard
- Status: VERIFIED
- Evidence: `Screen.waitKey()` resolves on the first key and removes its handler; `textInput` re-awaits it per key. Node delivers a multi-byte burst (paste, or a scripted/clipboard line) as one data chunk → all keypress events fire in the same tick → only the first finds a handler, the rest dispatch to zero handlers and are dropped. Pasting `dr@test.clinic` into the login email field yields `d`; the trailing Enter is dropped too, so the prompt hangs.
- Repro 1 (isolated): `(sleep 1; printf 'dr@test.clinic\n') | script -qec "node burst-test.mjs"` → field contains `d` only, then hangs (exit 124). A key-count probe shows node emits all 15 keypress events for the chunk.
- Repro 2 (wizard): feeding `printf 'dr@test.clinic\n'` per prompt into `fcx setup` step 3 shows the email field stuck at `d` with repeated "✗ Enter a valid email address.".
- Fix: make prompts register a persistent handler (e.g. `sc.onKey(handler)` + explicit `offKey` in a `finally`) instead of a one-shot per key, or have `Screen` queue keys that arrive with no top handler for the next `waitKey`. Add a paste test typing a long string in one write.

### 1b-B4 [P1] `fs.mkdirSync(dir, {recursive:true})` hangs forever on nonexistent paths under /proc — `fcx setup --dir …` never returns
- File: src/commands/setup.mjs:73 (`ensureWritableDir`)
- Status: VERIFIED
- Evidence: Node's recursive mkdir spins indefinitely on procfs (`mkdirSync("/proc/nope",{recursive:true})` never returns; plain mkdir throws ENOENT instantly; /sys and /dev throw normally). `ensureWritableDir` is the first thing setup does with `--dir`, headless and interactive alike.
- Repro: `FCX_HOME=/tmp/fcx-bhunt-1b timeout 25 node src/index.mjs setup --dir /proc/nope --yes` → prints the manual steps, then hangs; exit 124 after 25 s, no error. Expected: a quick "cannot create the folder" FcxError.
- Fix: probe with plain `fs.mkdirSync` per segment or use `fs.statSync`/`accessSync(W_OK)` first and fail fast on special filesystems; e.g. pre-check `try { fs.statSync(dir) } catch { use non-recursive mkdir of the parent chain with a short path }`, or run the probe with a `spawnSync`-style guard. Minimal: catch + `fs.mkdirSync(dir)` non-recursive loop, which throws ENOENT/EACCES immediately on /proc.

### 1b-B5 [P2] Ctrl-C cannot cancel the wizard: swallowed at the intro pause, dropped during spinner/network awaits
- File: src/commands/setup.mjs:258 (the pause) with root cause in src/ui/screen.mjs:207-222 (`pause` only breaks on enter/esc); same swallow during the step-2/4 spinner awaits (raw mode is on but no key handler is registered)
- Status: VERIFIED (pause case; spinner case is the same mechanism, STATIC)
- Evidence: The wizard holds raw mode from `sc.enter()` to the end. `Screen.pause()` ignores any key that is not enter/esc, so Ctrl-C arrives as an unconsumed keypress and the pause loops forever. During `await loadCatalog()` / `fetchBundle()` no handler is registered either — Ctrl-C is silently dropped.
- Repro: `printf '\x03' | timeout 25 script -qec "env FCX_HOME=… node src/index.mjs setup"` → sits on "Press enter to begin" for 25 s, exit 124, no "Cancelled." (vs. `printf '\n\x03'` with a delay, which cancels cleanly: exit 1, "fcx: Cancelled.").
- Fix: treat `keys.isCancel(key)` as a break+throw in `pause`, and install a screen-level cancel hook (or `process.on("SIGINT")` equivalent via a persistent key handler) while awaits are in flight inside an active Screen.

### 1b-B6 [P2] Denial path prints a literal `undefined` line (`console.log(statusLine(...))` double-print)
- File: src/commands/login.mjs:226 (`handleDecision`)
- Status: VERIFIED
- Evidence: `statusLine()` (out.mjs:40-47) already logs and returns undefined; login.mjs wraps it in `console.log(...)`, so an extra `undefined` line is printed under the error.
- Repro: piped login against a mock that answers `{ok:true,status:"denied",reason:"not a real clinic"}`:
  ```
  ERR   Request not approved — not a real clinic
  undefined
    not a real clinic
  ```
- Fix: `statusLine("err", friendly || …)` without the `console.log` wrapper; also add a dedicated `status === "denied"` branch ("The owner declined this request." — parity with commands/activate.mjs:51-57) so the reason isn't printed twice.

### 1b-B7 [P2] `fcx logout` leaves `pending-request.json` (email + activation code + request secret) — resume re-licenses the device with no credentials
- File: src/commands/logout.mjs:53-62 (only `stopAliveDaemon` + `clearActivation`; `clearPendingRequest` from ../registry.mjs is never called)
- Status: VERIFIED
- Evidence: After logout, the saved activation request stays on disk (mode 0600, but intact). `fcx login --resume` then polls with the stored secret and, on approval, writes a fresh licence — no email/password/code required. On a shared clinic machine, "remove the device licence from this machine" silently leaves a working re-licensing path.
- Repro: seeded `activation.json` + `pending-request.json` + a fake live `alive.pid` → `fcx logout` → "Keepalive stopped. / Signed out"; `pending-request.json` still present. Then `fcx login --resume` against an approving mock → "Device licensed", new `activation.json`, exit 0.
- Fix: call `clearPendingRequest()` in logout's cleanup (before or after `clearActivation`), and mention in the logout copy that a waiting request is discarded.

### 1b-B8 [P3] `fcx login` exits 0 when the owner denies the request
- File: src/commands/login.mjs:199-230 (`handleDecision` returns false; `run()` never sets `process.exitCode`)
- Status: VERIFIED
- Evidence: With a mock answering `denied`, piped login prints the error block and exits 0. Scripts that guard with `fcx login || …` (the doc sells the piped flow "so scripts can still sign in") treat a denial as success; request-level errors (e.g. BAD_CREDENTIALS) do exit 1, so the semantics are inconsistent.
- Repro: `printf 'dr@test.clinic\npw\n\n' | FCX_ORIGIN=… fcx login` → "ERR Request not approved — …", exit 0.
- Fix: set `process.exitCode = 1` (or throw a FcxError) when `handleDecision` ends unlicensed due to denied/NOT_FOUND/error results; keep exit 0 only for the legitimate "still waiting" resume state.

### 1b-B9 [P3] `fcx whoami` reports "signed in" for any JSON-object licence file, including `[]` or `{}` (no token)
- File: src/commands/whoami.mjs:30-35 (relies on readActivation; root in src/core/store.mjs:30-43 which accepts any non-null object, arrays included)
- Status: VERIFIED
- Evidence: `echo '[]' > activation.json` → `fcx whoami` prints `signed in as unknown · device unknown · cli`, exit 0 — scripts keying on that line believe the device is licensed. (`fcx logout` also treats it as a licence and silently deletes the file; harmless there.)
- Repro: see above; expected: treat a record without `deviceId`/`token` as unreadable → "Not signed in".
- Fix: in `readActivation` (or whoami) require `rec && !Array.isArray(rec) && rec.token`; same guard already exists in login's `checkStoredDevice` (`!rec.token → null`) — reuse one helper.

## Improvements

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

<!-- PART:1c -->
# 1c — Activate, device, status, codes

Audited: `src/commands/activate.mjs`, `src/commands/device.mjs`, `src/commands/status.mjs`, `src/codes.mjs`, `src/core/device.mjs` (context read: index.mjs, login.mjs, registry.mjs, out.mjs, paths.mjs, core/store.mjs, core/alive.mjs, ui/*, help.mjs). Verified live against a scratch mock registry (`/tmp/fcx-bhunt-1c-scratch/mock.mjs`, FCX_ORIGIN=http://127.0.0.1:8931); never touched real endpoints. Error-code chain, approve/deny/pending flows, licence save (mode 0600), resume, status exit codes (revoked/unknown→1, unreachable→0), device card and codes.mjs helpers all behave correctly otherwise.

## Bugs

### 1c-B1 [P1] Poll loop ignores contract error codes — only NOT_FOUND aborts the 20-minute wait
- File: src/commands/activate.mjs:317-327 (`waitForActivationDecision`); consequence in src/commands/login.mjs:166-183 (`waitForApproval`)
- Status: VERIFIED
- Evidence: the loop only returns on `approved`, `denied`, or `ok:false && error==="NOT_FOUND"`. Every other terminal answer — `ok:false` with `registry-not-configured`, `BAD_REQUEST`, `DEVICE_REVOKED` (all frozen contract codes), or any HTTP 4xx/5xx with a JSON body — is silently treated as "keep polling": it sleeps 8s and repeats until `maxMs` (20 min), then reports "Still waiting for the owner". `handleDecisionResult`'s `ok === false` branch (activate.mjs:58-64) and `FRIENDLY_ERRORS` were clearly written to render these codes but are never reached from the wait loop.
- Repro: mock `/api/activation/status` answering `{ok:false,error:"registry-not-configured"}`; `printf 'dr@test.clinic\npw\nFCX-SWALLOW\n' | FCX_HOME=/tmp/fcx-bhunt-1c-sw FCX_ORIGIN=http://127.0.0.1:8931 timeout 28 node index.mjs login` → CLI polled 4 times (mock log, 8s apart), exit 124 (killed), output never mentions the error; the same request via `fcx login --resume` polls forever on every resume. Expected: abort with "The licence registry is not configured yet — contact FocusCaseX support."
- Fix: inside the loop, when `json && json.ok === false`, return `{ ok:false, error: String(json.error||"") }` for known-permanent codes (anything present in FRIENDLY_ERRORS, plus BAD_REQUEST), so the existing `ok === false` render path fires; keep polling only for transport-level failures (`json === null`, i.e. network/timeout/non-JSON). Optionally cap consecutive identical unknown errors (e.g. 3) before aborting.

### 1c-B2 [P2] Dead `run()` in activate.mjs posts the plaintext password
- File: src/commands/activate.mjs:366-457 (plaintext body at 386-395)
- Status: STATIC
- Evidence: `fcx activate` is aliased to `login` (src/index.mjs:68) and there is no `COMMANDS.activate`, so this `run()` is unreachable; login.mjs posts `passwordHash: pbkdf2HashPassword(password)` (login.mjs:243, 369). The dead flow instead POSTs `{ email, password, ... }` in cleartext to `/api/activation/activate`, contradicting the frozen doc "the password is never printed nor sent (only its HASH travels)" (login.mjs:10). One re-wiring away from leaking credentials.
- Fix: delete `run()` (and the now-unused help branch); keep the module as the shared library (postActivation, waitForActivationDecision, normalizeCode, prompts, FRIENDLY_ERRORS). If a legacy activate endpoint must stay callable, port it to the `/api/activation/request` + passwordHash contract.

### 1c-B3 [P2] `console.log(statusLine(...))` prints a stray `undefined` line
- File: src/commands/activate.mjs:53, 61, 66 (`handleDecisionResult`); reachable twin at src/commands/login.mjs:226 (and 219)
- Status: VERIFIED
- Evidence: `statusLine()` (out.mjs:40-47) logs the line and returns nothing; wrapping it in `console.log()` emits a bare `undefined` on the next line. Observed live: `fcx login` against a request the registry answered NOT_FOUND printed `ERR   Request not approved — NOT_FOUND` followed by `undefined`. Same wrapper exists on the denied branch (activate.mjs:53), the ok:false branch (:61) and the still-waiting branch (:66); login.mjs:219 hits it on every 20-minute timeout.
- Repro: mock status → `{ok:false,error:"NOT_FOUND"}`; piped `fcx login` → see above.
- Fix: call `statusLine("err", ...)` bare (it already prints). Audit for the same pattern in login.mjs:219/226.

### 1c-B4 [P2] Unwritable FCX_HOME turns `fcx login` into a raw fs error after the user typed credentials
- File: src/commands/activate.mjs:101-104 (`machineUuid`: unguarded `ensureDir` + `writeFileSync`) and src/core/device.mjs:32-42 (identical copy; violates core/device.mjs:54 "deviceInfo() itself never throws" and device.mjs command's guard assumption)
- Status: VERIFIED
- Evidence: `deviceInfo()` is called while building the login request body (login.mjs:235, 376); its only thrower is `machineUuid()`. With FCX_HOME pointing at a regular file, `mkdirSync` throws and the command dies with `fcx: EEXIST: file already exists, mkdir '/tmp/fcx-bhunt-1c-file'` (exit 1) — after the email/password prompts. `fcx device` guards (`commands/device.mjs:48-56`) and `fcx status` is safe, so only the activation path is exposed.
- Repro: `touch /tmp/fcx-bhunt-1c-file; printf 'dr@test.clinic\npw\nFCX-999999\n' | FCX_HOME=/tmp/fcx-bhunt-1c-file FCX_ORIGIN=... node index.mjs login` → raw EEXIST, exit 1.
- Fix: wrap the uuid creation (ensureDir + write) in try/catch inside `machineUuid()` — on failure return a session-local `crypto.randomUUID()` (never persisted) so activation proceeds and the registry sees a fresh identity next run; or catch around `deviceInfo()` in login.mjs and fail with a FcxError + hint before prompting for the password.

### 1c-B5 [P3] BAD_REQUEST is missing from FRIENDLY_ERRORS
- File: src/commands/activate.mjs:236-242
- Status: VERIFIED
- Evidence: the frozen chain is BAD_REQUEST → BAD_CREDENTIALS → BAD_CODE → DEVICE_LIMIT → DEVICE_REVOKED; four of five have friendly copy. BAD_REQUEST falls through to the generic `` `Activation failed — BAD_REQUEST (HTTP ${status}).` `` (activate.mjs:402) / "The request was rejected — BAD_REQUEST (HTTP 400)." (login.mjs:260/383).
- Repro: mock 400 `{ok:false,error:"BAD_REQUEST"}` for code FCX-000000 → generic message observed.
- Fix: add `BAD_REQUEST: "The activation request was incomplete — re-run fcx login and fill every field."` to FRIENDLY_ERRORS.

### 1c-B6 [P3] "save failed" guard in the approved path is dead; a licence-save throw loses the approval silently
- File: src/commands/activate.mjs:30-41 (same pattern in src/commands/login.mjs:185-197)
- Status: STATIC
- Evidence: `saveActivation` returns a path or throws — never falsy — so `saved ? "" : " (save failed)"` can never print. If the write throws (disk full, read-only home), the exception propagates before `clearPendingRequest()` (activate.mjs:38) and before any approval info is shown; the user sees a raw fs error, the licence is lost, and the stale pending request makes a later `--resume` end in "Request not approved — NOT_FOUND".
- Fix: `let saved = null; try { saved = saveActivation(...) } catch {}` — on failure print the "(save failed)" warning plus a retry hint, still `clearPendingRequest()` only on success, and keep the pending request file so `fcx login --resume` can pick the approval up again.

### 1c-B7 [P3] status "unreachable" warn always says "(network error)" — dead httpStatus/err branches
- File: src/commands/status.mjs:120-128 and 160-168; root cause in src/registry.mjs:170-177
- Status: STATIC
- Evidence: `verifyDevice` returns only `{verdict, grant?}` — never `httpStatus` or `err` — and its catch swallows the specific `FcxError` ("registry pages answered HTTP 502", "something unreadable"). So `check.httpStatus !== undefined` is always false and `check.err` always undefined; every unreachable verdict renders the generic "network error", even when the registry answered and failed.
- Fix: make verifyDevice return `{ verdict:"unreachable", err }` (keep the caught error's message) and render `check.err.message`; drop or populate the httpStatus branch.

### 1c-B8 [P3] `checkedAt` in `fcx status --json` is stamped before the registry round-trip
- File: src/commands/status.mjs:54 vs 83, 87
- Status: STATIC
- Evidence: `checkedAt = new Date().toISOString()` (line 54) is taken before `checkRegistry()`, which can take up to ~35s (15s API verify + 20s grant timeout). The JSON field can predate the actual check by half a minute, and it is inconsistent with the piped `checked` row (line 144), which stamps after the call. No user-visible wrongness in the card (it shows "verified just now"), but scripted consumers get a wrong timestamp.
- Fix: re-stamp after `checkRegistry()` returns (move the assignment, or set `checkedAt` in the ok branch before printing).

## Improvements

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

<!-- PART:1d -->
# 1d — Install, uninstall, update, sync lifecycle

## Bugs

### 1d-B1 [P1] Uninstalling an item whose dir is the workspace root (or any shared folder) deletes the whole workspace and leaves registry ghosts
- File: src/commands/uninstall.mjs:122-137
- Status: VERIFIED
- Evidence: The guard computes `inside = target === root || target.startsWith(root + path.sep)` (line 124) — `target === root` counts as "inside", so `fs.rmSync(target, { recursive: true, force: true })` (line 137) deletes the entire workspace when a registry entry's `dir` equals the workspace root. `fcx install X --dir <workspaceRoot>` happily records such an entry (install accepts any `--dir`, src/commands/install.mjs:106/168/213). Any `--dir` shared by two items has the same effect: uninstalling one recursively deletes the other's files while its registry entry survives.
- Repro: `FCX_HOME=/tmp/fcx-1d-t5b FCX_MARKET_URL=<local> fcx install snippet:alpha --dir $FCX_HOME/workspace` (ok) + `fcx install snippet:beta` (ok) + `fcx uninstall alpha --yes` → "OK Removed Alpha Snippet", exit 0; afterwards `workspace/snippets/beta/` was GONE while installed.json still listed `snippet:beta` (ghost entry, dir missing).
- Fix: In uninstall, resolve `expected = installedDirFor({id, kind})` first and require `target === expected` (fall back to workspace-containment only when `expected` can't be computed); never allow `target === workspaceDir()`; additionally refuse when any *other* installed entry's `dir` equals `target` or lies inside it.

### 1d-B2 [P1] Path traversal: .fcxwb pack (or marketplace bundle) `id`/`bundle.id` is used as an unsanitized directory name — writes land outside FCX_HOME
- File: src/commands/workbench.mjs:257-261 (reached from src/core/pack.mjs:204-210)
- Status: VERIFIED
- Evidence: `installWorkbenchBundle` builds `wbId = (bundle && bundle.id) || (item.meta && item.meta.workbenchId) || sanitized(item.id)` and `baseDir = path.join(workspaceRoot(), wbId)` — the `bundle.id` and `meta.workbenchId` branches are NOT sanitized (only the `item.id` fallback replaces `[^\w.-]`). `safeJoin` protects individual file writes inside baseDir but not baseDir itself. Packs are the documented "received by email/USB" vector, so a hostile `workbench.json` with `"id": "../../esc"` writes anywhere the user can.
- Repro: crafted `/tmp/fcx-1d-packs/esc.fcxwb` with `workbench.json {"id":"../../esc",...}`; `FCX_HOME=/tmp/fcx-1d-t8b/home fcx install /tmp/fcx-1d-packs/esc.fcxwb` → exit 0, "Installed Esc WB", and `workbench.json` was written to `/tmp/fcx-1d-t8b/esc/` — outside FCX_HOME entirely. Registry then records `dir: /tmp/fcx-1d-t8b/esc`, and `fcx uninstall "workbench:../../esc"` refuses ("outside the FocusCaseX workspace") → permanent undeletable ghost.
- Fix: Sanitize all three id sources with the same rule (`replace(/[^A-Za-z0-9._-]+/g,"-")`, strip leading dots), then after resolving `baseDir`, verify `baseDir` is inside the intended root (workspaceRoot() or the explicit `dir`) before `ensureDir`/any write.

### 1d-B3 [P2] install accepts `--dir` anywhere but uninstall refuses those dirs — items installed outside the workspace can never be uninstalled via the CLI
- File: src/commands/uninstall.mjs:131-136 (asymmetry with src/commands/install.mjs:106,168,213)
- Status: VERIFIED
- Evidence: Uninstall only deletes a dir that is inside `workspaceDir()` or exactly equals `installedDirFor(...)`. `fcx install X --dir /anywhere` records `dir: /anywhere`; uninstall then throws "Refusing to remove … outside the FocusCaseX workspace" *before* dropping the registry entry, so both the files and the installed.json entry are stuck forever (the hint says "remove the folder manually", which doesn't clear the registry).
- Repro: `fcx install snippet:alpha --dir /tmp/fcx-1d-t5-out/alpha` (exit 0) → `fcx uninstall alpha --yes` → exit 1, error above, folder and registry entry both still present.
- Fix: Trust the registry for recorded dirs: allow `target === path.resolve(found.dir)` (the entry is the source of truth), keeping a sanity check that the recorded dir is absolute; only apply the workspace-containment refusal when the entry has no usable `dir` or the recorded dir has drifted (e.g. equals workspace root — see 1d-B1).

### 1d-B4 [P2] No staging/atomicity: failed installs leave partial files, and a failed *reinstall* corrupts the existing install while the registry keeps the stale version
- File: src/core/install-core.mjs:97-141,184-208 (same pattern in src/core/pack.mjs:213-253)
- Status: VERIFIED
- Evidence: `installItem`/`installPack` `ensureDir(target)` then write files one-by-one (`fetchTextTo` line 100, pack loop pack.mjs:242) directly into the target, registering in installed.json only after everything succeeds. Fresh install that dies mid-way leaves an orphan dir with no registry entry; reinstall over an existing item overwrites files in place, so a mid-way failure leaves a mixed old/new folder while installed.json still claims the old entry.
- Repro: (1) `fcx install plugin:broken` (main.js 404) → exit 1 but `workspace/extensions/broken/manifest.json` left behind, installed.json absent. (2) install `plugin:good`, then `fcx install plugin:broken --dir …/extensions/good` → exit 1; folder now has broken's `manifest.json` + good's `main.js`, `fcx install list` still shows "Good Plugin v1.0.0".
- Fix: Fetch/extract everything into a temp dir (e.g. `<parent>/.<name>.tmp-<pid>` or an in-memory buffer), and only on full success swap it in (`rmSync(old)` + `renameSync(tmp, target)` for reinstalls); on any failure delete the tmp dir and leave the previous state untouched; call `recordInstalledItem` only after the swap.

### 1d-B5 [P2] installed.json is read-modify-written without a lock and written non-atomically; a torn/corrupt file silently wipes the whole registry on the next install
- File: src/core/installed.mjs:27-30,53-64,33-49
- Status: VERIFIED (corrupt→wipe reproduced; concurrent race window is STATIC)
- Evidence: `recordInstalled`/`removeInstalled` do read → mutate → `writeInstalled` (plain in-place `writeFileSync`, no tmp+rename, no lock). Two concurrent `fcx install` processes can both read the same list and the second write erases the first entry; a partially written file parses as corrupt, `readInstalled` returns `[]` ("start over"), and the next `recordInstalled` overwrites the file with just the new entry — every previous entry silently gone. `catalog.json` (src/market.mjs:56-59) and `activation.json`/`config.json` have the same non-atomic write.
- Repro: race — 6 rounds of two concurrent `fcx install` against one FCX_HOME did not lose an entry (record windows ~1ms apart, serialized by the scheduler), so the race itself is STATIC code-reading. Corrupt path verified: with `[alpha, beta]` installed, `echo 'GARBAGE{{{' > installed.json` then `fcx install snippet:alpha` → installed.json now contains only `snippet:alpha`; beta's entry silently dropped.
- Fix: `writeInstalled` should write to `<path>.tmp` then `renameSync` (atomic on same fs); guard registry mutations with a lockfile (`fs.openSync(lock,"wx")` + stale-lock timeout); on corrupt read, rename the bad file to `installed.json.bak-<ts>` and warn instead of silently resetting.

### 1d-B6 [P2] Reinstalling an item to a different directory orphans the old folder — uninstall removes only the newest dir
- File: src/commands/uninstall.mjs:121-140 (with src/core/install-core.mjs:187 / src/core/installed.mjs:53-64)
- Status: VERIFIED
- Evidence: `recordInstalled` replaces the entry by id (so `dir` is updated) but nothing removes the previous dir. Uninstall deletes only the dir on the (new) entry; the old folder stays on disk forever, invisible to `fcx install list`.
- Repro: `fcx install snippet:alpha --dir $H/workspace/customA` then `--dir $H/workspace/customB` then `fcx uninstall alpha --yes` → exit 0, `customB` deleted, `customA/alpha.css` still on disk, registry empty.
- Fix: When `recordInstalled` replaces an entry whose `dir` changes, remove the old dir if it is inside the workspace and contains no other registry entry's files (or at minimum warn in `fcx doctor`/install output that the old location is stale).

### 1d-B7 [P2] Any existing file in the current directory shadows catalog ids — `fcx install <id>` fails with a zip error instead of installing
- File: src/commands/install.mjs:263-269
- Status: VERIFIED
- Evidence: `if (isPackPath(input) || (fs.existsSync(input) && fs.statSync(input).isFile()))` routes ANY existing file to `installPackFile`. A user in a folder that happens to contain a file with the same name as an item id (e.g. `alpha`, `optomize`) can never install that catalog item from that cwd — they get "That file is not a zip archive — packs are zip files renamed…" and the catalog is never consulted.
- Repro: `cd /tmp/fcx-1d-shadow && echo x > alpha && fcx install alpha` → "✗ Not a pack … not a zip archive" (catalog has `snippet:alpha`; expected: install it).
- Fix: Only short-circuit to the pack path when `isPackPath(input)`; for other existing files, try the catalog first (`resolveAnyItem`) and fall back to the any-file pack attempt only when nothing matches (or vice versa with a clear note in the error).

### 1d-B8 [P3] versionGt mishandles "v"-prefixed and pre-release registry versions — update check can say "up to date" forever
- File: src/commands/update.mjs:17-31
- Status: VERIFIED (unit-level)
- Evidence: `String(a).trim().split(".")` then `Number.parseInt(part) || 0`. A leading `v` makes `parseInt("v3")` → NaN → 0, so `versionGt("v3.9.1","3.3.1")` returns **false** and `fcx update` would claim the user is current. Same-numeric pre-release is treated equal to the stable: `versionGt("3.9.1","3.9.1-beta")` → false, so a user on `3.9.1-beta` is never offered the stable `3.9.1`. (3.10 vs 3.9 is correctly numeric; junk like "abc" safely returns false.)
- Repro: `node --input-type=module -e "import {versionGt} from '…/commands/update.mjs'; …"` → `versionGt("v3.9.1","3.3.1") = false`, `versionGt("3.9.1","3.9.1-beta") = false`.
- Fix: Strip one leading `v`/`V` before splitting; split off a pre-release suffix (`-x` after the numeric core) and treat a version with a pre-release tag as older than the same numeric version without one (and older than any higher numeric version) before the numeric loop.

## Improvements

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

<!-- PART:1e -->
# 1e — Marketplace, catalog, packs

Audited: src/commands/marketplace.mjs, src/commands/catalog.mjs, src/market.mjs, src/core/pack.mjs
(context read: ui/*, codes.mjs, out.mjs, paths.mjs, core/installed.mjs, core/install-core.mjs,
commands/install.mjs, commands/workbench.mjs, help.mjs, index.mjs).
Environment: node v24.22.3, all runs with `FCX_HOME=/tmp/fcx-bhunt-1e…`; TUI tests driven through a
pty via `script`; hand-built pack fixtures in /tmp/fcx-bhunt-1e/packs (zip built byte-by-byte in
/tmp/packkit.mjs). No source files were modified.

## Bugs

### 1e-B1 [P2] Storefront advertises "i install" in the item list but the key is dead
- File: src/commands/marketplace.mjs:345 (footer) vs key loop 354–374
- Status: VERIFIED
- Evidence: `itemsView`'s footer renders "↑↓ move · enter view · i install · / search · esc back ·
  q quit", but its key loop only handles cancel/quit/esc/up/down/search/enter; a plain "i" matches
  nothing and is silently dropped. Only inside `detailView` do `i`/enter install. The detail card
  and category views are consistent; the items list is the one place the advertised key does
  nothing.
- Repro: `(printf '\ri'; sleep 1.5; printf 'q') | FCX_HOME=/tmp/fcx-bhunt-1e-wide
  FCX_MARKET_URL=http://127.0.0.1:9 script -qec "node cli/src/index.mjs marketplace" out.txt`
  → items list is drawn, "i" produces no spinner, no network attempt ("Installing" never appears;
  the item's install would have hit the dead market URL and surfaced an error if it ran), "q" quits.
  Expected: "i" starts the install (or the footer stops promising it).
- Fix: in `itemsView`'s loop add `if (keys.isChar(key, "i") && list.length) { return { name:
  "detail", item: list[index], …, autoInstall: true }; }` (and honor `autoInstall` in `detailView`),
  or change the footer text to "enter view" only.

### 1e-B2 [P2] fcx catalog rows overflow the terminal for long/unicode names — name is never truncated, dangling "—" printed
- File: src/commands/catalog.mjs:109–113
- Status: VERIFIED
- Evidence: the row prints `pad(code,11) + name + dim(" — " + truncate(tagline, remaining))` where
  `remaining = max(0, cols - 11 - visibleWidth(name) - 3)` — but `name` itself is never truncated
  (only split on "\n"). Once `name` is longer than the budget, `remaining` is 0, `truncate(tagline,0)`
  is "", and the row still emits a trailing dim " — " and overflows `cols`. Wide (CJK) names count
  correctly via visibleWidth but are likewise never clipped.
- Repro: seeded /tmp/fcx-bhunt-1e-wide/cache/catalog.json with an item named
  "Super Duper Extra Long Extension Name That … Really" (111 cells); `fcx catalog` piped (cols=100)
  renders a 115-cell row ending in a bare "—" (visibleWidth 115). In a 60-col pty
  (`script -qec "stty cols 60 rows 24; node cli/src/index.mjs catalog"`) the same row is 115 raw
  cells — it wraps onto a second line, breaking the table alignment. A CJK-only theme name renders
  117 cells. Expected: name truncated so code+name+tagline fit `cols`, no separator when the
  tagline got no width.
- Fix: `const nameBudget = Math.max(8, cols - 11 - 3 - 12); const name = truncate(rawName,
  nameBudget);` then compute `remaining` from the truncated name, and only append the " — tagline"
  tail when `remaining >= 4`.

### 1e-B3 [P2] Pack zip reader silently corrupts stored entries when the central directory over-claims a size — corrupted files install without any error
- File: src/core/pack.mjs:82–91 (bounds check covers only the 30-byte local header; line 88
  `buf.subarray(start, start + compSize)` is never validated against the buffer/central-directory
  extent)
- Status: VERIFIED
- Evidence: `readZipEntries` validates `localOff + 30 <= buf.length` and the local-header signature,
  but never that `start + compSize` stays inside the entry's own data region. For method 0
  (stored) the raw slice is copied verbatim, so an entry whose `compSize` (read from the central
  directory at p+20) exceeds the bytes actually present silently extends into the archive's own
  central directory / EOCD bytes and appends them to the file data. Deflate entries tolerate the
  trailing junk (verified: `inflateRawSync` drops it), but stored entries keep it — and nothing
  ever checks the CRC.
- Repro: hand-built /tmp/…/truncated.fcxext — stored entry "big-blob.bin" with 4000 real bytes but
  `compSize=9000` in the CD. `readPack()` succeeds; `entry.data.length === 4139` — 4000 'A's plus
  139 junk bytes starting with `PK\x01\x02` (the central-directory signature);
  `installPack()` then writes the 4139-byte corrupted blob to
  workspace/extensions/vitals-trend/big-blob.bin and reports success. Expected: "that zip's entry
  … is damaged" error (or clamping with a CRC check that fails loudly).
- Fix: after computing `start`, reject when `start + compSize > buf.length` (and, better, when
  `start + compSize > cdStart`), mirroring the existing damaged-entry errors; verify the stored
  length against the local header's size too.

### 1e-B4 [P2] Pack decompression is unbounded: a 306 KB pack inflates 300 MB into RAM (zip bomb), and the pack file itself is read without any size cap
- File: src/core/pack.mjs:94 (`zlib.inflateRawSync(raw)` — no `maxOutputLength`), 125–130
  (`fs.readFileSync` of the whole pack, no cap), plus no per-entry-count/total-bytes limits
- Status: VERIFIED
- Evidence: `readPack` inflates every entry fully into memory before any validation. A .fcxext I
  built with one deflate entry expanding to 314,572,800 bytes is only 306,088 bytes on disk;
  `readPack` allocated the 300 MB buffer in ~320 ms with no complaint. A multi-GB bomb (a few MB
  compressed) OOMs the CLI process on the clinic machine. Packs are a documented untrusted-input
  channel ("moves between machines by email, USB or a shared clinic folder"), so a hostile or
  bloated pack can take down the console; if you model the sender as adversarial this is P1.
- Repro: `FCX_HOME=/tmp/… node -e "import('/…/core/pack.mjs').then(m => m.readPack('/tmp/fcx-bhunt-1e/packs/bomb.fcxext'))"`
  → succeeds, bomb.bin entry is 314,572,800 bytes; the zip on disk is 306,088 bytes. Expected:
  refuse absurd expansions (e.g. "this pack inflates to more than N MB — refusing").
- Fix: `zlib.inflateRawSync(raw, { maxOutputLength: MAX_ENTRY })` (verified in this sandbox that it
  throws `ERR_BUFFER_TOO_LARGE` instead of allocating), track a cumulative unpacked-bytes budget
  across entries, and bail out of `readPack` when the pack file exceeds a sane size (e.g. 512 MB).

## Improvements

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

<!-- PART:1f -->
# 1f — Vitals, alive, stats

Audit of `cli/src/commands/{vitals,doctor,alive,stats}.mjs` and `cli/src/core/{alive,stats}.mjs` (v3.3.1). All commands run as `FCX_HOME=/tmp/fcx-bhunt-1f timeout 25 node cli/src/index.mjs <args>`; scratch home and helper processes were removed afterwards. Stats aggregation itself (division, empty data, NaN) survived a battery of seeded edge events (corrupt lines, missing `at`, future dates, unknown kinds, nameless commands) without a single NaN/crash — the real problems are in the daemon pid-file lifecycle and vitals' environment assumptions.

## Bugs

### 1f-B1 [P1] Recycled pid is trusted: `fcx alive stop` SIGTERMs an unrelated process; status + vitals false-pass "running"
- File: src/core/alive.mjs:76-83 (pidIsRunning), :88-101 (isAliveRunning), :142-156 (stopAliveDaemon); also src/commands/vitals.mjs:204-217 (checkKeepalive)
- Status: VERIFIED
- Evidence: `pidIsRunning()` only checks that *some* process owns the pid (`process.kill(pid, 0)`, EPERM counted as alive). A pid file left by a crashed/rebooted daemon whose pid was since recycled by any other same-user process makes `isAliveRunning()` report the daemon as running. Consequences: (a) `alive status` prints a "Keepalive" card (with licence email and the "Pings the licence registry…" footer) for a process that is not fcx; (b) `vitals` reports `OK Keepalive running — pid N, every 10 min` (false pass); (c) **`fcx alive stop` sends SIGTERM to that unrelated process** — if the recycled pid belongs to, e.g., the clinic's workspace web server or another service running as the same user, the CLI kills it.
- Repro: `sleep 300 & SPID=$!` ; write `$FCX_HOME/alive.pid` = `{"pid":$SPID,...}`. Observed: `alive status` → "pid 6364 … Pings the licence registry every 10 minutes"; `vitals --offline` → `OK Keepalive running — pid 6364`; `alive stop` → `OK Keepalive stopped (pid 6364).` and the `sleep 300` process was dead (`kill -0 $SPID` fails). Expected: status/stop must verify the pid is *the keepalive child* before treating it as ours/signalable.
- Fix: store a process identity in alive.pid and verify it before acting. On Linux, save the child's `/proc/<pid>/stat` starttime (field 22) at start and compare before status/stop/kill; portable fallback: check `/proc/<pid>/cmdline` contains the `__alive-loop` marker (or use a command-line/argv check on other platforms). If identity does not match, treat the pid file as stale (clean, report off) and never signal the process. Same check belongs in `checkKeepalive` (vitals) so the health check cannot false-pass.

### 1f-B2 [P1] `fcx vitals` — and every command — hangs forever when FCX_HOME is on a filesystem whose mkdir answers ENOENT (e.g. /proc, sysfs, cgroupfs)
- File: src/commands/vitals.mjs:103 (checkHome: `fs.mkdirSync(FCX_HOME, {recursive:true})`), src/paths.mjs:23-26 (ensureDir, same call), src/core/stats.mjs:28 (appendLine → ensureDir)
- Status: VERIFIED
- Evidence: Node's `mkdirSync(..., {recursive:true})` spins indefinitely when the kernel's mkdir returns ENOENT for an existing parent (procfs does: `mkdir(2)` on `/proc/x` → ENOENT). Verified in isolation: non-recursive `mkdirSync("/proc/1f-nope")` fails instantly with ENOENT and shell `mkdir -p` fails instantly, but the recursive call never returns (10s+ of near-100% sys time). Because `checkHome` runs this call and vitals prints results only after all checks finish, `fcx vitals` prints the banner and then hangs; the documented "vitals never crashes" guarantee is broken — the audit harness `timeout 25` killed it (exit 124). Blast radius is bigger: `ensureDir()` is used by stats append/trackEvent, so *every* dispatched command hangs at exit (verified: `fcx stats` printed the full dashboard, then blocked; exit 124). A plain EACCES path fails fast — only ENOENT-answering filesystems trigger the spin, but a mistyped FCX_HOME (`FCX_HOME=/proc/...`, pointing into sysfs/cgroup mounts) or a dangling mount hits exactly this.
- Repro: `FCX_HOME=/proc/1f-nope timeout 25 node cli/src/index.mjs vitals --offline` → banner printed, then killed at 25s (exit 124). `FCX_HOME=/proc/1f-nope timeout 10 node cli/src/index.mjs stats` → dashboard printed, then killed at 10s (exit 124). Expected: an instant FAIL ("FCX home not writable") with exit 1.
- Fix: never call `mkdirSync(..., {recursive:true})` unbounded on user-controlled paths. In `ensureDir` (paths.mjs): if `statSync(dir)` shows an existing directory, return; otherwise build parents with an explicit bounded loop of non-recursive `mkdirSync` calls, and treat "mkdir child failed ENOENT while `statSync(parent)` succeeded" as a hard FcxError ("home path is on a filesystem that rejects creation") instead of retrying. Same guard for `checkHome` in vitals; keep the thrown error → FAIL mapping that already exists.

### 1f-B3 [P2] Orphan keepalive daemon when the pid-file write fails after spawn (uncontrollable via CLI)
- File: src/core/alive.mjs:125-137 (spawn → child.unref() → writePidFile)
- Status: VERIFIED
- Evidence: `startAliveDaemon` spawns the detached child *first* and writes alive.pid *after*. If the write throws (read-only home, disk full, ENOENT path), the command exits with the fs error — but the child is already running and no pid file exists. `alive status` then reports "Keepalive is off." and `alive stop` says "Keepalive is not running.", while the orphan pings the registry every N minutes until the machine reboots. There is also no `child.on("error")` listener, so an async spawn failure would surface as an uncaught exception.
- Repro: with a valid activation.json, `chmod 555 $FCX_HOME`, then `alive start` → stderr `EACCES: permission denied, open '.../alive.pid'`, exit 1; `pgrep -af __alive-loop` shows the child running; `alive status` → "Keepalive is off."; `alive stop` → "Keepalive is not running." Expected: no daemon left behind.
- Fix: write the pid file before spawning (or atomically rename a temp pid file after spawn and kill the child if the write/rename fails); wrap post-spawn failures in `try/finally { if (writeFailed) child.kill("SIGTERM"); }`; attach a `child.on("error")` handler that removes the pid file.

### 1f-B4 [P2] `vitals --offline` is not offline: the licence check still POSTs to the registry (up to 15s stall)
- File: src/commands/vitals.mjs:142-179 (checkLicence), :246-250 (flags.offline gates only the marketplace check)
- Status: VERIFIED
- Evidence: `--offline` skips only `checkMarketplace`. `checkLicence` always calls `verifyActivation` → `postActivation` → fetch with the 15s `REQUEST_TIMEOUT_MS`. A logging stub registry recorded `POST /api/activation/verify` during a `vitals --offline` run. On a blackholed/filtered clinic network this makes the "offline" health check wait up to ~15s before degrading to the warn, and on air-gapped machines the check can never be "ok" — contradicting the offline-first promise ("Network problems are warnings"; `--offline` documented as the way to skip network checks).
- Repro: `FCX_ORIGIN=http://127.0.0.1:43198 … vitals --offline` → registry log shows `POST /api/activation/verify`; output line `OK Device licence verified`. Expected: with `--offline`, no registry traffic (report the stored licence as "not re-checked (offline)" without network, like the marketplace check is skipped).
- Fix: in `run()`, when `flags.offline` is set, replace `checkLicence` with an offline variant: read the stored activation and report OK (stored, not verified) / WARN (no licence) without calling `verifyActivation`.

### 1f-B5 [P2] Any non-REVOKED registry error is reported as "The licence registry has no record of this device"
- File: src/commands/vitals.mjs:153-166 (checkLicence errCode branch)
- Status: VERIFIED
- Evidence: `checkLicence` maps *every* `json.ok === false` error code other than REVOKED to "The licence registry has no record of this device (fcx login with a new code)". Verified with a stub answering `{ok:false,error:"DEVICE_LIMIT"}`: vitals printed exactly that message — but DEVICE_LIMIT means the licence's device quota is exhausted, and the hinted remedy (`fcx login with a new code`) cannot fix it (same for auth/permission/server errors). Misleading guidance in the clinic's diagnostic command.
- Repro: stub registry returning `{"ok":false,"error":"DEVICE_LIMIT"}`; `FCX_ORIGIN=… vitals --offline` → `WARN The licence registry has no record of this device (fcx login with a new code)`. Expected: surface the actual error code (e.g. "Device limit reached — contact FocusCaseX support", reusing `FRIENDLY_ERRORS` from activate.mjs).
- Fix: map known codes through `FRIENDLY_ERRORS` and fall back to a generic "Registry rejected the licence check — <error> (HTTP N)" instead of asserting "no record".

### 1f-B6 [P3] SIGTERM wakes the daemon but it pings the registry one final time before exiting
- File: src/core/alive.mjs:263-300 (aliveLoop: `stop` checked only *after* `pingOnce()`; sleepMs wake at :265-278)
- Status: VERIFIED
- Evidence: on SIGTERM during the sleep, `wakeUp()` resolves the sleep and the loop jumps to `await pingOnce()` again — the `if (once || stop) return` check happens only after the ping. So `fcx alive stop` (and Ctrl+C on `alive run`) triggers one more registry POST and delays exit by the ping duration (up to 15s if the registry is slow), despite the comment "SIGTERM ends the sleep early so the loop can exit right away". alive.log evidence: pings at 18:00:55.779 (SIGTERM from `timeout` on `alive run`) and 18:00:56.368 (SIGTERM from `fcx alive stop`) — both fired *after* the stop signal, plus the same pattern at 17:53:55.394.
- Repro: start daemon against a logging registry; `alive stop`; observe one extra `POST /api/activation/verify` logged after the SIGTERM. Expected: exit without another ping.
- Fix: check `stop` immediately after `await sleepMs(...)` returns (before looping to `pingOnce`), e.g. move the ping to the end of the loop body or add `if (stop) return;` after the sleep.

### 1f-B7 [P3] `alive stop` on a daemon it cannot signal (EPERM) reports "not running" and deletes the pid file
- File: src/core/alive.mjs:142-156 (stopAliveDaemon), :76-83 (pidIsRunning EPERM → true)
- Status: STATIC
- Evidence: for a pid file whose process belongs to another user (daemon started under sudo on a shared clinic machine), `pidIsRunning` returns true (EPERM), but `process.kill(pid, "SIGTERM")` throws EPERM → caught → `stopped` stays false → output "Keepalive is not running." while `removePidFile()` still runs. The running daemon becomes undiscoverable (status now says off; a later `alive start` double-starts).
- Repro: (static) — requires a daemon owned by another user.
- Fix: distinguish EPERM: report "Keepalive running (pid N) but owned by another user — cannot stop" and keep the pid file; only remove it when the pid is provably dead.

## Improvements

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

<!-- PART:1g -->
# 1g — Serve, MCP, open, workbench, menu, config

Partition: src/commands/{serve,mcp,open,workbench,menu,config}.mjs (focuscasex 3.3.1).
Context read (not bug-hunted): out.mjs, paths.mjs, codes.mjs, market.mjs, core/config.mjs, help.mjs.
Note: `fcx mcp` in v3.3.1 is **not** a stdio server — it only prints pairing/setup text (help.mjs:431 documents it as such). The brief's "stdio framing / handshake" checks are N/A; nothing to fuzz. Probes: 6 (serve endpoints/traversal/EADDRINUSE/SIGINT; workbench list/show/install incl. malicious page path; config get/set; mcp; open endpoints + port handling).

## Bugs

### 1g-B1 [P2] `workbench show/install` crashes with TypeError on a bundle entry lacking name and id
- File: src/commands/workbench.mjs:167 (also :170 `e.name.slice`)
- Status: VERIFIED
- Evidence: `bundleGroups()` builds `name: nameFor(kind, e.id, e.name || e.id)`; `nameFor` returns `nameLookup.get(...) || fallback || id` — all `undefined` when an entry in `contents.extensions/capsules/templates/snippets` has neither `name` nor `id` (e.g. `{}`). `printWorkbenchDetail` then evaluates `e.name.length` → TypeError. Uncaught (not an FcxError), so the user gets a bare JS error and exit 1 instead of a hint.
- Repro: seeded catalog item `workbench:crashy` whose bundle has `"extensions":[{}]`; `FCX_HOME=... node src/index.mjs workbench show workbench:crashy` → `fcx: Cannot read properties of undefined (reading 'length')`, exit 1. Expected: graceful detail view or a clear "malformed bundle" error.
- Fix: coerce in `nameFor`: return `... || id || "(unnamed)"`, and in `printWorkbenchDetail` use `String(e.name || "(unnamed)")` before `.length`/`.slice`; same for the SNIPPETS group (`e.name || e.id`).

### 1g-B2 [P2] `config get/set` accept prototype-chain keys; `set` silently no-ops while reporting OK
- File: src/commands/config.mjs:39-50 (`defaultValueAt` uses `part in cursor`) and :143 (`setNested` call); interacts with src/core/config.mjs:156-175
- Status: VERIFIED
- Evidence: `part in cursor` matches inherited Object.prototype members, so `defaultValueAt("__proto__.toString")` returns the `toString` *function*, which slips past the "is a group of settings" object guard (:135). `setNested` then builds its patch with `patchCursor["__proto__"] = parent`, which triggers the `__proto__` setter instead of creating an own key — the spread in `writeConfig` copies nothing, so nothing is persisted, yet the command prints OK.
- Repro: `fcx config get __proto__.toString` → prints `function toString() { [native code] }` (expected: `Unknown key`). `fcx config set __proto__.toString 15` → `OK __proto__.toString = 15`, exit 0; config.json unchanged (expected: rejection). Verified in probe.
- Fix: walk with `Object.hasOwn(cursor, part)` in `defaultValueAt` (and `getNested` in core/config.mjs), and reject when the resolved default is not a plain object/scalar (i.e. also reject `typeof fallback === "function"`).

### 1g-B3 [P2] `config set` coerces numeric-looking values to numbers regardless of the key's type
- File: src/commands/config.mjs:54-60 (`parseValue` ignores the declared type), applied at :143
- Status: VERIFIED
- Evidence: `parseValue` converts anything `Number()` accepts. For string-typed keys this stores the wrong type: `config set appearance.accent 5` stores the *number* 5 (default `"blue"`); worse, `workspaceDir` set to a numeric string is stored as a number and `workspaceDir()` (core/config.mjs:102 `typeof cfg.workspaceDir === "string"`) then silently ignores it and falls back to the default — the user's setting does nothing.
- Repro: `fcx config set appearance.accent 5 && fcx config get appearance.accent` → `5` (number, expected `"5"`); persisted in config.json. Verified in probe.
- Fix: pass the default's type to `parseValue` and coerce only to the matching type (boolean→bool, number→number, string→keep the raw string); reject type mismatches with a hint instead of silently storing.

### 1g-B4 [P2] Ctrl+C on the menu's "Host LAN mirror" kills the whole console
- File: src/commands/serve.mjs:179-188
- Status: STATIC
- Evidence: `shutdown()` always runs `server.close(() => process.exit(0))` + the 500 ms exit timer. `open.mjs:365-368` deliberately checks `if (!process.env.FCX_MENU)` so that, when launched from the console menu (menu.mjs:270 sets `FCX_MENU=1`, and menu.mjs:204 advertises "runs until Ctrl+C"), Ctrl+C stops only the server and hands control back. `serve.mjs` has no such branch, so Ctrl+C in the menu's LAN-mirror pane terminates the entire console process.
- Fix: mirror open.mjs — on shutdown close the server (plus `closeAllConnections`) and call `process.exit(0)` only when `!process.env.FCX_MENU`.

### 1g-B5 [P2] Malformed percent-encoding in `/api/workbenches/<id>` answers 502 with a raw internal error
- File: src/commands/serve.mjs:129 (and :144-146 catch-all; same pattern in src/commands/open.mjs:294)
- Status: VERIFIED
- Evidence: `decodeURIComponent(wb[1])` throws `URIError` for e.g. `%zz`; the generic catch converts *every* handler error into a 502 with `err.message` echoed to the client. A malformed request path is a client error — it should be 400 with a sanitized message, not a server-failure status.
- Repro: `curl -s --path-as-is http://127.0.0.1:4720/api/workbenches/%zz` → HTTP 502, body `{"ok": false, "error": "URI malformed"}` (observed on both serve and open probes).
- Fix: wrap the decode in try/catch and respond `json(res, 400, { ok:false, error: "Bad workbench id encoding" })`; keep 502 only for upstream bundle-fetch failures.

### 1g-B6 [P2] A single bad starter-page path aborts the install mid-write, leaving a partial directory
- File: src/commands/workbench.mjs:272-279 (`installWorkbenchBundle` page loop, no per-page error handling)
- Status: VERIFIED
- Evidence: the traversal guard itself works — `safeJoin` throws `Refusing to write outside ...` for `{"path":"../../evil.txt"}` and nothing escapes baseDir (probe: no `/tmp/evil.txt` created). But the throw happens *after* `workbench.json` and earlier pages were already written, with no pre-flight validation and no per-page catch: the user gets exit 1, an error card, and a half-populated install dir (probe: `workbench.json` + `pages/pages/hello.md` present, no banner/checklist output at all).
- Repro: bundle with pages `["pages/hello.md", "../../evil.txt"]`; `fcx workbench install <id> --dir /tmp/x` → `fcx: Refusing to write outside /tmp/x/pages — check the bundle paths.`, exit 1, partial `/tmp/x` left behind.
- Fix: pre-flight all page/theme/ref destinations through `safeJoin` before writing anything (fail fast with the offending path), or wrap each page write in try/catch and report it as a WARN checklist row instead of aborting.

## Improvements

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

<!-- PART:1h -->
# 1h — Registry client, paths, core config

## Bugs

### 1h-B1 [P1] Malformed or non-conforming published grant is reported as REVOKED
- File: src/registry.mjs:173-174 (verifyDevice), root at src/registry.mjs:113-132 (fetchGrant — no response validation)
- Status: VERIFIED
- Evidence: `verifyDevice` does `if (!grant) return { verdict: "unknown" }; if (grant.status === "active") return { verdict: "ok", grant }; return { verdict: "revoked" };` — anything truthy whose `status` is not exactly `"active"` (missing field, `{}`, an array, a typo'd status, `"ACTIVE"` — case-sensitive compare) is labelled **revoked**, the strongest possible verdict. `fetchGrant` validates nothing about the parsed body.
- Repro:
  - `FCX_HOME=/tmp/fcx-bhunt-1h FCX_REGISTRY_PAGES=http://127.0.0.1:8765 node …/index.mjs status` with a test server answering `GET /grants/<sha256>.json` with `{}` (HTTP 200 JSON) → `fcx status` prints "This device was revoked by the owner — run fcx login with a new code." and exits 1.
  - Grant `{"status":"ACTIVE","plan":"practice"}` → also verdict `revoked`, exit 1 (case-sensitive `===`).
  - Control: `{"status":"active"}` → `registry: "ok"`, exit 0. So the projection publishing `{}` (empty build), a renamed status value, or any casing drift turns a paying clinic's device "revoked"; `fcx login` on that machine then forces a full re-activation.
- Fix: in `fetchGrant`, only accept a plain object with a string `status` (`return null`/throw FcxError otherwise). In `verifyDevice`, normalize: `const s = String(grant.status || "").toLowerCase(); if (s === "active") ok; else if (s === "revoked" || s === "suspended") revoked; else unknown;` — malformed data must degrade to "unknown", never "revoked".

### 1h-B2 [P2] verifyDevice swallows the failure cause; fcx status misreports HTTP errors as "network error"
- File: src/registry.mjs:170-177 (catch converts every FcxError into bare `{ verdict: "unreachable" }`); symptom surfaces in src/commands/status.mjs:120-128 / 160-168 whose `check.httpStatus !== undefined` branch is dead code
- Status: VERIFIED
- Evidence: `fetchGrant` throws precise errors (`registry pages answered HTTP 500`, `answered with something unreadable`) but `verifyDevice`'s `catch { return { verdict: "unreachable" }; }` discards them, and returns no `httpStatus`/`err` fields. `status.mjs` was written expecting them.
- Repro: same harness, grant endpoint answers HTTP 500 → `fcx status` prints `WARN  Licence service unreachable — status not checked.  (network error)` — factually wrong (the network was fine; the registry answered 500). Same for a 200-with-HTML mirror. A clinic self-hosting a mirror cannot tell misconfiguration from outage.
- Fix: in `verifyDevice`, change the catch to `catch (err) { return { verdict: "unreachable", err, httpStatus: err && err.httpStatus }; }` (attach `httpStatus` on the FcxError in `fetchGrant` too), so status.mjs's existing `check.httpStatus`/`check.err` branches light up instead of the generic "network error" note.

### 1h-B3 [P2] Settings and pending-activation writes are not atomic (no tmp+rename, no fsync)
- File: src/core/config.mjs:68-78 (writeStoredConfig), src/registry.mjs:59-73 (savePendingRequest)
- Status: STATIC
- Evidence: both do a single in-place `fs.writeFileSync`; there is no `renameSync`/`fsyncSync` anywhere in src (grep confirms). A crash/power-loss mid-write leaves a truncated `config.json` or `pending-request.json`. Config readers "forgive" corruption by silently falling back to defaults (workspaceDir, setupDone lost — the setup wizard re-runs), and `readPendingRequest()` returning null means `fcx login --resume` can never resume a request whose secret was half-written (the owner already approved it in the console).
- Fix: write to `path.join(FCX_HOME, "<name>.tmp")`, `fs.writeFileSync(tmp…)`, then `fs.renameSync(tmp, file)` (atomic on POSIX and Windows same-volume); optionally `fs.fsyncSync` on the tmp fd first. Same treatment for the other FCX_HOME JSON writers that share this pattern (store.mjs, installed.mjs, stats.mjs are sibling files outside this partition).

### 1h-B4 [P3] fetchSnapshot returns any parsed JSON body unvalidated
- File: src/registry.mjs:181-185 (fetchSnapshot)
- Status: VERIFIED (shape tolerance probed directly)
- Evidence: probe server returned `"just a string"` / `[]` for `/snapshot.json` → `fetchSnapshot()` returns them verbatim (`snapshot: just a string`). Today the only caller (login.mjs `planTiers`) guards with `snap.plans.tiers`, so nothing breaks — but this is an exported API, and the focus item "response validation before use" is unmet.
- Fix: `if (!json || typeof json !== "object" || Array.isArray(json) || !json.plans) return null;`

## Improvements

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

<!-- PART:1i -->
# 1i — TUI primitives (screen, ansi, box, banner, table)

Partition audited: src/ui/screen.mjs, ui/ansi.mjs, ui/box.mjs, ui/banner.mjs, ui/table.mjs (+ call-site context in ui/menu.mjs, ui/prompt.mjs, commands/*). Verification method: unit scripts importing the ui modules directly (/tmp/fcx-bhunt-1i/*.mjs), real-pty CLI runs via `script`, and code reading. No files under /home/z/my-project/cli were modified.

## Bugs

### 1i-B1 [P1] table() maxWidth contract broken — rendered table is always 4 columns wider than the cap; several tables pass no cap at all
- File: src/ui/table.mjs:62-69 (shrink loop caps only the *content* width) and :76 (`box(..., { width: totalW() })`)
- Status: VERIFIED
- Evidence: the shrink loop stops when `totalW() > maxW`, but `box()` then adds its chrome: 2 borders + 2×1 padding (default `pad: 1`), so the rendered line is `totalW() + 4` wide. Any table whose natural width hits the cap renders `maxWidth + 4` columns. Worse, three real call sites pass **no** maxWidth: stats.mjs:129 ("Top commands"), config.mjs:89, alive.mjs:108 — those tables are unbounded.
- Repro:
  - `FCX_HOME=/tmp/fcx-bhunt-1i node index.mjs install list` inside a real 80-col pty (`script -q -c "stty cols 80 rows 24; ..."`) → the 4 table lines measure **82** visible columns (maxWidth = 80−2 = 78 → 78+4 = 82 > 80). Every line wraps; all box borders break.
  - `FCX_HOME=/tmp/fcx-bhunt-1i node index.mjs stats` with one long-named command seeded in stats.jsonl → "Top commands" box renders **106** wide (no maxWidth) and "Recent activity" box renders **100** wide (maxWidth 96, +4 chrome) — wraps in an 80-col terminal.
  - Unit: `/tmp/fcx-bhunt-1i/width-tests.mjs` case 2 → rendered 82 for a 80-col intent.
- Fix: apply the cap to the *rendered* width: loop while `totalW() + 2 * pad + 2 > maxW` (or pass a shrink target of `maxW - 4`). Additionally pass a terminal-derived maxWidth from stats.mjs:129, config.mjs:89, alive.mjs:108 (install.mjs:82 already tries; its intent becomes correct once the +4 is accounted).

### 1i-B2 [P2] Screen.render ignores terminal geometry — no clip to `output.columns`, no clamp to `output.rows`; one bad frame desyncs the diff-paint forever
- File: src/ui/screen.mjs:151-174
- Status: VERIFIED
- Evidence: render() paints `cursor.moveTo(i+1, 1) + clearLine + frame[i]` for every line unchanged-by-length assumptions. A line wider than the terminal wraps (consuming extra rows), and a frame taller than the screen emits `moveTo` past the last row — the terminal scrolls/clamps, so every subsequent absolute-positioned frame lands on shifted rows with no self-correction (diff only repaints *changed* lines).
- Repro: `/tmp/fcx-bhunt-1i/screen-tests.mjs` — fake TTY with `columns: 20` receives an unclipped 50-char line (true); fake TTY with `rows: 5` receives `moveTo` row 8 for an 8-line frame. Reachable today: setup.mjs:251 renders the 42-col `bannerBig()` unguarded (< 44-col terminal wraps it), and long menu item label + note exceeds narrow widths in ui/menu.mjs:53-56.
- Fix: clip each line with `truncate(line, this.cols)` before painting (ellipsis-free clip to cols) and clamp/window the frame to `this.rows`; if the frame can't fit, repaint from a known scroll state (e.g., clear + full paint) instead of absolute diffs.

### 1i-B3 [P2] charWidth misses common wide ranges and counts combining marks as 1 cell — misaligned table/box columns
- File: src/ui/ansi.mjs:64-83 (`charWidth`), consumed by `visibleWidth` (:86) and `truncate` (:95)
- Status: VERIFIED
- Evidence: `visibleWidth("🚀") === 1` (U+1F680 is outside every covered range; Unicode East Asian Width = Wide, terminals render 2 cells); `visibleWidth("e\u0301") === 2` (combining acute renders 0 cells). Uncovered ranges include U+1F680–U+1F6FF (transport/symbols), U+1FA70–U+1FAFF, U+1F004/U+1F0CF, and CJK Extension B+ (U+20000+). A catalog item whose name contains 🚀 shifts that row's remaining columns and the right border by one cell relative to other rows (width-tests.mjs case 6 shows the border code-unit offsets diverge).
- Fix: add the missing wide ranges; return width 0 for combining marks (U+0300–U+036F and general Mn), variation selectors (U+FE00–FE0F) and ZWJ (U+200D). Keep it a flat range table so `truncate` stays fast.

### 1i-B4 [P3] box() never truncates content to an explicit `width`, and the title line overflows ultra-narrow boxes
- File: src/ui/box.mjs:39-41 (rows are only padded, never clipped: `padTo(row, inner)` returns overlong rows unchanged) and :33-35 (title line)
- Status: VERIFIED
- Evidence: `box(["This unbroken string is much wider..."], { width: 20 })` renders a 66-wide middle row against 24-wide top/bottom borders. With `box(["hi"], { title: "Device licence", width: 1 })` the three lines measure 7/6/5 — the title branch's `Math.max(1, ...)` floors make the title line wider than the declared box whenever `innerTotal < 5`.
- Repro: /tmp/fcx-bhunt-1i/width-tests.mjs cases 3-4 (line widths printed per width).
- Fix: when an explicit `width` is set, clip rows with `truncate(row, inner)` instead of `padTo` (or document width as fit-only and grow the box). For the title, enforce a minimum `innerTotal` of 6 when `titleRaw` is set (or omit the title when it can't fit) so all lines stay aligned.

### 1i-B5 [P3] Style leak: anything that injects RESET inside a box title kills the accent for the rest of the title line
- File: src/ui/box.mjs:32-35 — the whole `╭─ title ───╮` string is wrapped in one `border(...)` accent paint; `truncate()` appends RESET before the ellipsis (:122) and a caller-supplied styled title carries its own RESET.
- Status: VERIFIED
- Evidence: with `FCX_FORCE_COLOR=1`, `box(["body"], { title: "A very long workspace title that must be clipped", accent: true, width: 20 })` emits `ESC[38;5;33m ╭─ A very long works ESC[0m … ─╮ ESC[0m` — the ellipsis and trailing dashes render in the default color, not accent blue. Same with a pre-styled (e.g. dim) title.
- Fix: paint border segments separately: `border("╭─ ") + shown + border(" " + "─".repeat(dashes) + "╮")`, so resets inside the title cannot bleed into the border.

### 1i-B6 [P3] Screen.enter() is not failure-atomic — a mid-enter throw strands alt screen + raw mode + hidden cursor
- File: src/ui/screen.mjs:48-81
- Status: STATIC
- Evidence: enter() writes altEnter/hide/clear, sets raw mode, then registers listeners; if `readline.emitKeypressEvents` or `input.on("keypress")` throws, `_active` is still false, so the idempotence guard in exit() (`if (!this._active) return`, :85) refuses to restore — terminal left in raw mode inside the alt buffer with the cursor hidden. Probability is low on real TTYs (the try/catch'd steps are the throwing-prone ones), so this is a robustness gap rather than a live crash.
- Fix: after the initial write, wrap the remainder in try/catch; on failure, best-effort restore (`setRawMode(false)` in a catch, write `altExit()+show()`) and rethrow. (Context checked: all current view call sites — ui/menu.mjs, ui/prompt.mjs, commands/setup.mjs, commands/marketplace.mjs, commands/menu.mjs — do use try/finally around their loops, so call-site coverage is otherwise good.)

## Improvements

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

<!-- PART:1j -->
# 1j — Prompt/menu + cross-cutting sweep

> Persisted by the coordinator from agent 1j's final message (agent's sandbox tool session broke before it could write this file). All findings below were produced by agent 1j; statuses as reported.

## Bugs

### 1j-B1 [P1] `fcx login` crashes: verifyDevice is not defined
- File: src/commands/login.mjs:81
- Status: VERIFIED
- Evidence: login.mjs calls `verifyDevice` but never imports it from registry.mjs. On any device holding a stored licence, interactive `fcx login` crashes with `ReferenceError: verifyDevice is not defined`. The setup wizard step 3 silently degrades to "Sign-in is not available" (same root cause).
- Repro: FCX_HOME containing a licence file, run `fcx login` -> ReferenceError.
- Fix: add the missing import of `verifyDevice` from ../registry.mjs in login.mjs.
- Note: same bug independently found by agent 1b (1b-B1). Fix once.

### 1j-B2 [P1] Menu action output unreadable: runPlain re-enters alt screen before the pause
- File: src/ui/screen.mjs:226-234
- Status: VERIFIED
- Evidence: Screen.runPlain leaves the alt screen, runs the action, then re-enters the alt screen BEFORE the "Done — enter to continue" pause. PTY byte capture shows output sandwiched between `\x1b[?1049l`@841 and `\x1b[?1049h`@5210 — users can never read vitals/status/help results or in-menu error cards from the console.
- Repro: PTY capture of menu -> run action.
- Fix: pause BEFORE re-entering the alt screen (keep the main screen until the user presses enter).
- Note: screen.mjs is owned by fix agent 2-i.

### 1j-B3 [P2] Error mid-spinner leaves the terminal cursor hidden
- File: src/commands/install.mjs:157-158 (no try/finally); index.mjs main().catch never restores the terminal
- Status: VERIFIED
- Evidence: spinner starts (`\x1b[?25l`), throws before stop; `process.exit(1)` leaves the cursor hidden and a stuck spinner line. index.mjs main().catch does not restore the terminal either.
- Repro: trigger an install failure mid-spinner; byte capture shows `\x1b[?25l` with no matching `\x1b[?25h`.
- Fix: wrap spinner usage in try/finally at call sites; add a global cursor-show safety net on exit (screen/out layer).
- Note: call-site fix owned by 2-d; spinner internals + global safety net by 2-j / 2-i.

### 1j-B4 [P2] `fcx uninstall --yes` works but is documented nowhere
- File: src/help.mjs (HELP_UNINSTALL)
- Status: VERIFIED
- Evidence: `fcx uninstall --yes` works (uninstall.mjs:110) but help.mjs HELP_UNINSTALL omits it; the only text mentioning `--yes` is an unreachable fallback.
- Repro: `fcx help uninstall` — no --yes documented; `fcx uninstall --yes` runs.
- Fix: document --yes in HELP_UNINSTALL. (Owned by 2-a.)

### 1j-B5 [P2] Two diverged color gates
- File: src/out.mjs:4 vs src/ui/ansi.mjs:20-23
- Status: VERIFIED
- Evidence: out.mjs computes color enabled statically at import (ignores FCX_FORCE_COLOR); ansi.mjs computes dynamically (FORCE beats NO_COLOR). Under FCX_FORCE_COLOR=1 a single run mixes painted and plain output.
- Repro: `FCX_FORCE_COLOR=1 fcx status` — mixed output.
- Fix: one shared color gate (single implementation, others import it). (Owned by 2-a; ansi.mjs side stays.)

### 1j-B6 [P2] Ctrl+C / exit-code inconsistency across interactive surfaces
- File: menu root=0 (VERIFIED); prompt cancel=1; serve/open handlers=0; everything else=SIGINT death
- Status: VERIFIED (partial)
- Evidence: inconsistent policy: menu root exits 0, prompt cancel exits 1, serve/open handlers exit 0, other interactive commands die by SIGINT default without terminal restore.
- Fix: adopt one policy (interactive cancel -> restore terminal, print "Cancelled.", exit 0; document it) and apply consistently. (Serve/open parts owned by 2-g; prompt parts by 2-j.)

### 1j-B7 [P2] stdin EOF -> process.exit(0) masks abnormal termination
- File: src/ui/screen.mjs:73-78
- Status: STATIC
- Evidence: on stdin EOF screen.mjs calls process.exit(0) directly, bypassing finally blocks and callers' error paths (masks abnormal termination in scripts).
- Fix: surface EOF to the caller (throw or resolve with a distinct state) instead of a bare exit 0; if exiting, restore terminal first. (Owned by 2-i.)

### 1j-B8 [P3] ui/menu.mjs: empty-list down-arrow sets index=-1
- File: src/ui/menu.mjs:85
- Status: STATIC
- Evidence: ui/menu.mjs has a duplicate of the step-index logic that diverged from prompt.mjs's correct stepIndex; on an empty list, down-arrow sets index=-1.
- Fix: reuse prompt.mjs stepIndex or clamp bounds. (Owned by 2-j.)

### 1j-B9 [P3] Help says "q quits" but q in submenus only steps back
- File: src/help.mjs / src/ui/menu.mjs
- Status: STATIC
- Fix: align help text with actual behavior (or make q quit from top level only, documented). (Owned by 2-a for text.)

### 1j-B10 [P3] activate.mjs askHidden has no EOF/close handler
- File: src/commands/activate.mjs
- Status: STATIC
- Evidence: Ctrl+D mid-password is silently dropped; prompt waits forever.
- Fix: handle stdin EOF/close like prompt.mjs does (fail fast with a clear message). (Owned by 2-c.)

## Improvements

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

## Deduplicated duplicates

| Dup pair | Resolution |
|---|---|
| 1b-B1 = 1j-B1 | `verifyDevice` missing import in login.mjs — counted once, fix owned by 2-b |
| 1c-B2 = 1j-I6 | dead `run()` in activate.mjs posting plaintext password — fix owned by 2-c (delete) |
| 1a-B3 = serve port validation | empty `--port=` value — guard implemented in serve/open (2-g), parseArgs unchanged |

## Checked-clean areas (refuted or verified healthy)

- No path traversal in serve/open HTTP routes (JSON-only API; traversal probe returns a clean 404) — agent 1g.
- No shell injection in URL opening (arg-array spawn, no shell) — agent 1g.
- `versionGt` handles 3.10 vs 3.9 correctly (bug is only the `v`-prefix / pre-release cases) — agent 1d.
- Stats day/month aggregation math clean under seeded edge events — agent 1f.
- Exit-code battery, NO_COLOR handling and menu terminal restore otherwise consistent — agent 1j cross-cutting sweep.
- error-code chain 401/403 mapping, licence file mode 0600, password never sent plaintext (pbkdf2) — agents 1b/1c.
- safeJoin lexical traversal guard works for pack install paths (residual: pre-existing symlinks, see 1h-I5) — agents 1e/1g.

## Fix outcome (batch 2)

| Fix agent | FIXED | PARTIAL | SKIPPED | APPLIED (improvements) |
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

Details in each fix log; residual cross-file notes were resolved by the coordinator before release.
