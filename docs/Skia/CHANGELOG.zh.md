# Changelog

All notable changes to Emuera-SKIA will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [21.0.0] — 启动读取性能优化（懒加载表 O(1) 去重／Preload 跳过懒目录／rename 正则前置）；RPK 扩展 `game.pak`（`ERB/`、`bad/` 入包、懒表包内版本、`LOADTEXT` 包回退）

### 新增

- **游戏包 `game.pak`（RPK 二期）**：资源包能力从 `resources/` 扩展到 `ERB/` 与 `bad/`。`resources.pak`／`resources.zip` 之外可再加载 `game.pak`／`game.zip`（双槽；v2 索引每条目保存 `version = (crc32 << 32) | length`）。同名文件磁盘优先、包只补缺口；`ERATW_FORCE_PAK=1` 强制查包。可把 `ERB/` 与 `bad/` 收进 `game.pak` 分发而无需解压（解压也可运行）
- **懒加载表包内版本**：懒加载表的校验与写表从仅看磁盘 mtime 扩展为磁盘 mtime ｜ 包内条目 version；换新 `game.pak` 只重读真正改动的懒文件（不触发全表失效）。`lazyloading*.bin` 表格式与 `LAZY_VERSION=1` 不变
- **`LOADTEXT` 包回退**：字符串参数 `LOADTEXT` 的相对路径按 cwd → `Program.ExeDir` 顺序查磁盘，均未命中时从包读取（`bad/bad_apple*.txt` 6,572 帧可不解压直接播放）；整数参数 `LOADTEXT`（存档文本）与 `SAVETEXT` 不变
- **无头入口包态支持**：`Emuera.Headless` 启动目录检查也参照包，磁盘无 `ERB/`、仅有 `game.pak` 的布局也能启动

### 变更

- **启动读取优化**：
  - 懒加载表构建的重复检查由线性扫描改为按文件名缓存（O(1)）；表加载 1.47~2.16 秒 → 0.21~0.34 秒，内容与格式不变
  - `Preload` 启动时跳过 `lazyloading.cfg` 指定的懒目录，不再整读解码约 196 MB 懒目录（未缓存文件在首次引用时从磁盘读）；`File:Preload:End` 1.14~1.74 秒 → 0.21~0.25 秒，启动峰值工作集约 −426 MB（eraTW 实测）
  - rename 替换正则增加前置判定：仅当行内含 `[[` 与 `]]` 才进入正则（正则与替换逻辑不变，进入正则行 −99.11%）
  - 编译结束仍保留原 `ClearAndCompact`（弱化方案稳态内存 +127~160 MB，未采用）
- **包态路径统一**：文件枚举、版本获取等汇总到统一虚拟文件层（磁盘枚举＋包内条目的并集，包专属条目按相对路径排序）；磁盘↔包切换时因版本体系不同会一次性重建全表后稳定（正常行为）

### 修复

- 修复磁盘无 `ERB/` 目录、仅有 `game.pak` 时 `Emuera.Headless` 以退出码 2 无法启动的问题

### 验证（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／977 warning（与 Skiav20.1.0 基线一致）；`Emuera.Headless` Debug 0 error／23 warning；`EncodingHandler.Tests` 305 passed／0 failed
- 无包回归：`已记录 2596`、解析计数 705337/28090/9284、懒表两件与基线逐字节一致、枚举 9877 项逐项一致。包态（真 `game.pak` 11,929 条＝ERB 5,357＋bad 6,572）：首次 BuildTable 2596 项＝ZIP CRC/长度、二次 Loaded；改 1 个懒文件仅 1 项 Changed，改 eager 文件不动表；混合态磁盘优先、`ERATW_FORCE_PAK=1`、`bad/bad_apple*.txt` 6,572/6,572 与磁盘逐字符一致、CP932／UTF-8 BOM／缺失 `""`／整数型 `LOADTEXT`·`SAVETEXT` 均验
- `dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` 产物 23,813,980 B、`ProductVersion = 1824+v24+EMv18+EEv56+Skiav21`
- 桌面实机由用户确认通过；未验：`@BADAPPLE` 6,572 帧完整播放与帧耗时（抽样＋真包全量直读替代）、`ERATW_FORCE_PAK=1` 完整启动（包内未含 `plugins/`，环境限制）
- **Android（SkiaX）**：内核已同步 Skiav21；**Android 版本**：`0.85.1` → `0.86.0`（versionCode 86 → 87）；APK 已构建并由用户实机确认通过

## [20.1.0] — AnalysisMode 单/多文件编译检查重构（两阶段索引＋目标函数体解析；结构化诊断直写 `Analysis.log`／stdout；`--analysis-all`）

### 新增

- **位置参数 `.ERB` 编译检查（AnalysisMode）**：`Emuera.exe --ExeDir <dir> <目标1.ERB> [...]` 只编译指定的 1～多个文件（扩展名不区分大小写；相对路径按 cwd、再按 `--ExeDir` 解析并规范化去重）；目录位置参数默认拒绝（stderr＋`rc=2`，提示传具体文件或显式 `--analysis-all`）。新增 `--analysis-all`：固定递归 `<ExeDir>\ERB` 下全部 `.erb`（不受 `SEARCH SUBFOLDERS` 影响），可单独使用或与位置参数叠加。
- **结构化诊断与稳定输出**：AnalysisMode 下 `ParserMediator` 把告警按目标文件过滤后收进专用列表（不经显示缓冲，避开 `MaxLog` FIFO 截断），写 `<ExeDir>\Analysis.log`（UTF-8 无 BOM）与 stdout，两处诊断行逐行一致：`警告Lv{level}:{file}:第{line}行:{mes}`（致命 `错误:{file}:第{line}行:{mes}`）。stdout 末尾一行 `ANALYSIS_RESULT: targets={N} lv1={a} lv2={b} lv3={c} errors={d} rc={rc} elapsed_ms={ms}`；阶段耗时写 stderr `ANALYSIS_PHASE: init_ms=… stage1_ms=… stage2_ms=… write_ms=… total_ms=…`。
- **退出码 0/1/2 并自动退出**：`rc=0`＝无 Lv2/Lv3/errors（Lv1 完整列出但不阻断）；`rc=1`＝存在任一 Lv2/Lv3/errors；`rc=2`＝参数/用法错误或初始化致命错误（stderr 提示，不弹窗）。诊断写完并 Flush 后 `Environment.Exit(rc)`，不进入标题等待、不弹 `MessageBox`、不等按键；误带 `--CliDebug` 也不会进入 stdin JSON Lines 协议等待。
- **未定义函数诊断覆盖**：`CALL` 未定义在 `setJumpTo` 直接产出带所在行位置的 Lv2 告警（不再只累计 `warningDic` 静默丢失）；`CALLF` 未定义统一为本地化完整消息；表达式内未解析函数在 `ExpressionParser` 直接产出带当前行位置的 Lv2 告警（仍返回 `NullTerm(0)`）。

### 变更

- **两阶段解析**：阶段 1 对 `<ErbDir>` 下全部 `.erb` 调 `loadErb(..., isLazyLoading:false)` 收全量标签骨架（不建函数体参数 AST、零懒加载表读写、不写 `lazyloading*.bin`）；阶段 1.5 置 `labelDic.Initialized=true` 并清 `tempDic`；阶段 2 只对目标文件的全部 `FunctionLabelLine` 调 `ParseFunctionWithCatch`（不受 `Depth`/`IgnoreUncalledFunction`/`useCallForm` 限制）。跨文件/懒目录命令标签可解析，非目标文件不解析且其告警被过滤。
- **AnalysisMode 强制 `DebugMode=true`（但不启用 `CliDebugMode`）**：`[IF_DEBUG]` 块、`;#;` 调试行与调试指令参数解析均参与检查；AnalysisMode 下跳过 `debug.config` 加载与 `debug/` 目录创建，不打印 `Loading...`／逐标签 `@NAME` 刷屏。

### 修复

- 消除旧 AnalysisMode 因 `LabelDictionary.Initialized=false` 产生的假阳性（旧全树 11,012 条告警中 ≥99.6%）、`CALL` 未定义静默黑洞与 `Analysis.log` 经显示缓冲 FIFO 截断（曾丢最早 1,013 条）；参数错误不再弹 `MessageBox` 后以 `rc=0` 退出。

### 验证（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／978 warning（与 Skiav20.0.1 基线一致）；`Emuera.Headless` Release 0 error／23 warning；`dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` 产物 `ProductVersion = 1824+v24+EMv18+EEv56+Skiav20.1.0`。`%TEMP%` 独立快照实测：正控 4 组 `rc=0`、0 诊断；负控 N1/N2/N2b/N4/N5/N7 全部 `rc=1` 命中正确文件/行号（N7 覆盖 `[IF_DEBUG]` 与 `;#;`），U1–U3 `rc=2` 无弹窗、U4 误带 `--CliDebug` 自动退出；目标隔离成立；`--analysis-all` 4525 目标 `lv2=0`（`SELECTCASE` 旧 871→0、`MAKE_STR`/`MAKE_INT` 旧 6,154→0）；非 AnalysisMode 无头 `layout_log` PASS；`Analysis.log` 与 stdout 诊断逐行一致（含 60 条样本）。未验：桌面 GUI 实机长时间回归、Android 实机/APK。

## [20.0.1] — 修复历史行满 `MaxLog` 时块占位预约失效（盒高丢失／后续块重叠）

### 修复

- **历史行满 `MaxLog` 时块占位预约失效**：`addRangeDisplayLine` 追加行批次时，若 `displayLineList.Count` 已达 `Config.MaxLog`，`addDisplayLine` 每追加一行即淘汰头部一行，循环结束 `Count` 仍等于 `startIdx`，`ApplyBlockPlaceholderReservation(startIdx)` 因 `Count <= startIdx` 提前返回 ⇒ 相对定位顶层 div 的块占位行未物化，后续块上移重叠（实测历史行 1500 满时样式二切回传统界面再切回样式二，QOL 页 `rows` 仅 10 而非 36）。修复：循环前记录 `deletedLines` 基线，循环后按实际淘汰数折算 `max(0, startIdx - evicted)` 作有效起点；`MaxLog` 未满时 `evicted = 0`，行为不变。仅影响 HTML `<div>` 块占位预约（Skiav20+），不涉 ERB 语法、存档、EWP 协议。
- **SkiaX（Android）**：`feature/xamarin` 同步内核修复，SkiaX 独立副本 `Emuera.Xamarin/Platform/GameView/EmueraConsole.Print.cs` 同修；**Android 版本**：`0.85.0` → `0.85.1`（versionCode 85 → 86，对应内核 Skiav20.0.1）。

### 验证（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／978 warning（与基线一致）；`Emuera.Headless` Release 0 error；`dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` 产物 `ProductVersion = 1824+v24+EMv18+EEv56+Skiav20.0.1`；无头对照（`MAX HISTORY LOG LINES:80` 满历史夹具）修前 `rows=10`／snapshot 610 行，修后 `rows=36`／snapshot 636 行（与 1500 配置一致）；SkiaX `Emuera.Xamarin.Core` 双 TFM 构建 0 error。未验：桌面 GUI 实机、Android 实机/APK。

## [20.0.0] — HTML `<div>` 嵌套盒布局（嵌套盒树／自动高度／块占位／横排相邻边框共享）；无头入口默认调试模式与 `time.log` 修复

### 新增

- **HTML `<div>` 嵌套盒树（E2-1）**：单次 `HTML_PRINT` 提交内支持 `<div>` 嵌套（根＝第 1 层，最多 4 层；超限 `NestedTag`，多余 `</div>` `UnexpectedCloseTag`，帧尾未闭合 `TagIsNotClosed`，缺 `width` `NotSetAttribute`）。嵌套子盒的 `xpos`/`ypos` 相对父内容框定位。
- **自动高度与块占位**：省略 `height` 时自动撑高（内容行数×行高＋padding/border，并与子块视觉底（含上下 `margin`）汇总取大值）；相对定位顶层 div 的视觉高进入文档流，占位行 `max(1, ceil((盒高 − 1) / 行高))` 计入 `LINECOUNT`（`CLEARLINE` 先消化占位行；等待输入前物化为空文本逻辑行）；旧 `HTML_PRINTL_ROWS` 补空行写法逐行等价。
- **`display='row'` 横排容器与 `gap`**：直接子 `<div>` 按文档顺序自左向右并排（子盒 `xpos` 忽略、`ypos` 保留纵向偏移）；新增 `gap`（1～4 值解析同 `margin`，横向间距只用左值 `gap.Left`；`gap > 0` 时相邻子盒不共享边框）。
- **横排相邻边框共享（E2-2）**：`display='row'` 容器内相邻直接兄弟盒（`gap.Left==0`、相邻水平 margin 为 0、竖区间重叠）的中间竖边只画一条（宽/色取较宽侧、等宽取左；非持有侧仅在重叠区让位）；透明回退只识别 `Color.Transparent` 精确值（`#00000000` 等其它 alpha=0 不回退、共享线不画）。
- **EWP 与旧前端兼容**：`spans.children` 递归输出嵌套 div（≤4 层，共享边子盒可选 `shared`）；旧 FE `legacy.line` 对嵌套/row 行走扁平回退（单层旧 div 逐字节不变）。
- **无头入口默认调试模式（WF-5 E1）**：独立无头入口 `Emuera.Headless` 默认 `DebugMode=true`（`[IF_DEBUG]`／`;#;`／`IS_DEBUG()`／`DEBUGPRINT*` 生效），与桌面 `--ewp-headless` 对齐；桌面 GUI 行为不变。
- **Android 0.85.0 端同步（SKIAX-1）**：SkiaX 独立副本同步 E2 div 能力（盒树／自动高度／块占位／row／共享边／`gap`）与 `IsInsideDiv` 行内绘制适配；**Android 版本**：`0.84.0` → `0.85.0`（versionCode 84 → 85，对应内核 Skiav20）；Android 实机待验证。

### 变更

- **`margin` 改为 CSS 式盒外距（Changed）**：由「向内挤占、从内容宽扣减」改为盒外距（上下进入块占位、左右影响并排与盒位置）；生产 ERB 无 `margin=` 用法，仓外脚本需按新语义核对。

### 修复

- **加载耗时日志 `time.log` 恒为 0 字节（WF-5 E2）**：`EmueraConsole.Initialize` 中原在 `if (Config.DisplayReport)` 块内即释放且未 Flush 的文件流改为方法级生命周期，并以 `try/finally` Flush/Dispose（覆盖 `process.Initialize` 失败早退与异常路径）；`DISPLAY LOADING REPORT:YES` 下正常写出 `Init:Start`…`Init:End`。

### 验证（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／978 warning（与干净基线一致）；桌面实机冒烟 SMOKE-1 37 用例 36 PASS＋1 观察（透明边限制，不承诺）、0 FAIL；无头夹具复核 `[IF_DEBUG]`/`;#;` 行与 `time.log`（600 B／23 行）通过。未验：Android 实机、桌面 WF-5 回归、`process.Initialize` 失败早退路径（静态论证）。

## [19.0.1] — 填色 HTML div 内的行不再叠加绘制 `TEXT_BGC` 行背景（消除新版 INFO 框体双层衬底）；F11 全屏去置顶

### 修复

- **填色 div 内行不叠加 `TEXT_BGC`（MR!24）**：`color` 属性 alpha 值非 0 的 `<div>` 视为已填充框体衬底，落在其矩形内的 div 子行不再绘制 `TEXT_BGC` 行背景；省略 `color` 或 alpha 值为 0 的 div 与普通行仍照常使用 `TEXT_BGC`，`TEXT_BGC_ON` / `TEXT_BGC_OFF` 语义与 ERB 调用未变。**范围**：桌面 Skia `Skiav19.0.1+` 与 Android `0.84.0+`（Xamarin 独立副本）已同步；EWP 前端（eraWire）未含
- **F11 全屏去置顶（FS-1，桌面专用）**：全屏改为无边框最大化，仍铺满当前显示器并覆盖任务栏／开始菜单区域，但不再设置窗口置顶（Alt-Tab、点击其他窗口可正常盖到游戏上方）；退出时恢复原窗口状态；不新增配置项
- **修复：Android 端同步（MR!24）**：Android 0.84.0 同步「填色 div 内行不叠加 `TEXT_BGC`」语义（Xamarin 独立副本）
- **Android 版本**：`0.83.0` → `0.84.0`（versionCode 83 → 84，对应内核 Skiav19.0.1）

## [19.0.0] — FORM 双定界符通用化（`{}` 与 `%…%` 均可展开任意表达式，`{}` 第一标准、`%…%` 兜底）；修复 `<b>`/`<i>` 样式不生效

### 新增

