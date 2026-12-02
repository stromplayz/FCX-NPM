# 2i fix log

Re-run: a previous attempt died on an infrastructure timeout after applying most edits but before
verifying/writing this log. Every item below was re-checked against the current tree; items the
previous attempt had already fixed are marked "verified pre-existing fix" and were confirmed by
re-running the repros, not by reading code alone.

## Bugs

### 1i-B1: FIXED — table() maxWidth now caps the RENDERED width, terminal is a hard ceiling
- table.mjs:68-79: BOX_CHROME=4; shrink loop targets `maxW - 4` so `totalW() + 2*pad + 2 <= maxW`
  (verified pre-existing fix). This re-run added the terminal ceiling:
  `maxW = min(Number(maxWidth) || Infinity, termCols(process.stdout))` — an absent cap falls back
  to the terminal and an explicit cap larger than the terminal (stats.mjs hardcodes 96) is
  clamped, so no table can render wider than the screen (COLUMNS env / 80 when piped).
- Verified: unit tests (rendered width <= cap incl. chrome for caps 80/78/40/34; infeasible caps
  bottom out at MIN*cols + GAPs + 4); pty 80-col: `fcx install list` worst line 78 cols (was 82),
  `fcx stats` 80 cols (Top commands was 106), `fcx stats` at 100 cols -> 100.

### 1i-B2: FIXED — Screen.render clips to columns and rows (verified pre-existing fix)
- screen.mjs:346-379: every line `clip(l, maxCols)`, frame clamped to `maxRows`, diff keyed on
  both the clipped and the requested form (re-clips repaint on geometry change), stale tail
  wiped. Fake-TTY unit asserts: 50-char line clipped at 20 cols; 8-line frame emits no moveTo past
  row 5; shrink still wipes old tail.

### 1i-B3: FIXED — charWidth wide ranges + zero-width marks (verified pre-existing fix)
- ansi.mjs:68-121: wide ranges incl. U+1F200–1F64F, U+1F680–1F6FF, U+1F900–1F9FF,
  U+1FA00–1FAFF, CJK ext B+ (U+20000–0x3FFFD), outliers U+1F004/U+1F0CF/U+1F18E/U+1F191–1F19A;
  width 0 for combining marks, ZWJ/zero-width space, variation selectors, U+FEFF.
- Verified: `visibleWidth("🚀") == 2`, `visibleWidth("e\u0301") == 1`, ZWJ family == 4,
  truncate stays width-exact with wide chars; clip does not split a wide pair.

### 1i-B4: FIXED — box() clips to an explicit width; narrow titled boxes stay aligned (verified pre-existing fix)
- box.mjs:47-51: overlong rows are `truncate(row, inner)`-clipped when `width` is set
  (explicit width is a hard cap); box.mjs:33: `innerTotal` floors to 6 when a title is present.
- Verified: 66-char string in a width:20 box renders three aligned 24-col lines;
  `box(["hi"], { title: "Device licence", width: 1 })` -> all lines equal width; styled row keeps
  its width after the clip.

### 1i-B5: FIXED — no style bleed through a RESET inside a box title (verified pre-existing fix)
- box.mjs:37-43: border painted in segments (`border("╭─ ") + shown + border(" " + dashes + "╮")`)
  so a truncation RESET or a caller-supplied styled title cannot kill the accent on the rest of
  the line. Verified under FCX_FORCE_COLOR=1: accent re-painted after the title, trailing corner
  stays accent.

### 1i-B6: FIXED — enter() is failure-atomic (verified pre-existing fix)
- screen.mjs:129-160: everything after the initial write is wrapped; on failure the guard is
  flipped so exit() runs its full restore (raw off, altExit + show), then the error rethrows.
- Verified: unit test with a `keypress` listener registration that throws — `_active`/`_armed`
  false afterwards, raw=false called, altExit + show written.

### 1j-B2: FIXED — runPlain pauses BEFORE re-entering the alt screen; failing actions pause exactly once
- screen.mjs:441-472: exit -> fn -> inline pause on the MAIN screen -> exit -> re-enter. The
  pause line and fn output stay in the real scrollback. This re-run smoothed the double-pause on
  a FAILING menu action: a failed fn pays no inline pause, so the console menu's error-card
  runPlain produces exactly one "· Enter to continue" and then re-enters the alt screen.
- Verified: raw-byte pty ordering `altExit < action output < "· Done" < altEnter` for a
  successful action; end-to-end through the real menu (Extensions -> Install -> pasted bogus id):
  `✗ Nothing in the catalog matches …` card + exactly one "· Enter to continue", zero "· Done"
  for the failed action, back in the menu afterwards, q/q exits 0.

### 1j-B7: FIXED — stdin EOF restores the terminal instead of a bare process.exit(0) (verified pre-existing fix)
- screen.mjs:188-196: `_onEnd` sets `_ended`, calls exit() (restore) and wakes all pending
  waiters with `FcxError("Terminal input ended (EOF).")`; waitKey/waitKeyWhere reject immediately
  once `_ended` (screen.mjs:289-296). finally blocks and callers' error paths run; exit code is
  the caller's, not a masked 0.
- Verified: unit tests (pending + future waitKey reject with the EOF error, enter() stays plain
  after EOF); piped `fcx login` with immediate EOF exits 1 in ~90 ms.

### 1j-I8: FIXED — global terminal-restore safety net (verified pre-existing fix)
- screen.mjs:45-89: installed at module load; `process.on("exit")` + SIGINT/SIGTERM handlers;
  restore (raw off + altExit + show) at most once (`netRestored`), idempotent with a healthy
  Screen.exit(); signals re-raise themselves when no other handler owns them so the conventional
  exit status survives.
