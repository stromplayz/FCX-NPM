# 2c fix log

Partition: activate.mjs, device.mjs, status.mjs, codes.mjs, core/device.mjs.
All fixes verified against a scratch mock (origin :8931, registry pages :8932, `/tmp/fcx-fix-2c/mock.mjs`), fake codes only. `node --check` passed on every edited file; full-tree import of index.mjs clean at final verification.

## Bugs

### 1c-B1: FIXED — waitForActivationDecision (commands/activate.mjs:233-268) aborts the poll on permanent contract errors
- New PERMANENT_POLL_ERRORS set: BAD_REQUEST, BAD_CREDENTIALS, BAD_CODE, DEVICE_REVOKED, registry-not-configured → returned immediately as `{ok:false, error}` so the FRIENDLY_ERRORS render path fires. NOT_FOUND unchanged (already terminal). Unfamiliar `ok:false` codes tolerated for 3 identical repeats, then stop. DEVICE_LIMIT deliberately keeps polling (the owner can free a device slot while the request is pending) — follows the task's enumerated list, not the audit's "all of FRIENDLY_ERRORS".
- Live: mock answering `registry-not-configured` / `DEVICE_REVOKED` / `NOT_FOUND` on the status poll → exactly ONE poll (baseline pre-fix: 4 polls, exit 124, "still waiting for approval (0 min)…"), friendly message, exit 1. Unfamiliar `INTERNAL_SERVER` → abort after 3 polls in 16 s (was: full 20-min window). Unit: permanent abort in 37 ms; pending→`{pending:true,timeout:true}` path intact (1550 ms with maxMs 1500).
- login.mjs side of the consequence rendering is 2-b's file and already aligned at verification time (their handleDecision looks up FRIENDLY_ERRORS; exit 1 on contract errors per their 1b-B8 note).

### 1c-B2 (= 1j-I6): FIXED — dead run() deleted from commands/activate.mjs
- Confirmed unreachable before deleting: index.mjs has no `commands/activate.mjs` import and aliases `activate`→`login` (index.mjs:68); grep shows zero callers. Deleted run(), the plaintext-password POST body, REQUEST_NOTE, and the now-unused imports (fs/os/path/crypto/parseArgs/COMMAND_HELP/FCX_HOME/savePendingRequest/readPendingRequest). The module remains the shared client library; every name imported elsewhere (login.mjs: activationOrigin/postActivation/waitForActivationDecision/handleDecisionResult/FRIENDLY_ERRORS/normalizeCode/askVisible/askHidden; vitals.mjs: FRIENDLY_ERRORS/verifyActivation; core/alive.mjs: activationOrigin/postActivation) is still exported. `fcx activate --help` → login help, exit 0.

### 1c-B3: FIXED — no more stray `undefined` lines from handleDecisionResult (commands/activate.mjs:44/64/72)
- All three `console.log(statusLine(...))` wrappers replaced with bare statusLine calls. Unit-tested every branch (approved / denied / ok:false / pending): exactly one ERR/WARN line, no "undefined".
- Note: the primary ask was "make statusLine always return a string" — statusLine lives in out.mjs (unowned; owned by 2-a per 1j-B5). In-my-file fix = remove the wrappers; coordinator note below for the one-line `return line;` hardening in out.mjs. The live twin (login.mjs) was already fixed bare by 2-b at verification time.

### 1c-B4: FIXED — machineUuid (core/device.mjs:24-66) fails with a clear FcxError, not a raw fs crash
- ensureDir + write wrapped in try/catch → `FcxError("cannot write device identity: <reason>", "Check that the FocusCaseX home directory is writable (FCX_HOME).")`. Comment "deviceInfo() itself never throws" updated to the new contract (deviceInfo throws exactly this one clear error; all probes still swallow their own failures).
- Live: file-as-FCX_HOME login → `fcx: cannot write device identity: Cannot create directory … — a file already exists at that path.` + hint, exit 1 (was: raw EEXIST after credentials). `fcx device` on the same home → `Could not read this machine's identity — cannot write device identity: …`, exit 1.

