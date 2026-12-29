# Changelog

All notable changes to Emuera-SKIA will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [21.0.0] — 起動読み込みの高速化（遅延テーブル O(1) 化／Preload の遅延ディレクトリ除外／rename 正規表現の前置判定）；RPK 拡張 `game.pak`（`ERB/`・`bad/` のパック内包、遅延テーブルのパック内バージョン、`LOADTEXT` のパックフォールバック）

### 追加

- **ゲームパック `game.pak`（RPK 第 2 期）**：リソースパックの対象を `resources/` から `ERB/`・`bad/` へ拡張。`resources.pak`／`resources.zip` に加えて `game.pak`／`game.zip` を読み込める 2 スロット構成（v2 インデックスはエントリごとに `version = (crc32 << 32) | length` を保持）。同名ファイルはディスク優先、パックは欠落分のみ補完。`ERATW_FORCE_PAK=1` でパック強制参照。`ERB/`・`bad/` を展開せずに `game.pak` で配布できる（展開しても動作）
- **遅延テーブルのパック内バージョン**：遅延読み込みテーブルの検証・書き出しがディスクの更新時刻（mtime）に加えてパック内エントリのバージョンを使うようになり、`game.pak` を差し替えても実際に変更された遅延ファイルだけが再読み込みされる（全テーブル失効しない）。`lazyloading*.bin` の形式・`LAZY_VERSION=1` は不変
- **`LOADTEXT` のパックフォールバック**：文字列引数の `LOADTEXT` は相対パスを cwd → `Program.ExeDir` の順でディスク検索し、いずれにも無い場合パックから読む（`bad/bad_apple*.txt` の 6,572 フレームを無展開で再生可能）。整数引数の `LOADTEXT`（セーブテキスト）と `SAVETEXT` は不変
- **ヘッドレスのパック状態対応**：`Emuera.Headless` の起動ディレクトリ検査もパックを参照するようになり、ディスク上に `ERB/` が無い `game.pak` のみの構成でも起動できる

### 変更

- **起動読み込みの高速化**：
  - 遅延読み込みテーブル構築の重複チェックを線形探索からファイル名ごとのキャッシュ（O(1)）へ変更。テーブル読み込み 1.47〜2.16 秒 → 0.21〜0.34 秒、内容・形式は不変
  - `Preload` が `lazyloading.cfg` の対象ディレクトリを起動時に読み飛ばすようになり、遅延ディレクトリ（eraTW で約 196 MB）を全読み込み・デコードしなくなった（未キャッシュのファイルは初回参照時にディスクから読む）。`File:Preload:End` 1.14〜1.74 秒 → 0.21〜0.25 秒、起動時ピークワーキングセット約 −426 MB（eraTW 実測）
  - rename 置換の正規表現を `[[` / `]]` を含む行のみに絞る前置判定を追加（正規表現・置換ロジックは不変、正規表現対象行 −99.11%）
  - 終了時の `ClearAndCompact` は従来どおり（弱体化案は定常メモリ +127〜160 MB のため不採用）
- **パック参照の統一**：ファイル列挙・バージョン取得などを共通の仮想ファイル層に集約（ディスク列挙＋パック内エントリの和集合、パック専用エントリは相対パス順）。ディスク↔パックの切り替え時はバージョン体系の差で一度だけ全テーブルが再構築され、以降は安定する（正常動作）

### 修正

- ディスク上に `ERB/` が無く `game.pak` のみの場合に `Emuera.Headless` が終了コード 2 で起動できなかった問題を修正

### 検証（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／977 warning（Skiav20.1.0 基準と一致）；`Emuera.Headless` Debug 0 error／23 warning；`EncodingHandler.Tests` 305 passed／0 failed
- 無パック回帰：`已記録 2596`、解析カウント 705337/28090/9284、遅延テーブル 2 点がベースラインとバイト一致、列挙 9877 項目が逐項一致。パック状態（実 `game.pak` 11,929 条目＝ERB 5,357＋bad 6,572）：初回 BuildTable 2596 項＝ZIP CRC/長さ、次回 Loaded；遅延ファイル 1 件変更で Changed 1 件のみ、eager ファイル変更ではテーブル不変；ディスク優先の混在状態、`ERATW_FORCE_PAK=1`、`bad/bad_apple*.txt` 6,572/6,572 がディスクと 1 文字単位で一致、CP932／UTF-8 BOM／欠落 `""`／整数 `LOADTEXT`・`SAVETEXT` を確認
- `dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` 成果物 23,813,980 B、`ProductVersion = 1824+v24+EMv18+EEv56+Skiav21`
- デスクトップ実機はユーザー確認済み；未検証：`@BADAPPLE` 6,572 フレームの通し再生とフレーム時間（抜き取り＋実パック全量直読みで代替）、`ERATW_FORCE_PAK=1` の完全起動（パック内に `plugins/` が無いため環境制限）
- **Android（SkiaX）**：カーネル Skiav21 同期済み；**Android バージョン**：`0.85.1` → `0.86.0`（versionCode 86 → 87）；APK ビルド・ユーザー実機確認済み

## [20.1.0] — AnalysisMode 単一／複数ファイルコンパイル検査の再構築（二段階インデックス＋対象関数本体のみ解析、診断を `Analysis.log`／stdout へ直接出力、`--analysis-all`）

### 追加

- **位置引数による `.ERB` コンパイル検査（AnalysisMode）**：`Emuera.exe --ExeDir <dir> <対象1.ERB> [...]` で指定した 1～複数ファイルのみをコンパイル検査する（拡張子の大小文字は不問。相対パスは cwd、次に `--ExeDir` 基準で正規化・重複排除）。ディレクトリ位置引数は既定で拒否（stderr＋`rc=2`、具体ファイル指定または明示的 `--analysis-all` を案内）。新設 `--analysis-all`：`<ExeDir>\ERB` 配下の全 `.erb` を固定再帰収集（`SEARCH SUBFOLDERS` 設定に左右されない）。単独または位置引数との併用可。
- **構造化診断と安定出力**：AnalysisMode では `ParserMediator` が対象ファイルでフィルタした警告を専用リストへ収集し（表示バッファ経由せず `MaxLog` FIFO 切り捨てを回避）、`<ExeDir>\Analysis.log`（UTF-8 BOM なし）と stdout に同一行を書き出す：`警告Lv{level}:{file}:第{line}行:{mes}`（致命的は `错误:{file}:第{line}行:{mes}`）。stdout 末尾に `ANALYSIS_RESULT: targets={N} lv1={a} lv2={b} lv3={c} errors={d} rc={rc} elapsed_ms={ms}`；段階所要時間は stderr に `ANALYSIS_PHASE: init_ms=… stage1_ms=… stage2_ms=… write_ms=… total_ms=…`。
- **終了コード 0/1/2 と自動終了**：`rc=0`＝Lv2/Lv3/errors なし（Lv1 は列挙するが非阻止）、`rc=1`＝Lv2/Lv3/errors のいずれかあり、`rc=2`＝引数／初期化の致命的エラー（stderr 案内、ダイアログなし）。Flush 後 `Environment.Exit(rc)` で終了し、タイトル待ち・キー入力待ち・`MessageBox` は起きない。`--CliDebug` を誤って付けても stdin の JSON Lines プロトコル待ちには入らない。
- **未定義関数の診断網羅**：未定義 `CALL` は `setJumpTo` で所在行付き Lv2 を直接発行（`warningDic` に溜まって黙って消える経路を撤去）。未定義 `CALLF` はローカライズ済み完全メッセージに統一。式中の未解析関数は `ExpressionParser` で現在行付き Lv2 を発行（`NullTerm(0)` 返却は維持）。

### 変更

- **二段階解析**：段階 1 で `<ErbDir>` 配下の全 `.erb` を `loadErb(..., isLazyLoading:false)` で走査しラベル骨組みのみ収集（関数本体の引数 AST は構築せず、遅延ロード表の読み書きなし、`lazyloading*.bin` を書かない）。段階 1.5 で `labelDic.Initialized=true` と `tempDic` クリア。段階 2 で対象ファイルの全 `FunctionLabelLine` のみ `ParseFunctionWithCatch` する（`Depth`/`IgnoreUncalledFunction`/`useCallForm` の制限なし）。他ファイル／遅延ディレクトリのコマンドラベルも解決でき、対象外ファイルは解析も警告も出さない。
- **AnalysisMode は `DebugMode=true` を強制（`CliDebugMode` は無効）**：`[IF_DEBUG]` ブロック、`;#;` デバッグ行、デバッグ命令の引数解析を有効にする。`debug.config` 読み込みと `debug/` 作成は行わず、`Loading...`／ラベルごとのログ出力も抑止する。

### 修正

- 旧 AnalysisMode で `LabelDictionary.Initialized=false` に起因していた大量の偽陽性（旧全ツリー 11,012 件中 99.6% 以上）、未定義 `CALL` の沈黙、`Analysis.log` の表示バッファ FIFO 切り捨て（最古 1,013 件消失）を解消。引数エラーで `MessageBox` 後に `rc=0` で終了する問題も修正。

### 検証（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／978 warning（Skiav20.0.1 基準と一致）；`Emuera.Headless` Release 0 error／23 warning；`dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` 成果物 `ProductVersion = 1824+v24+EMv18+EEv56+Skiav20.1.0`。`%TEMP%` 独立スナップショット実測：正例 4 組 `rc=0`・診断 0；負例 N1/N2/N2b/N4/N5/N7 すべて `rc=1` で正しいファイル／行番号を命中（N7 は `[IF_DEBUG]` と `;#;` の両方を検出）、U1–U3 `rc=2` ダイアログなし、U4 は `--CliDebug` 誤指定でも自動終了；対象外分離成立；`--analysis-all` 4525 対象で `lv2=0`（`SELECTCASE` 旧 871→0、`MAKE_STR`/`MAKE_INT` 旧 6,154→0）；非 AnalysisMode ヘッドレス `layout_log` PASS；`Analysis.log` と stdout 診断が行単位一致（60 件サンプル含む）。未検証：デスクトップ GUI 実機長時間回帰、Android 実機/APK。

## [20.0.1] — 履歴行が `MaxLog` に達した際のブロック占有予約失効を修正（ボックス高さ欠落／後続ブロックの重なり）

### 修正

- **履歴行が `MaxLog` に達するとブロック占有予約が失効**：`addRangeDisplayLine` で行バッチを追加する際、`displayLineList.Count` が `Config.MaxLog` に達していると、`addDisplayLine` が 1 行追加するごとに先頭行を淘汰するため、ループ終了後の `Count` は `startIdx` のまま；`ApplyBlockPlaceholderReservation(startIdx)` が `Count <= startIdx` で早期リターンし、相対配置の最上位 div の占有行が実体化されず後続ブロックが重なる（履歴 1500 満杯時にスタイル 2 → 従来 → スタイル 2 と切り替えると QOL ページの `rows` が 36 ではなく 10 になることを実測）。修正：ループ前に `deletedLines` の基準値を記録し、ループ後に実際の淘汰数で換算した `max(0, startIdx - evicted)` を有効開始位置として渡す。`MaxLog` 未満では `evicted = 0` で挙動は不変。影響は HTML `<div>` のブロック占有予約（Skiav20+）のみで、ERB 構文・セーブデータ・EWP プロトコルには及ばない。
- **SkiaX（Android）**：`feature/xamarin` にカーネル修正を同期し、SkiaX 独立コピー `Emuera.Xamarin/Platform/GameView/EmueraConsole.Print.cs` にも同じ修正を適用；**Android バージョン**：`0.85.0` → `0.85.1`（versionCode 85 → 86、対応カーネル Skiav20.0.1）。

### 検証（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／978 warning（基準と一致）；`Emuera.Headless` Release 0 error；`dotnet publish Emuera/Emuera.csproj -c Release-NAudio -r win-x64 --self-contained false` の成果物 `ProductVersion = 1824+v24+EMv18+EEv56+Skiav20.0.1`；ヘッドレス比較（`MAX HISTORY LOG LINES:80` 満杯履歴フィクスチャ）修正前 `rows=10`／snapshot 610 行、修正後 `rows=36`／snapshot 636 行（1500 設定と一致）；SkiaX `Emuera.Xamarin.Core` は両 TFM で 0 error。未検証：デスクトップ GUI 実機、Android 実機/APK。

## [20.0.0] — HTML `<div>` ネストボックスレイアウト（ボックスツリー／自動高さ／ブロック占有／横並び隣接枠線共有）；ヘッドレス入口の既定デバッグモードと `time.log` 修正

### 追加

- **HTML `<div>` ネストボックスツリー（E2-1）**：1 回の `HTML_PRINT` 呼び出し内で `<div>` の入れ子に対応（ルート＝第 1 層、最大 4 層。超過は `NestedTag`、余分な `</div>` は `UnexpectedCloseTag`、フレーム末尾の未閉じは `TagIsNotClosed`、`width` 省略は `NotSetAttribute`）。入れ子の子ボックスの `xpos`/`ypos` は親の内容ボックス基準。
- **自動高さとブロック占有**：`height` 省略時は自動で高さを決定（内容行数×行高＋padding/border、および子ブロックの視覚的下端（上下 `margin` 含む）との大きい方）。相対配置の最上位 div の視覚的な高さは文書フローに入り、占有行 `max(1, ceil((ボックス高さ − 1) / 行高さ))` を `LINECOUNT` に算入（`CLEARLINE` が先に占有行を消費、入力待ち前に空テキスト論理行へ実体化）。旧 `HTML_PRINTL_ROWS` の空行補完と行単位で等価。
- **`display='row'` 横並びコンテナと `gap`**：直接の子 `<div>` を文書順に左から右へ並べる（子ボックスの `xpos` は無視、`ypos` は保持）。`gap` を追加（1～4 値は `margin` と同じ解析、水平間隔には左値 `gap.Left` のみ使用；`gap > 0` で隣接子ボックスは枠線を共有しない）。
- **横並び隣接枠線の共有（E2-2）**：`display='row'` の隣接する直接兄弟ボックス（`gap.Left==0`、隣接水平 margin が 0、縦区間が重なる）の間の縦線は 1 本だけ描画（幅・色は太い側、同幅なら左；非保持側は重なり区間のみ譲る）。透明フォールバックは `Color.Transparent` の完全一致値のみ（`#00000000` などは非フォールバックで共有線は描かれない）。
- **EWP と旧フロントエンド互換**：`spans.children` はネスト div を再帰出力（≤4 層、共有枠線の子は任意で `shared`）；旧 FE の `legacy.line` はネスト/row 行を扁平化（単層の旧 div は逐バイト不変）。
- **ヘッドレス入口の既定デバッグモード（WF-5 E1）**：独立ヘッドレス入口 `Emuera.Headless` は既定で `DebugMode=true`（`[IF_DEBUG]`／`;#;`／`IS_DEBUG()`／`DEBUGPRINT*` が有効）。デスクトップ `--ewp-headless` と揃え、デスクトップ GUI の動作は不変。
- **Android 0.85.0 同期（SKIAX-1）**：SkiaX 独立コピーに E2 の div 機能（ボックスツリー／自動高さ／ブロック占有／row／共有枠線／`gap`）と `IsInsideDiv` 行内描画対応を同期；**Android バージョン**：`0.84.0` → `0.85.0`（versionCode 84 → 85、対応カーネル Skiav20）；Android 実機は未検証。

### 変更

- **`margin` を CSS 式の外側余白に変更（Changed）**：従来の内側へ食い込む／内容幅から差し引く扱いを廃止し、上下はブロック占有、左右は並びやボックス位置に影響する外側余白へ。本家 ERB に `margin=` の使用はなく、外部スクリプトは新意味論での確認が必要。

### 修正

- **読み込み時間ログ `time.log` が常に 0 バイト（WF-5 E2）**：`EmueraConsole.Initialize` で `if (Config.DisplayReport)` ブロック内にあったファイルストリームがブロック終了で解放され Flush もされなかった問題を、メソッドスコープの生存期間＋`try/finally` の Flush/Dispose（`process.Initialize` 失敗の早期 return と例外も対象）に修正。`DISPLAY LOADING REPORT:YES` で `Init:Start`…`Init:End` が正常に出力される。

### 検証（概要）

- `dotnet build Emuera.sln -c Debug --no-incremental` 0 error／978 warning（クリーンなベースラインと一致）；デスクトップ実機スモーク SMOKE-1 は 37 ケース中 36 PASS＋1 観察（透明枠線の制限、非保証）、0 FAIL；ヘッドレス治具で `[IF_DEBUG]`/`;#;` 行と `time.log`（600 B／23 行）を確認。未検証：Android 実機、デスクトップ WF-5 回帰、`process.Initialize` 失敗早期 return（静的論証）。

## [19.0.1] — 背景色付き HTML div 内の行で `TEXT_BGC` を重ねて描画しない（新版 INFO 枠の二重下地を解消）；F11 全画面の最前面固定を廃止

### 修正

- **背景を塗る div 内の行は `TEXT_BGC` を重ねない（MR!24）**：`color` 属性のアルファ値が 0 でない `<div>` を塗り済みの下地とみなし、その矩形内に落ちる div 子行には `TEXT_BGC` の行背景を描画しない。`color` を省略した div・アルファ値 0 の div と通常の行は従来どおり `TEXT_BGC` を使用し、`TEXT_BGC_ON` / `TEXT_BGC_OFF` の意味と ERB からの呼び出しは変わらない。**範囲**：デスクトップ Skia `Skiav19.0.1+` と Android `0.84.0+`（Xamarin 独立コピー）に反映済み。EWP フロントエンド（eraWire）は未対応
- **F11 全画面の最前面固定を廃止（FS-1、デスクトップ専用）**：全画面はボーダーレス最大化に変更し、現在のディスプレイを満たしてタスクバー／スタートメニュー領域を覆うが、ウィンドウを最前面に固定しない（Alt-Tab や他のウィンドウのクリックでゲームの上に正常に出られる）。終了時は元のウィンドウ状態に復元。新しい設定項目は増えない
- **修正：Android 端末の同期（MR!24）**：Android 0.84.0 で「塗り付き div 内の行は `TEXT_BGC` を重ねない」意味論を同期（Xamarin 独立コピー）
- **Android バージョン**：`0.83.0` → `0.84.0`（versionCode 83 → 84、対応カーネル Skiav19.0.1）

## [19.0.0] — FORM 二重区切りの一般化（`{}` と `%…%` がどちらも任意の式を展開可能、`{}` 第一標準・`%…%` フォールバック）；`<b>`/`<i>` スタイル不反映を修正

