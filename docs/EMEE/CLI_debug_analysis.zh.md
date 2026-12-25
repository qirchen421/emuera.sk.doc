---
---

# CLI 启动选项与 AnalysisMode 编译检查

> EM+EE（含 Skia 变体）基于 `System.CommandLine` 实现的命令行接口、**AnalysisMode** 的 `.ERB` 编译检查、
> 以及 `--CliDebug` agent 驱动协议的说明。
> 实现正本＝`Program.cs`（`Main`）／`Runtime/Script/Process.cs`／`Runtime/Script/Loader/ErbLoader.cs`／`Runtime/Script/Data/ParserMediator.cs`／`UI/CliDebug/CliDebugHost.cs`。
> 本页 AnalysisMode 规格适用于 **Skiav20.1.0 及之后**（与旧版解析模式的参数、输出、退出码不同）。

## 命令行选项

| 选项 | 说明 |
|---|---|
| `--ExeDir <dir>` | 启动指定文件夹的 Era（工作目录） |
| `-Debug`（`-debug`/`-DEBUG`） | 调试模式 |
| `-GenLang` | 生成语言文件模板 |
| `--analysis-all` | **全量编译检查**：固定递归检查 `<ExeDir>\ERB` 下全部 `.erb`（一次性审查用；日常请用位置参数传目标 `.ERB` 文件） |
| **位置参数 `<file.ERB>...`** | **AnalysisMode**：待编译检查的 `.ERB` 文件（1 个或多个）。不接受目录参数（退出码 2） |
| `--CliDebug` | **CLI 调试模式**：stdin/stdout 的 JSON Lines 协议，供 agent 驱动（隐含 `-Debug`）；模态对话框转为 stdout 事件 |

## AnalysisMode（目标文件编译检查）

给任意位置参数（`.erb`，大小写不敏感）或 `--analysis-all` 即 `Program.AnalysisMode = true`（可叠加）。

```bat
REM 单文件／多文件
Emuera.exe --ExeDir "D:\game" "D:\game\ERB\M_KOJO_KX_イベント.ERB" ["D:\game\ERB\SHOP.ERB" ...]
REM 一次性全量
Emuera.exe --ExeDir "D:\game" --analysis-all
```

1. **两阶段解析**：阶段 1 扫描 `<ErbDir>` 下全部 `.erb` 只收标签骨架（不建函数体参数 AST、不读写懒加载表）；`labelDic.Initialized = true` 后，阶段 2 仅用 `ParseFunctionWithCatch` 解析**目标文件的全部函数体**。非目标文件不解析且其告警被过滤。
2. **编译设置**：AnalysisMode 强制 `DebugMode = true`（`[IF_DEBUG]` 块、`;#;` 行、调试指令参数解析生效），不启用 `CliDebugMode`；跳过 `debug.config` 加载、`debug/` 创建与逐标签日志。
3. **结构化诊断**：`ParserMediator` 将告警按目标文件过滤收进专用列表（不经显示缓冲，不受 `MaxLog` FIFO 截断），写 `<ExeDir>\Analysis.log`（UTF-8 无 BOM）与 stdout 同一批诊断行：`警告Lv{level}:{file}:第{line}行:{mes}`（致命 `错误:{file}:第{line}行:{mes}`）。stdout 末尾一行 `ANALYSIS_RESULT: targets={N} lv1={a} lv2={b} lv3={c} errors={d} rc={rc} elapsed_ms={ms}`；阶段耗时写 stderr `ANALYSIS_PHASE: init_ms=… stage1_ms=… stage2_ms=… write_ms=… total_ms=…`。
4. **退出码与自动退出**：`rc=0`＝无 Lv2/Lv3/errors（Lv1 列出但不阻断）、`rc=1`＝存在任一 Lv2/Lv3/errors、`rc=2`＝参数/初始化致命错误（stderr 写原因，不弹窗）。Flush 后 `Environment.Exit(rc)`，不进入标题等待、不弹 `MessageBox`、不等按键；误带 `--CliDebug` 也按 AnalysisMode 自动退出，不进 stdin 协议等待。
5. **未定义函数检测**：`CALL`／`CALLF`／表达式内未解析函数均产出带文件与行号的 Lv2 告警。旧「基线 diff／存量告警豁免」口径废止（诊断只针对目标文件，按正常解析语义判定）。

## --CliDebug（agent 驱动协议）

stdin/stdout **JSON Lines**：启动输出 `{"type":"hello","protocol":1,...}` → `{"type":"ready"}`，
此后 `{"type":"out","text":...}`（控制台输出流）、命令应答 `{"type":"result","id":...}`／
`{"type":"error",...}`，退出时 `{"type":"exit"}`。

| 命令 | 功能 |
|---|---|
| `input` / `click` / `key` | 输入／点按钮／发键 |
| `debug` (`expr`) | 调试表达式求值 |
| `watch` / `trace` | 变量监视／执行轨迹 |
| `screen` / `state` / `buttons` | 画面／状态／可选项 |
| `log` | 取控制台日志 |
| **`quit`** | **干净退出**（保证日志刷盘） |

> `--CliDebug` 是交互调试宿主，不是编译检查入口（检查请走上面的 AnalysisMode）。退出用 `{"cmd":"quit","id":N}` 或关闭 stdin。

## 相关

- 懒加载机制与启动日志覆盖面：引擎知识库 `lazyloading/`
- 实现：`Program.cs`（选项解析、目标集合校验）、`Process.cs`（两阶段 `RunAnalysisMode`／`FinishAnalysis`）、
  `ErbLoader.cs`（`LoadErbAllForAnalysis`／`ParseFunctionForAnalysis`）、`ParserMediator.cs`（结构化诊断收集）、`UI/CliDebug/CliDebugHost.cs`（协议）
