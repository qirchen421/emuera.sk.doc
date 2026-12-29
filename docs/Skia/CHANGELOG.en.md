# Changelog

All notable changes to Emuera-SKIA will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [21.0.0] — Faster startup loading (O(1) lazy-table dedup / Preload skips lazy directories / rename regex precondition); RPK extends `game.pak` (bundle `ERB/` and `bad/`, in-pack version for lazy tables, `LOADTEXT` pack fallback)

### Added

- **Game pack `game.pak` (RPK Phase 2)**: the resource-pack capability extends from `resources/` to `ERB/` and `bad/`. Alongside `resources.pak` / `resources.zip`, `game.pak` / `game.zip` can be loaded (two slots; the v2 index stores `version = (crc32 << 32) | length` per entry). A same-named file on disk wins; the pack only fills gaps. `ERATW_FORCE_PAK=1` forces pack lookup. `ERB/` and `bad/` can be distributed inside `game.pak` without extracting (extracting still works)
- **In-pack version for the lazy-loading table**: validation and writing of the lazy-loading table now use the in-pack entry version as well as disk mtime; replacing `game.pak` re-reads only lazy files that actually changed (no full-table invalidation). The `lazyloading*.bin` format and `LAZY_VERSION=1` are unchanged
- **`LOADTEXT` pack fallback**: string-argument `LOADTEXT` resolves relative paths against cwd, then `Program.ExeDir`, and falls back to the pack when disk misses (all 6,572 `bad/bad_apple*.txt` frames can play without extracting). Integer `LOADTEXT` (save text) and `SAVETEXT` are unchanged
- **Headless pack awareness**: the `Emuera.Headless` startup directory check consults the pack too, so a layout with `game.pak` and no `ERB/` on disk can start

### Changed

- **Faster startup loading**:
  - Lazy-table dedup changed from linear scan to a per-file-name cache (O(1)); table load 1.47–2.16 s → 0.21–0.34 s, content and format unchanged
  - `Preload` now skips the lazy directories listed in `lazyloading.cfg` at startup instead of reading and decoding the whole lazy tree (about 196 MB on eraTW; uncached files are read from disk on first use). `File:Preload:End` 1.14–1.74 s → 0.21–0.25 s, startup peak working set about −426 MB (measured on eraTW)
  - The rename regex gains a precondition requiring both `[[` and `]]` in the line (regex and replacement logic unchanged; lines entering the regex −99.11%)
  - `ClearAndCompact` at the end of compilation is kept as before (the relaxed variants added +127–160 MB steady-state memory)
- **Unified pack lookup**: file enumeration and version lookup go through one virtual file layer (union of disk enumeration and pack entries; pack-only entries appended in relative-path order). Switching between disk and pack rebuilds the whole table once due to differing version domains, then stabilizes (expected behaviour)

### Fixed

- Fixed `Emuera.Headless` exiting with code 2 when `game.pak` is present but `ERB/` is absent on disk

### Verification (summary)

- `dotnet build Emuera.sln -c Debug --no-incremental`: 0 error / 977 warning (matches Skiav20.1.0 baseline); `Emuera.Headless` Debug: 0 error / 23 warning; `EncodingHandler.Tests`: 305 passed / 0 failed
- No-pack regression: `已记录 2596`, parse counts 705337/28090/9284, both lazy tables byte-identical to baseline, 9877 enumerated entries identical; pack mode (real `game.pak`, 11,929 entries = ERB 5,357 + bad 6,572): first BuildTable has 2596 entries = ZIP CRC/length, second run Loaded; changing 1 lazy file yields only 1 Changed, changing an eager file leaves the table untouched; mixed disk-first, `ERATW_FORCE_PAK=1`, `bad/bad_apple*.txt` 6,572/6,572 character-identical to disk, CP932 / UTF-8 BOM / missing `""` / integer `LOADTEXT` and `SAVETEXT` all verified
- `dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` yields 23,813,980 B with `ProductVersion = 1824+v24+EMv18+EEv56+Skiav21`
- Desktop real-device testing confirmed by the user; not verified: full 6,572-frame `@BADAPPLE` playback and frame timings (replaced by sampling + full real-pack direct reads), full `ERATW_FORCE_PAK=1` startup (no `plugins/` in pack; environment limitation)
- **Android (SkiaX)**: kernel synced to Skiav21; **Android version**: `0.85.1` → `0.86.0` (versionCode 86 → 87); APK built and confirmed on a real device by the user

## [20.1.0] — AnalysisMode single/multi-file compile checking rebuilt (two-stage label index + target-only function body parsing; structured diagnostics written directly to `Analysis.log`/stdout; `--analysis-all`)

### Added

- **Positional `.ERB` compile checking (AnalysisMode)**: `Emuera.exe --ExeDir <dir> <target1.ERB> [...]` checks only the given one or more files (extension case-insensitive; relative paths resolve against cwd, then `--ExeDir`, and are normalized and de-duplicated). Directory positional arguments are rejected by default (stderr + `rc=2`, guiding to pass concrete files or explicit `--analysis-all`). New `--analysis-all` fixes recursive collection of every `.erb` under `<ExeDir>\ERB` (independent of `SEARCH SUBFOLDERS`); usable alone or combined with positional files.
- **Structured diagnostics and stable output**: in AnalysisMode `ParserMediator` collects warnings filtered to the target files into a dedicated list (bypassing the display buffer, so no `MaxLog` FIFO truncation) and writes identical diagnostic lines to `<ExeDir>\Analysis.log` (UTF-8 without BOM) and stdout: `警告Lv{level}:{file}:第{line}行:{mes}` (fatal: `错误:{file}:第{line}行:{mes}`). Stdout ends with `ANALYSIS_RESULT: targets={N} lv1={a} lv2={b} lv3={c} errors={d} rc={rc} elapsed_ms={ms}`; phase timings go to stderr as `ANALYSIS_PHASE: init_ms=… stage1_ms=… stage2_ms=… write_ms=… total_ms=…`.
- **Exit codes 0/1/2 with automatic exit**: `rc=0` = no Lv2/Lv3/errors (Lv1 listed but non-blocking); `rc=1` = any Lv2/Lv3/errors; `rc=2` = argument/usage or initialization fatal error (stderr message, no dialog). After flushing diagnostics it calls `Environment.Exit(rc)`; no title wait, no `MessageBox`, no key wait. Passing `--CliDebug` by mistake does not enter the stdin JSON Lines protocol either.
- **Undefined-function coverage**: undefined `CALL` emits a positioned Lv2 warning directly from `setJumpTo` (no longer silently accumulated only in `warningDic`); undefined `CALLF` uses the localized full message uniformly; undefined expression functions emit a positioned Lv2 warning from `ExpressionParser` (still returning `NullTerm(0)`).

### Changed

- **Two-stage parsing**: stage 1 scans every `.erb` under `<ErbDir>` with `loadErb(..., isLazyLoading:false)` to collect the full label skeleton (no function-body argument AST, no lazy-loading table read/write, no `lazyloading*.bin` writes); stage 1.5 sets `labelDic.Initialized=true` and clears `tempDic`; stage 2 calls `ParseFunctionWithCatch` only for all `FunctionLabelLine`s of target files (ignoring `Depth`/`IgnoreUncalledFunction`/`useCallForm`). Cross-file and lazy-directory command labels resolve; non-target files are not parsed and their warnings are filtered out.
- **AnalysisMode forces `DebugMode=true` (without enabling `CliDebugMode`)**: `[IF_DEBUG]` blocks, `;#;` debug lines and debug-instruction argument parsing take effect; AnalysisMode skips `debug.config` loading and `debug/` directory creation and suppresses `Loading...`/per-label `@NAME` output.

### Fixed

- Eliminates the old AnalysisMode false positives caused by `LabelDictionary.Initialized=false` (≥99.6% of the old full-tree 11,012 warnings), the silent undefined-`CALL` hole, and `Analysis.log` display-buffer FIFO truncation (which lost the earliest 1,013 entries); argument errors no longer show a `MessageBox` and exit with `rc=0`.

### Verification (summary)

- `dotnet build Emuera.sln -c Debug --no-incremental`: 0 error / 978 warning (matches Skiav20.0.1 baseline); `Emuera.Headless` Release: 0 error / 23 warning; `dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` yields `ProductVersion = 1824+v24+EMv18+EEv56+Skiav20.1.0`. On independent `%TEMP%` snapshots: 4 positive-control groups `rc=0` with 0 diagnostics; negative controls N1/N2/N2b/N4/N5/N7 all `rc=1` at the correct file/line (N7 covers both `[IF_DEBUG]` and `;#;`); U1–U3 `rc=2` without dialogs and U4 exits automatically even with `--CliDebug`; target isolation holds; `--analysis-all` over 4525 targets gives `lv2=0` (`SELECTCASE` 871→0, `MAKE_STR`/`MAKE_INT` 6,154→0); non-AnalysisMode headless `layout_log` PASS; `Analysis.log` matches stdout diagnostics line-for-line (including a 60-diagnostic sample). Not verified: long desktop GUI real-device regression, Android device/APK.

## [20.0.1] — Fixed block placeholder reservation failing once history reaches `MaxLog` (lost box heights / overlapping following blocks)

### Fixed

- **Block placeholder reservation lost when history reaches `MaxLog`**: in `addRangeDisplayLine`, once `displayLineList.Count` is at `Config.MaxLog`, each `addDisplayLine` append evicts one line from the head, so after the loop `Count` still equals `startIdx`; `ApplyBlockPlaceholderReservation(startIdx)` returns early (`Count <= startIdx`) ⇒ placeholder rows for relatively positioned top-level divs are never materialized and following blocks overlap (measured with history full at 1500: toggling style 2 → classic → style 2 left the QOL page with `rows` 10 instead of 36). Fix: record the `deletedLines` baseline before the loop, then pass `max(0, startIdx - evicted)` (actual evicted count) as the effective start; when `MaxLog` is not full `evicted = 0`, so behavior is unchanged. Affects only HTML `<div>` block placeholder reservation (Skiav20+); no ERB syntax, save data, or EWP protocol changes.
- **SkiaX (Android)**: `feature/xamarin` syncs the kernel fix; the independent SkiaX copy `Emuera.Xamarin/Platform/GameView/EmueraConsole.Print.cs` receives the same fix; **Android version**: `0.85.0` → `0.85.1` (versionCode 85 → 86, for kernel Skiav20.0.1).

### Verification (summary)

- `dotnet build Emuera.sln -c Debug --no-incremental`: 0 errors / 978 warnings (matches baseline); `Emuera.Headless` Release: 0 errors; `dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` produces `ProductVersion = 1824+v24+EMv18+EEv56+Skiav20.0.1`; headless comparison (`MAX HISTORY LOG LINES:80` full-history fixture): before the fix `rows=10` / snapshot 610 lines, after the fix `rows=36` / snapshot 636 lines (identical to the 1500 configuration); SkiaX `Emuera.Xamarin.Core` builds for both TFMs with 0 errors. Not verified: real desktop GUI, Android device/APK.

## [20.0.0] — HTML `<div>` nested box layout (box tree / auto height / block placeholders / shared borders in rows); headless entry default debug mode and `time.log` fix

### Added

- **HTML `<div>` nested box tree (E2-1)**: nesting `<div>` is supported within a single `HTML_PRINT` call (root = level 1, up to 4 levels; exceeding raises `NestedTag`, extra `</div>` raises `UnexpectedCloseTag`, unclosed raises `TagIsNotClosed`, missing `width` raises `NotSetAttribute`). A nested child box's `xpos`/`ypos` are relative to the parent's content box.
- **Auto height and block placeholders**: when `height` is omitted the box auto-sizes (content lines × line height + padding/border, also aggregated with the visual bottom of child blocks including top/bottom `margin`, taking the larger value). The visual height of a relatively positioned top-level div enters the document flow; placeholder rows `max(1, ceil((boxHeight − 1) / lineHeight))` are counted in `LINECOUNT` (`CLEARLINE` consumes placeholders first; they materialize into empty-text logical lines before waiting for input). Line-by-line equivalent to the old `HTML_PRINTL_ROWS` blank-line pattern.
- **`display='row'` container and `gap`**: direct child `<div>` boxes lay out left to right in document order (child `xpos` ignored, `ypos` kept as a vertical offset); adds `gap` (1–4 values parsed like `margin`; horizontal spacing uses only the left value `gap.Left`; when `gap > 0` adjacent child boxes do not share borders).
- **Shared adjacent borders in rows (E2-2)**: between adjacent direct sibling boxes of a `display='row'` container (`gap.Left==0`, adjacent horizontal margins 0, overlapping vertical ranges) only one vertical border is drawn (width/color from the thicker side, left on a tie; the non-owner yields only in the overlap). Transparent fallback recognizes only the exact `Color.Transparent` value (`#00000000` and other alpha=0 colors do not fall back; the shared line is not drawn).
- **EWP and legacy frontend compatibility**: `spans.children` recursively emits nested divs (≤4 levels, optional `shared` for child boxes on a shared edge); legacy `legacy.line` flattens nested/row lines (single-level old divs remain byte-identical).
- **Headless entry default debug mode (WF-5 E1)**: the standalone `Emuera.Headless` entry now defaults to `DebugMode=true` (`[IF_DEBUG]` / `;#;` / `IS_DEBUG()` / `DEBUGPRINT*` active), aligned with desktop `--ewp-headless`; desktop GUI behavior is unchanged.
- **Android 0.85.0 sync (SKIAX-1)**: the independent SkiaX copy syncs E2 div capabilities (box tree / auto height / block placeholders / row / shared borders / `gap`) and `IsInsideDiv` inline drawing adaptation; **Android version**: `0.84.0` → `0.85.0` (versionCode 84 → 85, for kernel Skiav20); Android real-device testing pending.

### Changed

- **`margin` is now a CSS-style outer margin (Changed)**: the previous inward behavior that subtracted from content width is replaced by an outer margin (top/bottom enter block placeholders; left/right affect row layout and box position); production ERBs have no `margin=` usage, external scripts using `margin` should be rechecked against the new semantics.

### Fixed

- **Loading time log `time.log` was always 0 bytes (WF-5 E2)**: the file stream previously declared inside `if (Config.DisplayReport)` in `EmueraConsole.Initialize` was released at block exit and never flushed; it now lives for the whole method with `try/finally` Flush/Dispose (covering the `process.Initialize` failure early return and exceptions). With `DISPLAY LOADING REPORT:YES`, `Init:Start`…`Init:End` are written correctly.

### Verification (summary)

- `dotnet build Emuera.sln -c Debug --no-incremental`: 0 error / 978 warning (matches clean baseline); desktop real-device smoke SMOKE-1: 36 PASS + 1 observation (transparent border limitation, not promised) out of 37, 0 FAIL; headless fixtures confirmed `[IF_DEBUG]`/`;#;` lines and `time.log` (600 B / 23 lines). Unverified: Android real device, desktop WF-5 regression, `process.Initialize` failure early-return path (static argument).

## [19.0.1] — Lines inside a filled HTML div no longer draw `TEXT_BGC` on top (fixes the double-layered INFO frame background); F11 fullscreen no longer topmost

### Fixed

- **Lines inside a filled div skip `TEXT_BGC` (MR!24)**: a `<div>` whose `color` attribute has a non-zero alpha is treated as a filled frame background, and div child lines falling inside its rectangle no longer draw the `TEXT_BGC` line background. Divs with `color` omitted or alpha 0, and ordinary lines, still use `TEXT_BGC` as before; `TEXT_BGC_ON` / `TEXT_BGC_OFF` semantics and ERB calls are unchanged. **Scope**: desktop Skia `Skiav19.0.1+` and Android `0.84.0+` (Xamarin independent copy); the EWP frontend (eraWire) does not include it
- **F11 fullscreen no longer topmost (FS-1, desktop only)**: fullscreen now uses borderless maximization; it still fills the current monitor and covers the taskbar / Start menu area, but no longer sets the window topmost (Alt-Tab or clicking other windows can cover the game normally). Exiting restores the previous window state; no new configuration options
- **Fix: Android port sync (MR!24)**: Android 0.84.0 syncs the "lines inside a filled div do not draw `TEXT_BGC` on top" semantics (Xamarin independent copy)
- **Android version**: `0.83.0` → `0.84.0` (versionCode 83 → 84, for kernel Skiav19.0.1)