- **FORM 插值 `{}` / `%…%` 通用化（FRM-1）**：两种定界符都接受任意表达式，按表达式的静态类型分派 formatter——`String` → `formatPercent`（含 `LangManager.GetStrlenLang` 全角宽度对齐），`Integer`／`Float` → `formatCurlyBrace`（数值 `ToString()`，Float 默认 `double.ToString()`）。`{字符串}`、`%数值%`、`{"字面量"}`、`%123%`、`{条件 ? "是" # "否"}` 均合法（表达式三元分隔符是 `? #`，不是 `? :`）；两者常规展开（含宽度与 `LEFT` 对齐）行为等价，仅空表达式报错文案（`EmptyBrace`／`EmptyPer`）不同。**`{}` 为第一标准，`%…%` 降为兼容兜底**
- **不可移植边界**：以上为 **Skia 变体（Skiav19+）** 扩展；原版 Emuera 仍是 `{}` 只收整数、`%%` 只收字符串，`{字符串}`／`%数值%` 脚本不可移植到原版引擎。词法层未改，`%…%` 顶层 `%`（取模）仍受限，取模请写 `{A % 100}` 或 `%(A % 100)%`
- **实现与验证（摘要）**：仅改 `StrForm.FromWordToken` 一处（按 `GetEraType()` 统一分派，未删类型检查）；`dotnet build -c Debug --no-incremental` 0 error／977 warning（与基线一致）；14/14 用例通过，原合法语法回归逐字符一致

### 修复

- **桌面 `<b>` / `<i>` 样式不生效（FIX-2）**：`DrawText` 走 `SKFont` 重载时 `SKPaint.FakeBoldText`／`TextSkewX` 为 no-op；改为在 `SKFont` 上设置 `Embolden`／`SkewX` 并在拆分字体时透传
- **Android APK `<b>` / `<i>` 样式不生效（FIX-5）**：同因；`Font.Style` 改为写入 `SKFont.Embolden`／`SkewX` 并透传
- **Android 版本**：`0.81.1` → `0.83.0`（versionCode 82 → 83，对应内核 Skiav19）

## [18.0.2] — 修复内置私有变量 `LOCAL` 静态语义（ExecutionContext 误按调用清零）；`ARG` 保持动态

### 修复

- **`LOCAL` 族恢复跨调用保留**：`LOCAL/LOCALS/LOCALF` 是静态内置私有变量，按函数标签各自持有存储，跨同函数调用不重置。`ExecutionContext` 引入后 `GetArrayLocal()` 一律路由到 `CurrentContext` 的每调用新数组，导致 `LOCAL` 被清零；现改为使用 token 自有持久数组 `FallbackArray()`
- **`ARG` 族保持动态**：`ARG/ARGS/ARGF` 仍由 `IntoFunction` 每次调用绑定实参或默认值，继续走 `ExecutionContext` 的每调用独立数组，保持动态语义与递归隔离

## [18.0.1] — 修复 `DUMPRAND` 状态回写（SparseArray 副本导致新档随机数恒 0）；`UseNewRandom` 默认改为 `true`

### 修复

- **`DUMPRAND` 回写 `RANDDATA`**：`SparseArray<T>.ToArray()` 返回新建数组，`MTRandom.GetRand()` 只写入副本，`RANDDATA` 实际不变。`DumpRanddata()` 末尾补 `RANDDATA.FromArray(state)`，恢复 `DUMPRAND → INITRAND` 的存档/恢复语义
- **新档随机数恒 0 的问题消除**：新档 `RANDDATA` 全 0 时，`DUMPRAND` 后再 `INITRAND` 会把全 0 状态灌入 `MTRandom`，导致 `RAND` 恒 0，依赖随机分支的 `WHILE` 可无限循环。`DUMPRAND` 现在保存真实状态

### 变更

- **`UseNewRandom` 默认改为 `true`**：`setting.json` 缺失或未写 `UseNewRandom` 时使用新版高速随机算法；显式写 `false` 仍使用 `MTRandom`
- **版本签名**：`Skiav18.0` → `Skiav18.0.1`

## [18.0.0] — 常数表声明（CONSTTABLE）、`#DIMF` 多维与一维内置数组声明长度保底

### 新增

- **`#DIM` / `#DIMS` / `#DIMF` 的 `CONSTTABLE` 声明**（别名 `常数表` / `常数数组`）：值与维度名从同名文件读取，无需内联初始值；支持一维（`[注册数,注册名,值]`）与二维（`@1` / `@2` 放在 (2,1) 与 (1,2)）；名称下标不依赖 `USE ERD`
- **值表查找与合并**：`CSV/<名称>.csv` 为主表，`CSV/<名称>.erd` 与 `ERB/**/<名称>.ERD` 为补充表（主表优先，冲突给 Lv1 警告）；主表缺失或尺寸不适配时退回下一份候选；同名 `.als` 别名自动加载
- **`#DIMF` 支持 1–3 维**：普通浮点变量、`SAVEDATA`、`GLOBAL`、函数内静态/动态局部均可使用 2D/3D
- **声明约束**：`CONSTTABLE` 必须写尺寸、禁止内联初始值、只能写在 ERH；`#DIMF CHARADATA` 显式拒绝

### 修复

- **一维内置数组声明长度保底**：二进制存档的写入长度与读档后的 `SparseArray.Length` 改取 `max(运行时长度, VariableSize.CSV 声明长度)`；读取较短旧档后，声明区间内的元素（如 ITEM:1165）不再从存档丢失

### 变更

- 二维表的非法注册数/值：主表报错（有其他候选则改用下一份），补充表警告并跳过；空单元格按默认值（`0` / `0.0` / `""`）处理

## [17.4.0] — 资源包单文件化（resources.pak）＋ 文件编码探测只读访问（开发构建，未发布）

### 新增

- **`resources.pak` 单文件资源包**：新增 `ResourceStore`，把 `resources/` 下的图片与图片 CSV 收进一个 ZIP 容器随包分发。查找顺序＝**磁盘 → 包**（磁盘同名文件优先，包只补缺口），无包时行为与接入前逐字节一致
- **两种运行态**：索引态读一次包内 `.rpk-index.bin` 后用 `RandomAccess` 直读（无锁、`ArrayPool` 复用缓冲）；索引缺失或损坏时退化 `ZipArchive`＋全局锁，语义逐条等价。`ERATW_FORCE_PAK=1` 可强制查包
- **图片层 8 处读取点接入**：位图缓存／动画帧／精灵元数据／`GCREATEFROMFILE` 全部改为「包内字节优先、磁盘路径兜底」；`GetInfo` 直接取索引宽高（0 I/O：200 张 3~4 ms，磁盘态 103~125 ms）
- **CSV 入包**：CSV 来源改为「磁盘 ∪ 包内」并按整条绝对路径去重（磁盘优先）；包内 CSV 走 `MemoryStream`＋编码探测，⛔ 不直接 UTF-8 解码（CP932 会乱码）
- **`SpriteMeta` 内存字典化**：内存 SQLite 换 `Dictionary`，行序与旧 `ORDER BY FrameIndex` 逐行等价，磁盘场景装载中位 −46%
- **Android 端同步接入**（安卓 0.80.0）：图片层 3 文件与四个回退委托改为「字节优先、路径兜底」，启动时在 `PathProvider` 之后注入 `ResourceStore.Configure`
- 新增 `tests/EncodingHandler.Tests`，覆盖编码、只读文件、I/O 异常、流位置与磁盘／pak 资源装载

### 变更

- `LoadContents` 早退条件改为「目录不存在 **且** 无可用包」——发布包里 `resources/` 可以只剩一份说明
- `GCREATEFROMFILE` 判存在由 `File.Exists` 换 `ResourceStore.Exists`（磁盘 ∪ 包内，是前者的超集）

### 修复

- 编码探测仅请求读取权限：可读但不可写的资源 CSV 不再因多余的写访问而装载失败
- 仅当 UTF-8 解码失败才回退 CP932；文件不存在、拒绝访问等 I/O 错误原样上抛，不把装载失败报告为成功
- 流探测在成功与异常路径都恢复调用方位置；CSV 错误源行回显按实际读取的文件探测编码

### 验证（2026-11-17）

- 桌面：`resources/` 零图片、零 CSV 的目录下能正常进标题，411 个抽样精灵 `NULL=0`／未创建 0；索引态与退化态 411×10 字段 0 差异；索引态全量 3,374 条／572.4 MiB 与 `ZipArchive` 逐条字节相等
- `Emuera.csproj`／`Emuera.Headless.csproj` 均 0 error；用户对开发仓 17.4 的窗口启动／立绘／背景冒烟回复「测试通过」
- Android：Core 双 TFM 0 error、APK 0 error；用户真机实测通过

***

## [17.2.0] — EWP 按钮面与重绘时序（G1／H5）＋ 悬停保活

### 新增

- **HTML 按钮 span**（`legacy.spans` 内加法；⛔ 新 cap、`hello.proto` 不动）：顶层 `BuildSpans` 与 div 子级 `BuildDivChildrenCore` 在按钮跨度边界发 `kind:"button"{start,end,x,advance,value[,title]}`（div 子级另带 `y`／`depth`，`x` 相对 div 内容框）。样式与文本仍由 text spans 承担，旧前端落 `unsupported` 计数
- **`REDRAW 0` 期间 legacy 事件缓冲**（H5）：`line`／`clear` 族不直发，在原生重绘点（`CliFramePainted`）／输入边界（`OnWaitInput`）／`snapshot`／`sys.state`／终局前整批放行；阀门 4096 条·16 MB，`ClearDisplay` 丢弃死场景缓冲

### 变更

- **放行顺序加固**（H5-2）：直发前先 flush 积压批（`REDRAW 1` 的新行不得先于积压行到达）；`OnWaitInput` 的兜底放行移到 `inputReq` 判空之前；`batchBufBytes` 改按 UTF-8 实际字节计数
- **`--ewp`／`--ewp-headless` 不再受 `Config.FPS` 重绘节流**：`msPerFrame` 固定 `1000/60`（保留防抖，GUI 行为不变）
- **div 按钮面按可见行范围收集**：`CollectSelectableButtons` 只取屏幕内的 div 按钮，滚动区外的历史按钮不再进 `input.request.buttons`（全量形态留给 CLI screen／诊断）
- **`<div align=…>` 接受并忽略**（`left`／`center`／`right`）：此前未知属性会丢弃整行 HTML；几何仍由 `xpos`／`width`／`height` 决定
- **命中几何单一化**：`MoveMouse` 与 `HitTestButtonAt` 各自写了一套「点 → 命中按钮」的行／div 遍历，合并为 `HitTestButtons`（`HitPolicy` 三个口径开关：屏底行／重叠收集／div 层序），绘制侧与 rect 自检面走同一实现；可见行为不变
- **版本签名**：`Skiav17.1` → `Skiav17.2`

### 修复

- **悬停高亮跨整屏重排保活**：`ButtonIsPointing` 判对象引用，重排（`CLEARLINE`＋重印／HTML 重建）重建按钮对象后 `pointingStrings` 只剩上一代对象，高亮要到下次鼠标移动才恢复；无 `Timelimit` 的等待原本没有任何兜底。改为在 `RefreshStrings` 的绘制边界（`verticalScrollBarUpdate()` 之后、`window.Refresh()` 之前）按世代清理并重算命中；命中输入用 `MoveMouse` 缓存的**逻辑**坐标，无窗（`EwpHeadlessMode`）早退
- **tooltip 判据改内容键**（`Title`＋按钮自身文本＋`PointX,Width`）：此前按引用判等，整屏重排的界面上气泡每帧复位、400 ms 延时永远等不到；`lastPointingString` 仍按引用供 rikaichan
- 删除 `endTimer`×2／`InputMouseKey`／`endMacro` 的 `MoveMouse` 兜底（只在 `inputReq.NeedValue` 下触发且读物理坐标）

### 未验收

- 悬停／tooltip 的 GUI 人眼细验（用户已冒烟：动态地图高亮常亮、tooltip 正常）
- Android 真机（SkiaX 侧只验双 TFM 构建）

### 验收（2026-11-05）

- `dotnet build Emuera.sln -c Debug` 0 error（既有 CA 警告 971 条）；`Emuera.Headless` 0 error
- eraWire `g1_button_gate`／`h5_redraw_gate`／`g3_sprite_rt_gate`／`g4_title_img_gate`／`imgset6_fe_probe` PASS；`t7_docs_audit` PASS
- eraWire `pixel_frame_gate --headless` PASS

***

## [17.1.0] — 运行期 sprite 失效面（R-IMG-1b）

### 新增

- **`sprite.invalidate`**（并入 cap `sprite.export`；⛔ 新 cap、`hello.proto` 不动）：`{texture,rev}`／`{all:true,rev}`。`rev` 是**作废水位**——失效在脚本线程即时执行、事件按帧边界合并发送
- `EwpSpriteExport.Invalidate(name)`／`InvalidateAll()`：按名／全量作废（`map`／LRU／字节账本同步，`revSeq` 不回退）
- `AppContents` 静态事件 `SpriteDisposed`／`SpriteDisposedAll`：`SPRITEDISPOSE`／`SPRITEDISPOSEALL`，同名 `SPRITECREATE` 顶替旧条目时也发通知

### 变更

- 失效快照的旧 rev 回 `sprite.data.fail{code:"expired"}`（不是 `not_found`）。`ClearDisplay`／`sys.title` 例外：快照与 `expired` 一起清空，旧 rev 回 `not_found`
- **版本签名**：`Skiav17` → `Skiav17.1`

### 未验收

- 真实 `MOB_SYSTEM` 预览重建链的人眼确认

### 验收（2026-11-04）

- eraWire `rimg1b_sprite`／`rimg1b_fe`／`tierb` PASS；`t7_ci` 15 套件 PASS

***

## [17.0.0] — 内存优化与背景快照转正（16.6.14／16.6.15 合并发布）

> 16.6.14／16.6.15 是 `develop-skiasharp` 上的开发版本，未单独出包。本版把两段的改动一并对外发布，明细仍见下方 16.6.14／16.6.15 两段。

### 新增

- **CBG 合成快照导出**（cap `bg`）：`bg.set`／`bg.data`／`bg.fail`／`bg.clear`、FE→VM `bg.req`（按 rev 重取）、`legacy.textbgc` 全局底色事件、`sys.state.bg`／`snapshot.full.bg` 加法字段。快照只含「清底色＋SETBGIMAGE 烘焙层＋CBG」，**不含**文字行、行内 `escapedParts`、`SETIMAGELAYER` 图层（由 EWP 语义事件单独承载）
- `meta.metrics` 增 `bgDropped`／`bgSkippedIdentical`（bg 导出诊断计数，命名与 pixel 的 `dropped`／`writeDropped` 区分）
- **信用窗 ack 即醒**：`NoteAck` 增 `Monitor.PulseAll(ackGate)`，写手不再空等 250 ms 超时（突发帧下吞吐不再涓流化）

### 变更

- **内存优化**：ERB/CSV 编译完成后 `Preload.ClearAndCompact()`（清源码缓存＋一次完整压缩 GC＋LOH `CompactOnce`；eraTW 实测标题界面工作集 1.08 GB → 0.67 GB、读档后 1.36 GB → 1.01 GB）。`SharedBitmapCache` 由「最多 200 张」改为 **256 MB 硬字节预算 LRU**；`AnimSpriteCache` 增 256 MB 帧字节预算；`SKBitmap.Decode` 移出全局锁
- **版本签名**：`Skiav16.6.15` → `Skiav17`（`1824+v24+EMv18+EEv56+Skiav17`）

### 未验收

- GUI `Emuera.exe --ewp`＋最小化启动的 boot 竞态（`meta.state` 停在 boot，~50% 复现；与 bg 功能无关，归启动面待查）

### 验收（2026-11-04）

- `dotnet build Emuera.sln -c Debug` 0 error（950 条既有 CA 警告）；eraWire `rimg1a_bg_gate` PASS（`bg.set`×20／`bg.data` 8 rev／`bgDropped=14`／`bgSkippedIdentical 0→2`／`pending` 正例／旧 FE 零事件）
- eraWire `t7_ci` 12 套件功能全 PASS（`n2` 文本 hash 用本版 GUI 引擎跑通）
- headless 真实 staging（4100 ERB）首行 7.7 s／工作集 732 MiB（无渲染口径）
- 音频听感／GUI 截图／VN 体感仍由用户冒烟

***

## [16.6.13] — EWP audio v1（P3-E：AudioLedger v2 / 6 个 ERB 内建）

### 新增

