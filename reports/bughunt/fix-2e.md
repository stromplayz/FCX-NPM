# 2e fix log

Partition: marketplace.mjs, catalog.mjs, market.mjs, core/pack.mjs (audit 1e.md).
All fixes verified with node --check, the audit's fixtures (/tmp/fcx-bhunt-1e*), and hand-built
fixtures in /tmp/fcx-fix-2e. Node >=18 ESM, builtins only (zlib already used).

## Bugs

### 1e-B1: FIXED — store item list now honors the advertised "i install" key
- src/commands/marketplace.mjs:387–399 — itemsView key loop returns
  `{ name: "detail", …, autoInstall: STORE_INSTALLABLE.has(kind) }` on `i`; bundles and other
  non-installable kinds open the detail card without auto-install (see 1e-I4).
- src/commands/marketplace.mjs:459–478 — detailView consumes `state.autoInstall` once
  (drain → installFromStore → drain) before reading keys; a failed install keeps the card up.
- Verification: pty `(printf '\ri'; …)` against FCX_MARKET_URL=127.0.0.1:9 now shows
  "Installing <name>" and the resulting error (previously nothing happened); session exits 0 on
  q. Enter-path install unchanged; empty-list footer no longer advertises "i install"
  (marketplace.mjs:346–350).

### 1e-B2: FIXED — catalog rows can no longer overflow the terminal; no dangling " — "
- src/commands/catalog.mjs:110–131 — name is pre-truncated to
  `nameBudget = max(8, cols - 11 - 3 - 12)`; `remaining` is recomputed from the truncated name;
  the dim " — tagline" tail is appended only when `remaining >= 4` and is truncated to it.
  Row math: 11 + min(name, cols-26) + 3 + min(tagline, remaining) <= cols.
- Verification: audit's wide cache — piped (cols=100): 0 overflow rows, 0 dangling separators
  (was 115-cell rows ending in a bare "—"); 60-col pty: max item-row width exactly 60, no
  dangling; 40-col pty: rows bounded at 40 under the CLI's own width table (the ±1–2 cell drift
  seen on the emoji row is 1e-I6, ui/ansi.mjs — not this partition).
- Note: the footer summary line ("N items · fcx marketplace …") can still wrap below ~72 cols —
  pre-existing, unflagged by the audit, left as-is.

### 1e-B3: FIXED — zip entry data extents are validated, over-claimed sizes are rejected
- src/core/pack.mjs:126–133 — after computing the data offset: (a) local-header compSize must
  equal the CD compSize when non-zero (0 = streaming zip with data descriptor, still accepted);
  (b) `start + compSize` must not exceed `min(buf.length, cdStart)`. Both raise the existing
  damaged-entry error instead of silently copying central-directory/EOCD bytes into files.
- Verification: /tmp/fcx-bhunt-1e/packs/truncated.fcxext (stored entry, CD compSize 9000,
  4000 real bytes) — was installed with a 4139-byte blob including CD junk; now
  `That zip's entry "big-blob.bin" is damaged — re-pack the folder and try again.`

### 1e-B4: FIXED — decompression and pack size are bounded
- src/core/pack.mjs:54–56 — caps: pack file 512 MB, one inflated entry 64 MB, cumulative
  unpacked total 512 MB.
- src/core/pack.mjs:191–207 — readPack stats the file and refuses > MAX_PACK_BYTES before
  readFileSync.
- src/core/pack.mjs:140–148 — `zlib.inflateRawSync(raw, { maxOutputLength: 64 MB })`;
  `ERR_BUFFER_TOO_LARGE` becomes `"… inflates to more than 64 MB — the pack is refused."`.
- src/core/pack.mjs:154–159 — cumulative unpacked-bytes budget across entries.
- Verification: the audit's bomb.fcxext (306 KB → 300 MB) and a new 71 KB → 70 MB
  bomb-small.fcxext are both refused in ~30 ms with the clear error (previously ~320 ms and a
  300 MB allocation). 8 MB and 300 MB-class legit deflated packs still install; real
  vitals-trend/wbpack/bundle fixtures unchanged.

## Improvements

### 1e-I1: APPLIED — array (non-object) manifests rejected with field-type checks
- src/core/pack.mjs:226–242 — `Array.isArray(manifest)` (and non-objects) now fail with
  `The manifest.json inside the pack must be a JSON object — an array or other type is not a
  valid manifest.` (workbench.json named accordingly for workbench packs); id/name/version/kind
  present-but-non-string/number fail with a per-field message instead of installing
  "[object Object]" names.