### 1c-B5: FIXED — BAD_REQUEST added to FRIENDLY_ERRORS (commands/activate.mjs:180)
- Copy: "The activation request was incomplete — re-run fcx login and fill every field." All five frozen-chain codes now have friendly copy. Live: mock 400 BAD_REQUEST → friendly line, exit 1.
- Note: the task said "in codes.mjs", but FRIENDLY_ERRORS lives in commands/activate.mjs; codes.mjs is the install-code module (audited clean in 1c.md — installCode/itemCode/codeBody/resolveItem all pass spec checks) and holds no error map, so it was left unchanged.

### 1c-B6: FIXED — approved path keeps the approval when the licence save fails (commands/activate.mjs:31-56)
- saveActivation wrapped in try/catch. On failure: WARN "Approved — but the licence could not be saved on this machine." + resume hint, pending request KEPT (clearPendingRequest only on success), returns false. On success: unchanged (pending cleared, trackEvent, licence card, 0600 perms).
- Unit: read-only home (chmod 555) → WARN + hint + pending-request.json kept + no undefined; good home → licensed + pending cleared + mode 0600.
- The live twin in login.mjs `finishActivation` (currently ~line 234, unwrapped) is 2-b's copy of the same bug — coordinator note.

### 1c-B7: FIXED — status.mjs unreachable render shows the real cause (commands/status.mjs:55-93, 132-137, 173-176)
- Dead `check.httpStatus`/`check.err` branches replaced with `unreachableReport()`, which renders the registry client's `err`/`cause`/`httpStatus` when present and "connection failed" only as a last resort. HTTP answers render "The registry answered with an error — status not checked." Live: grant endpoint 500 → `WARN The registry answered with an error — status not checked. (registry pages answered HTTP 500)`, exit 0; HTML-200 → "(registry pages answered with something unreadable)". Root cause (verifyDevice swallowing err) was fixed by 2-h and landed mid-session; my display consumes their `cause`/`httpStatus`/`err` fields as requested.

### 1c-B8: FIXED — checkedAt stamped after the registry round-trip (commands/status.mjs:105-107)
- Early-exit branch (no licence) stamps at print time; the licensed path stamps right after `checkRegistry()` returns, before both the card and `--json`. Live: 3 s-delayed grant → wall clock 3107 ms, JSON checkedAt ≈ start+3.1 s (was: stamped pre-call).

### 1j-B10 (assigned extra): FIXED — askHidden EOF/close handled (commands/activate.mjs:124-185)
- `end`/`close` listeners plus raw `\u0004` (Ctrl+D in raw mode) → fail fast with `FcxError("Input ended before a value was entered.", "Run the command again.")`. askVisible's TTY readline path gets a matching catch so a closed stream can never hang or print a raw readline error. PTY-verified: Ctrl+D mid-password → `fcx: Input ended before a value was entered.` + hint, exit 1, no hang.

