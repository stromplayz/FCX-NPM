# 2j fix log

Files touched (only the two owned files): `cli/src/ui/prompt.mjs`, `cli/src/ui/menu.mjs`.
All verification was run against the tree as it stands now, including the screen.mjs
rewrite that agent 2-i landed in parallel (EOF surfaced as an FcxError, key queue,
global restore net, runPlain pause-before-re-enter, pause() Ctrl+C).

## Bugs

### 1j-B8: FIXED — menu empty-list down-arrow set index=-1
- ui/menu.mjs:14-16,108-119 — dropped the diverged local `Math.min(rows.length-1, …)` clamp and now
  imports `stepIndex` from ui/prompt.mjs (exported for this; the dedupe 1j-I2 asked for). Movement is
  guarded by `rows.length`, so an empty list keeps index 0 (no -1 state) and stepIndex stays shared so
  prompt/menu cannot drift again.
- Verified: /tmp/fcx-fix-2j/test-stepindex-empty.mjs (empty list down/up -> 0, clamps unchanged);
  fake-TTY runMenu with `items: []` — ↓↓↓↑↓ + enter + q -> no crash, "Nothing here yet.", returns "quit";
  real-PTY console navigation still works (see no-regression below).

### 1j-B6 (prompt half): FIXED — Ctrl+C during a prompt now restore + "Cancelled." + exit 0
- ui/prompt.mjs:46-53 (`cancelExit`), applied in select/confirm/textInput cancel branches (prompt.mjs:184-187, 244-247, 321-324):
  ctrl+c -> `sc.exit()` (terminal restored) -> prints "Cancelled." -> `process.exit(0)` — same contract as quitting the menu.
- esc deliberately unchanged: select/confirm still return null/false, textInput still throws
  cancelError (prompt.mjs:325-331) so the console-menu ask helpers and the setup wizard keep their
  documented esc-back-out paths; only ctrl+c ends the process. Documented in the module header.
- Verified: PTY `fcx login` (fresh FCX_HOME) -> Ctrl+C at the email prompt -> exit 0, "Cancelled." on
  stdout, `\x1b[?1049l\x1b[?25h` on the wire before the exit; fake-TTY child procs for select/confirm
  paths -> exit 0 + "Cancelled."; textInput esc still rejects with "Cancelled." (back-out intact).

### 1j-B7 (prompt-side robustness): FIXED — EOF/close mid-prompt fails fast, never hangs
- ui/prompt.mjs:58-98 — `eofWatch(sc)` races each `waitKey()` against the input stream's end/close
  (`nextKey`); on EOF the prompt exits the screen and rejects with
  FcxError("Input ended before the prompt was answered."). This is the second net: with 2-i's new
  screen.mjs the screen layer rejects first ("Terminal input ended (EOF)."); if that mechanism is
  ever absent/reverted, the prompt still fails fast on its own (verified via a Screen subclass with
  the screen's own end-hook removed).
- Verified: /tmp/fcx-fix-2j/child-eof-current.mjs (rejects fast, no hang, clear message);
  child-eof-guard.mjs (prompt-side net fires when the screen layer does not). No retry loops exist in
  prompt.mjs; the textInput validation loop is keypress-driven and honors ctrl+c / esc / EOF on every
  iteration, so it cannot spin without input.
- Note for 2-i: prompt.mjs's own end/close listeners are always removed in the prompts' `finally`
  (`eof.dispose()`), so they do not accumulate on the shared screen.

### Prompt numeric/choice parsing edge cases: FIXED
- select: `pageSize` 0/negative/non-finite -> documented default 9; `initialIndex` negative/NaN ->
  0, huge -> last row (prompt.mjs:160-176). Digit jump remains strictly 1-9 -> absolute rows with
  bounds + disabled checks (prompt.mjs:203-211).
- progress: `tick()` clamps negative/NaN/non-numeric to 0 and clamps at total (prompt.mjs:553-556).
- Verified: /tmp/fcx-fix-2j/test-select-bounds.mjs — initialIndex -5/99, pageSize 0/-3/NaN, digit
  jump on a 12-option paged list (digit 9 -> absolute row 9), disabled-row skip, progress
  tick(-3)/NaN/100/"x" (0/10, 2/10, 2/10, 10/10, 10/10).

### 1j-B3 (spinner internals — my half): FIXED
- ui/prompt.mjs:414-527 — repaint/finish/stop writes wrapped in try/catch (a dead output stream can
  no longer crash the repaint timer or the final-line writer); the interval timer is `.unref()`ed so
  it can never keep the event loop alive; `stop()` is idempotent and final: it always clears the
  timer and restores the cursor even when called twice, after succeed/fail/warn, or on a gone
  stream; non-TTY final-line methods are once-only now. Call-site try/finally is 2-d's; the global
  exit net is present in 2-i's screen.mjs. Verified: /tmp/fcx-fix-2j/test-spinner.mjs (cursor shown
  after stop×2 and after fail+stop, one final line, non-TTY once-only, unref'd timer lets the
  process exit).

