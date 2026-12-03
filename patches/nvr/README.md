# Scrypted NVR Plugin Patches

These patches target `@scrypted/nvr` (closed-source npm package).
They are applied as string replacements to the compiled `main.nodejs.js` bundle
using the `patch-nvr.py` script in this directory.

## Applied to version
Package: `@scrypted/nvr`  
Applied bundle: `main.nodejs.js`

---

## Fix 1 — mkdir before writeFile (session metadata)

**Problem:** `Wa()` writes session JSON without ensuring the parent directory exists,
causing `ENOENT` crashes when the recording directory is new.

**Severity:** High — causes NVR to crash on new recordings.

---

## Fix 2 — mkdir before writeFile (thumbnail cache)

**Problem:** `fetchRecordingStreamThumbnail()` writes a JPEG thumbnail without
ensuring the cache directory exists, causing `ENOENT` crashes.

**Severity:** High — crashes the thumbnail serving path on new segments.

---

## Fix 3 — Tiered disk-space thresholds (pruner / truncation / recording stop)

**Problem:** The pruner and the recording-stop check used the same (or very close)
disk-space thresholds, leaving no lead time for the pruner to actually free space
before recordings are refused. With many cameras, the disk can fill faster than the
pruner can react.

**Root cause:**
- Pruner fired at: `freePct < 15% OR freeGb < computeMinFreeSpaceGb()*1`
- Recording stop fired at: `freePct < 5%` (absolute, no GB floor)
- Gap: only 10% + no GB safety margin

**Fix — 3-tier system:**

| Tier | Component | Condition |
|------|-----------|-----------|
| 1 (first) | Pruner `gc()` | `freePct < 20%` OR `freeGb < minFreeGb×2` |
| 2 | Stream truncation | `freePct < 20%` OR `freeGb < minFreeGb×1` |
| 3 (last resort) | Recording stop | `freePct < 10%` OR `freeGb < minFreeGb×0.5` |

Where `computeMinFreeSpaceGb() = 10 + 2 × numCameras` (e.g. 10 cameras → 30 GB floor).

**Gap between tier 1 and tier 3:**  
10% of disk + 1.5 × minFreeGb — scales with total disk size and camera count.

---

## Reapplication log

### 2026-12-02 — patches had silently stopped applying; NVR bundle was reminified

**What happened:** while checking patch status ahead of an unrelated server rebuild,
`patch-nvr.py --check` reported `[UNKNOWN]` for 4 of the 5 patches and `[MISSING]` for
the 5th. That means **none of the 5 fixes were actually present** in the NVR bundle
that had been running in production — despite having been applied successfully at
some earlier point.

**Root cause:** `@scrypted/nvr` is closed-source and updates independently of the
server and of this fork. At some point between the original patch application and
2026-12-02 the installed NVR plugin was rebuilt (`main.nodejs.js` on disk is dated
Jul 15, the same day the sideloaded hardened ONVIF plugin was built — consistent with
a broader plugin refresh that day). Every time NVR's TypeScript source is rebuilt,
its webpack/terser minifier reassigns short variable and function names based on
scope-local ordering. **A targeted function does not need to change at all for its
minified name to shift** — an edit anywhere earlier in the same module can ripple the
renaming through everything after it. Our patches match exact string literals keyed
to specific minified names (`Wa`, `gc`, `bu`, `sc`), so a silent NVR rebuild with zero
logic changes was enough to make every `original` string stop matching. The patcher
correctly reported `UNKNOWN` (pattern not found at all) instead of silently doing
nothing, which is exactly how this was caught rather than going unnoticed.

This is the structural weakness of string-replacement patching against a
closed-source, minified bundle: there is no semantic anchor to patch against — only
incidental minifier output that can change on any unrelated NVR release, even one
invisible to us (no version string, no changelog).

**What changed (old minified name → new minified name, as of 2026-12-02):**

| Fix | Old name | New name | Note |
|---|---|---|---|
| 1 — mkdir before writeFile (session metadata) | `Wa` | `Qr` | function renamed only; logic unchanged |
| 2 — mkdir before writeFile (thumbnail cache) | *(inline, unnamed)* | *(inline, unnamed)* | matched as-is; unaffected by renaming |
| 3a — `gc()` default threshold | `gc`, default `n=.1` | `_o`, default `n=.15` | function renamed **and** NVR's own shipped default moved from 0.1 to 0.15 independently of us; patch re-targeted at `0.15 → 0.2` to preserve the original 3-tier headroom intent |
| 3b — pruner call site | `bu(...)` | `ed(...)` | function renamed only |
| 3c — recording-stop threshold | `sc(t)` | `lo(t)` | function renamed only |

**How it was found and fixed:** re-ran `patch-nvr.py --check` against the live
bundle, confirmed 0/5 applied, then located each new minified name by grepping for
surrounding literal context that *doesn't* change with minification — string
literals (`"Low disk space, stopping recording."`) and structural patterns
(`try{await t.promises.writeFile(a,e),`). Updated the `original`/`patched` string
pairs in `patch-nvr.py` to match (the pre-edit script is preserved in
this commit's parent, `27244baa`), verified each new string's uniqueness in the bundle
(`grep -c` = 1 for all five, so the replacement can't silently hit the wrong call
site) before reapplying, then ran `--restart` and confirmed via
`docker exec scrypted ps aux` that the NVR process and its per-camera fork workers
came back up cleanly with no crash loop.

**Takeaway for future maintenance:** `patch-nvr.py --check` should be run **before**
any NVR-adjacent change (server rebuild, Scrypted update, or just periodically) —
not only right after applying it. An `UNKNOWN` result doesn't mean "nothing to do,"
it means the patch has silently stopped protecting production and needs
re-targeting exactly like this. Worth adding `--check` to the daily restart cron so
drift like this is caught automatically instead of discovered mid-unrelated-task.
