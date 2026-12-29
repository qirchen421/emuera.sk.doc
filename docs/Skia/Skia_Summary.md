---
---

# Skia機能概要

!!! info "このページについて"

    このページは **Emuera Skia (Skia版)** の、バグ修正を除く全量の新機能をまとめています。
    Skia版は EmueraEM+EE をベースに、遅延読み込み・MAP拡張・SkiaSharpレンダリングなどの独自機能を追加した派生版です。

---

## 凡例 { #legend }

- ![](../assets/images/IconSK.webp) - Skia（Skia版）で追加、変更、拡張された機能
- ![](../assets/images/IconEM.webp) - EM(EvilMask版)で追加された機能
- ![](../assets/images/IconEE.webp) - EE(Enter's Edition)で追加された機能
- ![](../assets/images/Icondotnet.webp) - DotNet版から同期した機能

---

## Skia版追加関数一覧 { #skia-functions }

> Skia版で新規追加された命令・式中関数の一覧。既存関数の拡張パラメータは[仕様が変更された命令](#changed-commands)を参照。

| 関数 | 種別 | 説明 | 詳細 |
|:---|:---|:---|:---|
| ![](../assets/images/IconSK.webp) `SETIMAGELAYER` | 命令 | 独立画像レイヤーの設定/更新 | [SETIMAGELAYER](../Reference/SETIMAGELAYER.md) |
| ![](../assets/images/IconSK.webp) `CLEARIMAGELAYER` | 命令 | 指定深度のレイヤーを削除 | [CLEARIMAGELAYER](../Reference/CLEARIMAGELAYER.md) |
| ![](../assets/images/IconSK.webp) `CLEARIMAGELAYER_ALL` | 命令 | 全レイヤーを削除 | [CLEARIMAGELAYER](../Reference/CLEARIMAGELAYER.md) |
| ![](../assets/images/IconSK.webp) `EXISTSIMAGELAYER` | 式中関数 | レイヤーの存在確認 | [EXISTSIMAGELAYER](../Reference/EXISTSIMAGELAYER.md) |
| ![](../assets/images/IconSK.webp) `GETLINEY` | 式中関数 | 指定行の物理Y座標を取得 | [GETLINEY](../Reference/GETLINEY.md) |
| ![](../assets/images/IconSK.webp) `CALLSTR` | 命令 | 文字列変数の関数を呼び出し | [CALLSTR](../Reference/CALLSTR.md) |
| ![](../assets/images/IconSK.webp) `JUMPSTR` | 命令 | 文字列変数の関数にジャンプ | [CALLSTR](../Reference/CALLSTR.md) |
| ![](../assets/images/IconSK.webp) `TRYCALLSTR` | 命令 | 存在チェック付きCALLSTR | [CALLSTR](../Reference/CALLSTR.md) |
| ![](../assets/images/IconSK.webp) `TRYJUMPSTR` | 命令 | 存在チェック付きJUMPSTR | [CALLSTR](../Reference/CALLSTR.md) |
| ![](../assets/images/IconSK.webp) `TRYCCALLSTR` | 命令 | 存在チェック付きCALLSTR（CATCH付き） | [CALLSTR](../Reference/CALLSTR.md) |
| ![](../assets/images/IconSK.webp) `TRYCJUMPSTR` | 命令 | 存在チェック付きJUMPSTR（CATCH付き） | [CALLSTR](../Reference/CALLSTR.md) |
| ![](../assets/images/IconSK.webp) `EVAL` | 式中関数 | 文字列式を整数として評価 | [EVAL](../Reference/EVAL.md) |
| ![](../assets/images/IconSK.webp) `EVALS` | 式中関数 | 文字列式を文字列として評価 | [EVAL](../Reference/EVAL.md) |
| ![](../assets/images/IconSK.webp) `STRFORMCHECK` | 式中関数 | 書式付文字列の展開可能性を判定 | [STRFORM](../Reference/STRFORM.md#strformcheck) |
| ![](../assets/images/IconSK.webp) `BITSET` | 式中関数 | 指定ビットを設定 | [BITARRAY](../Reference/BITARRAY.md) |
| ![](../assets/images/IconSK.webp) `BITGET` | 式中関数 | 指定ビットの値を取得 | [BITARRAY](../Reference/BITARRAY.md) |
| ![](../assets/images/IconSK.webp) `BITTOGGLE` | 式中関数 | 指定ビットを反転 | [BITARRAY](../Reference/BITARRAY.md) |
| ![](../assets/images/IconSK.webp) `BITINDEXOFFIRST` | 式中関数 | 最初のセット/クリアビットのインデックス | [BITARRAY](../Reference/BITARRAY.md) |
| ![](../assets/images/IconSK.webp) `MAP_VALUES` | 式中関数 | 全値をカンマ区切り文字列で取得 | [MAP_GETKEYS](../Reference/MAP_GETKEYS.md) |
| ![](../assets/images/IconSK.webp) `MAP_TOSTRING` | 式中関数 | マップをkey=value形式にシリアライズ | [MAP_SERIALIZATION](../Reference/MAP_SERIALIZATION.md) |
| ![](../assets/images/IconSK.webp) `MAP_FROMSTRING` | 式中関数 | key=value形式からマップをデシリアライズ | [MAP_SERIALIZATION](../Reference/MAP_SERIALIZATION.md) |
| ![](../assets/images/IconSK.webp) `MAP_MERGE` | 式中関数 | 他のマップの内容をマージ | [MAP_ENHANCED](../Reference/MAP_ENHANCED.md) |
| ![](../assets/images/IconSK.webp) `MAP_REMOVEIF` | 式中関数 | 条件に一致するキーを削除 | [MAP_ENHANCED](../Reference/MAP_ENHANCED.md) |
| ![](../assets/images/IconSK.webp) `MAP_FINDKEY` | 式中関数 | 値に一致するキーを検索 | [MAP_ENHANCED](../Reference/MAP_ENHANCED.md) |
| ![](../assets/images/IconSK.webp) `SIN` | 式中関数 | サイン（ラジアン） | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `COS` | 式中関数 | コサイン（ラジアン） | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `TAN` | 式中関数 | タンジェント（ラジアン） | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `ASIN` | 式中関数 | アークサイン | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `ACOS` | 式中関数 | アークコサイン | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `ATAN` | 式中関数 | アークタンジェント | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `FLOOR` | 式中関数 | 切り下げ | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `CEIL` | 式中関数 | 切り上げ | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `ROUND` | 式中関数 | 四捨五入 | [MATH_EXTENSION](../Reference/MATH_EXTENSION.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_ADD` | 式中関数 | 加算ラップアラウンド | [UNCHECKED](../Reference/UNCHECKED.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_SUB` | 式中関数 | 減算ラップアラウンド | [UNCHECKED](../Reference/UNCHECKED.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_MUL` | 式中関数 | 乗算ラップアラウンド | [UNCHECKED](../Reference/UNCHECKED.md) |
| ![](../assets/images/IconSK.webp) `UNCHECKED_NEG` | 式中関数 | 符号反転ラップアラウンド | [UNCHECKED](../Reference/UNCHECKED.md) |
| ![](../assets/images/IconSK.webp) `HTML_PRINTC` | 命令 | HTML文字列を右寄せ出力 | [HTML_PRINTC](../Reference/HTML_PRINTC.md) |
| ![](../assets/images/IconSK.webp) `HTML_PRINTLC` | 命令 | HTML文字列を左寄せ出力（行幅計算付き） | [HTML_PRINTC](../Reference/HTML_PRINTC.md) |
| ![](../assets/images/IconSK.webp) `SPRITECREATEFROMFILE` | 式中関数 | 画像ファイルから直接スプライト作成 | [SPRITECREATEFROMFILE](../Reference/SPRITECREATEFROMFILE.md) |
| ![](../assets/images/IconSK.webp) `SET_TEXT_DRAWING_MODE` | 命令 | テキスト描画パイプラインの設定 | [SKIA_RENDER](../Reference/SKIA_RENDER.md) |
| ![](../assets/images/IconSK.webp) `GET_TEXT_DRAWING_MODE` | 式中関数 | テキスト描画パイプラインの取得 | [SKIA_RENDER](../Reference/SKIA_RENDER.md) |
| ![](../assets/images/IconSK.webp) `SET_SKIA_QUALITY` | 命令 | レンダリング品質の設定 | [SKIA_RENDER](../Reference/SKIA_RENDER.md) |
| ![](../assets/images/IconSK.webp) `GET_SKIA_QUALITY` | 式中関数 | レンダリング品質の取得 | [SKIA_RENDER](../Reference/SKIA_RENDER.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_DRAW` | 命令 | 多角形の輪郭を描画 | [G_POLYGON](../Reference/G_POLYGON.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_FILL` | 命令 | 多角形を塗りつぶし | [G_POLYGON](../Reference/G_POLYGON.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_POINT_ADD` | 命令 | 多角形の頂点を追加 | [G_POLYGON](../Reference/G_POLYGON.md) |
| ![](../assets/images/Icondotnet.webp) `G_POLYGON_POINT_CLEAR` | 命令 | 多角形の全頂点をクリア | [G_POLYGON](../Reference/G_POLYGON.md) |
| ![](../assets/images/IconSK.webp) `TEXT_BGC_ON` | 命令 | テキスト背景色表示を有効化 | [TEXT_BGC](../Reference/TEXT_BGC.md) |
| ![](../assets/images/IconSK.webp) `TEXT_BGC_OFF` | 命令 | テキスト背景色表示を無効化 | [TEXT_BGC](../Reference/TEXT_BGC.md) |
| ![](../assets/images/IconSK.webp) `SQL_ESCAPE` | 式中関数 | 文字列のSQLエスケープ | [SQL_PARAM](../Reference/SQL_PARAM.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_NONQUERY` | 命令 | パラメータ化クエリ実行（非クエリ） | [SQL_PARAM](../Reference/SQL_PARAM.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_READER` | 命令 | パラメータ化クエリ実行（リーダー） | [SQL_PARAM](../Reference/SQL_PARAM.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_LONG` | 式中関数 | パラメータ化クエリ実行（スカラーlong） | [SQL_PARAM](../Reference/SQL_PARAM.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_STRING` | 式中関数 | パラメータ化クエリ実行（スカラーstring） | [SQL_PARAM](../Reference/SQL_PARAM.md) |
| ![](../assets/images/IconSK.webp) `SQL_P_EXECUTE_SCALAR_FLOAT` | 式中関数 | パラメータ化クエリ実行（スカラーfloat） | [SQL_PARAM](../Reference/SQL_PARAM.md) |
| ![](../assets/images/Icondotnet.webp) `SQL_CONNECTION_OPEN` | 命令 | 便利関数：sav/sql/下にDB接続を作成 | [SQL_CONNECT](../Reference/SQL_CONNECT.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_MAP_XML` | 命令 | XMLからMAPをSQLにインポート | [SQL_XML](../Reference/SQL_XML.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_DT_XML` | 命令 | XMLからDataTableをSQLにインポート | [SQL_XML](../Reference/SQL_XML.md) |
| ![](../assets/images/IconSK.webp) `SQL_EXPORT_MAP_XML` | 命令 | SQLからMAPをXMLにエクスポート | [SQL_XML](../Reference/SQL_XML.md) |
| ![](../assets/images/IconSK.webp) `SQL_EXPORT_DT_XML` | 命令 | SQLからDataTableをXMLにエクスポート | [SQL_XML](../Reference/SQL_XML.md) |
| ![](../assets/images/IconSK.webp) `SQL_IMPORT_XML_CUSTOM` | 命令 | カスタムXMLインポート | [SQL_XML](../Reference/SQL_XML.md) |
| ![](../assets/images/IconSK.webp) `STRICT_FONT_FALLBACK` | 命令 | 厳格フォントフォールバックモード | [STRICT_FONT_FALLBACK](../Reference/STRICT_FONT_FALLBACK.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYNAME` | 式中関数 | NAMEからキャラ番号を逆査 | [GETCSVNOBY](../Reference/GETCSVNOBY.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYNICKNAME` | 式中関数 | NICKNAMEからキャラ番号を逆査 | [GETCSVNOBY](../Reference/GETCSVNOBY.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYCALLNAME` | 式中関数 | CALLNAMEからキャラ番号を逆査 | [GETCSVNOBY](../Reference/GETCSVNOBY.md) |
| ![](../assets/images/Icondotnet.webp) `GETCSVNOBYMASTERNAME` | 式中関数 | MASTERNAMEからキャラ番号を逆査 | [GETCSVNOBY](../Reference/GETCSVNOBY.md) |
| ![](../assets/images/Icondotnet.webp) `MATCHALL` | 式中関数 | 配列の全量検索（変数参照） | [MATCHALL](../Reference/MATCHALL.md) |
| ![](../assets/images/Icondotnet.webp) `MATCHALLEX` | 式中関数 | 配列の全量検索（文字列変数名） | [MATCHALL](../Reference/MATCHALL.md) |
| ![](../assets/images/IconSK.webp) `BEFORE_THROW` | イベント関数 | THROW スロー前に呼び出し | [イベント関数](../tutorial/event-functions.md#before_throw) |
| ![](../assets/images/IconSK.webp) `BEFORE_ERROR` | イベント関数 | エラー発生時に初回呼び出し | [イベント関数](../tutorial/event-functions.md#before_error) |
| ![](../assets/images/IconSK.webp) `GETPLATFORM` | 式中関数 | 実行プラットフォームの取得 | [GETPLATFORM](../Reference/GETPLATFORM.md) |
| ![](../assets/images/IconSK.webp) `TINPUTNF` | 命令 | TINPUT の NF 変種、強制スクロールなし | [TINPUTNF](../Reference/TINPUTNF.md) |
| ![](../assets/images/IconSK.webp) `TINPUTSNF` | 命令 | TINPUTS の NF 変種、強制スクロールなし | [TINPUTSNF](../Reference/TINPUTNF.md) |
| ![](../assets/images/IconSK.webp) `TONEINPUTNF` | 命令 | TONEINPUT の NF 変種、強制スクロールなし | [TONEINPUTNF](../Reference/TONEINPUTNF.md) |
| ![](../assets/images/IconSK.webp) `TONEINPUTSNF` | 命令 | TONEINPUTS の NF 変種、強制スクロールなし | [TONEINPUTSNF](../Reference/TONEINPUTNF.md) |
| ![](../assets/images/IconSK.webp) `SEQUENCEINPUT` | 式中関数 | 次回入力待機時に自動送信する文字列をキュー | [SEQUENCEINPUT](../Reference/SEQUENCEINPUT.md) |
| ![](../assets/images/IconSK.webp) `DISABLE_INPUT_MACRO` | 式中関数 | 全入力のマクロ解析を無効化 | [DISABLE_INPUT_MACRO](../Reference/DISABLE_INPUT_MACRO.md) |
| ![](../assets/images/IconSK.webp) `ENABLE_INPUT_MACRO` | 式中関数 | 入力マクロ解析を復元（デフォルト動作） | [ENABLE_INPUT_MACRO](../Reference/ENABLE_INPUT_MACRO.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_PLAY` | 式中関数 | 音声再生（v1 台帳ハンドルを返す） | [AUDIO_PLAY](../Reference/AUDIO_PLAY.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_CTL` | 式中関数 | 再生制御（停止／音量／シーク／フェード） | [AUDIO_CTL](../Reference/AUDIO_CTL.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_BUS` | 式中関数 | バスの音量／ミュート／全停止 | [AUDIO_BUS](../Reference/AUDIO_BUS.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_DUCK` | 式中関数 | バス間ダッキング規則の設定 | [AUDIO_DUCK](../Reference/AUDIO_DUCK.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_QUERY` | 式中関数 | 再生インスタンスの状態照会 | [AUDIO_QUERY](../Reference/AUDIO_QUERY.md) |
| ![](../assets/images/IconSK.webp) `AUDIO_BUS_QUERY` | 式中関数 | バスの状態照会 | [AUDIO_BUS_QUERY](../Reference/AUDIO_BUS_QUERY.md) |

---

### ![](../assets/images/IconSK.webp)エラー処理イベント（SK専用）
!!! summary ""

    `BEFORE_THROW` と `BEFORE_ERROR` の2つのイベント関数を追加し、スクリプトレベルのエラー処理能力を提供する。

    - **`BEFORE_THROW`**：`THROW` 命令で例外がスローされる前に呼び出し、スクリプトによる例外のインターセプトと処理を許可
    - **`BEFORE_ERROR`**：任意のエラーが最初に発生した時に呼び出し、統一的なエラー処理フックを提供
    - イベント関数が存在する場合、例外のスローが遅延され、スクリプトはクリーンアップやリカバリ操作を行うことが可能
    - 再帰呼び出し防止：イベント関数内で再度エラーが発生した場合、イベントは再トリガーされず直接処理される

### ![](../assets/images/IconSK.webp)関数呼び出しパラメータ安全性最適化
!!! summary ""

    原版の関数呼び出し体系の三層安全性欠陥を系統的に修正。

    - **ConvertArg 多余パラメータ静默破棄**：原版では引数過多でエラー、Skia版は循環で自然に無視（CALLSTR系の実行時解析と整合）
    - **TRYCALL 安全網**：原版では `ConvertArg` 失敗時に `TRYCALL` もクラッシュ、Skia版は `isTry` フラグで `JumpToEndCatch`（`CALLS_Instruction` と整合）
    - **CALLSTR 実行時関数反射**：関数名+パラメータの実行時文字列解析をサポート、`CALLFORM` は関数名のみ実行時構築でパラメータ指定不可の制限を突破
    - 詳細は [CALL](../Reference/CALL.md)、[TRYCALL](../Reference/TRY.md)、[CALLSTR](../Reference/CALLSTR.md) を参照

### ![](../assets/images/IconSK.webp)SkiaSharpレンダリングエンジン { #skia-sharp }
!!! summary ""

    GDI+に代わりSkiaSharpをレンダリングエンジンとして採用。クロスプラットフォーム対応、GPU高速レンダリングを提供する。

    - **OpenGL ハードウェア加速**：自動検出 + 実行時降格
    - **CPU ソフトウェアレンダリング**：互換性最高
    - **Auto モード**：OpenGL優先、失敗時CPU降格
    - **SRGB 色空間修正**：SkiaSharpのデフォルト色空間による画面暗化を修正
    - **GDI フォントフォールバック**：MS Gothic等の光栅フォントはGDIレンダリングパスを保留
    - **スマートフォントフォールバック**：セリフ/サンセリフ分類フォールバック、CJK全域カバー

### ![](../assets/images/IconSK.webp)遅延読み込み機構
!!! summary ""

    ERBファイルを関数呼び出し時に動的にロードする仕組み。起動時の全量読み込みを回避し、必要な関数のみをオンデマンドで読み込む。

    - 関数→ファイルのマッピングテーブルを構築
    - `CALL`時に未ロードの関数があれば該当ERBファイルをロード
    - 大規模ゲームの起動時間を大幅に短縮
    - 遅延テーブルはファイル単位のバージョン（ディスク mtime／`game.pak` 内エントリ version）で管理し、変更されたファイルのみ再読み込み（v21.0+：重複チェック O(1) 化、`ERB/` のパック内包に対応）

### ![](../assets/images/IconSK.webp)全画面モード (F11)
!!! summary ""

    F11キーでフルスクリーン表示に切り替え。ボーダーレス最大化で現在のディスプレイを満たし、タスクバー／スタートメニュー領域を覆うが、ウィンドウは最前面に固定されない（Alt-Tab や他のウィンドウのクリックでゲームの上に正常に出られる；Skiav19.0.1+）。マウスを上部に移動するとツールバーが自動表示される。

### ![](../assets/images/IconEE.webp)![](../assets/images/IconSK.webp)オーディオ処理 (SoundTouch)
!!! summary ""

    EEのオーディオ機能にSoundTouchライブラリを統合し、テンポ・ピッチ変更をサポート。

    - 音声のテンポ変更（速度変更、ピッチ保持）
    - 音声のピッチ変更（音程変更、速度保持）
    - リアルタイム変換再生

### ![](../assets/images/IconSK.webp)EWP オーディオ v1（AudioLedger v2）
!!! summary ""

    EWP ホスト（`--ewp`）の音声面を v1 台帳へ拡張。ERB から `AUDIO_*` の 6 関数で制御でき、FE 未接続時はエンジン内で完結する。

    - **台帳**：単調ハンドル（セッション内で再利用しない／0＝拒否）、8 状態＋終態保持、`priority`／`steal:none`／`maxVoices`／`maxInstances` の准入と強奪（`stolenBy`）
    - **バス**：`master`／`bgm`／`se`／`voice` の音量・ミュート・全停止。duck は複数源の min を採り、既定の `voice→bgm` −12 dB は `audio.bus` cap 時のみ
    - **遷移**：`fadeIn`／`crossfade`／`seek`／`if_changed`。再接続時は `audio.sync` で全量再構築（≤128 KiB）
    - v0.2 セッションでは fail-closed（旧チャンネルへは戻さない）
    - 詳細：[AUDIO_PLAY](../Reference/AUDIO_PLAY.md) ほか 6 ページ（v16.6.13）

### ![](../assets/images/IconSK.webp)SELECTCASE コンパイル時ジャンプテーブル最適化
!!! summary ""

    コンパイル時に `Dictionary<long/string/double, InstructionLine>` ジャンプテーブルを構築し、SELECTCASEのO(n)線形スキャンをO(1)ハッシュルックアップに最適化。

    - `SelectCaseJumpTable` コアクラス：コンパイル時ジャンプテーブル構築
    - 整数・文字列・浮動小数点の3種類のキータイプをサポート
    - カンマ区切りのCASE定数リストをサポート（`CASE 1, 2, 3`）
    - 定数式に畳み込み可能な純関数式をサポート（例：`CASE ABS(3)`、`CASE TOINT("123")`）
    - 重複値の処理はFIFO戦略を採用：最初に出現した分岐を保持し、以降の重複はwarningを出力してスキップ
    - 最適化不可能なCASE（TO/IS/非定数/副作用関数などを含む）は自動的に線形スキャンにフォールバック
    - 既存のFALLTHROUGHセマンティクスとの互換性

### ![](../assets/images/IconSK.webp)画像リソース管理再構築
!!! summary ""

    画像リソース管理を全面的に再設計。

    - **SharedBitmapCache**：グローバルビットマッププール（**256 MB ハードバイト予算の LRU**、v16.6.14）+ ConstImage軽量シェル（filepathのみ記録、SKBitmapを保持しない）
    - **AnimSpriteCache**：アニメーション精霊LRUキャッシュ（max 6 ＋ **256 MB フレームバイト予算**、v16.6.14）、超過時Evictでフレームデータ解放、再アクセス時に再デコード
    - **SpriteAnime最適化**：同一ファイルの重複デコードによるメモリ爆発を修正
    - **遅延読み込みインデックス**：CSVプリロードはメモリ辞書インデックスのみ構築（v17.4 で SQLite :memory: から `Dictionary` へ変更、行順は旧 `ORDER BY FrameIndex` と等価）、画像データは0バイト、初回レンダリング時にデコード
    - **リソースパック**：`resources.pak` 単一ファイルコンテナ。立ち絵／表情／差分／背景と画像 CSV を 1 つの ZIP に収めて同梱する。ディスク上の同名ファイルが優先でパックは欠落分のみ補完。インデックスモードは `RandomAccess` 直読み（幅高さ 0 I/O）、インデックス欠落／破損時は `ZipArchive` へ自動退化。`ERATW_FORCE_PAK=1` でパック強制参照。v21.0+：同じ仕組みを `game.pak` に拡張し、`ERB/` と `bad/` もパック内包できる（v2 インデックスのエントリ version により遅延読み込みテーブルは変更ファイルのみ再読み込み、`LOADTEXT` はディスク未命中時にパックへフォールバック）
    - **DIV レンダリング最適化**：ヒットテストO(1)定位 + Y軸プレフィルタリング
    - **ToolTip防遮蔽**：画面端で自動反転

---

### ![](../assets/images/IconSK.webp)外部フロントエンドプロトコル（EWP）
!!! summary ""

    Emuera をイベントストリームホストとして動作させ、外部フロントエンド（Godot／ブラウザ／AI エージェント／ダム端末）から駆動する。

    - **`--ewp` ホスト**：stdio または TCP（`--ewp-port`）の二伝送。MessagePack が既定エンコード（`--ewp-json` で JSON-Lines デバッグ形態に切替）
    - **イベント語彙**：`legacy.line`（単調行 ID）／`legacy.clear`／`input.request`↔`input.submit`（reqId＋世代検証）／`frame.commit`／`snapshot.full`（再接続時再構築）／`sprite.*`／`overlay.island`／`pixel.frame`（オフスクリーン全面 PNG）／`channel.*`（スクリプト側 `UI_CHANNEL_*` マクロ境界）
    - **交渉**：`hello` が caps とグリッド基準（cellW/cellH/lineH/font）を通知、フロントエンドは `hello.ok` でビューポートとピクセルモードを返す
    - **バックプレッシャ**：クレジット窓（未 ack フレーム上限）で送信を停止しつつスクリプトは継続。ピクセルストリーム過負荷時はフレームを捨ててブロックしない
    - **実行時スプライトスナップショット（v0.3）**：`sprite.req` → `sprite.data`（PNG）／`sprite.data.fail`、`sprite.set.rev` と `snapshot.full.sprites[].rev` が不変スナップショットを識別。FE が `hello.ok` で `sprite.export` cap を宣言した場合のみ提供され、未宣言なら `sprite.req` は無視される。`sys.title` はタイトルへ戻しスナップショットキャッシュを破棄。`hello.proto=EWP/0.3`（コマンド面は v0.2 と同形）。アニメスプライトは `anim{count,delays}` のフレーム表を伴い（v16.6.11）、`sprite.req` の負 rev（`frame = -rev-1`）でフレーム単位に取得できる。`div.children` の子画像も同形（v16.6.12）。**CBG 合成スナップショット**（v16.6.15）：cap `bg` により `bg.set`／`bg.data`／`bg.fail`／`bg.clear`、FE→VM `bg.req`（rev 指定の再取得）、`legacy.textbgc` グローバル背景色イベント、`sys.state.bg`／`snapshot.full.bg` の加法フィールドを提供。スナップショットは「背景色クリア＋SETBGIMAGE ベイク層＋CBG」のみで、テキスト行・行内 `escapedParts`・`SETIMAGELAYER` 層は含まない（EWP のセマンティックイベントが担う）。
    - **実行時スプライト失効（v17.1）**：`sprite.invalidate{texture|all,rev}`。`rev` は失効水位で、失効した rev は `sprite.data.fail{code:"expired"}` を返す
    - **ボタン面（v17.2）**：`legacy.spans` 内の加法で `kind:"button"{start,end,x,advance,value[,title]}` を発行（トップレベルと div 子要素。div 子要素は `y`／`depth` 付き、`x` は内容枠基準）——HTML `<button value>` の値がフロントエンドへ直接届く
    - **再描画タイミング（v17.2）**：`REDRAW 0` 中の legacy 行／クリアイベントはネイティブ再描画点で一括放出（バルブ 4096 件・16 MB）。`--ewp`／`--ewp-headless` は `Config.FPS` のスロットルを受けない
    - **移行ゼロ**：旧 ERB の出力は全て legacy チャンネルへ流れ、スクリプト改変不要。チャンネルマクロはフック非搭載エンジンでは空展開

### ![](../assets/images/IconSK.webp)AnalysisMode コンパイル検査（Skiav20.1+）
!!! summary ""

    `Emuera.exe --ExeDir <dir> <対象.ERB>...` で指定した `.ERB` ファイル（1～複数）のみをコンパイル検査し、診断を `<ExeDir>\Analysis.log` と stdout へ出力して自動終了する（ダイアログなし・キー待ちなし）。

    - **`--analysis-all`**：`<ExeDir>\ERB` 配下の全 `.erb` を固定再帰で検査する明示的な全量スイッチ（`SEARCH SUBFOLDERS` に左右されない）。ディレクトリ位置引数は拒否（stderr＋`rc=2`）
    - **二段階**：まず全 `.erb` のラベル骨組みを収集（遅延ロード表の読み書きなし・関数本体 AST なし）、`Initialized=true` 後に対象ファイルの全関数本体のみを解析。`DebugMode=true` を強制し `[IF_DEBUG]`／`;#;` も検査対象
    - **診断形式**：`警告Lv{level}:{file}:第{line}行:{mes}`／`错误:{file}:第{line}行:{mes}`、stdout 末尾 `ANALYSIS_RESULT: targets=… lv1=… lv2=… lv3=… errors=… rc=… elapsed_ms=…`、終了コード `0`（Lv2/Lv3/errors なし）／`1`（あり）／`2`（引数・初期化の致命的エラー）
    - 詳細は [CLI と解析モード](../EMEE/CLI_debug_analysis.md) を参照

---

## 定数・変数 { #variables }

### ![](../assets/images/IconSK.webp)浮動小数点数（Float型）サポート
!!! summary ""

    ERABASICに浮動小数点数（Float型）のサポートを追加。EM+EEや原版Emueraは整数のみ対応。

    - `Float`型変数：`RESULTF`、`LOCALF`、`ARGF`など
    - `#DIMF` 浮動小数点変数宣言
    - `#FUNCTIONF` 浮動小数点戻り値関数
    - FORM構文拡張：`{浮動小数点式}` で浮動小数点→文字列変換、`{式,桁数}` で桁埋め対応
    - **FORM構文拡張（Skiav19／FRM-1）**：`{}` と `%…%` がどちらも任意の式を受け付け、式の静的型で formatter を振り分ける（`{}` 第一標準、`%…%` 互換フォールバック；原版Emueraは `{数値}`／`%文字列%` のみ）
    - 整数と浮動小数点の自動キャスト
    - キャラクター浮動小数点変数：CharacterData中 dataFloat/dataFloatArray/dataFloatArray2D
    - アーカイブ双精度サポート
    - 浮動小数点型変換関数：`TOSTRF`（浮動小数点→文字列）、`TOFLOAT`（文字列→浮動小数点）、`TOINT` 拡張（浮動小数点→整数切り捨て）

!!! warning "注意"

    Float型はSkia版でのみ利用可能。EM+EEや原版EmueraのERBスクリプトではコンパイルエラーになる。

!!! info "API"

    | 関数 | 引数 | 戻り値 | 説明 |
    |------|------|--------|------|
    | ![](../assets/images/IconSK.webp) `TOSTRF` | `float`{, `option`} | `string` | 浮動小数点→文字列；`option` はC#書式指定文字列（例：`"F2"`、`"E"`）、省略時はデフォルト書式 |
    | ![](../assets/images/IconSK.webp) `TOFLOAT` | `string` | `float` | 文字列→浮動小数点；解析失敗時は0.0を返す |
    | ![](../assets/images/IconSK.webp) `TOINT`（拡張） | `float` | `int` | 浮動小数点→整数、直接切り捨て（丸めなし） |

### ![](../assets/images/IconSK.webp)定数表（CONSTTABLE）
!!! summary ""

    `#DIM` / `#DIMS` / `#DIMF` に `CONSTTABLE`（別名 `常数表` / `常数数组`）を付けると、値と次元名を同名ファイルから読み込む。インライン初期値は不要。

    - 1 次元表：`[登録番号, 登録名, 値]`
    - 2 次元表：`@1` / `@2` を (2,1) と (1,2) に置き、縦横の登録番号・登録名と値域を決める
    - 値表の探索：`CSV/<名称>.csv`（主表）→ `CSV/<名称>.erd` → `ERB/**/<名称>.ERD`（補助）。主表が欠落・寸法不一致なら次の候補へ
    - 名称添字（`配列:名前`）は `USE ERD` に依存しない。同名 `.als` の別名も自動読込
    - 宣言はサイズ必須・インライン初期値禁止・ERH のみ。`#DIMF CHARADATA` は拒否

!!! warning "注意"

    2 次元表の `@1` / `@2` は必ず (2,1) と (1,2) に置く。位置が違う表は 2 次元表として扱われない。

### ![](../assets/images/IconSK.webp)1 次元組み込み配列の宣言長保証
!!! summary ""

    バイナリセーブの書き込み長と読み込み後の配列長を `max(実行時長, VariableSize.CSV 宣言長)` に変更。短い旧セーブを読んだ後も、宣言範囲内の要素（例：ITEM:1165）がセーブから欠落しない。

### ![](../assets/images/IconSK.webp)VARIADIC 可変長引数
!!! summary ""

    関数引数宣言で `VARIADIC ARG/ARGS/ARGF` による可変長引数をサポート。

!!! info "API"

    ``` { #language-erbapi }
    @FUNC_NAME(VARIADIC ARG:0)
    @FUNC_NAME(VARIADIC ARGS:0)
    @FUNC_NAME(VARIADIC ARGF:0)
    ```

    - `ARGLEN()` 内部関数で可変長引数の数を取得
    - Int/String/Float 三種類の可変長引数タイプをサポート
    - Int→Float 暗黙変換対応

!!! example "例"

    ``` { #language-erb title="MAIN.ERB" }
    @MY_FUNC(VARIADIC ARG:0)
    REPEAT ARGLEN()
        PRINTVL ARG:COUNT
    REND
    ```

### ![](../assets/images/IconSK.webp)参照パラメータ（REF/OUT）
!!! summary ""

    EM+EEの配列参照（`#DIM REF`）を拡張し、要素参照とOUT パラメータを追加。

    - 要素参照：`#REF X` / `#REFS X` / `#REFF X` — ターゲット配列変数の特定インデックス位置にバインド（EM+EEは配列全体のみ）
    - OUT パラメータ：`#DIM OUT X` / `#DIMS OUT X` / `#DIMF OUT X` — 省略可能な要素参照（省略時は書き込み破棄）

!!! warning "注意"

    詳細は[変数宣言チュートリアル](../tutorial/variable-declaration.md#ref)を参照。

### ![](../assets/images/IconSK.webp)ExecutionContext スタック式関数コンテキスト { #executioncontext }
!!! summary ""

    各関数呼び出しで独立した `ExecutionContext` を作成し、ARG 系変数の再帰上書き汚染を修正。

    - 上游（emuera.em）では `VariableLocal` 辞書で関数名（subKey）ごとに ARG/LOCAL を管理しており、異なる関数は独立した配列を持つ。LOCAL は静的組み込み私有変数として同一関数の呼び出しを跨いで共有されるが、ARG は動的組み込み私有変数でありながら、同じ関数の再帰呼び出し時は subKey が同じため各レベルが同じ配列を共有し上書きされる問題があった
    - Skia版では `ExecutionContext` スタックにより、`ARG` 系が呼び出しごとに独立した `ArgIntegers`/`ArgStrings`/`ArgFloats` 配列を持つ。`LOCAL/LOCALS/LOCALF` はトークン固有の永続配列を使い、同一関数の呼び出しを跨いで保持される（Skiav18.0.2 で修正）
    - `IntoFunction()` で PushContext、`Return()` で PopContext + Dispose
    - `#DIM DYNAMIC` 変数の ScopeIn/ScopeOut 管理に加えて、ExecutionContext が ARG 系の追加隔離層を提供
    - **重要な違い**：`DYNAMIC` は `#DIM` で宣言されたプライベート変数のみを保護し、ARG などの組み込み変数は保護しない。オリジナルエンジンでは `#DIM DYNAMIC` を使用しても、再帰時に ARG:0 は上書きされる。Skia版の ExecutionContext はこの ARG 再帰問題を根本的に解決する。LOCAL 系は静的セマンティクス（関数ラベルごとに跨呼び出し保持）を維持する。詳細は [変数宣言チュートリアル — オリジナルエンジンのARG再帰トラップ](../tutorial/variable-declaration.md#arg)

### ![](../assets/images/IconSK.webp)SparseArray\<T> 疎配列ストレージ
!!! summary ""

    大添字配列のメモリ効率を最適化。`SparseArray<T>` で未使用インデックスのメモリを消費しない。

### ![](../assets/images/IconSK.webp)SafeArithmetic 安全演算
!!! summary ""

    オーバーフロー保護。静的オーバーフローを防止し、演算結果が型の範囲を超えないようにする。

!!! info "API"

    Skia版では、通常の算術演算子（`+`、`-`、`*`、単項`-`）が`SafeArithmetic`によりオーバーフロー保護されています。オーバーフロー時は警告を出力し、`Long.MaxValue`または`Long.MinValue`にクランプされます。

    ラップアラウンド（折り返し）動作が必要な場面（ハッシュ計算など）のために、UNCHECKED系式中関数を提供します：

    | 関数 | 対応演算 | 説明 |
    |:---|:---|:---|
    | `UNCHECKED_ADD(a, b)` | `a + b` | 加算のラップアラウンド |
    | `UNCHECKED_SUB(a, b)` | `a - b` | 減算のラップアラウンド |
    | `UNCHECKED_MUL(a, b)` | `a * b` | 乗算のラップアラウンド |
    | `UNCHECKED_NEG(a)` | `-a` | 符号反転のラップアラウンド |

    詳細は[UNCHECKED](../Reference/UNCHECKED.md)を参照してください。

---

## 仕様が変更された命令・式中関数 { #changed-commands }

### ![](../assets/images/IconSK.webp)`RAND` エントリーセーフガード（v12.2.0）
!!! summary ""

    RAND 乱数の引数不正時にポップアップでスクリプトを中断しなくなり、エントリーでのクランプに変更。互換モード RAND の正規化戦略に準拠。

!!! info "API"

    ``` { #language-erbapi }
    int RAND:n
    int RAND max
    int RAND min, max
    ```

    | 呼び出し形式 | 引数不正 | EM+EE | Skia版 |
    |:---|:---|:---|:---|
    | `RAND:n` | `n ≤ 0` | ポップアップで中断 | `0` を返す |
    | `RAND(max)` / `RAND(min,max)` | `max ≤ min` | ポップアップで中断 | 下限 `min` を返す |
    | 浮動小数点引数（例：`RAND(0.5, 1.0)`） | `max ≤ min` | ポップアップで中断 | 下限 `min` を返す |

!!! hint "ヒント"

    引数不正の初回トリガー時のみコンソールへエラー色の警告を一度出力し（デバッグモードではデバッグウインドウにも出力）、以降は警告なしでクランプしてループ呼び出し時のスパムを防止。エラー表示で確率ロジックの異常を検出していたスクリプトは、デバッグウインドウでの警告出力確認に置き換えてください。

### ![](../assets/images/IconSK.webp)CanReturnFloat 動的戻り値型

!!! summary ""

    POWER/SQRT/ABS等の数学関数が引数型に応じてIntegerまたはFloatを動的に返すよう変更。従来は常にIntegerを返していたため、Float引数での演算結果が暗黙に切り捨てられていた。

    - **コンパイル時型推論**：`GetEraType()`が引数にFloat型があるかをチェック、Float引数があれば`EraType.Float`を返す
    - **実行時分派**：`GetReturnValue()`が`HasFloatArg`で実際の戻り値を`SingleFloatTerm`/`SingleLongTerm`に分派
    - **設計制約**：`ReturnType`を直接`Float`に設定すると、整数引数の呼び出し（`POWER(2,32)-1`等）がコンパイル時にFloatと判定され、`%`演算エラーや`#FUNCTION`型不一致等の回帰エラーが発生するため、`CanReturnFloat`プロパティによる動的解決を採用

!!! info "対象関数"

    | 関数 | CanReturnFloat | 備考 |
    |:---|:---|:---|
    | `POWER`, `ABS`, `SQRT`, `CBRT` | ✅ | HasFloatArg分派 |
    | `LOG`, `EXP`, `SIGN` | ✅ | HasFloatArg分派 |
    | `LIMIT` | ✅ | HasFloatArg分派 |
    | `MAX`, `MIN` | ✅ | HasFloatArg分派 |
    | `SIN`, `COS`, `TAN`, `ASIN`, `ACOS`, `ATAN` | ✅ | HasFloatArg分派 |
    | `FLOOR`, `CEIL`, `ROUND` | ✅ | HasFloatArg分派 |
    | `RAND` | ❌ | GetIntValueは整数乱数、GetFloatValueは独立実装 |

!!! example "例"

    ``` { #language-erb title="ERB" }
    ; Integer引数 → Integer戻り値
    PRINTFORML POWER(2, 32) - 1    ; → 4294967295（Integer）

    ; Float引数 → Float戻り値
    PRINTFORML POWER(1.1, 6) * 200  ; → 354.3122（Float演算）

    ; 従来の問題（修正前）
    ; 200 * POWER(1.1, 6) → 200（Int×Int分派で切り捨て）
    ```

### ![](../assets/images/IconSK.webp)Float型エラーメッセージ修正

!!! summary ""

    Float型追加に伴うエラーメッセージの修正。元エンジンはInteger/String二分法のエラーメッセージを使用していたため、Float型関連のエラーが「文字列型」または「整数型」と誤報されていた。

    - `#FUNCTION`/`#FUNCTIONS`関数の戻り値型チェック：Float返却時の誤報を修正
    - 関数引数型変換：Float→Integer変換時の誤報を修正
    - 変数代入型チェック：Float変数へのString代入、Integer変数へのFloat代入時の誤報を修正
    - 新規エラーメッセージ8件を追加（日/中/英三言語対応）

!!! info "追加エラーメッセージ"

    | メッセージキー | 意味 |
    |:---|:---|
    | `ReturnfFloatInIntFunc` | `#FUNCTION`関数がFloat型を返した |
    | `ReturnfFloatInStrFunc` | `#FUNCTIONS`関数がFloat型を返した |
    | `CanNotConvertFloatToInt` | 関数引数をFloat型からInteger型に変換できない |
    | `ArgIsNotFloat` | 関数引数が浮動小数点数ではない |
    | `ArgIsNotFloatVar` | 関数引数が浮動小数点型変数ではない |
    | `ArgIsNotFloatArray` | 関数引数が浮動小数点型配列変数ではない |
    | `SetStrToFloat` | 浮動小数点型変数に文字列型を代入しようとした |
    | `SetFloatToInt` | 整数型変数に浮動小数点型を代入しようとした |

### ![](../assets/images/IconSK.webp)ALS別名システム拡張

!!! summary ""

    ALS（別名）システムをシステム変数のみからユーザー定義変数にも対応するよう拡張し、多対1マッピング制限を修正。

    - **ERDシステム ALS対応**：`#DIM`で宣言されたユーザー変数が`.als`ファイルで列挙別名を定義可能に
      - 使用法：`CSV/BUFF.csv`の横に`CSV/BUFF.als`を配置、書式は`index,別名`
      - 多次元変数のALSファイル命名はERDと同一（例：`BUFF@1.als`）
      - 別名はCSV内の同名定義を上書きしない（CSV優先）
    - **多対1マッピング**：複数の別名を同じindexにマッピング可能
      - 原版制限：`loadAliases()`が`HashSet<int>`でindex一意性をチェック、重複時にエラーでスキップ
      - Skia版：別名名称の一意性チェックに変更、多別名→同一indexを許可
    - **重複チェックは変数ドメイン単位（v16.1）**：異なるユーザー定義変数の `.als` で同名別名を使用可能。同一変数ドメイン内の重複は従来どおりスキップ。修正前は全ユーザー変数が単一のグローバル別名表を共有し、ドメイン跨ぎの同名で「別名は既に定義されています」と誤警告していた。

!!! info "API"

    ``` { #language-erbapi }
    ; CSV/BUFF.csv
    1,気力
    2,体力

    ; CSV/BUFF.als
    1,气力    ; BUFF:X:气力 → BUFF:X:1
    2,體力    ; BUFF:X:體力 → BUFF:X:2
    1,精力    ; 多対1：BUFF:X:精力 → BUFF:X:1
    ```

!!! example "例"

    ``` { #language-erb title="ERB" }
    ; ユーザー定義変数（DIM.ERH）
    #DIM CHARADATA SAVEDATA BUFF, 50

    ; CSV列挙名の使用
    PRINTV BUFF:MASTER:気力    ; → BUFF:MASTER:1

    ; ALS別名の使用
    PRINTV BUFF:MASTER:气力    ; → BUFF:MASTER:1（.als別名経由）
    PRINTV BUFF:MASTER:精力    ; → BUFF:MASTER:1（多対1マッピング）
    ```

### ![](../assets/images/IconSK.webp)`GETDISPLAYLINE` 負数逆順インデックス
!!! summary ""

    `GETDISPLAYLINE` が負数引数に対応しました。負数は下からの逆順インデックスを示します：`-1` = 最後の行、`-2` = 下から2番目の行、など。範囲外の場合は空文字列を返します。

!!! info "API"

    ``` { #language-erbapi }
    string GETDISPLAYLINE lineNumber
    ```

    | 引数 | EM+EE | Skia版 |
    |:---|:---|:---|
    | 正数 | 上からインデックス（0=最初の行） | 同左 |
    | 負数 | 空文字列を返す | 下から逆順インデックス（-1=最後の行） |

!!! hint "ヒント"

    `LINECOUNT` は論理行数、`GETDISPLAYLINE` は表示行インデックスであり、両者は整合しない場合があります。負数インデックスで下から直接カウントすることで、`GETDISPLAYLINE(LINECOUNT - 1)` の不整合を回避できます。

### ![](../assets/images/IconSK.webp) T プレフィックス INPUT 命令の NF サフィックス変体
!!! summary ""

    TINPUT/TINPUTS/TONEINPUT/TONEINPUTS に NF（NoFocus）サフィックス変体を追加：`TINPUTNF`/`TINPUTSNF`/`TONEINPUTNF`/`TONEINPUTSNF`。
    元の命令と完全に同じパラメータと戻り値だが、下への強制スクロールを行わない点のみ異なる。
    入力待ち中のユーザーのフリースクロールを許可する。

!!! info "API"

    ``` { #language-erbapi }
    TINPUTNF time, {defaultvalue}, {cancelvalue}, {cancelform}
    TINPUTSNF time, {defaultstring}, {cancelvalue}, {cancelform}
    TONEINPUTNF time, {defaultvalue}, {cancelvalue}, {cancelform}
    TONEINPUTSNF time, {defaultstring}, {cancelvalue}, {cancelform}
    ```

    **NF サフィックスのセマンティクス**：`WaitInput` ではなく `WaitInputNoFocus` 状態に入り、`ApplyTextBoxChanges()` を呼び出さず、ボタン ハイライト/Tooltip 機能を保持する。

### ![](../assets/images/IconSK.webp) モーダルダイアログ表示中の入力タイムアウト延期
!!! summary ""

    制限時間付き入力（`TINPUT`／`TINPUTS`／`TINPUTNF` など）の待機中にモーダルダイアログ（ログのコピー、ファイル保存／読み直し、確認メッセージ、設定、ホットキー通知）を開くと、タイムアウトの計測を**一時停止**し、閉じた後に満了まで再計測する。ダイアログの背後で既定値が入力されてスクリプトが進むことはない。
    `DisplayTime` のカウントダウンはモーダル中は満了値で凍結。ウィンドウを持たないホスト（EWP／Headless／CliDebug）では挙動不変。

### ![](../assets/images/IconSK.webp)`CBGSETSPRITE`の拡張パラメータ
!!! summary ""

    CBGSETSPRITEに4つの拡張パラメータを追加。スプライトの縮尺・透明度・カラーマトリクスを指定可能に。

!!! info "API"

    ``` { #language-erbapi }
    CBGSETSPRITE imgName, x, y, zdepth
    CBGSETSPRITE imgName, x, y, zdepth, width, height, opacity, colorMatrix
    ```

    **Skia版拡張パラメータ**（第5引数目以降）：

    - `width`, `height`（省略可）：スプライトの描画サイズ。指定しない場合は元のサイズ。
    - `opacity`（省略可，デフォルト`255`）：不透明度。0=完全透明、255=完全不透明。
    - `colorMatrix`（省略可）：`ref int[]`型。4×5カラーマトリクス（20要素）。

### ![](../assets/images/IconSK.webp)`GCREATEFROMFILE`の`isRelative`パラメータ
!!! summary ""

    GCREATEFROMFILEに省略可能な第三引数を追加。`1`に設定すると、`filePath`をプログラムディレクトリではなく現在の作業ディレクトリからの相対パスとして解釈する。絶対パスが指定された場合、このパラメータは無視される。

!!! info "API"

    ``` { #language-erbapi }
    int GCREATEFROMFILE gID, filePath{, isRelative}
    ```

!!! warning "注意"

    EM+EEのGCREATEFROMFILEにも第三引数が存在するが、意味が異なる。EM+EEでは「Emueraからの相対パス」を意味し、Skia版では「現在の作業ディレクトリからの相対パス」を意味する。

### ![](../assets/images/IconSK.webp)`SPRITECREATE`のオフセット・ターゲットサイズパラメータ
!!! summary ""

    SPRITECREATEに4つの拡張パラメータを追加。スプライトの描画オフセットとターゲットサイズ（拡大・縮小）を指定可能に。

!!! info "API"

    ``` { #language-erbapi }
    int SPRITECREATE spriteName, gID
    int SPRITECREATE spriteName, gID, x, y, width, height
    int SPRITECREATE spriteName, gID, x, y, width, height, posX, posY
    int SPRITECREATE spriteName, gID, x, y, width, height, posX, posY, destWidth, destHeight
    ```

    **Skia版拡張パラメータ**（第7引数目以降）：

    - `posX`, `posY`（省略可，デフォルト`0`）：スプライトの描画オフセット。
    - `destWidth`, `destHeight`（省略可，デフォルトはソース矩形と同じサイズ）：スプライトの描画先サイズ。負の値は絶対値として処理される。

### ![](../assets/images/IconSK.webp)`SETBGIMAGE` パラメータ解析の修正
!!! summary ""

    `resourceName` パラメータの解析方式を `FORM_STR_ANY` から型付き文字列式に変更。変数引数がリテラル文字列として扱われるバグを修正。詳細は[BACKGROUND](../Reference/BACKGROUND.md)を参照。

### ![](../assets/images/IconSK.webp)`HTML_PRINT`の`display`属性（DotNet同期）
!!! summary ""

    `<img>`タグに`display`属性を追加。`<div>`タグの`display`属性を拡張。

    - `<img display="relative">`（デフォルト）：相対位置
    - `<img display="absolute-lefttop">`：左上角絶対位置
    - `<img display="absolute-leftbottom">`：左下角絶対位置
    - `<img xpos="N">`：絶対位置指定時のX座標
    - `<div display="absolute-lefttop">` / `<div display="absolute-leftbottom">`：拡張対応
    - `<div display="row">`：横並びコンテナ（Skiav20+。直接の子 `<div>` を左から右へ並べ、子ボックスの `xpos` は無視、`ypos` は保持）

### ![](../assets/images/IconSK.webp)`HTML_PRINT` の `<div>` ネストボックスレイアウト（Skiav20+）
!!! summary ""

    `<div>` はネストしたボックスツリー（1 回の `HTML_PRINT` 内で最大 4 層）を使え、文書フローに入る：

    - `height` 省略時は自動高さ（内容行高＋padding/border、子ブロックの視覚的下端（上下 `margin` 含む）と比較して大きい方）
    - 相対配置の最上位 div の視覚的な高さがアンカー行を超えると占有行（`max(1, ceil((ボックス高さ − 1) / 行高さ))`）が生じ、`LINECOUNT` に算入される。`CLEARLINE` は先に占有行を消費
    - `display='row'` 横並びコンテナ：直接の子 `<div>` を左から右へ並べ、`gap` が水平間隔を制御（左値 `gap.Left` のみ有効）
    - `margin` は外側余白（上下は占有行、左右は並びやボックス位置に影響）
    - 横並びの隣接兄弟ボックス（`gap=0`、水平 margin=0、縦区間が重なる）の間の縦線は 1 本の単幅線のみ；透明フォールバックは `Color.Transparent` の完全一致値のみ（`#00000000` などはフォールバックせず共有線は描かれない）
    - ネスト／row／占有／共有枠線の詳細は [HTML タグ構文](../tutorial/html-syntax.md#auto-height-block-placeholder)

### ![](../assets/images/IconSK.webp)`FONTSTYLE`の下線・取り消し線（DotNet同期）
!!! summary ""

    `FONTSTYLE`指令のビットマスクに下線と取り消し線を追加。

    - Underline = `8`：下線
    - Strikeout = `4`：取り消し線

### ![](../assets/images/IconSK.webp)`HTML_PRINT`の`<font>`タグ`size`属性
!!! summary ""

    `<font>`タグに`size`属性を追加し、フォントサイズ（ピクセル単位）の指定をサポート。

    - `size='24'` または `size='24px'`：ピクセル単位でフォントサイズを指定
    - 入れ子の`<font>`タグで外側のフォントサイズ設定を継承
    - 詳細は[HTML_PRINT](../Emuera/HTML_PRINT.md#font)を参照

!!! example "例"

    ``` { #language-erb }
    FONTSTYLE 8
    PRINTL このテキストには下線が引かれます
    FONTSTYLE 4
    PRINTL このテキストには取り消し線が引かれます
    FONTSTYLE 12
    PRINTL 下線+取り消し線
    ```

### ![](../assets/images/IconSK.webp)`HTML_PRINT`の`<font>`タグ`valign`属性
!!! summary ""

    `<font>`タグに`valign`属性を追加し、行内の異なるフォントサイズのテキストの垂直位置を制御します。

    - `valign='top'`（デフォルト）：テキストを上揃え
    - `valign='middle'`：テキストを垂直中央揃え
    - `valign='bottom'`：テキストを下揃え
    - ネスト時に外側の`valign`設定を継承
    - 詳細は [HTML_PRINT](../Emuera/HTML_PRINT.md#font) を参照

### ![](../assets/images/IconSK.webp)画像反転ロジック（DotNet同期）
!!! summary ""

    `SPRITECREATE`等で`destRect.Width`/`Height`に負値を指定すると自動的に画像が反転される。

    - 水平反転：`Width`に負値
    - 垂直反転：`Height`に負値
    - `canvas.Scale(sx, sy)` で実装、`SKColorFilter`付き反転レンダリングも対応

### ![](../assets/images/IconSK.webp)`EXISTVAR`の拡張
!!! summary ""

    `EXISTVAR`に第二引数を追加。第二引数が非0の場合、変数名の存在に加えてストレージセルの存在も確認する。

### ![](../assets/images/IconSK.webp)`INITRAND`/`DUMPRAND`の新乱数アルゴリズムとの分離
!!! summary ""

    `UseNewRandom`のチェックを削除し、`INITRAND`/`DUMPRAND`が常にMTRandomの状態を操作するように変更。

    - 原版では `UseNewRandom=true` の場合、`INITRAND`/`DUMPRAND` は警告を出力してスキップ
    - Skia版では直接 `InitRanddata()`/`DumpRanddata()` を呼び出し、`GetNextRand` に影響しない
    - 旧スクリプトの `DUMPRAND`/`RANDOMIZE`/`INITRAND` を用いたセーブハックが引き続き利用可能
    - **Skiav18.0.1 以降**：`DUMPRAND` が `RANDDATA` へ状態を書き戻すため、`DUMPRAND` → `INITRAND` のセーブ／復元が再び機能する。`UseNewRandom` の既定値は `true`（`setting.json` 欠落時も新乱数を使用）

### ![](../assets/images/IconSK.webp)`SETANIMETIMER`の命令化・`GETANIMETIMER`の追加
!!! summary ""

    EM+EEでは`SETANIMETIMER`は式中関数（`FunctionMethod`）として実装され、常に`1`を返す仕様でした。Skia版では命令（`AInstruction`）に再実装し、戻り値を持たない純粋な命令に変更しました。また、現在のタイマー値を取得する`GETANIMETIMER`式中関数を新規追加しました。

!!! info "API"

    ``` { #language-erbapi }
    SETANIMETIMER time
    int GETANIMETIMER
    ```

    | 項目 | EM+EE | Skia版 |
    |:---|:---|:---|
    | `SETANIMETIMER` | 式中関数（戻り値: 常に`1`） | 命令（戻り値なし） |
    | `GETANIMETIMER` | ❌ 存在しない | ✅ 式中関数（現在のタイマー値を返す） |

!!! warning "注意"

    EM+EEでは`SETANIMETIMER`を式中関数として呼び出すことができましたが、Skia版では命令のみ対応です。EM+EEのERBで`RESULT = SETANIMETIMER(100)`のような使い方をしている場合、Skia版ではコンパイルエラーになります。

### ![](../assets/images/Iconetc.webp)`BITMAP_CACHE_ENABLE`の命令化
!!! summary ""

    EM+EEでは`BITMAP_CACHE_ENABLE`は式中関数（`FunctionMethod`）として実装されていました。Skia版では命令（`AInstruction`）に再実装し、戻り値を持たない純粋な命令に変更しました。機能自体に変更はありません。

!!! info "API"

    ``` { #language-erbapi }
    BITMAP_CACHE_ENABLE flag
    ```

    | 項目 | EM+EE | Skia版 |
    |:---|:---|:---|
    | `BITMAP_CACHE_ENABLE` | 式中関数（戻り値あり） | 命令（戻り値なし） |

!!! warning "注意"

    EM+EEでは`BITMAP_CACHE_ENABLE`を式中関数として呼び出すことができましたが、Skia版では命令のみ対応です。

### ![](../assets/images/Icondotnet.webp)`SQL_CONNECTION_OPEN`のセキュリティ強化
!!! summary ""

    DotNet版で追加された便利関数`SQL_CONNECTION_OPEN`をSkia版に移植しましたが、DotNet版のパストラバーサル脆弱性とPRAGMA設定の問題を修正しています。

!!! info "API"

    ``` { #language-erbapi }
    SQL_CONNECTION_OPEN name
    ```

    | 項目 | DotNet版 | Skia版 |
    |:---|:---|:---|
    | PRAGMA設定 | `journal_mode = OFF; synchronous = OFF` | `journal_mode = WAL; synchronous = NORMAL` |
    | クラッシュ安全性 | ❌ データベース破損リスクあり | ✅ クラッシュ時もデータベース安全 |
    | `name`パス検証 | ❌ なし（パストラバーサル脆弱性） | ✅ 不正文字・`..`を検証 |
    | DB保存先 | `sav/temp_db/` | `sav/sql/` |

!!! warning "注意"

    `name`パラメータには不正文字と`..`の検証が行われる。ERBスクリプトが`sav/sql/`ディレクトリを突破することを防止する。DotNet版のERBで`SQL_CONNECTION_OPEN "../../etc/exploit"`のような呼び出しが可能だったが、Skia版では`CodeEE`が投げられる。

---

## 新規命令・式中関数 { #new-commands }

### ![](../assets/images/IconSK.webp)`SETIMAGELAYER`系 — 独立画像レイヤー
!!! summary ""

    独立画像レイヤーシステム。depth順の描画、透明度、カラーマトリクス、スクロール追従をサポート。CBG系と統一深度ソートパイプラインを共有。

    !!! info "統一深度レンダリングパイプライン"

        SETIMAGELAYER、CBG、escapedParts（divを含む）は同一の深度ソートシステムを共有する。3つの深度ソース（edepth + cbgList.zdepth + idepths）を統一降順リストにマージし、各深度レベルで以下の順序で描画する：ImageLayer → CBG → テキスト → escapedParts。

        **旧動作**：ImageLayerはStep 3で独立描画、escapedParts/divはStep 4で独立描画——2つの分離された深度システムであり、divは常にImageLayerの上にレンダリングされていた。

        **新動作**：SETIMAGELAYERのdepthがdivのdepthより大きい場合、ImageLayerをdivの上にレンダリング可能。

    !!! info "DrawingParam_ShapePositionShift オフセット"

        HTML img/shape/textには2–4pxのX軸オフセットがあるが、div背景とSETIMAGELAYERにはこのオフセットはない。

!!! info "API"

    ``` { #language-erbapi }
    SETIMAGELAYER spriteName, depth, x, y, width, height{, opacity, CM_ARRAY, followScroll}
    CLEARIMAGELAYER depth
    CLEARIMAGELAYER_ALL
    int EXISTSIMAGELAYER(depth)
    int GETLINEY(lineNo)
    ```

    - `depth`：レイヤーの深度。小さいほど手前に描画
    - `opacity`（省略可，デフォルト`255`）：不透明度
    - `CM_ARRAY`（省略可）：`ref int[]`型。4×5カラーマトリクス（20要素）
    - `followScroll`（省略可，デフォルト`0`）：`1`でテキストスクロールに追従
    - `GETLINEY`：指定行番号の物理Y座標を返す。SETIMAGELAYERレイヤーとテキストフローの配置合わせに使用

!!! example "例"

    ``` { #language-erb }
    ; レイヤーを設定
    SETIMAGELAYER "bg_sprite", 0, 100, 200, 300, 400, 200, CM, 1
    ; レイヤーの存在確認
    IF EXISTSIMAGELAYER(0)
        CLEARIMAGELAYER 0
    ENDIF
    ; 全レイヤーをクリア
    CLEARIMAGELAYER_ALL
    ```

!!! warning "注意"

    SETIMAGELAYERはSkia版でのみ利用可能。CBG系と統一深度ソートパイプラインを共有するが、レイヤーデータは独立管理される。

### ![](../assets/images/IconSK.webp)`CALLSTR`系 — 動的関数呼び出し
!!! summary ""

    文字列変数に格納された関数名を呼び出す。関数名を動的に切り替えることが可能。呼び出した関数で`RETURN`が実行された場合は`RESULT`にその引数が、終端に達した場合は`RESULT`に`0`が入る（`CALL`と同じ）。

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
    ; 存在チェック付き
    TRYCALLSTR funcName
    ```

### ![](../assets/images/IconSK.webp)`EVAL` / `EVALS` — 文字列式評価
!!! summary ""

    文字列として渡されたERB式を評価し、結果を返す。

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

### ![](../assets/images/IconSK.webp)`BITARRAY`系 — ビット配列操作
!!! summary ""

    整数配列をビット配列として操作する関数群。フラグ管理に最適。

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
    BITSET flags, 5       ; ビット5をセット
    PRINTVL BITGET(flags, 5)  ; → 1
    BITTOGGLE flags, 5    ; ビット5を反転
    ```

### ![](../assets/images/IconSK.webp)MAP拡張関数（6個追加）
!!! summary ""

    EM+EEのMAP関数（12個）を拡張し、計18個のMAP操作関数を提供。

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

### ![](../assets/images/IconSK.webp)数学関数拡張（三角関数・端数処理）
!!! summary ""

    EM+EEの数学関数に三角関数と端数処理関数を追加。Int版とFloat版の同名オーバーロードを提供。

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

### ![](../assets/images/IconSK.webp)`HTML_PRINTC` / `HTML_PRINTLC` — 右寄せ/左寄せHTML出力
!!! summary ""

    HTML文字列を右寄せまたは左寄せで出力する。非等幅フォントでもピクセル精度で整列可能。

!!! info "API"

    ``` { #language-erbapi }
    HTML_PRINTC htmlString {, cellWidth}
    HTML_PRINTLC htmlString {, cellWidth}
    ```

### ![](../assets/images/IconSK.webp)`SPRITECREATEFROMFILE` — ファイルからスプライト作成
!!! summary ""

    画像ファイルから直接スプライトを作成。Graphicsバッファ（GCREATE）を経由せずにスプライトを生成できる。

!!! info "API"

    ``` { #language-erbapi }
    int SPRITECREATEFROMFILE spriteName, filePath{, x, y, width, height}
    ```

### ![](../assets/images/Icondotnet.webp)`G_POLYGON`系 — 多角形描画
!!! summary ""

    DotNet版からの移植。多角形の描画・塗りつぶしを行う。SkiaSharpモードでのみ利用可能（GDIモードではCodeEE）。

!!! info "API"

    ``` { #language-erbapi }
    G_POLYGON_DRAW gID
    G_POLYGON_FILL gID
    G_POLYGON_POINT_ADD gID, x, y
    G_POLYGON_POINT_CLEAR gID
    ```

### ![](../assets/images/IconSK.webp)`TEXT_BGC_ON` / `TEXT_BGC_OFF` — テキスト背景色制御
!!! summary ""

    テキスト背景色の表示・非表示を制御。

!!! info "API"

    ``` { #language-erbapi }
    TEXT_BGC_ON
    TEXT_BGC_OFF
    ```

    - 塗り付き `div`（`color` 属性のアルファ値が 0 でない）内の行は `TEXT_BGC` の行背景を重ねて描画しない（Skiav19.0.1+。`color` 省略・アルファ値 0 の div と通常行は従来どおり）。詳細は [TEXT_BGC](../Reference/TEXT_BGC.md)

### ![](../assets/images/IconSK.webp)SQL パラメータ化クエリ
!!! summary ""

    SQL インジェクション防止のためのパラメータ化クエリ。

!!! info "API"

    ``` { #language-erbapi }
    string SQL_ESCAPE(str)
    SQL_P_EXECUTE_NONQUERY query, arg0, arg1, ...
    SQL_P_EXECUTE_READER query, arg0, arg1, ...
    long SQL_P_EXECUTE_SCALAR_LONG query, arg0, arg1, ...
    string SQL_P_EXECUTE_SCALAR_STRING query, arg0, arg1, ...
    float SQL_P_EXECUTE_SCALAR_FLOAT query, arg0, arg1, ...
    ```

    - `@0`, `@1`, ... プレースホルダによる安全なクエリ実行

### ![](../assets/images/IconSK.webp)`STRICT_FONT_FALLBACK` — 厳格フォントフォールバック
!!! summary ""

    厳格フォントフォールバックモードを有効にする。

---

## DotNet 同期機能 { #dotnet-sync }

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)GETCSVNOBY* 名前逆査
!!! summary ""

    NAME/NICKNAME/CALLNAME/MASTERNAMEからキャラクター番号を逆査。O(1)検索、未検出時は`-1`を返す。

!!! info "API"

    ``` { #language-erbapi }
    int GETCSVNOBYNAME(str)
    int GETCSVNOBYNICKNAME(str)
    int GETCSVNOBYCALLNAME(str)
    int GETCSVNOBYMASTERNAME(str)
    ```

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)`MATCHALL` / `MATCHALLEX` 全量検索
!!! summary ""

    配列の全量検索。DotNet版の指令形式から式中関数に再設計。RESULTを汚染しない。

!!! info "API"

    ``` { #language-erbapi }
    int MATCHALL(var, value{, beg, end{, outArr}})
    int MATCHALLEX("varName", value{, beg, end{, outArr}})
    ```

    - 戻り値：マッチ数
    - `outArr`（省略可）：マッチしたインデックスを格納する配列（0始まり）

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)Preload バイトレベルキャッシュ
!!! summary ""

    起動時にERB/CSVファイルをメモリにプリロード。`EraStreamReader.OpenOnCache()`でキャッシュから読み取り、ディスクIOを回避。コンパイル完了後は `Preload.ClearAndCompact()` でソースキャッシュを解放し（LOH 圧縮 GC を 1 回）、必要時にディスクから再読込する（v16.6.14。eraTW 実測：タイトル画面ワーキングセット 1.08 GB → 0.67 GB）。v21.0+：`lazyloading.cfg` の遅延ディレクトリは起動時プリロードから除外し、未キャッシュ分は初回参照時にディスクから読む。

### ![](../assets/images/Icondotnet.webp)![](../assets/images/IconSK.webp)Stopwatch 高精度計時
!!! summary ""

    `SpriteAnime`/`SpriteAnimated`のアニメーションフレーム計時を`DateTime.Now`から`Stopwatch.GetTimestamp()`に移行。システム時計精度制限（~15ms）を排除し、アニメーションフレームレートの安定性を向上。

### ![](../assets/images/IconSK.webp)変数書き込み監視
!!! summary ""

    デバッグウィンドウの変数ウォッチページに「監視開始 / 監視停止してレポート出力」ボタンを追加。ウォッチリストの変数を対象に、監視期間中の ERB スクリプトによる書き込み（変数・新値・関数・ファイル行番号）を記録する。明細は `debug\var_write.log` に出力（10 万件超過後は集計のみ）、停止時にコンソールへサマリーレポートを出力。単発代入（`=` / `+=` 等）・`VARSET` / `CVARSET`・配列リテラル代入に対応；デバッグウィンドウ自身の書き込み（ロック書き戻し/値セル代入/コンソール手動代入）は自動除外；連想配列・文字列添字は未対応で、監視開始時にスキップ理由を明示。「呼び出しスタックを記録」をチェックするか CLI `watch` の `stack` を立てると、位置フィールドが内側から外側へ最大 20 フレームのインライン呼び出しスタックに拡張され、プリント監視と同一書式になる（v15.1.0）。

---

## 安定性修正 { #stability-fixes }

| 修正 | 説明 |
|:---|:---|
| TOINT 境界フォールバック | [TOINT 拡張](#variables)のFloat引数受け入れ時の保護的フォールバック：不正入力はクラッシュせず0を返す |
| METHOD_Instruction Float ブランチ | [Float型](#variables)の整合修正：原版はInteger/StringのみでFloat関数を命令呼び出し時の結果が消失；Skia版はFloat→RESULTF分岐を追加 |
| MainWindow null チェック | エンジン未初期化時の操作でクラッシュしない |
| PrintStringBuffer 空チェック | 空出力行で範囲外アクセスしない |
| SKPaint using リソース解放 | 漏れていた`using var`を補完 |
| ColorMatrix GDI+→SkiaSharp修正 | 列優先→行優先レイアウト、平移分量\*255f |
| OpenGL コンテキスト喪失クラッシュ | 双グラボ/仮想マシン環境で自動降格 |
| DIV ボタンヒットテストフォールバック | [DIV レンダリング最適化](#skia-sharp)の境界保護：O(1)定位は等高行を前提とし、複数行でインデックスマッピングが崩れた場合、線形走査へフォールバックしてクリック可用性を確保 |
| SQL_CONNECTION_OPEN 安全修正 | [セキュリティ強化](#changed-commands)の安定性次元：パストラバーサル阻断・接続漏洩修正・PRAGMA OFF→WALによるクラッシュ破損防止 |
| opDictionary 演算子逆引き修正 | 上流 emuera.em の `opDictionary` コレクション初期化子で `/`, `%`, `==` の3エントリが欠落。`ToOperatorString()` が空文字列を返しエラーメッセージが不完全に；演算子自体の計算には影響なし |
| ALS 多対1マッピング修正 | システム変数ALSファイルで複数の別名が同じindexを指す場合、原版ではエラーでスキップ；別名名称の重複チェックに変更、多別名→同一indexを許可 |
| ERDシステム ALS別名対応 | ユーザー定義変数（`#DIM`）のCSVファイルに対応する`.als`別名ファイルを配置可能、別名を`erdNameToIntDics`辞書に注入 |
| デバッグウィンドウ カスタム関数評価修正 | WaitInput状態で`console.IsRunning=False`により`runScriptProc`が関数本体を実行せず即時終了；`GetValue`に`forceRunning`フラグを追加してチェックをバイパス；`MethodReturnValue`残留値をクリアして無関係なHTML文字列の返却を防止；`ReturnF`後`currentLine=null`のNRE修正；`GetValue`失敗パスの`ScopeOut`リークと成功パスの`currentLine`残留を修正 |

---

## 機能比較 { #feature-comparison }

| 機能 | EM+EE | Skia版 | 備考 |
|:---|:---:|:---:|:---|
| レンダリング | GDI+ | SkiaSharp | クロスプラットフォーム対応 |
| 浮動小数点 | ❌ | ✅ Float型 | RESULTF/LOCALF/ARGF |
| 動的関数呼び出し | ❌ | ✅ CALLSTR系 | 文字列変数で関数名指定 |
| 文字列式評価 | ❌ | ✅ EVAL/EVALS | 実行時式評価 |
| ビット配列 | ❌ | ✅ BITARRAY系 | フラグ管理に最適 |
| MAP関数 | 12個 | 18個 | 6個追加 |
| SQL | 基本 | XML連携+パラメータ化 | インポート/エクスポート/安全クエリ |
| 数学関数 | 基本 | 三角関数+端数処理 | SIN/COS/TAN等 |
| 右寄せ/左寄せHTML出力 | ❌ | ✅ HTML_PRINTC/LC | |
| ファイル→スプライト | ❌ | ✅ SPRITECREATEFROMFILE | GCREATE不要 |
| 画像レイヤー | CBGのみ | ✅ SETIMAGELAYER系 | depth/透明度/カラーマトリクス |
| レンダリング制御 | ❌ | ✅ ANIMETIMER/TEXT_DRAWING_MODE/SKIA_QUALITY | |
| 多角形描画 | ❌ | ✅ G_POLYGON系 | DotNet版から移植・SkiaSharpモード限定 |
| 文字装飾線 | ❌ | ✅ 下線/取り消し線 | FONTSTYLE拡張 |
| テキスト背景色制御 | ❌ | ✅ TEXT_BGC_ON/OFF | |
| レンダリングバックエンド | ❌ | ✅ Auto/OpenGL/CPU | |
| 参照パラメータ | 配列のみ | ✅ 要素参照+OUT | #REF/#REFF/OUT追加 |
| CBGSETSPRITE拡張 | 基本 | ✅ 縮尺/透明度/CM | |
| SPRITECREATE拡張 | 基本 | ✅ オフセット/ターゲットサイズ | |
| 画像反転 | ❌ | ✅ 負サイズで反転 | |
| オーディオ | 再生のみ | SoundTouch | テンポ/ピッチ変更 |
| 読み込み | 全量 | 遅延対応+Preload | 大規模ゲーム向け |
| 関数引数 | 固定長 | VARIADIC ARG/ARGS/ARGF | 可変長引数 |
| SELECTCASE | 線形スキャン | ジャンプテーブル最適化 | O(n) → O(1) |
| CSV 逆査 | なし | GETCSVNOBY* 4関数 | DotNet 由来 |
| 配列全量検索 | MATCH はカウントのみ | MATCHALL/MATCHALLEX | DotNet 由来、再設計 |
| リソース管理 | なし | ✅ RM_系/LRUキャッシュ | |
| 全画面モード | ❌ | ✅ F11 | ツールバー自動表示 |
| エラー処理イベント | ❌ | ✅ BEFORE_THROW/BEFORE_ERROR | スクリプトレベルの例外インターセプト |
| ALS別名 | システム変数のみ | ✅ ユーザー変数+多対1マッピング | ERDシステム拡張 |

## 沿革と開発背景

本项目最初の目標は、CRERが長期開発停止中であったlazyloading機能変体[CRER/emuera.em](https://gitlab.com/CRER/emuera.em)においてEM+EEの更新を追従することであった。

CRER版はカーネルをEE47まで更新したと主張していたが、実際にはEE46–47両バージョンの移植が不完全であることが判明した。その理由の一つとして、EM+EEがEE46以降の複数バージョンにわたり名前空間とファイルアーキテクチャの大幅な再構築を継続し、派生版が上流の更新を追従することが極めて困難となっていたことが挙げられる。

その後、開発者はいくつかの機能最適化、バグ修正、機能追加を行った。

続いて、開発者はEM+EEリポジトリの`ee+em/VVII-SkiaSharp`ブランチのマージに着手した。両者ともSkiaSharpライブラリを使用しているが、レンダリングアーキテクチャは全く異なる——これは開発者がVVIIのコードを再利用したくないからではなく、EM+EEと本项目がそれぞれレンダリング関連の新機能を大量に導入した結果、アーキテクチャの再構築が不可避となったためである。

また付記すべき点として、SkiaのSQLシステムは完全に独立して開発された。開発者はEmuera DotNetエンジンを使用するeraMSがSQL系関数を使用しているのを見て、この関数群の開発を思い立った。開発時にはDotNetのソースコードを見つけられず、匿名掲示板の公開情報のみを検索し、MGTの独自エンジンだと誤認していた。本文書の編集時に至って、VVIIが開発したSkiaSharp変体がDotNet変体であり、そこにSQLシステムの実装が既に存在することを発見した。

SkiaXは、Skia変体のロジックをカーネルとして開発されたAndroid端末向けXamarinエンジンであり、フレームワークは[Future-R/XEmuera](https://github.com/Future-R/XEmuera)から移植された。

しかし同様に、両者のカーネルエンジンはレンダリング層において根本的な変化を遂げている——当初のXEmueraカーネルはEmuera本体のみをサポートし、その後CKRainbowとFuture-RによってEM+EEカーネルのレンダリングロジックが段階的に適応された——ため、フレームワーク、ページナビゲーション、タッチインタラクションロジックはXEmueraと一致するものの、レンダリング実装はほぼ完全に異なる。