Not mine, untouched: 1j-B1 (login import — 1b/2-?), 1j-B2 + 1j-B7 + 1j-I9 (screen.mjs — 2-i already
fixed all three: pause before re-enter, EOF surfaced, pause() honors Ctrl+C), 1j-B4/1j-B9 (help text
— 2-a), 1j-B5 (color gate — 2-a), 1j-B10 (activate.mjs askHidden EOF — 2-c).

## Improvements

### 1j-I4: APPLIED — visible select/menu rows numbered 1-9
- ui/prompt.mjs:131-142 (selectFrame) and ui/menu.mjs:62-73: absolute rows 1-9 carry their jump
  number (matching the digit-jump semantics exactly); rows 10+ keep the gutter aligned with blanks.
  Menu default footer now advertises it: "↑↓ move · 1-9 jump · enter select · esc back · q quit"
  (menu.mjs:22). Verified in frames: "1 ▸ a … 3 c", paged list shows "9 opt9" with no "10" label,
  and the real-PTY console shows "1 ▸ Setup wizard … 9 Exit".

### 1j-I5: APPLIED — debounced menu redraw on resize
- ui/menu.mjs:43-47,78-89,172-178 — `sc.onResize` is wired to a 120 ms debounced full redraw
  (timer unref'd), re-checked at fire time against a `busy` flag (set while an action or a submenu
  owns the terminal, cleared in finally) and `sc.active`, so a resize can never paint a menu frame
  over action output or a submenu frame; unsubscribed + timer cleared in a finally around the whole
  loop. Complementary to 2-i's screen-level immediate `_lastRaw` repaint on resize. Verified:
  /tmp/fcx-fix-2j/test-menu-resize.mjs (full repaint after output.emit("resize"), footer/numbering
  intact, q quits cleanly).

### 1j-I8: APPLIED — spinner .unref() + robust stop() (see 1j-B3 above).

### 1j-I9: SKIPPED — pause() lives in ui/screen.mjs; 2-i already implemented it (pause and the new
inline pause both honor Ctrl+C and throw cancelError). Nothing left to do in prompt.mjs.

### 1j-I2 (dedupe): PARTIAL — the prompt/menu stepIndex duplication is gone (1j-B8). Remaining
duplicate not in my files: `windowStart` in commands/marketplace.mjs:77 (and the setup wizard's own
key loop) — left for their owners.

### 1j-I1 (destructive confirms default Yes): SKIPPED — default lives at call sites (logout /
uninstall / config in other agents' files); `confirm({ initial })` already supports it.

## No-regression checks
- `node --check` clean on both edited files; `ui/index.mjs` re-export smoke passes (all exports,
  including the now-public `stepIndex`).
- CLI: `FCX_HOME=/tmp/fcx-fix-2j timeout 25 node src/index.mjs help` -> exit 0; piped
  `fcx login` with empty stdin -> fast exit 1 ("Enter a valid email address.", no hang); piped
  `fcx catalog` renders exit 0; piped `fcx install list` exit 0 (non-TTY spinner path).
- Real-PTY console (`script -q -c`): 8 -> enter (submenu) -> enter (Full help through the new
  runPlain pause) -> enter (resume) -> q (back) -> q (quit) — exit 0, help text readable between
  frames, numbered rows and the new footer visible in the capture; PTY `fcx login` Ctrl+C -> exit 0
  with "Cancelled." and a restored terminal on the wire.
- Fake-TTY unit suite (all passing): stepIndex empty/clamp, select bounds + numbering + disabled
  skip, spinner stop×2/fail/non-TTY/unref, menu resize redraw, empty-menu arrows, EOF in both
  screen-layer worlds, textInput esc back-out.

## Coordinator notes
1. screen.mjs changed under me mid-task (2-i): EOF now surfaces as
   FcxError("Terminal input ended (EOF).") via waitKey rejection; prompt.mjs keeps its own
   eofWatch as a second net (both worlds verified). The two EOF messages are intentionally
   near-synonyms; the screen layer's wins the race in the normal case.
2. Behavior change to document (DESIGN-v3.md §ui/prompt.mjs still describes the old contract —
   needs a doc pass, 2-a): ctrl+c during any prompt = restore + "Cancelled." + exit 0; esc stays the
   per-view back key. Consequence inside the console home: Ctrl+C in a nested prompt now quits the
   whole console (exit 0) instead of backing out to the menu — esc still backs out. If the
   coordinator prefers back-out-on-ctrl+c inside the menu, the revert is one helper
   (cancelExit -> cancelError throw) but it re-opens the B6 exit-code inconsistency for direct
   commands like `fcx login`.
3. commands/menu.mjs:40-44 comment ("prompts turn ctrl+c into FcxError('Cancelled.')") is now
   esc-only wording — stale comment, owner 2-b/2-a (I could not edit that file).
4. With 2-i's new runPlain, a failing menu action pauses twice ("Done — enter to continue", then the
   error card's "Enter to continue"). Functionally fine; a screen.mjs tweak (different pause message
   or skip the pause when fn failed) would smooth it — 2-i's call.
5. The ctrl+c exit-0 policy for prompts pairs with 2-g's serve/open handler work; nothing to do in
   my files for those.
6. spinner succeed/fail/warn after finish are now no-ops (non-TTY included) — if any call site
   relies on printing two terminal lines from one spinner it would need its own prints (none found
   in commands/*).
