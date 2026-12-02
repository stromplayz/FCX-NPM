# 2b fix log

Scope: `src/commands/setup.mjs`, `login.mjs`, `logout.mjs`, `whoami.mjs`. All repros used `FCX_HOME=/tmp/fcx-fix-2b`, fake credentials/codes only, and a scratch mock activation console (modes: verify-ok / verify-revoked / deny / approve / registry-not-configured) on unique localhost ports. `node --check` passes on all four files (Node v24.22.3).

## Bugs

### 1b-B1 (= 1j-B1): FIXED — login.mjs:33 adds `verifyDevice` to the `../registry.mjs` import. PTY repro (stored licence + verify-ok mock): interactive `fcx login` prints "Licence verified / Welcome back", zero ReferenceError occurrences, exit 0. Was: `ReferenceError: verifyDevice is not defined`, exit 1.

### 1b-B2: FIXED — every spinner in login.mjs is now exception-safe: `checkStoredDevice` wraps the verify + verdict handling in `try { … } finally { spin.stop() }` (login.mjs:122-159); the approval-wait spinners in `runConsoleSignIn` and `resumePendingLogin` got the same `try/finally` (login.mjs:333-339, 398-404). `spin.stop()` is a no-op after succeed/warn/fail, so the repaint interval can never outlive the flow. PTY repro (wizard, licence, verify-ok mock, answer Yes to sign-in): full summary card, exit 0 well under the 25 s kill (was: endless "Checking this device", exit 124).

### 1b-B4: FIXED — `ensureWritableDir` (setup.mjs:167-204) no longer uses `fs.mkdirSync(dir, {recursive:true})`; it resolves/expands the path, then creates the chain segment by segment with plain `fs.mkdirSync`, treating EEXIST as success and failing fast on anything else. Repro: `setup --dir /proc/nope --yes` → `fcx: Cannot use /proc/nope as the workspace — cannot create the folder (ENOENT).` + hint, exit 1, instant (was: hang, exit 124). Regression: `--dir /tmp/fcx-fix-2b-ws/deep/nested --yes` still creates nested folders and completes (exit 0).

### 1b-B5: PARTIAL — pause case fixed in-file: new `wizardPause` (setup.mjs:100-117) mirrors Screen.pause but treats `keys.isCancel` as cancelError; the intro pause uses it (setup.mjs:376). PTY repro (ctrl+c at "Press enter to begin"): "Cancelled.", exit 0 (was: 25 s hang, exit 124). Spinner-await case fixed locally via `cancelable()` (setup.mjs:119-148): a temporary screen-level key handler races the await, so ctrl+c during the catalog sync and bundle download now cancels instead of being dropped (step 2 catch and step 4 catch rethrow cancel instead of swallowing it, setup.mjs:426-436, 490, 521). The Screen-layer root cause (Screen.pause ignoring ctrl+c, no global cancel hook) remains for 2-i.

### 1b-B6 (1c-B3 call sites in login.mjs): FIXED — `handleDecision` calls `statusLine(...)` bare (login.mjs:268, 284); the stray `undefined` line is gone. Added the dedicated `status === "denied"` branch with the activate-parity copy "The owner declined this request." so the reason prints exactly once (login.mjs:273-281; also closes 1b-I3). Repro (deny mock): `ERR   The owner declined this request.` + `  not a real clinic`, nothing else.

### 1b-B7: FIXED — logout.mjs:13 imports `clearPendingRequest`, logout.mjs:84 calls it right after `clearActivation()`. Copy updated ("A waiting activation request (if any) was discarded.", confirm hint "A waiting activation request is discarded.", fallback help text). Repro: seeded activation.json + pending-request.json + logout → both files gone, exit 0. `login --resume` afterwards reports no saved request.

### 1b-B8: FIXED — `handleDecision` sets `process.exitCode = 1` on denied and `ok:false` outcomes (login.mjs:279, 287); the legitimate still-waiting (pending) state keeps exit 0. Repro: deny mock → exit 1; approve mock via `--resume` → exit 0 with licence written and pending file cleared (file shapes unchanged).

### 1b-B9: FIXED — whoami.mjs:29-43 requires a readable, non-array record with a `token` (same guard login's trusted-device check uses). Verified: `[]` → "Not signed in — run fcx login." exit 0; `{}` → same; token-less object → same; valid record → "signed in as … · device … · cli".