### 追加

- **FORM 補間 `{}` / `%…%` の一般化（FRM-1）**：両方の区切り記号が任意の式を受け付け、式の静的型で formatter を振り分ける——`String` → `formatPercent`（`LangManager.GetStrlenLang` の全角幅揃え付き）、`Integer`／`Float` → `formatCurlyBrace`（数値 `ToString()`、Float は既定の `double.ToString()`）。`{文字列}`、`%数値%`、`{"リテラル"}`、`%123%`、`{条件 ? "はい" # "いいえ"}` がすべて合法（式三項演算子の区切りは `? #`、`? :` ではない）。通常展開（幅・`LEFT` 揃えを含む）は等価で、空式のエラー文言（`EmptyBrace`／`EmptyPer`）のみ異なる。**`{}` を第一標準、`%…%` を互換フォールバックに降格**
- **移植不可の境界**：以上は **Skia変体（Skiav19+）** の拡張。原版Emueraは今も `{}` は整数のみ、`%%` は文字列のみで、`{文字列}`／`%数値%` のスクリプトは原版エンジンに移植不可。字句層は未変更で、`%…%` のトップレベル `%`（剰余）は制限が残る。剰余は `{A % 100}` または `%(A % 100)%` と書く
- **実装と検証（要約）**：`StrForm.FromWordToken` 一箇所のみ変更（`GetEraType()` で統一分岐、型チェックは未削除）。`dotnet build -c Debug --no-incremental` 0 error／977 warning（ベースライン一致）。用例 14/14 通過、旧合法構文の回帰は逐字一致

### 修正

- **デスクトップ `<b>` / `<i>` スタイル不反映（FIX-2）**：`DrawText` の `SKFont` オーバーロードで `SKPaint.FakeBoldText`／`TextSkewX` が no-op だったため、`SKFont` に `Embolden`／`SkewX` を設定しフォント分割時も反映
- **Android APK `<b>` / `<i>` スタイル不反映（FIX-5）**：同因。`Font.Style` を `SKFont.Embolden`／`SkewX` に書き込み、分割時も反映
- **Android バージョン**：`0.81.1` → `0.83.0`（versionCode 82 → 83、カーネル Skiav19 対応）

## [18.0.2] — 組み込み私有変数 `LOCAL` の静的セマンティクス修正（ExecutionContext による誤クリア）／`ARG` は動的を維持

### 修正

- **`LOCAL` 系が呼び出しを跨いで保持されるよう修正**：`LOCAL/LOCALS/LOCALF` は静的組み込み私有変数で、関数ラベルごとにトークン固有の配列を保持し、同一関数の呼び出しを跨いでリセットされない。`ExecutionContext` 導入後、`GetArrayLocal()` がすべて `CurrentContext` の配列を参照していたため毎回クリアされていた。`LOCAL/LOCALS/LOCALF` は token 固有の永続配列 `FallbackArray()` を使うよう修正
- **`ARG` 系は動的を維持**：`ARG/ARGS/ARGF` は `IntoFunction` が呼び出しごとに実引数／既定値を書き込み、`ExecutionContext` の呼び出し単位配列を継続使用（再帰呼び出しの隔離を維持）

## [18.0.1] — `DUMPRAND` の状態書き戻し修正（SparseArray のコピーで新規セーブの乱数が 0 固定）／`UseNewRandom` の既定値を `true` に変更

### 修正

- **`DUMPRAND` が `RANDDATA` を書き戻すように修正**：`SparseArray<T>.ToArray()` は新しい配列を返すため、`MTRandom.GetRand()` の結果がコピーにしか入らず `RANDDATA` は変化していなかった。`DumpRanddata()` の末尾で `RANDDATA.FromArray(state)` を呼び、`DUMPRAND` → `INITRAND` のセーブ／復元を復旧
- **新規セーブの乱数 0 固定を解消**：`RANDDATA` が全 0 の新規セーブで `DUMPRAND` 後に `INITRAND` すると、全 0 状態が `MTRandom` に入り `RAND` が常に 0 になっていた。`DUMPRAND` が実際の状態を保存することで、乱数分岐を含む `WHILE` の無限ループを回避

### 変更

- **`UseNewRandom` の既定値を `true` に変更**：`setting.json` が無い、または `UseNewRandom` が未記載の場合、新しい高速乱数アルゴリズムを使用。明示的に `false` を書いた場合は従来どおり `MTRandom` を使用
- **バージョン署名**: `Skiav18.0` → `Skiav18.0.1`

## [18.0.0] — 定数表宣言（CONSTTABLE）、`#DIMF` 多次元、1 次元組み込み配列の宣言長保証

### 追加

- **`#DIM` / `#DIMS` / `#DIMF` の `CONSTTABLE` 宣言**（別名 `常数表` / `常数数组`）：値と次元名を同名ファイルから読み、インライン初期値を不要にする。1 次元（`[登録番号,登録名,値]`）と 2 次元（`@1` / `@2` を (2,1) と (1,2) に配置）に対応し、名称添字は `USE ERD` に依存しない
- **値表の探索とマージ**：`CSV/<名称>.csv` を主表、`CSV/<名称>.erd` と `ERB/**/<名称>.ERD` を補助表としてマージ（主表優先、衝突は Lv1 警告）。主表が欠落・寸法不一致なら次の候補へフォールバックし、同名 `.als` の別名も自動読込
- **`#DIMF` の 1〜3 次元対応**：通常の浮動小数点変数、`SAVEDATA`、`GLOBAL`、関数内静的／動的ローカルで 2D/3D を使用可能
- **宣言制約**：`CONSTTABLE` はサイズ必須・インライン初期値禁止・ERH のみ。`#DIMF CHARADATA` は明示的に拒否

### 修正

- **1 次元組み込み配列の宣言長保証**：バイナリセーブの書き込み長と読み込み後の `SparseArray.Length` を `max(実行時長, VariableSize.CSV 宣言長)` に変更。短い旧セーブを読んだ後、宣言範囲内の要素（例：ITEM:1165）がセーブから欠落しなくなる

### 変更

- 2 次元表の不正な登録番号・値は、主表ならエラー（他に候補があれば次へ）、補助表なら警告してスキップ。空セルは既定値（`0` / `0.0` / `""`）として扱う

## [17.4.0] — リソースパック単一ファイル化（resources.pak）＋ ファイルエンコーディング検出の読み取り専用アクセス（開発ビルド、未リリース）

### 追加

- **`resources.pak` 単一ファイルリソースパック**：`ResourceStore` を新設し、`resources/` 配下の画像と画像 CSV を 1 つの ZIP コンテナに収めて同梱する。検索順は**ディスク → パック**（ディスク上の同名ファイルが優先、パックは欠落分のみ補完）。パックが無い場合の挙動は導入前とバイト単位で同一
- **2 つの動作モード**：インデックスモードはパック内 `.rpk-index.bin` を起動時に 1 回読み、以後 `RandomAccess` で直読み（ロック無し、`ArrayPool` でバッファ再利用）。インデックス欠落／破損時は `ZipArchive`＋グローバルロックへ退化し、意味論は逐条等価。`ERATW_FORCE_PAK=1` でパック強制参照
- **画像層 8 箇所の読み取り点を接続**：ビットマップキャッシュ／アニメーションフレーム／スプライトメタデータ／`GCREATEFROMFILE` をすべて「パック内バイト優先・ディスクパス委譲」に変更。`GetInfo` はインデックスの幅高さを直接取得（0 I/O：200 枚 3~4 ms、ディスク時 103~125 ms）
- **CSV のパック収納**：CSV の供給元を「ディスク ∪ パック」に変更し、絶対パス単位で重複排除（ディスク優先）。パック内 CSV は `MemoryStream`＋エンコーディング検出で解析（⛔ UTF-8 直デコード禁止、CP932 が文字化けする）
- **`SpriteMeta` のメモリ辞書化**：インメモリ SQLite を `Dictionary` に置換。行順は旧 `ORDER BY FrameIndex` と逐行等価、ディスク時のロード中央値 −46%
- **Android 側の同時接続**（Android 0.80.0）：画像層 3 ファイルと 4 つのフォールバックデリゲートを「バイト優先・パス委譲」に変更し、起動時に `PathProvider` の後で `ResourceStore.Configure` を注入
- `tests/EncodingHandler.Tests` を新設（エンコーディング、読み取り専用ファイル、I/O 例外、ストリーム位置、ディスク／pak のリソースロードを網羅）

### 変更

- `LoadContents` の早期 return 条件を「ディレクトリが無い **かつ** 利用可能なパックも無い」に変更——リリースパックでは `resources/` に説明ファイル 1 つだけを残せる
- `GCREATEFROMFILE` の存在判定を `File.Exists` から `ResourceStore.Exists`（ディスク ∪ パック、前者の上位集合）へ

### 修正

- エンコーディング検出は読み取り権限のみ要求：読み取り可・書き込み不可のリソース CSV が余計な書き込み要求でロード失敗しなくなった
- CP932 へのフォールバックは UTF-8 デコード失敗時のみ。ファイル不在・アクセス拒否などの I/O エラーはそのまま送出し、ロード失敗を成功として報告しない
- ストリーム検出は成功・例外の双方で呼び出し元の位置を復元。CSV エラー行のエコーは実際に読んだファイルからエンコーディングを検出

### 検証（2026-11-17）

- デスクトップ：`resources/` に画像も CSV も無いディレクトリでタイトルまで到達、抽出 411 スプライトで `NULL=0`／未生成 0。インデックスモードと退化モードで 411×10 フィールドに差異なし。インデックス全量 3,374 件／572.4 MiB が `ZipArchive` の読み取りと逐条バイト一致
- `Emuera.csproj`／`Emuera.Headless.csproj` ともに 0 error。開発リポジトリ 17.4 のウィンドウ起動／立ち絵／背景のスモークにユーザーが「テスト通過」と回答
- Android：Core デュアル TFM 0 error、APK 0 error。ユーザー実機テスト通過

***

## [17.2.0] — EWP のボタン面と再描画タイミング（G1／H5）＋ ホバー維持

### 追加

- **HTML ボタン span**（`legacy.spans` 内の加法。新規 cap なし、`hello.proto` 据え置き）: トップレベル `BuildSpans` と div 子要素 `BuildDivChildrenCore` がボタン区間の境界に `kind:"button"{start,end,x,advance,value[,title]}` を発行する（div 子要素は `y`／`depth` 付き、`x` は div 内容枠基準）。スタイルとテキストは従来どおり text span が担い、旧 FE は `unsupported` カウントに落ちる
- **`REDRAW 0` 中の legacy イベントバッファリング**（H5）: `line`／`clear` 系は直送せず、ネイティブ再描画点（`CliFramePainted`）／入力境界（`OnWaitInput`）／`snapshot`／`sys.state`／終局前に一括放出。バルブは 4096 件・16 MB、`ClearDisplay` は死んだシーンのバッファを破棄

### 変更

- **放出順の加固**（H5-2）: 直送前に滞留バッチを flush（`REDRAW 1` の新規行が滞留行より先に届かない）。`OnWaitInput` の予備放出を `inputReq` の null 判定前に移動。`batchBufBytes` は UTF-8 実バイトで計数
- **`--ewp`／`--ewp-headless` は `Config.FPS` の再描画スロットルを受けない**: `msPerFrame` を `1000/60` に固定（デバウンスは維持、GUI の挙動は不変）
- **div ボタン面は可視行範囲のみ収集**: `CollectSelectableButtons` は画面内の div ボタンだけを返し、スクロール外の履歴ボタンは `input.request.buttons` に載らない（全量形は CLI screen／診断用に残す）
- **`<div align=…>` を受理して無視**（`left`／`center`／`right`）: 未知属性で行全体が捨てられていたのを回避。ジオメトリは `xpos`／`width`／`height` のまま
- **ヒット幾何の単一化**：`MoveMouse` と `HitTestButtonAt` がそれぞれ持っていた「点 → ヒット先ボタン」の行／div 探索を `HitTestButtons` に統合（`HitPolicy` の 3 口径スイッチ：画面最下行／重複収集／div レイヤー順）。描画面と rect 自己検査が同じ実装を共有し、見た目の挙動は不変
- **バージョン署名**: `Skiav17.1` → `Skiav17.2`

### 修正

- **ホバーハイライトの維持**: `ButtonIsPointing` はオブジェクト参照で判定するため、全画面再レイアウト（`CLEARLINE`＋再印刷／HTML 再構築）でボタンが作り直されると `pointingStrings` に旧世代だけが残り、ハイライトは次のマウス移動まで戻らなかった（`Timelimit` 無しの待機には従来フォールバックが無い）。`RefreshStrings` の描画境界（`verticalScrollBarUpdate()` の後、`window.Refresh()` の前）で世代整理とヒット再計算を行う。ヒット入力は `MoveMouse` が保持する**論理**座標、無窓（`EwpHeadlessMode`）は早期 return
- **tooltip の判定を内容キーへ**（`Title`＋ボタン自身のテキスト＋`PointX,Width`）: 参照比較では全画面再レイアウトの画面で毎フレーム吹き出しがリセットされ、400 ms の遅延が成立しなかった
- `endTimer`×2／`InputMouseKey`／`endMacro` の `MoveMouse` フォールバックを削除（`inputReq.NeedValue` の時だけ動き、物理座標を読んでいた）

### 未検証

- ホバー／tooltip の GUI 目視細部（ユーザーは動くマップでハイライト常時点灯・tooltip 正常をスモーク済み）
- Android 実機（SkiaX 側はデュアル TFM ビルドのみ）

### 検証（2026-11-05）

- `dotnet build Emuera.sln -c Debug` 0 error（既存 CA 警告 971 件）。`Emuera.Headless` 0 error
- eraWire `g1_button_gate`／`h5_redraw_gate`／`g3_sprite_rt_gate`／`g4_title_img_gate`／`imgset6_fe_probe` PASS。`t7_docs_audit` PASS
- eraWire `pixel_frame_gate --headless` PASS

***

## [17.1.0] — 実行時スプライト無効化（R-IMG-1b）

### 追加

- **`sprite.invalidate`**（cap `sprite.export` に同居。新規 cap なし、`hello.proto` 据え置き）: `{texture,rev}`／`{all:true,rev}`。`rev` は**失効水位**で、失効はスクリプトスレッドで即時実行し、イベントはフレーム境界で合流送出する
- `EwpSpriteExport.Invalidate(name)`／`InvalidateAll()`: 名前指定／全量の失効（map／LRU／バイト台帳を同期、`revSeq` は巻き戻さない）
- `AppContents` の静的イベント `SpriteDisposed`／`SpriteDisposedAll`: `SPRITEDISPOSE`／`SPRITEDISPOSEALL`、同名 `SPRITECREATE` による置換でも通知

### 変更

- 失効済み rev は `sprite.data.fail{code:"expired"}` を返す（`not_found` ではない）。`ClearDisplay`／`sys.title` は例外で、スナップショットと `expired` を同時に破棄し旧 rev は `not_found`
- **バージョン署名**: `Skiav17` → `Skiav17.1`

### 未検証

- 実 `MOB_SYSTEM` のプレビュー再構築チェーンの目視確認

### 検証（2026-11-04）

- eraWire `rimg1b_sprite`／`rimg1b_fe`／`tierb` PASS。`t7_ci` 15 スイート PASS

***

## [17.0.0] — メモリ最適化と背景スナップショットの正式化（16.6.14／16.6.15 の集約）

> 16.6.14／16.6.15 は `develop-skiasharp` 上の開発版で、単独では配布していない。本版でこの 2 版の変更をまとめて公開する。細目は下の 16.6.14／16.6.15 の各節を参照。

### 追加

- **CBG 合成スナップショット書き出し**（cap `bg`）：`bg.set`／`bg.data`／`bg.fail`／`bg.clear`、FE→VM `bg.req`（rev 指定で再取得）、`legacy.textbgc` グローバル背景色イベント、`sys.state.bg`／`snapshot.full.bg` の加法フィールド。スナップショットは「背景色クリア＋SETBGIMAGE ベイク層＋CBG」のみで、テキスト行・行内 `escapedParts`・`SETIMAGELAYER` 層は含まない（EWP のセマンティックイベントが担う）
- `meta.metrics` に `bgDropped`／`bgSkippedIdentical` を追加（bg 書き出しの診断カウンタ。pixel の `dropped`／`writeDropped` とは命名を分ける）
- **クレジットウィンドウの ack 即時起床**：`NoteAck` に `Monitor.PulseAll(ackGate)` を追加し、ライターが 250 ms タイムアウトを待たずに起床（バースト時に吞吐が細らない）

### 変更

- **メモリ最適化**：ERB/CSV コンパイル完了後に `Preload.ClearAndCompact()`（ソースキャッシュ解放＋完全圧縮 GC＋LOH `CompactOnce`。eraTW 実測：タイトル画面ワーキングセット 1.08 GB → 0.67 GB、ロード後 1.36 GB → 1.01 GB）。`SharedBitmapCache` を「最大 200 枚」から **256 MB ハードバイト予算の LRU** に変更、`AnimSpriteCache` に 256 MB フレームバイト予算を追加、`SKBitmap.Decode` をグローバルロック外へ移動
- **バージョン署名**：`Skiav16.6.15` → `Skiav17`（`1824+v24+EMv18+EEv56+Skiav17`）

### 未検証

- GUI `Emuera.exe --ewp`＋最小化起動の boot 競合（`meta.state` が boot のまま、約 50% で再現。bg 機能とは無関係で、起動面の課題として保留）

### 検証（2026-11-04）

- `dotnet build Emuera.sln -c Debug` 0 error（既存 CA 警告 950 件）；eraWire `rimg1a_bg_gate` PASS（`bg.set`×20／`bg.data` 8 rev／`bgDropped=14`／`bgSkippedIdentical 0→2`／`pending` 正例／旧 FE はゼロイベント）
- eraWire `t7_ci` 12 スイート機能全 PASS（`n2` テキストハッシュを本版 GUI エンジンで実行）
- headless 実 staging（4100 ERB）初行 7.7 秒／ワーキングセット 732 MiB（描画なし口径）
- 音声の聴感・GUI スクリーンショット・VN 体感はユーザー側スモーク

***

## [16.6.13] — EWP audio v1（P3-E：AudioLedger v2 / ERB 内建 6 個）

### 追加

