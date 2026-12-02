# 2d fix log

> Completed by the coordinator after two fix-agent attempts died on infrastructure timeouts. The timed-out agents had pre-applied most fixes; every fix below was re-verified by repro (battery: scripts/verify-2d-battery.sh, 27/27 PASS).

## Bugs

### 1d-B1: FIXED — uninstall can no longer delete the workspace (or any shared folder)
- src/core/installed.mjs: new `dirDeleteBlockReason(target, entries, excludeId)` — refuses the workspace folder itself, the FCX home, anything containing either, and folders another installed item still holds (both directions).
- src/commands/uninstall.mjs: guard runs before `rmSync`; the registry entry is dropped either way so no ghost survives, and the folder is left untouched with a clear warning naming the reason.
- Verified: planted registry entry with `dir == workspaceRoot` + sentinel file → uninstall exits non-zero, sentinel survives, entry dropped.

### 1d-B2: FIXED — pack/bundle ids can no longer name paths outside FCX_HOME
- src/core/installed.mjs: `sanitizeDirSlug()` (strict lowercase a-z0-9_- slug) + `installedDirFor()` now slug every id.
- src/commands/install.mjs: pack ids slugged (`sanitizeDirSlug(pack.id)`), `.fcxwb` workbench.json ids rewritten in-pack (`withSanitizedWorkbenchId`), bundle `id` + `meta.workbenchId` slugged before `installWorkbenchBundle`, plus a final containment check before registering.
- src/commands/workbench.mjs (2-g): pre-flight resolves every write destination; a traversal path aborts pre-write.
- Verified: hostile pack `{"id":"../../esc"}` → installs to `<home>/workspace/esc`; nothing at `../esc`; uninstalls cleanly.

### 1d-B3: FIXED — items installed with --dir outside the workspace can be uninstalled
- src/commands/uninstall.mjs: the recorded dir is the source of truth (absolute sanity-checked); the old workspace-containment refusal only applies to dirs that are dangerous (see B1).
- Verified: `install beta --dir <outside>` then `uninstall beta --yes` → exit 0, folder removed.

### 1d-B4: FIXED — installs are staged and swapped atomically
- src/core/install-core.mjs `installItem`: fetch everything into a sibling `.<name>.tmp-<pid>-<t>` staging folder; on any failure the staging folder is deleted and the previous state is untouched; on success the target is swapped in one `renameSync` and only then registered.
- src/commands/install.mjs `installPackFile`: same staging+swap for packs (pack files are already in memory).
- `assertSwapSafe(target, { managedDefault })` refuses to overwrite a non-empty folder the CLI did not install — strict for explicit `--dir` targets; default kind folders under the workspace stay replaceable so a quarantined-registry reinstall cannot get stuck (coordinator follow-up after the battery caught the interaction).
- Verified: failed fresh install leaves no folder and no staging leftovers; failed reinstall over a recorded item leaves the old file byte-identical (sha256 compared).

### 1d-B5: FIXED — installed.json (and friends) are atomic, locked, and never silently wiped
- src/core/installed.mjs: writes go through `writeJsonAtomic` (temp + fsync + rename); mutations run under an exclusive-create lockfile (`.fcx.lock`, 10 s stale timeout); a corrupt file is quarantined as `installed.json.bak-<ts>-<pid>` with a loud stderr warning and the list starts fresh.
- src/core/store.mjs: activation.json via `writeJsonAtomic` (0600).
- src/market.mjs: catalog cache via `writeJsonAtomic` (0600) (coordinator).
- src/paths.mjs (2-h): shared `writeJsonAtomic(file, data, { mode })` helper, re-exported from core/index.mjs.
- Verified: `GARBAGE{{{` in installed.json → warning printed, `.bak-*` created, next install re-records cleanly.

### 1d-B6: FIXED — reinstalling to a new dir removes the old folder
- src/core/installed.mjs `cleanupReplacedDir`: when `recordInstalled` replaces an entry under a different dir, the old folder is removed when safe (checked with `dirDeleteBlockReason`), or kept with a naming warning when not.
- Verified: customA → customB reinstall deletes customA; uninstall removes customB.

### 1d-B7: FIXED — cwd files no longer shadow catalog ids
- src/commands/install.mjs `run`: pack extensions still short-circuit; any other existing file resolves against the catalog FIRST (id/code/unique-name) and only falls back to the pack reader when nothing matches.
- Verified: a file named `alpha` in cwd + `fcx install alpha` installs the catalog snippet.

### 1d-B8: FIXED — versionGt handles v-prefixes and pre-release tags
- src/commands/update.mjs: strips one leading `v`/`V`; a pre-release suffix ranks strictly below the same numeric version; junk stays safe (false).
- Verified: `versionGt("v3.9.1","3.3.1") === true`, `("3.9.1","3.9.1-beta") === true`, `("3.3.1","v3.3.1") === false`, `("3.10.0","3.9.9") === true`, `("abc","1.0.0") === false`.

### 1j-B3: FIXED — spinner/progress restore on every path
- src/commands/install.mjs: spinner stopped (succeed/fail) in try/catch on all paths; progress bar cleared on failure; spinner.stop() is idempotent and always restores the cursor (2-j), global exit safety net in screen.mjs (2-i).

## Improvements

### 1d-I1: APPLIED — atomic tmp+rename for installed.json, activation.json, catalog cache (see B5).
### 1d-I2: APPLIED — `.fcx.lock` exclusive-create lockfile with stale takeover around registry mutations.
### 1d-I3: SKIPPED — catalog cache expiry/auto-resync deferred (behavioral change beyond bug-fix scope; cache-first install is documented).
### 1d-I4: APPLIED — `fcx update` prefers the registry-published `cat.cli.install` command and prints the registry URL for verification.
### 1d-I5: APPLIED — duplicate extra-file basenames refused with a clear message (`assertUniqueBasenames`) instead of silent overwrite.
### 1d-I6: APPLIED — `assertInstallDirAllowed` refuses install targets that could never be uninstalled cleanly (workspace/home/containers/folders other items use) at INSTALL time.

## Coordinator notes
- The strict `assertSwapSafe` refusal was relaxed for default (CLI-managed) kind folders after the battery showed a quarantined-registry reinstall being blocked by its own pre-fix folder — explicit `--dir` targets keep full protection.
- Residual cross-file items handled by the coordinator afterwards: login.mjs `finishActivation` save-failure guard (1c-B6 twin), catalog cache atomic write, help.mjs vitals `--offline` wording + `fcx mcp --json` doc, config set refusing the managed `version` key.