### 1j-B6 (my surfaces): FIXED — `isCancelled` + `installSigintCancel` added to login.mjs/setup.mjs (logout gets isCancelled). Prompt cancels (FcxError "Cancelled.") map to "Cancelled." + exit 0 in `login.run()` (both interactive paths) and `setup.run()`; logout's confirm cancel maps the same way. The SIGINT guard covers ctrl+c while a spinner/wait owns the terminal in cooked mode (restores main screen + cursor, prints "Cancelled.", exit 0; removed in `finally`). Verified: revoked-mock login → ctrl+c at the email prompt → "Cancelled." exit 0; wizard intro pause → same. Menu/prompt/serve/open surfaces belong to other agents.

### 1c-B1: loop is in activate.mjs (`waitForActivationDecision`) — 2-c's file, not mine. Coordinator/2-c landed the permanent-code abort during this session; I verified end-to-end through login.mjs: registry-not-configured mock → poll aborts immediately with "The licence registry is not configured yet — contact FocusCaseX support." and exit 1 (my reworked `handleDecision` renders the `ok:false` payload it now returns). No duplication attempted in login.mjs.

## Improvements

### 1j-I7: APPLIED — new `wizardPrint` (setup.mjs:82-98) drops the alt screen, prints on the real terminal, re-enters (enter() resets the frame, so the next prompt repaints cleanly); all four in-alt-screen console.log sites now use it (sign-in unavailable line, "No workbenches", install success line, install failure block). Step 3 additionally exits the wizard screen around `runLoginInteractive()` so login's banner/cards never print behind the wizard's alt screen. Verified in the PTY capture: frames stay coherent, summary readable.

### 1j-I10: APPLIED — `askPiped`/`askPipedSecret` (login.mjs:425-435, used at 442-448) end the line with an explicit `\n` after each answer when stdin is not a TTY. Verified: piped EOF run prints `Email:`, `Password:`, `Activation code (…):` each on its own line before `fcx: Enter a valid email address.`.

### 1h-B3 (atomic JSON write for pending-request.json): SKIPPED — no atomic write helper exists in core yet (grep over src: no renameSync/atomic helper; registry.mjs's `savePendingRequest` still writes in place). The pending write also lives in registry.mjs, which 2-b does not own. Noted for 2-h.

### 1c-I3: APPLIED — piped "still waiting for approval" now gates on `sec > 0` (login.mjs:225-228), so it no longer prints at second zero.

### 1b-I6 (login half): APPLIED — `usablePendingRequest()` (login.mjs:85-93) requires string requestId/requestSecret, deletes a malformed pending-request.json, and both `resumePendingLogin` and the piped resume path use it. Verified: `{"requestId":42,"requestSecret":{"bad":1}}` → friendly "No saved activation request on this machine — run fcx login." exit 1 (was: TypeError crash), bad file removed. registry.mjs-side validation belongs to the registry owner.

### 1b-I2 / 1b-I4 / 1b-I5: SKIPPED — P3 improvements in setup.mjs (catalog copy/force-sync, symlinked dirs in browseFolders, setupDone semantics) not assigned to 2-b; left open for the coordinator to avoid unrequested behavior changes.

## Coordinator notes
- 1c-B1: landed by 2-c in activate.mjs while 2-b worked; login side verified compatible (friendly render + exit 1 on permanent codes). If 2-c's edit is reverted, login cannot abort the loop on its own — the loop must be fixed in activate.mjs.
- 1c-B6 (login.mjs `finishActivation` dead "save failed" guard; a licence-save throw loses the approval and leaves a stale pending file): in login.mjs but entangled with the activation contract and activate.mjs's twin — left for 2-c/coordination, not applied.
- Shared `ensureDir` (paths.mjs) still uses recursive mkdir → the /proc hang 1b-B4 describes applies to every other caller; hardening is 2-h's. setup.mjs now fails fast independently.
- 1h-B3: recommend a core atomic-write helper (tmp file + rename, mode 0600) that registry.mjs's `savePendingRequest` and the config/store writers adopt.
- 1b-B5 remainder: Screen.pause ctrl+c handling and a screen-level cancel hook belong in ui/screen.mjs (2-i). If 2-i lands them, setup.mjs's local `wizardPause`/`cancelable` can be retired in favor of the Screen APIs.
- 1j-I8 note: spinner internals (unref, cursor) are prompt.mjs (2-j); login/setup now guarantee cleanup from the call side.
- Environment: transient cross-agent breakage observed mid-session (commands/alive.mjs ↔ core/config.mjs in flux — `setNested` import failed for ~1 minute) resolved by the other agent; also a port collision with another agent's mock on 8931. Re-ran everything on clean state / unique ports.