- **v1 账本**（cap `audio.instances`）：单调句柄（会话内不复用／0＝拒绝）、8 态机与终态保留、`priority`／`steal:none`／`maxVoices`／`maxInstances` 准入与抢占、`stolenBy`；旧 11 槽不计入上限、不可被抢
- **总线**：`master`／`bgm`／`se`／`voice` 的 `volume`／`mute`／`stop_all`；duck 规则（多条取 min，默认 `voice→bgm` −12 dB 仅在 `audio.bus` 时下发）
- **过渡**：`fadeIn`／`crossfade`／`seek`／`if_changed`；`audio.sync` 全量重建（会话首条 v1 事件，≤128 KiB）
- **v1 事件**：`audio.play`／`ctl`／`bus`／`duck`／`sync`；回供 `audio.state`／`fail` 的 handle 形＋`audio.device`／`audio.bus.state`；`sys.state.audio` v1 加法
- **6 个 ERB 内建**：`AUDIO_PLAY`／`AUDIO_CTL`／`AUDIO_BUS`／`AUDIO_DUCK`／`AUDIO_QUERY`／`AUDIO_BUS_QUERY`（v0.2 会话按 fail-closed）
- v1 模式下旧 6 指令／5 方法映射为 v1 事件；`STOPSOUND` 只停旧 10 槽的 `playing`／`deferred`；零 `audio.bgm`／`audio.se` 双发

### 变更

- `hello.caps` 增 `audio.instances`／`audio.bus`／`audio.transitions`／`audio.meta`（旧 FE 忽略）
- hello.ok 前的音频意图记入 v1 shadow，v1 会话由 `audio.sync` 重建；v0.2／无 audio 仍按冻结语义丢弃（不补发）

### 验证（2026-10-31）

- eraWire `r_aud_wire.py --g1v1` **PASS 139/139**：55 句柄（44 新＋11 旧）晚连接 sync 75,031 B ≤128 KiB、sync 为会话首条 v1 事件、抢占／`steal:none`／曲目上限、`STOPSOUND`×`deferred`、未知句柄回供、`no_device` 闭锁与 `restored`、缺 `bus`／`transitions`／`meta` 的降级矩阵
- v0.2 零回归：`--g1` 120/120；`--g4` 旧 FE 0 条 v1 事件
- 真实设备／听感／PCM 仍由用户冒烟，⛔ 不宣称音频可用
- 版本签名：`Skiav16.6.12` → `Skiav16.6.13`

***

## [16.6.12] — EWP div.children 内的动画帧表（N-4 收口）

### 新增

- **div 子节点 img 增可选 `anim{count,delays}`**：与顶层 span 同形（cap `sprite.export`）。此前只有顶层行内 `<img>` 带帧表，`div.children` 里的动画精灵被当作静态图；旧 FE 忽略该键，无协议版本变化
- `sprite.req` 负 rev 语义不变（`frame = -rev-1`），div 内动画复用同一按需取帧路径

### 验证

- eraWire `r3c_anim_gate` div 用例 PASS：真实 `<div><img anim></div>` 的 child span 带 `anim{count,delays}`，按伪 rev 取帧与源帧逐像素一致；Godot FE 离线断言 div 子节点的请求/命中/相位独立
- 版本签名：`Skiav16.6.11` -> `Skiav16.6.12`

***

## [16.6.11] — EWP 动画帧导出（R-3c：ANIME 多帧／动图 webp）

### 新增

- **span `anim{count,delays}`**（cap `sprite.export`）：动画精灵的帧表。`SpriteAnime`（ANIME CSV）与 `SpriteAnimated`（动图文件多帧）统一口径；旧 FE 忽略该键
- **`sprite.req` 支持负 rev＝动画帧伪键**（`frame = -rev-1`）：按需把该帧载入既有 LRU／rev／失败语义（96 项 / 32 MiB），成功回 `sprite.data{…,"frame":k}` 且 `rev` 回显伪键，失败走 `sprite.data.fail`
- `SpriteAnime` / `SpriteAnimated` 增 `FrameCount`、`GetDelays()`、按帧绘制

### 验证

- eraWire `r3c_anim_gate` **PASS（两型都验）**：动图 webp（159 帧×270×270）的帧 0/79/158、ANIME CSV（121 帧×500×500×42 ms）的帧 0/60/120，均与源帧逐像素一致；FE 离线渲染测试 PASS
- 更正：早前「l13 webp 在本构建走静态首帧」的观察**不成立**——那次用的是尚未包含本特性的 16.6.10 构建
- 版本签名：`Skiav16.6.10` -> `Skiav16.6.11`

***

## [16.6.10] — EWP `sys.scroll`（程序化滚动）与快照滚动位置

### 新增

- FE→VM `sys.scroll{value|delta}`：与鼠标滚轮同一状态路径（`ScrollValue → NotifyUserScrolled → RefreshStrings(true)`），clamp 到 `[0, ScrollMaximum]`
- `sys.state` / `snapshot.full` 增可选 `scroll{value,max,visible,top}`（`visible=floor(RenderHeight/LineHeight)`，`top=可见窗口首行`）；旧 FE 忽略

### 验证

- eraWire `r3b2_visible_gate` PASS：clock 行 780/842 → 滚 792（top 741），GUI⇄FE 逐边 0/0/0/0；title 未回归
- 版本签名：`Skiav16.6.9` -> `Skiav16.6.10`

***

## [16.6.9] — 按钮矩形导出/自检改用显示列表真底（rect 覆盖根因）

### 修复

- `GetSelectableButtonRects`/`HitTestButtonAt` 底行弃 `ScrollValue-1`（`ScrollMaximum` 陈旧 41–50 行）→ `displayLineList.Count-1`；最新行 rect 不再落到屏幕外
- `sys.state.rectDiag` 失败原因分布＋`renderInvalid` 启动竞态守卫（整轮干净降级，不发退化 rect）

### 验证

- 真机：主菜单 54/54、存档 39/46、菜单屏 rect 真点击 PASS；`rect_gate` R1–R7 逐值不变
- 版本签名：`Skiav16.6.8` -> `Skiav16.6.9`

***

## [16.6.8] — 行内 `div.children` 与多 div 文本序列化修复

### 新增

- `div.children` 有界发射（text/img/shape/div；坐标相对内容框；每 div ≤512 子 span、嵌套≤1、超限 `truncated`）；复用行内 `rt/rev`；`sys.state` 增 `spansChildNodes`/`spansChildTruncated`

### 修复

- 多兄弟 div 的 wire `text` 只剩最后一个 div 的序列化缺陷（`ConsoleButtonString.ToString` 改局部 builder）
- `ConsoleDivPart` 增只读视图供 spans 序列化

### 验证

- 真实 eratw `bodyGraph_*`：一行 11 div／37 子 span／5 运行期 rt；GUI⇄FE 5 图逐边 0
- 版本签名：`Skiav16.6.7` -> `Skiav16.6.8`

***

## [16.6.7] — 行内运行期像素 W0 收口（cm 明确失败／快照重签 rev）

### 修复

- `CaptureInline` 接收实际 `ColorMatrix`：带 cm 仍分配 rev，请求回 `not_exportable/color_matrix`，不再返回未滤镜成功图
- `snapshot.full` 对 retained 且含 rt 的行重建 spans、重捕获并签发新 rev；旧 rev 不可变，容量外明确 `expired`

### 验证

- G1/G2/G3（`r3b2_inline_gate`／`r3b2_integration_gate`）＋ live `rerun-w0` PASS
- 版本位 `Skiav16.6.7`

***

## [16.6.6] — `legacy.spans` 行内节点/样式序列化

### 新增

- `legacy.line` / `snapshot.full.lines[]` 可选 `spans`（cap `legacy.spans` 门控）：码点偏移；text/img/shape/div/unsupported；解析色/x/advance/draw；`text`/`AltText` 不变
- `sys.state` 增 `spansEnabled/spansEmitted/spansSkipped`

### 验证

- `r3b_spans_gate`／`r3b1_fe_gate`（含真实事件流）PASS；n2 文本 hash 不变
- 版本签名：`Skiav16.6.5` -> `Skiav16.6.6`

***

## [16.6.5] — `meta.metrics` 增绘制原点/基线/默认色

### 新增

- `originX`（仅文本/img/rect；div 背景/边框不加）、`baselineOffset`、`foreColor`/`bgColor`；旧 FE 忽略，不翻 `hello.proto`

### 验证

- `text_pixel_gate`／`fdiv_gate`／V8 全回归 PASS
- 版本签名：`Skiav16.6.4` -> `Skiav16.6.5`

***

## [16.6.4] — `HTML_PRINT_ISLAND` div 落画修复

### 修复

- island 行独占 `DrawDivInline`，普通行仍走 escapedParts 避免二重绘；三端（桌面 GUI／桌面 pixel／headless pixel）bbox 逐边差 0

### 验证

- `island_probe` 三端 bbox 逐边 0；C2-island 卡收口
- 版本位 `Skiav16.6.4`

***

## [16.6.3] — div 序列化补 `align`（供前端还原盒内对齐）

### 变更

- `ConsoleDivPart` 的开放标签在子行非左对齐时追加 `align='center'|'right'`（取自首个子行；左对齐不写，旧文本不变）。`legacy.line` 是纯文本序列化，原先丢失 `<p align>`，前端无法还原 div 内文字对齐
- 仅新增属性，不改绘制/布局；旧前端忽略未知属性

### 验证

- `dotnet build` 0 error；eraWire `fdiv_gate` U/R/L/G PASS（含 n2/r1/c3 回归）；V8-A/V8-B 复跑见 eraWire E4 卡 §12
- 版本签名：`Skiav16.6.2` -> `Skiav16.6.3`

***

## [16.6.2] — 图层绘制坐标基准统一（修正 +2px 偏移）

### 变更

- `ImageLayer` 的绘制 Y 原用 `graph.LocalClipBounds`（桌面 SKControl 实测 1802×923），与文字/CBG 使用的 `window.RenderWidth/RenderHeight`（1782×921）不同源 ⇒ 图层整体 +2px。现统一到 `window.RenderWidth/RenderHeight`，与 `sprite.set` 的 `y+renderH-h` 语义一致
- 仅影响 GUI/pixel 的图层落画位置（-2px）；headless 下两者同值，行为不变

### 验证

- eraWire E4：V8-A/V8-B mask 100%、shift [0,0]、maxDiff ≤1；`r2_gate`（含 live/realPixel）/`c3/r1/fdiv/n2` 回归 PASS
- 版本签名：`Skiav16.6.1` → `Skiav16.6.2`

***

## [16.6.1] — `legacy.line` 保留 div 颜色 alpha（半透明 div 合成保真）

### 变更

- `ConsoleDivPart` 的 `color` / `bcolor` 标签改走 ARGB 序列化：不透明仍为 6 位 `#RRGGBB`，半透明输出 8 位 `#AARRGGBB`（新增 `HtmlManager.GetColorToStringArgb` 与 `Utils.AddColorParamArgb` / `AddColorParam4Argb`）。`GetColorToString` 不变（字体色/形状/剪贴板仍走 6 位）
- 仅影响 div 标签文本；GUI/pixel 绘制路径不变。修复默认 Flan `0x807B0000` 在 `legacy.line` 被写成 `#7B0000` 的问题

### 验证

- `dotnet build` 0 error，`n2` 文本 hash 同基线，`fdiv_gate` U/R/L PASS，E4-A 回归 PASS
- 版本签名：`Skiav16.6.0` → `Skiav16.6.1`

***

## [16.6.0] — EWP v0.3 定稿（运行期快照导出）＋模态超时竞态系统化收口

### Added

- **EWP v0.3（冻结）运行期精灵快照**：`sprite.req` / `sprite.data` / `sprite.data.fail`、`sprite.set.rev`、`snapshot.full.sprites[].rev`；`SETIMAGELAYER` 时冻结不可变快照（LRU 96 项/32 MiB、PNG 编码、`not_found`/`expired`/`not_exportable`/`too_large`/`bad_request`）。FE 未声明 `sprite.export` cap 时忽略 `sprite.req`（计入 `requestsIgnored`）
- **`sys.title`**：返回标题（整屏清场＋快照缓存清空，回 `result{ok:true,detail:"title"}`）
- **`ModalTimerGuard`**：统一模态闸（内包 `PauseTimer`/`ResumeTimer`）

### Changed

- **`hello.proto` → `EWP/0.3`**：命令面与 v0.2 同形（增量仅 `sprite.export`）；`0.x`（x≥2）未知 proto 按 v0.2 命令面处理
- **模态窗口期间带时限输入的超时推迟**：模态打开时重启秒表、关窗后重新计满（`DisplayTime` 倒计时冻结于满值）；Headless/EWP/CliDebug 无影响

### Fixed

- **默认字体创建失败导致启动即报错**：`Config.DefaultFont` 为 null → `StringMeasure.GetDisplayLength` NRE（`Process.Initialize → setStBar`）。现失败只记录一次并由 `CreateEmergencyFont` 兜底；测量侧空守卫返回 `>0`（返回 0 会让 `getStBar` 死循环）

### Changed

- **版本签名**：`Skiav16.5.1` → `Skiav16.6.0`

***

## [16.5.1] — 模态窗口期间暂停输入超时定时器

### Fixed

- **模态窗口打开期间 `TINPUT` 系超时不再抢跑脚本**：此前模态窗口（如标题画面「复制日志到剪贴板」）打开期间，20 秒无输入自动 DEMO 计时器照常到点，并在 UI 线程不可取消地播放（双窗假死约 3 分 37 秒）。现主窗全部模态点打开前暂停输入定时器、关闭后恢复并重新计满；取消/校验错误路径同被覆盖。

### Changed

- **版本签名**：`Skiav16.5` → `Skiav16.5.1`

***

## [16.5.0] — EWP v0.1 定稿：MessagePack 默认编码

### Changed

- **`--ewp` 默认编码改为 MessagePack**（EWP v0.1 正本）：4 字节大端长度前缀帧；`--ewp-json` 切换 JSON-Lines 调试形态（抓包/哑前端零依赖）；`--ewp-msgpack` 保留为同义参数。hello 升版 `proto:"EWP/0.1"`。前端 eraWire-godot 同步默认 MessagePack（`--json` 可选）。
- **版本签名**：`Skiav16.4` → `Skiav16.5`

***

## [16.4.0] — 频道语义流（UI_CHANNEL 宏边界）

### Added

- **`UI_CHANNEL_BEGIN/END/CLEAR` 频道边界挂钩**：脚本侧三宏（游戏仓 `UI_CHANNEL.ERB`，未挂钩引擎上为空展开）在 `--ewp` 模式下产生 `channel.create/begin/commit/clear` 事件（含频道 id、kind、单调 rev）；`snapshot.full` 增 `channels[]`，`state` 增 `channels`/`channelMismatch`。非 EWP 模式零开销。

### Changed

- **版本签名**：`Skiav16.3` → `Skiav16.4`

***

## [16.3.0] — 像素流与 MessagePack 编码

### Added

- **`pixel.frame` 像素流**：离屏 Skia 画布整帧渲染 → PNG 编码（独立线程）→ 事件流；前端请求 `mode.pixel` 才启用，过载丢帧不阻塞脚本执行。`--ewp-json` 下为 base64，MessagePack 下为二进制。
- **L0.5 双编码**：JSON-Lines（换行定界）与 MessagePack（长度前缀帧）并存，无第三方包依赖（手写子集编解码）。
- **帧计数守恒**：文本事件按 `frame.commit` 批合成，`pixel.frame` 为独立帧型；哑前端可断言「事件总数 = Σevents」。

### Changed

- **版本签名**：`Skiav16.2` → `Skiav16.3`

***

## [16.2.0] — EWP 事件流宿主（外部前端协议）

### Added

- **`--ewp` 事件流宿主**（stdio 或 `--ewp-port` TCP）：`hello` 能力协商、`legacy.line`（行 ID 单调）、`legacy.clear`、`input.request`/`input.submit` 闭环（reqId + 世代校验，过期输入拒收）、`meta.state`、`dialog.request`、`frame.commit`、`snapshot.full`（断线重连重建）、`sprite.set/clear`、`overlay.island`、`hello.metrics`（网格基准 cellW/cellH/lineH/font）。
- **信用窗背压**：未 ack 帧数达上限时暂停发送但继续执行脚本（替代 CliDebug 管道反压死锁路径）。
- **FE 视口回传**：`hello.ok.viewport` 直接设定窗口客户区，`CLIENTWIDTH()/CLIENTHEIGHT()` 随之生效。

### Changed

- **版本签名**：`Skiav16.1` → `Skiav16.2`

***
## [16.1.0] — 用户定义变量 ALS 别名按变量域隔离

### Fixed

- **不同用户定义变量域使用同一别名时误报「别名已被定义」（Lv1）**：`loadDataTo` 曾把所有用户变量的 `.als` 注册进 `ERD_NAMES_INDEX` 全局别名表，导致 `EI_BASE.als` / `EI_FLAG.als` 共享旧名时后加载者逐条报警。用户变量别名由 `loadAliasesForUserDefined` 写入 per-variable 字典解析，现跳过全局表注册。eratw-chs 实测 11 条 → 0 条。涉及：`ConstantData.cs`

### Changed

- **版本签名**：`Skiav16` → `Skiav16.1`
- **Android 版本**：`0.77.0` → `0.77.1`（versionCode 77）

***

## [16.0.0] — 稳定性、字体渲染与插件加载

### Fixed