## [19.0.0] — Dual-delimiter FORM generalization (`{}` and `%…%` both expand any expression; `{}` first standard, `%…%` fallback); fix `<b>`/`<i>` styles not applying

### Added

- **FORM interpolation `{}` / `%…%` generalization (FRM-1)**: both delimiters now accept any expression and dispatch the formatter by the expression's static type — `String` → `formatPercent` (with `LangManager.GetStrlenLang` full-width alignment), `Integer` / `Float` → `formatCurlyBrace` (numeric `ToString()`; Float uses the default `double.ToString()`). `{string}`, `%number%`, `{"literal"}`, `%123%`, `{cond ? "yes" # "no"}` are all valid (the expression ternary separator is `? #`, not `? :`); normal expansion (including width and `LEFT` alignment) is equivalent, differing only in the empty-expression error text (`EmptyBrace` / `EmptyPer`). **`{}` is the first standard; `%…%` is demoted to a compatibility fallback**
- **Portability boundary**: the above is a **Skia variant (Skiav19+)** extension; original Emuera still accepts only integers in `{}` and only strings in `%%`, so scripts using `{string}` / `%number%` are not portable to the original engine. The lexer is unchanged, so the top-level `%` (modulo) inside `%…%` remains restricted — write modulo as `{A % 100}` or `%(A % 100)%`
- **Implementation and verification (summary)**: only `StrForm.FromWordToken` changed (unified dispatch via `GetEraType()`, type checks kept); `dotnet build -c Debug --no-incremental` 0 error / 977 warnings (same as baseline); 14/14 cases pass, legacy-syntax regression is character-for-character identical

### Fixed

- **Desktop `<b>` / `<i>` styles not applying (FIX-2)**: `SKPaint.FakeBoldText` / `TextSkewX` are no-ops on the `SKFont` overload of `DrawText`; now set `Embolden` / `SkewX` on `SKFont` and propagate when splitting fonts
- **Android APK `<b>` / `<i>` styles not applying (FIX-5)**: same cause; `Font.Style` now writes `SKFont.Embolden` / `SkewX` and propagates it
- **Android version**: `0.81.1` → `0.83.0` (versionCode 82 → 83, for kernel Skiav19)

## [18.0.2] — Fix static semantics of built-in private variable `LOCAL` (wrongly cleared per call by ExecutionContext); keep `ARG` dynamic

### Fixed

- **`LOCAL` family is retained across calls again**: `LOCAL/LOCALS/LOCALF` are static built-in private variables, stored per function label and not reset between calls to the same function. After `ExecutionContext` was introduced, `GetArrayLocal()` routed everything to `CurrentContext`'s per-call arrays, clearing `LOCAL` every call; it now uses the token-owned persistent `FallbackArray()`
- **`ARG` family stays dynamic**: `ARG/ARGS/ARGF` are still bound by `IntoFunction` with arguments or defaults on every call, and continue to use `ExecutionContext`'s per-call arrays (preserving dynamic semantics and recursion isolation)

## [18.0.1] — Fix `DUMPRAND` state write-back (SparseArray copy left new saves with RAND always 0); change `UseNewRandom` default to `true`

### Fixed

- **`DUMPRAND` now writes back to `RANDDATA`**: `SparseArray<T>.ToArray()` returns a new array, so `MTRandom.GetRand()` only updated the copy and `RANDDATA` never changed. `DumpRanddata()` now calls `RANDDATA.FromArray(state)`, restoring `DUMPRAND` → `INITRAND` save/restore semantics
- **New saves no longer get stuck at RAND 0**: when `RANDDATA` is all zeros in a new save, `DUMPRAND` followed by `INITRAND` loaded that all-zero state into `MTRandom`, making `RAND` always 0 and allowing `WHILE` loops that depend on random branches to spin forever. `DUMPRAND` now saves the real state

### Changed

- **`UseNewRandom` now defaults to `true`**: when `setting.json` is missing or has no `UseNewRandom` field, the new fast random algorithm is used. An explicit `false` still selects `MTRandom`
- **Version signature**: `Skiav18.0` → `Skiav18.0.1`

## [18.0.0] — Constant-table declarations (CONSTTABLE), multi-dimensional `#DIMF`, and declared length for 1D built-in arrays

### Added

- **`CONSTTABLE` declarations for `#DIM` / `#DIMS` / `#DIMF`** (aliases `常数表` / `常数数组`): values and dimension names are read from a same-named file, so no inline initialiser is needed. Supports 1D (`[index, name, value]`) and 2D (`@1` / `@2` at (2,1) and (1,2)); name subscripts do not depend on `USE ERD`
- **Value-table lookup and merging**: `CSV/<name>.csv` is the main table, `CSV/<name>.erd` and `ERB/**/<name>.ERD` are supplements (main wins; conflicts raise an Lv1 warning). If the main table is missing or does not fit the declared size, the next candidate is used; a same-named `.als` alias file is loaded automatically
- **`#DIMF` now supports 1–3 dimensions**: plain float variables, `SAVEDATA`, `GLOBAL`, and function-local static/dynamic variables may use 2D/3D
- **Declaration constraints**: `CONSTTABLE` requires an explicit size, rejects inline initialisers, and is only allowed in ERH; `#DIMF CHARADATA` is rejected

### Fixed

- **Declared length for 1D built-in arrays**: binary saves now write and restore `max(runtime length, VariableSize.CSV declared length)`. After loading a shorter old save, elements inside the declared range (e.g., ITEM:1165) are no longer lost

### Changed

- Invalid indices/values in 2D tables: a main table fails (falling back to the next candidate when available), a supplement warns and skips. Empty cells are treated as defaults (`0` / `0.0` / `""`)

## [17.4.0] — Single-file resource pack (resources.pak) + read-only file encoding detection (dev build, unreleased)

### Added

- **`resources.pak` single-file resource pack**: a new `ResourceStore` packs the images and image CSVs under `resources/` into one ZIP container shipped with the game. Lookup order is **disk → pack** (a same-named file on disk always wins; the pack only fills gaps). With no pack present, behaviour is byte-for-byte identical to before
- **Two runtime modes**: in index mode the pack's `.rpk-index.bin` is read once at startup, then entries are read directly with `RandomAccess` (lock-free, `ArrayPool`-reused buffers); if the index is missing or corrupt it degrades to `ZipArchive` plus a global lock with item-by-item identical semantics. `ERATW_FORCE_PAK=1` forces pack lookup
- **Eight image-layer read points wired up**: bitmap cache / animation frames / sprite metadata / `GCREATEFROMFILE` all switch to "pack bytes first, disk path as fallback"; `GetInfo` reads width/height straight from the index (0 I/O: 3~4 ms for 200 images vs 103~125 ms on disk)
- **CSV in the pack**: CSV sources become "disk ∪ pack", de-duplicated by full absolute path (disk wins); in-pack CSVs are parsed via `MemoryStream` plus encoding detection — ⛔ never plain UTF-8 decoding (CP932 would be garbled)
- **`SpriteMeta` moved to an in-memory dictionary**: the in-memory SQLite table is replaced by a `Dictionary`; row order matches the old `ORDER BY FrameIndex` line for line, and disk-scenario load time drops 46% at the median
- **Android port wired up in step** (Android 0.80.0): the three image-layer files and the four fallback delegates switch to "bytes first, path as fallback", and `ResourceStore.Configure` is injected after `PathProvider` at startup
- New `tests/EncodingHandler.Tests` covering encoding, read-only files, I/O exceptions, stream position, and disk/pak resource loading

### Changed

- `LoadContents` early-return condition is now "directory missing **and** no usable pack" — a release package may keep only a single readme inside `resources/`
- `GCREATEFROMFILE` existence check moves from `File.Exists` to `ResourceStore.Exists` (disk ∪ pack, a superset of the former)

### Fixed

- Encoding detection now requests read access only: resource CSVs that are readable but not writable no longer fail to load because of a superfluous write request
- CP932 fallback happens only when UTF-8 decoding fails; missing files, access denials and other I/O errors propagate as-is instead of being reported as a successful load
- Stream detection restores the caller's position on both the success and the exception path; CSV error-source echoes detect the encoding from the file actually read

### Verification (2026-11-17)

- Desktop: reaches the title screen in a directory with zero images and zero CSVs under `resources/`; 411 sampled sprites show `NULL=0` / 0 not-created; index mode vs degraded mode show 0 differences across 411×10 fields; all 3,374 index entries / 572.4 MiB are byte-identical to `ZipArchive` reads
- `Emuera.csproj` / `Emuera.Headless.csproj` both 0 error; the user replied "test passed" for the dev-repo 17.4 smoke test (window launch / standing art / background)
- Android: Core dual-TFM 0 error, APK 0 error; user device test passed

***

## [17.2.0] — EWP button surface and repaint timing (G1 / H5) + hover keep-alive

### Added

- **HTML button spans** (additive inside `legacy.spans`; no new cap, `hello.proto` unchanged): the top-level `BuildSpans` and the div child `BuildDivChildrenCore` emit `kind:"button"{start,end,x,advance,value[,title]}` at button span boundaries (div children also carry `y` / `depth`, with `x` relative to the div content box). Styling and text stay on text spans; older frontends fall back to the `unsupported` counter
- **Legacy event buffering during `REDRAW 0`** (H5): `line` / `clear` events are not sent directly but released as one batch at native repaint points (`CliFramePainted`), input boundaries (`OnWaitInput`), `snapshot`, `sys.state` and before terminal states; valve at 4096 items / 16 MB, `ClearDisplay` drops buffers of a dead scene

### Changed

- **Release ordering hardened** (H5-2): flush the pending batch before sending directly (new lines from `REDRAW 1` must not arrive before buffered ones); the `OnWaitInput` fallback release now runs before the `inputReq` null check; `batchBufBytes` counts real UTF-8 bytes
- **`--ewp` / `--ewp-headless` no longer inherit the `Config.FPS` repaint throttle**: `msPerFrame` is pinned to `1000/60` (debounce kept, GUI behaviour unchanged)
- **Div button surface collected per visible line range**: `CollectSelectableButtons` returns only on-screen div buttons, so scrolled-away historical buttons no longer enter `input.request.buttons` (the full form stays for the CLI screen / diagnostics)
- **`<div align=…>` accepted and ignored** (`left` / `center` / `right`): an unknown attribute used to drop the whole HTML line; geometry still comes from `xpos` / `width` / `height`
- **Hit-test geometry unified**: the duplicated row/div hit-test traversals in `MoveMouse` and `HitTestButtonAt` are merged into `HitTestButtons` (with a `HitPolicy` of three knobs: bottom line / overlap collection / div layer order), so the paint side and the rect self-check oracle share one implementation; visible behaviour unchanged
- **Version signature**: `Skiav17.1` -> `Skiav17.2`

### Fixed