- **v1 台帳**（cap `audio.instances`）：単調ハンドル（セッション内で再利用しない／0＝拒否）、8 状態＋終態保持、`priority`／`steal:none`／`maxVoices`／`maxInstances` の准入と強奪、`stolenBy`。旧 11 スロットは上限に数えず、強奪対象にもならない
- **バス**：`master`／`bgm`／`se`／`voice` の `volume`／`mute`／`stop_all`。duck ルール（複数は min、既定 `voice→bgm` −12 dB は `audio.bus` 時のみ）
- **遷移**：`fadeIn`／`crossfade`／`seek`／`if_changed`。`audio.sync` 全量再構築（セッション最初の v1 イベント、≤128 KiB）
- **v1 イベント**：`audio.play`／`ctl`／`bus`／`duck`／`sync`。回供 `audio.state`／`fail` の handle 形＋`audio.device`／`audio.bus.state`。`sys.state.audio` v1 加法
- **ERB 内建 6 個**：`AUDIO_PLAY`／`AUDIO_CTL`／`AUDIO_BUS`／`AUDIO_DUCK`／`AUDIO_QUERY`／`AUDIO_BUS_QUERY`（v0.2 セッションは fail-closed）
- v1 モードでは旧 6 命令／5 メソッドを v1 イベントへ変換。`STOPSOUND` は旧 10 スロットの `playing`／`deferred` のみ。`audio.bgm/se` の二重送信なし

### 変更

- `hello.caps` に `audio.instances`／`audio.bus`／`audio.transitions`／`audio.meta` を追加（旧 FE は無視）
- hello.ok 前の音声意図は v1 shadow に記録し `audio.sync` で再構築。v0.2／audio なしは従来どおり破棄（再送なし）

### 検証（2026-10-31）

- eraWire `r_aud_wire.py --g1v1` **PASS 139/139**：55 ハンドル（44 新＋11 旧）の遅延接続 sync 75,031 B ≤128 KiB、sync がセッション最初の v1 イベント、強奪／`steal:none`／曲上限、`STOPSOUND`×`deferred`、未知ハンドル回供、`no_device` 閉鎖と `restored`、`bus`／`transitions`／`meta` 欠如の降格マトリクス
- v0.2 零回帰：`--g1` 120/120、`--g4` 旧 FE は v1 イベント 0 件
- 実機／聴感／PCM はユーザー側スモーク。⛔ 音声可用とは宣言しない
- バージョン署名：`Skiav16.6.12` → `Skiav16.6.13`

***

## [16.6.12] — EWP div.children 内のアニメーションフレーム表（N-4 収口）

### 追加

- **div 子ノード img に任意 `anim{count,delays}`**：最上位 span と同形（cap `sprite.export`）。従来は最上位行内 `<img>` のみがフレーム表を持ち、`div.children` 内のアニメスプライトは静的画像として扱われていた。旧 FE はこのキーを無視し、プロトコル版数は不変
- `sprite.req` の負 rev は従来どおりアニメフレーム疑似キー（`frame = -rev-1`）。div 内アニメも同じオンデマンド取得経路を共有する

### 検証

- eraWire `r3c_anim_gate` の div 用例 PASS：実 `<div><img anim></div>` の child span が `anim{count,delays}` を持ち、疑似 rev 取得フレームがソースフレームと画素一致。Godot FE のオフライン検査で div 子の取得／ヒット／位相が独立
- バージョン署名：`Skiav16.6.11` -> `Skiav16.6.12`

***

## [16.6.11] — EWP アニメーションフレームのエクスポート（R-3c：ANIME 多フレーム／動画 webp）

### 追加

- **span `anim{count,delays}`**（cap `sprite.export`）：アニメスプライトのフレーム表。`SpriteAnime`（ANIME CSV）と `SpriteAnimated`（動画ファイルの多フレーム）を同一口径で扱う。旧 FE はこのキーを無視
- **`sprite.req` の負 rev＝アニメフレーム疑似キー**（`frame = -rev-1`）：そのフレームを既存の LRU／rev／失敗セマンティクス（96 件 / 32 MiB）に載せてオンデマンド取得。成功時は `sprite.data{…,"frame":k}` と `rev` に疑似キーを返し、失敗時は `sprite.data.fail`
- `SpriteAnime` / `SpriteAnimated` に `FrameCount`・`GetDelays()`・フレーム指定描画を追加

### 検証

- eraWire `r3c_anim_gate` **PASS（両型）**：動画 webp（159 フレーム×270×270）のフレーム 0/79/158、ANIME CSV（121 フレーム×500×500×42 ms）のフレーム 0/60/120 が、いずれもソースと画素一致。FE のオフライン描画テストも PASS
- 訂正：以前の「l13 webp は静的先頭フレームになる」という観察は**成立しない**——その時使ったのは本機能を含まない 16.6.10 ビルドだった
- バージョン署名：`Skiav16.6.10` -> `Skiav16.6.11`

***

## [16.6.10] — EWP `sys.scroll`（プログラム制御スクロール）とスナップショットのスクロール位置

### 追加

- FE→VM `sys.scroll{value|delta}`：マウスホイールと同じ状態経路（`ScrollValue → NotifyUserScrolled → RefreshStrings(true)`）、`[0, ScrollMaximum]` に clamp
- `sys.state` / `snapshot.full` に任意 `scroll{value,max,visible,top}`（`visible=floor(RenderHeight/LineHeight)`、`top=可視窓の先頭行`）を追加。旧 FE は無視

### 検証

- eraWire `r3b2_visible_gate` PASS：clock 行 780/842 → 792（top 741）、GUI⇄FE 各辺差 0/0/0/0；title 回帰なし
- バージョン署名：`Skiav16.6.9` -> `Skiav16.6.10`

***

## [16.6.9] — ボタン矩形の導出/自己検査を表示リストの真の底へ（rect 被覆の根因）

### 修正

- `GetSelectableButtonRects`/`HitTestButtonAt` の底行を `ScrollValue-1`（`ScrollMaximum` が 41–50 行古い）から `displayLineList.Count-1` へ。最新行の rect が画面外に落ちない
- `sys.state.rectDiag`（失敗理由の分布）と `renderInvalid` 起動競合ガード（退化 rect を出さずクリーンに降格）

### 検証

- 実機：メインメニュー 54/54、セーブ 39/46、メニュー画面 rect 実クリック PASS；`rect_gate` R1–R7 不変
- バージョン署名：`Skiav16.6.8` -> `Skiav16.6.9`

***

## [16.6.8] — 行内 `div.children` と複数 div テキスト直列化の修正

### 追加

- `div.children` の有界送出（text/img/shape/div；座標は内容框基準；1 div ≤512 子 span、入れ子≤1、超過は `truncated`）；行内 `rt/rev` を再利用；`sys.state` に `spansChildNodes`/`spansChildTruncated`

### 修正

- 兄弟 div が複数あるとき wire `text` が最後の div だけになる直列化不具合（`ConsoleButtonString.ToString` をローカル builder 化）
- `ConsoleDivPart` に読み取り専用ビューを追加（spans 直列化用）

### 検証

- 実 eratw `bodyGraph_*`：1 行 11 div／37 子 span／5 実行時 rt；GUI⇄FE 5 図各辺差 0
- バージョン署名：`Skiav16.6.7` -> `Skiav16.6.8`

***

## [16.6.7] — 行内実行時ピクセル W0 収口（cm は明示失敗／スナップショット再署名 rev）

### 修正

- `CaptureInline` が実際の `ColorMatrix` を受け取る：cm 付きでも rev を割り当て、要求は `not_exportable/color_matrix`（未フィルタの成功画像を返さない）
- `snapshot.full` は保持中の rt 行の spans を再構築し、再キャプチャして新しい rev を発行。旧 rev は不変、容量外は明示 `expired`

### 検証

- G1/G2/G3（`r3b2_inline_gate`／`r3b2_integration_gate`）＋ live `rerun-w0` PASS
- バージョン位 `Skiav16.6.7`

***

## [16.6.6] — `legacy.spans`（行内ノード/スタイルの直列化）

### 追加

- `legacy.line` / `snapshot.full.lines[]` に任意 `spans`（cap `legacy.spans` でゲート）：コードポイント偏移；text/img/shape/div/unsupported；解析色/x/advance/draw；`text`/`AltText` は不変
- `sys.state` に `spansEnabled/spansEmitted/spansSkipped`

### 検証

- `r3b_spans_gate`／`r3b1_fe_gate`（実イベント流含む）PASS；n2 テキスト hash 不変
- バージョン署名：`Skiav16.6.5` -> `Skiav16.6.6`

***

## [16.6.5] — `meta.metrics` に描画原点/ベースライン/既定色を追加

### 追加

- `originX`（テキスト/img/rect のみ。div 背景/枠には加算しない）、`baselineOffset`、`foreColor`/`bgColor`；旧 FE は無視、`hello.proto` は据え置き

### 検証

- `text_pixel_gate`／`fdiv_gate`／V8 全回帰 PASS
- バージョン署名：`Skiav16.6.4` -> `Skiav16.6.5`

***

## [16.6.4] — `HTML_PRINT_ISLAND` の div 描画修正

### 修正

- island 行だけ `DrawDivInline` を許可（通常行は escapedParts のまま＝二重描画防止）；三面（デスクトップ GUI／デスクトップ pixel／headless pixel）で bbox 各辺差 0

### 検証

- `island_probe` 三面 bbox 各辺差 0；C2-island カード収口
- バージョン位 `Skiav16.6.4`

***

## [16.6.3] — div の `align` を直列化（フロントエンドの盒内整列用）

### 変更

- `ConsoleDivPart` の開始タグは、先頭子行が左寄せ以外のとき `align='center'|'right'` を付与（左寄せは省略＝大半の行テキストは不変）。`legacy.line` はプレーンテキスト直列化で `<p align>` が落ちていたため、フロントエンドが div 内テキストの整列を復元できなかった
- 属性の追加のみ。描画/レイアウトは不変。旧フロントエンドは未知属性を無視

### 検証

- `dotnet build` 0 error；eraWire `fdiv_gate` U/R/L/G PASS（n2/r1/c3 回帰含む）；V8-A/V8-B 再実行は eraWire E4 カード §12 参照
- バージョン署名：`Skiav16.6.2` → `Skiav16.6.3`

***

## [16.6.2] — レイヤー描画の座標基準を統一（+2px ずれ修正）

### 変更

- `ImageLayer` の描画 Y は `graph.LocalClipBounds`（デスクトップ SKControl 実測 1802×923）を使っており、文字/CBG の `window.RenderWidth/RenderHeight`（1782×921）と基準が異なっていた ⇒ レイヤー全体が +2px ずれていた。`window.RenderWidth/RenderHeight` に統一し、`sprite.set` の `y+renderH-h` と実描画を一致
- 影響は GUI/pixel のレイヤー描画位置（-2px）のみ。headless では両者同値で挙動不変

### 検証

- eraWire E4：V8-A/V8-B mask 100%、shift [0,0]、maxDiff ≤1；`r2_gate`（live/realPixel 含む）/`c3`/`r1`/`fdiv`/`n2` 回帰 PASS
- バージョン署名：`Skiav16.6.1` → `Skiav16.6.2`

***

## [16.6.1] — legacy.line で div 色の alpha を保持（半透明 div の合成忠実化）

### 変更

- `ConsoleDivPart` の `color` / `bcolor` タグを ARGB 直列化へ：不透明は従来通り 6 桁 `#RRGGBB`、半透明は 8 桁 `#AARRGGBB` を出力（`HtmlManager.GetColorToStringArgb` と `Utils.AddColorParamArgb` / `AddColorParam4Argb` を追加）。`GetColorToString` は不変（フォント色・図形・クリップボードは従来通り）
- 影響は div タグの本文のみ。GUI/pixel の描画経路は不変。既定 Flan の `0x807B0000` が `legacy.line` で `#7B0000` に落ちていた問題を修正

### 検証

- `dotnet build` 0 error、`n2` テキスト hash は同一、`fdiv_gate` U/R/L PASS、E4-A 回帰 PASS
- バージョン署名：`Skiav16.6.0` → `Skiav16.6.1`

***

## [16.6.0] — EWP v0.3 確定（実行時スナップショット書き出し）＋モーダル競合の恒久対処

### Added

- **EWP v0.3（凍結）実行時スプライトスナップショット**：`sprite.req` / `sprite.data` / `sprite.data.fail`、`sprite.set.rev`、`snapshot.full.sprites[].rev`。`SETIMAGELAYER` 時に不変スナップショットを凍結（LRU 96 件/32 MiB、PNG 符号化、`not_found`/`expired`/`not_exportable`/`too_large`/`bad_request`）。FE が `sprite.export` cap を宣言しない場合は `sprite.req` を無視（`requestsIgnored` に計上）
- **`sys.title`**：タイトルへ戻る（画面全消去＋スナップショットキャッシュ消去、`result{ok:true,detail:"title"}`）
- **`ModalTimerGuard`**：モーダル表示を一元管理するガード（`PauseTimer`/`ResumeTimer` を内包）

### Changed

- **`hello.proto` を `EWP/0.3` に**：コマンド面は v0.2 と同形（増分は `sprite.export` のみ）。`0.x`（x≥2）の未知 proto は v0.2 のコマンド面として扱う
- **モーダル表示中は制限時間付き入力のタイムアウトを延期**：モーダルが開いている間はストップウォッチを再起動し、閉じた後に満了まで再計測（`DisplayTime` のカウントダウンは満了値で凍結）。Headless/EWP/CliDebug では無効（挙動不変）

### Fixed

- **既定フォント生成失敗で起動直後にエラーになる問題**：`Config.DefaultFont` が null になり `StringMeasure.GetDisplayLength` で NRE（`Process.Initialize → setStBar`）。失敗時は一度だけログを出し `CreateEmergencyFont` で代替。計測側も null ガード（0 を返すと `getStBar` が無限ループするため >0 を返す）

### Changed

- **バージョン署名**：`Skiav16.5.1` → `Skiav16.6.0`

***

## [16.5.1] — モーダルダイアログ中表示は入力タイムアウトを停止

### Fixed

- **モーダルダイアログ表示中に `TINPUT` 系のタイムアウトが裏で発火しなくなった**：以前はタイトル画面の「ログをクリップボードにコピー」等のモーダル表示中も 20 秒無入力 DEMO タイマーが進行し、UI スレッド上でキャンセル不可の再生（両ウィンドウ操作不能、約 3 分 37 秒）を引き起こしていた。現在はメインウィンドウの全モーダル箇所で表示前にタイマーを一時停止し、閉じ後に再計測で再開。キャンセル／検証エラーパスも同様に対象。

### Changed

- **バージョン署名**：`Skiav16.5` → `Skiav16.5.1`

***

## [16.5.0] — EWP v0.1 確定：MessagePack を既定エンコードに

### Changed

- **`--ewp` の既定エンコードを MessagePack に変更**（EWP v0.1 正本）：4 バイトビッグエンディアン長さ前置フレーム。`--ewp-json` で JSON-Lines（デバッグ／パケット観察向け、依存ゼロのダムフロントエンド用）に切替。`--ewp-msgpack` は同義パラメータとして維持。`hello` は `proto:"EWP/0.1"` を報告。フロントエンド eraWire-godot も既定 MessagePack に同期（`--json` で任意切替）。
- **バージョン署名**：`Skiav16.4` → `Skiav16.5`

***

## [16.4.0] — チャンネル意味ストリーム（UI_CHANNEL マクロ境界）

### Added

- **`UI_CHANNEL_BEGIN/END/CLEAR` チャンネル境界フック**：スクリプト側三マクロ（ゲーム側 `UI_CHANNEL.ERB`、フック非搭載エンジンでは空展開）が `--ewp` 時に `channel.create/begin/commit/clear` イベントを発行（チャンネル id・kind・単調 rev）。`snapshot.full` に `channels[]`、`state` に `channels`/`channelMismatch` を追加。EWP モード外ではゼロオーバーヘッド。

### Changed

- **バージョン署名**：`Skiav16.3` → `Skiav16.4`

***

## [16.3.0] — ピクセルストリームと MessagePack エンコード

### Added

- **`pixel.frame` ピクセルストリーム**：オフスクリーン Skia 全面描画 → PNG エンコード（専用スレッド）→ イベントストリーム。フロントエンドが `mode.pixel` を要求した時のみ有効。過負荷時はフレームを捨て、スクリプト実行を止めない。`--ewp-json` では base64、MessagePack ではバイナリ。
- **L0.5 デュアルエンコード**：JSON-Lines（改行区切り）と MessagePack（長さ前置フレーム）を併存。サードパーティパッケージ非依存（手書きサブセットコーデック）。
- **フレーム数保存則**：テキストイベントは `frame.commit` にバッチ合成、`pixel.frame` は独立フレーム種別。ダムフロントエンドで「全イベント数 = Σevents」を検証可能。

### Changed

- **バージョン署名**：`Skiav16.2` → `Skiav16.3`

***

## [16.2.0] — EWP イベントストリームホスト（外部フロントエンドプロトコル）

### Added

- **`--ewp` イベントストリームホスト**（stdio または `--ewp-port` TCP）：`hello` 能力交渉、`legacy.line`（行 ID 単調）、`legacy.clear`、`input.request`/`input.submit` 往復（reqId＋世代検証、期限切れ入力は拒否）、`meta.state`、`dialog.request`、`frame.commit`、`snapshot.full`（再接続時再構築）、`sprite.set/clear`、`overlay.island`、`hello.metrics`（グリッド基準 cellW/cellH/lineH/font）。
- **クレジット窓バックプレッシャ**：未 ack フレーム数が上限に達すると送信を停止しつつスクリプトは継続（CliDebug のパイプ逆圧デッドロック経路を置換）。
- **フロントエンドビューポート通知**：`hello.ok.viewport` でウィンドウクライアント領域を直接設定、`CLIENTWIDTH()/CLIENTHEIGHT()` が追従。

### Changed

- **バージョン署名**：`Skiav16.1` → `Skiav16.2`

***
## [16.1.0] — ユーザー定義変数 ALS 別名のドメイン分離

### Fixed

- **異なるユーザー定義変数ドメインで同名別名を使うと「別名は既に定義されています」（Lv1）**：`loadDataTo` が `ERD_NAMES_INDEX` のグローバル別名表へ全ユーザー変数の `.als` を登録していたため、`EI_BASE.als` / `EI_FLAG.als` などが旧名を共有すると後着が重複警告。ユーザー変数は `loadAliasesForUserDefined` の per-variable 辞書で解決されるため、グローバル表への登録をスキップ。eratw-chs 実測 11 件 → 0 件。対象：`ConstantData.cs`