- **共享 `SKFont` 被提前释放导致 use-after-free（原生访问冲突根因）**：`GraphicsImage.GDispose()` 曾对 `GSETFONT` 传入、由 `FontFactory.GetFont` 缓存共享的 `SKFont` 实例调用 `Dispose()`，其余持有者访问已释放的原生句柄触发 `0xc0000005`。现 `GDispose()` 仅置空引用；`FontFactory.ClearFont()` 也不再 Dispose 共享 typeface，交由 GC/SkiaSharp 终结器回收。涉及 `GraphicsImage.cs` / `FontFactory.cs`
- **私有字体（`font/` 目录，如 game-icons）在 Skia/GDI 两条链均无法命中**：`SKTypeface.FromFamilyName` 对未安装字体名返回默认字体而非 null，致自定义字体分支成为死代码。Skia 链改为私有字体优先匹配；GDI 链改为在 `PrivateFontCollection` 中按族名查 `FontFamily`。`<font face='game-icons'>`、`GSETFONT "game-icons"` 链路恢复。涉及 `FontFactory.cs`
- **GDRAWTEXT 对 BMP 外字符（emoji 等代理对）画出豆腐块**：UTF-16 码元逐字处理改为按完整 codepoint 处理，BMP 字符与代理对统一走 `GetFallbackTypefaceForCodepoint`（继承 `GSETFONT` 指定的字体族倾向）。涉及 `GraphicsImage.cs` / `FontFactory.cs`
- **emoji/符号回退落到彩色字体（Segoe UI Emoji）**：`MatchCharacter` 之前新增单色符号字体（`Segoe UI Symbol`）优先层，emoji/符号以黑白呈现。涉及 `FontFactory.cs`

### Changed

- **插件加载健壮化（MR-19 内核改动回流）**：单个插件 DLL 加载失败改为错误输出后继续（旧：中断整个初始化）；插件目录 `Program.ExeDir` 下 `Plugins` 优先、CWD 相对路径兜底（旧：仅 CWD）；`AppDomain.AssemblyResolve` 将插件引用的程序集名 `Emuera` 转发到内核程序集、依赖 DLL 从插件目录兜底加载（Windows 主程序集名本就是 `Emuera`，转发仅作兜底）。涉及 `PluginManager.cs`
- **版本签名**：`Skiav15.1` → `Skiav16`（`1824+v24+EMv18+EEv56+Skiav16`）

***

## [15.1.0] — 变量写入监视调用栈

### Added

- **变量写入监视可选记录调用栈（调试窗口）**：变量监视页的控制行改为流式布局（与打印监视页同款，按文字实际占位排版、窗口过窄时自动换行），新增「记录调用栈」勾选项。勾选后每条写入记录的位置字段由「函数(文件:行号)」扩展为由内到外最多 20 帧的内联调用栈，与打印监视同格式——两者的位置/调用栈格式化抽取为共用文件。开始监视时的控制台提示与日志首行均标记该状态。涉及 `CallStackFormatter.cs`（新）/ `PrintWatch.cs` / `VarWriteWatch.cs` / `DebugDialog.cs` / `DebugDialog.Designer.cs`
- **CLI `watch` 命令的 `stack` 参数**：`{"cmd":"watch","action":"start","vars":[…],"stack":true}` 与调试窗口勾选项等价，结果事件回显 `"stack":true|false`。涉及 `CliDebugHost.cs`

### Fixed

- CLI 启动变量写入监视时残留调试窗口的勾选状态：`watch start` 从不给该静态开关赋值，先在 GUI 勾过「记录调用栈」会静默按含调用栈记录（统计粒度不同），反之该能力对 CLI 不可用。现按 `stack` 参数显式赋值，缺省 `false`
- 变量写入监视报告行序不确定：「按变量统计」段原按 `Dictionary` 遍历顺序输出，同一份数据两次报告行序可能不同。现按写入次数降序、同次数按变量名 Ordinal，与打印监视（15.0.0）同规则

### Changed

- 变量写入监视的「脚本外写入」位置标记由 `<unknown>` 统一为 `<system>`（与打印监视共用格式化器的必然结果），跨版本日志的该字段不可直接混排统计
- **版本签名**：`Skiav15` → `Skiav15.1`（`1824+v24+EMv18+EEv56+Skiav15.1`）

***

## [15.0.0] — CLI 调试模式 + 打印监视

### Added

- **`--CliDebug` CLI 调试模式**：stdin/stdout JSON Lines 协议，供 AI agent 等外部程序驱动解释器调试。隐含 `-Debug`；保留 WinForms 消息循环与渲染管线，仅最小化隐藏窗口。stdin 线程读取命令并经 `MainWindow.Invoke` 派发到 UI 线程执行，stdout 推送 `hello` / `ready` / `out` / `wait` / `state` / `dialog` / `exit` 事件；命令含 `input` / `click` / `key` / `debug` / `watch`（变量写入监视）/ `trace` / `screen` / `buttons` / `quit` 等，另支持 `!表达式` 便捷输入。模态对话框在 CLI 模式下全部替换为 stdout 事件，避免无人值守卡死。涉及 `CliDebugHost.cs`（新）/ `Program.cs` / `EmueraConsole.cs`
- **打印监视（调试窗口）**：调试窗口新增「打印监视」页签（开始 / 停止并报告 / 记录调用栈勾选），记录每一次送往游戏控制台的文本输出及其触发位置（函数 + 文件:行号），明细写入 `debug\print_trace.log`（超 10 万条后仅统计），页签内 300ms 实时视图，停止时打印按位置统计的汇总报告（次数降序）。可选附加最多 20 帧的内联调用栈（由内到外，各层取调用点）。常规 PRINT 族、HTML_PRINT / HTML_PRINTC、系统单行输出与错误按钮均覆盖；调试窗口自身 ERB 执行的输出自动排除；未开启时每次打印仅多一次静态 bool 判断，零行为影响。涉及 `PrintWatch.cs`（新）/ `PrintStringBuffer.cs` / `EmueraConsole.Print.cs` / `DebugDialog.cs`

### Fixed

- CLI `screen` 在 div 画面上返回空数组：改按物理行自底向上读取
- div（HTML `rect` 覆盖层）内容与按钮无法读取/点击：经 `ConsoleEscapedParts` 同源路径补充收集，`screen` 结果新增 `divs` 字段
- CLI 首条 stdin 命令偶发 `invalid JSON`：锁定 stdin 显式 UTF-8（含 BOM 自动侦测/剥离）

### Changed

- **版本签名**：`Skiav14` → `Skiav15`（`1824+v24+EMv18+EEv56+Skiav15`）

***

## [14.0.0] — 变量写入监视

### Added

- **变量写入监视（调试窗口）**：变量监视页新增"开始监视 / 停止监视并打印报告"按钮，以监视列表中的变量为对象集，记录监视期间每次 ERB 脚本写入的变量、新值、所在函数与文件行号，明细写入 `debug\var_write.log`（超 10 万条后仅统计），停止时在控制台打印汇总报告。单点赋值（`=` / `+=` 等）、`VARSET` / `CVARSET`、数组字面量赋值均覆盖；调试窗口自身的写入（锁定写回/值单元格赋值/控制台手动赋值）自动排除；关联数组与字符串下标暂不支持，开始监视时明确提示跳过原因。涉及 `VarWriteWatch.cs`（新）/ `VariableTerm.cs` / `VariableEvaluator.cs` / `DebugDialog.cs`

### Changed

- **版本签名**：`Skiav13` → `Skiav14`（`1824+v24+EMv18+EEv56+Skiav14`）

***

## [13.0.0] — 预设变量 ERD 扩展

### Added

- **预设变量同名 ERD 合并**：ERB 目录下与预设变量同名的 `.erd` 文件（如 `ITEM.erd`）可扩展对应预设变量的名表。ERD 只填 CSV 为空的槽（CSV 优先）；ITEM 额外支持第三列价格（CSV 出现过价格列即视为已设，含显式 0，ERD 不得覆盖）。合并发生在全部 CSV 加载后、逆引字典建立前，ERD 补入的名字同样可被 `GETNUM` / `ITEMNAME:n` 使用。涉及 `ConstantData.cs`
- **`EXIST_IN_CSV` / `EXIST_IN_ERD` 表达式函数**：`EXIST_IN_CSV("ITEM", 6)` 查询指定槽位名字的有效来源（合并后来源，非"谁申请过"），CSV 则为 1；ERD 版同理。首参为字符串变量名（GETNUMB 风格，可反射拼接枚举）；第二参数只收整数索引，不支持的变量名/越界索引返回 0。被 CSV 顶掉的 ERD 名在运行时不可见（仅加载期警告），跨槽重名 ERD 行警告跳过。涉及 `Creator.Method.cs` / `Creator.cs`

### Changed

- **版本签名**：`Skiav12.2` → `Skiav13`（`1824+v24+EMv18+EEv56+Skiav13`）

***

## [12.2.0] — RAND 随机数入口安全保护

### Changed

- **RAND 参数非法不再弹窗中断**：`RAND:n` 参数 ≤ 0 时钳制为返回 `0`；`RAND(min,max)` / `RAND(max)`（含浮点重载）参数 `max ≤ min` 时钳制为返回下界 `min`。原行为为抛 CodeEE 弹窗并终止脚本，对玩家无操作价值且中断存档会话；现与兼容模式 RAND（CompatiRandToken）的归一化策略对齐。首次触发时向控制台输出一次错误色警告（调试模式下同时进入调试窗口），后续触发静默钳制，避免循环刷屏。涉及 `VariableToken.cs`（RandToken）/ `Creator.Method.cs`（RandMethod 整数/浮点两分支）
- **版本签名**：`Skiav12.1` → `Skiav12.2`（`1824+v24+EMv18+EEv56+Skiav12.2`）

***

## [12.1.0] — 多语言编码兼容 + CHKDATA 存档版本信息

### Added

- **CHKDATA 返回存档版本信息**：`EraDataResult` 新增 `Version` 字段；`CHKDATA` 的 `RESULT:1` 返回存档内版本号（文件不存在等其他错误时 `0`，版本不匹配或正常时返回实际版本）。涉及 `EraDataStream.cs` / `VariableEvaluator.cs` / `Creator.Method.cs`

### Fixed

- **多语言编码兼容性**：`LangManager` 的字节长度计算改为「当前语言编码 → 日文 932 → 当前语言编码」逐字符往返回退，修复非日文编码（如 GBK）下 CJK 文本在 `GetStrlenLang`/`GetUFTIndex`/`GetSubStringLang` 中的长度与子串错乱

### Changed

- **版本签名**：`Skiav12` → `Skiav12.1`（`1824+v24+EMv18+EEv56+Skiav12.1`）

***

## [12.0.0] — 调试窗口：变量监视「锁定」与直接赋值

### Added

- **变量监视新增「锁定」列**：勾选后固定该变量的值，并每 200ms 在安全时机自动写回，防止其被脚本改动；表达式、函数、常量、只读变量等不可赋值对象无法锁定
- **「值」单元格可直接赋值**：点击编辑并确认即可赋值，与调试控制台语义一致
- 锁定状态为会话内状态，不持久化

### Fixed

- **调试窗口 UI 布局**：修复高 DPI 下底部按钮与面板重叠、按钮文字被裁切的问题

### Changed

- 变量监视改为「锁定 / 对象 / 值」三列布局，默认窗口宽度加大
- **版本签名**：`Skiav11.2` → `Skiav12`（`1824+v24+EMv18+EEv56+Skiav12`）

***

## [11.1.0] — ToolTip 异步回调 NRE 防御

### Fixed — OnPaint ToolTip 异步回调空引用崩溃

- **`context.Post` 回调空引用加固**（`EmueraConsole.cs` OnPaint ToolTip 块）：
  - `SynchronizationContext.Current` 判空：`context` 为 `null` 时跳过 ToolTip 调度，避免 `context.Post` 空引用崩溃
  - 窗口生命周期检查：回调内先检查 `window == null || window.IsDisposed || window.MainPicBox == null || window.MainPicBox.IsDisposed`，窗口销毁/控件重建间隙直接返回，放弃显示 ToolTip
  - `Cursor.Current` 判空：鼠标移出窗口后 `Cursor.Current` 为 `null`，原代码直接访问 `Cursor.Current.Size.Height` 触发 `NullReferenceException`；改为安全获取，缺失时回退默认高度 32px
  - **`Screen.FromPoint` 参数修正**：原代码传入 `mousePos`（窗口局部坐标），`Screen.FromPoint` 需要屏幕绝对坐标，改为传入 `absoluteP`（`Cursor.Position`），修正 ToolTip 在多显示器/缩放场景下的定位错误
- **影响场景**：鼠标悬停 ToolTip 延迟显示期间（`Task.Delay(InitialDelay)`），若玩家移开鼠标、关闭窗口或触发画面重建，高概率触发该崩溃；宴会等多人同屏场景按钮密集，复现频繁

### Changed

- **版本签名**：`Skiav11` → `Skiav11.1`（`1824+v24+EMv18+EEv56+Skiav11.1`）

***

## [11.0.0] — GC 配置回退 + 内存诊断门控

### Changed — GC 配置回退

- **ServerGC → WorkstationGC**：回退 [3.0.0] 上游同步（commit `4432ee9d`）引入的 `<ServerGarbageCollection>true</ServerGarbageCollection>`
  - 桌面 GUI 程序（单窗口、单线程交互）适合 WorkstationGC：内存占用低、及时归还 OS
  - 文字游戏对 GC 单次回收暂停不敏感，WorkstationGC 的回收更频繁但更短

### Added — 内存诊断工具（门控）

- **MemoryDiagnostic 工具门控化**：新增配置项 `MemoryDiagnosticEnabled`（默认 `false`），关闭时引擎不输出 `memory_diagnostic.log`
  - 该工具为临时诊断用途：关闭引擎时将内存快照（进程内存 / GC 堆细分 / 编译后脚本 / VariableData / FontFactory 缓存 / SQLite 连接等）写入游戏主目录
  - 日后需要诊断内存问题时，在 `emuera.config` 中添加 `MEMORYDIAGNOSTICLOG:YES` 即可开启

### Added — 诊断段落扩展

- **GC 堆细分**：`GC.GetGCMemoryInfo()` 的 HeapSizeBytes / FragmentedBytes / Gen0-2 堆大小 / LOH 大小
- **线程统计**：线程总数及 Running / Wait 状态分布
- **FontFactory 缓存**：fontDic / fallbackTypefaceCache / fallbackTypefaceCodepointCache / gdiFontDic 条目数
- **显示行缓存**：displayLineList 当前行数 / MaxLog

***

## [10.1.0] — 输入宏开关

### Added

- **DISABLE_INPUT_MACRO 函数**：关闭所有输入（textbox + SEQUENCEINPUT）的宏解析
  - 调用后，输入按字面整段喂入，不再解析 `(...)` 重复宏
  - 不再按 `\n` 拆分输入，也不再处理 `\e` MesSkip
  - 返回值始终为 `0`
  - 桌面端实现于 `Emuera/UI/Game/EmueraConsole.cs`；SkiaX Xamarin 端实现于 `Emuera.Xamarin/Platform/GameView/EmueraConsole.cs`
- **ENABLE_INPUT_MACRO 函数**：恢复输入宏解析（默认行为）
  - 与原版 PressEnterKey 行为一致
  - 返回值始终为 `0`

### Changed

- **版本签名**：`Skiav10` → `Skiav10.1`（`1824+v24+EMv18+EEv56+Skiav10.1`）

***

## [10.0.0] — SEQUENCEINPUT 函数

### Added

- **SEQUENCEINPUT 函数**：接受字符串参数，在下一次输入等待时自动作为用户输入提交
  - 调用 `SEQUENCEINPUT("输入内容")` 后，下一次进入 WaitInput 状态时，引擎调用 `PressEnterKey` 处理队列中的字符串。行为与文本框输入并按回车键一致
  - 字符串中的 `\n` 会被拆分为多段，每段分别送入一个 ERB WaitInput
  - 字符串中的 `\e` 会被识别为 MesSkip（跳过等待）
  - 返回值始终为 `0`
  - 同时作用于 `WaitInput` 和 `WaitInputNoFocus`（NF 后缀指令）
  - 桌面端实现于 `Emuera/UI/Game/EmueraConsole.cs`；SkiaX Xamarin 端实现于 `Emuera.Xamarin/Platform/GameView/EmueraConsole.cs`

***

## [9.1.0] — STRFORMCHECK 函数 + HTML_PRINT font valign 扩展

### Added

- **STRFORMCHECK 函数**：接受字符串参数，检查其能否作为 STRFORM 展开；可展开返回 1，不可展开返回 0
  - 解析失败（语法错误）返回 0
  - 运行时求值失败（不存在的变量等）返回 0
  - 与 STRFORM 共享同一解析器，确保语义一致性
