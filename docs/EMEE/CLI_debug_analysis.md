---
---

# CLI 起動オプションと AnalysisMode コンパイル検査

> EM+EE（Skia 変体を含む）が `System.CommandLine` で実装したコマンドラインインターフェース、
> **AnalysisMode** による `.ERB` コンパイル検査、および `--CliDebug` エージェント駆動プロトコルの解説。
> 実装正本＝`Program.cs`（`Main`）/ `Runtime/Script/Process.cs` / `Runtime/Script/Loader/ErbLoader.cs` / `Runtime/Script/Data/ParserMediator.cs` / `UI/CliDebug/CliDebugHost.cs`。
> 本ページの AnalysisMode 仕様は **Skiav20.1.0 以降**が対象（旧版の解析モードとは引数・出力・終了コードが異なる）。

## コマンドラインオプション

| オプション | 説明 |
|---|---|
| `--ExeDir <dir>` | 指定フォルダの Era を起動する（作業ディレクトリ指定） |
| `-Debug`（`-debug`/`-DEBUG`） | デバッグモード |
| `-GenLang` | 言語ファイルテンプレート生成 |
| `--analysis-all` | **全量コンパイル検査**：`<ExeDir>\ERB` 配下の全 `.erb` を固定再帰で対象にする（一回限りの審査用。日常は対象 `.ERB` ファイルを位置引数で指定） |
| **位置引数 `<file.ERB>...`** | **AnalysisMode**：コンパイル検査する `.ERB` ファイル（1 個以上）。ディレクトリは受け付けない（終了コード 2） |
| `--CliDebug` | **CLI デバッグモード**：stdin/stdout の JSON Lines プロトコルでエージェント駆動（`-Debug` を暗含）。モーダルダイアログは stdout イベントに変換される |

## AnalysisMode（対象ファイルのコンパイル検査）

位置引数（`.erb`、大小文字不問）または `--analysis-all` のいずれかを与えると `Program.AnalysisMode = true` になる（両方併用可）。

```bat
REM 単一／複数ファイル
Emuera.exe --ExeDir "D:\game" "D:\game\ERB\M_KOJO_KX_イベント.ERB" ["D:\game\ERB\SHOP.ERB" ...]
REM 一回限りの全量検査
Emuera.exe --ExeDir "D:\game" --analysis-all
```

1. **二段階解析**：段階 1 で `<ErbDir>` 配下の全 `.erb` からラベル骨組みのみ収集（関数本体の引数 AST は構築せず、遅延ロードテーブルの読み書きも行わない）。`labelDic.Initialized = true` 後、段階 2 で**対象ファイルの全関数体のみ**を `ParseFunctionWithCatch` で解析する。対象外ファイルは解析されず、その警告も除外される。
2. **コンパイル設定**：AnalysisMode では `DebugMode = true` を強制し（`[IF_DEBUG]` ブロック／`;#;` 行／デバッグ命令の引数解析を有効化）、`CliDebugMode` は有効化しない。`debug.config` 読み込み・`debug/` 作成・タグごとのログ出力は行わない。
3. **構造化診断**：`ParserMediator` が警告を対象ファイルでフィルタして専用リストへ収集し（表示バッファを経由しないため `MaxLog` FIFO 切り捨てなし）、`<ExeDir>\Analysis.log`（UTF-8 BOM なし）と stdout に同一の行を出力する。行形式は `警告Lv{level}:{file}:第{line}行:{mes}`（致命的は `错误:{file}:第{line}行:{mes}`）。stdout 末尾に `ANALYSIS_RESULT: targets={N} lv1={a} lv2={b} lv3={c} errors={d} rc={rc} elapsed_ms={ms}` を出す。段階所要時間は stderr に `ANALYSIS_PHASE: init_ms=… stage1_ms=… stage2_ms=… write_ms=… total_ms=…` を出力する。
4. **終了コードと自動終了**：`rc=0`＝Lv2/Lv3/errors なし（Lv1 は列挙するが非阻止）、`rc=1`＝Lv2/Lv3/errors あり、`rc=2`＝引数・初期化の致命的エラー（stderr に理由、ダイアログなし）。Flush 後 `Environment.Exit(rc)` で終了し、タイトル待ち・キー入力待ち・MessageBox は発生しない。`--CliDebug` を誤って付けても stdin プロトコル待ちにならず AnalysisMode として終了する。
5. **未定義関数の検出**：`CALL`／`CALLF`／式中の未解析関数は所在ファイル・行番号付き Lv2 警告になる。旧版の「ベースライン差分／既存警告の除外」運用は廃止（診断は対象ファイルのみに絞られ、正常解析と同じ意味論で判定される）。

## --CliDebug（エージェント駆動プロトコル）

stdin/stdout 上の **JSON Lines**。起動時に `{"type":"hello","protocol":1,...}` → `{"type":"ready"}` を出力し、
以後 `{"type":"out","text":...}`（コンソール出力のストリーム）、コマンド応答 `{"type":"result","id":...}`／
`{"type":"error",...}`、終了時 `{"type":"exit"}`。

| コマンド | 機能 |
|---|---|
| `input` / `click` / `key` | 入力・ボタンクリック・キー送信 |
| `debug` (`expr`) | デバッグ式評価 |
| `watch` / `trace` | 変数ウォッチ／実行トレース |
| `screen` / `state` / `buttons` | 画面・状態・選択肢取得 |
| `log` | コンソールログ取得 |
| **`quit`** | **クリーン終了**（ログのフラッシュを保証） |

> `--CliDebug` は対話的デバッグ用のホストであり、コンパイル検査の入口ではない（検査は上記 AnalysisMode を使う）。終了は `{"cmd":"quit","id":N}` または stdin の EOF。

## 関連

- 遅延ローディング機構と起動時ログの網羅性：エンジン知識ベース `lazyloading/`
- 実装：`Program.cs`（オプション解析・目標集合の検証）、`Process.cs`（二段階 `RunAnalysisMode`・`FinishAnalysis`）、
  `ErbLoader.cs`（`LoadErbAllForAnalysis`／`ParseFunctionForAnalysis`）、`ParserMediator.cs`（構造化診断収集）、`UI/CliDebug/CliDebugHost.cs`（プロトコル）