### Changed

- **バージョン署名**：`Skiav16` → `Skiav16.1`
- **Android バージョン**：`0.77.0` → `0.77.1`（versionCode 77）

***

## [16.0.0] — 安定性・フォント描画とプラグイン読み込み

### Fixed

- **共有 `SKFont` の早すぎる解放による use-after-free（ネイティブアクセス違反の根本原因）**：`GraphicsImage.GDispose()` が、`GSETFONT` で渡された `FontFactory.GetFont` のキャッシュに属する共有 `SKFont` インスタンスを `Dispose()` しており、他の保持者が解放済みのネイティブハンドルへアクセスして `0xc0000005` を引き起こしていた。`GDispose()` は参照解除のみに変更、`FontFactory.ClearFont()` も共有 typeface を解放しないよう収拾（GC / SkiaSharp のファイナライザーに委ねる）。対象：`GraphicsImage.cs` / `FontFactory.cs`
- **プライベートフォント（`font/` ディレクトリ、例：game-icons）が Skia・GDI 両経路で命中しない**：`SKTypeface.FromFamilyName` は未インストールのフォント名に対して null でなく既定フォントを返すため、後続のカスタムフォント分岐が死コード化していた。Skia 経路はカスタムフォント優先の照合へ、GDI 経路は `PrivateFontCollection` 内の `FontFamily` 検索へ変更。`<font face='game-icons'>` や `GSETFONT "game-icons"` の経路が復旧。対象：`FontFactory.cs`
- **GDRAWTEXT の BMP 外文字（emoji 等の代理ペア）が豆腐になる**：UTF-16 コード単位の走査を完全な codepoint 単位へ変更し、BMP 文字と代理ペアのフォールバック経路を `GetFallbackTypefaceForCodepoint` へ統一（`GSETFONT` で指定したフォント族の傾向を継承）。対象：`GraphicsImage.cs` / `FontFactory.cs`
- **emoji/記号のフォールバックがカラーフォント（Segoe UI Emoji）に落ちる**：`MatchCharacter` の前にモノクロシンボルフォント（`Segoe UI Symbol`）優先層を追加し、白黒文字として描画可能に。対象：`FontFactory.cs`

### Changed

- **プラグイン読み込みの堅牢化（MR-19 コア変更の還流）**：個別プラグイン DLL の読み込み失敗はエラー出力後に継続（旧：初期化全体が中断）；プラグインディレクトリは `Program.ExeDir` 配下の `Plugins` を優先し、CWD 相対パスへフォールバック（旧：CWD のみ）；`AppDomain.AssemblyResolve` でプラグインの参照アセンブリ名 `Emuera` をコアアセンブリへ転送し、依存 DLL もプラグインディレクトリからフォールバック読み込み（Windows 本体アセンブリ名は元が `Emuera` のため転送はフォールバックとしてのみ機能）。対象：`PluginManager.cs`
- **バージョン署名**：`Skiav15.1` → `Skiav16`（`1824+v24+EMv18+EEv56+Skiav16`）

***

## [15.1.0] — 変数書き込み監視の呼び出しスタック

### Added

- **変数書き込み監視で呼び出しスタック記録を選択可（デバッグウィンドウ）**：変数ウォッチページの制御行をフローレイアウト化（プリント監視ページと同じ方式で、テキストの実幅に応じて配置、ウィンドウが狭い場合は自動折返し）し、「呼び出しスタックを記録」チェックボックスを追加。有効時は各記録の位置フィールドが「関数(ファイル:行番号)」から、内側から外側へ最大 20 フレームのインライン呼び出しスタックに拡張され、プリント監視と同一書式となる（両者の位置・スタック整形は共通ファイルへ抽出）。監視開始時のコンソール表示とログ先頭行に本状態を標記。対象：`CallStackFormatter.cs`（新規）/ `PrintWatch.cs` / `VarWriteWatch.cs` / `DebugDialog.cs` / `DebugDialog.Designer.cs`
- **CLI `watch` コマンドの `stack` パラメータ**：`{"cmd":"watch","action":"start","vars":[…],"stack":true}` はデバッグウィンドウのチェックと同じ効果、結果イベントに `"stack":true|false` を返す。対象：`CliDebugHost.cs`

### Fixed

- CLI で変数書き込み監視を開始するとデバッグウィンドウのチェック状態が残留：`watch start` が静的スイッチへ一切代入していなかったため、GUI で先に「呼び出しスタックを記録」へチェックを付けると意図せずスタック付きで記録される（集計粒度が異なる）。`stack` パラメータで明示的に代入するよう修正し、省略時は `false`
- 変数書き込み監視レポートの行順が不定：「変数別集計」段が `Dictionary` の走査順で出力され、同一データでもレポートの行順が変わり得た。いま書き込み回数降順（同数は変数名 Ordinal）で、プリント監視（15.0.0）と同一規則

### Changed

- 変数書き込み監視の「スクリプト外書き込み」位置標記が `<unknown>` から `<system>` に統一（プリント監視と整形器を共用した必然的な帰結）。バージョンをまたいだログの当該フィールドは混在集計できない
- **バージョン署名**：`Skiav15` → `Skiav15.1`（`1824+v24+EMv18+EEv56+Skiav15.1`）

***

## [15.0.0] — CLI デバッグモード + プリント監視

### Added

- **`--CliDebug` CLI デバッグモード**：stdin/stdout JSON Lines プロトコルにより、AI エージェント等の外部プログラムからインタプリタを駆動してデバッグできる。`-Debug` を暗黙指定。WinForms のメッセージループと描画パイプラインは維持しつつ、ウィンドウは最小化・非表示のみ。stdin スレッドがコマンドを読み取り `MainWindow.Invoke` で UI スレッドへディスパッチし、stdout へ `hello` / `ready` / `out` / `wait` / `state` / `dialog` / `exit` イベントを推送。コマンドは `input` / `click` / `key` / `debug` / `watch`（変数書き込み監視）/ `trace` / `screen` / `buttons` / `quit` 等に加え、`!式` の簡便入力にも対応。モーダルダイアログは CLI モードではすべて stdout イベントに置き換わり、無人実行での停滞を回避。対象：`CliDebugHost.cs`（新規）/ `Program.cs` / `EmueraConsole.cs`
- **プリント監視（デバッグウィンドウ）**：デバッグウィンドウに「プリント監視」タブ（監視開始 / 停止してレポート / 呼び出しスタック記録チェックボックス）を追加。ゲームコンソールへ送られるすべてのテキスト出力とその発生源（関数 + ファイル:行番号）を記録し、明細は `debug\print_trace.log` に出力（10 万件超過後は集計のみ）、タブ内に 300ms 間隔のライブビュー、停止時に位置別集計レポート（回数降順）をコンソールへ出力。最大 20 フレームのインライン呼び出しスタック（内側から外側へ、各層の呼び出し箇所）を任意で付加。通常 PRINT 系・HTML_PRINT / HTML_PRINTC・システム単行出力とエラーボタンをすべて網羅し、デバッグウィンドウ自身の ERB 実行による出力は自動除外。未有効時はプリントごとに静的 bool 判定 1 回のみで動作影響ゼロ。対象：`PrintWatch.cs`（新規）/ `PrintStringBuffer.cs` / `EmueraConsole.Print.cs` / `DebugDialog.cs`

### Fixed

- CLI `screen` が div 画面で空配列を返す問題：物理行単位で下から読み取る方式に変更
- div（HTML `rect` オーバーレイ）の内容・ボタンが読み取り/クリックできない問題：`ConsoleEscapedParts` と同源の経路で収集を補完し、`screen` 結果に `divs` フィールドを追加
- CLI の最初の stdin コマンドが稀に `invalid JSON` になる問題：stdin を明示的 UTF-8 に固定（BOM 自動検出/剥離）

### Changed

- **バージョン署名**：`Skiav14` → `Skiav15`（`1824+v24+EMv18+EEv56+Skiav15`）

***

## [14.0.0] — 変数書き込み監視

### Added

- **変数書き込み監視（デバッグウィンドウ）**：変数ウォッチページに「監視開始 / 監視停止してレポート出力」ボタンを追加。ウォッチリストの変数を対象に、監視期間中の ERB スクリプトによる書き込み（変数・新値・関数・ファイル行番号）を記録する。明細は `debug\var_write.log` に出力（10 万件超過後は集計のみ）、停止時にコンソールへサマリーレポートを出力。単発代入（`=` / `+=` 等）・`VARSET` / `CVARSET`・配列リテラル代入に対応；デバッグウィンドウ自身の書き込み（ロック書き戻し/値セル代入/コンソール手動代入）は自動除外；連想配列・文字列添字は未対応で、監視開始時にスキップ理由を明示。対象：`VarWriteWatch.cs`（新規）/ `VariableTerm.cs` / `VariableEvaluator.cs` / `DebugDialog.cs`

### Changed

- **バージョン署名**：`Skiav13` → `Skiav14`（`1824+v24+EMv18+EEv56+Skiav14`）

***

## [13.0.0] — プリセット変数 ERD 拡張

### Added

- **プリセット変数同名 ERD マージ**：ERB ディレクトリ下のプリセット変数と同名の `.erd` ファイル（例 `ITEM.erd`）で、対応するプリセット変数の名前表を拡張できる。ERD は CSV が空のスロットのみ埋める（CSV 優先）；ITEM は第 3 列の価格を追加サポート（CSV に価格列が出現したら設定済みとみなし、明示的 0 を含めて ERD は上書き不可）。マージは全 CSV ロード後・逆引き辞書構築前に行い、ERD から補完された名前も `GETNUM` / `ITEMNAME:n` で利用可能。対象：`ConstantData.cs`
- **`EXIST_IN_CSV` / `EXIST_IN_ERD` 式中関数**：`EXIST_IN_CSV("ITEM", 6)` で指定スロットの名前の有効な由来（マージ後の由来であり「誰が申請したか」ではない）を問い合わせ、CSV 由来なら 1；ERD 版も同様。第 1 引数は文字列の変数名（GETNUMB 形式、リフレクションによる連結列挙が可能）；第 2 引数は整数インデックスのみ受け付け、未対応の変数名・範囲外インデックスは 0 を返す。CSV に押しのけられた ERD 名は実行時に不可視（ロード時警告のみ）、スロットをまたぐ同名 ERD 行は警告してスキップ。対象：`Creator.Method.cs` / `Creator.cs`

### Changed

- **バージョン署名**：`Skiav12.2` → `Skiav13`（`1824+v24+EMv18+EEv56+Skiav13`）

***

## [12.2.0] — RAND 乱数エントリーセーフガード

### Changed

- **RAND の引数不正でポップアップ中断しない**：`RAND:n` の引数 ≤ 0 の場合は `0` を返すようクランプ。`RAND(min,max)` / `RAND(max)`（浮動小数点オーバーロード含む）の引数 `max ≤ min` の場合は下限 `min` を返すようクランプ。従来は CodeEE をスローしてポップアップ表示しスクリプトを終了していたが、プレイヤーにとって操作価値がなくセーブ中のセッションも中断されるため、互換モード RAND（CompatiRandToken）の正規化戦略に合わせた。初回トリガー時にコンソールへエラー色の警告を一度出力し（デバッグモードではデバッグウインドウにも出力）、以降は警告なしでクランプしてループ時のスパムを防止。対象：`VariableToken.cs`（RandToken）/ `Creator.Method.cs`（RandMethod 整数・浮動小数点の両分岐）
- **バージョン署名**：`Skiav12.1` → `Skiav12.2`（`1824+v24+EMv18+EEv56+Skiav12.2`）

***

## [12.1.0] — 多言語エンコーディング互換 + CHKDATA セーブデータバージョン情報

### Added

- **CHKDATA がセーブデータのバージョン情報を返す**：`EraDataResult` に `Version` フィールドを追加。`CHKDATA` の `RESULT:1` にセーブデータ内のバージョン番号を代入（ファイルが存在しない等のエラー時は `0`、バージョン不一致・正常時は実際のバージョン値）。対象：`EraDataStream.cs` / `VariableEvaluator.cs` / `Creator.Method.cs`

### Fixed

- **多言語エンコーディング互換性**：`LangManager` のバイト長計算を「現在の言語エンコーディング → 日文 932 → 現在の言語エンコーディング」の文字単位往復方式に変更。非日本語エンコーディング（例：GBK）下の CJK テキストで `GetStrlenLang`/`GetUFTIndex`/`GetSubStringLang` の長さ・部分文字列が乱れる問題を修正

### Changed

- **バージョン署名**：`Skiav12` → `Skiav12.1`（`1824+v24+EMv18+EEv56+Skiav12.1`）

***

## [12.0.0] — デバッグウインドウ：変数ウォッチの「ロック」と直接代入

### Added

- **変数ウォッチに「ロック」列を追加**：チェックを入れると変数の値を固定し、200msごとに安全なタイミングで自動的に書き戻すため、スクリプトによる値の変更を防げる。式・関数・定数・読み取り専用変数など代入できない対象はロックできない
- **「値」セルから直接代入**：クリックして編集・確定するだけで代入できる（デバッグコンソールと同じ意味）
- ロック状態はセッション内のみ有効（永続化しない）

### Fixed

- **デバッグウインドウのUIレイアウト**：高DPI環境で下部ボタンがパネルに重なる問題、ボタン文字の切れを修正

### Changed

- 変数ウォッチの列構成を「ロック / 対象 / 値」の3列に変更し、デフォルトウィンドウ幅を拡大
- **バージョン署名**：`Skiav11.2` → `Skiav12`（`1824+v24+EMv18+EEv56+Skiav12`）

***

## [11.1.0] — ToolTip 非同期コールバック NRE 防御

### Fixed — OnPaint ToolTip 非同期コールバックのnull参照クラッシュ

- **`context.Post` コールバックのnull参照対策**（`EmueraConsole.cs` OnPaint ToolTip ブロック）：
  - `SynchronizationContext.Current` のnullチェック：`context` が `null` の場合は ToolTip のディスパッチをスキップし、`context.Post` のnull参照クラッシュを回避
  - ウィンドウライフサイクルチェック：コールバック内で `window == null || window.IsDisposed || window.MainPicBox == null || window.MainPicBox.IsDisposed` を確認し、破棄やコントロール再生成の隙間では ToolTip 表示を放棄
  - `Cursor.Current` のnullチェック：マウスがウィンドウ外へ出た後 `Cursor.Current` が `null` になり、`Cursor.Current.Size.Height` で `NullReferenceException` を起こしていた。安全に取得し、欠落時はデフォルト高さ 32px にフォールバック
  - **`Screen.FromPoint` 引数修正**：元コードは `mousePos`（ウィンドウローカル座標）を渡しており、`Screen.FromPoint` は画面絶対座標を要求するため、`absoluteP`（`Cursor.Position`）に変更。マルチディスプレイ・スケーリング環境での ToolTip 座標誤りを修正
- **影響シナリオ**：ToolTip 遅延表示中（`Task.Delay(InitialDelay)`）、プレイヤーがマウスを動かす・ウィンドウを閉じる・描画再構築が起きると高確率でクラッシュ。宴会など多人数同屏シーンでボタンが密集し、再現頻度が高い

### Changed

- **バージョン署名**：`Skiav11` → `Skiav11.1`（`1824+v24+EMv18+EEv56+Skiav11.1`）

***

## [11.0.0] — GC 設定の巻き戻し + メモリ診断ゲート

### Changed — GC 設定の巻き戻し

- **ServerGC → WorkstationGC**：アップストリーム同期（commit `4432ee9d`）で導入された `<ServerGarbageCollection>true</ServerGarbageCollection>` を巻き戻し
  - デスクトップGUI（単一ウィンドウ・単一スレッド対話）に適するのは WorkstationGC：メモリ使用量が低く、OS への早期返還が行われる
  - ノベルゲームは GC の単一停止時間に鈍感で、WorkstationGC は回収が頻繁だが短い

### Added — メモリ診断ツール（ゲート付き）

- **MemoryDiagnostic ツールのゲート化**：新設設定項目 `MemoryDiagnosticEnabled`（デフォルト `false`）。無効時はエンジンが `memory_diagnostic.log` を出力しない
  - 一時診断用途：終了時にメモリスナップショット（プロセスメモリ / GC ヒープ細分 / コンパイル後スクリプト / VariableData / FontFactory キャッシュ / SQLite 接続など）をゲーム主ディレクトリへ書き出す
  - メモリ問題の診断が必要になったら、`emuera.config` に `MEMORYDIAGNOSTICLOG:YES` を追加すれば有効化できる

### Added — 診断セクションの拡張

- **GC ヒープ細分**：`GC.GetGCMemoryInfo()` の HeapSizeBytes / FragmentedBytes / Gen0-2 ヒープサイズ / LOH サイズ
- **スレッド統計**：総スレッド数と Running / Wait 状態の分布
- **FontFactory キャッシュ**：fontDic / fallbackTypefaceCache / fallbackTypefaceCodepointCache / gdiFontDic のエントリ数
- **表示行キャッシュ**：displayLineList の現在行数 / MaxLog

***

## [10.1.0] — 入力マクロスイッチ

### Added

- **DISABLE_INPUT_MACRO 関数**：全入力（textbox + SEQUENCEINPUT）のマクロ解析を無効化する
  - 呼び出し後、入力はそのまま1段として渡され、`(...)` 反復マクロを解析しない
  - `\n` による分割と `\e` MesSkip 処理も行わない
  - 戻り値は常に `0`
  - デスクトップ版は `Emuera/UI/Game/EmueraConsole.cs` に実装、SkiaX Xamarin 版は `Emuera.Xamarin/Platform/GameView/EmueraConsole.cs` に実装
- **ENABLE_INPUT_MACRO 関数**：入力マクロ解析を復元する（デフォルト動作）
  - 本来の PressEnterKey 動作と一致
  - 戻り値は常に `0`

### Changed

- **バージョン署名**：`Skiav10` → `Skiav10.1`（`1824+v24+EMv18+EEv56+Skiav10.1`）

***

## [10.0.0] — SEQUENCEINPUT 関数

### Added