- **HTML_PRINT `<font>` valign 属性**：为 `<font>` 标签添加 `valign` 属性（`top`/`middle`/`bottom`），控制同一行内不同字体大小文本的垂直对齐方式
  - `valign='top'`（默认）：文本顶部对齐，与现有行为一致
  - `valign='middle'`：文本垂直居中对齐
  - `valign='bottom'`：文本底部对齐
  - 无效值抛出 `CanNotInterpretAttribute` 错误
  - 嵌套的 `<font>` 标签继承外层的 `valign` 设置
  - 桌面端与 SkiaX Xamarin 端实现同步

***

## [9.0.0] — F11 全屏比例缩放

### Added

- **F11 全屏比例缩放**：按 F11 时，游戏窗口内容（字体、图片、分割线、HTML shape、ImageLayer、CBG 背景图等所有可见元素）按配置中的宽度比例缩放到全屏，适配高分辨率显示屏
  - 核心机制：在 `SKCanvas` 绘制入口处应用一次 `canvas.Scale()` 变换，所有后续绘制操作自动按比例放大
  - 不修改 `Config.FontSize`、`Config.WindowX`、`Config.DrawableWidth`——引擎继续以逻辑尺寸布局
  - 不重排显示行——避免 HTML 往返 bug
  - 鼠标坐标自动转换为逻辑坐标
  - 输入框（WinForms RichTextBox）单独缩放字体和高度
  - 支持多显示器（`Screen.FromControl` 获取当前屏幕）
  - 引入 `RenderWidth`/`RenderHeight` 属性表示逻辑渲染尺寸，`EmueraConsole.OnPaint` 及相关方法使用此属性替代 `MainPicBox.Width`/`Height`
  - 安卓端零影响（不编译桌面 `MainWindow.cs` 和 `EmueraConsole.cs`）

***

## [8.2.0] — 调试窗口自定义函数求值修复

### 引擎层修复

- **调试窗口自定义表达式函数返回值错误（WaitInput 状态）**：`console.IsRunning` 在 WaitInput 时返回 `False`，导致 `runScriptProc` 不执行函数体即退出
  - `GetValue` 新增 `forceRunning` 标志：调试求值时绕过 `console.IsRunning` 检查
  - 清除 `MethodReturnValue` 残留值：修复前一个 `#FUNCTIONS` 函数的返回值残留导致返回无关 HTML 字符串的问题
  - 修复 `NullReferenceException`：`ReturnF` 后 `currentLine` 为 null 导致 `ShiftNextLine` 崩溃
  - 修复私有变量状态泄漏：`GetValue` 失败路径未调用 `ScopeOut`
  - 修复 `currentLine` 残留：`GetValue` 成功路径恢复 `currentLine`
  - 状态损坏防护：`updateVarWatch` 异常时 `loadPrevState` 未被调用（try-finally 修复）

***

## [8.1.0] — Float 类型错误消息修复 + CanReturnFloat 动态返回类型

### 引擎层修复

- **Float 类型错误消息误报为"字符串型"**：原引擎只有 Integer/String 两种类型，错误消息使用二则判断（`== String ? Str消息 : Int消息`），Float 类型被误报为"字符串型"或"整型"
  - `#FUNCTION` 函数返回 Float 时报 `ReturnfStrInIntFunc`（"返回了字符串类型"）→ 区分 Float→`ReturnfFloatInIntFunc` / String→`ReturnfStrInIntFunc`
  - `#FUNCTIONS` 函数返回 Float 时同理 → 新增 `ReturnfFloatInStrFunc`
  - 函数参数 Float→Integer 转换报 `CanNotConvertStrToInt`（"不能从字符串型转换"）→ 报 `CanNotConvertFloatToInt`
  - 函数参数类型不匹配时 `String? Str : Int` 二则判断 → 三则：`String? Str : Float? Float : Int`（2处）
  - Ref 参数类型不匹配时缺少 Float 分支 → 添加 `Float? FloatVar : Var` 和 `Float? FloatArray : Array`
  - Float 变量赋 String 报 `SetIntToStr`（"向非整型赋整数"）→ 报 `SetStrToFloat`（"向浮点型赋字符串"）
  - Integer 变量赋 Float 报 `SetIntToStr` → 区分 Float→`SetFloatToInt` / String→`SetStrToInt`

### 引擎层变更

- **CanReturnFloat 动态返回类型机制**：POWER/SQRT/ABS 等函数根据参数类型动态返回 Integer 或 Float
  - 编译期 `GetEraType()` 检查参数中是否有 Float 类型来决定返回类型
  - 运行期 `GetReturnValue()` 通过 `HasFloatArg` 分派实际返回值
  - `FunctionMethod.CanReturnFloat` 属性标记动态返回函数
  - `FunctionMethodTerm.GetEraType()` 覆盖基类方法
  - 涉及函数：POWER, ABS, SQRT, CBRT, LOG, EXP, SIGN, LIMIT, MAX, MIN, SIN, COS, TAN, ASIN, ACOS, ATAN, FLOOR, CEIL, ROUND
- **版本签名**：`Skiav8` → `Skiav8.1`（`1824+v24+EMv18+EEv56+Skiav8.1`）

***

## [8.0.0] — ERD 系统 ALS 别名支持

### 引擎层新增

- **用户定义变量 ALS 别名支持**：`#DIM` 声明的用户变量现在可以通过 `.als` 文件定义枚举别名
  - 之前：只有系统变量（ABL/TALENT/CFLAG 等）的 CSV 文件支持 `.als` 别名文件
  - 现在：用户定义变量（如 `BUFF`）的 CSV 文件也支持对应的 `.als` 文件
  - 用法：在 `CSV/BUFF.csv` 旁放置 `CSV/BUFF.als`，格式与系统变量的 ALS 文件相同（`index,别名`）
  - 示例：`BUFF.als` 中 `1,气力` 使得 `BUFF:2:气力` 等价于 `BUFF:2:1`
  - 多维变量支持：2D/3D 变量的 ALS 文件命名与 ERD 一致（如 `BUFF@1.als`、`BUFF@2.als`）
  - 别名不覆盖 CSV 中已有的同名定义（CSV 优先）
  - 新增 `loadAliasesForUserDefined()` 方法，将别名注入 `erdNameToIntDics` 字典
  - 3 端同步：LazyLoading Desktop + SkiaX Desktop + SkiaX Xamarin

***

## [7.3.2] — Xamarin HtmlManager 颜色哨兵值同步

### 引擎层修复

- **Xamarin HtmlManager 颜色哨兵值未同步**：Xamarin 端有独立的 `HtmlManager.cs` 副本，v7.3.1 的颜色哨兵值修复未同步到此副本
  - 症状：无 `color` 属性的 `<div>` 在安卓端显示纯白背景（`Color.FromArgb(-1)` = `0xFFFFFFFF`）
  - 修复：Xamarin `HtmlManager.cs` 所有颜色哨兵值从 `-1` 改为 `int.MinValue`，守卫从 `>= 0` / `< 0` 改为 `!= int.MinValue` / `== int.MinValue`
  - 同步修复 `stringToColorInt32`：RGB 模式自动补 `0xFF` alpha，ARGB 模式用 `ToInt64` 防溢出

***

## [7.3.1] — 颜色哨兵值修复 + SETIMAGELAYERL GetLineNo 修复 + border 默认颜色

### 引擎层修复

- **颜色哨兵值 `-1` 与 `0xFFFFFFFF` 冲突**：`stringToColorInt32("#FFFFFF")` 返回 `0xFFFFFFFF`（有符号 int = -1），被守卫误判为"颜色未设置"
  - 所有颜色哨兵值从 `-1` 改为 `int.MinValue`
  - `ConsoleDivPart` 中 `color != int.MinValue` 替代 `color != -1`
  - 3 端同步修复：LazyLoading Desktop + SkiaX Desktop + SkiaX Xamarin
- **SETIMAGELAYERL 行号锚定错误**：使用 `LineCount`（逻辑行号）而非 `GetLineNo`（显示行索引），导致 Y 坐标偏移
  - 修复：改为 `exm.Console.GetLineNo`
- **HTML div border 无 bcolor 时边框不绘制**：WinForms 原版在 `colors == null` 时用 `Config.ForeColor`
  - 修复：`box.border != null && box.color == null` 时，`borderColors` 默认使用 `Config.ForeColor`
- **`stringToColorInt32` ARGB 分支 `ToInt32` 溢出**：9 位+ hex 溢出 int32
  - 修复：≤6 走 `ToInt32`（RGB），>6 走 `ToInt64`（ARGB）

### 文档更新

- SETIMAGELAYERL 锚定语义从"当前行（LINECOUNT）"修正为"当前显示行（GetLineNo）"
- HTML 语法文档新增 ARGB 颜色格式说明（`#AARRGGBB`）
- HTML 语法文档补充 `bcolor` 省略时默认文本色

***

## [7.3.0] — SETIMAGELAYERL 行相对定位（xpos/ypos）+ ARGB_TO_HTML_COLOR 工具函数

### 引擎层修改

- **SETIMAGELAYERL 参数重新设计**：API 简化为 `SETIMAGELAYERL spriteName, depth, xpos, ypos, width, height, opacity, CM_ARRAY`
  - 移除 `lineNo` 参数，始终锚定当前行（LINECOUNT），与 HTML `<img>` 参数约定一致
  - `xpos`：相对行位置的 X 偏移（与 HTML `<img>` 的 `xpos` 属性语义一致，自动包含 `ShapePositionShift`）
  - `ypos`：相对行顶边的 Y 偏移（与 HTML `<img>` 的 `ypos` 属性语义一致）
  - `xpos=0, ypos=0` 时渲染位置与同行的 `<img>` 完全一致
  - SETIMAGELAYER 与 SETIMAGELAYERL 的定位模型明确区分：绝对坐标 vs 行相对偏移

***

## [7.2.0] — 渲染管线统一 depth + SETIMAGELAYER 多精灵 + SETIMAGELAYERL + ARGB 透明度 + div height auto

### 引擎层修复

- **渲染管线统一 depth**：SETIMAGELAYER、CBG、escapedParts（含 div）共享同一 depth 排序系统
  - 修复了 div 永远在 ImageLayer 之上的问题——原来 ImageLayer 在 Step 3 整批绘制，div 在 Step 4 绘制，两套独立 depth 系统
  - `ImageLayerManager` 新增 `DrawLayersAtDepth(canvas, viewportW, viewportH, scrollY, int? depth)` 和 `GetDepths()` 方法
  - `EmueraConsole.OnPaint` 将三个 depth 源（edepth + cbgList.zdepth + idepths）合并为统一降序列表，每个 depth 先绘制 ImageLayer 再绘制 CBG/div/文本
- **SETIMAGELAYER 多精灵支持**：`ImageLayerManager._layers` 从 `Dictionary<long, ImageLayer>` 改为 `List<ImageLayer>`，同 depth 多精灵按添加顺序渲染，不再覆盖
- **SETIMAGELAYERL 新增指令**：自动 followScroll=1 + 自动 GETLINEY y 轴转换，y 参数为行号（LINECOUNT），渲染位置与 HTML img 完全一致
- **SETIMAGELAYER 空参数支持**：第 3-9 参数为空时采用默认值，只有 spriteName/depth 不可为空
- **HTML div color ARGB 支持**：`stringToColorInt32` 支持 ARGB 透明度，6 位及以下解析为 RGB（Alpha=255），6 位以上解析为 ARGB；`ConsoleDivPart` 不再强制 Alpha=255
- **HTML div height auto**：`<div>` 的 `height` 属性改为可选，省略时自动从内容行数 × 行高 + padding/border 计算高度

***

## [7.1.0] — SETIMAGELAYER 多精灵支持 + SETIMAGELAYERL + ARGB 透明度 + div height auto

### 引擎层修复

- **SETIMAGELAYER 多精灵支持**：`ImageLayerManager._layers` 从 `Dictionary<long, ImageLayer>` 改为 `List<ImageLayer>`，同 depth 多精灵按添加顺序渲染，不再覆盖
- **SETIMAGELAYERL 新增指令**：自动 followScroll=1 + 自动 GETLINEY y 轴转换，y 参数为行号（LINECOUNT），渲染位置与 HTML img 完全一致
- **SETIMAGELAYER 空参数支持**：第 3-9 参数为空时采用默认值，只有 spriteName/depth 不可为空
- **HTML div color ARGB 支持**：`stringToColorInt32` 支持 ARGB 透明度，6 位及以下解析为 RGB（Alpha=255），6 位以上解析为 ARGB；`ConsoleDivPart` 不再强制 Alpha=255
- **HTML div height auto**：`<div>` 的 `height` 属性改为可选，省略时自动从内容行数 × 行高 + padding/border 计算高度

***

## [7.0.0] — GETLINEY 表达式函数

### Added

- **GETLINEY 表达式函数** — 返回指定行号的物理 Y 坐标（左下原点，与 SETIMAGELAYER 坐标系一致）
  - `GETLINEY(lineNo)` 返回 `lineNo` 行在窗口中的物理 Y 坐标
  - 用于将 SETIMAGELAYER 图层与 HTML 文本流对齐
  - 底层复用 `EmueraConsole.GetLinePointY(int lineNo)` 方法
  - 负数参数抛出 `CodeEE`

***

## [6.2.0] — GETDISPLAYLINE 负数倒数索引

### Added

- **GETDISPLAYLINE 负数参数支持** — 负数参数表示从底部倒数索引
  - `GETDISPLAYLINE(-1)` 返回最后一行，`GETDISPLAYLINE(-2)` 返回倒数第二行
  - 原有正数索引行为不变（0=第一行）
  - 解决了 `GETDISPLAYLINE(LINECOUNT - 1)` 的语义不对齐问题：`LINECOUNT` 是逻辑行数，`GETDISPLAYLINE` 是显示行索引，两者不对齐；负数索引直接在显示行层面操作，绕过了不对齐问题
  - 修复 `long.MinValue` 和大负数 `long→int` 强转溢出问题

***

## [6.1.0] — IsFunctionMethod 边界检查 + FindContextByLabel 快照枚举

### Fixed — A 类跨平台 Bug 修复（双端受益）

- **Process.State.cs** — `IsFunctionMethod` 属性 `ArgumentOutOfRangeException`
  - `functionList[currentMin]` 在 `functionList` 被部分清除后索引越界
  - 修复：添加 `if (currentMin >= functionList.Count) return false;` 边界检查
  - 触发场景：异常路径（BEFORE_ERROR/BEFORE_THROW 处理）中 `RollbackToState()` 修改 `functionList` 但未同步 `currentMin`

- **Process.State.cs** — `FindContextByLabel` 方法 `InvalidOperationException`
  - `foreach (var ctx in stack)` 枚举 `_contextStack` 期间栈被 `ClearFunctionList()` 等操作修改
  - 修复：改用快照枚举 `foreach (var ctx in stack.ToArray())`
  - 触发场景：LOCAL/ARG 变量带 subID 访问时，`Return()` 异常触发 BEFORE_ERROR → `ClearFunctionList()` 修改 `_contextStack`

## [6.0.0] — 调试窗口修复：LOCAL@FUNCNAME + 调用栈保留 + 监视稳定性

### Fixed

- **LOCAL@FUNCNAME 检测失效** — `GetArrayLocal()` 忽略 `subID`，始终返回 `CurrentContext` 的数组。现在按 `subID` 在上下文栈中查找匹配的 `ExecutionContext`
- **错误/THROW 后调试窗口调用栈被清空** — `handleException` 后不再调用 `ClearFunctionList()`，保留调用栈供调试窗口查看。新增 `ClearFunctionListPreserveTrace()` 供 BEFORE_ERROR/BEFORE_THROW 内部使用
- **调试窗口监视含 LOCAL 变量的表达式报错** — `saveCurrentState` 克隆 state 后 `CurrentContext` 为 null，LOCAL 变量走 FallbackArray 返回空数组。现在 `Clone()` 保留对原始 `_contextStack` 的引用，`CurrentContext` 在自身栈为空时自动回退
- **调试窗口表达式函数求值后 currentLine 残留** — `Process.GetValue` 的 finally 块在成功路径下 `PopContext()` 但未恢复 `currentLine`。现在 `CaptureCallState` 同时保存 `currentLine`，成功/失败路径均恢复
- **调试窗口一个监视报错后其他监视全部失败** — 上述 currentLine 残留导致后续监视在错误函数上下文中解析私有变量。修复 currentLine 恢复后错误传播链断裂

### Changed

- `DisableBeforeErrorThrow` 配置项不再必要（错误后调用栈已默认保留），但保留以维持向后兼容
- 新增 `ProcessState.ContextStackCount` 属性

***

## [5.2.0] — DisableBeforeErrorThrow 配置项：保留调试函数栈

### Added

- **DisableBeforeErrorThrow 配置项** — 新增配置选项，启用后跳过 BEFORE_ERROR/BEFORE_THROW 事件函数，直接抛出异常。解决这两个事件在异常处理时清空函数栈的问题，使调试窗口能在异常发生时正确显示调用栈和局部变量。默认关闭以保持向后兼容。

