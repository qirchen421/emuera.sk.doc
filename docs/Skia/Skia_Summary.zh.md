---
---

# Skia 功能概要

!!! info "关于本页"

    本页汇总了 **Emuera Skia (Skia版)** 除 bug 修复外的全量新功能。
    Skia版以 EmueraEM+EE 为基础，追加了延迟加载、MAP扩展、SkiaSharp渲染等独有功能的派生版本。

---

## 凡例 { #legend }

- ![](../assets/images/IconSK.webp) - Skia（Skia版）中追加、变更、扩展的功能
- ![](../assets/images/IconEM.webp) - EM(EvilMask版)中追加的功能
- ![](../assets/images/IconEE.webp) - EE(Enter's Edition)中追加的功能
- ![](../assets/images/Icondotnet.webp) - 从 DotNet 版同步的功能

---

## Skia版新增函数一览 { #skia-functions }

> Skia版新增的命令·式中函数一览。已有函数的扩展参数请参阅[规格变更的命令](#changed-commands)。

| 函数 | 类型 | 说明 | 详情 |
|:---|:---|:---|:---|
| ![](../assets/images/IconSK.webp) `SETIMAGELAYER` | 命令 | 独立图像图层的设置/更新 | [SETIMAGELAYER](../Reference/SETIMAGELAYER.zh.md) |
| ![](../assets/images/IconSK.webp) `CLEARIMAGELAYER` | 命令 | 删除指定深度的图层 | [CLEARIMAGELAYER](../Reference/CLEARIMAGELAYER.zh.md) |
| ![](../assets/images/IconSK.webp) `CLEARIMAGELAYER_ALL` | 命令 | 删除全部图层 | [CLEARIMAGELAYER](../Reference/CLEARIMAGELAYER.zh.md) |
| ![](../assets/images/IconSK.webp) `EXISTSIMAGELAYER` | 式中函数 | 确认图层是否存在 | [EXISTSIMAGELAYER](../Reference/EXISTSIMAGELAYER.zh.md) |
| ![](../assets/images/IconSK.webp) `GETLINEY` | 式中函数 | 获取指定行的物理Y坐标 | [GETLINEY](../Reference/GETLINEY.zh.md) |
| ![](../assets/images/IconSK.webp) `CALLSTR` | 命令 | 调用字符串变量中的函数 | [CALLSTR](../Reference/CALLSTR.zh.md) |
| ![](../assets/images/IconSK.webp) `JUMPSTR` | 命令 | 跳转到字符串变量中的函数 | [CALLSTR](../Reference/CALLSTR.zh.md) |
| ![](../assets/images/IconSK.webp) `TRYCALLSTR` | 命令 | 带存在检查的CALLSTR | [CALLSTR](../Reference/CALLSTR.zh.md) |
| ![](../assets/images/IconSK.webp) `TRYJUMPSTR` | 命令 | 带存在检查的JUMPSTR | [CALLSTR](../Reference/CALLSTR.zh.md) |
| ![](../assets/images/IconSK.webp) `TRYCCALLSTR` | 命令 | 带存在检查的CALLSTR（带CATCH） | [CALLSTR](../Reference/CALLSTR.zh.md) |
| ![](../assets/images/IconSK.webp) `TRYCJUMPSTR` | 命令 | 带存在检查的JUMPSTR（带CATCH） | [CALLSTR](../Reference/CALLSTR.zh.md) |
| ![](../assets/images/IconSK.webp) `EVAL` | 式中函数 | 将字符串表达式作为整数求值 | [EVAL](../Reference/EVAL.zh.md) |
| ![](../assets/images/IconSK.webp) `EVALS` | 式中函数 | 将字符串表达式作为字符串求值 | [EVAL](../Reference/EVAL.zh.md) |
| ![](../assets/images/IconSK.webp) `STRFORMCHECK` | 式中函数 | 判断格式化字符串是否可展开 | [STRFORM](../Reference/STRFORM.zh.md#strformcheck) |
| ![](../assets/images/IconSK.webp) `BITSET` | 式中函数 | 设置指定位 | [BITARRAY](../Reference/BITARRAY.zh.md) |
| ![](../assets/images/IconSK.webp) `BITGET` | 式中函数 | 获取指定位的值 | [BITARRAY](../Reference/BITARRAY.zh.md) |
| ![](../assets/images/IconSK.webp) `BITTOGGLE` | 式中函数 | 翻转指定位 | [BITARRAY](../Reference/BITARRAY.zh.md) |
| ![](../assets/images/IconSK.webp) `BITINDEXOFFIRST` | 式中函数 | 首个设置/清除位的索引 | [BITARRAY](../Reference/BITARRAY.zh.md) |
| ![](../assets/images/IconSK.webp) `MAP_VALUES` | 式中函数 | 以逗号分隔字符串获取全部值 | [MAP_GETKEYS](../Reference/MAP_GETKEYS.zh.md) |
| ![](../assets/images/IconSK.webp) `MAP_TOSTRING` | 式中函数 | 将Map序列化为key=value格式 | [MAP_SERIALIZATION](../Reference/MAP_SERIALIZATION.zh.md) |
| ![](../assets/images/IconSK.webp) `MAP_FROMSTRING` | 式中函数 | 从key=value格式反序列化Map | [MAP_SERIALIZATION](../Reference/MAP_SERIALIZATION.zh.md) |
| ![](../assets/images/IconSK.webp) `MAP_MERGE` | 式中函数 | 合并其他Map的内容 | [MAP_ENHANCED](../Reference/MAP_ENHANCED.zh.md) |
| ![](../assets/images/IconSK.webp) `MAP_REMOVEIF` | 式中函数 | 删除符合条件的键 | [MAP_ENHANCED](../Reference/MAP_ENHANCED.zh.md) |
| ![](../assets/images/IconSK.webp) `MAP_FINDKEY` | 式中函数 | 搜索与值匹配的键 | [MAP_ENHANCED](../Reference/MAP_ENHANCED.zh.md) |
| ![](../assets/images/IconSK.webp) `SIN` | 式中函数 | 正弦（弧度） | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `COS` | 式中函数 | 余弦（弧度） | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `TAN` | 式中函数 | 正切（弧度） | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `ASIN` | 式中函数 | 反正弦 | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `ACOS` | 式中函数 | 反余弦 | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `ATAN` | 式中函数 | 反正切 | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `FLOOR` | 式中函数 | 向下取整 | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `CEIL` | 式中函数 | 向上取整 | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `ROUND` | 式中函数 | 四舍五入 | [MATH_EXTENSION](../Reference/MATH_EXTENSION.zh.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_ADD` | 式中函数 | 加法回环溢出 | [UNCHECKED](../Reference/UNCHECKED.zh.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_SUB` | 式中函数 | 减法回环溢出 | [UNCHECKED](../Reference/UNCHECKED.zh.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_MUL` | 式中函数 | 乘法回环溢出 | [UNCHECKED](../Reference/UNCHECKED.zh.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_NEG` | 式中函数 | 取反回环溢出 | [UNCHECKED](../Reference/UNCHECKED.zh.md) |
| ![](../assets/images/IconSK.webp) `HTML_PRINTC` | 命令 | 右对齐输出HTML字符串 | [HTML_PRINTC](../Reference/HTML_PRINTC.zh.md) |
| ![](../assets/images/IconSK.webp) `HTML_PRINTLC` | 命令 | 左对齐输出HTML字符串（带行宽计算） | [HTML_PRINTC](../Reference/HTML_PRINTC.zh.md) |
| ![](../assets/images/IconSK.webp) `SPRITECREATEFROMFILE` | 式中函数 | 从图像文件直接创建Sprite | [SPRITECREATEFROMFILE](../Reference/SPRITECREATEFROMFILE.zh.md) |
| ![](../assets/images/IconSK.webp) `SET_TEXT_DRAWING_MODE` | 命令 | 设置文本渲染管线 | [SKIA_RENDER](../Reference/SKIA_RENDER.zh.md) |
| ![](../assets/images/IconSK.webp) `GET_TEXT_DRAWING_MODE` | 式中函数 | 获取文本渲染管线 | [SKIA_RENDER](../Reference/SKIA_RENDER.zh.md) |
| ![](../assets/images/IconSK.webp) `SET_SKIA_QUALITY` | 命令 | 设置渲染品质 | [SKIA_RENDER](../Reference/SKIA_RENDER.zh.md) |
| ![](../assets/images/IconSK.webp) `GET_SKIA_QUALITY` | 式中函数 | 获取渲染品质 | [SKIA_RENDER](../Reference/SKIA_RENDER.zh.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_DRAW` | 命令 | 绘制多边形轮廓 | [G_POLYGON](../Reference/G_POLYGON.zh.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_FILL` | 命令 | 填充多边形 | [G_POLYGON](../Reference/G_POLYGON.zh.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_POINT_ADD` | 命令 | 添加多边形顶点 | [G_POLYGON](../Reference/G_POLYGON.zh.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_POINT_CLEAR` | 命令 | 清除所有顶点 | [G_POLYGON](../Reference/G_POLYGON.zh.md) |
| ![](../assets/images/IconSK.webp) `TEXT_BGC_ON` | 命令 | 启用文本背景色显示 | [TEXT_BGC](../Reference/TEXT_BGC.zh.md) |
| ![](../assets/images/IconSK.webp) `TEXT_BGC_OFF` | 命令 | 禁用文本背景色显示 | [TEXT_BGC](../Reference/TEXT_BGC.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_ESCAPE` | 式中函数 | 字符串SQL转义 | [SQL_PARAM](../Reference/SQL_PARAM.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_NONQUERY` | 命令 | 参数化查询执行（非查询） | [SQL_PARAM](../Reference/SQL_PARAM.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_READER` | 命令 | 参数化查询执行（读取器） | [SQL_PARAM](../Reference/SQL_PARAM.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_LONG` | 式中函数 | 参数化查询执行（标量long） | [SQL_PARAM](../Reference/SQL_PARAM.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_STRING` | 式中函数 | 参数化查询执行（标量string） | [SQL_PARAM](../Reference/SQL_PARAM.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_FLOAT` | 式中函数 | 参数化查询执行（标量float） | [SQL_PARAM](../Reference/SQL_PARAM.zh.md) |
| ![](../assets/images/Icondotnet.webp) `SQL_CONNECTION_OPEN` | 命令 | 便利函数：在sav/sql/下创建DB连接 | [SQL_CONNECT](../Reference/SQL_CONNECT.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_MAP_XML` | 命令 | 从 XML 导入 MAP 到 SQL | [SQL_XML](../Reference/SQL_XML.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_DT_XML` | 命令 | 从 XML 导入 DataTable 到 SQL | [SQL_XML](../Reference/SQL_XML.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_EXPORT_MAP_XML` | 命令 | 从 SQL 导出 MAP 为 XML | [SQL_XML](../Reference/SQL_XML.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_EXPORT_DT_XML` | 命令 | 从 SQL 导出 DataTable 为 XML | [SQL_XML](../Reference/SQL_XML.zh.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_XML_CUSTOM` | 命令 | 自定义 XML 导入 | [SQL_XML](../Reference/SQL_XML.zh.md) |
| ![](../assets/images/IconSK.webp) `STRICT_FONT_FALLBACK` | 命令 | 严格字体回退模式 | [STRICT_FONT_FALLBACK](../Reference/STRICT_FONT_FALLBACK.zh.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYNAME` | 式中函数 | 从NAME反查角色注册编号 (NO) | [GETCSVNOBY](../Reference/GETCSVNOBY.zh.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYNICKNAME` | 式中函数 | 从NICKNAME反查角色注册编号 (NO) | [GETCSVNOBY](../Reference/GETCSVNOBY.zh.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYCALLNAME` | 式中函数 | 从CALLNAME反查角色注册编号 (NO) | [GETCSVNOBY](../Reference/GETCSVNOBY.zh.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYMASTERNAME` | 式中函数 | 从MASTERNAME反查角色注册编号 (NO) | [GETCSVNOBY](../Reference/GETCSVNOBY.zh.md) |
| ![](../assets/images/Icondotnet.webp) `MATCHALL` | 式中函数 | 数组全量搜索（变量引用） | [MATCHALL](../Reference/MATCHALL.zh.md) |
| ![](../assets/images/Icondotnet.webp) `MATCHALLEX` | 式中函数 | 数组全量搜索（字符串变量名） | [MATCHALL](../Reference/MATCHALL.zh.md) |
| ![](../assets/images/IconSK.webp) `BEFORE_THROW` | 事件函数 | THROW 抛出前调用 | [事件函数](../tutorial/event-functions.zh.md#before_throw) |
| ![](../assets/images/IconSK.webp) `BEFORE_ERROR` | 事件函数 | 错误发生时首次调用 | [事件函数](../tutorial/event-functions.zh.md#before_error) |
| ![](../assets/images/IconSK.webp) `GETPLATFORM` | 式中函数 | 获取运行平台编码 | [GETPLATFORM](../Reference/GETPLATFORM.zh.md) |
| ![](../assets/images/IconSK.webp) `TINPUTNF` | 命令 | TINPUT 的 NF 变体，不强制滚动 | [TINPUTNF](../Reference/TINPUTNF.zh.md) |
| ![](../assets/images/IconSK.webp) `TINPUTSNF` | 命令 | TINPUTS 的 NF 变体，不强制滚动 | [TINPUTSNF](../Reference/TINPUTNF.zh.md) |
| ![](../assets/images/IconSK.webp) `TONEINPUTNF` | 命令 | TONEINPUT 的 NF 变体，不强制滚动 | [TONEINPUTNF](../Reference/TONEINPUTNF.zh.md) |
| ![](../assets/images/IconSK.webp) `TONEINPUTSNF` | 命令 | TONEINPUTS 的 NF 变体，不强制滚动 | [TONEINPUTSNF](../Reference/TONEINPUTNF.zh.md) |
| ![](../assets/images/IconSK.webp) `SEQUENCEINPUT` | 式中函数 | 排队下次输入等待时自动提交的字符串 | [SEQUENCEINPUT](../Reference/SEQUENCEINPUT.zh.md) |
| ![](../assets/images/IconSK.webp) `DISABLE_INPUT_MACRO` | 式中函数 | 关闭所有输入的宏解析 | [DISABLE_INPUT_MACRO](../Reference/DISABLE_INPUT_MACRO.zh.md) |
| ![](../assets/images/IconSK.webp) `ENABLE_INPUT_MACRO` | 式中函数 | 恢复输入宏解析（默认行为） | [ENABLE_INPUT_MACRO](../Reference/ENABLE_INPUT_MACRO.zh.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_PLAY` | 式中函数 | 播放音频（返回 v1 账本句柄） | [AUDIO_PLAY](../Reference/AUDIO_PLAY.zh.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_CTL` | 式中函数 | 播放控制（停止／音量／跳转／淡入淡出） | [AUDIO_CTL](../Reference/AUDIO_CTL.zh.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_BUS` | 式中函数 | 总线音量／静音／全部停止 | [AUDIO_BUS](../Reference/AUDIO_BUS.zh.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_DUCK` | 式中函数 | 总线间闪避规则设定 | [AUDIO_DUCK](../Reference/AUDIO_DUCK.zh.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_QUERY` | 式中函数 | 查询播放实例状态 | [AUDIO_QUERY](../Reference/AUDIO_QUERY.zh.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_BUS_QUERY` | 式中函数 | 查询总线状态 | [AUDIO_BUS_QUERY](../Reference/AUDIO_BUS_QUERY.zh.md) |

---

### ![](../assets/images/IconSK.webp)错误处理事件
!!! summary ""

    新增 `BEFORE_THROW` 和 `BEFORE_ERROR` 两个事件函数，提供脚本级别的错误处理能力。

    - **`BEFORE_THROW`**：在 `THROW` 指令抛出异常前调用，允许脚本拦截和处理异常
    - **`BEFORE_ERROR`**：在任何错误第一次发生时调用，提供统一的错误处理钩子
    - 事件函数存在时，异常会被延迟抛出，允许脚本进行清理或恢复操作
    - 防止递归调用：在事件函数内部再次抛出错误时，会直接处理而不再次触发事件

### ![](../assets/images/IconSK.webp)函数调用参数安全性优化
!!! summary ""

    对原版函数调用体系的三层安全性缺陷进行系统性修复。

    - **ConvertArg 多余参数静默丢弃**：原版中参数过多时报错，Skia 版通过循环自然忽略（与 CALLSTR 系的运行时解析行为对齐）
    - **TRYCALL 安全网**：原版中 `ConvertArg` 失败时 `TRYCALL` 也会崩溃，Skia 版通过 `isTry` 标志跳转到 `JumpToEndCatch`（与 `CALLS_Instruction` 对齐）
    - **CALLSTR 运行时函数反射**：支持函数名+参数的运行时字符串解析，突破 `CALLFORM` 只能运行时构造函数名而无法指定参数的限制
    - 详细说明请参阅 [CALL](../Reference/CALL.zh.md)、[TRYCALL](../Reference/TRY.zh.md)、[CALLSTR](../Reference/CALLSTR.zh.md)

### ![](../assets/images/IconSK.webp)SkiaSharp 渲染引擎 { #skia-sharp }
!!! summary ""

    采用 SkiaSharp 替代 GDI+ 作为渲染引擎。提供跨平台支持、GPU 高速渲染。

    - **OpenGL 硬件加速**：自动检测 + 运行时降级
    - **CPU 软件渲染**：兼容性最高
    - **Auto 模式**：OpenGL 优先，失败时降级为 CPU
    - **SRGB 色彩空间修正**：修正 SkiaSharp 默认色彩空间导致的画面偏暗
    - **GDI 字体回退**：MS Gothic 等光栅字体保留 GDI 渲染路径
    - **智能字体回退**：衬线/无衬线分类回退，CJK 全域覆盖

### ![](../assets/images/IconSK.webp)延迟加载机制
!!! summary ""

    在函数调用时动态加载 ERB 文件的机制。避免启动时全量加载，仅按需加载所需函数。

    - 构建函数→文件的映射表
    - `CALL` 时若存在未加载的函数则加载对应 ERB 文件
    - 大幅缩短大型游戏的启动时间
    - 懒加载表按文件管理版本（磁盘 mtime／`game.pak` 条目 version），只重读改动的文件（v21.0+：重复检查 O(1) 化，支持 `ERB/` 入包）

### ![](../assets/images/IconSK.webp)全屏模式 (F11)
!!! summary ""

    按 F11 键切换全屏显示。以无边框最大化铺满当前显示器并覆盖任务栏／开始菜单区域，但窗口不再置顶（Alt-Tab 或点击其他窗口可正常盖到游戏上方；Skiav19.0.1+）。鼠标移至顶部时自动显示工具栏。

### ![](../assets/images/IconEE.webp)![](../assets/images/IconSK.webp)音频处理 (SoundTouch)
!!! summary ""

    在 EE 的音频功能上集成 SoundTouch 库，支持节奏和音高变更。

    - 音频节奏变更（变速不变调）
    - 音频音高变更（变调不变速）
    - 实时转换播放

### ![](../assets/images/IconSK.webp)EWP 音频 v1（AudioLedger v2）
!!! summary ""

    EWP 宿主（`--ewp`）的音频面扩展到 v1 账本。ERB 侧用 `AUDIO_*` 六个函数控制，前端未连接时在引擎内闭环。

    - **账本**：单调句柄（会话内不复用／0＝拒绝）、8 态机与终态保留、`priority`／`steal:none`／`maxVoices`／`maxInstances` 准入与抢占（`stolenBy`）
    - **总线**：`master`／`bgm`／`se`／`voice` 的音量／静音／全部停止；闪避取多源 min，默认 `voice→bgm` −12 dB 仅在 `audio.bus` cap 时下发
    - **过渡**：`fadeIn`／`crossfade`／`seek`／`if_changed`；重连时用 `audio.sync` 全量重建（≤128 KiB）
    - v0.2 会话为 fail-closed（不回退旧通道）
    - 详见：[AUDIO_PLAY](../Reference/AUDIO_PLAY.zh.md) 等 6 页（v16.6.13）

### ![](../assets/images/IconSK.webp)SELECTCASE 编译时跳转表优化
!!! summary ""

    编译时构建 `Dictionary<long/string/double, InstructionLine>` 跳转表，将 SELECTCASE 的 O(n) 线性扫描优化为 O(1) 哈希查找。

    - `SelectCaseJumpTable` 核心类：编译时跳转表构建
    - 支持整数、字符串、浮点数三种键类型
    - 支持逗号分隔的 CASE 常量列表（`CASE 1, 2, 3`）
    - 支持可折叠常量的纯函数表达式（如 `CASE ABS(3)`、`CASE TOINT("123")`）
    - 重复值处理采用 FIFO 策略：保留第一个出现的分枝，后续重复项触发 warning 后跳过
    - 不可优化的 CASE（含 TO/IS/非常量/副作用函数等）自动回退到线性扫描
    - 与现有 FALLTHROUGH 语义兼容

### ![](../assets/images/IconSK.webp)图像资源管理重构
!!! summary ""

    全面重新设计图像资源管理。

    - **SharedBitmapCache**：全局位图池（**256 MB 硬字节预算 LRU**，v16.6.14）+ ConstImage 轻量外壳（仅记录 filepath，不持有 SKBitmap）
    - **AnimSpriteCache**：动画精灵 LRU 缓存（max 6 ＋ **256 MB 帧字节预算**，v16.6.14），超出时 Evict 释放帧数据，再次访问时重新解码
    - **SpriteAnime 优化**：修复同一文件重复解码导致的内存爆炸
    - **懒加载索引**：CSV 预加载仅建立内存字典索引（v17.4 起由 SQLite :memory: 改为 `Dictionary`，行序与旧 `ORDER BY FrameIndex` 等价），图片数据 0 字节，首次渲染时才解码
    - **资源包**：`resources.pak` 单文件容器，把立绘/表情/差分/背景与图片 CSV 收进一个 ZIP 随包分发；磁盘同名文件优先、包只补缺口；索引态 `RandomAccess` 直读（宽高 0 I/O），索引缺失或损坏自动退化 `ZipArchive`；`ERATW_FORCE_PAK=1` 强制查包。v21.0+：同一机制扩展至 `game.pak`，可把 `ERB/` 与 `bad/` 一并入包（v2 索引条目 version 让懒加载表只重读真正改动的文件，`LOADTEXT` 未命中磁盘时回退读包）
    - **DIV 渲染优化**：命中测试 O(1) 定位 + Y 轴预过滤
    - **ToolTip 防遮挡**：屏幕边缘自动反转

---

### ![](../assets/images/IconSK.webp)外部前端协议（EWP）
!!! summary ""

    Emuera 作为事件流宿主，供外部前端（Godot / 浏览器 / AI 代理 / 哑终端）驱动。

    - **`--ewp` 宿主**：stdio 或 TCP（`--ewp-port`）双传输；MessagePack 为默认编码（`--ewp-json` 切 JSON-Lines 调试形态）
    - **事件词表**：`legacy.line`（单调行 ID）/`legacy.clear`/`input.request`↔`input.submit`（reqId＋世代校验）/`frame.commit`/`snapshot.full`（重连重建）/`sprite.*`/`overlay.island`/`pixel.frame`（离屏整帧 PNG）/`channel.*`（脚本侧 `UI_CHANNEL_*` 宏边界）
    - **协商**：`hello` 报 caps 与网格基准（cellW/cellH/lineH/font），前端 `hello.ok` 回传视口与像素模式开关
    - **背压**：信用窗（未 ack 帧数上限）暂停发送但脚本继续执行；像素流过载丢帧不阻塞
    - **运行期精灵快照（v0.3）**：`sprite.req` → `sprite.data`（PNG）／`sprite.data.fail`，`sprite.set.rev` 与 `snapshot.full.sprites[].rev` 标识不可变快照；前端在 `hello.ok` 声明 `sprite.export` cap 后引擎才提供，未声明则 `sprite.req` 被忽略；`sys.title` 回标题并清空快照缓存；`hello.proto=EWP/0.3`（命令面与 v0.2 同形）。动画精灵带 `anim{count,delays}` 帧表（v16.6.11），可用 `sprite.req` 的负 rev（`frame = -rev-1`）按帧获取；`div.children` 的子图像同形（v16.6.12）。**CBG 合成快照**（v16.6.15）：cap `bg` 提供 `bg.set`／`bg.data`／`bg.fail`／`bg.clear`、FE→VM `bg.req`（按 rev 重取）、`legacy.textbgc` 全局底色事件，以及 `sys.state`／`snapshot.full` 的 `bg` 加法字段。快照只含「清底色＋SETBGIMAGE 烘焙层＋CBG」；文字行、行内 `escapedParts`、`SETIMAGELAYER` 图层不含（由 EWP 语义事件承载）。
    - **运行期精灵失效（v17.1）**：`sprite.invalidate{texture|all,rev}`，`rev` 为作废水位，失配 rev 回 `sprite.data.fail{code:"expired"}`
    - **按钮面（v17.2）**：`legacy.spans` 内加法发 `kind:"button"{start,end,x,advance,value[,title]}`（顶层与 div 子级；div 子级另带 `y`／`depth`，`x` 相对内容框）——HTML `<button value>` 的值直达前端
    - **重绘时序（v17.2）**：`REDRAW 0` 期间的 legacy 行／清除事件在原生重绘点整批放行（阀门 4096 条·16 MB）；`--ewp`／`--ewp-headless` 不再受 `Config.FPS` 节流
    - **零迁移**：旧 ERB 全部输出落 legacy 通道，无需改动脚本；频道宏在无挂钩引擎上为空展开

### ![](../assets/images/IconSK.webp)AnalysisMode 编译检查（Skiav20.1+）
!!! summary ""

    `Emuera.exe --ExeDir <dir> <目标.ERB>...` 只编译检查指定的 `.ERB` 文件（1～多个），诊断写 `<ExeDir>\Analysis.log` 与 stdout 后自动退出（不弹窗、不等按键）。

    - **`--analysis-all`**：固定递归检查 `<ExeDir>\ERB` 下全部 `.erb` 的显式全量开关（不受 `SEARCH SUBFOLDERS` 影响）；目录位置参数默认拒绝（stderr＋`rc=2`）
    - **两阶段**：先收集全仓 `.erb` 标签骨架（零懒加载表读写、不建函数体参数 AST），`Initialized=true` 后只解析目标文件的全部函数体；强制 `DebugMode=true` 以覆盖 `[IF_DEBUG]`／`;#;`
    - **诊断格式**：`警告Lv{level}:{file}:第{line}行:{mes}`／`错误:{file}:第{line}行:{mes}`；stdout 末尾 `ANALYSIS_RESULT: targets=… lv1=… lv2=… lv3=… errors=… rc=… elapsed_ms=…`；退出码 `0`（无 Lv2/Lv3/errors）／`1`（存在）／`2`（参数或初始化致命错误）
    - 详见 [CLI 与解析模式](../EMEE/CLI_debug_analysis.zh.md)

---

## 常量·变量 { #variables }

### ![](../assets/images/IconSK.webp)浮点数（Float型）支持
!!! summary ""

    在 ERABASIC 中添加浮点数（Float型）支持。EM+EE 和原版 Emuera 仅支持整数。

    - `Float` 型变量：`RESULTF`、`LOCALF`、`ARGF` 等
    - `#DIMF` 浮点数变量声明
    - `#FUNCTIONF` 浮点数返回值函数
    - FORM 语法扩展：`{浮点数式}` 浮点数→字符串转换，`{式,位数}` 支持位数填充
    - **FORM 语法扩展（Skiav19／FRM-1）**：`{}` 与 `%…%` 均接受任意表达式（按表达式静态类型分派 formatter；`{}` 第一标准、`%…%` 兼容兜底；原版 Emuera 仅支持 `{数值}`／`%字符串%`）
    - 整数与浮点数的自动类型转换
    - 角色浮点数变量：CharacterData 中 dataFloat/dataFloatArray/dataFloatArray2D
    - 存档双精度支持
    - 浮点数类型转换函数：`TOSTRF`（浮点→字符串）、`TOFLOAT`（字符串→浮点）、`TOINT` 扩展（浮点→整数截断）

!!! warning "注意"

    Float 型仅在 Skia 版中可用。EM+EE 和原版 Emuera 的 ERB 脚本中会导致编译错误。

!!! info "API"

    | 函数 | 参数 | 返回值 | 说明 |
    |------|------|--------|------|
    | ![](../assets/images/IconSK.webp) `TOSTRF` | `float`{, `option`} | `string` | 浮点→字符串；`option` 为 C# 格式字符串（如 `"F2"`、`"E"`），省略时使用默认格式 |
    | ![](../assets/images/IconSK.webp) `TOFLOAT` | `string` | `float` | 字符串→浮点；解析失败返回 0.0 |
    | ![](../assets/images/IconSK.webp) `TOINT`（扩展） | `float` | `int` | 浮点→整数，直接截断（非四舍五入） |

### ![](../assets/images/IconSK.webp)常量表（CONSTTABLE）
!!! summary ""

    在 `#DIM` / `#DIMS` / `#DIMF` 上声明 `CONSTTABLE`（别名 `常数表` / `常数数组`），值与维度名从同名文件读取，无需内联初始值。

    - 一维表：`[注册数, 注册名, 值]`
    - 二维表：`@1` / `@2` 放在 (2,1) 与 (1,2)，纵向与横向分别给出注册数、注册名与值区
    - 值表查找：`CSV/<名称>.csv`（主表）→ `CSV/<名称>.erd` → `ERB/**/<名称>.ERD`（补充）；主表缺失或尺寸不适配时退回下一份候选
    - 名称下标（`数组:名称`）不依赖 `USE ERD`；同名 `.als` 别名自动加载
    - 声明必须写尺寸、禁止内联初始值、只能写在 ERH；`#DIMF CHARADATA` 显式拒绝

!!! warning "注意"

    二维表的 `@1` / `@2` 必须放在 (2,1) 与 (1,2)；位置不对的表不会被当作二维表。

### ![](../assets/images/IconSK.webp)一维内置数组声明长度保底
!!! summary ""

    二进制存档的写入长度与读档后的数组长度改取 `max(运行时长度, VariableSize.CSV 声明长度)`；读取较短旧档后，声明区间内的元素（如 ITEM:1165）不再从存档丢失。

### ![](../assets/images/IconSK.webp)VARIADIC 可变长参数
!!! summary ""

    在函数参数声明中支持 `VARIADIC ARG/ARGS/ARGF` 可变长参数。

!!! info "API"

    ``` { #language-erbapi }
    @FUNC_NAME(VARIADIC ARG:0)
    @FUNC_NAME(VARIADIC ARGS:0)
    @FUNC_NAME(VARIADIC ARGF:0)
    ```

    - `ARGLEN()` 内部函数获取可变长参数的数量
    - 支持 Int/String/Float 三种可变长参数类型
    - 支持 Int→Float 隐式转换

!!! example "例"

    ``` { #language-erb title="MAIN.ERB" }
    @MY_FUNC(VARIADIC ARG:0)
    REPEAT ARGLEN()
        PRINTVL ARG:COUNT
    REND
    ```

### ![](../assets/images/IconSK.webp)引用参数（REF/OUT）
!!! summary ""

    扩展 EM+EE 的数组引用（`#DIM REF`），新增元素引用和 OUT 参数。

    - 元素引用：`#REF X` / `#REFS X` / `#REFF X` — 绑定到目标数组变量的特定索引位置（EM+EE 仅支持数组整体引用）
    - OUT 参数：`#DIM OUT X` / `#DIMS OUT X` / `#DIMF OUT X` — 可省略的元素引用（省略时写入丢弃）

!!! warning "注意"

    详细说明请参阅[变量声明教程](../tutorial/variable-declaration.zh.md#ref)。

### ![](../assets/images/IconSK.webp)ExecutionContext 栈式函数上下文 { #executioncontext }
!!! summary ""

    每次函数调用创建独立的 `ExecutionContext`，修复 ARG 系变量递归覆写污染。

    - 上游（emuera.em）通过 `VariableLocal` 字典按函数名（subKey）存储 ARG/LOCAL，不同函数拥有独立数组。LOCAL 是静态内置私有变量，同函数跨调用（含递归）共享数组属于其静态语义；ARG 是动态内置私有变量，但同一函数递归时 subKey 相同，各层共享同一份 ARG 数组导致互相覆写
    - Skia 版通过 `ExecutionContext` 栈，让 `ARG` 系每次调用拥有独立的 `ArgIntegers`/`ArgStrings`/`ArgFloats` 数组；`LOCAL/LOCALS/LOCALF` 使用 token 自有的持久数组，跨同函数调用保留（Skiav18.0.2 修正）
    - `IntoFunction()` 时 PushContext，`Return()` 时 PopContext + Dispose
    - 在 `#DIM DYNAMIC` 变量的 ScopeIn/ScopeOut 管理之外，ExecutionContext 为 ARG 系提供额外隔离层
    - **关键区别**：`DYNAMIC` 只保护 `#DIM` 声明的私有变量，不保护 ARG 等内置变量。原版引擎中即使使用 `#DIM DYNAMIC`，递归时 ARG:0 仍会被覆盖。Skia 版通过 ExecutionContext 从根本上解决了 ARG 递归覆写问题；LOCAL 系保持静态语义（按函数标签跨调用保留）。详见 [变量声明教程 — 原版引擎的 ARG 递归陷阱](../tutorial/variable-declaration.zh.md#arg)

### ![](../assets/images/IconSK.webp)SparseArray\<T> 稀疏数组存储
!!! summary ""

    优化大下标数组的内存效率。使用 `SparseArray<T>` 使未使用索引不消耗内存。

### ![](../assets/images/IconSK.webp)SafeArithmetic 安全运算
!!! summary ""

    溢出保护。防止静态溢出，确保运算结果不超过类型范围。

!!! info "API"

    Skia 版中，普通算术运算符（`+`、`-`、`*`、一元 `-`）由 `SafeArithmetic` 提供溢出保护。溢出时输出警告，并将结果钳位到 `Long.MaxValue` 或 `Long.MinValue`。

    对于需要回环溢出（wrap-around）行为的场景（如哈希计算），提供了 UNCHECKED 系列式中函数：

    | 函数 | 对应运算 | 说明 |
    |:---|:---|:---|
    | `UNCHECKED_ADD(a, b)` | `a + b` | 加法回环溢出 |
    | `UNCHECKED_SUB(a, b)` | `a - b` | 减法回环溢出 |
    | `UNCHECKED_MUL(a, b)` | `a * b` | 乘法回环溢出 |
    | `UNCHECKED_NEG(a)` | `-a` | 取反回环溢出 |

    详情参阅 [UNCHECKED](../Reference/UNCHECKED.zh.md)。

---

## 规格变更的命令·式中函数 { #changed-commands }

### ![](../assets/images/IconSK.webp)`RAND` 入口安全保护（v12.2.0）
!!! summary ""

    RAND 随机数的参数非法时不再弹窗中断脚本，改为入口钳制，与兼容模式 RAND 的归一化策略对齐。

!!! info "API"

    ``` { #language-erbapi }
    int RAND:n
    int RAND max
    int RAND min, max
    ```

    | 调用形式 | 参数非法 | EM+EE | Skia版 |
    |:---|:---|:---|:---|
    | `RAND:n` | `n ≤ 0` | 弹窗中断脚本 | 返回 `0` |
    | `RAND(max)` / `RAND(min,max)` | `max ≤ min` | 弹窗中断脚本 | 返回下界 `min` |
    | 浮点参数（如 `RAND(0.5, 1.0)`） | `max ≤ min` | 弹窗中断脚本 | 返回下界 `min` |

!!! hint "提示"

    首次触发非法参数时向控制台输出一次错误色警告（调试模式下同时进入调试窗口），之后同类触发静默钳制，避免循环调用刷屏。依赖报错来发现概率逻辑异常的脚本，请改用调试窗口观察警告输出。

### ![](../assets/images/IconSK.webp)CanReturnFloat 动态返回类型

!!! summary ""

    POWER/SQRT/ABS 等数学函数现在根据参数类型动态返回 Integer 或 Float。此前这些函数始终返回 Integer，导致 Float 参数的运算结果被隐式截断。

    - **编译期类型推论**：`GetEraType()` 检查参数中是否有 Float 类型，有则返回 `EraType.Float`
    - **运行时分派**：`GetReturnValue()` 通过 `HasFloatArg` 将实际返回值分派为 `SingleFloatTerm`/`SingleLongTerm`
    - **设计约束**：不能将 `ReturnType` 直接设为 `Float`，否则整数参数调用（如 `POWER(2,32)-1`）会被编译期判定为 Float，导致 `%` 运算报错和 `#FUNCTION` 类型不匹配等回归错误，因此采用 `CanReturnFloat` 属性进行动态解析

!!! info "涉及函数"

    | 函数 | CanReturnFloat | 备注 |
    |:---|:---|:---|
    | `POWER`, `ABS`, `SQRT`, `CBRT` | ✅ | HasFloatArg 分派 |
    | `LOG`, `EXP`, `SIGN` | ✅ | HasFloatArg 分派 |
    | `LIMIT` | ✅ | HasFloatArg 分派 |
    | `MAX`, `MIN` | ✅ | HasFloatArg 分派 |
    | `SIN`, `COS`, `TAN`, `ASIN`, `ACOS`, `ATAN` | ✅ | HasFloatArg 分派 |
    | `FLOOR`, `CEIL`, `ROUND` | ✅ | HasFloatArg 分派 |
    | `RAND` | ❌ | GetIntValue 返回整数随机数，GetFloatValue 有独立实现 |

!!! example "示例"

    ``` { #language-erb title="ERB" }
    ; Integer 参数 → Integer 返回
    PRINTFORML POWER(2, 32) - 1    ; → 4294967295（Integer）

    ; Float 参数 → Float 返回
    PRINTFORML POWER(1.1, 6) * 200  ; → 354.3122（Float 运算）

    ; 修复前的问题
    ; 200 * POWER(1.1, 6) → 200（Int×Int 分派，截断）
    ```

### ![](../assets/images/IconSK.webp)Float 类型错误消息修复

!!! summary ""

    Float 类型新增后的错误消息修正。原引擎使用 Integer/String 二分法错误消息，导致 Float 相关错误被误报为"字符串型"或"整型"。

    - `#FUNCTION`/`#FUNCTIONS` 返回值类型检查：修复返回 Float 时的误报
    - 函数参数类型转换：修复 Float→Integer 转换时的误报
    - 变量赋值类型检查：修复 String→Float 和 Float→Integer 赋值时的误报
    - 新增 8 条错误消息（日/中/英三语言支持）

!!! info "新增错误消息"

    | 消息键 | 含义 |
    |:---|:---|
    | `ReturnfFloatInIntFunc` | `#FUNCTION` 函数返回了 Float 类型 |
    | `ReturnfFloatInStrFunc` | `#FUNCTIONS` 函数返回了 Float 类型 |
    | `CanNotConvertFloatToInt` | 函数参数不能从 Float 型转换为 Integer 型 |
    | `ArgIsNotFloat` | 函数参数不是浮点数 |
    | `ArgIsNotFloatVar` | 函数参数不是 Float 型变量 |
    | `ArgIsNotFloatArray` | 函数参数不是 Float 型数组变量 |
    | `SetStrToFloat` | 尝试将字符串赋值给 Float 型变量 |
    | `SetFloatToInt` | 尝试将 Float 型赋值给 Integer 型变量 |

### ![](../assets/images/IconSK.webp)ALS 别名系统扩展

!!! summary ""

    ALS（别名）系统从仅支持系统变量扩展为同时支持用户定义变量，并修复了多对一映射限制。

    - **ERD 系统 ALS 支持**：`#DIM` 声明的用户变量现在可以通过 `.als` 文件定义枚举别名
      - 用法：在 `CSV/BUFF.csv` 旁放置 `CSV/BUFF.als`，格式为 `index,别名`
      - 多维变量 ALS 文件命名与 ERD 一致（如 `BUFF@1.als`）
      - 别名不覆盖 CSV 中已有的同名定义（CSV 优先）
    - **多对一映射**：多个别名可以映射到同一个 index
      - 原版限制：`loadAliases()` 使用 `HashSet<int>` 检查 index 唯一性，重复时报错跳过
      - Skia 版：改为检查别名名称唯一性，允许多别名→同一 index
    - **重名检查按变量域隔离（v16.1）**：不同用户定义变量的 `.als` 可使用同名别名；同一变量域内重名仍跳过。修复前所有用户变量共用一张全局别名表，跨域同名会误报「别名已被定义」。

!!! info "API"

    ``` { #language-erbapi }
    ; CSV/BUFF.csv
    1,気力
    2,体力

    ; CSV/BUFF.als
    1,气力    ; BUFF:X:气力 → BUFF:X:1
    2,體力    ; BUFF:X:體力 → BUFF:X:2
    1,精力    ; 多对一：BUFF:X:精力 → BUFF:X:1
    ```

!!! example "示例"

    ``` { #language-erb title="ERB" }
    ; 用户定义变量（DIM.ERH）
    #DIM CHARADATA SAVEDATA BUFF, 50

    ; 使用 CSV 枚举名
    PRINTV BUFF:MASTER:気力    ; → BUFF:MASTER:1

    ; 使用 ALS 别名
    PRINTV BUFF:MASTER:气力    ; → BUFF:MASTER:1（通过 .als 别名）
    PRINTV BUFF:MASTER:精力    ; → BUFF:MASTER:1（多对一映射）
    ```

### ![](../assets/images/IconSK.webp)`GETDISPLAYLINE` 的负数倒数索引
!!! summary ""

    `GETDISPLAYLINE` 新增负数参数支持。负数表示从底部倒数索引：`-1` = 最后一行，`-2` = 倒数第二行，以此类推。超出范围时返回空字符串。

!!! info "API"

    ``` { #language-erbapi }
    string GETDISPLAYLINE lineNumber
    ```

    | 参数 | EM+EE | Skia版 |
    |:---|:---|:---|
    | 正数 | 从顶部索引（0=第一行） | 同左 |
    | 负数 | 返回空字符串 | 从底部倒数（-1=最后一行） |

!!! hint "提示"

    `LINECOUNT` 是逻辑行数，`GETDISPLAYLINE` 是显示行索引，两者可能不对齐。使用负数索引可直接从底部计数，避免 `GETDISPLAYLINE(LINECOUNT - 1)` 的不对齐问题。

### ![](../assets/images/IconSK.webp) T 前缀 INPUT 指令的 NF 后缀变体
!!! summary ""

    TINPUT/TINPUTS/TONEINPUT/TONEINPUTS 新增 NF（NoFocus）后缀变体：`TINPUTNF`/`TINPUTSNF`/`TONEINPUTNF`/`TONEINPUTSNF`。
    与原版指令参数和返回值完全相同，唯一区别是不强制滚动到底部，允许用户在等待输入时自由滚动。

!!! info "API"

    ``` { #language-erbapi }
    TINPUTNF time, {defaultvalue}, {cancelvalue}, {cancelform}
    TINPUTSNF time, {defaultstring}, {cancelvalue}, {cancelform}
    TONEINPUTNF time, {defaultvalue}, {cancelvalue}, {cancelform}
    TONEINPUTSNF time, {defaultstring}, {cancelvalue}, {cancelform}
    ```

    **NF 后缀语义**：进入 `WaitInputNoFocus` 状态而非 `WaitInput`，不调用 `ApplyTextBoxChanges()`，保留按钮高亮/Tooltip 功能。

### ![](../assets/images/IconSK.webp) 模态窗口打开期间的输入超时推迟
!!! summary ""

    带时限输入（`TINPUT`／`TINPUTS`／`TINPUTNF` 等）在等待期间打开模态窗口（复制日志到剪贴板、保存/读取文件、确认框、配置窗口、热键提示）时，超时计时**暂停**；关闭窗口后重新计满，不会在窗口背后以默认值抢跑脚本。
    `DisplayTime` 的倒计时在模态期间冻结在满值。无窗宿主（EWP／Headless／CliDebug）行为不变。

### ![](../assets/images/IconSK.webp)`CBGSETSPRITE` 的扩展参数
!!! summary ""

    CBGSETSPRITE 新增 4 个扩展参数。可指定 Sprite 的缩放、透明度和颜色矩阵。

!!! info "API"

    ``` { #language-erbapi }
    CBGSETSPRITE imgName, x, y, zdepth
    CBGSETSPRITE imgName, x, y, zdepth, width, height, opacity, colorMatrix
    ```

    **Skia版扩展参数**（第 5 个参数起）：

    - `width`, `height`（可省略）：Sprite 的绘制尺寸。不指定时为原始尺寸。
    - `opacity`（可省略，默认 `255`）：不透明度。0=完全透明，255=完全不透明。
    - `colorMatrix`（可省略）：`ref int[]` 型。4×5 颜色矩阵（20 个元素）。

### ![](../assets/images/IconSK.webp)`GCREATEFROMFILE` 的 `isRelative` 参数
!!! summary ""

    GCREATEFROMFILE 新增可省略的第三参数。设为 `1` 时，将 `filePath` 解释为从当前工作目录而非程序目录的相对路径。指定绝对路径时此参数被忽略。

!!! info "API"

    ``` { #language-erbapi }
    int GCREATEFROMFILE gID, filePath{, isRelative}
    ```

!!! warning "注意"

    EM+EE 的 GCREATEFROMFILE 也有第三参数，但含义不同。EM+EE 中表示"从 Emuera 的相对路径"，Skia 版中表示"从当前工作目录的相对路径"。

### ![](../assets/images/IconSK.webp)`SPRITECREATE` 的偏移·目标尺寸参数
!!! summary ""

    SPRITECREATE 新增 4 个扩展参数。可指定 Sprite 的绘制偏移和目标尺寸（缩放）。

!!! info "API"

    ``` { #language-erbapi }
    int SPRITECREATE spriteName, gID
    int SPRITECREATE spriteName, gID, x, y, width, height
    int SPRITECREATE spriteName, gID, x, y, width, height, posX, posY
    int SPRITECREATE spriteName, gID, x, y, width, height, posX, posY, destWidth, destHeight
    ```

    **Skia版扩展参数**（第 7 个参数起）：

    - `posX`, `posY`（可省略，默认 `0`）：Sprite 的绘制偏移。
    - `destWidth`, `destHeight`（可省略，默认与源矩形相同尺寸）：Sprite 的绘制目标尺寸。负值取绝对值处理。

### ![](../assets/images/IconSK.webp)`SETBGIMAGE` 参数解析修复
!!! summary ""

    `resourceName` 参数的解析方式从 `FORM_STR_ANY` 改为类型化字符串表达式。修复了变量参数被当作字面量字符串的 bug。详见 [BACKGROUND](../Reference/BACKGROUND.zh.md)。

### ![](../assets/images/IconSK.webp)`HTML_PRINT` 的 `display` 属性（DotNet 同步）
!!! summary ""

    `<img>` 标签新增 `display` 属性。`<div>` 标签的 `display` 属性扩展。

    - `<img display="relative">`（默认）：相对位置
    - `<img display="absolute-lefttop">`：左上角绝对位置
    - `<img display="absolute-leftbottom">`：左下角绝对位置
    - `<img xpos="N">`：绝对位置指定时的 X 坐标
    - `<div display="absolute-lefttop">` / `<div display="absolute-leftbottom">`：扩展支持
    - `<div display="row">`：横排容器（Skiav20+；直接子 `<div>` 自左向右并排，子盒 `xpos` 忽略、`ypos` 保留纵向偏移）

### ![](../assets/images/IconSK.webp)`HTML_PRINT` 的 `<div>` 嵌套盒布局（Skiav20+）
!!! summary ""

    `<div>` 支持嵌套盒树（单次 `HTML_PRINT` 内最多 4 层）并进入文档流：

    - 省略 `height` 时自动高度（内容行高＋padding/border，并与子块视觉底（含上下 `margin`）汇总取大值）
    - 相对定位顶层 div 的视觉高超出锚定行时产生占位行（`max(1, ceil((盒高 − 1) / 行高))`），计入 `LINECOUNT`；`CLEARLINE` 先消化占位行
    - `display='row'` 横排容器：直接子 `<div>` 自左向右并排，`gap` 控制横向间距（仅左值 `gap.Left` 生效）
    - `margin` 为盒外距（上下进入占位、左右参与并排／盒位置）
    - 横排相邻兄弟盒（`gap=0`、水平 margin=0、竖区间重叠）中间竖边只画一条单宽线；透明回退仅识别 `Color.Transparent` 精确值（`#00000000` 等不回退、共享线不画）
    - 嵌套／row／占位／共享边详见 [HTML 标签语法](../tutorial/html-syntax.zh.md#auto-height-block-placeholder)

### ![](../assets/images/IconSK.webp)`FONTSTYLE` 的下划线·删除线（DotNet 同步）
!!! summary ""

    `FONTSTYLE` 命令的位掩码新增下划线和删除线。

    - Underline = `8`：下划线
    - Strikeout = `4`：删除线

!!! example "例"

    ``` { #language-erb }
    FONTSTYLE 8
    PRINTL 此文本带有下划线
    FONTSTYLE 4
    PRINTL 此文本带有删除线
    FONTSTYLE 12
    PRINTL 下划线+删除线
    ```

### ![](../assets/images/IconSK.webp)`HTML_PRINT` 的 `<font>` 标签 `size` 属性
!!! summary ""

    `<font>` 标签新增 `size` 属性，支持指定字体大小（像素单位）。

    - `size='24'` 或 `size='24px'`：以像素为单位指定字体大小
    - 嵌套 `<font>` 标签时继承外层字体大小设置
    - 详细说明请参阅 [HTML_PRINT](../Emuera/HTML_PRINT.zh.md#font)

### ![](../assets/images/IconSK.webp)图像翻转逻辑（DotNet 同步）
!!! summary ""

    在 `SPRITECREATE` 等命令中指定 `destRect.Width`/`Height` 为负值时自动翻转图像。

    - 水平翻转：`Width` 为负值
    - 垂直翻转：`Height` 为负值
    - 使用 `canvas.Scale(sx, sy)` 实现，支持带 `SKColorFilter` 的翻转渲染

### ![](../assets/images/IconSK.webp)`EXISTVAR` 的扩展
!!! summary ""

    `EXISTVAR` 新增第二参数。第二参数为非 0 时，除了确认变量名存在外，还确认存储单元是否存在。

### ![](../assets/images/IconSK.webp)`INITRAND`/`DUMPRAND` 与新随机数算法解耦
!!! summary ""

    移除 `UseNewRandom` 检查，`INITRAND`/`DUMPRAND` 始终操作 MTRandom 状态。

    - 原版中 `UseNewRandom=true` 时，`INITRAND`/`DUMPRAND` 输出警告并跳过
    - Skia 版直接调用 `InitRanddata()`/`DumpRanddata()`，不影响 `GetNextRand`
    - 旧脚本中使用 `DUMPRAND`/`RANDOMIZE`/`INITRAND` 的存档 hack 可继续使用
    - **Skiav18.0.1 起**：`DUMPRAND` 会把状态写回 `RANDDATA`，`DUMPRAND` → `INITRAND` 的存档/恢复重新生效。`UseNewRandom` 默认改为 `true`（缺少 `setting.json` 时也使用新随机数）

### ![](../assets/images/IconSK.webp)`SETANIMETIMER` 的命令化·`GETANIMETIMER` 的新增
!!! summary ""

    EM+EE 中 `SETANIMETIMER` 作为式中函数（`FunctionMethod`）实现，总是返回 `1`。Skia 版将其重构为命令（`AInstruction`），不再有返回值。同时新增了 `GETANIMETIMER` 式中函数，用于获取当前计时器值。

!!! info "API"

    ``` { #language-erbapi }
    SETANIMETIMER time
    int GETANIMETIMER
    ```

    | 项目 | EM+EE | Skia版 |
    |:---|:---|:---|
    | `SETANIMETIMER` | 式中函数（返回值: 总是`1`） | 命令（无返回值） |
    | `GETANIMETIMER` | ❌ 不存在 | ✅ 式中函数（返回当前计时器值） |

!!! warning "注意"

    EM+EE 中 `SETANIMETIMER` 可以作为式中函数调用，但 Skia 版仅支持命令语法。如果 EM+EE 的 ERB 中使用了 `RESULT = SETANIMETIMER(100)` 这样的写法，在 Skia 版中会编译报错。

### ![](../assets/images/Iconetc.webp)`BITMAP_CACHE_ENABLE` 的命令化
!!! summary ""

    EM+EE 中 `BITMAP_CACHE_ENABLE` 作为式中函数（`FunctionMethod`）实现。Skia 版将其重构为命令（`AInstruction`），不再有返回值。功能本身无变化。

!!! info "API"

    ``` { #language-erbapi }
    BITMAP_CACHE_ENABLE flag
    ```

    | 项目 | EM+EE | Skia版 |
    |:---|:---|:---|
    | `BITMAP_CACHE_ENABLE` | 式中函数（有返回值） | 命令（无返回值） |

!!! warning "注意"

    EM+EE 中 `BITMAP_CACHE_ENABLE` 可以作为式中函数调用，但 Skia 版仅支持命令语法。

### ![](../assets/images/Icondotnet.webp)`SQL_CONNECTION_OPEN` 的安全强化
!!! summary ""

    DotNet 版新增的便捷函数 `SQL_CONNECTION_OPEN` 已移植到 Skia 版，但修复了 DotNet 版的路径穿越漏洞和 PRAGMA 设置问题。

!!! info "API"

    ``` { #language-erbapi }
    SQL_CONNECTION_OPEN name
    ```

    | 项目 | DotNet版 | Skia版 |
    |:---|:---|:---|
    | PRAGMA设置 | `journal_mode = OFF; synchronous = OFF` | `journal_mode = WAL; synchronous = NORMAL` |
    | 崩溃安全性 | ❌ 数据库有损坏风险 | ✅ 崩溃时数据库安全 |
    | `name`路径验证 | ❌ 无（路径穿越漏洞） | ✅ 验证非法字符和`..` |
    | DB存储位置 | `sav/temp_db/` | `sav/sql/` |

!!! warning "注意"

    `name` 参数会进行非法字符和 `..` 验证，防止 ERB 脚本突破 `sav/sql/` 目录。DotNet 版中 `SQL_CONNECTION_OPEN "../../etc/exploit"` 这样的调用是可能的，但 Skia 版会抛出 `CodeEE`。

---

## 新增命令·式中函数 { #new-commands }

### ![](../assets/images/IconSK.webp)`SETIMAGELAYER` 系 — 独立图像图层
!!! summary ""

    独立图像图层系统，支持 depth 顺序绘制、透明度、颜色矩阵和滚动跟随。与 CBG 系共享统一的深度排序管线。

    !!! info "统一深度渲染管线"

        SETIMAGELAYER、CBG 和 escapedParts（包括 div）共享同一套深度排序系统。三个深度来源（edepth + cbgList.zdepth + idepths）合并为统一的降序列表，在每个深度层级按以下顺序绘制：ImageLayer → CBG → 文本 → escapedParts。

        **旧行为**：ImageLayer 在 Step 3 独立绘制，escapedParts/div 在 Step 4 独立绘制——两套分离的深度系统，div 始终渲染在 ImageLayer 之上。

        **新行为**：SETIMAGELAYER 的 depth 大于 div 的 depth 时，ImageLayer 可以渲染在 div 之上。

    !!! info "DrawingParam_ShapePositionShift 偏移"

        HTML img/shape/text 有 2–4px 的 X 轴偏移，而 div 背景和 SETIMAGELAYER 无此偏移。

!!! info "API"

    ``` { #language-erbapi }
    SETIMAGELAYER spriteName, depth, x, y, width, height{, opacity, CM_ARRAY, followScroll}
    CLEARIMAGELAYER depth
    CLEARIMAGELAYER_ALL
    int EXISTSIMAGELAYER(depth)
    int GETLINEY(lineNo)
    ```

    - `depth`：图层深度。值越小越靠前绘制
    - `opacity`（可省略，默认 `255`）：不透明度
    - `CM_ARRAY`（可省略）：`ref int[]` 型。4×5 颜色矩阵（20 个元素）
    - `followScroll`（可省略，默认 `0`）：`1` 时跟随文本滚动
    - `GETLINEY`：返回指定行号的物理 Y 坐标，用于将 SETIMAGELAYER 图层与文本流对齐

!!! example "例"

    ``` { #language-erb }
    ; 设置图层
    SETIMAGELAYER "bg_sprite", 0, 100, 200, 300, 400, 200, CM, 1
    ; 确认图层是否存在
    IF EXISTSIMAGELAYER(0)
        CLEARIMAGELAYER 0
    ENDIF
    ; 清除全部图层
    CLEARIMAGELAYER_ALL
    ```

!!! warning "注意"

    SETIMAGELAYER 仅在 Skia 版中可用。与 CBG 系共享统一深度排序管线，但图层数据独立管理。

### ![](../assets/images/IconSK.webp)`CALLSTR` 系 — 动态函数调用
!!! summary ""

    调用存储在字符串变量中的函数名。可动态切换函数名。被调用函数执行 `RETURN` 时设置 `RESULT`，到达末尾时 `RESULT` 设为 `0`，与 `CALL` 行为一致。

!!! info "API"

    ``` { #language-erbapi }
    CALLSTR stringVariable
    JUMPSTR stringVariable
    TRYCALLSTR stringVariable
    TRYJUMPSTR stringVariable
    TRYCCALLSTR stringVariable
    TRYCJUMPSTR stringVariable
    ```

!!! example "例"

    ``` { #language-erb }
    #DIMS funcName = "MY_EVENT"
    CALLSTR funcName
    ; 带存在检查
    TRYCALLSTR funcName
    ```

### ![](../assets/images/IconSK.webp)`EVAL` / `EVALS` — 字符串表达式求值
!!! summary ""

    对作为字符串传入的 ERB 表达式进行求值并返回结果。

!!! info "API"

    ``` { #language-erbapi }
    int EVAL(string{, int})
    string EVALS(string{, string})
    ```

!!! example "例"

    ``` { #language-erb }
    PRINTVL EVAL("1 + 2 * 3")  ; → 7
    PRINTS EVALS("TOSTR(100)")  ; → "100"
    ```

### ![](../assets/images/IconSK.webp)`BITARRAY` 系 — 位数组操作
!!! summary ""

    将整数数组作为位数组操作的函数群。适合标志管理。

!!! info "API"

    ``` { #language-erbapi }
    int BITSET(ref int[], bitIndex{, value, elementSize})
    int BITGET(ref int[], bitIndex)
    int BITTOGGLE(ref int[], bitIndex)
    int BITINDEXOFFIRST(ref int[]{, findSet})
    ```

!!! example "例"

    ``` { #language-erb }
    #DIM flags, 10
    BITSET flags, 5       ; 设置第5位
    PRINTVL BITGET(flags, 5)  ; → 1
    BITTOGGLE flags, 5    ; 翻转第5位
    ```

### ![](../assets/images/IconSK.webp)MAP 扩展函数（6 个新增）
!!! summary ""

    在 EM+EE 的 MAP 函数（12 个）基础上扩展，共提供 18 个 MAP 操作函数。

!!! info "API"

    ``` { #language-erbapi }
    string MAP_VALUES(mapName)
    string MAP_TOSTRING(mapName{, pairSep, kvSep})
    int MAP_FROMSTRING(mapName, str{, pairSep, kvSep})
    int MAP_MERGE(destMapName, srcMapName)
    int MAP_REMOVEIF(mapName, operator, value)
    string MAP_FINDKEY(mapName, operator, value)
    ```

!!! example "例"

    ``` { #language-erb }
    MAP_CREATE "myMap"
    MAP_SET "myMap", "key1", "value1"
    MAP_SET "myMap", "key2", "value2"
    PRINTS MAP_VALUES("myMap")      ; → "value1,value2"
    PRINTS MAP_TOSTRING("myMap")    ; → "key1=value1,key2=value2"
    MAP_MERGE "myMap", "otherMap"
    ```

### ![](../assets/images/IconSK.webp)数学函数扩展（三角函数·取整处理）
!!! summary ""

    在 EM+EE 的数学函数基础上新增三角函数和取整函数。提供 Int 版和 Float 版的同名重载。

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

### ![](../assets/images/IconSK.webp)`HTML_PRINTC` / `HTML_PRINTLC` — 右对齐/左对齐 HTML 输出
!!! summary ""

    以右对齐或左对齐方式输出 HTML 字符串。即使在非等宽字体下也能实现像素级对齐。

!!! info "API"

    ``` { #language-erbapi }
    HTML_PRINTC htmlString {, cellWidth}
    HTML_PRINTLC htmlString {, cellWidth}
    ```

### ![](../assets/images/IconSK.webp)`SPRITECREATEFROMFILE` — 从文件创建 Sprite
!!! summary ""

    从图像文件直接创建 Sprite。无需经过 Graphics 缓冲区（GCREATE）即可生成 Sprite。

!!! info "API"

    ``` { #language-erbapi }
    int SPRITECREATEFROMFILE spriteName, filePath{, x, y, width, height}
    ```

### ![](../assets/images/Icondotnet.webp)`G_POLYGON` 系 — 多边形绘制
!!! summary ""

    从 DotNet 版移植。进行多边形的描边和填充。仅 SkiaSharp 模式可用（GDI 模式下抛出 CodeEE）。

!!! info "API"

    ``` { #language-erbapi }
    G_POLYGON_DRAW gID
    G_POLYGON_FILL gID
    G_POLYGON_POINT_ADD gID, x, y
    G_POLYGON_POINT_CLEAR gID
    ```

### ![](../assets/images/IconSK.webp)`TEXT_BGC_ON` / `TEXT_BGC_OFF` — 文本背景色控制
!!! summary ""

    控制文本背景色的显示和隐藏。

!!! info "API"

    ``` { #language-erbapi }
    TEXT_BGC_ON
    TEXT_BGC_OFF
    ```

    - 填色 `div`（`color` 属性 alpha 值非 0）内的行不叠加绘制 `TEXT_BGC` 行背景（Skiav19.0.1+；无填充／alpha=0 的 div 与普通行不变）。详见 [TEXT_BGC](../Reference/TEXT_BGC.zh.md)

### ![](../assets/images/IconSK.webp)SQL 参数化查询
!!! summary ""

    用于防止 SQL 注入的参数化查询。

!!! info "API"

    ``` { #language-erbapi }
    string SQL_ESCAPE(str)
    SQL_P_EXECUTE_NONQUERY query, arg0, arg1, ...
    SQL_P_EXECUTE_READER query, arg0, arg1, ...
    long SQL_P_EXECUTE_SCALAR_LONG query, arg0, arg1, ...
    string SQL_P_EXECUTE_SCALAR_STRING query, arg0, arg1, ...
    float SQL_P_EXECUTE_SCALAR_FLOAT query, arg0, arg1, ...
    ```

    - `@0`, `@1`, ... 占位符实现安全查询执行

### ![](../assets/images/IconSK.webp)`STRICT_FONT_FALLBACK` — 严格字体回退
!!! summary ""

    启用严格字体回退模式。

---

## DotNet 同步功能 { #dotnet-sync }

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)GETCSVNOBY* 名称反查
!!! summary ""

    从 NAME/NICKNAME/CALLNAME/MASTERNAME 反查角色注册编号 (NO)。O(1) 查找，未找到时返回 `-1`。

!!! info "API"

    ``` { #language-erbapi }
    int GETCSVNOBYNAME(str)
    int GETCSVNOBYNICKNAME(str)
    int GETCSVNOBYCALLNAME(str)
    int GETCSVNOBYMASTERNAME(str)
    ```

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)`MATCHALL` / `MATCHALLEX` 全量搜索
!!! summary ""

    数组全量搜索。从 DotNet 版的指令形式重新设计为表达式函数。不污染 RESULT。

!!! info "API"

    ``` { #language-erbapi }
    int MATCHALL(var, value{, beg, end{, outArr}})
    int MATCHALLEX("varName", value{, beg, end{, outArr}})
    ```

    - 返回值：匹配数
    - `outArr`（可省略）：存储匹配索引的数组（从 0 开始）

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)Preload 字节级缓存
!!! summary ""

    启动时将 ERB/CSV 文件预加载到内存。通过 `EraStreamReader.OpenOnCache()` 从缓存读取，避免磁盘 IO。编译完成后调用 `Preload.ClearAndCompact()` 释放源码缓存（一次 LOH 压缩 GC），需要时再从磁盘回读（v16.6.14；eraTW 实测标题界面工作集 1.08 GB → 0.67 GB）。v21.0+：`lazyloading.cfg` 指定的懒目录在启动预加载时跳过，未缓存文件在首次引用时从磁盘读取。

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)Stopwatch 高精度计时
!!! summary ""

    将 `SpriteAnime`/`SpriteAnimated` 的动画帧计时从 `DateTime.Now` 迁移到 `Stopwatch.GetTimestamp()`。消除系统时钟精度限制（~15ms），提升动画帧率稳定性。

### ![](../assets/images/IconSK.webp)变量写入监视
!!! summary ""

    调试窗口变量监视页新增"开始监视 / 停止监视并打印报告"按钮，以监视列表中的变量为对象集，记录监视期间每次 ERB 脚本写入的变量、新值、所在函数与文件行号。明细写入 `debug\var_write.log`（超 10 万条后仅统计），停止时在控制台打印汇总报告。单点赋值（`=` / `+=` 等）、`VARSET` / `CVARSET`、数组字面量赋值均覆盖；调试窗口自身的写入（锁定写回/值单元格赋值/控制台手动赋值）自动排除；关联数组与字符串下标暂不支持，开始监视时明确提示跳过原因。勾选「记录调用栈」或给 CLI `watch` 传 `stack` 后，位置字段扩展为由内到外最多 20 帧的内联调用栈，与打印监视同格式（v15.1.0）。

---

## 稳定性修复 { #stability-fixes }

| 修复 | 说明 |
|:---|:---|
| TOINT 边界回退 | [TOINT 扩展](#variables)接受 Float 参数时的保护性回退：非法输入返回 0 而非崩溃 |
| METHOD_Instruction Float 分支 | [Float 类型](#variables)的配套修复：原版仅 Integer/String 两分支，Float 函数作命令调用时结果丢失；Skia 新增 Float→RESULTF 分支 |
| MainWindow null 检查 | 引擎未初始化时的操作不会崩溃 |
| PrintStringBuffer 空检查 | 空输出行不会越界访问 |
| SKPaint using 资源释放 | 补充遗漏的 `using var` |
| ColorMatrix GDI+→SkiaSharp 修正 | 列优先→行优先布局，平移分量\*255f |
| OpenGL 上下文丢失崩溃 | 双显卡/虚拟机环境下自动降级 |
| DIV 按钮命中测试回退 | [DIV 渲染优化](#skia-sharp)的边界保护：O(1) 定位以等高行为前提，多行内容破坏索引映射，回退到线性遍历确保点击仍可用 |
| SQL_CONNECTION_OPEN 安全修复 | [安全强化](#changed-commands)的稳定性维度：路径穿越阻断、连接泄露修复、PRAGMA OFF→WAL 防崩溃损坏 |
| opDictionary 运算符反查修复 | 上游 emuera.em 的 `opDictionary` 集合初始化器遗漏 `/`, `%`, `==` 三个条目，`ToOperatorString()` 返回空字符串导致错误消息不完整；运算符本身计算不受影响 |
| ALS 多对一映射修复 | 系统变量 ALS 文件中多个别名指向同一 index 时原版报错跳过；改为检查别名名称重复，允许多个别名映射同一 index |
| ERD 系统 ALS 别名支持 | 用户定义变量（`#DIM`）的 CSV 文件现在支持对应的 `.als` 别名文件，别名注入 `erdNameToIntDics` 字典 |
| 调试窗口自定义函数求值修复 | WaitInput 状态下 `console.IsRunning=False` 导致 `runScriptProc` 拒绝执行函数体；`GetValue` 新增 `forceRunning` 标志绕过检查；清除 `MethodReturnValue` 残留值防止返回无关 HTML 字符串；修复 `ReturnF` 后 `currentLine=null` 的 NRE；修复 `GetValue` 失败路径 `ScopeOut` 泄漏和成功路径 `currentLine` 残留 |

---

## 功能比较 { #feature-comparison }

| 功能 | EM+EE | Skia版 | 备注 |
|:---|:---:|:---:|:---|
| 渲染 | GDI+ | SkiaSharp | 跨平台支持 |
| 浮点数 | ❌ | ✅ Float型 | RESULTF/LOCALF/ARGF |
| 动态函数调用 | ❌ | ✅ CALLSTR系 | 字符串变量指定函数名 |
| 字符串表达式求值 | ❌ | ✅ EVAL/EVALS | 运行时表达式求值 |
| 位数组 | ❌ | ✅ BITARRAY系 | 适合标志管理 |
| MAP函数 | 12个 | 18个 | 新增6个 |
| SQL | 基础 | XML联动+参数化 | 导入/导出/安全查询 |
| 数学函数 | 基础 | 三角函数+取整 | SIN/COS/TAN等 |
| 右对齐/左对齐HTML输出 | ❌ | ✅ HTML_PRINTC/LC | |
| 文件→Sprite | ❌ | ✅ SPRITECREATEFROMFILE | 无需GCREATE |
| 图像图层 | 仅CBG | ✅ SETIMAGELAYER系 | depth/透明度/颜色矩阵 |
| 渲染控制 | ❌ | ✅ ANIMETIMER/TEXT_DRAWING_MODE/SKIA_QUALITY | |
| 多边形绘制 | ❌ | ✅ G_POLYGON系 | 从DotNet版移植·仅SkiaSharp模式 |
| 文字装饰线 | ❌ | ✅ 下划线/删除线 | FONTSTYLE扩展 |
| 文本背景色控制 | ❌ | ✅ TEXT_BGC_ON/OFF | |
| 渲染后端 | ❌ | ✅ Auto/OpenGL/CPU | |
| 引用参数 | 仅数组 | ✅ 元素引用+OUT | #REF/#REFF/OUT新增 |
| CBGSETSPRITE扩展 | 基础 | ✅ 缩放/透明度/CM | |
| SPRITECREATE扩展 | 基础 | ✅ 偏移/目标尺寸 | |
| 图像翻转 | ❌ | ✅ 负尺寸翻转 | |
| 音频 | 仅播放 | SoundTouch | 节奏/音高变更 |
| 加载 | 全量 | 延迟+Preload | 面向大型游戏 |
| 函数参数 | 固定长度 | VARIADIC ARG/ARGS/ARGF | 可变长参数 |
| SELECTCASE | 线性扫描 | 跳转表优化 | O(n) → O(1) |
| CSV反查 | 无 | GETCSVNOBY* 4函数 | 源自 DotNet |
| 数组全量搜索 | MATCH 仅计数 | MATCHALL/MATCHALLEX | 源自 DotNet，重新设计 |
| 资源管理 | 无 | ✅ RM_系/LRU缓存 | |
| 全屏模式 | ❌ | ✅ F11 | 工具栏自动显示 |
| 错误处理事件 | ❌ | ✅ BEFORE_THROW/BEFORE_ERROR | 脚本级异常拦截 |
| ALS 别名 | 仅系统变量 | ✅ 用户变量+多对一映射 | ERD 系统扩展 |

## 沿革与开发背景

本项目最初的目标是在 CRER 长期暂停开发的 lazyloading 功能变体 [CRER/emuera.em](https://gitlab.com/CRER/emuera.em) 中跟进 EM+EE 的更新。

- CRER 版本声称内核已更新至 EE47，但实际发现 EE46–47 两个版本的移植均不完整。原因之一是 EM+EE 从 EE46 起连续数个版本对命名空间和文件架构进行了大幅重构，使得变体跟进上游更新变得极为困难。

此后，开发者进行了若干功能优化、错误修正与功能新增。

随后，开发者着手合并 EM+EE 仓库中的 `ee+em/VVII-SkiaSharp` 分支。虽然两者都用上了 SkiaSharp 库，但渲染架构完全不同——这并非开发者不愿复用 VVII 的代码，而是因为 EM+EE 和本项目各自引入了大量渲染相关的新功能，使得架构性重构成为必然。

- 另外需要说明的是，Skia 的 SQL 系统是完全独立开发的。开发者是在看到使用 Emuera DotNet 引擎的 eraMS 使用了 SQL 系列函数后，才萌生了开发此系列函数的想法。开发时并未找到 DotNet 的源代码，仅检索到匿名版上的发布信息，误以为是 MGT 的自研引擎。直到编纂本文档时才发现 VVII 开发的 SkiaSharp 变体就是 DotNet 变体，其中已存在 SQL 系统的实现。

SkiaX 是以 Skia 变体的逻辑为内核开发的 Android 端 Xamarin 引擎，框架移植自 [Future-R/XEmuera](https://github.com/Future-R/XEmuera)。

- 但同样地，由于两者的内核引擎在渲染层面发生了根本性变化——最初的 XEmuera 内核仅支持 Emuera 本体，之后由 CKRainbow 和 Future-R 逐步适配了 EM+EE 内核的渲染逻辑——因此除了框架、页面导航和触屏交互逻辑两者一致外，渲染实现上几乎完全不同。