- **SEQUENCEINPUT 関数**：文字列引数を取り、次回の入力待機時にユーザー入力として自動送信する
  - `SEQUENCEINPUT("入力内容")` 呼び出し後、次回 WaitInput 状態に入った時、エンジンは `PressEnterKey` を呼び出してキューの文字列を処理する。テキストボックス入力と Enter キーと同じ動作
  - 文字列中の `\n` は複数セグメントに分割され、各セグメントが個別の ERB WaitInput に送られる
  - 文字列中の `\e` は MesSkip（待機スキップ）として認識される
  - 戻り値は常に `0`
  - `WaitInput` と `WaitInputNoFocus`（NF接尾辞命令）の両方で動作
  - デスクトップ版は `Emuera/UI/Game/EmueraConsole.cs` に実装、SkiaX Xamarin 版は `Emuera.Xamarin/Platform/GameView/EmueraConsole.cs` に実装

***

## [9.1.0] — STRFORMCHECK 関数 + HTML_PRINT font valign 拡張

### Added

- **STRFORMCHECK 関数**：文字列引数を取り、STRFORM として展開可能かチェックする。展開可能なら 1、不可なら 0 を返す
  - 解析失敗（構文エラー）の場合は 0 を返す
  - 実行時評価失敗（存在しない変数など）の場合は 0 を返す
  - STRFORM と同じパーサーを共有し、セマンティクスの一貫性を保証
- **HTML_PRINT `<font>` valign 属性**：`<font>` タグに `valign` 属性（`top`/`middle`/`bottom`）を追加。同一行内で異なるフォントサイズのテキストの垂直位置を揃える
  - `valign='top'`（デフォルト）：テキスト上端揃え、既存の動作と一致
  - `valign='middle'`：テキスト垂直中央揃え
  - `valign='bottom'`：テキスト下端揃え
  - 無効な値は `CanNotInterpretAttribute` エラーをスロー
  - ネストされた `<font>` タグは外側の `valign` 設定を継承
  - デスクトップ版と SkiaX Xamarin 版の実装を同期

***

## [9.0.0] — F11 フルスクリーン比例スケーリング

### Added

- **F11 フルスクリーン比例スケーリング**：F11 押下時、ゲームウィンドウ内容（フォント、画像、区切り線、HTML shape、ImageLayer、CBG 背景画像など全ての可視要素）が設定の幅比例でフルスクリーンにスケーリングされ、高解像度ディスプレイに対応
  - 中核メカニズム：`SKCanvas` 描画入口で `canvas.Scale()` 変換を一度適用、以降の全描画操作が自動的に比例拡大
  - `Config.FontSize`、`Config.WindowX`、`Config.DrawableWidth` を変更しない——エンジンは引き続き論理サイズでレイアウト
  - 表示行を再配置しない——HTML ラウンドトリップバグを回避
  - マウス座標は自動的に論理座標に変換
  - 入力ボックス（WinForms RichTextBox）はフォントと高さを個別にスケーリング
  - マルチモニター対応（`Screen.FromControl` で現在の画面を取得）
  - `RenderWidth`/`RenderHeight` プロパティを導入し論理レンダリングサイズを表現、`EmueraConsole.OnPaint` 及び関連メソッドは `MainPicBox.Width`/`Height` の代わりにこのプロパティを使用
  - Android 端への影響ゼロ（デスクトップの `MainWindow.cs` と `EmueraConsole.cs` をコンパイルしない）

***

## [8.2.0] — デバッグウィンドウのカスタム関数評価修正

### エンジン層修正

- **デバッグウィンドウでカスタム式関数が正しい値を返さない（WaitInput状態）**：`console.IsRunning`がWaitInput時に`False`を返し、`runScriptProc`が関数本体を実行せずに即時終了する問題を修正
  - `GetValue`に`forceRunning`フラグを追加：デバッグ評価時に`console.IsRunning`チェックをバイパス
  - `MethodReturnValue`の残留値をクリア：前の`#FUNCTIONS`関数の戻り値が残り、無関係なHTML文字列が返される問題を修正
  - `NullReferenceException`修正：`ReturnF`後`currentLine`がnullになり`ShiftNextLine`でクラッシュする問題を修正
  - プライベート変数状態リーク修正：`GetValue`失敗パスで`ScopeOut`が呼ばれない問題を修正
  - `currentLine`残留修正：`GetValue`成功パスで`currentLine`を復元するよう修正
  - 状態破損防止：`updateVarWatch`の例外時に`loadPrevState`が呼ばれない問題を修正（try-finally）

***

## [8.1.0] — Float型エラーメッセージ修正 + CanReturnFloat 動的戻り値型

### エンジン層修正

- **Float型エラーメッセージの「文字列型」誤報**：元エンジンはInteger/String二分法のエラーメッセージを使用、Float型が「文字列型」または「整数型」と誤報
  - `#FUNCTION`関数がFloatを返す時`ReturnfStrInIntFunc`（「文字列型が指定されました」）→ Float→`ReturnfFloatInIntFunc` / String→`ReturnfStrInIntFunc`に区別
  - `#FUNCTIONS`関数がFloatを返す時同理 → `ReturnfFloatInStrFunc`を追加
  - 関数引数 Float→Integer 変換時`CanNotConvertStrToInt`（「文字列型から変換できません」）→ `CanNotConvertFloatToInt`
  - 関数引数型不一致時の`String? Str : Int`二分判断 → 三分：`String? Str : Float? Float : Int`（2箇所）
  - Ref引数型不一致時にFloat分岐欠落 → `Float? FloatVar : Var`と`Float? FloatArray : Array`を追加
  - Float変数にString代入時`SetIntToStr`（「非整数型に整数を代入」）→ `SetStrToFloat`（「浮動小数点型に文字列を代入」）
  - Integer変数にFloat代入時`SetIntToStr` → Float→`SetFloatToInt` / String→`SetStrToInt`に区別

### エンジン層変更

- **CanReturnFloat 動的戻り値型メカニズム**：POWER/SQRT/ABS等の関数が引数型に応じてIntegerまたはFloatを動的に返す
  - コンパイル時`GetEraType()`は引数にFloat型があるかをチェックして戻り値型を決定
  - 実行時`GetReturnValue()`は`HasFloatArg`で実際の戻り値を分派
  - `FunctionMethod.CanReturnFloat`プロパティで動的戻り値関数をマーク
  - `FunctionMethodTerm.GetEraType()`が基底クラスメソッドをオーバーライド
  - 対象関数：POWER, ABS, SQRT, CBRT, LOG, EXP, SIGN, LIMIT, MAX, MIN, SIN, COS, TAN, ASIN, ACOS, ATAN, FLOOR, CEIL, ROUND
- **バージョン署名**：`Skiav8` → `Skiav8.1`（`1824+v24+EMv18+EEv56+Skiav8.1`）

***

## [8.0.0] — ERDシステム ALS別名対応

### エンジン層追加

- **ユーザー定義変数 ALS別名対応**：`#DIM`で宣言されたユーザー変数が`.als`ファイルで列挙別名を定義可能に
  - 従来：システム変数（ABL/TALENT/CFLAG等）のCSVファイルのみ`.als`別名ファイルに対応
  - 現在：ユーザー定義変数（例：`BUFF`）のCSVファイルにも対応する`.als`ファイルを配置可能
  - 使用法：`CSV/BUFF.csv`の横に`CSV/BUFF.als`を配置、書式はシステム変数のALSファイルと同じ（`index,別名`）
  - 例：`BUFF.als`で`1,气力`と定義すると`BUFF:2:气力`は`BUFF:2:1`と等価
  - 多次元変数対応：2D/3D変数のALSファイル命名はERDと同一（例：`BUFF@1.als`、`BUFF@2.als`）
  - 別名はCSV内の同名定義を上書きしない（CSV優先）
  - 新規`loadAliasesForUserDefined()`メソッド、別名を`erdNameToIntDics`辞書に注入
  - 3プラットフォーム同期：LazyLoading Desktop + SkiaX Desktop + SkiaX Xamarin

***

## [7.3.2] — Xamarin HtmlManager カラーセンチネル同期

### エンジン層修正

- **Xamarin HtmlManager カラーセンチネル未同期**：Xamarin側に独立した `HtmlManager.cs` コピーがあり、v7.3.1のカラーセンチネル修正が同期されていなかった
  - 症状：`color`属性なしの`<div>`がAndroid側で純白背景で表示（`Color.FromArgb(-1)` = `0xFFFFFFFF`）
  - 修正：Xamarin `HtmlManager.cs` の全カラーセンチネルを`-1`から`int.MinValue`に変更、ガードを`>= 0`/`< 0`から`!= int.MinValue`/`== int.MinValue`に変更
  - `stringToColorInt32`同期修正：RGBモードは自動的に`0xFF`アルファを補完、ARGBモードは`ToInt64`でオーバーフロー防止

***

## [7.3.1] — カラーセンチネル修正 + SETIMAGELAYERL GetLineNo 修正 + ボーダーデフォルト色

### エンジン層修正

- **カラーセンチネル `-1` と `0xFFFFFFFF` の競合**：`stringToColorInt32("#FFFFFF")` が `0xFFFFFFFF`（符号付き int = -1）を返し、ガードで「色未設定」と誤判定
  - 全カラーセンチネルを `-1` から `int.MinValue` に変更
  - `ConsoleDivPart` で `color != int.MinValue` に変更
  - 3プラットフォーム同期修正：LazyLoading Desktop + SkiaX Desktop + SkiaX Xamarin
- **SETIMAGELAYERL 行アンカーエラー**：`LineCount`（論理行番号）ではなく `GetLineNo`（表示行インデックス）を使用すべきところで誤使用、Y座標オフセット発生
  - 修正：`exm.Console.GetLineNo` に変更
- **HTML div ボーダー bcolor 省略時描画されない**：WinForms 原版は `colors == null` 時 `Config.ForeColor` を使用
  - 修正：`box.border != null && box.color == null` 時、`borderColors` のデフォルトを `Config.ForeColor` に
- **`stringToColorInt32` ARGB 分岐 `ToInt32` オーバーフロー**：9桁以上の16進数が int32 をオーバーフロー
  - 修正：≤6 は `ToInt32`（RGB）、>6 は `ToInt64`（ARGB）を使用

### ドキュメント更新

- SETIMAGELAYERL アンカー意味を「現在行（LINECOUNT）」から「現在表示行（GetLineNo）」に修正
- HTML構文ドキュメントにARGBカラーフォーマット（`#AARRGGBB`）を追加
- HTML構文ドキュメントに `bcolor` 省略時のデフォルトテキスト色を追記

***

## [7.3.0] — SETIMAGELAYERL 行相対位置決め（xpos/ypos）+ ARGB_TO_HTML_COLOR ユーティリティ関数

### エンジン層変更

- **SETIMAGELAYERL パラメータ再設計**：API を `SETIMAGELAYERL spriteName, depth, xpos, ypos, width, height, opacity, CM_ARRAY` に簡素化
  - `lineNo` パラメータを削除、常に現在の行（LINECOUNT）にアンカー、HTML `<img>` と同じパラメータ規約
  - `xpos`：行位置からのXオフセット（HTML `<img>` の `xpos` 属性と同じ意味、`ShapePositionShift` を自動含む）
  - `ypos`：行上端からのYオフセット（HTML `<img>` の `ypos` 属性と同じ意味）
  - `xpos=0, ypos=0` の場合、同じ行の `<img>` と全く同じ位置にレンダリング
  - SETIMAGELAYER と SETIMAGELAYERL の位置決めモデルを明確に区別：絶対座標 vs 行相対オフセット

***

## [7.2.0] — レンダリングパイプライン統合depth + SETIMAGELAYER マルチスプライト + SETIMAGELAYERL + ARGB 透明度 + div height auto

### エンジン層修正

- **レンダリングパイプライン統合depth**：SETIMAGELAYER、CBG、escapedParts（div含む）が同じdepthソートシステムを共有
  - divが常にImageLayerの上に表示される問題を修正——従来ImageLayerはStep 3で一括描画、divはStep 4で描画され、2つの独立したdepthシステムが存在
  - `ImageLayerManager` に `DrawLayersAtDepth(canvas, viewportW, viewportH, scrollY, int? depth)` と `GetDepths()` メソッドを追加
  - `EmueraConsole.OnPaint` は3つのdepthソース（edepth + cbgList.zdepth + idepths）を統合降順リストにマージし、各depthでImageLayer→CBG/div/テキストの順に描画
- **SETIMAGELAYER マルチスプライト対応**：`ImageLayerManager._layers` を `Dictionary<long, ImageLayer>` から `List<ImageLayer>` に変更。同じ depth のスプライトは追加順にレンダリングされ、上書きされなくなりました
- **SETIMAGELAYERL 新規命令**：自動 `followScroll=1` + 自動 `GETLINEY` Y座標変換。y パラメータは行番号（LINECOUNT）で、HTML img と同じ位置にレンダリング
- **SETIMAGELAYER 空パラメータ対応**：第3～9パラメータが空の場合にデフォルト値を使用。spriteName/depth のみ必須
- **HTML div color ARGB 対応**：`stringToColorInt32` が ARGB 透明度をサポート。6桁以下は RGB（Alpha=255）、6桁超は ARGB として解析。`ConsoleDivPart` は Alpha=255 を強制しなくなりました
- **HTML div height auto**：`<div>` の `height` 属性を省略可能に変更。省略時は内容行数 × 行高 + padding/border から自動計算

***

## [6.3.1] — SETIMAGELAYER マルチスプライト対応 + SETIMAGELAYERL + ARGB 透明度 + div height auto

### エンジン層修正

- **SETIMAGELAYER マルチスプライト対応**：`ImageLayerManager._layers` を `Dictionary<long, ImageLayer>` から `List<ImageLayer>` に変更。同じ depth のスプライトは追加順にレンダリングされ、上書きされなくなりました
- **SETIMAGELAYERL 新規命令**：自動 `followScroll=1` + 自動 `GETLINEY` Y座標変換。y パラメータは行番号（LINECOUNT）で、HTML img と同じ位置にレンダリング
- **SETIMAGELAYER 空パラメータ対応**：第3～9パラメータが空の場合にデフォルト値を使用。spriteName/depth のみ必須
- **HTML div color ARGB 対応**：`stringToColorInt32` が ARGB 透明度をサポート。6桁以下は RGB（Alpha=255）、6桁超は ARGB として解析。`ConsoleDivPart` は Alpha=255 を強制しなくなりました
- **HTML div height auto**：`<div>` の `height` 属性を省略可能に変更。省略時は内容行数 × 行高 + padding/border から自動計算

***

## [7.0.0] — GETLINEY 式中関数

### Added

- **GETLINEY 式中関数** — 指定行番号の物理Y座標（左下原点、SETIMAGELAYERと同じ座標系）を返す
  - `GETLINEY(lineNo)` は `lineNo` 行の物理Y座標を返す
  - SETIMAGELAYERレイヤーとHTMLテキストフローの配置合わせに使用
  - 内部で `EmueraConsole.GetLinePointY(int lineNo)` メソッドを再利用
  - 負数引数は `CodeEE` をスロー

***

## [6.2.0] — GETDISPLAYLINE 負数逆順インデックス

### Added

- **GETDISPLAYLINE 負数引数サポート** — 負数引数で下から逆順インデックス
  - `GETDISPLAYLINE(-1)` は最後の行、`GETDISPLAYLINE(-2)` は下から2番目の行を返す
  - 従来の正数インデックスの動作は変更なし（0=最初の行）
  - `GETDISPLAYLINE(LINECOUNT - 1)` の意味的不整合を解決：`LINECOUNT` は論理行数、`GETDISPLAYLINE` は表示行インデックスであり、両者は整合しない；負数インデックスは表示行レベルで直接操作し、不整合を回避
  - `long.MinValue` および大きな負数の `long→int` キャストオーバーフロー問題を修正

***

## [6.1.0] — IsFunctionMethod 境界チェック + FindContextByLabel スナップショット列挙

### Fixed — A類クロスプラットフォームバグ修正（デュアルプラットフォーム受益）

- **Process.State.cs** — `IsFunctionMethod` プロパティ `ArgumentOutOfRangeException`
  - `functionList[currentMin]` が `functionList` の部分クリア後にインデックス越境
  - 修正：`if (currentMin >= functionList.Count) return false;` 境界チェックを追加
  - トリガー場面：例外パス（BEFORE_ERROR/BEFORE_THROW 処理）で `RollbackToState()` が `functionList` を変更するが `currentMin` を同期しない

- **Process.State.cs** — `FindContextByLabel` メソッド `InvalidOperationException`
  - `foreach (var ctx in stack)` で `_contextStack` を列挙中にスタックが `ClearFunctionList()` 等の操作で変更される
  - 修正：スナップショット列挙 `foreach (var ctx in stack.ToArray())` に変更
  - トリガー場面：LOCAL/ARG 変数の subID アクセス時、`Return()` 例外が BEFORE_ERROR をトリガー → `ClearFunctionList()` が `_contextStack` を変更

## [6.0.0] — デバッグウィンドウ修正：LOCAL@FUNCNAME + コールスタック保持 + ウォッチ安定性

### Fixed

- **LOCAL@FUNCNAME 検出無効** — `GetArrayLocal()` が `subID` を無視し、常に `CurrentContext` の配列を返す。現在 `subID` に基づいてコンテキストスタックで一致する `ExecutionContext` を検索
- **エラー/THROW 後デバッグウィンドウのコールスタックがクリアされる** — `handleException` 後に `ClearFunctionList()` を呼び出さず、デバッグウィンドウで確認できるようコールスタックを保持。BEFORE_ERROR/BEFORE_THROW 内部用に `ClearFunctionListPreserveTrace()` を新規追加
- **デバッグウィンドウで LOCAL 変数を含む式のウォッチがエラー** — `saveCurrentState` が state をクローンした後 `CurrentContext` が null、LOCAL 変数が FallbackArray にフォールバックして空配列を返す。現在 `Clone()` は元の `_contextStack` への参照を保持、`CurrentContext` は自身のスタックが空の時に自動フォールバック
- **デバッグウィンドウの式関数評価後 currentLine 残留** — `Process.GetValue` の finally ブロックが成功パスで `PopContext()` するが `currentLine` を復元しない。現在 `CaptureCallState` が `currentLine` も同時に保存、成功/失敗パス共に復元
- **デバッグウィンドウで1つのウォッチがエラーになると他のウォッチも全て失敗** — 上記 currentLine 残留により後続ウォッチが誤った関数コンテキストでプライベート変数を解析。currentLine 復元修正後エラー伝播チェーンが断絶