- **Hover highlight kept alive across full relayouts**: `ButtonIsPointing` compares object references, so after a relayout (`CLEARLINE` + reprint / HTML rebuild) rebuilds the buttons, `pointingStrings` only holds the previous generation and the highlight does not return until the next mouse move (waits without `Timelimit` had no fallback at all). Generation pruning and hit re-computation now run at the `RefreshStrings` paint boundary (after `verticalScrollBarUpdate()`, before `window.Refresh()`); hit input uses the **logical** coordinate cached by `MoveMouse`, and windowless (`EwpHeadlessMode`) returns early
- **Tooltip identity switched to a content key** (`Title` + the button's own text + `PointX,Width`): reference comparison reset the balloon every frame on relayout-heavy screens, so the 400 ms delay never elapsed; `lastPointingString` still serves rikaichan by reference
- Removed the `MoveMouse` fallbacks in `endTimer` x2 / `InputMouseKey` / `endMacro` (they only ran under `inputReq.NeedValue` and read physical coordinates)

### Unverified

- GUI eyeball pass on hover / tooltip (the user smoke-tested: highlight stays lit on the animated map, tooltip works)
- Android device (SkiaX side only verifies the dual-TFM build)

### Verification (2026-11-05)

- `dotnet build Emuera.sln -c Debug` 0 error (971 pre-existing CA warnings); `Emuera.Headless` 0 error
- eraWire `g1_button_gate` / `h5_redraw_gate` / `g3_sprite_rt_gate` / `g4_title_img_gate` / `imgset6_fe_probe` PASS; `t7_docs_audit` PASS
- eraWire `pixel_frame_gate --headless` PASS

***

## [17.1.0] — Runtime sprite invalidation (R-IMG-1b)

### Added

- **`sprite.invalidate`** (joins cap `sprite.export`; no new cap, `hello.proto` unchanged): `{texture,rev}` / `{all:true,rev}`. `rev` is a **watermark**: invalidation runs immediately on the script thread while events coalesce at frame boundaries
- `EwpSpriteExport.Invalidate(name)` / `InvalidateAll()`: invalidate by name / wholesale (map, LRU and the byte ledger kept in sync; `revSeq` never rewinds)
- `AppContents` static events `SpriteDisposed` / `SpriteDisposedAll`: fired by `SPRITEDISPOSE` / `SPRITEDISPOSEALL` and when a same-name `SPRITECREATE` replaces an entry

### Changed

- A stale rev returns `sprite.data.fail{code:"expired"}` (not `not_found`). `ClearDisplay` / `sys.title` are exceptions: snapshot and `expired` are cleared together and old revs return `not_found`
- **Version signature**: `Skiav17` -> `Skiav17.1`

### Unverified

- Eyeball check of the real `MOB_SYSTEM` preview rebuild chain

### Verification (2026-11-04)

- eraWire `rimg1b_sprite` / `rimg1b_fe` / `tierb` PASS; `t7_ci` 15 suites PASS

***

## [17.0.0] — Memory optimisation and background snapshots out of preview (16.6.14 / 16.6.15 rolled up)

> 16.6.14 / 16.6.15 were `develop-skiasharp` development builds and were never shipped on their own. This release publishes both together; details remain in the 16.6.14 / 16.6.15 sections below.

### Added

- **CBG composite snapshot export** (cap `bg`): `bg.set` / `bg.data` / `bg.fail` / `bg.clear`, FE→VM `bg.req` (re-fetch by rev), `legacy.textbgc` global text-background event, and additive `bg{rev,w,h,has,textbgc}` in `sys.state` / `snapshot.full`. The snapshot contains only "clear colour + baked SETBGIMAGE layer + CBG"; text lines, inline `escapedParts` and `SETIMAGELAYER` layers are **not** included (EWP semantic events carry them)
- `meta.metrics` gains `bgDropped` / `bgSkippedIdentical` (bg export diagnostics; deliberately named apart from pixel's `dropped` / `writeDropped`)
- **Credit-window ack wakes immediately**: `NoteAck` now calls `Monitor.PulseAll(ackGate)`, so the writer no longer waits out the 250 ms timeout (burst throughput no longer trickles)

### Changed

- **Memory optimisation**: `Preload.ClearAndCompact()` after ERB/CSV compilation (drop source cache + full compacting GC + LOH `CompactOnce`; measured on eraTW: title screen working set 1.08 GB → 0.67 GB, after load 1.36 GB → 1.01 GB). `SharedBitmapCache` switched from "max 200 entries" to a **256 MB hard byte-budget LRU**; `AnimSpriteCache` gains a 256 MB frame-byte budget; `SKBitmap.Decode` moved out of the global lock
- **Version signature**: `Skiav16.6.15` → `Skiav17` (`1824+v24+EMv18+EEv56+Skiav17`)

### Unverified

- GUI `Emuera.exe --ewp` + minimised startup boot race (`meta.state` stuck at boot, ~50% reproduction; unrelated to the bg feature, tracked as a startup-side issue)

### Verification (2026-11-04)

- `dotnet build Emuera.sln -c Debug` 0 errors (950 pre-existing CA warnings); eraWire `rimg1a_bg_gate` PASS (`bg.set`×20 / `bg.data` 8 revs / `bgDropped=14` / `bgSkippedIdentical 0→2` / `pending` positive case / old FE sees zero events)
- eraWire `t7_ci` all 12 suites pass functionally (`n2` text hashes re-run on this build's GUI engine)
- headless real staging (4100 ERB files): first line in 7.7 s, working set 732 MiB (no-render basis)
- Audio listening, GUI screenshots and VN feel remain user-side smoke tests

***

## [16.6.13] — EWP audio v1 (P3-E: AudioLedger v2 / 6 ERB built-ins)

### Added

- **v1 ledger** (cap `audio.instances`): monotonic handles (never reused in a session; 0 = rejected), 8-state machine with terminal retention, `priority` / `steal:none` / `maxVoices` / `maxInstances` admission and stealing, `stolenBy`. The 11 legacy slots are excluded from the limits and can never be stolen
- **Buses**: `master` / `bgm` / `se` / `voice` with `volume` / `mute` / `stop_all`; duck rules (multiple rules take `min`; the default `voice→bgm` −12 dB is installed only with `audio.bus`)
- **Transitions**: `fadeIn` / `crossfade` / `seek` / `if_changed`; `audio.sync` full rebuild (the first v1 event of a session, ≤128 KiB)
- **v1 events**: `audio.play` / `ctl` / `bus` / `duck` / `sync`; handle-shaped `audio.state` / `fail` plus `audio.device` / `audio.bus.state`; `sys.state.audio` v1 additions
- **6 ERB built-ins**: `AUDIO_PLAY` / `AUDIO_CTL` / `AUDIO_BUS` / `AUDIO_DUCK` / `AUDIO_QUERY` / `AUDIO_BUS_QUERY` (fail-closed in v0.2 sessions)
- In v1 mode the old 6 commands / 5 methods map to v1 events; `STOPSOUND` only stops the old 10 slots' `playing` / `deferred`; no `audio.bgm` / `audio.se` double-send

### Changed

- `hello.caps` adds `audio.instances` / `audio.bus` / `audio.transitions` / `audio.meta` (old FEs ignore them)
- Audio intents before hello.ok are recorded in the v1 shadow and rebuilt by `audio.sync`; v0.2 / no audio still discard them (no resend)

### Verification (2026-10-31)

- eraWire `r_aud_wire.py --g1v1` **PASS 139/139**: 55 handles (44 new + 11 legacy) late-connect sync 75,031 B ≤128 KiB, sync is the first v1 event, stealing / `steal:none` / per-track limit, `STOPSOUND` × `deferred`, unknown-handle reports, `no_device` lock and `restored`, degradation matrix without `bus` / `transitions` / `meta`
- v0.2 zero regression: `--g1` 120/120; `--g4` old FE sees 0 v1 events
- Real devices / listening / PCM remain a user smoke test; ⛔ not claiming audio is available
- Version signature: `Skiav16.6.12` → `Skiav16.6.13`

***

## [16.6.12] — Animation frame tables inside `div.children` (N-4 wrap-up)

### Added

- **Optional `anim{count,delays}` on div child `img`**: same shape as top-level spans (cap `sprite.export`). Previously only top-level inline `<img>` carried a frame table, so animated sprites inside `div.children` were treated as static images; old FEs ignore the key and the protocol version is unchanged
- Negative `rev` in `sprite.req` keeps its meaning (`frame = -rev-1`); div-level animation reuses the same on-demand frame path

### Verification

- eraWire `r3c_anim_gate` div case PASS: a real `<div><img anim></div>` child span carries `anim{count,delays}`, and pseudo-rev frames match the source frame pixel-for-pixel; Godot FE offline checks confirm div-child request/hit/phase independence
- Version signature: `Skiav16.6.11` -> `Skiav16.6.12`

***

## [16.6.11] — Animation frame export (R-3c: multi-frame ANIME / animated webp)

### Added

- **`anim{count,delays}` on spans** (cap `sprite.export`): frame tables for animated sprites. `SpriteAnime` (ANIME CSV) and `SpriteAnimated` (multi-frame animated files) share one shape; old FEs ignore the key
- **Negative `rev` in `sprite.req` = animation-frame pseudo key** (`frame = -rev-1`): captures that frame into the existing LRU/rev/failure semantics (96 entries / 32 MiB); success returns `sprite.data{…,"frame":k}` with the pseudo key echoed in `rev`, failure goes to `sprite.data.fail`
- `SpriteAnime` / `SpriteAnimated` gain `FrameCount`, `GetDelays()` and per-frame drawing

### Verification

- eraWire `r3c_anim_gate` **PASS (both types)**: animated webp (159 frames × 270×270) frames 0/79/158 and ANIME CSV (121 frames × 500×500×42 ms) frames 0/60/120 all match the source pixel-for-pixel; FE offline render test PASS
- Correction: the earlier observation that "l13 webp falls back to a static first frame" **does not hold** — that run used the 16.6.10 build, which did not yet include this feature
- Version signature: `Skiav16.6.10` -> `Skiav16.6.11`

***

## [16.6.10] — EWP `sys.scroll` (programmatic scrolling) and snapshot scroll position

### Added

- FE→VM `sys.scroll{value|delta}`: same state path as the mouse wheel (`ScrollValue → NotifyUserScrolled → RefreshStrings(true)`), clamped to `[0, ScrollMaximum]`
- `sys.state` / `snapshot.full` gain optional `scroll{value,max,visible,top}` (`visible=floor(RenderHeight/LineHeight)`, `top=first visible line`); old FEs ignore it

### Verification

- eraWire `r3b2_visible_gate` PASS: clock line 780/842 → scrolled to 792 (top 741), GUI⇄FE edges 0/0/0/0; title unchanged
- Version signature: `Skiav16.6.9` -> `Skiav16.6.10`

***

## [16.6.9] — button rects derive/self-check from the real display-list bottom

### Fixed

- `GetSelectableButtonRects`/`HitTestButtonAt` bottom line from `ScrollValue-1` (stale `ScrollMaximum`, 41–50 lines off) to `displayLineList.Count-1`; latest-row rects no longer fall off-screen
- `sys.state.rectDiag` failure-reason breakdown + `renderInvalid` startup-race guard (clean degradation, no degenerate rects)

### Verification

- Real device: main menu 54/54, saves 39/46, menu-screen rect real click PASS; `rect_gate` R1–R7 unchanged
- Version signature: `Skiav16.6.8` -> `Skiav16.6.9`

***

## [16.6.8] — inline `div.children` and multi-div text serialization fix

### Added

- Bounded `div.children` emission (text/img/shape/div; coords relative to the content box; ≤512 child spans per div, nesting ≤1, `truncated` on overflow); reuses inline `rt/rev`; `sys.state` gains `spansChildNodes`/`spansChildTruncated`

### Fixed

- Wire `text` collapsed to only the last div when multiple sibling divs existed (`ConsoleButtonString.ToString` now uses a local builder)
- `ConsoleDivPart` gains read-only views for span serialization

### Verification

- Real eratw `bodyGraph_*`: one line with 11 divs / 37 child spans / 5 runtime rt; GUI⇄FE 5 images edge diff 0
- Version signature: `Skiav16.6.7` -> `Skiav16.6.8`

***

## [16.6.7] — inline runtime pixels W0 (explicit cm failure / snapshot re-signed revs)

### Fixed

- `CaptureInline` takes the actual `ColorMatrix`: cm images still get a rev but request `not_exportable/color_matrix` (never an unfiltered success image)
- `snapshot.full` rebuilds spans, recaptures and signs new revs for retained rt lines; old revs stay immutable, out-of-capacity returns explicit `expired`

### Verification

- G1/G2/G3 (`r3b2_inline_gate` / `r3b2_integration_gate`) + live `rerun-w0` PASS
- Version slot `Skiav16.6.7`

***

## [16.6.6] — `legacy.spans` inline node/style serialization

### Added

- Optional `spans` on `legacy.line` / `snapshot.full.lines[]` (gated by `legacy.spans`): codepoint offsets; text/img/shape/div/unsupported; parsed color/x/advance/draw; `text`/`AltText` unchanged
- `sys.state` gains `spansEnabled/spansEmitted/spansSkipped`

### Verification

- `r3b_spans_gate` / `r3b1_fe_gate` (incl. real event streams) PASS; n2 text hash unchanged
- Version signature: `Skiav16.6.5` -> `Skiav16.6.6`

***

## [16.6.5] — `meta.metrics` adds draw origin / baseline / default colors

### Added

- `originX` (text/img/rect only; not on div background/border), `baselineOffset`, `foreColor`/`bgColor`; old FEs ignore them, `hello.proto` unchanged

### Verification

- `text_pixel_gate` / `fdiv_gate` / V8 full regression PASS
- Version signature: `Skiav16.6.4` -> `Skiav16.6.5`

***

## [16.6.4] — `HTML_PRINT_ISLAND` div drawing fix

### Fixed

- Only island lines set `DrawDivInline` (normal lines keep escapedParts to avoid double drawing); three surfaces (desktop GUI / desktop pixel / headless pixel) bbox edge diff 0

### Verification

- `island_probe` three-surface bbox edge diff 0; C2-island card closed
- Version slot `Skiav16.6.4`

***

## [16.6.3] — serialize div `align` (for frontends to restore in-box alignment)

### Changed

- The `ConsoleDivPart` open tag appends `align='center'|'right'` when the first child line is not left-aligned (left is omitted, so most line text is unchanged). `legacy.line` is a plain-text serialization and previously dropped `<p align>`, so frontends could not restore div text alignment
- Attribute-only addition; drawing/layout unchanged; old frontends ignore unknown attributes

### Verification

- `dotnet build` 0 error; eraWire `fdiv_gate` U/R/L/G PASS (including n2/r1/c3 regressions); V8-A/V8-B reruns: see eraWire E4 card section 12
- Version signature: `Skiav16.6.2` -> `Skiav16.6.3`

***

## [16.6.2] — unified layer draw basis (fixes +2px offset)

### Changed

- `ImageLayer` drawing used `graph.LocalClipBounds` for the Y basis (desktop SKControl measured 1802x923), while text/CBG use `window.RenderWidth/RenderHeight` (1782x921) -> layers were shifted +2px. Now unified to `window.RenderWidth/RenderHeight`, matching the `sprite.set` `y+renderH-h` semantics
- Only affects GUI/pixel layer placement (-2px); headless has identical values and is unchanged

### Verification

- eraWire E4: V8-A/V8-B mask 100%, shift [0,0], maxDiff <=1; `r2_gate` (including live/realPixel) / `c3` / `r1` / `fdiv` / `n2` regressions PASS
- Version signature: `Skiav16.6.1` -> `Skiav16.6.2`

***

## [16.6.1] — keep div color alpha in legacy.line (faithful translucent div compositing)

### Changed

- `ConsoleDivPart` `color` / `bcolor` tags now use ARGB serialization: opaque stays 6-digit `#RRGGBB`, translucent becomes 8-digit `#AARRGGBB` (new `HtmlManager.GetColorToStringArgb` and `Utils.AddColorParamArgb` / `AddColorParam4Argb`). `GetColorToString` is unchanged (font colors / shapes / clipboard keep 6-digit)
- Only div tag text is affected; the GUI/pixel drawing path is unchanged. Fixes the default Flan `0x807B0000` being written as `#7B0000` in `legacy.line`

### Verification

- `dotnet build` 0 error, `n2` text hash unchanged, `fdiv_gate` U/R/L PASS, E4-A regression PASS
- Version signature: `Skiav16.6.0` -> `Skiav16.6.1`

***

## [16.6.0] — EWP v0.3 finalized (runtime sprite snapshots) + modal-timeout race closed systematically

### Added

- **EWP v0.3 (frozen) runtime sprite snapshots**: `sprite.req` / `sprite.data` / `sprite.data.fail`, `sprite.set.rev`, `snapshot.full.sprites[].rev`. An immutable snapshot is frozen at `SETIMAGELAYER` (LRU 96 entries / 32 MiB, PNG encoding, `not_found` / `expired` / `not_exportable` / `too_large` / `bad_request`). `sprite.req` is ignored (counted as `requestsIgnored`) unless the FE declares the `sprite.export` cap
- **`sys.title`**: return to title (full clear + snapshot cache drop, replies `result{ok:true,detail:"title"}`)
- **`ModalTimerGuard`**: a single gate for modal dialogs (wraps `PauseTimer` / `ResumeTimer`)

### Changed

- **`hello.proto` → `EWP/0.3`**: same command surface as v0.2 (the only increment is `sprite.export`); unknown `0.x` (x>=2) protos are treated as the v0.2 command surface
- **Timed-input timeouts are deferred while a modal dialog is open**: the stopwatch restarts while modal and counts a full period again after closing (`DisplayTime` countdown freezes at full). No effect on Headless / EWP / CliDebug

### Fixed

- **Startup error when the default font could not be created**: `Config.DefaultFont` became null and `StringMeasure.GetDisplayLength` threw an NRE (`Process.Initialize -> setStBar`). Failures are now logged once and fall back to `CreateEmergencyFont`; the measure path also guards null and returns `>0` (returning 0 would loop `getStBar` forever)

### Changed

- **Version signature**: `Skiav16.5.1` -> `Skiav16.6.0`

***

## [16.5.1] — Input-timeout timer paused while a modal dialog is open

### Fixed

- **`TINPUT`-family timeouts no longer fire behind modal dialogs**: previously the 20-second no-input auto-DEMO timer on the title screen kept running while a modal dialog (e.g. "Copy log to clipboard") was open, then hijacked the UI thread with an uncancellable playback (both windows frozen, ~3:37). All modal points of the main window now pause the input timer while open and resume (with a fresh countdown) on close; cancel/validation-error paths are covered as well.

### Changed

- **Version signature**: `Skiav16.5` → `Skiav16.5.1`

***

## [16.5.0] — EWP v0.1 finalized: MessagePack as default encoding

### Changed

- **`--ewp` now defaults to MessagePack** (EWP v0.1 canonical form): 4-byte big-endian length-prefixed frames; `--ewp-json` switches to JSON-Lines for debugging/tcpdump-style inspection (zero-dependency dumb frontends); `--ewp-msgpack` kept as a synonym. `hello` now reports `proto:"EWP/0.1"`. The eraWire-godot frontend mirrors the switch (default MessagePack, `--json` opt-in).
- **Version signature**: `Skiav16.4` → `Skiav16.5`

***

## [16.4.0] — Channel semantic stream (UI_CHANNEL macro boundaries)

### Added

- **`UI_CHANNEL_BEGIN/END/CLEAR` channel hooks**: the three script-side macros (game repo `UI_CHANNEL.ERB`, no-ops on engines without the hook) emit `channel.create/begin/commit/clear` events under `--ewp` (channel id, kind, monotonic rev); `snapshot.full` gains `channels[]`, `state` gains `channels`/`channelMismatch`. Zero overhead outside EWP mode.

### Changed

- **Version signature**: `Skiav16.3` → `Skiav16.4`

***

## [16.3.0] — Pixel stream and MessagePack encoding

### Added

- **`pixel.frame` pixel stream**: full-frame offscreen Skia render → PNG encode (dedicated thread) → event stream; enabled only when the frontend requests `mode.pixel`; overload drops frames instead of blocking script execution. base64 under `--ewp-json`, binary under MessagePack.
- **L0.5 dual encoding**: JSON-Lines (newline-delimited) and MessagePack (length-prefixed frames) side by side, no third-party package dependency (hand-written subset codec).
- **Frame-count conservation**: text events are batched into `frame.commit`; `pixel.frame` is an independent frame type, so a dumb frontend can assert "total events = Σevents".

### Changed

- **Version signature**: `Skiav16.2` → `Skiav16.3`

***

## [16.2.0] — EWP event-stream host (external frontend protocol)

### Added

- **`--ewp` event-stream host** (stdio or `--ewp-port` TCP): `hello` capability negotiation, `legacy.line` (monotonic line IDs), `legacy.clear`, `input.request`/`input.submit` round-trip (reqId + generation check, stale input rejected), `meta.state`, `dialog.request`, `frame.commit`, `snapshot.full` (reconnect rebuild), `sprite.set/clear`, `overlay.island`, `hello.metrics` (grid baseline cellW/cellH/lineH/font).
- **Credit-window backpressure**: sending pauses while the script keeps running once unacked frames hit the cap (replaces the CliDebug pipe-deadlock path).
- **Frontend viewport report**: `hello.ok.viewport` sets the window client area directly, and `CLIENTWIDTH()/CLIENTHEIGHT()` follow.

### Changed

- **Version signature**: `Skiav16.1` → `Skiav16.2`

***
## [16.1.0] — Per-domain isolation of user-defined variable ALS aliases

### Fixed

- **False "alias already defined" (Lv1) when different user-defined variable domains use the same alias**: `loadDataTo` registered every user-defined variable's `.als` into the global `ERD_NAMES_INDEX` alias table, so `EI_BASE.als` / `EI_FLAG.als` sharing legacy names produced duplicate warnings on the later file. User-defined aliases are resolved through the per-variable dictionary built by `loadAliasesForUserDefined`, so the global registration is now skipped. Measured on eratw-chs: 11 warnings → 0. Affected: `ConstantData.cs`

### Changed

- **Version signature**: `Skiav16` → `Skiav16.1`
- **Android version**: `0.77.0` → `0.77.1` (versionCode 77)

***

## [16.0.0] — Stability, Font Rendering and Plugin Loading

### Fixed

- **Use-after-free from premature disposal of a shared `SKFont` (root cause of native access violations)**: `GraphicsImage.GDispose()` used to `Dispose()` the `SKFont` instance passed in via `GSETFONT`, which is cached and shared by `FontFactory.GetFont` across holders; later accesses hit the freed native handle and raised `0xc0000005`. `GDispose()` now only clears the reference; `FontFactory.ClearFont()` no longer disposes shared typefaces either, leaving reclamation to GC/SkiaSharp finalizers. Files: `GraphicsImage.cs` / `FontFactory.cs`
- **Private fonts (`font/`, e.g. game-icons) were never matched on either the Skia or the GDI path**: `SKTypeface.FromFamilyName` returns the default font instead of null for uninstalled family names, which turned the custom-font branch into dead code. The Skia path now matches custom typefaces first; the GDI path looks up `FontFamily` inside `PrivateFontCollection`. `<font face='game-icons'>` and `GSETFONT "game-icons"` work again. Files: `FontFactory.cs`
- **GDRAWTEXT drew tofu blocks for non-BMP characters (emoji surrogate pairs)**: scanning switched from UTF-16 code units to full codepoints; BMP characters and surrogate pairs now share one fallback path via `GetFallbackTypefaceForCodepoint` (inheriting the family set by `GSETFONT`). Files: `GraphicsImage.cs` / `FontFactory.cs`
- **Emoji/symbol fallback landed on a color font (Segoe UI Emoji)**: a monochrome symbol font (`Segoe UI Symbol`) is now preferred before `MatchCharacter`, so emoji/symbols render in black-and-white. Files: `FontFactory.cs`

### Changed

- **Hardened plugin loading (kernel change from MR-19 backflowed)**: a single failing plugin DLL now logs an error and loading continues (previously the whole initialization aborted); the plugin directory resolves `Plugins` under `Program.ExeDir` first with a CWD-relative fallback (previously CWD only); `AppDomain.AssemblyResolve` forwards the plugin-referenced assembly name `Emuera` to the core assembly and loads plugin dependency DLLs from the plugin directory as a fallback (on Windows the main assembly is already named `Emuera`, so the forwarding acts as a fallback only). Files: `PluginManager.cs`
- **Version signature**: `Skiav15.1` → `Skiav16` (`1824+v24+EMv18+EEv56+Skiav16`)

***

## [15.1.0] — Call Stack in Variable Write Watch

### Added

- **Optional call-stack recording for variable write watch (debug window)**: the control row of the variable watch tab becomes a flow layout (same as the print watch tab — laid out by actual text width, wrapping automatically when the window is too narrow) and gains a "Record call stack" checkbox. When checked, the location field of each record expands from "function (file:line)" into an inline call stack of up to 20 frames (inside out), in the same format used by print watch — the site/stack formatting of both is extracted into a shared file. The state is marked both in the start message and in the first line of the log file. Files: `CallStackFormatter.cs` (new), `PrintWatch.cs`, `VarWriteWatch.cs`, `DebugDialog.cs`, `DebugDialog.Designer.cs`
- **`stack` parameter for the CLI `watch` command**: `{"cmd":"watch","action":"start","vars":[…],"stack":true}` is equivalent to the debug window checkbox; the result event echoes `"stack":true|false`. Files: `CliDebugHost.cs`

### Fixed

- CLI watch start inherited the debug window's checkbox state: `watch start` never assigned the static switch, so a previously ticked "Record call stack" silently kept recording with stacks (different aggregation granularity), while the new capability was otherwise unavailable to the CLI. It is now assigned explicitly from the `stack` parameter, defaulting to `false`
- Non-deterministic line order in the variable write watch report: the "per variable" section followed `Dictionary` iteration order, so the same data could produce different line orders. Now sorted by write count descending, then variable name ordinal — the same rule as print watch (15.0.0)

### Changed

- The location marker for out-of-script writes in variable write watch changed from `<unknown>` to `<system>` (the necessary consequence of sharing the formatter with print watch); this field can no longer be aggregated across versions in one pass
- **Version signature**: `Skiav15` → `Skiav15.1` (`1824+v24+EMv18+EEv56+Skiav15.1`)

***

## [15.0.0] — CLI Debug Mode + Print Watch

### Added

- **`--CliDebug` CLI debug mode**: a stdin/stdout JSON Lines protocol that lets external programs such as AI agents drive the interpreter for debugging. Implies `-Debug`; keeps the WinForms message loop and rendering pipeline while only minimizing/hiding the window. A stdin thread reads commands and dispatches them to the UI thread via `MainWindow.Invoke`; stdout pushes `hello` / `ready` / `out` / `wait` / `state` / `dialog` / `exit` events. Commands include `input` / `click` / `key` / `debug` / `watch` (variable write watch) / `trace` / `screen` / `buttons` / `quit` etc., plus `!expression` shorthand input. Modal dialogs are all replaced with stdout events in CLI mode to avoid stalls in unattended runs. Files: `CliDebugHost.cs` (new), `Program.cs`, `EmueraConsole.cs`
- **Print watch (debug window)**: adds a "Print Watch" tab (Start / Stop and Report / Record call stack checkbox) that records every text output sent to the game console together with its trigger site (function + file:line). Details go to `debug\print_trace.log` (statistics only after 100,000 entries); the tab shows a 300ms live view; on stop a per-site summary report (count, descending) is printed to the console. Optionally appends an inline call stack of up to 20 frames (inside out, each frame at its call site). Covers the regular PRINT family, HTML_PRINT / HTML_PRINTC, system single-line output and error buttons; output produced by the debug window's own ERB execution is excluded automatically. When disabled, each print costs one static bool check — zero behavior impact. Files: `PrintWatch.cs` (new), `PrintStringBuffer.cs`, `EmueraConsole.Print.cs`, `DebugDialog.cs`

### Fixed

- CLI `screen` returning an empty array on div screens: now reads physical lines bottom-up
- div (HTML `rect` overlay) content and buttons not readable/clickable: collection completed via the same path as `ConsoleEscapedParts`, and `screen` results gained a `divs` field
- Occasional `invalid JSON` on the first CLI stdin command: stdin is locked to explicit UTF-8 (with BOM auto-detection/stripping)

### Changed

- **Version signature**: `Skiav14` → `Skiav15` (`1824+v24+EMv18+EEv56+Skiav15`)

***

## [14.0.0] — Variable Write Watch

### Added

- **Variable write watch (debug window)**: adds "Start Watch / Stop Watch and Print Report" buttons to the variable watch tab. Records every ERB script write (variable, new value, function, file:line) to the watch-listed variables during the watch session. Details go to `debug\var_write.log` (statistics only after 100,000 entries); a summary report is printed to the console on stop. Covers single assignments (`=` / `+=` etc.), `VARSET` / `CVARSET`, and array literal assignments; the debug window's own writes (lock write-back, value-cell assignment, manual console assignment) are excluded automatically; associative arrays and string subscripts are not yet supported, with skip reasons shown explicitly at watch start. Files: `VarWriteWatch.cs` (new), `VariableTerm.cs`, `VariableEvaluator.cs`, `DebugDialog.cs`

### Changed

- **Version signature**: `Skiav13` → `Skiav14` (`1824+v24+EMv18+EEv56+Skiav14`)

***

## [13.0.0] — Preset Variable ERD Extension

### Added

- **Same-name ERD merge for preset variables**: `.erd` files in the ERB directory sharing a preset variable's name (e.g. `ITEM.erd`) extend that preset variable's name table. ERD only fills slots left empty by CSV (CSV wins); ITEM additionally supports a third price column (any price-column appearance in CSV counts as set, including explicit 0, which ERD may not overwrite). The merge runs after all CSVs are loaded and before the reverse-lookup dictionary is built, so ERD-supplied names work with `GETNUM` / `ITEMNAME:n` alike. Files: `ConstantData.cs`
- **`EXIST_IN_CSV` / `EXIST_IN_ERD` expression functions**: `EXIST_IN_CSV("ITEM", 6)` queries the effective source of a slot's name (post-merge source, not "who claimed it"), returning 1 for CSV; the ERD variant works the same way. The first parameter is a string variable name (GETNUMB style, enumerable via reflective concatenation); the second parameter takes integer indices only, returning 0 for unsupported variable names or out-of-range indices. ERD names displaced by CSV are invisible at runtime (load-time warning only); same-name ERD rows across slots are warned and skipped. Files: `Creator.Method.cs`, `Creator.cs`

### Changed

- **Version signature**: `Skiav12.2` → `Skiav13` (`1824+v24+EMv18+EEv56+Skiav13`)

***

## [12.2.0] — RAND Random-Number Entry Safety Guard

### Changed

- **Invalid RAND arguments no longer pop up and abort**: `RAND:n` with an argument ≤ 0 now clamps to `0`; `RAND(min,max)` / `RAND(max)` (including the float overload) with `max ≤ min` now clamps to the lower bound `min`. Previously a CodeEE was thrown, showing an error popup and terminating the script — of no operational value to players and it interrupts the save session. Behavior now aligns with the compatibility-mode RAND (CompatiRandToken) normalization strategy. The first occurrence prints an error-colored warning to the console (also routed to the debug window in debug mode); subsequent occurrences clamp silently to avoid flooding in loops. Files: `VariableToken.cs` (RandToken) / `Creator.Method.cs` (RandMethod integer and float branches)
- **Version signature**: `Skiav12.1` → `Skiav12.2` (`1824+v24+EMv18+EEv56+Skiav12.2`)

***

## [12.1.0] — Multilingual Encoding Compatibility + CHKDATA Save Version Info

### Added

- **CHKDATA returns save-data version info**: added the `Version` field to `EraDataResult`; `CHKDATA` now assigns the save's version number to `RESULT:1` (`0` on errors such as a missing file, the actual version value when the version differs or the data is valid). Files: `EraDataStream.cs` / `VariableEvaluator.cs` / `Creator.Method.cs`

### Fixed

- **Multilingual encoding compatibility**: `LangManager` byte-length calculation now uses per-character round-trip fallback (chars that cannot round-trip in the active language encoding are counted via the Japanese 932 encoding), fixing length/substring corruption in `GetStrlenLang`/`GetUFTIndex`/`GetSubStringLang` for CJK text under non-Japanese encodings (e.g., GBK)

### Changed

- **Version signature**: `Skiav12` → `Skiav12.1` (`1824+v24+EMv18+EEv56+Skiav12.1`)

***

## [12.0.0] — Debug Window: Variable Watch "Lock" and Direct Assignment

### Added

- **New `Lock` column in the Variable Watch**: checking it pins the variable's value — the value is automatically written back every 200 ms at safe moments, preventing scripts from changing it. Non-assignable targets (expressions, functions, constants, read-only variables) cannot be locked
- **Direct assignment from the `Value` cell**: click to edit and confirm to assign, with the same semantics as the debug console
- Lock state is session-only (not persisted)

### Fixed

- **Debug window UI layout**: fixed the bottom buttons overlapping the panel on high-DPI displays and clipped button text

### Changed

- Variable watch columns rearranged to `Lock / Target / Value`; default window width increased
- **Version signature**: `Skiav11.2` → `Skiav12` (`1824+v24+EMv18+EEv56+Skiav12`)

***

## [11.1.0] — ToolTip Async Callback NRE Defense

### Fixed — NullReference crash in OnPaint ToolTip async callback

- **`context.Post` callback hardening** (`EmueraConsole.cs` OnPaint ToolTip block):
  - `SynchronizationContext.Current` null check: skip ToolTip dispatch when `context` is `null`, avoiding the `context.Post` NullReference crash
  - Window lifecycle check: the callback first checks `window == null || window.IsDisposed || window.MainPicBox == null || window.MainPicBox.IsDisposed` and bails out during disposal/control-rebuild gaps
  - `Cursor.Current` null check: after the mouse leaves the window, `Cursor.Current` is `null` and the old code accessed `Cursor.Current.Size.Height` directly, throwing `NullReferenceException`; now fetched safely with a 32px fallback height
  - **`Screen.FromPoint` argument fix**: the old code passed `mousePos` (window-local coordinates), but `Screen.FromPoint` requires screen absolute coordinates; changed to `absoluteP` (`Cursor.Position`), fixing ToolTip positioning on multi-monitor/scaled setups
- **Affected scenario**: during the tooltip's delayed display (`Task.Delay(InitialDelay)`), moving the mouse away, closing the window, or triggering a repaint frequently crashed; dense button scenes (e.g. banquet events) reproduced it most often

### Changed

- **Version signature**: `Skiav11` → `Skiav11.1` (`1824+v24+EMv18+EEv56+Skiav11.1`)

***

## [11.0.0] — GC Config Revert + Gated Memory Diagnostics

### Changed — GC config revert

- **ServerGC → WorkstationGC**: reverted `<ServerGarbageCollection>true</ServerGarbageCollection>` introduced by the [3.0.0] upstream sync (commit `4432ee9d`)
  - Desktop GUI apps (single window, single-thread interaction) fit WorkstationGC: lower memory usage, timely return to the OS
  - Text games are insensitive to a single GC pause; WorkstationGC collects more often but with shorter pauses

### Added — memory diagnostic tool (gated)

- **MemoryDiagnostic tool gated behind config**: new setting `MemoryDiagnosticEnabled` (default `false`); while off, the engine does not write `memory_diagnostic.log`
  - Temporary diagnostic utility: on shutdown it writes a memory snapshot (process memory / GC heap breakdown / compiled scripts / VariableData / FontFactory caches / SQLite connections, etc.) to the game root directory
  - To diagnose memory issues later, add `MEMORYDIAGNOSTICLOG:YES` to `emuera.config`

### Added — diagnostic section extensions

- **GC heap breakdown**: HeapSizeBytes / FragmentedBytes / Gen0-2 heap sizes / LOH size from `GC.GetGCMemoryInfo()`
- **Thread statistics**: total thread count and Running / Wait distribution
- **FontFactory caches**: entry counts of fontDic / fallbackTypefaceCache / fallbackTypefaceCodepointCache / gdiFontDic
- **Display-line cache**: displayLineList current line count / MaxLog

***

## [10.1.0] — Input Macro Switch

### Added

- **DISABLE_INPUT_MACRO function**: Disables macro parsing for all input (textbox + SEQUENCEINPUT)
  - After calling, input is passed literally as a single segment, without parsing `(...)` repeat macros
  - No `\n` splitting and no `\e` MesSkip processing
  - Return value is always `0`
  - Desktop version implemented in `Emuera/UI/Game/EmueraConsole.cs`; SkiaX Xamarin version implemented in `Emuera.Xamarin/Platform/GameView/EmueraConsole.cs`
- **ENABLE_INPUT_MACRO function**: Restores input macro parsing (default behavior)
  - Matches the original PressEnterKey behavior
  - Return value is always `0`

### Changed

- **Version signature**: `Skiav10` → `Skiav10.1` (`1824+v24+EMv18+EEv56+Skiav10.1`)

***

## [10.0.0] — SEQUENCEINPUT Function

### Added

- **SEQUENCEINPUT function**: Takes a string argument and automatically submits it as user input at the next input wait
  - After calling `SEQUENCEINPUT("input content")`, when the engine next enters WaitInput state, it calls `PressEnterKey` to process the queued string. Same behavior as textbox input and pressing Enter
  - `\n` in the string splits it into multiple segments, each segment is sent to a separate ERB WaitInput
  - `\e` in the string is recognized as MesSkip (skip waiting)
  - Return value is always `0`
  - Works with both `WaitInput` and `WaitInputNoFocus` (NF suffix commands)
  - Desktop version implemented in `Emuera/UI/Game/EmueraConsole.cs`; SkiaX Xamarin version implemented in `Emuera.Xamarin/Platform/GameView/EmueraConsole.cs`

***

## [9.1.0] — STRFORMCHECK Function + HTML_PRINT font valign Extension

### Added

- **STRFORMCHECK function**: Takes a string argument, checks if it can be expanded as STRFORM; returns 1 if expandable, 0 if not
  - Parse failure (syntax error) returns 0
  - Runtime evaluation failure (non-existent variable etc.) returns 0
  - Shares the same parser as STRFORM, ensuring semantic consistency
- **HTML_PRINT `<font>` valign attribute**: Adds `valign` attribute (`top`/`middle`/`bottom`) to the `<font>` tag, controlling vertical alignment of text with different font sizes on the same line
  - `valign='top'` (default): text top-aligned, consistent with existing behavior
  - `valign='middle'`: text vertically centered
  - `valign='bottom'`: text bottom-aligned
  - Invalid values throw `CanNotInterpretAttribute` error
  - Nested `<font>` tags inherit outer `valign` setting
  - Desktop and SkiaX Xamarin implementations synchronized

***

## [9.0.0] — F11 Fullscreen Proportional Scaling

### Added

- **F11 Fullscreen Proportional Scaling**: When F11 is pressed, game window content (fonts, images, separators, HTML shape, ImageLayer, CBG background images, and all other visible elements) is scaled to fullscreen proportionally based on the configured width, adapting to high-resolution displays
  - Core mechanism: Applies a single `canvas.Scale()` transform at the `SKCanvas` drawing entry point, all subsequent drawing operations are automatically scaled up proportionally
  - Does not modify `Config.FontSize`, `Config.WindowX`, `Config.DrawableWidth` — engine continues laying out at logical dimensions
  - Does not reflow display lines — avoids HTML round-trip bugs
  - Mouse coordinates are automatically converted to logical coordinates
  - Input box (WinForms RichTextBox) font and height are scaled separately
  - Supports multi-monitor (`Screen.FromControl` gets current screen)
  - Introduces `RenderWidth`/`RenderHeight` properties representing logical render dimensions, `EmueraConsole.OnPaint` and related methods use these properties instead of `MainPicBox.Width`/`Height`
  - Zero impact on Android (does not compile desktop `MainWindow.cs` and `EmueraConsole.cs`)

***

## [8.2.0] — Debug Window Custom Function Evaluation Fix

### Engine Layer Fixes

- **Debug window custom expression functions returning incorrect values (WaitInput state)**：`console.IsRunning` returns `False` during WaitInput, causing `runScriptProc` to exit immediately without executing the function body
  - Added `forceRunning` flag in `GetValue`：bypasses `console.IsRunning` check during debug evaluation
  - Clear residual `MethodReturnValue`：fixes previous `#FUNCTIONS` function return value persisting, causing unrelated HTML strings to be returned
  - Fixed `NullReferenceException`：`currentLine` becoming null after `ReturnF` caused crash in `ShiftNextLine`
  - Fixed private variable state leak：`GetValue` failure path not calling `ScopeOut`
  - Fixed `currentLine` residual：`GetValue` success path now restores `currentLine`
  - State corruption prevention：`loadPrevState` not called on `updateVarWatch` exception（try-finally fix）

***

## [8.1.0] — Float Type Error Message Fix + CanReturnFloat Dynamic Return Type

### Engine-Level Fixes

- **Float type error messages misreporting as "string type"**: Original engine used Integer/String binary error messages, Float type was misreported as "string type" or "integer type"
  - `#FUNCTION` returning Float reported `ReturnfStrInIntFunc` ("string type specified") → Distinguish Float→`ReturnfFloatInIntFunc` / String→`ReturnfStrInIntFunc`
  - `#FUNCTIONS` returning Float similarly → Added `ReturnfFloatInStrFunc`
  - Function argument Float→Integer conversion reported `CanNotConvertStrToInt` ("cannot convert from string") → Reports `CanNotConvertFloatToInt`
  - Function argument type mismatch used `String? Str : Int` binary check → Ternary: `String? Str : Float? Float : Int` (2 locations)
  - Ref argument type mismatch missing Float branch → Added `Float? FloatVar : Var` and `Float? FloatArray : Array`
  - Assigning String to Float variable reported `SetIntToStr` ("assigning integer to non-integer") → Reports `SetStrToFloat` ("assigning string to float")
  - Assigning Float to Integer variable reported `SetIntToStr` → Distinguish Float→`SetFloatToInt` / String→`SetStrToInt`

### Engine-Level Changes

- **CanReturnFloat dynamic return type mechanism**: Functions like POWER/SQRT/ABS dynamically return Integer or Float based on argument types
  - Compile-time `GetEraType()` checks if any argument is Float type to determine return type
  - Runtime `GetReturnValue()` dispatches actual return value via `HasFloatArg`
  - `FunctionMethod.CanReturnFloat` property marks dynamic return functions
  - `FunctionMethodTerm.GetEraType()` overrides base class method
  - Affected functions: POWER, ABS, SQRT, CBRT, LOG, EXP, SIGN, LIMIT, MAX, MIN, SIN, COS, TAN, ASIN, ACOS, ATAN, FLOOR, CEIL, ROUND
- **Version signature**: `Skiav8` → `Skiav8.1` (`1824+v24+EMv18+EEv56+Skiav8.1`)

***

## [8.0.0] — ERD System ALS Alias Support

### Engine-Level Additions

- **User-defined variable ALS alias support**: Variables declared with `#DIM` can now define enumeration aliases via `.als` files
  - Before: Only system variables (ABL/TALENT/CFLAG etc.) CSV files supported `.als` alias files
  - Now: User-defined variable (e.g. `BUFF`) CSV files also support corresponding `.als` files
  - Usage: Place `CSV/BUFF.als` alongside `CSV/BUFF.csv`, format is the same as system variable ALS files (`index,alias`)
  - Example: `1,气力` in `BUFF.als` makes `BUFF:2:气力` equivalent to `BUFF:2:1`
  - Multi-dimensional variable support: 2D/3D variable ALS file naming is consistent with ERD (e.g. `BUFF@1.als`, `BUFF@2.als`)
  - Aliases do not override existing same-name definitions in CSV (CSV takes priority)
  - New `loadAliasesForUserDefined()` method injects aliases into `erdNameToIntDics` dictionary
  - 3-platform sync: LazyLoading Desktop + SkiaX Desktop + SkiaX Xamarin

***

## [7.3.2] — Xamarin HtmlManager Color Sentinel Sync

### Engine-Level Fixes

- **Xamarin HtmlManager color sentinel not synced**: Xamarin has an independent `HtmlManager.cs` copy, and the v7.3.1 color sentinel fix was not synced to this copy
  - Symptom: `<div>` without `color` attribute shows pure white background on Android (`Color.FromArgb(-1)` = `0xFFFFFFFF`)
  - Fix: All color sentinels in Xamarin `HtmlManager.cs` changed from `-1` to `int.MinValue`, guards changed from `>= 0`/`< 0` to `!= int.MinValue`/`== int.MinValue`
  - Synced fix to `stringToColorInt32`: RGB mode auto-appends `0xFF` alpha, ARGB mode uses `ToInt64` to prevent overflow

***

## [7.3.1] — Color Sentinel Fix + SETIMAGELAYERL GetLineNo Fix + Border Default Color

### Engine-Level Fixes

- **Color sentinel `-1` conflicts with `0xFFFFFFFF`**: `stringToColorInt32("#FFFFFF")` returns `0xFFFFFFFF` (signed int = -1), misidentified as "color not set" by guards
  - All color sentinels changed from `-1` to `int.MinValue`
  - `ConsoleDivPart` uses `color != int.MinValue` instead of `color != -1`
  - Synced across 3 platforms: LazyLoading Desktop + SkiaX Desktop + SkiaX Xamarin
- **SETIMAGELAYERL line anchor error**: Used `LineCount` (logical line) instead of `GetLineNo` (display line index), causing Y offset
  - Fix: Changed to `exm.Console.GetLineNo`
- **HTML div border not drawn without bcolor**: WinForms original uses `Config.ForeColor` when `colors == null`
  - Fix: When `box.border != null && box.color == null`, `borderColors` defaults to `Config.ForeColor`
- **`stringToColorInt32` ARGB branch `ToInt32` overflow**: 9+ digit hex overflows int32
  - Fix: ≤6 uses `ToInt32` (RGB), >6 uses `ToInt64` (ARGB)

### Documentation Updates

- SETIMAGELAYERL anchor semantics corrected from "current line (LINECOUNT)" to "current display line (GetLineNo)"
- HTML syntax docs: added ARGB color format (`#AARRGGBB`)
- HTML syntax docs: added `bcolor` defaults to text color when omitted

***

## [7.3.0] — SETIMAGELAYERL Line-Relative Positioning (xpos/ypos) + ARGB_TO_HTML_COLOR Utility Function

### Engine-Level Changes

- **SETIMAGELAYERL parameter redesign**: API simplified to `SETIMAGELAYERL spriteName, depth, xpos, ypos, width, height, opacity, CM_ARRAY`
  - Removed `lineNo` parameter, always anchors to current line (LINECOUNT), consistent with HTML `<img>` parameter conventions
  - `xpos`: X offset relative to line position (matches HTML `<img>` `xpos` attribute semantics, automatically includes `ShapePositionShift`)
  - `ypos`: Y offset relative to line top-edge (matches HTML `<img>` `ypos` attribute semantics)
  - When `xpos=0, ypos=0`, rendering position matches `<img>` on the same line exactly
  - Clear distinction between SETIMAGELAYER and SETIMAGELAYERL positioning models: absolute coordinates vs line-relative offsets

***

## [7.2.0] — Unified Depth Rendering Pipeline + SETIMAGELAYER Multi-Sprite + SETIMAGELAYERL + ARGB Transparency + div height auto

### Engine-Level Fixes

- **Unified depth rendering pipeline**: SETIMAGELAYER, CBG, and escapedParts (including div) now share the same depth sorting system
  - Fixed the issue where div was always rendered above ImageLayer — previously ImageLayer was drawn in bulk at Step 3, div at Step 4, with two independent depth systems
  - Added `DrawLayersAtDepth(canvas, viewportW, viewportH, scrollY, int? depth)` and `GetDepths()` methods to `ImageLayerManager`
  - `EmueraConsole.OnPaint` merges three depth sources (edepth + cbgList.zdepth + idepths) into a unified descending list, drawing ImageLayer → CBG/div/text at each depth
- **SETIMAGELAYER multi-sprite support**: Changed `ImageLayerManager._layers` from `Dictionary<long, ImageLayer>` to `List<ImageLayer>`. Sprites with the same depth are rendered in insertion order and are no longer overwritten
- **SETIMAGELAYERL new command**: Automatically sets `followScroll=1` and converts Y coordinate via `GETLINEY`. The y parameter is a line number (LINECOUNT), rendering at the same position as HTML img
- **SETIMAGELAYER empty parameter support**: Parameters 3–9 use default values when empty. Only spriteName/depth are required
- **HTML div color ARGB support**: `stringToColorInt32` now supports ARGB transparency. 6 digits or fewer are parsed as RGB (Alpha=255), more than 6 digits as ARGB. `ConsoleDivPart` no longer forces Alpha=255
- **HTML div height auto**: `<div>` `height` attribute is now optional. When omitted, auto-calculated from content line count × line height + padding/border

***

## [6.3.1] — SETIMAGELAYER Multi-Sprite Support + SETIMAGELAYERL + ARGB Transparency + div height auto

### Engine-Level Fixes

- **SETIMAGELAYER multi-sprite support**: Changed `ImageLayerManager._layers` from `Dictionary<long, ImageLayer>` to `List<ImageLayer>`. Sprites with the same depth are rendered in insertion order and are no longer overwritten
- **SETIMAGELAYERL new command**: Automatically sets `followScroll=1` and converts Y coordinate via `GETLINEY`. The y parameter is a line number (LINECOUNT), rendering at the same position as HTML img
- **SETIMAGELAYER empty parameter support**: Parameters 3–9 use default values when empty. Only spriteName/depth are required
- **HTML div color ARGB support**: `stringToColorInt32` now supports ARGB transparency. 6 digits or fewer are parsed as RGB (Alpha=255), more than 6 digits as ARGB. `ConsoleDivPart` no longer forces Alpha=255
- **HTML div height auto**: `<div>` `height` attribute is now optional. When omitted, auto-calculated from content line count × line height + padding/border

***

## [7.0.0] — GETLINEY Expression Function

### Added

- **GETLINEY expression function** — Returns the physical Y coordinate (bottom-left origin) of the specified line number, using the same coordinate system as SETIMAGELAYER
  - `GETLINEY(lineNo)` returns the physical Y coordinate of line `lineNo`
  - Used to align SETIMAGELAYER layers with the HTML text flow
  - Internally reuses the `EmueraConsole.GetLinePointY(int lineNo)` method
  - Negative arguments throw a `CodeEE`

***

## [6.2.0] — GETDISPLAYLINE Negative Reverse Index

### Added

- **GETDISPLAYLINE negative argument support** — Negative arguments index from the bottom
  - `GETDISPLAYLINE(-1)` returns the last line, `GETDISPLAYLINE(-2)` returns the second-to-last line
  - Original positive index behavior unchanged (0=first line)
  - Resolves the semantic misalignment of `GETDISPLAYLINE(LINECOUNT - 1)`: `LINECOUNT` is logical line count, `GETDISPLAYLINE` uses display line index; negative indexing operates directly on display lines, bypassing the misalignment
  - Fixed `long.MinValue` and large negative `long→int` cast overflow issues

***

## [6.1.0] — IsFunctionMethod Bounds Check + FindContextByLabel Snapshot Enumeration

### Fixed — Type A Cross-platform Bug Fixes (Dual-platform Benefit)

- **Process.State.cs** — `IsFunctionMethod` property `ArgumentOutOfRangeException`
  - `functionList[currentMin]` index out of bounds after `functionList` is partially cleared
  - Fix: Added `if (currentMin >= functionList.Count) return false;` bounds check
  - Trigger scenario: Exception path (BEFORE_ERROR/BEFORE_THROW handling) where `RollbackToState()` modifies `functionList` but doesn't sync `currentMin`

- **Process.State.cs** — `FindContextByLabel` method `InvalidOperationException`
  - `foreach (var ctx in stack)` enumerating `_contextStack` while stack is modified by `ClearFunctionList()` and other operations
  - Fix: Changed to snapshot enumeration `foreach (var ctx in stack.ToArray())`
  - Trigger scenario: LOCAL/ARG variable with subID access, `Return()` exception triggers BEFORE_ERROR → `ClearFunctionList()` modifies `_contextStack`

## [6.0.0] — Debug Window Fixes: LOCAL@FUNCNAME + Call Stack Preservation + Watch Stability

### Fixed

- **LOCAL@FUNCNAME detection failure** — `GetArrayLocal()` ignores `subID`, always returns `CurrentContext`'s array. Now searches for matching `ExecutionContext` in context stack by `subID`
- **Debug window call stack cleared after error/THROW** — `handleException` no longer calls `ClearFunctionList()`, preserving call stack for debug window inspection. Added `ClearFunctionListPreserveTrace()` for BEFORE_ERROR/BEFORE_THROW internal use
- **Debug window watch expressions with LOCAL variables error** — `saveCurrentState` clones state, `CurrentContext` becomes null, LOCAL variables fall through FallbackArray returning empty array. Now `Clone()` preserves reference to original `_contextStack`, `CurrentContext` auto-falls-back when own stack is empty
- **Debug window currentLine residue after expression function evaluation** — `Process.GetValue` finally block calls `PopContext()` on success path but doesn't restore `currentLine`. Now `CaptureCallState` also saves `currentLine`, both success/failure paths restore it
- **One debug watch error causes all subsequent watches to fail** — Above currentLine residue causes subsequent watches to parse private variables in wrong function context. Fixing currentLine restoration breaks the error propagation chain

### Changed

- `DisableBeforeErrorThrow` config item no longer necessary (call stack preserved by default after errors), but retained for backward compatibility
- Added `ProcessState.ContextStackCount` property

***

## [5.2.0] — DisableBeforeErrorThrow Config Item: Preserve Debug Function Stack

### Added

- **DisableBeforeErrorThrow config item** — New config option that, when enabled, skips BEFORE_ERROR/BEFORE_THROW event functions and directly throws exceptions. Resolves the issue of these two events clearing the function stack during exception handling, enabling the debug window to correctly display call stack and local variables when exceptions occur. Default off for backward compatibility.

### Fixed

- Debug window unable to watch function parameters when THROW or error occurs (requires DisableBeforeErrorThrow to be enabled)

### Xamarin Porting Note

- Xamarin side `ConfigData.SetDefault()` has been synced with corresponding ConfigItem (refer to v0.60.2 PluginAvailableWarn NRE fix)

***

## [5.1.0] — EEv56 Upstream Sync: PluginAvailableWarn + TOOLTIP Fallback

### Changed — Upstream Sync (emuera.em EEv56)

- **PluginAvailableWarn config item** (ee commit `0abdff8`)
  - Removed `pluginsAware.txt` safety check mechanism (original: throw ExeEE to block execution when file missing)
  - Added `ConfigCode.PluginAvailableWarn` config item (default true), shows warning when DLLs exist in Plugins directory
  - Added `GlobalStatic.ExistPlugin` flag, set in `PluginManager.LoadPlugins()` based on DLL presence
  - Added `Lang.PluginAvailable` translation string
  - Warning text: "Note: External plugin functionality is enabled. Issues caused by this feature are not covered by Emuera support"
  - Added checkBox36 UI control to WinForms ConfigDialog (WinForms only, SkiaX does not use ConfigDialog)

- **TOOLTIP default settings fallback** (ee commit `07e58ac`)
  - When all three ToolTip settings are at default values (OwnerDraw=false, InitialDelay=0, tooltip_duration=0), uses synchronous `SetToolTip()` instead of async `Task.Run`
  - Fixes TOOLTIP display delay under default configuration (async path's InitialDelay wait + SynchronizationContext dispatch overhead)
  - Desktop only (WinForms + SkiaX Desktop); Xamarin's TOOLTIP implementation differs and needs no change

- **Version number update** (ee commit `26a35dc`)
  - EEv55 → EEv56
  - Skia version v5 → v5.1

### Fixed

- **Config dialog unresponsive while TINPUT timer is running** — `ShowConfigDialog()` uses modal `ShowDialog()`, but TINPUTNF's `System.Timers.Timer` continues running, timeout triggers `RunEmueraProgram` occupying main thread causing config dialog to become unresponsive
  - `EmueraConsole.cs`: Added `PauseTimer()` / `ResumeTimer()` methods, pause/resume genericTimer and reset timing origin
  - `MainWindow.cs`: Pause timer before opening dialog in `ShowConfigDialog()`, resume after closing

- **System page checkBoxUseLazyLoading missing label text** — Control created in Designer but Text not set, not bound to ConfigCode
  - `ConfigDialog.cs`: Added `checkBoxUseLazyLoading.Text` (`Lang.UI.ConfigDialog.System.UseLazyLoading`)
  - `ConfigDialog.cs`: Bind `ConfigCode.UseLazyLoading` in SetConfig, save value in SaveConfig

- **PluginAvailableWarn English description typo** — `"If available pllugins, Show warning"` → `"Plugin available warning"`
  - `ConfigData.cs`: Fixed typo (`pllugins` → `plugins`), changed to noun phrase consistent with other entries

- **Program.cs bgm.close comment restoration** — ee restored commented-out `bgm.close()` / `sound[].close()`, but this repo had already uncommented them in an A-class fix, no additional action needed

***

## [5.0.0] — T-Prefixed NF Suffix Instructions + Free Scrolling + HOVER_PAUSE

### Added

- **NF suffix instructions**: `TINPUTNF`, `TINPUTSNF`, `TONEINPUTNF`, `TONEINPUTSNF`
  - Same parameters and return values as TINPUT/TINPUTS/TONEINPUT/TONEINPUTS, but does not force scroll to bottom
  - NF = NoFocus, enters `ConsoleState.WaitInputNoFocus` state, does not call `ApplyTextBoxChanges()`
  - Only T-prefixed instructions provide NF variants (INPUT/INPUTS are fully blocking, NF is meaningless)
  - `TINPUTSNF` replaces AWAIT+GETKEYTRIGGERED polling hack

- **ConsoleState.WaitInputNoFocus = 22**: Only difference from `WaitInput` is not calling `ApplyTextBoxChanges()`
- **InputRequest.NoFocus**: Boolean flag, set via `noFocus` constructor parameter in T-prefixed NF variants
- **EmueraConsole.WaitInputNoFocus()**: Sets `WaitInputNoFocus` state
- **EmueraConsole.IsWaitInputState**: Replaces 28 `state == ConsoleState.WaitInput` checks

### Fixed

- **NF scrolling mechanism**: `nfUserScrolledBack` flag records user scroll-up intent; `nfScrollOffsetFromBottom` preserves offset; `WaitInput` entry forces scroll to bottom; `RefreshStrings` skips intermediate rendering during NF scroll-back
- **HOVER_PAUSE hover pause**: Pauses animation when mouse hovers over button, resumes on leave. Applied to 4 map functions

***

## [4.3.1] — GETKEY Decoupling: Latch Leak Fix

### Fixed — AWAIT Loop First Iteration Spurious Mouse Click

- **EmueraConsole.cs** — `Await()` method calls `WinInput.ClearLatches()` before `DoEvents()`
  - Root cause: Under INPUTS/TINPUTS mode, `MouseDown` event sets `_keyLatch[1]=1`, but built-in input system doesn't call `GETKEYTRIGGERED` to consume latch
  - When switching from INPUTS to AWAIT loop, residual latch consumed by `GETKEYTRIGGERED(1)`, producing spurious click
  - Symptom: qol_MAP map exits immediately on first entry with high probability (spurious left mouse click)
  - Fix: Clear all residual latches before each `Await()` iteration start; new latches from `DoEvents()` consumed normally by `GETKEYTRIGGERED`

- **WinInput.cs** — Added `ClearLatches()` method
  - Atomically clears all elements of `_keyLatch` array to 0
  - Prevents cross-input-mode (INPUTS → AWAIT) latch leak

***

## [4.3.0] — PRINTC Pixel Tabulation Refactor: Cross-platform Column Alignment Unification

### Fixed — PRINTFORMLC Column Misalignment in Chinese Environment (Regression Fix)

- **EmueraConsole.Print.cs** — `CreateTypeCString` uses `Config.Encode.GetByteCount(str)` which under default UTF-8 encoding counts CJK characters as 3 bytes, but `Config.PrintCLength` uses half-width character units (CJK=2)
  - A24 fix changed encoding from Shift-JIS to Config.Encode and introduced regression
  - Fix: Changed to `LangManager.GetStrlenLang(str)`, calculates byte length based on language-specific ANSI encoding (Chinese=GB2312/936, Japanese=Shift-JIS/932)

### Changed — PrintC/PrintButtonC Refactored from Byte Tabulation to Pixel Tabulation

- **EmueraConsole.Print.cs** — Deleted `CreateTypeCString` method, `PrintC`/`PrintButtonC` now use pixel tabulation path
  - Old approach: byte length calculation + space padding → while loop space trimming → affected by encoding and font hinting
  - New approach: `StringMeasure.GetDisplayLength` measures content pixel width → `ConsoleSpacePart` pixel rectangle fills the difference
  - Shares same pixel tabulation concept with `PrintHtmlC`, ensuring WinForms + SkiaX dual-platform alignment consistency
  - Deleted `printCWidthL`/`printCWidthL2` (only used by old while loop)
  - Root cause analysis: monospace font `N × charWidth ≠ stringWidth` (font hinting/kerning truncation), WinForms GDI whole-string rendering absorbs error, SkiaX per-character rendering accumulates error into visible offset

### Sync Modifications

- **SkiaX Desktop** (`Emuera/UI/Game/EmueraConsole.Print.cs`) — Sync refactor
- **SkiaX Xamarin** (`Emuera.Xamarin/Platform/GameView/EmueraConsole.Print.cs`) — Sync refactor

***

## [4.2.0] — FONTBOLD/FONTITALIC/FONTREGULAR Cross-Platform Fix + GETPLATFORM API

### Fixed — Mobile Font Style Commands No-Op Causing Bold Leak

- **Instraction.Child.cs** — `FONTBOLD`/`FONTITALIC`/`FONTREGULAR` were no-ops on non-Windows platforms (`if (!OperatingSystem.IsWindows()) return;`)
  - `FONTSTYLE` command had no such restriction and worked normally on mobile
  - Asymmetry caused: `FONTSTYLE 1` sets Bold, but `FONTREGULAR` cannot reset → Bold leak → `GETSTYLE()` returns 1 → `HTMLWRAP(STYLE_FLAG=-1)` generates `<b>` tag → nesting → SkiaX HtmlManager throws "duplicate tag" error
  - Fix: Remove `!IsWindows()` restriction from all three commands. `FontStyle` enum is a pure memory operation with no platform API dependency

### Added — ERB Platform Detection API

- **GETPLATFORM()** — Returns integer code of current execution platform
  - 0=Windows, 1=Android, 2=iOS, 3=macOS, 4=Linux, 5=Unknown
  - `CanRestructure = true` (pure function, compile-time constant folding enabled)
  - ERB scripts can use `IF GETPLATFORM() == 0` for platform-specific branching

***

## [4.1.4] — GETKEY/GETKEYTRIGGERED Mouse Button Fix

### Fixed — Regression Bug from Cross-platform Backport

- **MainWindow.cs** — `GETKEYTRIGGERED(1/2/4)` mouse buttons always return 0 (A35)
  - V4.1.0 changed `WinInput.GetKeyState` from Win32 `user32.dll GetKeyState` to event-driven `_keyState` array
  - `SetKeyPressed`/`SetKeyReleased` only called in `richTextBox1_KeyDown`/`KeyUp`, mouse buttons don't trigger `KeyDown` event
  - Caused `GETKEYTRIGGERED(1)` (VK_LBUTTON), `GETKEYTRIGGERED(2)` (VK_RBUTTON), `GETKEYTRIGGERED(4)` (VK_MBUTTON) to always return 0
  - Fix: Added `WinInput.SetKeyPressed`/`SetKeyReleased` in `mainPicBox_MouseDown`/`mainPicBox_MouseUp` mapping mouse buttons to VK_LBUTTON/VK_RBUTTON/VK_MBUTTON
  - Corresponding commit `63afa0d` (cross-platform audio architecture refactor) introduced regression

- **WinInput.cs / Creator.Method.cs** — Fast mouse clicks lost in AWAIT loop (A35 supplementary fix)
  - Root cause: `MouseDown` + `MouseUp` may be processed in the same `DoEvents()`, `SetKeyReleased` immediately clears `_keyState`, causing `GETKEYTRIGGERED` to read 0
  - V3's Win32 `GetKeyState` reads hardware state directly, unaffected by message queue timing
  - Fix: Added `_keyLatch` latch array, `SetKeyPressed` sets to 1, `GETKEYTRIGGERED` prioritizes latch consumption (`ConsumeKeyLatch`), ensuring press events are detected even if button already released

***

## [4.1.3] — Remove Deprecated #FUNCTION ... Variadic Syntax

### Removed — Deprecated Syntax Cleanup

- **UserDefinedFunctionDataArgType** — Removed `__Variadic = 0x80` enum value
  - `#FUNCTION` declaration's `...` variadic syntax conflicts with lexer's float parsing, deprecated
  - Variadic arguments are now uniformly declared via `VARIADIC` keyword in function definition (`@FUNC(VARIADIC ARG:0)`), `#FUNCTION` declaration does not contain variadic argument info
- **UserDefinedFunction.cs** — Removed `case '.'` parsing code and `state == 7` handling
- **UserDefinedRefMethod.cs** — Removed `__Variadic` flag matching (2 places)

***

## [4.1.2] — debug_log Persistent Write Fix

### Fixed — debug_log No Longer Writes Persistently

- **Process.cs / Process.ScriptProc.cs** — `DebugLogEnabled` once set to `true` (triggered by exception or THROW) is never reset, causing subsequent normal execution flow to continuously write logs
  - Root cause: `catch` blocks and `THROW` instruction set `DebugLogEnabled = true`, but all `return`/`break` paths fail to reset to `false`
  - Impact: In WinForms, THROW followed by program exit has minimal impact; Android app returns to game list but process continues, `DebugLogEnabled` stays `true`, next game entry causes `IntoFunction`/`ReturnF`/`ClearFunctionList`/`GetValue` etc. high-frequency calls to continuously write logs, causing debug_log.log to grow rapidly
  - Fix: Reset `DebugLogEnabled = false` before all exception handling end paths (after `ClearFunctionList`) and all THROW `break` paths

***

## [4.1.1] — Audio API Bug Fixes (A33-A34 Backport)

### Fixed — Kernel Bug Fixes (Type A, Backported from feature/xamarin)

- **Creator.Method.cs** — ISPLAYINGSOUND dead code + infinite loop (A33)
  - `arguments[0] == null` is always false: after calling `arguments[0].GetIntValue(exm)`, `arguments[0]` cannot be null
  - for loop condition `channelId < GlobalStatic.Sound.Length` should be `i < GlobalStatic.Sound.Length`, using `channelId` causes infinite loop
  - Fix: Simplified to directly check if specified channel is playing

- **Creator.Method.cs** — SOUNDCONTROL comment error (A34)
  - Comment `2=speed change` inconsistent with actual switch logic (action=2 is stop, action=3 is speed change)
  - Corrected comment to `0=pause, 1=resume, 2=stop, 3=speed change`

***

## [4.1.0] — Cross-platform Audio Architecture Refactor + Backport Fixes

### Changed — Audio Architecture Refactor (Cross-platform Infrastructure)

- **Sound.cs** — Added audio playback base class
  - Extracted virtual methods: play/stop/pause/resume/close/isPlaying/setVolume/getVolume/setSpeed/getSpeed/GetTotalTime/GetCurrentTime/SetPreservePitch
  - Added `Sound.Factory` static factory property, host program sets platform implementation (WinForms→NAudioSound, Android→AndroidSound)
  - Kernel code creates instances via Factory, eliminating direct platform dependencies

- **Sound.NAudio.cs** — Refactored NAudioSound as Sound subclass
  - Renamed original `Sound` class to `NAudioSound : Sound, ISampleProvider`
  - Added `override` to all methods, removed duplicate `Playing` field (uses base class)
  - Changed `SoundMixer.PlaySound/StopSound` parameter type to `NAudioSound`

- **GlobalStatic.cs** — Removed NAudioSound direct dependency
  - `Sound[]` and `Bgm` initialization use base class `Sound`
  - Rebuild instances with `Sound.Factory()` after stop+close in `Reset()`

- **Program.cs** — Set Factory at WinForms entry point
  - `Sound.Factory = () => new NAudioSound()` + `GlobalStatic.Bgm = Sound.Factory()`

- **Creator.Method.cs / Instraction.Child.cs** — All `new Sound()` changed to `Sound.Factory()`
  - Ensure correct platform instances are created at runtime

### Fixed — Kernel Bug Fixes

- **EraStreamReader.cs** — try block missing catch causing CS1524
  - Added `catch { return false; }`

## [4.0.0] — Type A Fix Backport (Round 3) + BINPUT Count Fix

### Fixed — Kernel Bug Fixes (Type A, Backported from EmueraFL Closed-source Engine)

> The following fixes originate from engine bug descriptions in EmueraFL (Kom1 closed-source engine) commit history, which we verified and fixed in the source code.

- **GraphicsImage.cs** — GSetFont Dispose cache-shared SKFont (A27)
  - `FontFactory.GetFont` returns cache-shared SKFont object, `font.Dispose()` in `GSetFont` would invalidate cache references
  - When calling GSETFONT multiple times with duplicate parameter combinations (e.g., Regular → Bold → back to Regular), cache would return already Disposed SKFont → crash
  - Fix: Removed `font.Dispose()` call in `GSetFont`, FontFactory manages SKFont lifecycle uniformly
  - Corresponding EmueraFL commit `1ee5d509`

- **GraphicsImage.cs** — No null protection for properties (A28)
  - `Fontname`/`Fontsize`/`Fnt`/`Pen`/`Brush` properties directly access fields with no null checks
  - Calling GGETFONT/GGETPEN/GGETBRUSH without GSETFONT/GSETPEN/GSETBRUSH after GCREATE would cause NRE
  - Fix: `Fontname` returns `font?.Typeface?.FamilyName ?? ""`, `Fontsize` returns `font != null ? (int)font.Size : 0`
  - Fix: Added `PenColorArgb`/`PenWidth`/`BrushColorArgb` null-safe properties, `GGETPEN`/`GGETPENWIDTH`/`GGETBRUSH` now use these properties, returning 0 instead of NRE when not set
  - `Fnt`/`Pen`/`Brush` continue to return original fields (null semantics handled by internal callers)
  - Corresponding EmueraFL commit `4ce390b0`

### Fixed — BINPUT Button Count Fix

- **Instraction.Child.cs** — BINPUT/BINPUTS/ONEBINPUT/ONEBINPUTS EscapedParts count early exit
  - In EscapedParts count loop, found first div button then `goto loopend` to exit, remaining div buttons not included in count
  - Fix: Removed `goto loopend`, iterate all buttons across all divs to ensure accurate counting
  - Impact: Not a functional bug (count>0 enters WaitInput flow, no issues in matching phase), only count value is more precise

### Changed — Version Number

- Skia variant version upgraded from 3.x to **4.0.0** (Type A fixes accumulation + BINPUT fix)
- `InformationalVersion` updated from `Skia3` to `Skia4`

## [3.9.1] — Type A Fix Backport (Round 2) + Upstream Alignment + EmueraFL Bug Fixes

### Fixed — Kernel Bug Fixes (Type A, Backported from feature/xamarin)

> The following fixes originate from cross-platform bugs discovered when erafl-CHS ran on Xamarin, WinForms version also benefits.

- **Creator.Method.cs** — ENUMFILES path fix (A23)
  - `EnumFilesMethod` returns absolute path, `LOADTEXT`'s `GetValidPath` rejects absolute paths causing `XML_GET` parsing failure
  - Convert absolute path to relative with `Path.GetRelativePath(Program.ExeDir, files[i])`
  - Align with upstream ee+em a4d3665 + 1c495b5 (upstream first used `Path.GetRelativePath(dir, ...)` then corrected to `Program.ExeDir`)

- **EmueraConsole.Print.cs** — PRINTFORMC encoding crash fix (A24)
  - Hardcoded `Shift-JIS` couldn't encode non-Japanese characters like Chinese, and no `ReplacementFallback` causing crash
  - Replaced with `Config.Encode.CodePage` + `EncoderFallback.ReplacementFallback`, respecting `DEFAULT ANSI ENCODING` config

- **HtmlManager.cs** — HTML self-closing div tag support (A25)
  - `<div ... />` self-closing tag syntax not supported by parser, `/` treated as `OperatorCode.Div` causing attribute parsing failure
  - Detect `/>` in div attribute parsing loop and create empty `ConsoleDivPart`
  - Root cause: `XML_GET` serializes empty div elements as `<div ... />` per XML spec, but HTML parser doesn't support (same engine's output incompatible with input)

- **Utils.cs** — `GetValidPath` doc comment sync
  - Sync with upstream ee+em a4d3665 comments: Note that `GetValidPath` returns absolute path, caller needs to `GetRelativePath`

### Fixed — EmueraFL Bug Fixes (Extracted from Closed-source Engine Commits)

> The following fixes originate from engine bug descriptions in EmueraFL (Kom1 closed-source engine) commit history, which we verified and fixed in the source code.

- **Creator.Method.cs** — GSETFONT FontStyle lost (A26)
  - When `GSETFONT` found font from `Pfc.Families`, `new SKFont(SKTypeface.FromFamilyName(...), fontsize)` didn't pass `fs` parameter
  - Caused Bold/Italic/Underline/Strikeout styles to be ignored, always Regular
  - Fix: Changed to `FontFactory.GetFont(ff.Name, fs, fontsize)` for unified handling
  - Corresponding EmueraFL commit `ae958303`

***

## [3.9.0] — Type A Fix Backport + Compile Warning Fixes

### Fixed — Kernel Bug Fixes (Type A, Backported from feature/xamarin)

> The following fixes originate from cross-platform bugs discovered during Xamarin porting, WinForms version also benefits.

- **Process.State.cs** — 4 fixes
  - `ShiftNextLine` null guard: Directly return when `currentLine==null`, prevent empty stack NRE (A1)
  - `ReturnF` empty stack guard: Safe exit when `functionList.Count==0` (A2)
  - `CurrentLabel` null check: `called.CurrentLabel` might be null in DebugMode tracing logs, add guard (A3)
  - BEFORE_ERROR/BEFORE_THROW logic simplification: Merge two BEFORE_THROW branches into single condition check, remove redundant `GameProcProcess.DebugLog` calls, logically equivalent (A4)

- **Process.LazyLoading.cs** — 2 fixes
  - `LoadLazyLoadingFolders`: Replace `\` and `/` with `Path.DirectorySeparatorChar` simultaneously, no longer dependent on `RuntimeInformation.IsOSPlatform` (A5)
  - `ErbPath`: Simplified from `string.Create("ERB/" + a)` to `Program.ErbDir + a`, use existing cross-platform path property (A6)

- **CharacterData.cs** — Array null checks
  - `SaveToStreamBinary`: Check null for 1D/2D arrays `dataIntegerArray`/`dataStringArray`/`dataFloatArray` before `ToArray()`/`WriteWithKey`, prevent crash when saving empty character data (A7)

- **VariableEvaluator.cs** — StainDefault null fallback
  - `setDefaultStain`: `Config.StainDefault ?? new List<long>(new long[] { 0, 0, 2, 1, 8 })`, prevent NRE when config missing (A8)

- **Instraction.Child.cs** — 2 fixes
  - CALLPLUGIN null guard: Set RESULT=0 and return when `arg.CallFunc == null`, prevent NRE when plugin not loaded (A11)
  - TIMES overflow: `null` → `default(ScriptPosition)`, fix `PrintWarning` parameter type (A12)

- **Creator.Method.cs** — GetCurrentProcess try-catch
  - `GetMemoryUseMethod`/`ClearMemoryMethod`: Wrap `Process.GetCurrentProcess()` in try-catch, might throw exception on Android, return 0L to degrade (A16)

- **Config.cs** — Property visibility changed to internal
  - 17 config properties changed from `private set` to `internal set`, allow Xamarin project to override config values (A21)

- **OperatorMethod.cs** — Overflow warning parameter fix
  - `null` → `default(ScriptPosition)`: Change 4 integer overflow warning 2nd parameters from null to default(ScriptPosition), fix `PrintWarning` parameter type

### Fixed — Compile Warning Fixes (1035→240, 77% reduction)

- **CA2200** — `Instraction.Child.cs`: `throw e` → `throw`, preserve original exception stack
- **SYSLIB0014** — `Instraction.Child.cs`: `WebClient` → `HttpClient`, remove obsolete API
- **CS4014** — `MainWindow.cs`: Add `_ =` discard marker to unawaited `ReloadPartialErb` calls
- **CA1069** — `VariableCode.cs`: Add `[Flags]` attribute and `SuppressMessage` to enum, duplicate `__COUNT_*__` values are design intent
- **CA1806** — `WinmmTimer.cs`: Check `timeBeginPeriod`/`timeEndPeriod` return values
- **CA1825** — `VariableData.cs`/`CharacterData.cs`/`Creator.Method.cs`: Zero-length array `new T[0]` → `Array.Empty<T>()`
- **CA1834** — 7 files: Single-character `Append("x")` → `Append('x')`, use char overload
- **CA1854** — 9 files: `ContainsKey` + indexer → `TryGetValue`, eliminate double dictionary lookup

***

## [3.8.3] — Upstream Alignment (BREAKBUTTON + Debug Mode Don't Close Window)

### Added

- **BREAKBUTTON Instruction** (from ee+em/master)
  - `BREAKBUTTON` — Forcefully interrupt current button wait, immediately refresh display
  - Implemented by calling `EmueraConsole.forceUpdateGeneration()`
  - Optional parameter, used in scenes requiring forced UI refresh
- **Don't close window on error in debug mode** (from ee+em/master, CRER patch)
  - When `ConsoleState.Error` and `Program.DebugMode` is true, directly return, don't execute close flow

### Changed

- **.gitignore merge optimization**: Merge ee+em/master's organization with feature/xamarin's wildcard coverage (`**/bin/*`, `**/obj/*`, `**/artifacts/**`, `*.user`, `*.suo`)

***

## [3.8.2] — Operator Reverse Mapping Fix

### Fixed

- **OperatorCode.opDictionary missing `/`, `%`, `==` three entries** (upstream defect fix)
  - Upstream emuera.em's `opDictionary` collection initializer omitted reverse mappings for `Div`(`/`), `Mod`(`%`), `Equal`(`==`) three operators
  - Caused `ToOperatorString()` to return empty string for these three operators, impacting error message readability (e.g., "Cannot apply operator  to integer type")
  - Operator calculation itself not impacted (`/`, `%`, `==` work normally in expressions), only affects error messages
  - XEmuera-1 uses `.Add()` in static constructor for initialization, entries complete, not impacted by this defect

***

## [3.8.1] — SELECTCASE Jump Table Enhancement + TOSTRF Optional Parameter

### Fixed

- **SELECTCASE jump table now supports foldable constant expression functions**
  - In `TryBuild()`, when `LeftTerm.IsConst` is `false`, try calling `Restructure(null)` to fold expression
  - Pure functions (like `ABS(3)`, `SIN(0)`, `TOINT("123")` etc. `CanRestructure=true` functions) can be folded to `SingleTerm`, participate in jump table O(1) lookup
  - Functions with side effects or runtime state dependent (like `RAND()`, `RESULT`, `GETTIME` etc. `CanRestructure=false`) not impacted, automatically fallback to linear scan
  - Wrap `Restructure` call in try-catch, safely fallback to linear scan when folding fails
- **SELECTCASE jump table duplicate value handling strategy (FIFO)**
  - Duplicate CASE values keep first occurrence branch, subsequent duplicates trigger warning then skipped
  - This behavior consistent with linear scan fallthrough semantics, no impact on jump table determinism
- **TOSTRF second parameter now optional**
  - Fixed issue where `argumentTypeArray` caused forced parameter count check, second parameter couldn't be omitted
  - Changed to `argumentTypeArrayEx` + `OmitStart = 1`, allow `TOSTRF(value)` single-parameter call
  - Extended `ArgType` enum to add `Float` type, complete float parameter type support

## [3.8.0] — BEFORE_THROW/BEFORE_ERROR Events + TEXT_BGC_ON/TEXT_BGC_OFF + STRICT_FONT_FALLBACK

### Added

- **BEFORE_THROW / BEFORE_ERROR Event Functions**
  - `BEFORE_THROW`: Called before `THROW` instruction throws exception, allow script to intercept and handle exceptions
  - `BEFORE_ERROR`: Called when any error first occurs, provide error handling hook
  - If event function exists, exception throw will be delayed, allow script to perform cleanup or recovery operations
- **TEXT_BGC_ON / TEXT_BGC_OFF Text Background Color Control** (SK exclusive)
  - `TEXT_BGC_ON R, G, B, Alpha%`: Set full-line background color for all subsequent lines (Alpha is 0~100 opacity)
  - `TEXT_BGC_OFF`: Clear background color, restore transparency
  - Background drawn as line full-width × line height rectangle, only drawn when actual text exists in line
- **STRICT_FONT_FALLBACK Strict Font Fallback Mode** (SK exclusive)
  - `STRICT_FONT_FALLBACK value`: Set to 1 to enable strict mode, characters with missing glyphs display as □ (tofu) instead of fallback fonts
  - Set to 0 to restore default fallback behavior

## [3.7.0] — SQL_CONNECTION_OPEN Enhancement

### Added

- **SQL_CONNECTION_OPEN Convenience Function** (from DotNet)
  - `SQL_CONNECTION_OPEN(string name)` — Automatically create/open SQLite database connection in `sav/sql/` directory
  - If connection with same name already exists, automatically close and rebuild

### Fixed

- **SQL_CONNECTION_OPEN database crash corruption risk**: Changed `PRAGMA journal_mode=OFF; synchronous=OFF` to `WAL; NORMAL`, balance write performance and crash safety
- **SQL_CONNECTION_OPEN path traversal vulnerability**: Added illegal character and `..` checks to `name` parameter, prevent ERB scripts from penetrating `sav/sql/` directory
- **SQL_CONNECTION_OPEN connection handle leak**: Added try-catch protection when PRAGMA execution fails after `conn.Open()`
- **SQL_CONNECTION_OPEN path concatenation not standard**: Changed `$"{dir}{name}.db"` to `Path.Combine(dir, $"{name}.db")`

### Changed

- **SQL_CONNECTION_OPEN PRAGMA strategy adjustment**: DotNet upstream used `journal_mode=OFF; synchronous=OFF` to pursue extreme write speed but with crash corruption risk; Skia variant changed to `WAL; NORMAL`, write performance close to OFF mode and database won't corrupt on crash
- **SQL generic refactor**
  - Merged `SqlManager` internal `ExecuteScalarLong`/`ExecuteScalarString`/`ExecuteScalarFloat` to generic `ExecuteScalar<T>`
  - All ERB layer APIs unchanged (`SQL_EXECUTE_SCALAR_LONG`/`STRING`/`FLOAT`)

## [3.6.0] — G_POLYGON Polygon Drawing + Text Decoration Lines

### Added

- **G_POLYGON Polygon Instruction Set** (from DotNet)
  - `G_POLYGON_DRAW(int ID)` — Stroke draw polygon with current pen
  - `G_POLYGON_FILL(int ID)` — Fill polygon with current brush
  - `G_POLYGON_POINT_ADD(int ID, int x, int y)` — Add polygon vertex
  - `G_POLYGON_POINT_CLEAR(int ID)` — Clear all vertices
  - Added `_points` field and `GDrawPolygon`/`GFillPolygon`/`GDrawPolygonAddPoint`/`GDrawPolygonClearPoint` methods to `GraphicsImage`
  - Only available in Skia mode (throws CodeEE in GDI mode)
- **Text decoration line rendering** (from DotNet)
  - Added `HasUnderline` / `HasStrikeout` properties to `StringStyle`, auto-sync in `FontStyle` setter
  - `ConsoleStyledString.DrawTo` draws underline and strikeout in Skia path
  - Use `SKFont.Metrics.UnderlinePosition` / `StrikeoutPosition` to position decoration lines
  - Support `FONTSTYLE` instruction's Underline(8) / Strikeout(4) bitmask

***

## [3.5.0] — Stopwatch High-precision Timing + Image Flip + HTML DisplayMode

### Added

- **Stopwatch high-precision timing refactor** (from DotNet)
  - `SpriteAnime` / `SpriteAnimated` animation frame timing migrated from `DateTime.Now` to `Stopwatch.GetTimestamp()` + `Stopwatch.GetElapsedTime()`
  - Eliminated `DateTime.Now` system clock precision limit (~15ms), improve animation frame rate stability
  - Pause/resume logic migrated synchronously: `PauseAnimation()` / `ResumeAnimation()` use timestamp difference calculation
- **Image flip logic** (from DotNet)
  - `ASpriteSingle.GraphicsDraw` supports automatic flip when `destRect.Width`/`Height` negative
  - Use `canvas.Scale(sx, sy)` to implement horizontal/vertical flip, also support flip rendering with `SKColorFilter`
- **HTML DisplayMode property port** (from DotNet)
  - Added `display` property to `<img>` tag: `relative` (default) / `absolute-lefttop` / `absolute-leftbottom`
  - Added `xpos` property to `<img>` tag: X coordinate when absolute position
  - Extended `<div>` tag `display` property to support `absolute-lefttop` / `absolute-leftbottom`
  - `ConsoleImagePart.DrawTo` implements three positioning modes: relative positioning, top-left absolute positioning, bottom-left absolute positioning
  - `ConsoleDivPart.DrawTo` synchronously supports three DisplayModes

***

## [3.4.0] — GETCSVNOBY* Name Reverse Lookup + MATCHALL Full Search + Preload Optimization

### Added

- **GETCSVNOBY* Name Reverse Lookup** (from DotNet)
  - `GETCSVNOBYNAME(str)` / `GETCSVNOBYNICKNAME(str)` / `GETCSVNOBYCALLNAME(str)` / `GETCSVNOBYMASTERNAME(str)`
  - Reverse lookup character template number by NAME/NICKNAME/CALLNAME/MASTERNAME, O(1) lookup
  - Returns -1 if not found
- **MATCHALL / MATCHALLEX Full Search** (from DotNet, redesigned)
  - `MATCHALL(var, value[, beg, end[, outArr]])` — Variable reference form
  - `MATCHALLEX("varName", value[, beg, end[, outArr]])` — String variable name form
  - Returns match count, 5th parameter outputs index array (starting from 0)
  - More flexible than DotNet instruction form: Doesn't pollute RESULT, usable in expressions
- **Preload byte-level optimization** (from DotNet)
  - Preload ERB/CSV files to memory all at once on startup
  - `EraStreamReader.OpenOnCache()` reads from memory instead of disk IO
  - CSV loading in `ConstantData.cs` changed to `OpenOnCache()` to fully utilize cache
  - .NET 8 memory stream solution, solves encoding compatibility and BOM stripping issues

### Fixed

- **METHOD_Instruction Float branch missing**: Float expression functions (TOFLOAT etc. 8 functions) throw exception when used as instruction, added `EraType.Float` branch to write `RESULTF`
- **TOINT illegal input crash**: Added try-catch to intercept illegal string conversion, returns 0 when can't parse (from DotNet)
- **MainWindow console null crash**: Added null checks to ShowConfigDialog and clipboard handlers (from DotNet)
- **PrintStringBuffer empty array out-of-bounds**: Skip ret[^1] access when ButtonsToDisplayLines returns empty array in Flush() (from DotNet)
- **SKPaint resource leak**: Complemented `using var` in Creator.Method.cs, prevent unmanaged memory leak (from DotNet)

### Changed

- **Tutorial cross-reference**: Added instruction/expression syntax cross-reference to `line-types.zh.md`, `index.zh.md`, `CALLF.zh.md`

***

## [3.3.0] — SELECTCASE Compile-time Jump Table Optimization

### Added

- **SELECTCASE compile-time jump table optimization** (Phase 4.2+4.6)
  - `SelectCaseJumpTable` core class: Build `Dictionary<long/string/double, InstructionLine>` jump table at compile time
  - `TryBuild()` compile-time build: Iterate IfCaseList, check if each CaseExpression is `CaseType == Normal && LeftTerm.IsConst`
  - When can't optimize (contains TO/IS/non-constant/duplicate keys), automatically return null, fallback to linear scan
  - `Lookup()` runtime O(1) lookup, returns CASEELSE or ENDSELECT line when not hit
  - `AExpression.IsConst` property: `SingleTerm` overrides to true, compound expressions and variable references default to false
  - `InstructionLine.SelectCaseJumpTable` field stores compile-time jump table
  - `SELECTCASE_Instruction` fast path: Direct Lookup + JumpTo when jump table exists, skip linear scan

***

## [3.2.0] — SETIMAGELAYER Layer Rendering + CBGSETSPRITE Upgrade

### Added

- **SETIMAGELAYER Layer Rendering Instruction Set** (Phase 5.11)
  - `SETIMAGELAYER spriteName, depth, x, y, width, height, opacity, CM_ARRAY, followScroll` — Render Sprite on independent layer
  - `EXISTSIMAGELAYER(depth)` — Detect if layer at specified depth exists
  - `CLEARIMAGELAYER depth` — Clear layer at specified depth
  - `CLEARIMAGELAYER_ALL` — Clear all layers
  - `ImageLayerManager` core class: Stored in Dictionary sorted by depth, directly drawn each frame
  - `ColorMatrixHelper` utility class: DRY refactor color matrix parsing (5×5 2D/3D integer array → SkiaSharp float\[])
  - Viewport clipping: Skip drawing layers outside window, save GPU resources
  - Animation pause when offscreen: `IsOffScreen` flag triggers `PauseAnimation()`/`ResumeAnimation()`
  - Follow scroll: Store scroll delta with `FollowScroll` + `InitialScrollY`
  - Bottom-left origin coordinate system: Consistent with CBGSETSPRITE
- **CBGSETSPRITE Upgrade**: Upgraded from 4 parameters to 8 parameters `(imgName, x, y, zdepth, width, height, opacity, CM)`, all parameters from 2nd onwards optional

### Fixed

- **ColorMatrix parsing code duplicate**: Extracted to `ColorMatrixHelper`, shared by ConsoleImagePart and Instraction.Child
- **ArgumentBuilder manual LexicalAnalyzer parsing caused parameter loss**: Changed to popTerms standard method
- **SETBGIMAGE parameter parsing method fix**: `FORM_STR_ANY` → `SP_SETBGIMAGE`, fixed bug where variable parameters treated as literal strings (depth/opacity already existed from upstream)
- **ClientBackGroundImage missing width/height**: Added fields, use scaled size in OnPaint
- **FollowScroll using absolute scrollY causes image to be offscreen**: Store initialScrollY, use scroll delta instead
- **SETIMAGELAYER coordinate system inconsistent with CBGSETSPRITE**: Changed to bottom-left origin coordinate system

***

## [3.1.0] — Variadic Arguments + Element-Level Reference + #REF/#REFS + OUT Parameter

### Added

- **Variadic Arguments** (Phase 2.1)
  - Declare variadic parameters with `VARIADIC ARG/ARGS/ARGF` keyword
  - `ARGLEN()` built-in function returns number of variadic parameters
  - `VariadicArgTerm` expression class encapsulates remaining actual parameters
  - Supports Int/String/Float three variadic parameter types, Int→Float implicit conversion
  - When private variable is fixed parameter, ARG array only contains variadic parameters
- **Element-Level Reference** (Phase 2.2)
  - `ElementRefInfo` struct transmits "target variable + fixed index" reference
  - `ReferenceToken` subclasses (Scalar/1D/2D/3D) use `ElementRefInfo` to proxy read/write
  - `ScopeIn`/`ScopeOut` save/restore reference state (`_scopeState` list)
  - `SetTransporter` three-way dispatch: Array reference / Element-level reference / NullRef
- **`#REF` / `#REFS` Element Reference Keyword** (Phase 2.3)
  - `#REF X` declares integer element reference (Dimension=0)
  - `#REFS S` declares string element reference (Dimension=0)
  - Completely separate from `#DIM REF` array reference, eliminate semantic ambiguity
  - `ConvertArg` three-dimensional branch matching (Dimension=0 / Dimension>0 / OUT)
- **OUT Parameter (Optional Output Parameter)** (Phase 2.4)
  - `#DIM OUT X` / `#DIMS OUT X` declares omittable output parameter
  - `NullRefTerm` black hole variable: All read/write silently ignored when omitted
  - OUT isomorphic with `#REF` (Element reference Dimension=0), not isomorphic with `#DIM REF`
  - `refDestDimension` field distinguishes element reference and array reference passing methods
  - Supports OUT + variadic parameter combinations, nested calls, CALLFORM/TRYCALL

### Fixed

- **ARGLEN() compile-time constant folded to 0**: `CanRestructure = false` prevents optimizer mis-folding
- **ElementRefInfo context-dependent caused reference write-back failure**: Capture actual array snapshot when created
- **ReferenceToken ScopeIn/ScopeOut didn't save reference state**: Introduced `_scopeState` list to save/restore
- **SetTransporter array REF parameter passing error**: `refDestDimension` distinguishes element reference vs array reference
- **CreatePrivateVariable missing IsOut=true setting**: Can't recognize when OUT parameter omitted
- **MatchType missing allowElementRef parameter**: OUT parameter reference matching fails
- **MatchType blocked OUT parameter chain passing**: Added `!rother.IsOut` exemption
- **OUT parameter mistakenly created as 1D array reference**: Forced `Dimension=0` and `Lengths=[1]`
- **IntoFunction Float variadic parameter type truncation**: `(long)arg.GetFloatValue()` → `arg.GetFloatValue()`

***

## [3.0.0] — Float Type System Full Refactor + OpenGL Degradation

### Added

- **Float Type System Full Refactor Complete** (B.3 all subtasks)
  - `#DIMF` float variable declaration, `LOCALF`/`ARGF`/`RESULTF` built-in float variables
  - `#FUNCTIONF` float return function, Float arithmetic/comparison/unary/ternary operations
  - Same-name overloaded math functions (SIN/COS/SQRT etc.), array function Float branches
  - `TOFLOAT`/`TOSTRF` type conversion, save file double-precision support, DT/SQL Float operations
- **Trigonometric and Rounding Functions**: SIN/COS/TAN/ASIN/ACOS/ATAN/FLOOR/CEIL/ROUND (Int+Float same-name overloads)
- **Character Float Variable Support**: dataFloat/dataFloatArray/dataFloatArray2D in CharacterData
- **RenderingBackend Render Backend Config**: Auto/OpenGL/CPU three modes, seamless degradation at runtime
- **TEXT\_BGC\_ON / TEXT\_BGC\_OFF**: Text background color on/off instructions
- **Upstream Sync**: CurrentCulture→InvariantCulture, TIMES culture dependency fix, VARS2D fix, FORCE\_QUIT fix, ServerGC enabled

### Fixed

- **OpenGL context loss crash**: Auto degrade to CPU rendering in dual graphics/virtual machine environments
- **ColorMatrix GDI+→SkiaSharp migration fix**: Column-major→row-major layout, translation component ×255f, GDrawG GDI+ residue cleanup
- **Merge conflict black screen**: Fixed PaintSurface event hidden after mr-6 branch merge
- **Float save file data loss**: Fixed LoadVariableBinary Float segment mistakenly truncated to long

### Changed

- `typeof(long)`/`typeof(string)` hardcoded → `EraType` enum + `VariableDescriptor` query (746 replacements)

***

## [2.0.0] — Type System Foundation + Safe Arithmetic

### Added

- **ExecutionContext Stack-style Function Context**: Fixed LOCAL/ARG same function recursive overwrite pollution
- **SparseArray\<T> Sparse Array Storage**: Dramatically saves large subscript array memory
- **SafeArithmetic Safe Arithmetic**: Overflow protection, no longer silently overflows
- **EraType Enum + VariableDescriptor**: Type system infrastructure
- **#DIMF Syntax Parsing**: Float variable declaration + float literal
- **Save File Float Segment**: EraSaveDataType Float/FloatArray/FloatArray2D/FloatArray3D

### Fixed

- **ConvertArg() extra parameters silently discarded**: Removed TooManyFuncArgs error, added TRY safety net
- **TIMES\_Instruction overflow protection**
- **INITRAND/DUMPRAND decoupled from new random algorithm**

***

## [1.3.0] — Sprite Index Hanging Fix

### Fixed

- **Sprite index hanging after toolbar returns to title**: Caused standing sprite to become transparent

***

## [1.2.0] — SpriteG Snapshot Mode Fix

### Fixed

- **SpriteG snapshot mode**: Caused composite sprite to render as blank

***

## [1.1.0] — HTML_PRINTC + SQL Parameterization + MAP API

### Added

- **HTML\_PRINTC / HTML\_PRINTLC**: Pixel-based HTML table commands, precise alignment with non-monospace fonts
- **HTML\_PRINT font tag size attribute**
- **SQL Parameterized Query**: `SQL_ESCAPE`, `SQL_P_EXECUTE_*` series, `@0,@1...` placeholders to prevent injection
- **MAP Full Set Method API**: MAP\_VALUES/MAP\_MERGE/MAP\_REMOVEIF/MAP\_FINDKEY/MAP\_TOSTRING/MAP\_FROMSTRING

### Fixed

- **Color text rendering too thin**: Fixed text becoming too thin and faint after SETCOLOR
- **GDRAW pipeline implementation under SKIA**
- **HTML new tag closing behavior**

***

## [1.0.0] — SkiaSharp Rendering Engine Release

### Added

- **SkiaSharp Rendering Engine**: Completely replaced GDI+, supports GPU acceleration
- **OpenGL Hardware Acceleration**: Auto detection + runtime degradation
- **SRGB Color Space Fix**: Fixed screen darkness caused by SkiaSharp default color space
- **GDI Font Fallback**: MS Gothic and other raster fonts retain GDI rendering path
- **Smart Font Fallback**: Serif/sans-serif classification fallback, CJK full coverage
- **Rendering Control API**: SET\_TEXT\_DRAWING\_MODE / GET\_TEXT\_DRAWING\_MODE / SET\_SKIA\_QUALITY / GET\_SKIA\_QUALITY
- **HTML\_PRINT font rendering attribute extension**: render/edging/hinting
- **Fullscreen Function (F11)**: Covers Start menu, toolbar automatically shows when mouse moves to top
- **SPRITECREATEFROMFILE**: Create Sprite directly from image file, no need for GCREATE intermediate
- **BitArray Functionality**
- **DIV Rendering Performance Optimization**: Hit test O(1) positioning + Y-axis pre-culling
- **ToolTip Occlusion Prevention**: Auto flip at screen edges
- **Image Resource Management Refactor**: SharedBitmapCache global bitmap pool + ConstImage lightweight shell
- **STRICT\_FONT\_FALLBACK**: Strict font fallback mode
- **SETANIMETIMER**: Animation frame interval control
- **BITMAP\_CACHE\_ENABLE**: Bitmap cache on/off

### Fixed

- **FontFactory font cache memory leak**: Properly released on game reset
- **RasterFont checking method**
- **MS Gothic font differs from past**
- **SkiaSharp text rendering typography asymmetric**
- **SpriteAnime animation rendering choppy**: Memory explosion from repeated decoding of same file
- **Word Wrap causing rich text font fallback loss**
- **DIV image button click disabled** (when height exceeds one line)
- **MoveMouse pruning error**
- **Symbol rendering spacing and overlap**
- **Font collection Bug**
- **Skia rendering quality user settings not applied**
- **PrintPlainwithSingleLine doesn't execute rendering in Plugin API**
- **Array expanded to ten million digits**

***

## [0.3.0] — EVAL/EVALS + CALLSTR Series + SQL Full Set

### Added

- **EVAL / EVALS**: Runtime dynamic expression evaluation
- **CALLSTR / JUMPSTR / TRYCALLSTR / TRYJUMPSTR / TRYCCALLSTR / TRYCJUMPSTR**: Dynamic function dispatch
- **SQL Database Operation Full Set**: SQL\_CONNECT/DISCONNECT/EXECUTE\_NONQUERY/EXECUTE\_READER/READER\_*/EXECUTE\_SCALAR\_*/IMPORT\_MAP\_XML/IMPORT\_DT\_XML/EXPORT\_MAP\_XML/EXPORT\_DT\_XML/IMPORT\_XML\_CUSTOM
- **Resource Management System (ResourceManager)**: RM\_RESOURCECHECK\_LOAD / RM\_RELEASE\_ALL / RM\_RESOURCE\_EXIST, LRU cache eviction
- **SqlManager Streaming XML Parsing**: XmlReader/XmlWriter, supports GB-level data import/export

### Fixed

- **XML\_ADDNODE multi-node matching**: Fixed Bug where only last insertion applied
- **String comparison logic**: GreaterEqualStrStr / LessEqualStrStr error logic
- **SqlManager.CloseAll() not integrated into global reset**: Added call in GlobalStatic.Reset()
- **Missing localization entries**

***

## [0.2.0] — BGMControl Fix

### Fixed

- **BGMControl functional abnormality**: Parameter overload invalid
- **Pitch changes when pitch flag exists**: Logic correction

***

## [0.1.0] — SoundTouch Audio Speed Library + Audio Control Instructions

### Added

- **SoundTouch Audio Speed Library**: Supports speed change without pitch change / speed change with pitch change
- **Audio Control Instructions**: GETSOUNDORBGMINFO / ISPLAYINGSOUND / SOUNDCONTROL / ISPLAYINGBGM / BGMCONTROL
- **SOUNDCONTROL stop channel audio**
- **EXISTVAR extension**: Supports storage unit existence check (2nd parameter)

### Fixed

- **EXISTFUNCTION**: Supports detecting functions included in Lazyloading but not executed
- **.als file**: Fixed string pointer reading after index 10
- **SPRITECREATE**: Supports 8/10 parameter format, aligns with CSV capability
- **GCREATEFROMFILE isRelative parameter**: Parses relative path from current working directory when 3rd parameter is not 0

***