- Verified in child processes: SIGINT inside the alt screen writes `\x1b[?1049l\x1b[?25h` and
  still dies by signal (exit 130); `process.exit(0)` inside the alt screen restores via the exit
  hook; double import installs exactly one listener per signal. prompt.mjs's eofWatch/nextKey
  contract still wakes promptly (EOF rejects waitKey AND the direct end/close race).

### 1b-B3: FIXED — pasted bursts survive: unconsumed keys are queued for the next waitKey (verified pre-existing fix)
- screen.mjs:470-497 (`_dispatch` queues leftovers, KEY_QUEUE_MAX 512) and screen.mjs:281-331
  (waitKey/Where drain the queue first, non-matching keys held in order); LIFO handler stack and
  explicit-`true`-consumes semantics unchanged.
- Verified: unit queue tests (burst across waitKey calls, burst with no waiter, consumed keys not
  re-delivered, type-ahead surviving exit()); pty paste of `dr@test.clinic\n` as one write into
  textInput -> `VALUE=dr@test.clinic`; end-to-end menu paste of a bogus item id fully typed.

### 1j-I9: FIXED — pause() honours Ctrl+C (verified pre-existing fix)
- screen.mjs:416-429: ctrl+c wipes the prompt line and throws cancelError() (caller restores the
  terminal and prints "fcx: Cancelled." per the adopted 1j-B6 policy); enter/esc resolve; other
  keys stay queued as type-ahead.
- Verified: unit asserts (ctrl+c rejects "Cancelled." with the line wiped; enter resolves).

## Improvements

### 1i-I1 (resize): APPLIED (verified pre-existing fix) — Screen keeps `_lastRaw` and auto-repaints on resize (screen.mjs:139-147); ui/menu.mjs adds a debounced, busy-guarded redraw on top.

### 1i-I2 (shared termCols): PARTIAL — `termCols()` lives in ansi.mjs:201-208 (stream -> COLUMNS -> 80) and Screen.cols uses it; commands/install.mjs:84 still carries its own `|| 100` fallback (not my file). Harmless for rendering now that table() clamps to the terminal, but the stats/install owners can switch to the shared helper.

### 1i-I3 (banner geometry helper): PARTIAL — `banner({ cols, rows, version })` shipped and unit-tested in banner.mjs:58-64; call-site adoption in commands/setup.mjs and commands/open.mjs still pending (not my files).

### 1i-I4 (stats hardcoded maxWidth 96): COVERED — no edit to stats.mjs needed: table()'s terminal ceiling clamps the explicit 96 (unit + pty: stats @80 -> 80-wide worst line). Optional cleanup for the stats owner: drop the 96 or derive it from termCols().

### 1j-I3 (TERM=dumb): APPLIED — ansi.mjs supportsColor now follows the shared gate precedence `FCX_FORCE_COLOR > NO_COLOR > TERM=dumb > isTTY`, byte-identical to out.mjs (the previous attempt had left TERM=dumb out; fixed in this re-run). Verified: pty with TERM=dumb paints nothing, TERM=xterm paints; FORCE beats NO_COLOR/dumb.

## Verification summary
- `node --check` on all five owned files: OK.
- Unit suites (importing the ui modules directly): /tmp/fcx-fix-2i/tests.mjs 42/42,
  tests2.mjs 5/5, tests2-extra.mjs 1/1 — all pass.
- Real-pty spot checks (python pty harness, FCX_HOME=/tmp/fcx-fix-2i/home): table widths at 80/100
  cols, runPlain ordering, single-pause failing action, burst paste into prompts, menu end-to-end
  action + quit, safety-net restores — all pass.
- No-regression: `fcx catalog` piped with COLUMNS=60 and 100 exit 0; `fcx help`, `fcx stats`,
  `fcx install list`, `fcx config list` piped exit 0; piped `fcx login` EOF exits 1 fast (87 ms);
  console menu q restores the terminal and exits 0.

## Coordinator notes
- table() behavior change (intentional, covers files I do not own): the terminal width is now a
  hard ceiling for every table — an absent maxWidth uses termCols(stdout) and an explicit maxWidth
  is clamped to the terminal. Tables that previously overflowed the screen now truncate cells.
  Piped/CI layouts cap at COLUMNS or 80. If any future table genuinely needs to exceed the
  terminal, it must bypass ui/table.mjs.
- Still-unfixed call sites outside my partition (all now ceiling-covered, so cosmetic only):
  stats.mjs:137 uncapped + stats.mjs:157 hardcoded 96, config.mjs:126 uncapped, alive.mjs:118
  uncapped, install.mjs:84 private width fallback. Their owners may pass termCols-derived caps or
  drop the explicit caps for clarity.
- 1i-I3: setup.mjs and open.mjs should call `banner({ cols, rows })` (helper ready + tested) —
  currently they still print the block wordmark unguarded.
- runPlain contract change worth documenting: a failed action no longer shows the inline pause
  (the caller surfaces the error — the console menu prints the error card through a second
  runPlain, which pauses once); the success path is unchanged ("Done — enter to continue" before
  re-entering the alt screen).
- Screen.exit() deliberately keeps the key queue (type-ahead across runPlain/cancel cycles must
  not be eaten); this is documented in code and locked by a unit test.
- The safety net installs at screen.mjs import time and is process-global by design; it is
  idempotent and signal-preserving (re-raise when no foreign SIGINT/SIGTERM handler exists).