### Changed

- `DisableBeforeErrorThrow` 設定項目は不要になった（エラー後コールスタックはデフォルトで保持）、ただし後方互換のため維持
- `ProcessState.ContextStackCount` プロパティを新規追加

***

## [5.2.0] — DisableBeforeErrorThrow 設定項目：デバッグ関数スタック保持

### Added

- **DisableBeforeErrorThrow 設定項目** — 新規設定オプション、有効化すると BEFORE_ERROR/BEFORE_THROW イベント関数をスキップし、直接例外をスロー。これら2つのイベントが例外処理時に関数スタックをクリアする問題を解決し、デバッグウィンドウが例外発生時にコールスタックとローカル変数を正しく表示できるようにする。後方互換のためデフォルトはオフ。

### Fixed

- デバッグウィンドウで THROW やエラー発生時に関数パラメータをウォッチできない問題（DisableBeforeErrorThrow の有効化が必要）

### Xamarin 移植注意

- Xamarin 側 `ConfigData.SetDefault()` に対応 ConfigItem を同期的に追加（v0.60.2 PluginAvailableWarn NRE 修正を参照）

***

## [5.1.0] — EEv56 上流同期：PluginAvailableWarn + TOOLTIP フォールバック

### Changed — 上流同期（emuera.em EEv56）

- **PluginAvailableWarn 設定項目**（ee commit `0abdff8`）
  - `pluginsAware.txt`による安全チェック機構を廃止（元機構：ファイルが存在しない場合 throw ExeEE で実行を阻止）
  - `ConfigCode.PluginAvailableWarn`設定項目を追加（デフォルト true）、Plugins ディレクトリに DLL がある場合に警告を表示
  - `GlobalStatic.ExistPlugin`フラグを追加、`PluginManager.LoadPlugins()`で DLL 存在に基づいて設定
  - `Lang.PluginAvailable`翻訳文字列を追加
  - 警告内容：「注意：外部プラグイン機能が有効になっています。この機能で生じた不具合等はEmueraのサポート対象外となります」
  - WinForms ConfigDialog に checkBox36 UI コントロールを追加（WinForms のみ、SkiaX は ConfigDialog を使用しない）

- **TOOLTIP デフォルト設定フォールバック**（ee commit `07e58ac`）
  - ToolTip の3項目設定がすべてデフォルト値（OwnerDraw=false, InitialDelay=0, tooltip_duration=0）の場合、非同期`Task.Run`の代わりに同期`SetToolTip()`を使用
  - デフォルト設定での TOOLTIP 表示遅延問題を修正（非同期パスの InitialDelay 待機 + SynchronizationContext ディスパッチオーバーヘッド）
  - Desktop 版のみに影響（WinForms + SkiaX Desktop）、Xamarin 版の TOOLTIP 実装は異なるため修正不要

- **バージョン番号更新**（ee commit `26a35dc`）
  - EEv55 → EEv56
  - Skia バージョン番号 v5 → v5.1

### Fixed

- **TINPUT タイマー動作中に設定ウィンドウが操作不能** — `ShowConfigDialog()` がモーダル `ShowDialog()` を使用するが、TINPUTNF の `System.Timers.Timer` が動作し続け、タイムアウト後に `RunEmueraProgram` がメインスレッドを占有して設定ウィンドウが応答しなくなる
  - `EmueraConsole.cs`：`PauseTimer()` / `ResumeTimer()` メソッドを追加、genericTimer の一時停止/再開とタイマー起点のリセット
  - `MainWindow.cs`：`ShowConfigDialog()` でダイアログを開く前にタイマーを一時停止、閉じた後に再開

- **システムページ checkBoxUseLazyLoading の説明テキスト欠落** — コントロールが Designer で作成されているが Text が未設定、ConfigCode に未バインド
  - `ConfigDialog.cs`：`checkBoxUseLazyLoading.Text` を追加（`Lang.UI.ConfigDialog.System.UseLazyLoading`）
  - `ConfigDialog.cs`：SetConfig で `ConfigCode.UseLazyLoading` をバインド、SaveConfig で値を保存

- **PluginAvailableWarn 英語説明のスペルミス** — `"If available pllugins, Show warning"` → `"Plugin available warning"`
  - `ConfigData.cs`：スペル修正（`pllugins` → `plugins`）、他の項目とスタイルを統一する名詞句に変更

- **Program.cs bgm.close コメント復元** — ee はコメントアウトされた`bgm.close()` / `sound[].close()`を復元したが、本リポジトリは A クラス修正で既にコメント解除済み、追加操作不要

***

## [5.0.0] — T プレフィックス NF サフィックス命令 + フリースクロール + HOVER_PAUSE

### Added

- **NF サフィックス命令**：`TINPUTNF`, `TINPUTSNF`, `TONEINPUTNF`, `TONEINPUTSNF`
  - TINPUT/TINPUTS/TONEINPUT/TONEINPUTS と同じパラメータと戻り値だが、下への強制スクロールを行わない
  - NF = NoFocus、`ConsoleState.WaitInputNoFocus` 状態に入り、`ApplyTextBoxChanges()` を呼び出さない
  - T プレフィックス命令のみ NF 変体を提供（INPUT/INPUTS は完全ブロッキングで NF は無意味）
  - `TINPUTSNF` で AWAIT+GETKEYTRIGGERED ポーリングハックを代替

- **ConsoleState.WaitInputNoFocus = 22**：`WaitInput` との唯一の違いは `ApplyTextBoxChanges()` を呼び出さないこと
- **InputRequest.NoFocus**：ブールフラグ、T プレフィックス NF 変体は `noFocus` コンストラクタ引数で設定
- **EmueraConsole.WaitInputNoFocus()**：`WaitInputNoFocus` 状態を設定
- **EmueraConsole.IsWaitInputState**：28箇所の `state == ConsoleState.WaitInput` 判定を置き換え

### Fixed

- **NF スクロール機構**：`nfUserScrolledBack` フラグでユーザーの上方スクロール意図を記録；`nfScrollOffsetFromBottom` でオフセットを保存；`WaitInput` 入口で強制最下部スクロール；NF 上方スクロール時の `RefreshStrings` 中間レンダリングをスキップ
- **HOVER_PAUSE ホバー一時停止**：マウスがボタンにホバーした時にアニメーションを一時停止、離れた時に再開。4つのマップ関数に統一適用

***

## [4.3.1] — GETKEY デカップリング：Latch リーク修正

### Fixed — AWAIT ループ初回反復の虚偽マウスクリック

- **EmueraConsole.cs** — `Await()` メソッドが `DoEvents()` の前に `WinInput.ClearLatches()` を呼び出す
  - 根因：INPUTS/TINPUTS モードで `MouseDown` イベントが `_keyLatch[1]=1` を設定するが、組み込み入力システムは `GETKEYTRIGGERED` を呼び出して latch を消費しない
  - INPUTS から AWAIT ループに切り替えると、残留 latch が `GETKEYTRIGGERED(1)` に消費され、虚偽クリックが発生
  - 現象：qol_MAP マップ初回進入時に高確率で即座に退出（マウス左クリックの虚偽トリガー）
  - 修正：各 `Await()` 反復開始前に全残留 latch をクリア；`DoEvents()` で生成された新規 latch は `GETKEYTRIGGERED` で正常に消費

- **WinInput.cs** — `ClearLatches()` メソッドを追加
  - `_keyLatch` 配列の全要素を原子的に 0 にクリア
  - 入力モード横断（INPUTS → AWAIT）の latch リークを防止

***

## [4.3.0] — PRINTC ピクセルタブリファクタリング：クロスプラットフォーム列揃え統一

### Fixed — PRINTFORMLC 中国語環境での列ずれ（回帰修正）

- **EmueraConsole.Print.cs** — `CreateTypeCString` で `Config.Encode.GetByteCount(str)` がデフォルト UTF-8 エンコーディングで CJK 文字を3バイトとして計算するが、`Config.PrintCLength` は半角文字単位（CJK=2）
  - A24 修正がエンコーディングを Shift-JIS から Config.Encode に変更した際の回帰
  - 修正：`LangManager.GetStrlenLang(str)` に変更、言語設定の ANSI エンコーディング（中国語=GB2312/936、日本語=Shift-JIS/932）に基づいてバイト長を計算

### Changed — PrintC/PrintButtonC をバイトタブからピクセルタブにリファクタリング

- **EmueraConsole.Print.cs** — `CreateTypeCString` メソッドを削除、`PrintC`/`PrintButtonC` をピクセルタブパスに変更
  - 旧方式：バイト長計算でスペース文字補完 → while ループでスペース微調整 → エンコーディングとフォントヒンティングの影響を受ける
  - 新方式：`StringMeasure.GetDisplayLength` でコンテンツのピクセル幅を測定 → `ConsoleSpacePart` ピクセル矩形で差分を埋める
  - `PrintHtmlC` と同じピクセルタブ概念を共有、WinForms + SkiaX デュアルプラットフォームの揃え一貫性を確保
  - `printCWidthL`/`printCWidthL2` を削除（旧 while ループのみで使用）
  - 根因分析：等幅フォント `N × charWidth ≠ stringWidth`（フォントヒンティング/カーニングの切り捨て）、WinForms GDI は文字列全体描画で誤差を吸収、SkiaX は文字ごと描画で誤差が蓄積して可視オフセットに

### 同期修正

- **SkiaX Desktop** (`Emuera/UI/Game/EmueraConsole.Print.cs`) — 同期リファクタリング
- **SkiaX Xamarin** (`Emuera.Xamarin/Platform/GameView/EmueraConsole.Print.cs`) — 同期リファクタリング

***

## [4.2.0] — FONTBOLD/FONTITALIC/FONTREGULAR クロスプラットフォーム修正 + GETPLATFORM API

### Fixed — モバイル版フォントスタイル命令の空操作によるBoldリーク

- **Instraction.Child.cs** — `FONTBOLD`/`FONTITALIC`/`FONTREGULAR` が非Windowsプラットフォームで空操作だった（`if (!OperatingSystem.IsWindows()) return;`）
  - `FONTSTYLE` 命令にはこの制限がなく、モバイルでも正常に動作
  - 非対称性により：`FONTSTYLE 1` でBoldを設定後、`FONTREGULAR` でリセット不可 → Boldリーク → `GETSTYLE()` が1を返す → `HTMLWRAP(STYLE_FLAG=-1)` が`<b>`タグを生成 → ネスト → SkiaX HtmlManagerが「タグ重複使用」エラーをスロー
  - 修正：3つの命令から `!IsWindows()` 制限を削除。`FontStyle` 列挙型は純粋なメモリ操作であり、プラットフォームAPIに依存しない

### Added — ERB プラットフォーム検出 API

- **GETPLATFORM()** — 現在の実行プラットフォームの整数コードを返す
  - 0=Windows, 1=Android, 2=iOS, 3=macOS, 4=Linux, 5=Unknown
  - `CanRestructure = true`（純粋関数、コンパイル時定数畳み込み可能）
  - ERBスクリプトで `IF GETPLATFORM() == 0` のようにプラットフォーム条件分岐が可能

***

## [4.1.4] — GETKEY/GETKEYTRIGGERED マウスボタン修正

### Fixed — クロスプラットフォームバックポートによる回帰バグ

- **MainWindow.cs** — `GETKEYTRIGGERED(1/2/4)` マウスボタンが常に 0 を返す（A35）
  - V4.1.0 で `WinInput.GetKeyState` を Win32 `user32.dll GetKeyState` からイベント駆動の `_keyState` 配列に変更
  - `SetKeyPressed`/`SetKeyReleased` は `richTextBox1_KeyDown`/`KeyUp` でのみ呼び出され、マウスボタンは `KeyDown` イベントをトリガーしない
  - `GETKEYTRIGGERED(1)` (VK_LBUTTON)、`GETKEYTRIGGERED(2)` (VK_RBUTTON)、`GETKEYTRIGGERED(4)` (VK_MBUTTON) が常に 0 を返す
  - 修正：`mainPicBox_MouseDown`/`mainPicBox_MouseUp` で `WinInput.SetKeyPressed`/`SetKeyReleased` を追加し、マウスボタンを VK_LBUTTON/VK_RBUTTON/VK_MBUTTON にマッピング
  - 対応コミット `63afa0d`（クロスプラットフォームオーディオアーキテクチャリファクタリング）で導入された回帰

- **WinInput.cs / Creator.Method.cs** — AWAIT ループで高速マウスクリックが消失（A35 補足修正）
  - 根因：`MouseDown` + `MouseUp` が同じ `DoEvents()` 内で処理される可能性があり、`SetKeyReleased` が直ちに `_keyState` をクリアするため、`GETKEYTRIGGERED` が 0 を読み取る
  - V3 の Win32 `GetKeyState` はハードウェア状態を直接読み取るため、メッセージキューのタイミングの影響を受けない
  - 修正：`_keyLatch` ラッチ配列を追加、`SetKeyPressed` 時に 1 を設定、`GETKEYTRIGGERED` はラッチを優先消費（`ConsumeKeyLatch`）、ボタンが既に解放されていても押下イベントを検出可能に

***

## [4.1.3] — 廃止された #FUNCTION ... 可変長引数構文の削除

### Removed — 廃止構文のクリーンアップ

- **UserDefinedFunctionDataArgType** — `__Variadic = 0x80` 列挙値を削除
  - `#FUNCTION` 宣言の `...` 可変長引数構文は字句解析器の浮動小数点解析と競合するため、廃止済み
  - 可変長引数は `VARIADIC` キーワードで関数定義に統一宣言（`@FUNC(VARIADIC ARG:0)`）、`#FUNCTION` 宣言に可変長引数情報は含まれない
- **UserDefinedFunction.cs** — `case '.'` 解析コードと `state == 7` 処理を削除
- **UserDefinedRefMethod.cs** — `__Variadic` フラグマッチングを削除（2箇所）

***

## [4.1.2] — debug_log 持続書き込み修正

### Fixed — debug_log が持続的に書き込まれなくなる

- **Process.cs / Process.ScriptProc.cs** — `DebugLogEnabled` が `true` に設定されると（例外や THROW のトリガー時）、その後リセットされず、正常な実行フローでもログが持続的に書き込まれる
  - 根因：`catch` ブロックと `THROW` 命令で `DebugLogEnabled = true` とするが、全 `return`/`break` パスで `false` にリセットしていない
  - 影響：WinForms では THROW 後にプログラムが終了するため影響は小さい；Android アプリはゲームリストに戻った後もプロセスが継続し、`DebugLogEnabled` が `true` のまま、次回ゲーム进入時に `IntoFunction`/`ReturnF`/`ClearFunctionList`/`GetValue` 等の高頻度呼び出しでログが持続的に書き込まれ、debug_log.log が急速に増大
  - 修正：全例外処理終了パス（`ClearFunctionList` の後）と THROW の全 `break` パスの前に `DebugLogEnabled = false` にリセット

***

## [4.1.1] — オーディオ API バグ修正（A33-A34 バックポート）

### Fixed — カーネルバグ修正（A類、feature/xamarin からバックポート）

- **Creator.Method.cs** — ISPLAYINGSOUND デッドコード + 無限ループ（A33）
  - `arguments[0] == null` は常に偽：`arguments[0].GetIntValue(exm)` 呼び出し後、`arguments[0]` は null になり得ない
  - for ループ条件 `channelId < GlobalStatic.Sound.Length` は `i < GlobalStatic.Sound.Length` であるべき、`channelId` を使用すると無限ループに
  - 修正：指定チャンネルが再生中かを直接チェックするように簡素化

- **Creator.Method.cs** — SOUNDCONTROL コメント誤り（A34）
  - コメント `2=変速` が実際の switch ロジックと不一致（action=2 は停止、action=3 が変速）
  - コメントを `0=一時停止, 1=再開, 2=停止, 3=変速` に修正

***

## [4.1.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-23

### Changed — オーディオアーキテクチャリファクタリング（クロスプラットフォーム基盤）

- **Sound.cs** — オーディオ再生基底クラスを追加
  - 仮想メソッド：play/stop/pause/resume/close/isPlaying/setVolume/getVolume/setSpeed/getSpeed/GetTotalTime/GetCurrentTime/SetPreservePitch
  - `Sound.Factory` 静的ファクトリプロパティを追加。ホストプログラムがプラットフォーム実装を設定（WinForms→NAudioSound、Android→AndroidSound）
  - カーネルコードは Factory を通じてインスタンスを作成し、プラットフォームへの直接依存を排除

- **Sound.NAudio.cs** — NAudioSound を Sound サブクラスにリファクタリング
  - 元の `Sound` クラスを `NAudioSound : Sound, ISampleProvider` に改名
  - 全メソッドに `override` を追加、重複する `Playing` フィールドを削除（基底クラスを使用）
  - `SoundMixer.PlaySound/StopSound` のパラメータ型を `NAudioSound` に変更

- **GlobalStatic.cs** — NAudioSound への直接依存を排除
  - `Sound[]` と `Bgm` の初期化に基底クラス `Sound` を使用
  - `Reset()` で stop+close 後に `Sound.Factory()` でインスタンスを再構築

- **Program.cs** — WinForms エントリポイントで Factory を設定
  - `Sound.Factory = () => new NAudioSound()` + `GlobalStatic.Bgm = Sound.Factory()`

- **Creator.Method.cs / Instraction.Child.cs** — 全 `new Sound()` を `Sound.Factory()` に変更

### Fixed — カーネルバグ修正

- **EraStreamReader.cs** — try ブロックに catch がなく CS1524 エラー
  - `catch { return false; }` を追加

***

## [4.0.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-23

### Fixed — 内核バグ修正（A類、EmueraFL 非オープンソースエンジンから遡及）

> 以下の修正は EmueraFL（Kom1 非オープンソースエンジン）のコミット履歴のエンジンバグ記述に由来し、ソースコードで検証・修正した。

- **GraphicsImage.cs** — GSetFont Dispose キャッシュ共有 SKFont（A27）
  - `FontFactory.GetFont` はキャッシュ共有の SKFont オブジェクトを返す。`GSetFont` 内の `font.Dispose()` はキャッシュ内の参照を無効化する
  - GSETFONT を複数回呼び出し、パラメータの組み合わせに重複がある場合（例：Regular → Bold → Regular に戻す）、キャッシュは既に Dispose された SKFont を返す → クラッシュ
  - 修正：`GSetFont` 内の `font.Dispose()` 呼び出しを削除。FontFactory が SKFont のライフサイクルを統一管理
  - 対応 EmueraFL コミット `1ee5d509`