### 1j-B6 (activate.mjs part, assigned extra): FIXED — interactive cancel = restore + "Cancelled." + exit 0
- askHidden raw-mode Ctrl+C (`\u0003`): finish() restores cooked mode/pauses stdin, prints "Cancelled.", exit 0. askVisible TTY path installs a readline SIGINT handler with the same behavior. PTY-verified: raw Ctrl+C byte during the password prompt → `Cancelled.`, exit 0.
- (EOF is deliberately exit 1 — abnormal input end — matching the 1j sweep's login-EOF=1 battery.)

### 1h-B1 display side (assigned extra): FIXED — malformed grant never reads as REVOKED (commands/status.mjs:20-53, 110-120, 152-158)
- checkRegistry uses the registry client's verdict as the single source of truth and now handles the `invalid` verdict 2-h added: card line "invalid record", message "The registry's licence record for this device is invalid — the stored licence stands." + cause detail + mirror-attention hint, exit 1, `--json` carries `registry:"invalid"` + `cause`. Live matrix: grant `{}` → invalid, exit 1 (was REVOKED); `{"status":"ACTIVE"}` → ok (case handled by 2-h's registry.mjs); `revoked` → REVOKED, exit 1; 404 → unknown + "(the registry has no grant for this device)", exit 1. Piped and card views share the same verdicts/exit codes.

### 1h-B2 display side (assigned extra): FIXED — covered by the 1c-B7 work above
- 2-h's verifyDevice now returns `cause`/`httpStatus`/`err` (verified present in registry.mjs at fix time); status.mjs renders them in TTY and piped modes and forwards them into `--json`.

## Improvements

### 1c-I1: APPLIED — duplicated device-identity/licence-store code retired (commands/activate.mjs)
- Deleted the verbatim machineUuid/deviceUuidPath/deviceInfo copies and the saveActivation/readActivation/activationPath copies; core/device.mjs is now the single machineHash definition (comments updated); activate.mjs imports saveActivation from core/store.mjs. All external importers (login.mjs, vitals.mjs, core/alive.mjs) verified still working end-to-end.

### 1c-I3: APPLIED (activate.mjs side) — the `\r waiting…` onWait lived only in the deleted run(); login.mjs side (`sec > 0 && sec % 30 === 0`) already fixed by 2-b at verification time.

### 1c-I4: APPLIED — FRIENDLY_ERRORS.NOT_FOUND (commands/activate.mjs:186): "The request is no longer in the owner's console — it may have been cleared. Send it again with fcx login." Live NOT_FOUND poll renders this (also upgrades login.mjs rendering without touching that file).

### 1c-I5: APPLIED — status.mjs distinguishes a pre-deviceId licence (commands/status.mjs:66-72): `!rec.deviceId` → "This stored licence predates device registration — run fcx login to refresh it." (derived display-side, no registry dependency). Other unknown keeps the no-record message plus the client's cause in a dim detail line.

### 1c-I7: APPLIED — machineUuid first-writer-wins (core/device.mjs:42-52): exclusive create (`flag: "wx"`), EEXIST → adopt the file's value; empty-file case still persists. Verified: 6 parallel processes on a fresh home converged on ONE uuid, mode 0600; existing uuid preserved.

### 1c-I8: APPLIED — postJson distinguishes a hung service (commands/activate.mjs:158-165): TimeoutError/AbortError → "The activation service did not answer within 15 s." + FCX_ORIGIN hint (code-verified; live repro of a 15 s hang not run).

### 1c-I2, 1c-I6: SKIPPED — both live in login.mjs (2-b's file): dead handleDecisionResult import still present there (harmless; export kept in activate.mjs for compatibility); piped-login trusted-device shortcut not implemented.

### codes.mjs: SKIPPED (no change) — audited clean in 1c.md; helpers re-verified against spec; it holds no FRIENDLY_ERRORS map (see 1c-B5 note).

## Coordinator notes
- **login.mjs 1c-B6 twin still open**: `finishActivation` (login.mjs, currently ~line 234) calls saveActivation unguarded — a licence-save throw on the LIVE approved path loses the approval (raw fs error, pending request left behind). Recommend 2-b applies the same try/catch + keep-pending treatment as commands/activate.mjs:31-56.
- **out.mjs hardening (1c-B3 primary ask)**: one-line `return line;` at the end of statusLine would make any future `console.log(statusLine(...))` harmless. out.mjs is 2-a's file; all current wrappers in my files and login.mjs are gone.
- **status exit-code parity**: `fcx status` on an unconfigured home prints "Not activated — run fcx login." and exits 0 — preserved as-is (1c.md's own verification calls that a normal state; the task brief's "exit 1" differs, no change made under no-regression).
- **login.mjs checkStoredDevice vs verdict "invalid"**: 2-b's current code treats any non-reached verdict as fail-then-fresh-sign-in, so "invalid" falls into the generic "did not confirm" branch — acceptable, but a dedicated line ("the registry's record is unreadable — try again later") would mirror status.mjs.
- **core/store.mjs comment staleness**: header still says "Same file layout and behavior as commands/activate.mjs" — the duplicates are gone now; activate.mjs imports from core/store.mjs. One-line comment fix, 2-h's file.
- **DEVICE_LIMIT poll policy**: intentionally NOT in the immediate-abort set (owner can free a slot mid-window); flagged here so a future "abort on everything" change is a conscious one.
- Transient parallel-edit breakage observed mid-session (core/config.mjs briefly missing `setNested` while commands/alive.mjs imported it → import-time SyntaxError) was fixed by the owning agent before final verification; final full-tree import is clean.
- Verification scratch (reusable): /tmp/fcx-fix-2c/ — mock.mjs (origin :8931 + pages :8932, PAGES_MODE/… switched by env or fake code), htest.mjs/b6fail2.mjs (handleDecisionResult), PTY runs via `script -qec` with FCX_NON_INTERACTIVE=1. No real credentials used anywhere.