### Fixed

- 调试窗口在 THROW 或错误发生时无法监视函数参数的问题（需启用 DisableBeforeErrorThrow）

### Xamarin 移植注意

- Xamarin 端 `ConfigData.SetDefault()` 已同步添加对应 ConfigItem（参考 v0.60.2 PluginAvailableWarn NRE 修复）

***

## [5.1.0] — EEv56 上游对齐：PluginAvailableWarn + TOOLTIP 回退

### Changed — 上游对齐（emuera.em EEv56）

- **PluginAvailableWarn 配置项**（ee commit `0abdff8`）
  - 移除 `pluginsAware.txt` 安全检查机制（原机制：文件不存在时 throw ExeEE 阻止运行）
  - 新增 `ConfigCode.PluginAvailableWarn` 配置项（默认 true），检测到 Plugins 目录有 DLL 时打印警告
  - 新增 `GlobalStatic.ExistPlugin` 标志，`PluginManager.LoadPlugins()` 中根据 DLL 存在性设置
  - 新增 `Lang.PluginAvailable` 翻译字符串
  - 警告内容：「注意：外部插件功能已启用。因该功能引发的问题不在Emuera支持范围内」
  - WinForms ConfigDialog 新增 checkBox36 UI 控件（仅 WinForms 端，SkiaX 不使用 ConfigDialog）

- **TOOLTIP 默认设置回退**（ee commit `07e58ac`）
  - 当 ToolTip 三项设置均为默认值（OwnerDraw=false, InitialDelay=0, tooltip_duration=0）时，使用简单 `SetToolTip()` 而非异步 `Task.Run`
  - 修复默认配置下 TOOLTIP 显示延迟问题（异步路径的 InitialDelay 等待 + SynchronizationContext 调度开销）
  - 仅影响 Desktop 端（WinForms + SkiaX Desktop），Xamarin 端 TOOLTIP 实现不同无需修改

- **版本号更新**（ee commit `26a35dc`）
  - EEv55 → EEv56
  - Skia 版本号 v5 → v5.1

### Fixed

- **设置窗口在 TINPUT 定时器运行时无法交互** — `ShowConfigDialog()` 使用模态 `ShowDialog()`，但 TINPUTNF 的 `System.Timers.Timer` 仍在运行，超时后触发 `RunEmueraProgram` 占用主线程导致设置窗口无响应
  - `EmueraConsole.cs`：新增 `PauseTimer()` / `ResumeTimer()` 方法，暂停/恢复 genericTimer 并重置计时起点
  - `MainWindow.cs`：`ShowConfigDialog()` 中打开对话框前暂停定时器，关闭后恢复

- **系统页 checkBoxUseLazyLoading 缺少说明文本** — 控件在 Designer 中创建但未设置 Text、未绑定 ConfigCode
  - `ConfigDialog.cs`：添加 `checkBoxUseLazyLoading.Text`（`Lang.UI.ConfigDialog.System.UseLazyLoading`）
  - `ConfigDialog.cs`：SetConfig 中绑定 `ConfigCode.UseLazyLoading`，SaveConfig 中保存值

- **PluginAvailableWarn 英文描述拼写错误** — `"If available pllugins, Show warning"` → `"Plugin available warning"`
  - `ConfigData.cs`：修正拼写（`pllugins` → `plugins`），改为名词性短语与其他条目风格一致

- **Program.cs bgm.close 注释恢复** — ee 恢复了被注释掉的 `bgm.close()` / `sound[].close()`，本仓库已在 A 类修复中取消注释，无需额外操作

***

## [5.0.0] — T 前缀 NF 后缀指令 + 自由滚动 + HOVER_PAUSE

### Added

- **NF 后缀指令**：`TINPUTNF`, `TINPUTSNF`, `TONEINPUTNF`, `TONEINPUTSNF`
  - 与原版 TINPUT/TINPUTS/TONEINPUT/TONEINPUTS 参数和返回值相同，但不强制滚动到底部
  - NF = NoFocus，进入 `ConsoleState.WaitInputNoFocus` 状态，不调用 `ApplyTextBoxChanges()`
  - 仅 T 前缀指令提供 NF 变体（INPUT/INPUTS 全阻塞无轮询，NF 无意义）
  - 用 `TINPUTSNF` 替代 AWAIT+GETKEYTRIGGERED 轮询 hack

- **ConsoleState.WaitInputNoFocus = 22**：与 `WaitInput` 唯一区别是不调用 `ApplyTextBoxChanges()`
- **InputRequest.NoFocus**：布尔标志，T 前缀 NF 变体通过 `noFocus` 构造参数设置
- **EmueraConsole.WaitInputNoFocus()**：设置 `WaitInputNoFocus` 状态
- **EmueraConsole.IsWaitInputState**：替代 28 处 `state == ConsoleState.WaitInput` 判断

### Fixed

- **NF 滚动机制**：`nfUserScrolledBack` 标志记录用户上滚意图；`nfScrollOffsetFromBottom` 保存偏移量；`WaitInput` 入口强制回底；`RefreshStrings` 跳过 NF 上滚时的中间渲染
- **HOVER_PAUSE 悬停暂停**：鼠标悬停按钮时暂停动画，离开时恢复。4 个地图函数统一应用

***

## [4.3.1] — GETKEY 解耦：Latch 泄漏修复

### Fixed — AWAIT 循环首次迭代虚假鼠标点击

- **EmueraConsole.cs** — `Await()` 方法在 `DoEvents()` 前调用 `WinInput.ClearLatches()`
  - 根因：INPUTS/TINPUTS 模式下 `MouseDown` 事件设置 `_keyLatch[1]=1`，但内置输入系统不调用 `GETKEYTRIGGERED` 消费 latch
  - 从 INPUTS 切换到 AWAIT 循环时，残留 latch 被 `GETKEYTRIGGERED(1)` 消费，产生虚假点击
  - 现象：qol_MAP 地图首次进入时大概率立即退出（鼠标左键虚假触发）
  - 修复：每次 `Await()` 迭代开始前清除所有残留 latch，`DoEvents()` 产生的新 latch 由 `GETKEYTRIGGERED` 正常消费

- **WinInput.cs** — 新增 `ClearLatches()` 方法
  - 原子清除 `_keyLatch` 数组所有元素为 0
  - 防止跨输入模式（INPUTS → AWAIT）的 latch 泄漏

***

## [4.3.0] — PRINTC 像素制表重构：跨平台列对齐统一

### Fixed — PRINTFORMLC 中文环境列错位（回归修复）

- **EmueraConsole.Print.cs** — `CreateTypeCString` 中 `Config.Encode.GetByteCount(str)` 默认 UTF-8 编码下 CJK 字符=3字节，但 `Config.PrintCLength` 以半角字符为单位（CJK=2）
  - A24 修复将编码从 Shift-JIS 改为 Config.Encode 后引入回归
  - 修复：改用 `LangManager.GetStrlenLang(str)`，基于语言设置的 ANSI 编码（中文=GB2312/936，日文=Shift-JIS/932）计算字节长度

### Changed — PrintC/PrintButtonC 从字节制表重构为像素制表

- **EmueraConsole.Print.cs** — 删除 `CreateTypeCString` 方法，`PrintC`/`PrintButtonC` 改用像素制表路径
  - 旧方案：字节长度计算补空格字符 → while 循环删空格微调 → 受编码和字体 hinting 影响
  - 新方案：`StringMeasure.GetDisplayLength` 测量内容像素宽度 → `ConsoleSpacePart` 像素矩形填充差值
  - 与 `PrintHtmlC` 共享同一套像素制表理念，确保 WinForms + SkiaX 双端对齐一致
  - 删除 `printCWidthL`/`printCWidthL2`（仅旧 while 循环使用）
  - 根因分析：等宽字体 `N × charWidth ≠ stringWidth`（字体 hinting/kerning 截断），WinForms GDI 整串绘制误差被吸收，SkiaX 逐字符绘制误差累积为可见偏移

### 同步修改

- **SkiaX Desktop** (`Emuera/UI/Game/EmueraConsole.Print.cs`) — 同步重构
- **SkiaX Xamarin** (`Emuera.Xamarin/Platform/GameView/EmueraConsole.Print.cs`) — 同步重构

***

## [4.2.0] — FONTBOLD/FONTITALIC/FONTREGULAR 跨平台修复 + GETPLATFORM API

### Fixed — 移动端字体样式指令空操作导致 Bold 泄漏

- **Instraction.Child.cs** — `FONTBOLD`/`FONTITALIC`/`FONTREGULAR` 在非 Windows 平台是空操作（`if (!OperatingSystem.IsWindows()) return;`）
  - `FONTSTYLE` 命令无此限制，在移动端正常执行
  - 不对称导致：`FONTSTYLE 1` 设置 Bold 后 `FONTREGULAR` 无法恢复 → Bold 泄漏 → `GETSTYLE()` 返回 1 → `HTMLWRAP(STYLE_FLAG=-1)` 生成 `<b>` 标签 → 嵌套 → SkiaX HtmlManager 抛出"标签重复使用"错误
  - 修复：移除三个指令的 `!IsWindows()` 限制，`FontStyle` 枚举是纯内存操作，不依赖平台 API

### Added — ERB 平台检测 API

- **GETPLATFORM()** — 返回当前运行平台的整数编码
  - 0=Windows, 1=Android, 2=iOS, 3=macOS, 4=Linux, 5=Unknown
  - `CanRestructure = true`（纯函数，编译期可常量折叠）
  - ERB 脚本可通过 `IF GETPLATFORM() == 0` 等方式做平台条件分支

***

## [4.1.4] — GETKEY/GETKEYTRIGGERED 鼠标按键修复

### Fixed — 跨平台回流引入的回归 Bug

- **MainWindow.cs** — `GETKEYTRIGGERED(1/2/4)` 鼠标按键永远返回 0（A35）
  - V4.1.0 将 `WinInput.GetKeyState` 从 Win32 `user32.dll GetKeyState` 改为事件驱动的 `_keyState` 数组
  - `SetKeyPressed`/`SetKeyReleased` 只在 `richTextBox1_KeyDown`/`KeyUp` 中调用，鼠标按键不触发 `KeyDown` 事件
  - 导致 `GETKEYTRIGGERED(1)` (VK_LBUTTON)、`GETKEYTRIGGERED(2)` (VK_RBUTTON)、`GETKEYTRIGGERED(4)` (VK_MBUTTON) 永远返回 0
  - 修复：在 `mainPicBox_MouseDown`/`mainPicBox_MouseUp` 中添加 `WinInput.SetKeyPressed`/`SetKeyReleased` 映射鼠标按键到 VK_LBUTTON/VK_RBUTTON/VK_MBUTTON
  - 对应 commit `63afa0d`（跨平台音频架构重构）引入的回归

- **WinInput.cs / Creator.Method.cs** — 快速鼠标点击在 AWAIT 循环中丢失（A35 补充修复）
  - 根因：`MouseDown` + `MouseUp` 可能在同一个 `DoEvents()` 中被处理，`SetKeyReleased` 立即清除 `_keyState`，导致 `GETKEYTRIGGERED` 读到 0
  - V3 的 Win32 `GetKeyState` 直接读硬件状态，不受消息队列时序影响
  - 修复：添加 `_keyLatch` 锁存数组，`SetKeyPressed` 时置 1，`GETKEYTRIGGERED` 优先消费 latch（`ConsumeKeyLatch`），确保即使按键已释放也能检测到按下事件

***

## [4.1.3] — 移除废弃的 #FUNCTION ... 可变参数语法

### Removed — 废弃语法清理

- **UserDefinedFunctionDataArgType** — 移除 `__Variadic = 0x80` 枚举值
  - `#FUNCTION` 声明中的 `...` 可变参数语法与词法分析器的浮点数解析冲突，已废弃
  - 可变参数统一通过 `VARIADIC` 关键字在函数定义中声明（`@FUNC(VARIADIC ARG:0)`），`#FUNCTION` 声明不包含可变参数信息
- **UserDefinedFunction.cs** — 移除 `case '.'` 解析代码和 `state == 7` 处理
- **UserDefinedRefMethod.cs** — 移除 `__Variadic` 标志匹配（2 处）

***

## [4.1.2] — debug_log 持续写入修复

### Fixed — debug_log 不再持续写入

- **Process.cs / Process.ScriptProc.cs** — `DebugLogEnabled` 一旦被设为 `true`（异常或 THROW 触发）后永不重置，导致后续正常执行流程持续写日志
  - 根因：`catch` 块和 `THROW` 指令中 `DebugLogEnabled = true`，但所有 `return`/`break` 路径均未重置为 `false`
  - 影响：WinForms 中 THROW 后程序退出影响不大；Android app 返回游戏列表后进程继续，`DebugLogEnabled` 保持 `true`，下次进入游戏时 `IntoFunction`/`ReturnF`/`ClearFunctionList`/`GetValue` 等高频调用持续写日志，导致 debug_log.log 快速增长
  - 修复：在所有异常处理结束路径（`ClearFunctionList` 之后）和 THROW 的所有 `break` 路径前重置 `DebugLogEnabled = false`

***

## [4.1.1] — 音频 API Bug 修复（A33-A34 回流）

### Fixed — 内核 Bug 修复（A类，从 feature/xamarin 回流）

- **Creator.Method.cs** — ISPLAYINGSOUND 死代码 + 无限循环（A33）
  - `arguments[0] == null` 永假：在调用 `arguments[0].GetIntValue(exm)` 之后，`arguments[0]` 不可能为 null
  - for 循环条件 `channelId < GlobalStatic.Sound.Length` 应为 `i < GlobalStatic.Sound.Length`，使用 `channelId` 导致死循环
  - 修复：简化为直接检查指定通道是否正在播放

- **Creator.Method.cs** — SOUNDCONTROL 注释错误（A34）
  - 注释 `2=变速` 与实际 switch 逻辑不一致（action=2 是停止，action=3 才是变速）
  - 修正注释为 `0=暂停, 1=恢复, 2=停止, 3=变速`

***

## [4.1.0] — 跨平台音频架构重构 + 回流修复

### Changed — 音频架构重构（跨平台基础建设）

- **Sound.cs** — 新增音频播放基类
  - 提取虚方法：play/stop/pause/resume/close/isPlaying/setVolume/getVolume/setSpeed/getSpeed/GetTotalTime/GetCurrentTime/SetPreservePitch
  - 新增 `Sound.Factory` 静态工厂属性，宿主程序设置平台实现（WinForms→NAudioSound，Android→AndroidSound）
  - 内核代码通过 Factory 创建实例，消除平台直接依赖

- **Sound.NAudio.cs** — NAudioSound 重构为 Sound 子类
  - 原 `Sound` 类重命名为 `NAudioSound : Sound, ISampleProvider`
  - 所有方法加 `override`，移除重复 `Playing` 字段（使用基类）
  - `SoundMixer.PlaySound/StopSound` 参数类型改为 `NAudioSound`

- **GlobalStatic.cs** — 去除 NAudioSound 直接依赖
  - `Sound[]` 和 `Bgm` 初始化使用基类 `Sound`
  - `Reset()` 中 stop+close 后用 `Sound.Factory()` 重建实例

- **Program.cs** — WinForms 入口设置 Factory
  - `Sound.Factory = () => new NAudioSound()` + `GlobalStatic.Bgm = Sound.Factory()`

- **Creator.Method.cs / Instraction.Child.cs** — 所有 `new Sound()` 改为 `Sound.Factory()`
  - 确保运行时创建平台正确的实例

### Fixed — 内核 Bug 修复

- **EraStreamReader.cs** — try 块缺少 catch 导致 CS1524
  - 添加 `catch { return false; }`

## [4.0.0] — A类修复回流（第三轮）+ BINPUT 计数修复

### Fixed — 内核 Bug 修复（A类，从 EmueraFL 闭源引擎回溯）

> 以下修复源自 EmueraFL（Kom1 闭源引擎）commit 历史中的引擎 bug 描述，我们在源码中验证并修复。

- **GraphicsImage.cs** — GSetFont Dispose 缓存共享 SKFont（A27）
  - `FontFactory.GetFont` 返回缓存共享的 SKFont 对象，`GSetFont` 中 `font.Dispose()` 会使缓存中的引用失效
  - 多次 GSETFONT 且参数组合有重复时（如先 Regular 再 Bold 再切回 Regular），缓存返回已被 Dispose 的 SKFont → 崩溃
  - 修复：移除 `GSetFont` 中的 `font.Dispose()` 调用，FontFactory 统一管理 SKFont 生命周期
  - 对应 EmueraFL commit `1ee5d509`