- **GraphicsImage.cs** — プロパティの null 保護なし（A28）
  - `Fontname`/`Fontsize`/`Fnt`/`Pen`/`Brush` プロパティがフィールドに直接アクセスし、null チェックがない
  - GCREATE 後に GSETFONT/GSETPEN/GSETBRUSH を呼び出さずに GGETFONT/GGETPEN/GGETBRUSH を呼ぶと NRE が発生
  - 修正：`Fontname` は `font?.Typeface?.FamilyName ?? ""` を返し、`Fontsize` は `font != null ? (int)font.Size : 0` を返す
  - 修正：`PenColorArgb`/`PenWidth`/`BrushColorArgb` null-safe プロパティを追加。`GGETPEN`/`GGETPENWIDTH`/`GGETBRUSH` はこれらを使用し、未設定時は NRE ではなく 0 を返す
  - `Fnt`/`Pen`/`Brush` は元のフィールドをそのまま返す（null のセマンティクスは内部の呼び出し元が処理）
  - 対応 EmueraFL コミット `4ce390b0`

### Fixed — BINPUT ボタンカウント修正

- **Instraction.Child.cs** — BINPUT/BINPUTS/ONEBINPUT/ONEBINPUTS EscapedParts カウントの早期終了
  - EscapedParts カウントループで、最初の div ボタンを見つけた後 `goto loopend` で脱出し、残りの div ボタンがカウントに含まれていなかった
  - 修正：`goto loopend` を削除し、全 div の全ボタンを走査してカウントを正確に
  - 影響：機能バグではない（count>0 で WaitInput フローに入り、マッチング段階に問題なし）、カウント値がより正確になるのみ

### Changed — バージョン番号

- Skia 変体バージョン番号を 3.x から **4.0.0** にアップグレード（A類修正蓄積 + BINPUT 修正）
- `InformationalVersion` を `Skia3` から `Skia4` に更新

***

## [3.9.1](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-20

### Fixed — 内核バグ修正（A類、feature/xamarin から遡及）

> 以下の修正は erafl-CHS が Xamarin 端末で実行時に発見したクロスプラットフォームバグに由来し、WinForms 版も同様に恩恵を受ける。

- **Creator.Method.cs** — ENUMFILES パス修正（A23）
  - `EnumFilesMethod` が絶対パスを返す。`LOADTEXT` の `GetValidPath` が絶対パスを拒否し `XML_GET` の解析に失敗
  - `Path.GetRelativePath(Program.ExeDir, files[i])` で絶対パスを相対パスに変換
  - 上流 ee+em a4d3665 + 1c495b5 に整合（上流は先に `Path.GetRelativePath(dir, ...)` を使用後に `Program.ExeDir` に修正）

- **EmueraConsole.Print.cs** — PRINTFORMC エンコーディングクラッシュ修正（A24）
  - ハードコード `Shift-JIS` では中国語などの非日本語文字をエンコードできず、`ReplacementFallback` もないためクラッシュ
  - `Config.Encode.CodePage` + `EncoderFallback.ReplacementFallback` に置き換え、`DEFAULT ANSI ENCODING` 設定を尊重

- **HtmlManager.cs** — HTML 自己閉じ div タグ対応（A25）
  - `&lt;div ... />` 自己閉じタグ構文がパーサーでサポートされておらず、`/` が `OperatorCode.Div` として扱われ属性解析に失敗
  - div 属性解析ループで `&lt;/>` を検出し空の `ConsoleDivPart` を作成
  - 根因：`XML_GET` が空 div 要素を XML 仕様に従い `&lt;div ... />` として出力するが、HTML パーサーがサポートしていない（同一エンジンの出力と入力が非互換）

- **Utils.cs** — `GetValidPath` ドキュメントコメント同期
  - 上流 ee+em a4d3665 のコメントを同期：`GetValidPath` は絶対パスを返すため、呼び出し側で `GetRelativePath` を行う必要があることを注記

### Fixed — EmueraFL バグ修正（非オープンソースエンジンのコミットから抽出）

> 以下の修正は EmueraFL（Kom1 非オープンソースエンジン）のコミット履歴のエンジンバグ記述に由来し、ソースコードで検証・修正した。

- **Creator.Method.cs** — GSETFONT FontStyle 喪失（A26）
  - `GSETFONT` が `Pfc.Families` からフォントを見つけた際、`new SKFont(SKTypeface.FromFamilyName(...), fontsize)` に `fs` パラメータが渡されていなかった
  - Bold/Italic/Underline/Strikeout スタイルが無視され、常に Regular になる
  - 修正：`FontFactory.GetFont(ff.Name, fs, fontsize)` に変更し統一処理
  - 対応 EmueraFL コミット `ae958303`

***

## [3.9.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-19

### Fixed — 内核バグ修正（A類、feature/xamarin から遡及）

> 以下の修正は Xamarin 移植過程で発見されたクロスプラットフォームバグに由来し、WinForms 版も同様に恩恵を受ける。

- **Process.State.cs** — 4 項目修正
  - `ShiftNextLine` null guard：`currentLine==null` 時に直接 return、空スタック NRE を防止（A1）
  - `ReturnF` 空スタック guard：`functionList.Count==0` 時に安全に終了（A2）
  - `CurrentLabel` null チェック：DebugMode 追跡ログで `called.CurrentLabel` が null の可能性があるため guard を追加（A3）
  - BEFORE_ERROR/BEFORE_THROW ロジック簡素化：2つの BEFORE_THROW 分岐を単一条件判断に統合、冗長な `GameProcProcess.DebugLog` 呼び出しを削除、論理等価（A4）

- **Process.LazyLoading.cs** — 2 項目修正
  - `LoadLazyLoadingFolders`：`\` と `/` を同時に `Path.DirectorySeparatorChar` に置換、`RuntimeInformation.IsOSPlatform` に依存しない（A5）
  - `ErbPath`：`string.Create("ERB/" + a)` から `Program.ErbDir + a` に簡素化、既存のクロスプラットフォームパスプロパティを使用（A6）

- **CharacterData.cs** — 配列 null チェック
  - `SaveToStreamBinary`：1D/2D 配列 `dataIntegerArray`/`dataStringArray`/`dataFloatArray` の `ToArray()`/`WriteWithKey` 前に null をチェック、空キャラクターデータ保存時のクラッシュを防止（A7）

- **VariableEvaluator.cs** — StainDefault null フォールバック
  - `setDefaultStain`：`Config.StainDefault ?? new List&lt;long>(new long[] { 0, 0, 2, 1, 8 })`、設定欠落時の NRE を防止（A8）

- **Instraction.Child.cs** — 2 項目修正
  - CALLPLUGIN null guard：`arg.CallFunc == null` 時に RESULT=0 を設定して return、プラグイン未ロード時の NRE を防止（A11）
  - TIMES オーバーフロー：`null` → `default(ScriptPosition)`、`PrintWarning` パラメータ型を修正（A12）

- **Creator.Method.cs** — GetCurrentProcess try-catch
  - `GetMemoryUseMethod`/`ClearMemoryMethod`：`Process.GetCurrentProcess()` を try-catch で包み、Android で例外がスローされる可能性がある場合 0L を返して降格（A16）

- **Config.cs** — プロパティ可視性を internal に変更
  - 17 個の設定プロパティを `private set` から `internal set` に変更、Xamarin プロジェクトが設定値を上書き可能に（A21）

- **OperatorMethod.cs** — オーバーフロー警告パラメータ修正
  - `null` → `default(ScriptPosition)`：4 箇所の整数オーバーフロー警告の第2パラメータを null から default(ScriptPosition) に変更、PrintWarning パラメータ型を修正

### Fixed — コンパイル警告修正（1035→240、77%削減）

- **CA2200** — `Instraction.Child.cs`：`throw e` → `throw`、元の例外スタックトレースを保持
- **SYSLIB0014** — `Instraction.Child.cs`：`WebClient` → `HttpClient`、旧 API を削除
- **CS4014** — `MainWindow.cs`：未 await の `ReloadPartialErb` 呼び出しに `_ =` 破棄マーカーを追加
- **CA1069** — `VariableCode.cs`：列挙型に `[Flags]` 属性と `SuppressMessage` を追加、`__COUNT_*__` 値の重複は設計意図
- **CA1806** — `WinmmTimer.cs`：`timeBeginPeriod`/`timeEndPeriod` の戻り値をチェック
- **CA1825** — `VariableData.cs`/`CharacterData.cs`/`Creator.Method.cs`：ゼロ長配列 `new T[0]` → `Array.Empty&lt;T>()`
- **CA1834** — 7 ファイル：単文字 `Append("x")` → `Append('x')`、char オーバーロードを使用
- **CA1854** — 9 ファイル：`ContainsKey` + インデクサ → `TryGetValue`、二重辞書検索を削除

***

## [3.8.3](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-17

### Added

- **BREAKBUTTON 指令**（ee+em/master 由来）
  - `BREAKBUTTON` — 現在のボタン待ちを強制中断し、即座に表示を更新
  - `EmueraConsole.forceUpdateGeneration()` を呼び出して実装
  - オプションパラメータあり、UI の強制更新が必要なシーンで使用
- **デバッグモード時にエラーでウィンドウを閉じない**（ee+em/master 由来、CRER 氏パッチ）
  - `ConsoleState.Error` 状態で `Program.DebugMode` が true の場合は直接 return し、閉じる処理を実行しない

### Changed

- **.gitignore マージ最適化**：ee+em/master の組織方式と feature/xamarin のワイルドカードカバーを融合（`**/bin/*`、`**/obj/*`、`**/artifacts/**`、`*.user`、`*.suo`）

***

## [3.8.2](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-15

### Fixed

- **OperatorCode.opDictionary 欠落 `/`、`%`、`==` 3 つのエントリ**（上流不具合修正）
  - 上流 emuera.em の `opDictionary` コレクション初期化子で `Div`(`/`)、`Mod`(`%`)、`Equal`(`==`) 3 つの演算子の逆マッピングが欠落していた
  - `ToOperatorString()` がこれら 3 つの演算子に対して空文字列を返し、エラーメッセージの可読性に影響（例：「演算子 を整数型に適用できません」）
  - 演算子自体の計算には影響なし（`/`、`%`、`==` は式で正常に動作）、エラーメッセージにのみ影響
  - XEmuera-1 は `.Add()` 静的コンストラクタで初期化しており、エントリが完全であり、この不具合の影響を受けない

***

## [3.8.1](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-11

### Fixed

- **SELECTCASE ジャンプテーブルが折りたたみ可能な定数の式関数をサポートするようになりました**
  - `TryBuild()` で `LeftTerm.IsConst` が `false` の場合に `Restructure(null)` を呼び出して式を折りたたむように試行
  - 純粋関数（`ABS(3)`、`SIN(0)`、`TOINT("123")` など `CanRestructure=true` の関数）は `SingleTerm` に折りたたみ可能で、ジャンプテーブル O(1) 検索に参加
  - 副作用または実行時状態に依存する関数（`RAND()`、`RESULT`、`GETTIME` など `CanRestructure=false`）は影響なし、自動的に線形スキャンにフォールバック
  - try-catch で `Restructure` 呼び出しを包み、折りたたみ失敗時は安全に線形スキャンにフォールバック
- **SELECTCASE ジャンプテーブル重複値処理戦略（FIFO）**
  - 重複する CASE 値は最初に出現した分岐を保持し、後続の重複は warning をトリガーしてスキップ
  - この動作は線形スキャンの fallthrough セマンティクスと一致し、ジャンプテーブルの決定性に影響なし
- **TOSTRF 第 2 パラメータが省略可能になりました**
  - `argumentTypeArray` が強制的にパラメータ数をチェックし、第 2 パラメータを省略できなかった不具合を修正
  - `argumentTypeArrayEx` + `OmitStart = 1` に変更し、`TOSTRF(value)` 単一パラメータ呼び出しを許可
  - `ArgType` 列挙型を拡張して `Float` 型を追加、浮動小数点パラメータ型サポートを充実

***

## [3.8.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-10

### Added

- **BEFORE_THROW / BEFORE_ERROR イベント関数**
  - `BEFORE_THROW`：`THROW` 命令で例外がスローされる前に呼び出され、スクリプトで例外をインターセプトして処理できる
  - `BEFORE_ERROR`：任意のエラーが最初に発生したときに呼び出され、エラー処理のフックを提供
  - イベント関数が存在する場合、例外のスローが遅延され、スクリプトでクリーンアップまたは復旧操作が可能
- **TEXT_BGC_ON / TEXT_BGC_OFF テキスト背景色制御**（SK 専用）
  - `TEXT_BGC_ON R, G, B, Alpha%`：後続の全ての行に全行背景色を設定（Alpha は 0～100 不透明度）
  - `TEXT_BGC_OFF`：背景色をクリアし、透明に戻す
  - 背景は行全幅 × 行高の矩形で描画され、行内に実際のテキストが存在する場合にのみ描画
- **STRICT_FONT_FALLBACK 厳格フォントフォールバックモード**（SK 専用）
  - `STRICT_FONT_FALLBACK value`：1 を設定して厳格モードを有効にすると、存在しないグリフの文字は □（tofu）で表示され、フォールバックフォントは使用されない
  - 0 を設定してデフォルトのフォールバック動作に戻す

***

## [3.7.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-10

### Added

- **SQL_CONNECTION_OPEN 便利関数**（DotNet 由来）
  - `SQL_CONNECTION_OPEN(string name)` — `sav/sql/` ディレクトリ内に自動的に SQLite データベース接続を作成/開く
  - 同一名の接続が既に存在する場合は自動的に閉じて再作成

### Fixed

- **SQL_CONNECTION_OPEN データベースクラッシュ破損リスク**：`PRAGMA journal_mode=OFF; synchronous=OFF` を `WAL; NORMAL` に変更、書き込み性能とクラッシュ安全性を両立
- **SQL_CONNECTION_OPEN パストラバーサル脆弱性**：`name` パラメータに不正文字と `..` のチェックを追加、ERB スクリプトが `sav/sql/` ディレクトリを貫通することを防止
- **SQL_CONNECTION_OPEN 接続ハンドルリーク**：`conn.Open()` 後の PRAGMA 実行失敗時に Dispose されていなかったので try-catch 保護を追加
- **SQL_CONNECTION_OPEN パス連結不備**：`$"{dir}{name}.db"` を `Path.Combine(dir, $"{name}.db")` に変更

### Changed

- **SQL_CONNECTION_OPEN PRAGMA 戦略調整**：DotNet 上流は `journal_mode=OFF; synchronous=OFF` を使用して書き込み速度を追求していたが、クラッシュ破損リスクがある；Skia 変体は `WAL; NORMAL` に変更し、OFF モードに近い書き込み性能でクラッシュ時にデータベースが破損しない
- **SQL ジェネリックリファクタリング**
  - `SqlManager` 内部の `ExecuteScalarLong`/`ExecuteScalarString`/`ExecuteScalarFloat` をジェネリック `ExecuteScalar&lt;T>` に統合
  - 全ての ERB レイヤー API は不変（`SQL_EXECUTE_SCALAR_LONG`/`STRING`/`FLOAT`）

***

## [3.6.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-10

### Added

- **G_POLYGON ポリゴン命令セット**（DotNet 由来）
  - `G_POLYGON_DRAW(int ID)` — 現在のペンでポリゴンをストローク描画
  - `G_POLYGON_FILL(int ID)` — 現在のブラシでポリゴンを塗りつぶし
  - `G_POLYGON_POINT_ADD(int ID, int x, int y)` — ポリゴンの頂点を追加
  - `G_POLYGON_POINT_CLEAR(int ID)` — 全ての頂点をクリア
  - `GraphicsImage` に `_points` フィールドと `GDrawPolygon`/`GFillPolygon`/`GDrawPolygonAddPoint`/`GDrawPolygonClearPoint` メソッドを追加
  - Skia モードでのみ使用可能（GDI モードでは CodeEE をスロー）
- **テキスト装飾線レンダリング**（DotNet 由来）
  - `StringStyle` に `HasUnderline` / `HasStrikeout` プロパティを追加、`FontStyle` setter で自動的に同期
  - `ConsoleStyledString.DrawTo` で Skia パスに下線と取り消し線を描画
  - `SKFont.Metrics.UnderlinePosition` / `StrikeoutPosition` を使用して装飾線を位置決め
  - `FONTSTYLE` 命令の Underline(8) / Strikeout(4) ビットマスクをサポート

***

## [3.5.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-09

### Added

- **Stopwatch 高精度タイマーリファクタリング**（DotNet 由来）
  - `SpriteAnime` / `SpriteAnimated` アニメーションフレームタイマーを `DateTime.Now` から `Stopwatch.GetTimestamp()` + `Stopwatch.GetElapsedTime()` に移行
  - `DateTime.Now` のシステムクロック精度制限（~15ms）を解消、アニメーションフレームレートの安定性を向上
  - 一時停止/再開ロジックを同期移行：`PauseAnimation()` / `ResumeAnimation()` で timestamp の差分を計算
- **画像反転ロジック**（DotNet 由来）
  - `ASpriteSingle.GraphicsDraw` で `destRect.Width`/`Height` が負の場合に自動的に反転
  - `canvas.Scale(sx, sy)` を使用して水平/垂直反転を実装、`SKColorFilter` 付きの反転レンダリングも同時にサポート
- **HTML DisplayMode プロパティ移植**（DotNet 由来）
  - `&lt;img>` タグに `display` プロパティを追加：`relative`（デフォルト）/ `absolute-lefttop` / `absolute-leftbottom`
  - `&lt;img>` タグに `xpos` プロパティを追加：絶対位置指定時の X 座標
  - `&lt;div>` タグの `display` プロパティを拡張して `absolute-lefttop` / `absolute-leftbottom` をサポート
  - `ConsoleImagePart.DrawTo` で 3 つの位置決めモードを実装：相対位置、左上絶対位置、左下絶対位置
  - `ConsoleDivPart.DrawTo` で 3 つの DisplayMode を同期サポート

***

## [3.4.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-09

### Added

- **GETCSVNOBY* 名前逆引き**（DotNet 由来）
  - `GETCSVNOBYNAME(str)` / `GETCSVNOBYNICKNAME(str)` / `GETCSVNOBYCALLNAME(str)` / `GETCSVNOBYMASTERNAME(str)`
  - NAME/NICKNAME/CALLNAME/MASTERNAME からキャラクターテンプレート番号を逆引き、O(1) 検索
  - 見つからない場合は -1 を返す
- **MATCHALL / MATCHALLEX 全量検索**（DotNet 由来、再設計）
  - `MATCHALL(var, value[, beg, end[, outArr]])` — 変数参照形式
  - `MATCHALLEX("varName", value[, beg, end[, outArr]])` — 文字列変数名形式
  - マッチ数を返し、第 5 パラメータでインデックス配列を出力（0 から開始）
  - DotNet 命令形式より柔軟：RESULT を汚染せず、式内で使用可能
- **Preload バイトレベル最適化**（DotNet 由来）
  - 起動時に ERB/CSV ファイルを一括でメモリにプリロード
  - `EraStreamReader.OpenOnCache()` でメモリから読み込み、ディスク IO を回避
  - `ConstantData.cs` の CSV 読み込みを `OpenOnCache()` に変更してキャッシュを活用
  - .NET 8 メモリストリーム方式で、エンコーディング互換性と BOM 剥離問題を解決

### Fixed

- **METHOD_Instruction Float 分岐欠落**：Float 式関数（TOFLOAT など 8 つ）を命令として使用すると例外がスローされる不具合を修正、`EraType.Float` 分岐を追加して `RESULTF` に書き込み
- **TOINT 不正入力クラッシュ**：try-catch を追加して不正な文字列変換をインターセプト、解析できない場合は 0 を返す（DotNet 由来）
- **MainWindow console null クラッシュ**：ShowConfigDialog とクリップボードハンドラに null チェックを追加（DotNet 由来）
- **PrintStringBuffer 空配列範囲外アクセス**：Flush() で ButtonsToDisplayLines が空配列を返す場合に ret[^1] アクセスをスキップ（DotNet 由来）
- **SKPaint リソースリーク**：Creator.Method.cs に `using var` を補完し、非管理メモリリークを防止（DotNet 由来）

### Changed

- **チュートリアルクロスリファレンス**：`line-types.zh.md`、`index.zh.md`、`CALLF.zh.md` に命令/式構文クロスリファレンスを追加

***

## [3.3.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-07

### Added

- **SELECTCASE コンパイル時ジャンプテーブル最適化**（Phase 4.2+4.6）
  - `SelectCaseJumpTable` コアクラス：コンパイル時に `Dictionary&lt;long/string/double, InstructionLine>` ジャンプテーブルを構築
  - `TryBuild()` コンパイル時構築：IfCaseList を走査し、各 CaseExpression が `CaseType == Normal &amp;&amp; LeftTerm.IsConst` かどうかをチェック
  - 最適化不可の場合（TO/IS を含む/非常量/重複キー）は自動的に null を返し、線形スキャンにフォールバック
  - `Lookup()` 実行時 O(1) 検索：ヒットしない場合は CASEELSE または ENDSELECT 行を返す
  - `AExpression.IsConst` プロパティ：`SingleTerm` は true をオーバーライド、複合式と変数参照はデフォルト false
  - `InstructionLine.SelectCaseJumpTable` フィールドでコンパイル時ジャンプテーブルを格納
  - `SELECTCASE_Instruction` 高速パス：ジャンプテーブルが存在する場合は直接 Lookup + JumpTo し、線形スキャンをスキップ

***

## [3.2.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-07

### Added

- **SETIMAGELAYER レイヤーレンダリング命令セット**（Phase 5.11）
  - `SETIMAGELAYER spriteName, depth, x, y, width, height, opacity, CM_ARRAY, followScroll` — 独立レイヤーに Sprite をレンダリング
  - `EXISTSIMAGELAYER(depth)` — 指定深度のレイヤーが存在するかどうかを検出
  - `CLEARIMAGELAYER depth` — 指定深度のレイヤーをクリア
  - `CLEARIMAGELAYER_ALL` — 全てのレイヤーをクリア
  - `ImageLayerManager` コアクラス：depth でソートした Dictionary で格納、毎フレーム直接描画
  - `ColorMatrixHelper` ユーティリティクラス：DRY リファクタリングでカラーマトリックス解析（5×5 二次元/三次元整数配列 → SkiaSharp float\[]）
  - ビューポートクリッピング：ウィンドウ外のレイヤーは描画をスキップし、GPU リソースを節約
  - アニメーションウィンドウ外一時停止：`IsOffScreen` フラグが `PauseAnimation()`/`ResumeAnimation()` をトリガー
  - スクロール追従：`FollowScroll` + `InitialScrollY` でスクロール差分を格納
  - 左下原点座標系：CBGSETSPRITE と一致
- **CBGSETSPRITE アップグレード**：4 パラメータから 8 パラメータにアップグレード `(imgName, x, y, zdepth, width, height, opacity, CM)`、第 2 パラメータ以降は全て省略可能

### Fixed

- **ColorMatrix 解析コード重複**：`ColorMatrixHelper` に抽出、ConsoleImagePart と Instraction.Child で共有
- **ArgumentBuilder 手動 LexicalAnalyzer 解析によるパラメータ欠落**：popTerms 標準方式に変更
- **SETBGIMAGE パラメータ解析方式修正**：`FORM_STR_ANY` → `SP_SETBGIMAGE`、変数パラメータがリテラル文字列として扱われる不具合を修正（depth/opacity は上流から既に存在）
- **ClientBackGroundImage に width/height が不足**：フィールドを追加、OnPaint で拡大縮小サイズを使用
- **FollowScroll が絶対 scrollY を使用して画像がビューポート外になる**：initialScrollY を格納し、スクロール差分を使用するように変更
- **SETIMAGELAYER 座標系が CBGSETSPRITE と一致しない**：左下原点座標系に変更

***

## [3.1.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-06

### Added

- **可変パラメータ関数（Variadic Arguments）**（Phase 2.1）
  - `VARIADIC ARG/ARGS/ARGF` キーワードで可変パラメータを宣言
  - `ARGLEN()` 組み込み関数で可変パラメータ数を返す
  - `VariadicArgTerm` 式クラスで残りの実パラメータをカプセル化
  - Int/String/Float 3 つの可変パラメータ型をサポート、Int→Float は暗黙的に変換
  - プライベート変数を固定パラメータとする場合、ARG 配列には可変パラメータのみが含まれる
- **要素レベル参照（Element-Level Reference）**（Phase 2.2）
  - `ElementRefInfo` 構造体で「対象変数 + 固定インデックス」参照を伝達
  - `ReferenceToken` サブクラス（Scalar/1D/2D/3D）で `ElementRefInfo` を使用して読み書きをプロキシ
  - `ScopeIn`/`ScopeOut` で参照状態を保存/復元（`_scopeState` リスト）
  - `SetTransporter` で 3 つの分岐に分配：配列参照 / 要素レベル参照 / NullRef
- **`#REF`** **/** **`#REFS`** **要素参照キーワード**（Phase 2.3）
  - `#REF X` で整数要素参照を宣言（Dimension=0）
  - `#REFS S` で文字列要素参照を宣言（Dimension=0）
  - `#DIM REF` 配列参照と完全に分離、セマンティクスの曖昧さを解消
  - `ConvertArg` で 3 次元の分岐にマッチ（Dimension=0 / Dimension>0 / OUT）
