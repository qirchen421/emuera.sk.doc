---
---

# Skia Feature Summary

!!! info "About this page"

    This page covers all new features (excluding bug fixes) of **Emuera Skia (Skia version)**.
    Skia is a derivative of EmueraEM+EE, adding unique features such as lazy loading, MAP extensions, and SkiaSharp rendering.

---

## Legend { #legend }

- ![](../assets/images/IconSK.webp) - Features added, changed, or extended in Skia
- ![](../assets/images/IconEM.webp) - Features added in EM (EvilMask version)
- ![](../assets/images/IconEE.webp) - Features added in EE (Enter's Edition)
- ![](../assets/images/Icondotnet.webp) - Features synced from DotNet version

---

## Skia Added Functions { #skia-functions }

> List of commands and expression functions newly added in the Skia version. Extended parameters of existing functions are listed in [Changed Commands](#changed-commands).

| Function | Type | Description | Details |
|:---|:---|:---|:---|
| ![](../assets/images/IconSK.webp) `SETIMAGELAYER` | Command | Set/update independent image layer | [SETIMAGELAYER](../Reference/SETIMAGELAYER.en.md) |
| ![](../assets/images/IconSK.webp) `CLEARIMAGELAYER` | Command | Delete layer at specified depth | [CLEARIMAGELAYER](../Reference/CLEARIMAGELAYER.en.md) |
| ![](../assets/images/IconSK.webp) `CLEARIMAGELAYER_ALL` | Command | Delete all layers | [CLEARIMAGELAYER](../Reference/CLEARIMAGELAYER.en.md) |
| ![](../assets/images/IconSK.webp) `EXISTSIMAGELAYER` | Expression | Check layer existence | [EXISTSIMAGELAYER](../Reference/EXISTSIMAGELAYER.en.md) |
| ![](../assets/images/IconSK.webp) `GETLINEY` | Expression | Get physical Y coordinate of a line | [GETLINEY](../Reference/GETLINEY.en.md) |
| ![](../assets/images/IconSK.webp) `CALLSTR` | Command | Call function from string variable | [CALLSTR](../Reference/CALLSTR.en.md) |
| ![](../assets/images/IconSK.webp) `JUMPSTR` | Command | Jump to function from string variable | [CALLSTR](../Reference/CALLSTR.en.md) |
| ![](../assets/images/IconSK.webp) `TRYCALLSTR` | Command | CALLSTR with existence check | [CALLSTR](../Reference/CALLSTR.en.md) |
| ![](../assets/images/IconSK.webp) `TRYJUMPSTR` | Command | JUMPSTR with existence check | [CALLSTR](../Reference/CALLSTR.en.md) |
| ![](../assets/images/IconSK.webp) `TRYCCALLSTR` | Command | CALLSTR with existence check (with CATCH) | [CALLSTR](../Reference/CALLSTR.en.md) |
| ![](../assets/images/IconSK.webp) `TRYCJUMPSTR` | Command | JUMPSTR with existence check (with CATCH) | [CALLSTR](../Reference/CALLSTR.en.md) |
| ![](../assets/images/IconSK.webp) `EVAL` | Expression | Evaluate string expression as integer | [EVAL](../Reference/EVAL.en.md) |
| ![](../assets/images/IconSK.webp) `EVALS` | Expression | Evaluate string expression as string | [EVAL](../Reference/EVAL.en.md) |
| ![](../assets/images/IconSK.webp) `STRFORMCHECK` | Expression function | Check if formatted string is expandable | [STRFORM](../Reference/STRFORM.en.md#strformcheck) |
| ![](../assets/images/IconSK.webp) `BITSET` | Expression | Set specified bit | [BITARRAY](../Reference/BITARRAY.en.md) |
| ![](../assets/images/IconSK.webp) `BITGET` | Expression | Get value of specified bit | [BITARRAY](../Reference/BITARRAY.en.md) |
| ![](../assets/images/IconSK.webp) `BITTOGGLE` | Expression | Toggle specified bit | [BITARRAY](../Reference/BITARRAY.en.md) |
| ![](../assets/images/IconSK.webp) `BITINDEXOFFIRST` | Expression | Index of first set/clear bit | [BITARRAY](../Reference/BITARRAY.en.md) |
| ![](../assets/images/IconSK.webp) `MAP_VALUES` | Expression | Get all values as comma-separated string | [MAP_GETKEYS](../Reference/MAP_GETKEYS.en.md) |
| ![](../assets/images/IconSK.webp) `MAP_TOSTRING` | Expression | Serialize map to key=value format | [MAP_SERIALIZATION](../Reference/MAP_SERIALIZATION.en.md) |
| ![](../assets/images/IconSK.webp) `MAP_FROMSTRING` | Expression | Deserialize map from key=value format | [MAP_SERIALIZATION](../Reference/MAP_SERIALIZATION.en.md) |
| ![](../assets/images/IconSK.webp) `MAP_MERGE` | Expression | Merge contents of another map | [MAP_ENHANCED](../Reference/MAP_ENHANCED.en.md) |
| ![](../assets/images/IconSK.webp) `MAP_REMOVEIF` | Expression | Remove keys matching condition | [MAP_ENHANCED](../Reference/MAP_ENHANCED.en.md) |
| ![](../assets/images/IconSK.webp) `MAP_FINDKEY` | Expression | Find key by matching value | [MAP_ENHANCED](../Reference/MAP_ENHANCED.en.md) |
| ![](../assets/images/IconSK.webp) `SIN` | Expression | Sine (radians) | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `COS` | Expression | Cosine (radians) | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `TAN` | Expression | Tangent (radians) | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `ASIN` | Expression | Arc sine | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `ACOS` | Expression | Arc cosine | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `ATAN` | Expression | Arc tangent | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `FLOOR` | Expression | Round down | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `CEIL` | Expression | Round up | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `ROUND` | Expression | Round to nearest | [MATH_EXTENSION](../Reference/MATH_EXTENSION.en.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_ADD` | Expression | Addition wrap-around | [UNCHECKED](../Reference/UNCHECKED.en.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_SUB` | Expression | Subtraction wrap-around | [UNCHECKED](../Reference/UNCHECKED.en.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_MUL` | Expression | Multiplication wrap-around | [UNCHECKED](../Reference/UNCHECKED.en.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_NEG` | Expression | Negation wrap-around | [UNCHECKED](../Reference/UNCHECKED.en.md) |
| ![](../assets/images/IconSK.webp) `HTML_PRINTC` | Command | Right-aligned HTML string output | [HTML_PRINTC](../Reference/HTML_PRINTC.en.md) |
| ![](../assets/images/IconSK.webp) `HTML_PRINTLC` | Command | Left-aligned HTML string output (with line width calculation) | [HTML_PRINTC](../Reference/HTML_PRINTC.en.md) |
| ![](../assets/images/IconSK.webp) `SPRITECREATEFROMFILE` | Expression | Create sprite directly from image file | [SPRITECREATEFROMFILE](../Reference/SPRITECREATEFROMFILE.en.md) |
| ![](../assets/images/IconSK.webp) `SET_TEXT_DRAWING_MODE` | Command | Set text drawing pipeline | [SKIA_RENDER](../Reference/SKIA_RENDER.en.md) |
| ![](../assets/images/IconSK.webp) `GET_TEXT_DRAWING_MODE` | Expression | Get text drawing pipeline | [SKIA_RENDER](../Reference/SKIA_RENDER.en.md) |
| ![](../assets/images/IconSK.webp) `SET_SKIA_QUALITY` | Command | Set rendering quality | [SKIA_RENDER](../Reference/SKIA_RENDER.en.md) |
| ![](../assets/images/IconSK.webp) `GET_SKIA_QUALITY` | Expression | Get rendering quality | [SKIA_RENDER](../Reference/SKIA_RENDER.en.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_DRAW` | Command | Draw polygon outline | [G_POLYGON](../Reference/G_POLYGON.en.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_FILL` | Command | Fill polygon | [G_POLYGON](../Reference/G_POLYGON.en.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_POINT_ADD` | Command | Add polygon vertex | [G_POLYGON](../Reference/G_POLYGON.en.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_POINT_CLEAR` | Command | Clear all polygon vertices | [G_POLYGON](../Reference/G_POLYGON.en.md) |
| ![](../assets/images/IconSK.webp) `TEXT_BGC_ON` | Command | Enable text background color display | [TEXT_BGC](../Reference/TEXT_BGC.en.md) |
| ![](../assets/images/IconSK.webp) `TEXT_BGC_OFF` | Command | Disable text background color display | [TEXT_BGC](../Reference/TEXT_BGC.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_ESCAPE` | Expression | SQL-escape a string | [SQL_PARAM](../Reference/SQL_PARAM.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_NONQUERY` | Command | Parameterized query execution (non-query) | [SQL_PARAM](../Reference/SQL_PARAM.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_READER` | Command | Parameterized query execution (reader) | [SQL_PARAM](../Reference/SQL_PARAM.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_LONG` | Expression | Parameterized query execution (scalar long) | [SQL_PARAM](../Reference/SQL_PARAM.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_STRING` | Expression | Parameterized query execution (scalar string) | [SQL_PARAM](../Reference/SQL_PARAM.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_FLOAT` | Expression | Parameterized query execution (scalar float) | [SQL_PARAM](../Reference/SQL_PARAM.en.md) |
| ![](../assets/images/Icondotnet.webp) `SQL_CONNECTION_OPEN` | Command | Convenience function: create DB connection under sav/sql/ | [SQL_CONNECT](../Reference/SQL_CONNECT.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_MAP_XML` | Command | Import MAP from XML to SQL | [SQL_XML](../Reference/SQL_XML.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_DT_XML` | Command | Import DataTable from XML to SQL | [SQL_XML](../Reference/SQL_XML.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_EXPORT_MAP_XML` | Command | Export MAP from SQL to XML | [SQL_XML](../Reference/SQL_XML.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_EXPORT_DT_XML` | Command | Export DataTable from SQL to XML | [SQL_XML](../Reference/SQL_XML.en.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_XML_CUSTOM` | Command | Custom XML import | [SQL_XML](../Reference/SQL_XML.en.md) |
| ![](../assets/images/IconSK.webp) `STRICT_FONT_FALLBACK` | Command | Strict font fallback mode | [STRICT_FONT_FALLBACK](../Reference/STRICT_FONT_FALLBACK.en.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYNAME` | Expression | Reverse lookup character number by NAME | [GETCSVNOBY](../Reference/GETCSVNOBY.en.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYNICKNAME` | Expression | Reverse lookup character number by NICKNAME | [GETCSVNOBY](../Reference/GETCSVNOBY.en.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYCALLNAME` | Expression | Reverse lookup character number by CALLNAME | [GETCSVNOBY](../Reference/GETCSVNOBY.en.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYMASTERNAME` | Expression | Reverse lookup character number by MASTERNAME | [GETCSVNOBY](../Reference/GETCSVNOBY.en.md) |
| ![](../assets/images/Icondotnet.webp) `MATCHALL` | Expression | Full array search (variable reference) | [MATCHALL](../Reference/MATCHALL.en.md) |
| ![](../assets/images/Icondotnet.webp) `MATCHALLEX` | Expression | Full array search (string variable name) | [MATCHALL](../Reference/MATCHALL.en.md) |
| ![](../assets/images/IconSK.webp) `BEFORE_THROW` | Event | Called before THROW throws exception | [Event Functions](../tutorial/event-functions.en.md#before_throw) |
| ![](../assets/images/IconSK.webp) `BEFORE_ERROR` | Event | Called on first error occurrence | [Event Functions](../tutorial/event-functions.en.md#before_error) |
| ![](../assets/images/IconSK.webp) `GETPLATFORM` | Expression | Get execution platform code | [GETPLATFORM](../Reference/GETPLATFORM.en.md) |
| ![](../assets/images/IconSK.webp) `TINPUTNF` | Command | NF variant of TINPUT, no forced scroll | [TINPUTNF](../Reference/TINPUTNF.en.md) |
| ![](../assets/images/IconSK.webp) `TINPUTSNF` | Command | NF variant of TINPUTS, no forced scroll | [TINPUTSNF](../Reference/TINPUTNF.en.md) |
| ![](../assets/images/IconSK.webp) `TONEINPUTNF` | Command | NF variant of TONEINPUT, no forced scroll | [TONEINPUTNF](../Reference/TONEINPUTNF.en.md) |
| ![](../assets/images/IconSK.webp) `TONEINPUTSNF` | Command | NF variant of TONEINPUTS, no forced scroll | [TONEINPUTSNF](../Reference/TONEINPUTNF.en.md) |
| ![](../assets/images/IconSK.webp) `SEQUENCEINPUT` | Expression | Queue a string for auto-submission at next input wait | [SEQUENCEINPUT](../Reference/SEQUENCEINPUT.en.md) |
| ![](../assets/images/IconSK.webp) `DISABLE_INPUT_MACRO` | Expression | Disable macro parsing for all input | [DISABLE_INPUT_MACRO](../Reference/DISABLE_INPUT_MACRO.en.md) |
| ![](../assets/images/IconSK.webp) `ENABLE_INPUT_MACRO` | Expression | Restore input macro parsing (default behavior) | [ENABLE_INPUT_MACRO](../Reference/ENABLE_INPUT_MACRO.en.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_PLAY` | Expression | Play audio (returns a v1 ledger handle) | [AUDIO_PLAY](../Reference/AUDIO_PLAY.en.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_CTL` | Expression | Playback control (stop / volume / seek / fades) | [AUDIO_CTL](../Reference/AUDIO_CTL.en.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_BUS` | Expression | Bus volume / mute / stop-all | [AUDIO_BUS](../Reference/AUDIO_BUS.en.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_DUCK` | Expression | Configure inter-bus ducking rules | [AUDIO_DUCK](../Reference/AUDIO_DUCK.en.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_QUERY` | Expression | Query playback instance state | [AUDIO_QUERY](../Reference/AUDIO_QUERY.en.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_BUS_QUERY` | Expression | Query bus state | [AUDIO_BUS_QUERY](../Reference/AUDIO_BUS_QUERY.en.md) |

---

### ![](../assets/images/IconSK.webp)Error Handling Events (Skia Exclusive)
!!! summary ""

    Two event functions, `BEFORE_THROW` and `BEFORE_ERROR`, are added to provide script-level error handling capabilities.

    - **`BEFORE_THROW`**: Called before a `THROW` command throws an exception, allowing scripts to intercept and handle the exception
    - **`BEFORE_ERROR`**: Called when any error first occurs, providing a unified error handling hook
    - When an event function exists, exception throwing is delayed, allowing the script to perform cleanup or recovery operations
    - Recursion prevention: If an error occurs again within the event function, the event is not re-triggered and is processed directly

### ![](../assets/images/IconSK.webp)Function Call Parameter Safety Optimization
!!! summary ""

    Systematic fix for three layers of safety defects in the original function call system.

    - **ConvertArg silent discarding of extra parameters**: Original version errors on too many arguments; Skia version naturally ignores them via loop (consistent with CALLSTR series runtime parsing)
    - **TRYCALL safety net**: Original version crashes even `TRYCALL` on `ConvertArg` failure; Skia version uses `isTry` flag to jump to `JumpToEndCatch` (consistent with `CALLS_Instruction`)
    - **CALLSTR runtime function reflection**: Supports runtime string parsing of function name + parameters, breaking through the limitation that `CALLFORM` can only construct function names at runtime without specifying parameters
    - See [CALL](../Reference/CALL.en.md), [TRYCALL](../Reference/TRY.en.md), [CALLSTR](../Reference/CALLSTR.en.md) for details

### ![](../assets/images/IconSK.webp)SkiaSharp Rendering Engine { #skia-sharp }
!!! summary ""

    Adopts SkiaSharp as the rendering engine replacing GDI+. Provides cross-platform support and GPU-accelerated rendering.

    - **OpenGL hardware acceleration**: Auto-detection + runtime fallback
    - **CPU software rendering**: Maximum compatibility
    - **Auto mode**: OpenGL preferred, fallback to CPU on failure
    - **SRGB color space correction**: Fixes screen darkening caused by SkiaSharp's default color space
    - **GDI font fallback**: Raster fonts like MS Gothic retain GDI rendering path
    - **Smart font fallback**: Serif/sans-serif classification fallback, full CJK coverage

### ![](../assets/images/IconSK.webp)Lazy Loading Mechanism
!!! summary ""

    Dynamically loads ERB files on function call. Avoids loading all files at startup, loading only needed functions on demand.

    - Builds function-to-file mapping table
    - Loads the corresponding ERB file when `CALL` references an unloaded function
    - Significantly reduces startup time for large-scale games
    - Lazy-table entries are versioned per file (disk mtime / `game.pak` entry version) so only changed files are re-read (v21.0+: O(1) dedup, `ERB/` can be bundled in the pack)

### ![](../assets/images/IconSK.webp)Fullscreen Mode (F11)
!!! summary ""

    Switch to fullscreen display with the F11 key. Uses borderless maximization that fills the current monitor and covers the taskbar / Start menu area, but the window is no longer topmost (Alt-Tab or clicking other windows can cover the game normally; Skiav19.0.1+). Moving the mouse to the top automatically shows the toolbar.

### ![](../assets/images/IconEE.webp)![](../assets/images/IconSK.webp)Audio Processing (SoundTouch)
!!! summary ""

    Integrates SoundTouch library into EE's audio functionality, supporting tempo and pitch changes.

    - Audio tempo change (speed change, pitch preserved)
    - Audio pitch change (pitch change, speed preserved)
    - Real-time conversion playback

### ![](../assets/images/IconSK.webp)EWP audio v1 (AudioLedger v2)
!!! summary ""

    Extends the EWP host (`--ewp`) audio surface to the v1 ledger. ERB controls it through six `AUDIO_*` functions; with no frontend attached everything stays inside the engine.

    - **Ledger**: monotonic handles (never reused within a session / 0 = rejected), 8-state machine with terminal retention, `priority` / `steal:none` / `maxVoices` / `maxInstances` admission and stealing (`stolenBy`)
    - **Buses**: `volume` / `mute` / `stop_all` for `master` / `bgm` / `se` / `voice`; ducking takes the min across sources, and the default `voice→bgm` −12 dB applies only with the `audio.bus` cap
    - **Transitions**: `fadeIn` / `crossfade` / `seek` / `if_changed`; on reconnect `audio.sync` rebuilds the whole state (≤128 KiB)
    - v0.2 sessions are fail-closed (no fallback to the old channel)
    - See [AUDIO_PLAY](../Reference/AUDIO_PLAY.en.md) and the other 5 pages (v16.6.13)

### ![](../assets/images/IconSK.webp)SELECTCASE Compile-time Jump Table Optimization
!!! summary ""

    Builds a `Dictionary<long/string/double, InstructionLine>` jump table at compile time, optimizing SELECTCASE from O(n) linear scan to O(1) hash lookup.

    - `SelectCaseJumpTable` core class: compile-time jump table construction
    - Supports three key types: integer, string, and floating-point
    - Supports comma-separated CASE constant lists (e.g., `CASE 1, 2, 3`)
    - Supports pure function expressions that can be folded into constant expressions (e.g., `CASE ABS(3)`, `CASE TOINT("123")`)
    - Duplicate value handling uses FIFO strategy: keeps the first occurrence, outputs warning and skips subsequent duplicates
    - Non-optimizable CASEs (containing TO/IS/non-constant/side-effect functions etc.) automatically fall back to linear scan
    - Compatible with existing FALLTHROUGH semantics

### ![](../assets/images/IconSK.webp)Image Resource Management Rebuild
!!! summary ""

    Complete redesign of image resource management.

    - **SharedBitmapCache**: Global bitmap pool (**256 MB hard byte-budget LRU**, v16.6.14) + ConstImage lightweight shell (records filepath only, does not hold SKBitmap)
    - **AnimSpriteCache**: Animation sprite LRU cache (max 6 + **256 MB frame-byte budget**, v16.6.14), evicts frame data on overflow, re-decodes on re-access
    - **SpriteAnime optimization**: Fixes memory explosion from duplicate decoding of the same file
    - **Lazy loading index**: CSV preload builds an in-memory dictionary index only (SQLite :memory: replaced by a `Dictionary` in v17.4, row order equivalent to the old `ORDER BY FrameIndex`), image data is 0 bytes, decodes on first render
    - **Resource pack**: `resources.pak` single-file container that bundles standing art / expressions / variations / backgrounds and image CSVs into one ZIP shipped with the game. A same-named file on disk always wins and the pack only fills gaps. Index mode reads directly via `RandomAccess` (0 I/O for width/height); a missing or corrupt index degrades to `ZipArchive` automatically. `ERATW_FORCE_PAK=1` forces pack lookup. v21.0+: the same mechanism extends to `game.pak`, which can also bundle `ERB/` and `bad/` (the v2 index entry version lets the lazy-loading table re-read only actually changed files, and `LOADTEXT` falls back to the pack when disk misses)
    - **DIV rendering optimization**: Hit-test O(1) positioning + Y-axis pre-filtering
    - **ToolTip anti-occlusion**: Auto-reversal at screen edges

---

### ![](../assets/images/IconSK.webp)External Frontend Protocol (EWP)
!!! summary ""

    Emuera acts as an event-stream host for external frontends (Godot / browser / AI agents / dumb terminals).

    - **`--ewp` host**: stdio or TCP (`--ewp-port`); MessagePack is the default encoding (`--ewp-json` switches to JSON-Lines for debugging)
    - **Event vocabulary**: `legacy.line` (monotonic line IDs) / `legacy.clear` / `input.request`↔`input.submit` (reqId + generation check) / `frame.commit` / `snapshot.full` (reconnect rebuild) / `sprite.*` / `overlay.island` / `pixel.frame` (full-frame offscreen PNG) / `channel.*` (script-side `UI_CHANNEL_*` macro boundaries)
    - **Negotiation**: `hello` reports caps and grid baseline (cellW/cellH/lineH/font); the frontend replies `hello.ok` with viewport and pixel-mode switch
    - **Backpressure**: credit window (unacked frame cap) pauses sending while scripts keep running; pixel-stream overload drops frames without blocking
    - **Runtime sprite snapshots (v0.3)**: `sprite.req` -> `sprite.data` (PNG) / `sprite.data.fail`; `sprite.set.rev` and `snapshot.full.sprites[].rev` identify an immutable snapshot. Provided only when the frontend declares the `sprite.export` cap in `hello.ok`; otherwise `sprite.req` is ignored. `sys.title` returns to the title screen and drops the snapshot cache. `hello.proto=EWP/0.3` (same command surface as v0.2)。animated sprites carry an `anim{count,delays}` frame table (v16.6.11) and can be fetched per frame through a negative `sprite.req` rev (`frame = -rev-1`); `div.children` child images use the same shape (v16.6.12)。**CBG composite snapshot** (v16.6.15): cap `bg` provides `bg.set` / `bg.data` / `bg.fail` / `bg.clear`, FE→VM `bg.req` (re-fetch by rev), the `legacy.textbgc` global text-background event, and additive `bg` fields in `sys.state` / `snapshot.full`. The snapshot contains only "clear colour + baked SETBGIMAGE layer + CBG"; text lines, inline `escapedParts` and `SETIMAGELAYER` layers are not included (EWP semantic events carry them)。
    - **Runtime sprite invalidation (v17.1)**: `sprite.invalidate{texture|all,rev}`; `rev` is a watermark and stale revs return `sprite.data.fail{code:"expired"}`
    - **Button spans (v17.2)**: an additive `kind:"button"{start,end,x,advance,value[,title]}` inside `legacy.spans` (top level and div children; div children also carry `y` / `depth`, `x` relative to the content box) so HTML `<button value>` values reach the frontend
    - **Repaint timing (v17.2)**: legacy line / clear events during `REDRAW 0` are released as one batch at native repaint points (4096 items / 16 MB valve); `--ewp` / `--ewp-headless` no longer inherit the `Config.FPS` throttle
    - **Zero migration**: all legacy ERB output lands in the legacy channel with no script changes; channel macros are no-ops on engines without the hook

### ![](../assets/images/IconSK.webp)AnalysisMode Compile Checking (Skiav20.1+)
!!! summary ""

    `Emuera.exe --ExeDir <dir> <target.ERB>...` compile-checks only the specified `.ERB` file(s) (one or more), writes diagnostics to `<ExeDir>\Analysis.log` and stdout, and exits automatically (no dialogs, no key wait).

    - **`--analysis-all`**: explicit full-check switch that recursively checks every `.erb` under `<ExeDir>\ERB` (independent of `SEARCH SUBFOLDERS`); directory positional arguments are rejected (stderr + `rc=2`)
    - **Two stages**: first collects the label skeleton of all `.erb` (no lazy-loading table read/write, no function-body AST), then after `Initialized=true` parses only the function bodies of target files; `DebugMode=true` is forced so `[IF_DEBUG]`/`;#;` are checked too
    - **Diagnostics**: `警告Lv{level}:{file}:第{line}行:{mes}` / `错误:{file}:第{line}行:{mes}`; stdout ends with `ANALYSIS_RESULT: targets=… lv1=… lv2=… lv3=… errors=… rc=… elapsed_ms=…`; exit codes `0` (no Lv2/Lv3/errors) / `1` (any) / `2` (fatal argument/init error)
    - See [CLI and AnalysisMode](../EMEE/CLI_debug_analysis.en.md) for details

---

## Constants & Variables { #variables }

### ![](../assets/images/IconSK.webp)Floating-Point (Float Type) Support
!!! summary ""

    Adds floating-point (Float type) support to ERABASIC. EM+EE and original Emuera only support integers.

    - `Float` type variables: `RESULTF`, `LOCALF`, `ARGF`, etc.
    - `#DIMF` floating-point variable declaration
    - `#FUNCTIONF` floating-point return value function
    - FORM syntax extension: `{float expression}` for float-to-string conversion, `{expression, digits}` for zero-padding
    - **FORM syntax extension (Skiav19 / FRM-1)**: both `{}` and `%…%` accept any expression and dispatch the formatter by static type; `{}` is the first standard and `%…%` is the compatibility fallback (original Emuera supports only `{number}` / `%string%`)
    - Automatic casting between integer and floating-point
    - Character floating-point variables: dataFloat/dataFloatArray/dataFloatArray2D in CharacterData
    - Archive double-precision support
    - Floating-point type conversion functions: `TOSTRF` (float→string), `TOFLOAT` (string→float), `TOINT` extension (float→integer truncation)

!!! warning "Note"

    Float type is only available in the Skia version. It will cause a compile error in EM+EE or original Emuera ERB scripts.

!!! info "API"

    | Function | Arguments | Return | Description |
    |------|------|--------|------|
    | ![](../assets/images/IconSK.webp) `TOSTRF` | `float`{, `option`} | `string` | Float→string; `option` is a C# format string (e.g., `"F2"`, `"E"`), uses default format when omitted |
    | ![](../assets/images/IconSK.webp) `TOFLOAT` | `string` | `float` | String→float; returns 0.0 on parse failure |
    | ![](../assets/images/IconSK.webp) `TOINT` (extended) | `float` | `int` | Float→integer, direct truncation (no rounding) |

### ![](../assets/images/IconSK.webp)Constant Tables (CONSTTABLE)
!!! summary ""

    Add `CONSTTABLE` (aliases `常数表` / `常数数组`) to `#DIM` / `#DIMS` / `#DIMF` to read values and dimension names from a same-named file; no inline initialiser is needed.

    - 1D table: `[index, name, value]`
    - 2D table: place `@1` / `@2` at (2,1) and (1,2); the vertical and horizontal axes define indices, names and the value area
    - Lookup: `CSV/<name>.csv` (main) → `CSV/<name>.erd` → `ERB/**/<name>.ERD` (supplementary); if the main table is missing or does not fit the declared size, the next candidate is used
    - Name subscripts (`array:name`) do not depend on `USE ERD`; a same-named `.als` alias file is loaded automatically
    - Declarations require an explicit size, reject inline initialisers, and are only allowed in ERH; `#DIMF CHARADATA` is rejected

!!! warning "Note"

    `@1` / `@2` must be placed at (2,1) and (1,2); a table with markers elsewhere is not treated as a 2D table.

### ![](../assets/images/IconSK.webp)Declared Length for 1D Built-in Arrays
!!! summary ""

    Binary saves now write and restore `max(runtime length, VariableSize.CSV declared length)`. After loading a shorter old save, elements inside the declared range (e.g., ITEM:1165) are no longer lost from the save.

### ![](../assets/images/IconSK.webp)VARIADIC Variable-Length Arguments
!!! summary ""

    Supports variable-length arguments via `VARIADIC ARG/ARGS/ARGF` in function parameter declarations.

!!! info "API"

    ``` { #language-erbapi }
    @FUNC_NAME(VARIADIC ARG:0)
    @FUNC_NAME(VARIADIC ARGS:0)
    @FUNC_NAME(VARIADIC ARGF:0)
    ```

    - `ARGLEN()` built-in function to get the count of variable-length arguments
    - Supports three variable-length argument types: Int/String/Float
    - Int→Float implicit conversion supported

!!! example "Example"

    ``` { #language-erb title="MAIN.ERB" }
    @MY_FUNC(VARIADIC ARG:0)
    REPEAT ARGLEN()
        PRINTVL ARG:COUNT
    REND
    ```

### ![](../assets/images/IconSK.webp)Reference Parameters (REF/OUT)
!!! summary ""

    Extends EM+EE's array references (`#DIM REF`) with element references and OUT parameters.

    - Element reference: `#REF X` / `#REFS X` / `#REFF X` — binds to a specific index position of a target array variable (EM+EE only supports entire arrays)
    - OUT parameter: `#DIM OUT X` / `#DIMS OUT X` / `#DIMF OUT X` — optional element reference (write is discarded when omitted)

!!! warning "Note"

    See [Variable Declaration Tutorial](../tutorial/variable-declaration.en.md#ref) for details.

### ![](../assets/images/IconSK.webp)ExecutionContext Stack-based Function Context { #executioncontext }
!!! summary ""

    Creates an independent `ExecutionContext` for each function call, fixing recursive overwrite pollution of ARG-family variables.

    - Upstream (emuera.em) managed ARG/LOCAL through a `VariableLocal` dictionary keyed by function name (subKey). Different functions had independent arrays. LOCAL is a static built-in private variable, so sharing its array across calls to the same function (including recursion) is its intended static semantics; ARG is dynamic, yet recursive calls of the same function shared the same subKey array and overwrote each other
    - The Skia version uses an `ExecutionContext` stack so each call gets independent `ArgIntegers`/`ArgStrings`/`ArgFloats` arrays; `LOCAL/LOCALS/LOCALF` use the token-owned persistent array and are retained across calls to the same function (fixed in Skiav18.0.2)
    - PushContext in `IntoFunction()`, PopContext + Dispose in `Return()`
    - In addition to `#DIM DYNAMIC` variable ScopeIn/ScopeOut management, ExecutionContext provides an extra isolation layer for ARG-family variables
    - **Key distinction**: `DYNAMIC` only protects `#DIM`-declared private variables, not built-in variables like ARG. In the original engine, even with `#DIM DYNAMIC`, ARG:0 is still overwritten during recursion. The Skia version's ExecutionContext fundamentally resolves this ARG recursion issue; LOCAL keeps its static semantics (retained per function label across calls). See [Variable Declaration Tutorial — Original Engine ARG Recursion Trap](../tutorial/variable-declaration.en.md#arg)

### ![](../assets/images/IconSK.webp)SparseArray\<T> Sparse Array Storage
!!! summary ""

    Optimizes memory efficiency for large-index arrays. `SparseArray<T>` does not consume memory for unused indices.

### ![](../assets/images/IconSK.webp)SafeArithmetic Safe Operations
!!! summary ""

    Overflow protection. Prevents static overflow, ensuring arithmetic results do not exceed the type's range.

!!! info "API"

    In the Skia version, standard arithmetic operators (`+`, `-`, `*`, unary `-`) are overflow-protected by `SafeArithmetic`. On overflow, a warning is output and the value is clamped to `Long.MaxValue` or `Long.MinValue`.

    For scenarios requiring wrap-around behavior (e.g., hash calculations), UNCHECKED series expression functions are provided:

    | Function | Operation | Description |
    |:---|:---|:---|
    | `UNCHECKED_ADD(a, b)` | `a + b` | Addition wrap-around |
    | `UNCHECKED_SUB(a, b)` | `a - b` | Subtraction wrap-around |
    | `UNCHECKED_MUL(a, b)` | `a * b` | Multiplication wrap-around |
    | `UNCHECKED_NEG(a)` | `-a` | Negation wrap-around |

    See [UNCHECKED](../Reference/UNCHECKED.en.md) for details.

---

## Changed Commands & Expression Functions { #changed-commands }

### ![](../assets/images/IconSK.webp)`RAND` Entry Safety Guard (v12.2.0)
!!! summary ""

    Invalid RAND arguments no longer pop up and abort the script; they are clamped at the entry point instead, aligning with the compatibility-mode RAND normalization strategy.

!!! info "API"

    ``` { #language-erbapi }
    int RAND:n
    int RAND max
    int RAND min, max
    ```

    | Call form | Invalid argument | EM+EE | Skia |
    |:---|:---|:---|:---|
    | `RAND:n` | `n ≤ 0` | Popup aborts script | Returns `0` |
    | `RAND(max)` / `RAND(min,max)` | `max ≤ min` | Popup aborts script | Returns lower bound `min` |
    | Float arguments (e.g. `RAND(0.5, 1.0)`) | `max ≤ min` | Popup aborts script | Returns lower bound `min` |

!!! hint "Hint"

    The first occurrence of an invalid argument prints an error-colored warning to the console (also routed to the debug window in debug mode); subsequent occurrences clamp silently to avoid flooding when called in loops. Scripts that relied on the error popup to detect probability logic anomalies should switch to observing warnings in the debug window.

### ![](../assets/images/IconSK.webp)CanReturnFloat Dynamic Return Type

!!! summary ""

    Math functions like POWER/SQRT/ABS now dynamically return Integer or Float based on argument types. Previously they always returned Integer, causing Float argument results to be implicitly truncated.

    - **Compile-time type inference**: `GetEraType()` checks if any argument is Float type, returns `EraType.Float` if so
    - **Runtime dispatch**: `GetReturnValue()` dispatches actual return value via `HasFloatArg` to `SingleFloatTerm`/`SingleLongTerm`
    - **Design constraint**: Setting `ReturnType` directly to `Float` causes regression errors (e.g. `POWER(2,32)-1` would be typed as Float, breaking `%` operator and `#FUNCTION` compatibility), so `CanReturnFloat` property is used for dynamic resolution

!!! info "Affected Functions"

    | Function | CanReturnFloat | Notes |
    |:---|:---|:---|
    | `POWER`, `ABS`, `SQRT`, `CBRT` | ✅ | HasFloatArg dispatch |
    | `LOG`, `EXP`, `SIGN` | ✅ | HasFloatArg dispatch |
    | `LIMIT` | ✅ | HasFloatArg dispatch |
    | `MAX`, `MIN` | ✅ | HasFloatArg dispatch |
    | `SIN`, `COS`, `TAN`, `ASIN`, `ACOS`, `ATAN` | ✅ | HasFloatArg dispatch |
    | `FLOOR`, `CEIL`, `ROUND` | ✅ | HasFloatArg dispatch |
    | `RAND` | ❌ | GetIntValue returns integer random, GetFloatValue has independent impl |

!!! example "Example"

    ``` { #language-erb title="ERB" }
    ; Integer args → Integer return
    PRINTFORML POWER(2, 32) - 1    ; → 4294967295 (Integer)

    ; Float args → Float return
    PRINTFORML POWER(1.1, 6) * 200  ; → 354.3122 (Float arithmetic)

    ; Previous issue (before fix)
    ; 200 * POWER(1.1, 6) → 200 (Int×Int dispatch, truncated)
    ```

### ![](../assets/images/IconSK.webp)Float Type Error Message Fix

!!! summary ""

    Error message corrections following Float type addition. The original engine used Integer/String binary error messages, causing Float-related errors to be misreported as "string type" or "integer type".

    - `#FUNCTION`/`#FUNCTIONS` return type check: Fixed misreporting when returning Float
    - Function argument type conversion: Fixed misreporting for Float→Integer conversion
    - Variable assignment type check: Fixed misreporting for String→Float and Float→Integer assignments
    - Added 8 new error messages (Japanese/Chinese/English trilingual)

!!! info "New Error Messages"

    | Message Key | Meaning |
    |:---|:---|
    | `ReturnfFloatInIntFunc` | `#FUNCTION` function returned Float type |
    | `ReturnfFloatInStrFunc` | `#FUNCTIONS` function returned Float type |
    | `CanNotConvertFloatToInt` | Cannot convert function argument from Float to Integer |
    | `ArgIsNotFloat` | Function argument is not a float |
    | `ArgIsNotFloatVar` | Function argument is not a Float variable |
    | `ArgIsNotFloatArray` | Function argument is not a Float array variable |
    | `SetStrToFloat` | Attempted to assign String to Float variable |
    | `SetFloatToInt` | Attempted to assign Float to Integer variable |

### ![](../assets/images/IconSK.webp)ALS Alias System Extension

!!! summary ""

    The ALS (alias) system has been extended from system variables only to also support user-defined variables, and the many-to-one mapping limitation has been fixed.

    - **ERD System ALS Support**: Variables declared with `#DIM` can now define enumeration aliases via `.als` files
      - Usage: Place `CSV/BUFF.als` alongside `CSV/BUFF.csv`, format is `index,alias`
      - Multi-dimensional variable ALS file naming is consistent with ERD (e.g. `BUFF@1.als`)
      - Aliases do not override existing same-name definitions in CSV (CSV takes priority)
    - **Many-to-one mapping**: Multiple aliases can map to the same index
      - Original limitation: `loadAliases()` used `HashSet<int>` to check index uniqueness, reporting error and skipping on duplicates
      - Skia version: Changed to checking alias name uniqueness, allowing multiple aliases → same index
    - **Duplicate check is scoped per variable domain (v16.1)**: `.als` files of different user-defined variables may use the same alias name; duplicates within the same variable domain are still skipped. Previously all user-defined variables shared one global alias table, so cross-domain duplicate names produced false "alias already defined" warnings.

!!! info "API"

    ``` { #language-erbapi }
    ; CSV/BUFF.csv
    1,気力
    2,体力

    ; CSV/BUFF.als
    1,气力    ; BUFF:X:气力 → BUFF:X:1
    2,體力    ; BUFF:X:體力 → BUFF:X:2
    1,精力    ; Many-to-one: BUFF:X:精力 → BUFF:X:1
    ```

!!! example "Example"

    ``` { #language-erb title="ERB" }
    ; User-defined variable (DIM.ERH)
    #DIM CHARADATA SAVEDATA BUFF, 50

    ; Using CSV enumeration name
    PRINTV BUFF:MASTER:気力    ; → BUFF:MASTER:1

    ; Using ALS alias
    PRINTV BUFF:MASTER:气力    ; → BUFF:MASTER:1 (via .als alias)
    PRINTV BUFF:MASTER:精力    ; → BUFF:MASTER:1 (many-to-one mapping)
    ```

### ![](../assets/images/IconSK.webp)`GETDISPLAYLINE` Negative Reverse Index
!!! summary ""

    `GETDISPLAYLINE` now supports negative arguments. Negative values index from the bottom: `-1` = last line, `-2` = second-to-last line, etc. Returns an empty string when out of range.

!!! info "API"

    ``` { #language-erbapi }
    string GETDISPLAYLINE lineNumber
    ```

    | Argument | EM+EE | Skia Version |
    |:---|:---|:---|
    | Positive | Index from top (0=first line) | Same |
    | Negative | Returns empty string | Reverse index from bottom (-1=last line) |

!!! hint "Hint"

    `LINECOUNT` is the logical line count, while `GETDISPLAYLINE` uses display line index — these may not align. Using negative indexing counts directly from the bottom, avoiding the misalignment of `GETDISPLAYLINE(LINECOUNT - 1)`.

### ![](../assets/images/IconSK.webp) T-Prefixed INPUT Instruction NF Suffix Variants
!!! summary ""

    TINPUT/TINPUTS/TONEINPUT/TONEINPUTS now have NF (NoFocus) suffix variants: `TINPUTNF`/`TINPUTSNF`/`TONEINPUTNF`/`TONEINPUTSNF`.
    Identical parameters and return values as the original instructions, except they don't force scroll to bottom,
    allowing users to freely scroll while waiting for input.

!!! info "API"

    ``` { #language-erbapi }
    TINPUTNF time, {defaultvalue}, {cancelvalue}, {cancelform}
    TINPUTSNF time, {defaultstring}, {cancelvalue}, {cancelform}
    TONEINPUTNF time, {defaultvalue}, {cancelvalue}, {cancelform}
    TONEINPUTSNF time, {defaultstring}, {cancelvalue}, {cancelform}
    ```

    **NF suffix semantics**: Enters `WaitInputNoFocus` state instead of `WaitInput`, does not call `ApplyTextBoxChanges()`, preserves button highlighting/Tooltip functionality.

### ![](../assets/images/IconSK.webp) Input timeouts deferred while a modal dialog is open
!!! summary ""

    While a timed input (`TINPUT` / `TINPUTS` / `TINPUTNF` and friends) is waiting, opening a modal dialog (copy log to clipboard, save/reload file, confirmation, settings, hotkey toast) **pauses** the timeout; after closing, the full period is counted again, so the script is never resumed with the default value behind the dialog.
    The `DisplayTime` countdown freezes at full while modal. Windowless hosts (EWP / Headless / CliDebug) are unaffected.

### ![](../assets/images/IconSK.webp)`CBGSETSPRITE` Extended Parameters
!!! summary ""

    Adds 4 extended parameters to CBGSETSPRITE. Sprite scale, opacity, and color matrix can now be specified.

!!! info "API"

    ``` { #language-erbapi }
    CBGSETSPRITE imgName, x, y, zdepth
    CBGSETSPRITE imgName, x, y, zdepth, width, height, opacity, colorMatrix
    ```

    **Skia version extended parameters** (from 5th argument onwards):

    - `width`, `height` (optional): Sprite rendering size. Defaults to original size if not specified.
    - `opacity` (optional, default `255`): Opacity. 0=fully transparent, 255=fully opaque.
    - `colorMatrix` (optional): `ref int[]` type. 4×5 color matrix (20 elements).

### ![](../assets/images/IconSK.webp)`GCREATEFROMFILE` `isRelative` Parameter
!!! summary ""

    Adds an optional third argument to GCREATEFROMFILE. When set to `1`, `filePath` is interpreted as a relative path from the current working directory instead of the program directory. If an absolute path is specified, this parameter is ignored.

!!! info "API"

    ``` { #language-erbapi }
    int GCREATEFROMFILE gID, filePath{, isRelative}
    ```

!!! warning "Note"

    EM+EE's GCREATEFROMFILE also has a third argument, but with a different meaning. In EM+EE it means "relative path from Emuera", while in the Skia version it means "relative path from the current working directory".

### ![](../assets/images/IconSK.webp)`SPRITECREATE` Offset & Target Size Parameters
!!! summary ""

    Adds 4 extended parameters to SPRITECREATE. Sprite rendering offset and target size (scaling) can now be specified.

!!! info "API"

    ``` { #language-erbapi }
    int SPRITECREATE spriteName, gID
    int SPRITECREATE spriteName, gID, x, y, width, height
    int SPRITECREATE spriteName, gID, x, y, width, height, posX, posY
    int SPRITECREATE spriteName, gID, x, y, width, height, posX, posY, destWidth, destHeight
    ```

    **Skia version extended parameters** (from 7th argument onwards):

    - `posX`, `posY` (optional, default `0`): Sprite rendering offset.
    - `destWidth`, `destHeight` (optional, defaults to source rectangle size): Sprite destination rendering size. Negative values are processed as absolute values.

### ![](../assets/images/IconSK.webp)`SETBGIMAGE` Parameter Parsing Fix
!!! summary ""

    Changed the `resourceName` parameter parsing from `FORM_STR_ANY` to typed string expression. Fixes a bug where variable arguments were treated as literal strings. See [BACKGROUND](../Reference/BACKGROUND.en.md) for details.

### ![](../assets/images/IconSK.webp)`HTML_PRINT` `display` Attribute (DotNet Sync)
!!! summary ""

    Adds `display` attribute to `<img>` tag. Extends `display` attribute for `<div>` tag.

    - `<img display="relative">` (default): Relative position
    - `<img display="absolute-lefttop">`: Top-left absolute position
    - `<img display="absolute-leftbottom">`: Bottom-left absolute position
    - `<img xpos="N">`: X coordinate for absolute positioning
    - `<div display="absolute-lefttop">` / `<div display="absolute-leftbottom">`: Extended support
    - `<div display="row">`: Row container (Skiav20+; direct child `<div>` boxes lay out left to right; child `xpos` is ignored, `ypos` is kept as a vertical offset)

### ![](../assets/images/IconSK.webp)`HTML_PRINT` `<div>` Nested Box Layout (Skiav20+)
!!! summary ""

    `<div>` supports a nested box tree (up to 4 levels within a single `HTML_PRINT` call) and enters the document flow:

    - When `height` is omitted, auto height (content line height + padding/border, aggregated with the visual bottom of child blocks including top/bottom `margin`, taking the larger value)
    - When the visual height of a relatively positioned top-level div exceeds its anchor line, placeholder rows (`max(1, ceil((boxHeight − 1) / lineHeight))`) are generated and counted in `LINECOUNT`; `CLEARLINE` consumes placeholder rows first
    - `display='row'` container: direct child `<div>` boxes lay out left to right, `gap` controls horizontal spacing (only the left value `gap.Left` applies)
    - `margin` is an outer margin (top/bottom enter placeholders; left/right affect layout and box position)
    - Between adjacent sibling boxes in a row (`gap=0`, horizontal margin=0, overlapping vertical ranges) only one single-width vertical line is drawn; transparent fallback recognizes only the exact `Color.Transparent` value (`#00000000` etc. do not fall back and the shared line is not drawn)
    - See [HTML Tag Syntax](../tutorial/html-syntax.en.md#auto-height-block-placeholder) for nesting / row / placeholders / shared borders

### ![](../assets/images/IconSK.webp)`FONTSTYLE` Underline & Strikethrough (DotNet Sync)
!!! summary ""

    Adds underline and strikethrough to the `FONTSTYLE` command bitmask.

    - Underline = `8`: Underline
    - Strikeout = `4`: Strikethrough

### ![](../assets/images/IconSK.webp)`HTML_PRINT` `<font>` Tag `size` Attribute
!!! summary ""

    Adds `size` attribute to the `<font>` tag, supporting font size specification in pixels.

    - `size='24'` or `size='24px'`: Specify font size in pixels
    - Nested `<font>` tags inherit the outer font size setting
    - See [HTML_PRINT](../Emuera/HTML_PRINT.en.md#font) for details

!!! example "Example"

    ``` { #language-erb }
    FONTSTYLE 8
    PRINTL This text has an underline
    FONTSTYLE 4
    PRINTL This text has a strikethrough
    FONTSTYLE 12
    PRINTL Underline + Strikethrough
    ```

### ![](../assets/images/IconSK.webp)`HTML_PRINT` `<font>` tag `valign` attribute
!!! summary ""

    Adds `valign` attribute to the `<font>` tag, controlling vertical alignment of text with different font sizes on the same line.

    - `valign='top'` (default): text top-aligned
    - `valign='middle'`: text vertically centered
    - `valign='bottom'`: text bottom-aligned
    - Nested `<font>` tags inherit outer `valign` setting
    - See [HTML_PRINT](../Emuera/HTML_PRINT.en.md#font) for details

### ![](../assets/images/IconSK.webp)Image Flip Logic (DotNet Sync)
!!! summary ""

    Specifying negative values for `destRect.Width`/`Height` in `SPRITECREATE` etc. automatically flips the image.

    - Horizontal flip: Negative `Width`
    - Vertical flip: Negative `Height`
    - Implemented via `canvas.Scale(sx, sy)`, also supports flipped rendering with `SKColorFilter`

### ![](../assets/images/IconSK.webp)`EXISTVAR` Extension
!!! summary ""

    Adds a second argument to `EXISTVAR`. When the second argument is non-zero, it checks for the existence of the storage cell in addition to the variable name.

### ![](../assets/images/IconSK.webp)`INITRAND`/`DUMPRAND` Decoupling from New Random Algorithm
!!! summary ""

    Removes the `UseNewRandom` check, so `INITRAND`/`DUMPRAND` always operate on the MTRandom state.

    - Original version: When `UseNewRandom=true`, `INITRAND`/`DUMPRAND` output a warning and skip
    - Skia version: Directly calls `InitRanddata()`/`DumpRanddata()`, does not affect `GetNextRand`
    - Legacy scripts using `DUMPRAND`/`RANDOMIZE`/`INITRAND` save hacks continue to work
    - **As of Skiav18.0.1**: `DUMPRAND` writes the state back to `RANDDATA`, so `DUMPRAND` → `INITRAND` save/restore works again. `UseNewRandom` now defaults to `true` (the new random is used even when `setting.json` is absent)

### ![](../assets/images/IconSK.webp)`SETANIMETIMER` Command Conversion & `GETANIMETIMER` Addition
!!! summary ""

    In EM+EE, `SETANIMETIMER` was implemented as an expression function (`FunctionMethod`) that always returns `1`. The Skia version reimplements it as a command (`AInstruction`) with no return value. Additionally, the `GETANIMETIMER` expression function is newly added to retrieve the current timer value.

!!! info "API"

    ``` { #language-erbapi }
    SETANIMETIMER time
    int GETANIMETIMER
    ```

    | Item | EM+EE | Skia Version |
    |:---|:---|:---|
    | `SETANIMETIMER` | Expression function (return: always `1`) | Command (no return value) |
    | `GETANIMETIMER` | ❌ Does not exist | ✅ Expression function (returns current timer value) |

!!! warning "Note"

    In EM+EE, `SETANIMETIMER` could be called as an expression function, but the Skia version only supports command syntax. If EM+EE ERB uses `RESULT = SETANIMETIMER(100)`, it will cause a compile error in the Skia version.

### ![](../assets/images/Iconetc.webp)`BITMAP_CACHE_ENABLE` Command Conversion
!!! summary ""

    In EM+EE, `BITMAP_CACHE_ENABLE` was implemented as an expression function (`FunctionMethod`). The Skia version reimplements it as a command (`AInstruction`) with no return value. The functionality itself is unchanged.

!!! info "API"

    ``` { #language-erbapi }
    BITMAP_CACHE_ENABLE flag
    ```

    | Item | EM+EE | Skia Version |
    |:---|:---|:---|
    | `BITMAP_CACHE_ENABLE` | Expression function (with return value) | Command (no return value) |

!!! warning "Note"

    In EM+EE, `BITMAP_CACHE_ENABLE` could be called as an expression function, but the Skia version only supports command syntax.

### ![](../assets/images/Icondotnet.webp)`SQL_CONNECTION_OPEN` Security Hardening
!!! summary ""

    Ported the convenience function `SQL_CONNECTION_OPEN` from the DotNet version to the Skia version, but fixed the DotNet version's path traversal vulnerability and PRAGMA configuration issues.

!!! info "API"

    ``` { #language-erbapi }
    SQL_CONNECTION_OPEN name
    ```

    | Item | DotNet Version | Skia Version |
    |:---|:---|:---|
    | PRAGMA settings | `journal_mode = OFF; synchronous = OFF` | `journal_mode = WAL; synchronous = NORMAL` |
    | Crash safety | ❌ Database corruption risk | ✅ Database safe even on crash |
    | `name` path validation | ❌ None (path traversal vulnerability) | ✅ Validates invalid characters and `..` |
    | DB save location | `sav/temp_db/` | `sav/sql/` |

!!! warning "Note"

    The `name` parameter is validated for invalid characters and `..`. This prevents ERB scripts from escaping the `sav/sql/` directory. In the DotNet version, `SQL_CONNECTION_OPEN "../../etc/exploit"` was possible, but the Skia version throws a `CodeEE`.

---

## New Commands & Expression Functions { #new-commands }

### ![](../assets/images/IconSK.webp)`SETIMAGELAYER` Series — Independent Image Layers
!!! summary ""

    An independent image layer system supporting depth-ordered rendering, opacity, color matrix, and scroll following. Shares a unified depth sorting pipeline with the CBG series.

    !!! info "Unified Depth Rendering Pipeline"

        SETIMAGELAYER, CBG, and escapedParts (including div) share the same depth sorting system. Three depth sources (edepth + cbgList.zdepth + idepths) are merged into a unified descending list, drawing at each depth level in the following order: ImageLayer → CBG → text → escapedParts.

        **Old behavior**: ImageLayer was drawn at Step 3 independently, escapedParts/div at Step 4 independently — two separate depth systems where div was always rendered above ImageLayer.

        **New behavior**: When SETIMAGELAYER's depth is greater than a div's depth, the ImageLayer can now render on top of the div.

    !!! info "DrawingParam_ShapePositionShift Offset"

        HTML img/shape/text have a 2–4px X-axis offset, while div backgrounds and SETIMAGELAYER have no such offset.

!!! info "API"

    ``` { #language-erbapi }
    SETIMAGELAYER spriteName, depth, x, y, width, height{, opacity, CM_ARRAY, followScroll}
    CLEARIMAGELAYER depth
    CLEARIMAGELAYER_ALL
    int EXISTSIMAGELAYER(depth)
    int GETLINEY(lineNo)
    ```

    - `depth`: Layer depth. Smaller values are drawn closer to the front
    - `opacity` (optional, default `255`): Opacity
    - `CM_ARRAY` (optional): `ref int[]` type. 4×5 color matrix (20 elements)
    - `followScroll` (optional, default `0`): `1` to follow text scroll
    - `GETLINEY`: Returns the physical Y coordinate of a line number, used to align SETIMAGELAYER layers with the text flow

!!! example "Example"

    ``` { #language-erb }
    ; Set a layer
    SETIMAGELAYER "bg_sprite", 0, 100, 200, 300, 400, 200, CM, 1
    ; Check layer existence
    IF EXISTSIMAGELAYER(0)
        CLEARIMAGELAYER 0
    ENDIF
    ; Clear all layers
    CLEARIMAGELAYER_ALL
    ```

!!! warning "Note"

    SETIMAGELAYER is only available in the Skia version. It shares a unified depth sorting pipeline with the CBG series, but layer data is managed independently.

### ![](../assets/images/IconSK.webp)`CALLSTR` Series — Dynamic Function Calls
!!! summary ""

    Calls a function name stored in a string variable. Function names can be switched dynamically. When the called function executes `RETURN`, `RESULT` is set to its argument; when it reaches the end, `RESULT` is set to `0` (same as `CALL`).

!!! info "API"

    ``` { #language-erbapi }
    CALLSTR stringVariable
    JUMPSTR stringVariable
    TRYCALLSTR stringVariable
    TRYJUMPSTR stringVariable
    TRYCCALLSTR stringVariable
    TRYCJUMPSTR stringVariable
    ```

!!! example "Example"

    ``` { #language-erb }
    #DIMS funcName = "MY_EVENT"
    CALLSTR funcName
    ; With existence check
    TRYCALLSTR funcName
    ```

### ![](../assets/images/IconSK.webp)`EVAL` / `EVALS` — String Expression Evaluation
!!! summary ""

    Evaluates an ERB expression passed as a string and returns the result.

!!! info "API"

    ``` { #language-erbapi }
    int EVAL(string{, int})
    string EVALS(string{, string})
    ```

!!! example "Example"

    ``` { #language-erb }
    PRINTVL EVAL("1 + 2 * 3")  ; → 7
    PRINTS EVALS("TOSTR(100)")  ; → "100"
    ```

### ![](../assets/images/IconSK.webp)`BITARRAY` Series — Bit Array Operations
!!! summary ""

    Functions for operating on integer arrays as bit arrays. Ideal for flag management.

!!! info "API"

    ``` { #language-erbapi }
    int BITSET(ref int[], bitIndex{, value, elementSize})
    int BITGET(ref int[], bitIndex)
    int BITTOGGLE(ref int[], bitIndex)
    int BITINDEXOFFIRST(ref int[]{, findSet})
    ```

!!! example "Example"

    ``` { #language-erb }
    #DIM flags, 10
    BITSET flags, 5       ; Set bit 5
    PRINTVL BITGET(flags, 5)  ; → 1
    BITTOGGLE flags, 5    ; Toggle bit 5
    ```

### ![](../assets/images/IconSK.webp)MAP Extension Functions (6 Added)
!!! summary ""

    Extends EM+EE's MAP functions (12) to provide a total of 18 MAP operation functions.

!!! info "API"

    ``` { #language-erbapi }
    string MAP_VALUES(mapName)
    string MAP_TOSTRING(mapName{, pairSep, kvSep})
    int MAP_FROMSTRING(mapName, str{, pairSep, kvSep})
    int MAP_MERGE(destMapName, srcMapName)
    int MAP_REMOVEIF(mapName, operator, value)
    string MAP_FINDKEY(mapName, operator, value)
    ```

!!! example "Example"

    ``` { #language-erb }
    MAP_CREATE "myMap"
    MAP_SET "myMap", "key1", "value1"
    MAP_SET "myMap", "key2", "value2"
    PRINTS MAP_VALUES("myMap")      ; → "value1,value2"
    PRINTS MAP_TOSTRING("myMap")    ; → "key1=value1,key2=value2"
    MAP_MERGE "myMap", "otherMap"
    ```

### ![](../assets/images/IconSK.webp)Math Function Extensions (Trigonometric & Rounding)
!!! summary ""

    Adds trigonometric and rounding functions to EM+EE's math functions. Provides same-name overloads for Int and Float versions.

!!! info "API"

    ``` { #language-erbapi }
    float SIN(float) / int SIN(int)
    float COS(float) / int COS(int)
    float TAN(float) / int TAN(int)
    float ASIN(float) / int ASIN(int)
    float ACOS(float) / int ACOS(int)
    float ATAN(float) / int ATAN(int)
    int FLOOR(float) / float FLOOR(float)
    int CEIL(float) / float CEIL(float)
    int ROUND(float) / float ROUND(float)
    ```

### ![](../assets/images/IconSK.webp)`HTML_PRINTC` / `HTML_PRINTLC` — Right/Left-Aligned HTML Output
!!! summary ""

    Outputs HTML strings right-aligned or left-aligned. Pixel-precise alignment even with proportional fonts.

!!! info "API"

    ``` { #language-erbapi }
    HTML_PRINTC htmlString {, cellWidth}
    HTML_PRINTLC htmlString {, cellWidth}
    ```

### ![](../assets/images/IconSK.webp)`SPRITECREATEFROMFILE` — Create Sprite from File
!!! summary ""

    Creates a sprite directly from an image file. Generates sprites without going through a Graphics buffer (GCREATE).

!!! info "API"

    ``` { #language-erbapi }
    int SPRITECREATEFROMFILE spriteName, filePath{, x, y, width, height}
    ```

### ![](../assets/images/Icondotnet.webp)`G_POLYGON` Series — Polygon Drawing
!!! summary ""

    Ported from the DotNet version. Draws and fills polygons. Only available in SkiaSharp mode (CodeEE in GDI mode).

!!! info "API"

    ``` { #language-erbapi }
    G_POLYGON_DRAW gID
    G_POLYGON_FILL gID
    G_POLYGON_POINT_ADD gID, x, y
    G_POLYGON_POINT_CLEAR gID
    ```

### ![](../assets/images/IconSK.webp)`TEXT_BGC_ON` / `TEXT_BGC_OFF` — Text Background Color Control
!!! summary ""

    Controls the display/hide of text background color.

!!! info "API"

    ``` { #language-erbapi }
    TEXT_BGC_ON
    TEXT_BGC_OFF
    ```

    - Lines inside a filled `div` (`color` attribute with non-zero alpha) do not draw the `TEXT_BGC` line background on top (Skiav19.0.1+; divs without a fill / alpha 0 and ordinary lines are unchanged). See [TEXT_BGC](../Reference/TEXT_BGC.en.md)

### ![](../assets/images/IconSK.webp)SQL Parameterized Queries
!!! summary ""

    Parameterized queries for SQL injection prevention.

!!! info "API"

    ``` { #language-erbapi }
    string SQL_ESCAPE(str)
    SQL_P_EXECUTE_NONQUERY query, arg0, arg1, ...
    SQL_P_EXECUTE_READER query, arg0, arg1, ...
    long SQL_P_EXECUTE_SCALAR_LONG query, arg0, arg1, ...
    string SQL_P_EXECUTE_SCALAR_STRING query, arg0, arg1, ...
    float SQL_P_EXECUTE_SCALAR_FLOAT query, arg0, arg1, ...
    ```

    - Safe query execution using `@0`, `@1`, ... placeholders

### ![](../assets/images/IconSK.webp)`STRICT_FONT_FALLBACK` — Strict Font Fallback
!!! summary ""

    Enables strict font fallback mode.

---

## DotNet Sync Features { #dotnet-sync }

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)GETCSVNOBY* Name Reverse Lookup
!!! summary ""

    Reverse lookup of character number by NAME/NICKNAME/CALLNAME/MASTERNAME. O(1) search, returns `-1` if not found.

!!! info "API"

    ``` { #language-erbapi }
    int GETCSVNOBYNAME(str)
    int GETCSVNOBYNICKNAME(str)
    int GETCSVNOBYCALLNAME(str)
    int GETCSVNOBYMASTERNAME(str)
    ```

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)`MATCHALL` / `MATCHALLEX` Full Search
!!! summary ""

    Full array search. Redesigned from DotNet version's command format to expression functions. Does not pollute RESULT.

!!! info "API"

    ``` { #language-erbapi }
    int MATCHALL(var, value{, beg, end{, outArr}})
    int MATCHALLEX("varName", value{, beg, end{, outArr}})
    ```

    - Return value: Match count
    - `outArr` (optional): Array to store matched indices (0-based)

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)Preload Byte-Level Cache
!!! summary ""

    Preloads ERB/CSV files into memory at startup. Reads from cache via `EraStreamReader.OpenOnCache()`, avoiding disk IO. After compilation finishes, `Preload.ClearAndCompact()` releases the source cache (one compacting LOH GC) and re-reads from disk on demand (v16.6.14; measured on eraTW: title-screen working set 1.08 GB → 0.67 GB). v21.0+: lazy directories listed in `lazyloading.cfg` are skipped during startup preload, and uncached files are read from disk on first use.

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)Stopwatch High-Precision Timing
!!! summary ""

    Migrates `SpriteAnime`/`SpriteAnimated` animation frame timing from `DateTime.Now` to `Stopwatch.GetTimestamp()`. Eliminates system clock precision limitations (~15ms), improving animation frame rate stability.

### ![](../assets/images/IconSK.webp)Variable Write Watch
!!! summary ""

    Adds "Start Watch / Stop Watch and Print Report" buttons to the debug window's variable watch tab. Records every ERB script write (variable, new value, function, file:line) to the watch-listed variables during the watch session. Details go to `debug\var_write.log` (statistics only after 100,000 entries); a summary report is printed to the console on stop. Covers single assignments (`=` / `+=` etc.), `VARSET` / `CVARSET`, and array literal assignments; the debug window's own writes (lock write-back, value-cell assignment, manual console assignment) are excluded automatically; associative arrays and string subscripts are not yet supported, with skip reasons shown explicitly at watch start. Ticking "Record call stack", or passing `stack` to the CLI `watch` command, expands the location field into an inline call stack of up to 20 frames (inside out) in the same format used by print watch (v15.1.0).

---

## Stability Fixes { #stability-fixes }

| Fix | Description |
|:---|:---|
| TOINT boundary fallback | Protective fallback for [TOINT extension](#variables) accepting Float: invalid input returns 0 instead of crashing |
| METHOD_Instruction Float branch | Consistency fix for [Float type](#variables): original only had Integer/String branches, Float function result was lost when called as command; Skia adds Float→RESULTF branch |
| MainWindow null check | No crash on operations before engine initialization |
| PrintStringBuffer empty check | No out-of-range access on empty output lines |
| SKPaint using resource release | Added missing `using var` |
| ColorMatrix GDI+→SkiaSharp fix | Column-major→row-major layout, translation component\*255f |
| OpenGL context loss crash | Auto-fallback in dual-GPU/virtual machine environments |
| DIV button hit-test fallback | Boundary protection for [DIV rendering optimization](#skia-sharp): O(1) positioning assumes uniform line height; multi-line content breaks index mapping, falls back to linear traversal to preserve click usability |
| SQL_CONNECTION_OPEN security fix | Stability dimension of [security hardening](#changed-commands): path traversal blocking, connection leak fix, PRAGMA OFF→WAL preventing crash corruption |
| ALS many-to-one mapping fix | When multiple aliases in system variable ALS files point to the same index, original version reported error and skipped; changed to checking alias name duplication, allowing multiple aliases → same index |
| ERD system ALS alias support | User-defined variables (`#DIM`) CSV files now support corresponding `.als` alias files, aliases injected into `erdNameToIntDics` dictionary |
| Debug window custom function evaluation fix | `console.IsRunning=False` during WaitInput caused `runScriptProc` to exit without executing function body; added `forceRunning` flag in `GetValue` to bypass check; clear residual `MethodReturnValue` preventing unrelated HTML string returns; fixed NRE from `currentLine=null` after `ReturnF`; fixed `ScopeOut` leak in `GetValue` failure path and `currentLine` residual in success path |

---

## Feature Comparison { #feature-comparison }

| Feature | EM+EE | Skia Version | Notes |
|:---|:---:|:---:|:---|
| Rendering | GDI+ | SkiaSharp | Cross-platform support |
| Floating-point | ❌ | ✅ Float type | RESULTF/LOCALF/ARGF |
| Dynamic function call | ❌ | ✅ CALLSTR series | Function name via string variable |
| String expression evaluation | ❌ | ✅ EVAL/EVALS | Runtime expression evaluation |
| Bit array | ❌ | ✅ BITARRAY series | Ideal for flag management |
| MAP functions | 12 | 18 | 6 added |
| SQL | Basic | XML integration+parameterized | Import/export/safe queries |
| Math functions | Basic | Trigonometric+rounding | SIN/COS/TAN etc. |
| Right/left-aligned HTML output | ❌ | ✅ HTML_PRINTC/LC | |
| File→sprite | ❌ | ✅ SPRITECREATEFROMFILE | No GCREATE needed |
| Image layers | CBG only | ✅ SETIMAGELAYER series | depth/opacity/color matrix |
| Rendering control | ❌ | ✅ ANIMETIMER/TEXT_DRAWING_MODE/SKIA_QUALITY | |
| Polygon drawing | ❌ | ✅ G_POLYGON series | Ported from DotNet, SkiaSharp mode only |
| Text decoration lines | ❌ | ✅ Underline/Strikethrough | FONTSTYLE extension |
| Text background color control | ❌ | ✅ TEXT_BGC_ON/OFF | |
| Rendering backend | ❌ | ✅ Auto/OpenGL/CPU | |
| Reference parameters | Arrays only | ✅ Element ref+OUT | #REF/#REFF/OUT added |
| CBGSETSPRITE extension | Basic | ✅ Scale/opacity/CM | |
| SPRITECREATE extension | Basic | ✅ Offset/target size | |
| Image flip | ❌ | ✅ Flip with negative size | |
| Audio | Playback only | SoundTouch | Tempo/pitch change |
| Loading | Full | Lazy+Preload | For large-scale games |
| Function arguments | Fixed-length | VARIADIC ARG/ARGS/ARGF | Variable-length arguments |
| SELECTCASE | Linear scan | Jump table optimization | O(n) → O(1) |
| CSV reverse lookup | None | GETCSVNOBY* 4 functions | DotNet origin |
| Array full search | MATCH count only | MATCHALL/MATCHALLEX | DotNet origin, redesigned |
| Resource management | None | ✅ RM_ series/LRU cache | |
| Fullscreen mode | ❌ | ✅ F11 | Auto-show toolbar |
| Error handling events | ❌ | ✅ BEFORE_THROW/BEFORE_ERROR | Script-level exception interception |
| ALS aliases | System vars only | ✅ User vars + many-to-one mapping | ERD system extension |

## History and Development Background

This project was originally aimed at keeping up with EM+EE updates in the [CRER/emuera.em](https://gitlab.com/CRER/emuera.em) project, a lazyloading variant that had been in long-term development hiatus.

The CRER version claimed to have updated its kernel to EE47, but it was found that the ports of both EE46 and EE47 were incomplete. One reason was that EM+EE had undergone major refactoring of namespaces and file architecture across several versions starting from EE46, making it extremely difficult for derivatives to keep up with upstream updates.

After that, the developer made various feature optimizations, bug fixes, and feature additions.

Subsequently, the developer undertook the merge of the `ee+em/VVII-SkiaSharp` branch from the EM+EE repository. Although both projects use the SkiaSharp library, their rendering architectures are completely different — this is not because the developer was unwilling to reuse VVII's code, but because both EM+EE and this project had each introduced a large number of rendering-related new features, making architectural restructuring inevitable.

It should also be noted that Skia's SQL system was developed completely independently. The developer got the idea to develop this function series after seeing eraMS, which uses the Emuera DotNet engine, utilizing SQL series functions. During development, the DotNet source code could not be found; only release information on anonymous boards was available, and it was mistakenly assumed to be MGT's proprietary engine. It was not until compiling this document that the developer discovered VVII's SkiaSharp variant was the DotNet variant, which already contained an SQL system implementation.

SkiaX is an Android Xamarin engine developed with the Skia variant's logic as its kernel, with its framework ported from [Future-R/XEmuera](https://github.com/Future-R/XEmuera).

However, similarly, because the two kernel engines have undergone fundamental changes at the rendering level — the original XEmuera kernel only supported the Emuera base, and was later gradually adapted by CKRainbow and Future-R to support EM+EE kernel rendering logic — apart from the framework, page navigation, and touch interaction logic being consistent with XEmuera, the rendering implementation is almost entirely different.
