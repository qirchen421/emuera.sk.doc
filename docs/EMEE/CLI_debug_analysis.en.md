---
---

# CLI Options and AnalysisMode Compilation Check

> The command-line interface of EM+EE (including the Skia variant), implemented with `System.CommandLine`:
> **AnalysisMode** `.ERB` compile checking and the `--CliDebug` agent-driving protocol.
> Implementation: `Program.cs` (`Main`), `Runtime/Script/Process.cs`,
> `Runtime/Script/Loader/ErbLoader.cs`, `Runtime/Script/Data/ParserMediator.cs`, `UI/CliDebug/CliDebugHost.cs`.
> The AnalysisMode specification on this page applies to **Skiav20.1.0 and later** (arguments, output, and exit codes differ from the old analysis mode).

## Command-line options

| Option | Description |
|---|---|
| `--ExeDir <dir>` | Launch the Era in the given folder (working directory) |
| `-Debug` (`-debug`/`-DEBUG`) | Debug mode |
| `-GenLang` | Generate language-file template |
| `--analysis-all` | **Full compile check**: recursively targets every `.erb` under `<ExeDir>\ERB` (for one-off audits; daily use passes concrete `.ERB` files as positional arguments) |
| **Positional `<file.ERB>...`** | **AnalysisMode**: `.ERB` files to compile-check (one or more). Directories are rejected (exit code 2) |
| `--CliDebug` | **CLI debug mode**: stdin/stdout JSON Lines protocol for agent driving (implies `-Debug`); modal dialogs are converted to stdout events |

## AnalysisMode (target-file compile check)

Passing positional `.erb` files or `--analysis-all` sets `Program.AnalysisMode = true` (both can be combined).

```bat
REM Single / multiple files
Emuera.exe --ExeDir "D:\game" "D:\game\ERB\M_KOJO_KX_event.ERB" ["D:\game\ERB\SHOP.ERB" ...]
REM One-off full check
Emuera.exe --ExeDir "D:\game" --analysis-all
```

1. **Two-stage parsing**: stage 1 collects only the label skeleton of all `.erb` under `<ErbDir>` (no function-body argument AST, no lazy-loading table read/write). After `labelDic.Initialized = true`, stage 2 parses **only the full function bodies of target files** via `ParseFunctionWithCatch`. Non-target files are not parsed and their warnings are filtered out.
2. **Compile settings**: AnalysisMode forces `DebugMode = true` (`[IF_DEBUG]` blocks, `;#;` lines, and debug-instruction argument parsing take effect) and does not enable `CliDebugMode`. It skips `debug.config` loading, `debug/` creation, and per-tag output.
3. **Structured diagnostics**: `ParserMediator` collects warnings filtered to target files into a dedicated list (bypassing the display buffer, so no `MaxLog` FIFO truncation), writing identical lines to `<ExeDir>\Analysis.log` (UTF-8 without BOM) and stdout. Line format: `警告Lv{level}:{file}:第{line}行:{mes}` (fatal: `错误:{file}:第{line}行:{mes}`). Stdout ends with `ANALYSIS_RESULT: targets={N} lv1={a} lv2={b} lv3={c} errors={d} rc={rc} elapsed_ms={ms}`. Phase timings go to stderr as `ANALYSIS_PHASE: init_ms=… stage1_ms=… stage2_ms=… write_ms=… total_ms=…`.
4. **Exit codes and automatic exit**: `rc=0` = no Lv2/Lv3/errors (Lv1 listed but non-blocking), `rc=1` = any Lv2/Lv3/errors, `rc=2` = fatal argument/initialization error (reason on stderr, no dialog). After flushing it calls `Environment.Exit(rc)`; no title wait, no key wait, no MessageBox. Passing `--CliDebug` by mistake still runs as AnalysisMode and exits instead of waiting on the stdin protocol.
5. **Undefined-function detection**: undefined `CALL` / `CALLF` / expression functions produce Lv2 warnings with the file and line. The old "baseline diff / stock-warning exemption" policy is retired (diagnostics are filtered to target files and judged under normal parse semantics).

## --CliDebug (agent-driving protocol)

JSON Lines on stdin/stdout: on startup `{"type":"hello","protocol":1,...}` → `{"type":"ready"}`,
then `{"type":"out","text":...}` (console output stream), command responses
`{"type":"result","id":...}` / `{"type":"error",...}`, and `{"type":"exit"}` on shutdown.

| Command | Purpose |
|---|---|
| `input` / `click` / `key` | Send input / click buttons / send keys |
| `debug` (`expr`) | Evaluate a debug expression |
| `watch` / `trace` | Variable watch / execution trace |
| `screen` / `state` / `buttons` | Screen / state / selectable buttons |
| `log` | Fetch the console log |
| **`quit`** | **Clean exit** (guarantees log flush) |

> `--CliDebug` is an interactive debugging host, not a compile-check entry point (use AnalysisMode above for checks). Exit via `{"cmd":"quit","id":N}` or stdin EOF.

## See also

- Lazy-loading mechanism and startup-log coverage: engine knowledge base `lazyloading/`
- Implementation: `Program.cs` (option parsing, target-set validation), `Process.cs` (two-stage `RunAnalysisMode` / `FinishAnalysis`),
  `ErbLoader.cs` (`LoadErbAllForAnalysis` / `ParseFunctionForAnalysis`), `ParserMediator.cs` (structured diagnostic collection), `UI/CliDebug/CliDebugHost.cs` (protocol)