- **OUT パラメータ（Optional Output Parameters）**（Phase 2.4）
  - `#DIM OUT X` / `#DIMS OUT X` で省略可能な出力パラメータを宣言
  - `NullRefTerm` ブラックホール変数：省略時は全ての読み書きがサイレントに無視される
  - OUT は `#REF` と同型（要素参照 Dimension=0）、`#DIM REF` とは同型ではない
  - `refDestDimension` フィールドで要素参照と配列参照の渡し方を区別
  - OUT + 可変パラメータの組み合わせ、ネスト呼び出し、CALLFORM/TRYCALL をサポート

### Fixed

- **ARGLEN() コンパイル時定数折りたたみで 0 になる**：`CanRestructure = false` でオプティマイザの誤折りたたみを防止
- **ElementRefInfo コンテキスト依存による参照書き戻し失敗**：作成時に実際の配列スナップショットをキャプチャ
- **ReferenceToken ScopeIn/ScopeOut で参照状態が保存されない**：`_scopeState` リストを導入して保存/復元
- **SetTransporter 配列 REF パラメータの渡し方が誤り**：`refDestDimension` で要素参照 vs 配列参照を区別
- **CreatePrivateVariable に IsOut=true 設定が欠落**：OUT パラメータ省略時に認識できない
- **MatchType に allowElementRef パラメータが欠落**：OUT パラメータ参照マッチが失敗
- **MatchType が OUT パラメータのチェーン受け渡しをブロック**：`!rother.IsOut` 豁免を追加
- **OUT パラメータが誤って 1 次元配列参照として作成される**：強制的に `Dimension=0` と `Lengths=[1]` を設定
- **IntoFunction Float 可変パラメータ型切り捨て**：`(long)arg.GetFloatValue()` → `arg.GetFloatValue()`

***

## [3.0.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-05

### Added

- **Float 型システムフルリファクタリング完了**（B.3 全サブタスク）
  - `#DIMF` 浮動小数点変数宣言、`LOCALF`/`ARGF`/`RESULTF` 組み込み浮動小数点変数
  - `#FUNCTIONF` 浮動小数点戻り値関数、Float 四則/比較/単項/三項演算
  - 同名オーバーロード数学関数（SIN/COS/SQRT など）、配列関数 Float 分岐
  - `TOFLOAT`/`TOSTRF` 型変換、セーブデータ倍精度サポート、DT/SQL Float 操作
- **三角関数と端数処理関数**：SIN/COS/TAN/ASIN/ACOS/ATAN/FLOOR/CEIL/ROUND（Int+Float 同名オーバーロード）
- **キャラクター浮動小数点変数サポート**：CharacterData の dataFloat/dataFloatArray/dataFloatArray2D
- **RenderingBackend レンダリングバックエンド設定**：Auto/OpenGL/CPU 3 モード、実行時にシームレスにダウングレード
- **TEXT\_BGC\_ON / TEXT\_BGC\_OFF**：テキスト背景色オンオフ命令
- **上流同期**：CurrentCulture→InvariantCulture、TIMES 文化依存修正、VARS2D 修正、FORCE\_QUIT 修正、ServerGC 有効化

### Fixed

- **OpenGL コンテキスト喪失クラッシュ**：デュアルグラフィックス/仮想マシン環境で自動的に CPU レンダリングにダウングレード
- **ColorMatrix GDI+→SkiaSharp 移行修正**：列優先→行優先レイアウト、並進成分 ×255f、GDrawG GDI+ 残留クリーンアップ
- **マージ競合ブラックスクリーン**：mr-6 ブランチマージ後の PaintSurface イベント非表示を修正
- **Float セーブデータ喪失**：LoadVariableBinary Float セグメントが誤って long に切り捨てられていたのを修正

### Changed

- `typeof(long)`/`typeof(string)` ハードコード → `EraType` 列挙 + `VariableDescriptor` クエリ（746 箇所置換）

***

## [2.0.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-04

### Added

- **ExecutionContext スタック式関数コンテキスト**：LOCAL/ARG 同関数再帰上書き汚染を修正
- **SparseArray\<T> スパース配列ストレージ**：大きなインデックスの配列メモリを大幅に節約
- **SafeArithmetic 安全演算**：オーバーフロー保護、もはやサイレントにオーバーフローしない
- **EraType 列挙 + VariableDescriptor**：型システムインフラ
- **#DIMF 構文解析**：浮動小数点変数宣言 + 浮動小数点リテラル
- **セーブデータ Float セグメント**：EraSaveDataType Float/FloatArray/FloatArray2D/FloatArray3D

### Fixed

- **ConvertArg() 余分なパラメータをサイレントに破棄**：TooManyFuncArgs エラーを削除し、TRY セーフティネットを追加
- **TIMES\_Instruction オーバーフロー保護**
- **INITRAND/DUMPRAND と新乱数アルゴリズムの結合解除**

***

## [1.3.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-05-02

### Fixed

- **ツールバーがタイトルに戻った後にスプライトインデックスが宙ぶらりんになる**：立ち絵が透明になる不具合を修正

***

## [1.2.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-04-28

### Fixed

- **SpriteG スナップショットモード**：合成スプライトが空白にレンダリングされる不具合を修正

***

## [1.1.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-04-26 ～ 2026-04-27

### Added

- **HTML\_PRINTC / HTML\_PRINTLC**：ピクセルベースの HTML 表組み命令、非等幅フォントで正確に位置合わせ
- **HTML\_PRINT font タグ size 属性**
- **SQL パラメータ化クエリ**：`SQL_ESCAPE`、`SQL_P_EXECUTE_*` シリーズ、`@0,@1...` プレースホルダでインジェクション防止
- **MAP フルセットメソッド API**：MAP\_VALUES/MAP\_MERGE/MAP\_REMOVEIF/MAP\_FINDKEY/MAP\_TOSTRING/MAP\_FROMSTRING

### Fixed

- **カラーテキストレンダリングが細すぎる**：SETCOLOR 後にテキストが細く薄くなる不具合を修正
- **SKIA 下での GDRAW パイプライン実装方式**
- **HTML 新規タグのクローズ動作**

***

## [1.0.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-04-22 ～ 2026-04-25

### Added

- **SkiaSharp レンダリングエンジン**：全面的に GDI+ を置き換え、GPU アクセラレーションをサポート
- **OpenGL ハードウェアアクセラレーション**：自動検出 + 実行時ダウングレード
- **SRGB カラースペース修正**：SkiaSharp デフォルトカラースペースによる画面の暗さを修正
- **GDI フォントフォールバック**：MS Gothic などのラスターフォントは GDI レンダリングパスを保持
- **スマートフォントフォールバック**：セリフ/サンセリフ分類フォールバック、CJK フルカバー
- **レンダリング制御 API**：SET\_TEXT\_DRAWING\_MODE / GET\_TEXT\_DRAWING\_MODE / SET\_SKIA\_QUALITY / GET\_SKIA\_QUALITY
- **HTML\_PRINT font レンダリング属性拡張**：render/edging/hinting
- **フルスクリーン機能 (F11)**：スタートメニューをカバー、マウスを上部に移動するとツールバーを自動表示
- **SPRITECREATEFROMFILE**：画像ファイルから直接 Sprite を作成、GCREATE 中継不要
- **BitArray 機能**
- **DIV レンダリングパフォーマンス最適化**：ヒットテスト O(1) 位置特定 + Y軸事前除外
- **ToolTip オクルージョン防止**：画面エッジで自動反転
- **画像リソース管理リファクタリング**：SharedBitmapCache グローバルビットマッププール + ConstImage 軽量シェル
- **STRICT\_FONT\_FALLBACK**：厳格フォントフォールバックモード
- **SETANIMETIMER**：アニメーションフレーム間隔制御
- **BITMAP\_CACHE\_ENABLE**：ビットマップキャッシュオンオフ

### Fixed

- **FontFactory フォントキャッシュメモリリーク**：ゲームリセット時に正しく解放
- **RasterFont チェック方法**
- **MS Gothic フォントが過去との差異を生じる**
- **SkiaSharp テキストレンダリング組版が非対称**
- **SpriteAnime アニメーションレンダリングカクカク**：同じファイルの繰り返しデコードによるメモリ爆発
- **Word Wrap がリッチテキストフォントフォールバック喪失を引き起こす**
- **DIV 内の画像ボタンクリック無効**（高さが 1 行を超える場合）
- **MoveMouse プルーニングエラー**
- **記号レンダリングの空白と重なり**
- **フォント回収 Bug**
- **Skia レンダリング品質ユーザー設定が反映されない**
- **PrintPlainwithSingleLine が Plugin API でレンダリングを実行しない**
- **配列が一千万桁に拡大**

***

## [0.3.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-04-13 ～ 2026-04-18

### Added

- **EVAL / EVALS**：実行時動的式評価
- **CALLSTR / JUMPSTR / TRYCALLSTR / TRYJUMPSTR / TRYCCALLSTR / TRYCJUMPSTR**：動的関数ディスパッチ
- **SQL データベース操作フルセット**：SQL\_CONNECT/DISCONNECT/EXECUTE\_NONQUERY/EXECUTE\_READER/READER\_*/EXECUTE\_SCALAR\_*/IMPORT\_MAP\_XML/IMPORT\_DT\_XML/EXPORT\_MAP\_XML/EXPORT\_DT\_XML/IMPORT\_XML\_CUSTOM
- **リソース管理システム (ResourceManager)**：RM\_RESOURCECHECK\_LOAD / RM\_RELEASE\_ALL / RM\_RESOURCE\_EXIST、LRU キャッシュ淘汰
- **SqlManager ストリーミング XML 解析**：XmlReader/XmlWriter、GB レベルのデータインポートエクスポートをサポート

### Fixed

- **XML\_ADDNODE マルチノードマッチ**：最後の 1 回しか挿入されない Bug を修正
- **文字列比較ロジック**：GreaterEqualStrStr / LessEqualStrStr エラーロジック
- **SqlManager.CloseAll() がグローバルリセットに統合されていない**：GlobalStatic.Reset() で呼び出しを追加
- **欠落していたローカライゼーションエントリ**

***

## [0.2.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-03-09

### Fixed

- **BGMControl 機能異常**：パラメータオーバーロードが無効
- **変調フラグが存在すると変調される**：ロジックを修正

***

## [0.1.0](https://gitgud.io/minus010001/emuera_lazyloading_selfmodified_version) — 2026-02-16 ～ 2026-02-19

### Added

- **SoundTouch オーディオ可変速ライブラリ**：ピッチ不変可変速/ピッチ可変可変速をサポート
- **オーディオ制御命令**：GETSOUNDORBGMINFO / ISPLAYINGSOUND / SOUNDCONTROL / ISPLAYINGBGM / BGMCONTROL
- **SOUNDCONTROL チャンネルオーディオ停止**
- **EXISTVAR 拡張**：ストレージユニット存在性チェックをサポート（第 2 パラメータ）

### Fixed

- **EXISTFUNCTION**：Lazyloading で含まれていて未実行の関数検出をサポート
- **.als ファイル**：番号 10 以降の文字列ポインタ読み込みを修正
- **SPRITECREATE**：8/10 パラメータ書式をサポート、CSV 能力と一致
- **GCREATEFROMFILE isRelative パラメータ**：第 3 パラメータが 0 以外の場合に現在の作業ディレクトリから相対パスを解析

***