- **GraphicsImage.cs** — 属性无 null 保护（A28）
  - `Fontname`/`Fontsize`/`Fnt`/`Pen`/`Brush` 属性直接访问字段，无 null 检查
  - GCREATE 后未 GSETFONT/GSETPEN/GSETBRUSH 就调用 GGETFONT/GGETPEN/GGETBRUSH 会 NRE
  - 修复：`Fontname` 返回 `font?.Typeface?.FamilyName ?? ""`，`Fontsize` 返回 `font != null ? (int)font.Size : 0`
  - 修复：新增 `PenColorArgb`/`PenWidth`/`BrushColorArgb` null-safe 属性，`GGETPEN`/`GGETPENWIDTH`/`GGETBRUSH` 改用这些属性，未设置时返回 0 而非 NRE
  - `Fnt`/`Pen`/`Brush` 保持返回原始字段（null 语义由内部调用方处理）
  - 对应 EmueraFL commit `4ce390b0`

### Fixed — BINPUT 按钮计数修复

- **Instraction.Child.cs** — BINPUT/BINPUTS/ONEBINPUT/ONEBINPUTS EscapedParts 计数早期退出
  - EscapedParts 计数循环中，找到第一个 div 按钮后 `goto loopend` 跳出，其余 div 按钮未计入 count
  - 修复：移除 `goto loopend`，遍历所有 div 的所有按钮，确保计数准确
  - 影响：非功能 Bug（count>0 即进 WaitInput 流程，匹配阶段无此问题），仅计数值更精确

### Changed — 版本号

- Skia 变体版本号从 3.x 升级到 **4.0.0**（A类修复累积 + BINPUT 修复）
- `InformationalVersion` 从 `Skia3` 更新为 `Skia4`

## [3.9.1] — A类修复回流（第二轮）+ 上游对齐 + EmueraFL bug 修复

### Fixed — 内核 Bug 修复（A类，从 feature/xamarin 回流）

> 以下修复源自 erafl-CHS 在 Xamarin 端运行时发现的跨平台 Bug，WinForms 版同样受益。

- **Creator.Method.cs** — ENUMFILES 路径修复（A23）
  - `EnumFilesMethod` 返回绝对路径，`LOADTEXT` 的 `GetValidPath` 拒绝绝对路径导致 `XML_GET` 解析失败
  - 使用 `Path.GetRelativePath(Program.ExeDir, files[i])` 将绝对路径转为相对路径
  - 对齐上游 ee+em a4d3665 + 1c495b5（上游先用了 `Path.GetRelativePath(dir, ...)` 后修正为 `Program.ExeDir`）

- **EmueraConsole.Print.cs** — PRINTFORMC 编码崩溃修复（A24）
  - 硬编码 `Shift-JIS` 无法编码中文等非日文字符，且无 `ReplacementFallback` 导致崩溃
  - 用 `Config.Encode.CodePage` + `EncoderFallback.ReplacementFallback` 替换，尊重 `DEFAULT ANSI ENCODING` 配置

- **HtmlManager.cs** — HTML 自闭合 div 标签支持（A25）
  - `<div ... />` 自闭合标签语法未被解析器支持，`/` 被当作 `OperatorCode.Div` 导致属性解析失败
  - 在 div 属性解析循环中检测 `</>` 并创建空 `ConsoleDivPart`
  - 根因：`XML_GET` 序列化空 div 元素按 XML 规范输出 `<div ... />`，但 HTML 解析器不支持（同一引擎的输出和输入不兼容）

- **Utils.cs** — `GetValidPath` 文档注释同步
  - 同步上游 ee+em a4d3665 的注释：标注 `GetValidPath` 返回绝对路径，调用方需自行 `GetRelativePath`

### Fixed — EmueraFL bug 修复（从闭源引擎 commit 提取）

> 以下修复源自 EmueraFL（Kom1 闭源引擎）commit 历史中的引擎 bug 描述，我们在源码中验证并修复。

- **Creator.Method.cs** — GSETFONT FontStyle 丢失（A26）
  - `GSETFONT` 从 `Pfc.Families` 找到字体时，`new SKFont(SKTypeface.FromFamilyName(...), fontsize)` 未传入 `fs` 参数
  - 导致 Bold/Italic/Underline/Strikeout 样式被忽略，始终为 Regular
  - 修复：改为 `FontFactory.GetFont(ff.Name, fs, fontsize)` 统一处理
  - 对应 EmueraFL commit `ae958303`

***

## [3.9.0] — A类修复回流 + 编译警告修复

### Fixed — 内核 Bug 修复（A类，从 feature/xamarin 回流）

> 以下修复源自 Xamarin 移植过程中发现的跨平台 Bug，WinForms 版同样受益。

- **Process.State.cs** — 4 项修复
  - `ShiftNextLine` null guard：`currentLine==null` 时直接 return，防止空栈 NRE（A1）
  - `ReturnF` 空栈 guard：`functionList.Count==0` 时安全退出（A2）
  - `CurrentLabel` null 检查：DebugMode 追踪日志中 `called.CurrentLabel` 可能为 null，添加 guard（A3）
  - BEFORE_ERROR/BEFORE_THROW 逻辑简化：合并两个 BEFORE_THROW 分支为单一条件判断，移除冗余 `GameProcProcess.DebugLog` 调用，逻辑等价（A4）

- **Process.LazyLoading.cs** — 2 项修复
  - `LoadLazyLoadingFolders`：同时替换 `\` 和 `/` 为 `Path.DirectorySeparatorChar`，不再依赖 `RuntimeInformation.IsOSPlatform`（A5）
  - `ErbPath`：从 `string.Create("ERB/" + a)` 简化为 `Program.ErbDir + a`，使用已有的跨平台路径属性（A6）

- **CharacterData.cs** — 数组 null 检查
  - `SaveToStreamBinary`：1D/2D 数组 `dataIntegerArray`/`dataStringArray`/`dataFloatArray` 在 `ToArray()`/`WriteWithKey` 前检查 null，防止空角色数据保存崩溃（A7）

- **VariableEvaluator.cs** — StainDefault null 兜底
  - `setDefaultStain`：`Config.StainDefault ?? new List<long>(new long[] { 0, 0, 2, 1, 8 })`，防止配置缺失时 NRE（A8）

- **Instraction.Child.cs** — 2 项修复
  - CALLPLUGIN null guard：`arg.CallFunc == null` 时设置 RESULT=0 并 return，防止插件未加载时 NRE（A11）
  - TIMES 溢出：`null` → `default(ScriptPosition)`，修复 `PrintWarning` 参数类型（A12）

- **Creator.Method.cs** — GetCurrentProcess try-catch
  - `GetMemoryUseMethod`/`ClearMemoryMethod`：`Process.GetCurrentProcess()` 包裹 try-catch，Android 上可能抛异常，返回 0L 降级（A16）

- **Config.cs** — 属性可见性改 internal
  - 17 个配置属性从 `private set` 改为 `internal set`，允许 Xamarin 项目覆盖配置值（A21）

- **OperatorMethod.cs** — 溢出警告参数修正
  - `null` → `default(ScriptPosition)`：4 处整数溢出警告的第2参数从 null 改为 default(ScriptPosition)，修复 PrintWarning 参数类型

### Fixed — 编译警告修复（1035→240，减少 77%）

- **CA2200** — `Instraction.Child.cs`：`throw e` → `throw`，保留原始异常堆栈
- **SYSLIB0014** — `Instraction.Child.cs`：`WebClient` → `HttpClient`，移除过时 API
- **CS4014** — `MainWindow.cs`：未 await 的 `ReloadPartialErb` 调用添加 `_ =` 丢弃标记
- **CA1069** — `VariableCode.cs`：枚举添加 `[Flags]` 属性和 `SuppressMessage`，`__COUNT_*__` 值重复是设计意图
- **CA1806** — `WinmmTimer.cs`：检查 `timeBeginPeriod`/`timeEndPeriod` 返回值
- **CA1825** — `VariableData.cs`/`CharacterData.cs`/`Creator.Method.cs`：零长度数组 `new T[0]` → `Array.Empty<T>()`
- **CA1834** — 7 个文件：单字符 `Append("x")` → `Append('x')`，使用 char 重载
- **CA1854** — 9 个文件：`ContainsKey` + 索引器 → `TryGetValue`，消除双重字典查找

***

## [3.8.3] — 上游对齐（BREAKBUTTON + 调试模式不关闭窗口）

### Added

- **BREAKBUTTON 指令**（源自 ee+em/master）
  - `BREAKBUTTON` — 强制中断当前按钮等待，立即刷新显示
  - 调用 `EmueraConsole.forceUpdateGeneration()` 实现
  - 可选参数，用于需要强制刷新 UI 的场景
- **调试模式下错误时不关闭窗口**（源自 ee+em/master，CRER 氏补丁）
  - `ConsoleState.Error` 状态下若 `Program.DebugMode` 为 true 则直接返回，不执行关闭流程

### Changed

- **.gitignore 合并优化**：融合 ee+em/master 的组织方式与 feature/xamarin 的通配符覆盖（`**/bin/*`、`**/obj/*`、`**/artifacts/**`、`*.user`、`*.suo`）

***

## [3.8.2] — 运算符反向映射修复

### Fixed

- **OperatorCode.opDictionary 丢失 `/`, `%`, `==` 三个条目**（上游缺陷修复）
  - 上游 emuera.em 的 `opDictionary` 集合初始化器中遗漏了 `Div`(`/`)、`Mod`(`%`)、`Equal`(`==`) 三个运算符的反向映射
  - 导致 `ToOperatorString()` 对这三个运算符返回空字符串，影响错误消息的可读性（如"无法将运算符  应用于整数类型"）
  - 运算符本身的计算不受影响（`/`、`%`、`==` 在表达式中正常工作），仅影响错误提示
  - XEmuera-1 使用 `.Add()` 静态构造函数初始化，条目完整，不受此缺陷影响

***

## [3.8.1] — SELECTCASE 跳转表增强 + TOSTRF 可选参数

### Fixed

- **SELECTCASE 跳转表现在支持可折叠常量的表达式函数**
  - `TryBuild()` 中当 `LeftTerm.IsConst` 为 `false` 时尝试调用 `Restructure(null)` 折叠表达式
  - 纯函数（如 `ABS(3)`、`SIN(0)`、`TOINT("123")` 等 `CanRestructure=true` 的函数）可被折叠为 `SingleTerm`，参与跳转表 O(1) 查找
  - 有副作用或依赖运行时状态的函数（如 `RAND()`、`RESULT`、`GETTIME()` 等 `CanRestructure=false`）不受影响，自动回退到线性扫描
  - try-catch 包裹 `Restructure` 调用，折叠失败时安全回退到线性扫描
- **SELECTCASE 跳转表重复值处理策略（FIFO）**
  - 重复的 CASE 值保留第一个出现的分枝，后续重复项触发 warning 后跳过
  - 此行为与线性扫描的 fallthrough 语义一致，且不影响跳转表的确定性
- **TOSTRF 第二参数现在可省略**
  - 修复了 `argumentTypeArray` 导致强制校验参数个数、第二参数无法省略的问题
  - 改用 `argumentTypeArrayEx` + `OmitStart = 1`，允许 `TOSTRF(value)` 单参数调用
  - 扩展 `ArgType` 枚举增加 `Float` 类型，完善浮点参数类型支持

## [3.8.0] — BEFORE_THROW/BEFORE_ERROR 事件 + TEXT_BGC_ON/TEXT_BGC_OFF + STRICT_FONT_FALLBACK

### Added

- **BEFORE_THROW / BEFORE_ERROR 事件函数**
  - `BEFORE_THROW`：在 `THROW` 指令抛出异常前调用，允许脚本拦截和处理异常
  - `BEFORE_ERROR`：在任何错误第一次发生时调用，提供错误处理的钩子
  - 若事件函数存在，异常会被延迟抛出，允许脚本进行清理或恢复操作
- **TEXT_BGC_ON / TEXT_BGC_OFF 文本背景色控制**（SK 专属）
  - `TEXT_BGC_ON R, G, B, Alpha%`：为后续所有行设置整行背景色（Alpha 为 0～100 不透明度）
  - `TEXT_BGC_OFF`：清除背景色，恢复透明
  - 背景以行全宽 × 行高的矩形绘制，仅当行内存在实际文本时才绘制
- **STRICT_FONT_FALLBACK 严格字体回退模式**（SK 专属）
  - `STRICT_FONT_FALLBACK value`：设为 1 启用严格模式，不存在字形的字符显示为 □（tofu）而非回退字体
  - 设为 0 恢复默认回退行为
  
## [3.7.0] — SQL_CONNECTION_OPEN 增强

### Added

- **SQL_CONNECTION_OPEN 便利函数**（源自 DotNet）
  - `SQL_CONNECTION_OPEN(string name)` — 自动在 `sav/sql/` 目录下创建/打开 SQLite 数据库连接
  - 若同名连接已存在则自动关闭重建

### Fixed

- **SQL_CONNECTION_OPEN 数据库崩溃损坏风险**：`PRAGMA journal_mode=OFF; synchronous=OFF` 改为 `WAL; NORMAL`，兼顾写入性能与崩溃安全
- **SQL_CONNECTION_OPEN 路径穿越漏洞**：`name` 参数增加非法字符和 `..` 校验，阻止 ERB 脚本穿透 `sav/sql/` 目录
- **SQL_CONNECTION_OPEN 连接句柄泄露**：`conn.Open()` 后 PRAGMA 执行失败时未 Dispose，已加 try-catch 防护
- **SQL_CONNECTION_OPEN 路径拼接不规范**：`$"{dir}{name}.db"` 改为 `Path.Combine(dir, $"{name}.db")`

### Changed

- **SQL_CONNECTION_OPEN PRAGMA 策略调整**：DotNet 上游使用 `journal_mode=OFF; synchronous=OFF` 追求极致写入速度但存在崩溃损坏风险；Skia 变体改为 `WAL; NORMAL`，写入性能接近 OFF 模式且崩溃时数据库不会损坏
- **SQL 泛型重构**
  - `SqlManager` 内部 `ExecuteScalarLong`/`ExecuteScalarString`/`ExecuteScalarFloat` 合并为泛型 `ExecuteScalar<T>`
  - 保留所有 ERB 层 API 不变（`SQL_EXECUTE_SCALAR_LONG`/`STRING`/`FLOAT`）
  
## [3.6.0] — G_POLYGON 多边形绘制 + 文字装饰线

### Added

- **G_POLYGON 多边形指令集**（源自 DotNet）
  - `G_POLYGON_DRAW(int ID)` — 用当前画笔描边多边形
  - `G_POLYGON_FILL(int ID)` — 用当前画刷填充多边形
  - `G_POLYGON_POINT_ADD(int ID, int x, int y)` — 添加多边形顶点
  - `G_POLYGON_POINT_CLEAR(int ID)` — 清除所有顶点
  - `GraphicsImage` 新增 `_points` 字段及 `GDrawPolygon`/`GFillPolygon`/`GDrawPolygonAddPoint`/`GDrawPolygonClearPoint` 方法
  - 仅 Skia 模式可用（GDI 模式抛出 CodeEE）
- **文字装饰线渲染**（源自 DotNet）
  - `StringStyle` 新增 `HasUnderline` / `HasStrikeout` 属性，在 `FontStyle` setter 中自动同步
  - `ConsoleStyledString.DrawTo` 在 Skia 路径中绘制下划线和删除线
  - 使用 `SKFont.Metrics.UnderlinePosition` / `StrikeoutPosition` 定位装饰线
  - 支持 `FONTSTYLE` 指令的 Underline(8) / Strikeout(4) 位掩码


***

## [3.5.0] — Stopwatch 高精度计时 + 图像翻转 + HTML DisplayMode

### Added

- **Stopwatch 高精度计时重构**（源自 DotNet）
  - `SpriteAnime` / `SpriteAnimated` 动画帧计时从 `DateTime.Now` 迁移到 `Stopwatch.GetTimestamp()` + `Stopwatch.GetElapsedTime()`
  - 消除 `DateTime.Now` 的系统时钟精度限制（~15ms），提升动画帧率稳定性
  - 暂停/恢复逻辑同步迁移：`PauseAnimation()` / `ResumeAnimation()` 使用 timestamp 差值计算
- **图像翻转逻辑**（源自 DotNet）
  - `ASpriteSingle.GraphicsDraw` 支持 `destRect.Width`/`Height` 为负值时自动翻转
  - 使用 `canvas.Scale(sx, sy)` 实现水平/垂直翻转，同时支持带 `SKColorFilter` 的翻转渲染
- **HTML DisplayMode 属性移植**（源自 DotNet）
  - `<img>` 标签新增 `display` 属性：`relative`（默认）/ `absolute-lefttop` / `absolute-leftbottom`
  - `<img>` 标签新增 `xpos` 属性：绝对定位时的 X 坐标
  - `<div>` 标签 `display` 属性扩展支持 `absolute-lefttop` / `absolute-leftbottom`
  - `ConsoleImagePart.DrawTo` 实现三种定位模式：相对定位、左上角绝对定位、左下角绝对定位
  - `ConsoleDivPart.DrawTo` 同步支持三种 DisplayMode

***

## [3.4.0] — GETCSVNOBY* 名字反查 + MATCHALL 全量搜索 + Preload 优化

### Added

- **GETCSVNOBY* 名字反查**（源自 DotNet）
  - `GETCSVNOBYNAME(str)` / `GETCSVNOBYNICKNAME(str)` / `GETCSVNOBYCALLNAME(str)` / `GETCSVNOBYMASTERNAME(str)`
  - 通过 NAME/NICKNAME/CALLNAME/MASTERNAME 反查角色模板编号，O(1) 查找
  - 未找到返回 -1
- **MATCHALL / MATCHALLEX 全量搜索**（源自 DotNet，重新设计）
  - `MATCHALL(var, value[, beg, end[, outArr]])` — 变量引用形式
  - `MATCHALLEX("varName", value[, beg, end[, outArr]])` — 字符串变量名形式
  - 返回匹配计数，第五参数输出索引数组（从 0 开始）
  - 比 DotNet 指令形式更灵活：不污染 RESULT，可在表达式中使用
- **Preload 字节级优化**（源自 DotNet）
  - 启动时将 ERB/CSV 文件一次性预加载到内存
  - `EraStreamReader.OpenOnCache()` 从内存读取而非磁盘 IO
  - `ConstantData.cs` 中 CSV 加载改用 `OpenOnCache()` 充分利用缓存
  - .NET 8 内存流方案，解决编码兼容性与 BOM 剥离问题

### Fixed

- **METHOD_Instruction Float 分支缺失**：Float 表达式函数（TOFLOAT 等 8 个）用作命令时抛出异常，已添加 `EraType.Float` 分支写入 `RESULTF`
- **TOINT 非法输入崩溃**：增加 try-catch 拦截非法字符串转换，无法解析时返回 0（源自 DotNet）
- **MainWindow console null 崩溃**：ShowConfigDialog 和剪贴板处理器加 null 检查（源自 DotNet）
- **PrintStringBuffer 空数组越界**：Flush() 中 ButtonsToDisplayLines 返回空数组时跳过 ret[^1] 访问（源自 DotNet）
- **SKPaint 资源泄漏**：Creator.Method.cs 补全 `using var`，防止非托管内存泄漏（源自 DotNet）

### Changed

- **教程交叉引用**：`line-types.zh.md`、`index.zh.md`、`CALLF.zh.md` 添加命令/表达式语法交叉引用

***

## [3.3.0] — SELECTCASE 编译期跳转表优化

### Added

- **SELECTCASE 编译期跳转表优化**（Phase 4.2+4.6）
  - `SelectCaseJumpTable` 核心类：编译期构建 `Dictionary<long/string/double, InstructionLine>` 跳转表
  - `TryBuild()` 编译期构建：遍历 IfCaseList，检查每个 CaseExpression 是否 `CaseType == Normal && LeftTerm.IsConst`
  - 不可优化时（含 TO/IS/非常量/重复键）自动返回 null，fallback 到线性扫描
  - `Lookup()` 运行时 O(1) 查找，未命中时返回 CASEELSE 或 ENDSELECT 行
  - `AExpression.IsConst` 属性：`SingleTerm` override 为 true，复合表达式和变量引用默认 false
  - `InstructionLine.SelectCaseJumpTable` 字段存储编译期跳转表
  - `SELECTCASE_Instruction` 快速路径：有跳转表时直接 Lookup + JumpTo，跳过线性扫描

***

## [3.2.0] — SETIMAGELAYER 图层渲染 + CBGSETSPRITE 升级

### Added

- **SETIMAGELAYER 图层渲染指令集**（Phase 5.11）
  - `SETIMAGELAYER spriteName, depth, x, y, width, height, opacity, CM_ARRAY, followScroll` — 在独立图层上渲染 Sprite
  - `EXISTSIMAGELAYER(depth)` — 检测指定深度图层是否存在
  - `CLEARIMAGELAYER depth` — 清除指定深度图层
  - `CLEARIMAGELAYER_ALL` — 清除所有图层
  - `ImageLayerManager` 核心类：按 depth 排序的 Dictionary 存储，每帧直接绘制
  - `ColorMatrixHelper` 工具类：DRY 重构颜色矩阵解析（5×5 二维/三维整数数组 → SkiaSharp float\[]）
  - 视口裁剪：离窗图层跳过绘制，节省 GPU 资源
  - 动图离窗暂停：`IsOffScreen` 标记触发 `PauseAnimation()`/`ResumeAnimation()`
  - 跟随滚动：`FollowScroll` + `InitialScrollY` 存储滚动增量
  - 左下原点坐标系：与 CBGSETSPRITE 一致
- **CBGSETSPRITE 升级**：从 4 参数升级为 8 参数 `(imgName, x, y, zdepth, width, height, opacity, CM)`，第 2 个参数起全部可省略

### Fixed

- **ColorMatrix 解析代码重复**：提取到 `ColorMatrixHelper`，ConsoleImagePart 和 Instraction.Child 共用
- **ArgumentBuilder 手动 LexicalAnalyzer 解析导致参数丢失**：改用 popTerms 标准方法
- **SETBGIMAGE 参数解析方式修复**：`FORM_STR_ANY` → `SP_SETBGIMAGE`，修复变量参数被当作字面量字符串的 bug（depth/opacity 自上游已有）
- **ClientBackGroundImage 缺少 width/height**：添加字段，OnPaint 中使用缩放尺寸
- **FollowScroll 使用绝对 scrollY 导致图片在视口外**：存储 initialScrollY，改用滚动增量
- **SETIMAGELAYER 坐标系与 CBGSETSPRITE 不一致**：改为左下原点坐标系

***

## [3.1.0] — 可变参数函数 + 元素级引用 + #REF/#REFS + OUT 参数

### Added

- **可变参数函数（Variadic Arguments）**（Phase 2.1）
  - `VARIADIC ARG/ARGS/ARGF` 关键字声明可变参数
  - `ARGLEN()` 内置函数返回可变参数数量
  - `VariadicArgTerm` 表达式类封装剩余实参
  - 支持 Int/String/Float 三种可变参数类型，Int→Float 隐式转换
  - 私有变量做固定参数时，ARG 数组仅包含可变参数
- **元素级引用（Element-Level Reference）**（Phase 2.2）
  - `ElementRefInfo` 结构体传输"目标变量 + 固定索引"引用
  - `ReferenceToken` 子类（Scalar/1D/2D/3D）使用 `ElementRefInfo` 代理读写
  - `ScopeIn`/`ScopeOut` 保存/恢复引用状态（`_scopeState` 列表）
  - `SetTransporter` 三路分发：数组引用 / 元素级引用 / NullRef
- **`#REF`** **/** **`#REFS`** **元素引用关键字**（Phase 2.3）
  - `#REF X` 声明整数元素引用（Dimension=0）
  - `#REFS S` 声明字符串元素引用（Dimension=0）
  - 与 `#DIM REF` 数组引用彻底分离，消除语义歧义
  - `ConvertArg` 三维分支匹配（Dimension=0 / Dimension>0 / OUT）