- Verified: arrayjson.fcxext now errors (was a "successful" install); valid manifests unchanged.

### 1e-I2: APPLIED — `catalog workbenches` (plural) resolves
- src/commands/catalog.mjs:36–52 — normalizeKindQuery tries "ies"→"y", "es", then "s" strips
  against kinds and display labels. Verified: workbenches/bundles/extensions/capsules/themes/
  templates/snippets/plugin all resolve on the real catalog cache; single kinds still work.

### 1e-I3: APPLIED — "1 category" grammar + unknown-kind message lists alternatives
- src/commands/marketplace.mjs:146–151 — headerBar prints `${n} categor${n===1?"y":"ies"}`.
  Verified in pty: "1 category" (was "1 categories"), "17 categories" unchanged.
- src/commands/catalog.mjs:96–101 — `No items with kind "zzz".` now followed by a dim line:
  `Accepted kinds: workbench, bundle, extension, capsule, theme, template, snippet — singular
  or plural both work.`

### 1e-I4: APPLIED — storefront no longer offers guaranteed-fail bundle installs
- src/commands/marketplace.mjs:156–166 (`STORE_INSTALLABLE` + `installNote`) and 448–457 —
  for non-installable kinds (bundle today) the detail card shows
  `This bundle installs inside the app — Marketplace → Bundles. esc back · q quit` instead of
  the install affordance; i/enter are no-ops there. In the item list, `i` on such items opens
  the card (no auto-install) instead of erroring.
- Verified via pty: bundle item shows the note, no "Installing" appears; normal kinds keep
  `i install · enter install`.

### 1e-I5: APPLIED — CRC32 checked; pack size capped before read
- src/core/pack.mjs:58–69 (crc32), 101/164–168 (CD CRC read + compare),
  112–114 (encrypted-entry flag rejected explicitly), 197–201 (pack-file size cap).
- CRC32 kept, not skipped: verified no false failures across every valid fixture —
  flat, folder-wrapped, stored, deflate, 8 MB deflate, streaming/bit-3 (local sizes 0),
  workbench pack — while a single flipped data byte now fails loudly
  (`"blob.bin" failed its checksum — the pack was damaged in transfer.`).
  Residual risk: only writers that put a wrong CRC in the central directory (non-standard;
  every mainstream zip writer fills it) would be rejected.

### 1e-I6: SKIPPED — emoji-width tables live in ui/ansi.mjs (not owned by 2-e)
- Visible as ±1–2 cell drift on emoji rows in narrow terminals; call sites here already
  pre-truncate, so rows stay inside `cols` per the CLI's own width table. Needs the 2-i/ui
  charWidth fix (add U+2600–U+27BF, U+1F680–U+1F6FF, VS16 handling).

### 1e-I7: APPLIED — `catalog --json` emits internal kind plus display kind
- src/commands/catalog.mjs:75–90 — each entry now has `kind: it.kind` (internal, e.g. "plugin")
  and `displayKind: kindLabel(it.kind)` ("extension"); id/name/code unchanged. Verified against
  both caches.

## Coordinator notes
- market.mjs needed no changes; every audit finding in it had already checked out.
- Pack-format compatibility preserved: all previously-installing fixtures still install
  (flat/wrapped/stored/deflate/streaming-bit3/workbench packs, 300 MB-class legit deflates).
  Caps are generous (512 MB file, 64 MB/entry, 512 MB total) per the audit's guidance.
- installPack's unsupported-kind error now carries a hint listing pack kinds and the
  in-app bundle path (pack.mjs:321–327).
- Deeper fix needed elsewhere (not mine): 1e-I6 charWidth in src/ui/ansi.mjs; cosmetic
  catalog footer wrap below ~72 cols (catalog.mjs:133–139) left untouched.
- Transient mid-session: another agent's in-flight edit briefly broke CLI startup
  (alive.mjs importing `setNested` missing from core/index.mjs). Verification continued via
  direct module invocation and the full `index.mjs` battery was re-run green once it cleared.
- Fixtures left in /tmp/fcx-fix-2e (mkfixtures.mjs rebuilds them): bomb-small.fcxext (71 KB →
  70 MB), ok-big.fcxext (8 MB, legit), crc-bad.fcxext (flipped data byte), streaming.fcxext
  (bit-3 data-descriptor zip), plus mini/wide-1cat catalog caches for the TUI tests.