- **OUT 参数（Optional Output Parameters）**（Phase 2.4）
  - `#DIM OUT X` / `#DIMS OUT X` 声明可省略输出参数
  - `NullRefTerm` 黑洞变量：省略时所有读写被静默忽略
  - OUT 与 `#REF` 同构（元素引用 Dimension=0），与 `#DIM REF` 不同构
  - `refDestDimension` 字段区分元素引用和数组引用传递方式
  - 支持 OUT + 可变参数组合、嵌套调用、CALLFORM/TRYCALL

### Fixed

- **ARGLEN() 编译期常量折叠为 0**：`CanRestructure = false` 阻止优化器误折叠
- **ElementRefInfo 上下文依赖导致引用写回失败**：创建时捕获实际数组快照
- **ReferenceToken ScopeIn/ScopeOut 未保存引用状态**：引入 `_scopeState` 列表保存/恢复
- **SetTransporter 数组 REF 参数传递错误**：`refDestDimension` 区分元素引用 vs 数组引用
- **CreatePrivateVariable 缺少 IsOut=true 设置**：OUT 参数省略时无法识别
- **MatchType 缺少 allowElementRef 参数**：OUT 参数引用匹配失败
- **MatchType 阻止 OUT 参数链式传递**：增加 `!rother.IsOut` 豁免
- **OUT 参数被错误创建为一维数组引用**：强制 `Dimension=0` 和 `Lengths=[1]`
- **IntoFunction Float 可变参数类型截断**：`(long)arg.GetFloatValue()` → `arg.GetFloatValue()`

***

## [3.0.0] — Float 类型系统全量重构 + OpenGL 降级

### Added

- **Float 类型系统全量重构完成**（B.3 全部子任务）
  - `#DIMF` 浮点变量声明、`LOCALF`/`ARGF`/`RESULTF` 内置浮点变量
  - `#FUNCTIONF` 浮点返回函数、Float 四则/比较/一元/三元运算
  - 同名重载数学函数（SIN/COS/SQRT 等）、数组函数 Float 分支
  - `TOFLOAT`/`TOSTRF` 类型转换、存档双精度支持、DT/SQL Float 操作
- **三角函数与端数处理函数**：SIN/COS/TAN/ASIN/ACOS/ATAN/FLOOR/CEIL/ROUND（Int+Float 同名重载）
- **角色浮点变量支持**：CharacterData 中 dataFloat/dataFloatArray/dataFloatArray2D
- **RenderingBackend 渲染后端配置**：Auto/OpenGL/CPU 三模式，运行时无缝降级
- **TEXT\_BGC\_ON / TEXT\_BGC\_OFF**：文本背景色开关指令
- **上游同步**：CurrentCulture→InvariantCulture、TIMES 文化依赖修复、VARS2D 修复、FORCE\_QUIT 修复、ServerGC 启用

### Fixed

- **OpenGL 上下文丢失崩溃**：双显卡/虚拟机环境自动降级到 CPU 渲染
- **ColorMatrix GDI+→SkiaSharp 迁移修复**：列优先→行优先布局、平移分量 \*255f、GDrawG GDI+ 残留清理
- **合并冲突黑屏**：修复 mr-6 分支合并后 PaintSurface 事件隐藏
- **Float 存档数据丢失**：LoadVariableBinary Float 段被错误截断为 long

### Changed

- `typeof(long)`/`typeof(string)` 硬编码 → `EraType` 枚举 + `VariableDescriptor` 查询（746 处替换）

***

## [2.0.0] — 类型系统基础 + 安全运算

### Added

- **ExecutionContext 栈式函数上下文**：修复 LOCAL/ARG 同函数递归覆写污染
- **SparseArray<T> 稀疏数组存储**：大幅节省大下标数组内存
- **SafeArithmetic 安全运算**：溢出保护，不再静默溢出
- **EraType 枚举 + VariableDescriptor**：类型系统基础设施
- **#DIMF 语法解析**：浮点变量声明 + 浮点字面量
- **存档 Float 段**：EraSaveDataType Float/FloatArray/FloatArray2D/FloatArray3D

### Fixed

- **ConvertArg() 多余参数静默丢弃**：移除 TooManyFuncArgs 报错，增加 TRY 安全网
- **TIMES\_Instruction 溢出保护**
- **INITRAND/DUMPRAND 与新随机数算法解耦**

***

## [1.3.0] — 精灵索引悬置修复

### Fixed

- **工具栏返回标题后精灵索引悬置**：导致立绘透明

***

## [1.2.0] — SpriteG 快照模式修复

### Fixed

- **SpriteG 快照模式**：导致合成精灵渲染为空白

***

## [1.1.0] — HTML_PRNTC + SQL 参数化 + MAP API

### Added

- **HTML\_PRINTC / HTML\_PRINTLC**：基于像素的 HTML 制表命令，非等宽字体精确对齐
- **HTML\_PRINT font 标签 size 属性**
- **SQL 参数化查询**：`SQL_ESCAPE`、`SQL_P_EXECUTE_*` 系列，`@0,@1...` 占位符防注入
- **MAP 全套方法 API**：MAP\_VALUES/MAP\_MERGE/MAP\_REMOVEIF/MAP\_FINDKEY/MAP\_TOSTRING/MAP\_FROMSTRING

### Fixed

- **彩色文字渲染偏细**：修复 SETCOLOR 后文字偏细偏虚
- **SKIA 下 GDRAW 管线实现方式**
- **HTML 新增标签关闭行为**

***

## [1.0.0] — SkiaSharp 渲染引擎发布

### Added

- **SkiaSharp 渲染引擎**：全面替代 GDI+，支持 GPU 加速
- **OpenGL 硬件加速**：自动检测 + 运行时降级
- **SRGB 颜色空间修复**：修复 SkiaSharp 默认颜色空间导致画面偏暗
- **GDI 字体回退**：MS Gothic 等光栅字体保留 GDI 渲染路径
- **智能字体回退**：衬线/无衬线分类回退，CJK 全覆盖
- **渲染控制 API**：SET\_TEXT\_DRAWING\_MODE / GET\_TEXT\_DRAWING\_MODE / SET\_SKIA\_QUALITY / GET\_SKIA\_QUALITY
- **HTML\_PRINT font 渲染属性扩展**：render/edging/hinting
- **全屏功能 (F11)**：覆盖开始菜单，鼠标移到顶部自动显示工具栏
- **SPRITECREATEFROMFILE**：从图像文件直接创建 Sprite，无需 GCREATE 中转
- **BitArray 功能**
- **DIV 渲染性能优化**：命中测试 O(1) 定位 + Y轴预剔除
- **ToolTip 防遮挡**：屏幕边缘自动翻转
- **图像资源管理重构**：SharedBitmapCache 全局位图池 + ConstImage 轻量外壳
- **STRICT\_FONT\_FALLBACK**：严格字体回退模式
- **SETANIMETIMER**：动画帧间隔控制
- **BITMAP\_CACHE\_ENABLE**：位图缓存开关

### Fixed

- **FontFactory 字体缓存内存泄漏**：游戏重置时正确释放
- **RasterFont 检查方法**
- **MS Gothic 字体与过去产生差异**
- **SkiaSharp 文本渲染排版不对称**
- **SpriteAnime 动画渲染卡顿**：同一文件重复解码导致内存爆炸
- **Word Wrap 导致富文本字体回退丢失**
- **DIV 内图片按钮点击失效**（高度超过一行）
- **MoveMouse 剪枝错误**
- **符号渲染空格与重叠**
- **字体回收 Bug**
- **Skia 渲染质量用户设置不生效**
- **PrintPlainwithSingleLine 在 Plugin API 不执行渲染**
- **数组扩大到一千万位**

***

## [0.3.0] — EVAL/EVALS + CALLSTR 系列 + SQL 全套

### Added

- **EVAL / EVALS**：运行时动态求值表达式
- **CALLSTR / JUMPSTR / TRYCALLSTR / TRYJUMPSTR / TRYCCALLSTR / TRYCJUMPSTR**：动态函数调度
- **SQL 数据库操作全套**：SQL\_CONNECT/DISCONNECT/EXECUTE\_NONQUERY/EXECUTE\_READER/READER\_*/EXECUTE\_SCALAR\_*/IMPORT\_MAP\_XML/IMPORT\_DT\_XML/EXPORT\_MAP\_XML/EXPORT\_DT\_XML/IMPORT\_XML\_CUSTOM
- **资源管理系统 (ResourceManager)**：RM\_RESOURCECHECK\_LOAD / RM\_RELEASE\_ALL / RM\_RESOURCE\_EXIST，LRU 缓存淘汰
- **SqlManager 流式 XML 解析**：XmlReader/XmlWriter，支持 GB 级数据导入导出

### Fixed

- **XML\_ADDNODE 多节点匹配**：修复只插入最后一次的 Bug
- **字符串比较逻辑**：GreaterEqualStrStr / LessEqualStrStr 错误逻辑
- **SqlManager.CloseAll() 未集成到全局重置**：GlobalStatic.Reset() 中添加调用
- **遗漏的本地化条目**

***

## [0.2.0] — BGMControl 修复

### Fixed

- **BGMControl 功能异常**：参数重载失效
- **变调标志存在即变调**：逻辑修正

***

## [0.1.0] — SoundTouch 变速库 + 音频控制指令

### Added

- **SoundTouch 音频变速库**：支持变速不变调/变速变调
- **音频控制指令**：GETSOUNDORBGMINFO / ISPLAYINGSOUND / SOUNDCONTROL / ISPLAYINGBGM / BGMCONTROL
- **SOUNDCONTROL 停止通道音频**
- **EXISTVAR 扩展**：支持存储单元存在性检查（第二参数）

### Fixed

- **EXISTFUNCTION**：支持 Lazyloading 包含且未运行的函数检测
- **.als 文件**：序号 10 后的字符串指针读取修复
- **SPRITECREATE**：支持 8/10 参数写法，与 CSV 能力对齐
- **GCREATEFROMFILE isRelative 参数**：第三参数非 0 时从当前工作目录解析相对路径

***
