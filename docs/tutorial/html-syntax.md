# HTML タグ構文リファレンス

!!! info "変体による差異"

    - **Reference 分類**: [HTML 系](../Reference/README.md#html-related) / [画像処理関連](../Reference/README.md#image)

    このページでは、EmueraのHTMLタグ構文を統合的に解説します。各属性の末尾に変体タグを付記し、どの変体で追加されたかを明示します。

    | タグ | 変体 |
    |------|------|
    | *(なし)* | Emuera 原版からサポート |
    | **EM+EE** | EM+EE で追加 |
    | **DotNet** | EmueraDotNet で追加 |
    | **Skia** | Skia変体で追加 |

---

## 概要

`HTML_PRINT`・`HTML_PRINTL`などの命令で使用できるHTMLタグの構文リファレンスです。
タグは `<タグ名 属性='値'>テキスト</タグ名>` の形式で使用します。属性値は `'～'` または `"～"` で囲む必要があります（Emuera文字列との区別のため `'` 推奨）。

`HTML_PRINT`による描画は`ALIGNMENT`、`SETFONT`、`COLOR`、`FONTSTYLE`命令の影響を受けません。これらの効果はタグで指定する必要があります。

---

## テキスト構造タグ

### `<p>` — 段落整列

```html
<p align='～'>テキスト</p>
```

| 属性 | 必須 | 説明 |
|------|------|------|
| `align` | ✅ | `left` / `center` / `right` |

`</p>`は省略可能。`p`タグは文字列の前にのみ、`</p>`は最後にのみ配置可能。

### `<nobr>` — 非改行

```html
<nobr>テキスト</nobr>
```

`PRINTSINGLE`相当。描画領域を越えても暗黙の改行が行われなくなります。`<br>`による明示的な改行は可能です。`</nobr>`は省略可能。

### `<br>` — 改行

表示行の改行。複数の`<br>`があっても`CLEARLINE`や`LINECOUNT`では1行とみなされます。

---

## テキスト装飾タグ

### `<font>` — フォント指定

```html
<font face='～' color='～' bcolor='～' size='～' valign='～' render='～' edging='～' hinting='～'>テキスト</font>
```

| 属性 | 説明 |
|------|------|
| `face` | フォント名。空文字列でコンフィグ指定フォント |
| `color` | テキスト色（`#FF0080` / `red`） |
| `bcolor` | ボタン選択中の色 |
| `size` ![](../assets/images/IconSK.webp) | フォントサイズ。`12px` のようなピクセル指定、または数値（ピクセルとして解釈）。0 以下不可 |
| `valign` ![](../assets/images/IconSK.webp) | 行内垂直位置（`top` / `middle` / `bottom`）。デフォルトは `top`。ネスト時に外側の設定を継承 |
| `render` ![](../assets/images/IconSK.webp) | 描画モード（`gdi` / `skia`） |
| `edging` ![](../assets/images/IconSK.webp) | フォントエッジ処理（`alias` / `antialias` / `subpixel`） |
| `hinting` ![](../assets/images/IconSK.webp) | フォントヒンティング（`none` / `slight` / `normal` / `full`） |

入れ子可能。色名は .NET の `Color` 構造体に準じます（`Transparent` 不可）。

!!! info "ARGB カラーフォーマット"

    `color`/`bcolor` 属性は8桁ARGBカラーをサポートします：`#AARRGGBB`（例：`#80FF0000` = 半透明の赤）。6桁`#RRGGBB`形式のalphaはデフォルト255（完全不透明）です。

### `<b>` / `<i>` / `<u>` / `<s>` — 文字装飾

```html
<b>太字</b> <i>イタリック</i> <u>下線</u> <s>打消し線</s>
```

---

## ボタンタグ

### `<button>` / `<nonbutton>`

```html
<button value='～' title='～' pos='～'>テキスト</button>
<nonbutton title='～' pos='～'>テキスト</nonbutton>
```

| 属性 | 対象 | 説明 |
|------|------|------|
| `value` | `button`のみ | ボタン値。省略時はクリック不可 |
| `title` | 両方 | ツールチップ |
| `pos` | 両方 | 左端からの位置（%、`align='left'`+`nobr`時のみ） |

### `<clearbutton>` — ボタン無効化 { data-toc-label="clearbutton" }

!!! tag-variant "EM+EE"

```html
<clearbutton>テキスト</clearbutton>
```

囲った部分のボタン機能を無効化（`title`、`pos`は保持）。

| 属性 | 説明 |
|------|------|
| `notooltip` | `true`でツールチップも無効化 |

### PRINTBUTTON — 明示的ボタン作成

`[N]` 自動ボタンや HTML `<button>` タグに加えて、ERABASIC は `PRINTBUTTON` 命令で明示的にボタンを作成できます：

```erb
PRINTBUTTON "[0] はい", 0
PRINTS "     "
PRINTBUTTON "[1] いいえ", 1
INPUT
```

`PRINTBUTTON` はエンジンの自動ボタン認識をバイパスし、ボタンの表示テキストと値を直接指定します。適用場面：

| 場面 | 自動ボタンの問題 | PRINTBUTTON の解決策 |
|------|---------------|----------------------|
| 1行に複数ボタンで分割エラー | `[0] はい [1] いいえ` の分割が異常 | 各ボタンを独立して作成 |
| 非数値のボタン値 | `[abc]` はボタンを生成しない | `PRINTBUTTON "選択肢", "文字列値"` |
| 表示テキストと値を変えたい | `[0]` は数値を表示する必要がある | `PRINTBUTTON "はい", 0` |

`PRINTBUTTON` は文字列ボタンも作成でき、`INPUTS` と組み合わせて使用します：

```erb
PRINTBUTTON "[HogeHoge] ", "HogeHoge"
PRINTBUTTON "[PugePuge] ", "PugePuge"
INPUTS
; クリック → RESULTS = "HogeHoge" または "PugePuge"
```

> PRINTBUTTON の完全な API は [PRINTBUTTON リファレンスマニュアル](../Reference/PRINTBUTTON.md) を参照してください。

---

## 画像タグ

### `<img>` — インライン画像

```html
<img src='リソース名' srcb='～' srcm='～' height='～' width='～' ypos='～' xpos='～' display='～' cm='～'>
```

#### 基本属性

| 属性 | 必須 | 説明 | 変体 |
|------|------|------|------|
| `src` | ✅ | リソース名 | |
| `srcb` | | ボタン選択時のリソース名 | |
| `srcm` | | ボタンマップ用リソース名 | EM+EE, Skia |
| `height` | | 縦幅（%、`px`指定可）。**負値で縦反転** | DotNet, Skia |
| `width` | | 横幅（%、`px`指定可）。**負値で横反転** | DotNet, Skia |
| `ypos` | | 縦位置オフセット（%、`px`指定可） | |
| `px`表記 | | 数値後に`px`でピクセル指定 | |

#### 絶対位置指定属性

!!! tag-variant "DotNet"

| 属性 | 説明 | 変体 |
|------|------|------|
| `xpos` | 絶対位置指定時のX座標（%、`px`指定可） | DotNet, Skia |
| `display` | 表示モード指定 | DotNet, Skia |

`display`属性の値：

| 値 | 説明 | 変体 |
|------|------|------|
| `relative` | デフォルト。テキスト流に追従 | DotNet, Skia |
| `absolute-lefttop` | ウィンドウ左上を原点に絶対位置指定 | DotNet, Skia |
| `absolute-leftbottom` | ウィンドウ左下を原点に絶対位置指定 | DotNet, Skia |

!!! note "xposの設計理由"

    元々`<img>`はインライン要素としてテキスト流に組み込まれるため、水平位置は自動的に決定され`xpos`は不要でした。しかし`display`属性で絶対位置指定モードに移行すると、テキスト流から離脱するため水平位置を明示的に指定する必要が生じます。これが`xpos`属性が追加された理由です。

#### カラー行列属性

!!! tag-variant "Skia"

| 属性 | 説明 | 変体 |
|------|------|------|
| `cm` | 5×5カラー行列変数名（`"CM_GRAY:0:0"`形式） | Skia |

`cm`属性には`#DIM`で宣言した5×5二次元整数配列の変数名を指定します。値は0～256の範囲で、SkiaSharpの`SKColorFilter`として適用されます。

---

## 図形タグ

### `<shape>` — 図形描画

```html
<shape type='rect' param='～～' color='～～' bcolor='～～'>
<shape type='space' param='～～'>
```

| 属性 | 必須 | 説明 |
|------|------|------|
| `type` | ✅ | `rect`（長方形） / `space`（空白） |
| `param` | ✅ | 図形パラメータ（%、カンマ区切り） |
| `color` | | 図形の色 |
| `bcolor` | | ボタン選択中の色 |

`type='rect'`の`param`：

- 1値：横幅のみ（`param='400'` = `param='0,0,400,100'`）
- 4値：`x, y, 横幅, 縦幅`

---

## コンテナタグ

### `<div>` — サブエリア

!!! tag-variant "EM+EE"

```html
<div width='～' height='～' xpos='～' ypos='～' display='～' color='～' ...>内容</div>
```

他のタグと併用可能です。

!!! note "入れ子（デスクトップ Skia エンジン開発版：未リリース）"

    - **原版 Emuera / EM+EE および初期の Skia 変体**：`<div>` は入れ子構造に対応しておらず、入れ子書きは解析エラーになります。
    - **デスクトップ Skia エンジン `1e554be8` 以降（Skiav19.0.1 より後の未リリースコミット）**：1 回の `HTML_PRINT` 呼び出し内で `<div>` の入れ子に対応。ルート `<div>` を 1 層目とし、**最大 4 層**まで。4 層目の内側にさらに `<div>` を開くと実行時エラー `<div>が入れ子にされています` になります。
    - 入れ子の子ボックスの `xpos`/`ypos` は**親 div の内容ボックス**（親の border/padding を内側に詰めた後、子ボックスが載る子行の行頭）を基準に配置されます。
    - 複数の `HTML_PRINT` 呼び出しにまたがって未閉じのコンテナを維持することは**できません**。Android（SkiaX）は未対応です。

    入れ子と閉じ忘れのエラー対応：

    | 書き方 | 結果 |
    |--------|------|
    | 1～4 層の入れ子を同一の `HTML_PRINT` 呼び出し内で閉じる | ✅ 正常 |
    | 5 層目の入れ子 | 実行時エラー：`<div>が入れ子にされています` |
    | 余分な `</div>`（開いている `<div>` が無い状態） | 実行時エラー：`</div>の前に<div>がありません` |
    | 閉じ忘れた `<div>` | 実行時エラー：`閉じられていないタグがあります` |
    | `width` の省略 | 実行時エラー：`<div>タグにwidth属性が設定されていません` |

Skia変体では `<div width='200px' ... />` という空のサブエリア形式に対応しており、`</div>` は不要です。この場合も `width` は必須属性です。

!!! warning "必須属性"

    `width`は**必須属性**です。省略すると実行時エラーになります。整数または`Npx`形式のみ対応（`"auto"`は不可）。単位なしの整数はフォントサイズ比で拡縮されます（`100`＝1 文字分、`%` は使用不可）。

    `height`は省略可能です。省略時は内容から自動計算されます（`行数 × 行高 + padding上下 + border上下`）。入れ子や横並びの場合は、より高い子ブロックによってさらに高くなります。詳細は後述の「自動高さとブロック占有」を参照してください。

!!! warning "align は無視される"

    `<div>` の `align` 属性は Skia変体では受け付けられます（`'left'` / `'center'` / `'right'` のみ）が**黙って無視**されます：エラーは出ず、レイアウトの幾何にも影響しません。それ以外の値は属性を解析できないエラーになります。テキストの整列は `<div>` の内部で `<p align='...'>` を使ってください。

#### レイアウト属性

| 属性 | 説明 | 変体 |
|------|------|------|
| `width` | ✅ サブエリアの幅（`px` またはフォントサイズ比、`%` 不可） | |
| `height` | サブエリアの高さ（`px` またはフォントサイズ比）。省略時は自動計算 | Skia |
| `xpos` | 現在位置からの横方向距離 | |
| `ypos` | 現在位置からの縦方向距離 | |
| `size` | `width,height`の簡略化 | EM+EE, Skia |
| `rect` | `xpos,ypos,width,height`の簡略化 | EM+EE, Skia |
| `depth` | 奥行き（負=手前、正=奥） | EM+EE, Skia |
| `color` | 背景色 | EM+EE, Skia |
| `gap` | 横並びコンテナ内の隣接する子ボックスの水平間隔（1～4 値、解析は `margin` と同様。水平間隔には左値 `gap.Left` のみ使用し、他の方向の値はレイアウトに使わない；`px` またはフォントサイズ比）。`gap > 0` のとき隣接する子ボックスは枠線を共有しない | デスクトップ Skia（未リリース） |

#### 表示モード属性

| 属性 | 説明 | 変体 |
|------|------|------|
| `display` | 表示モード指定 | EM+EE, DotNet, Skia |

`display`属性の値：

| 値 | 説明 | 変体 |
|------|------|------|
| `relative` | デフォルト。現在の文字位置で描画 | EM+EE, DotNet, Skia |
| `absolute` | ウィンドウ固定位置。`(0,0)`は左下、yposは上方向が正 | EM+EE, Skia |
| `absolute-lefttop` | ウィンドウ左上を原点に絶対位置指定 | DotNet, Skia |
| `absolute-leftbottom` | ウィンドウ左下を原点に絶対位置指定；ypos は上方向が正（`ウィンドウ高さ − ypos − 高さ`） | DotNet, Skia |
| `row` | 横並びコンテナ：直接の子 `<div>` を左から右へ並べる（子ボックスの `xpos` は無視され、`ypos` は縦方向のずれとして有効） | デスクトップ Skia（未リリース） |

!!! note "`absolute`と`absolute-leftbottom`の違い"

    EM+EEの`absolute`とDotNetの`absolute-leftbottom`はどちらも左下原点の座標系ですが、yposの方向が異なります：

    - **EM+EE / Skia**：yposは上方向が正（`ウィンドウ高さ - ypos - 要素高さ`）
    - **DotNet**：yposは下方向が正（`ウィンドウ高さ + ypos`、負値で上方向）

    `absolute`はEM+EE互換としてDotNet/Skiaでも内部的にサポートされていますが、HTML属性値としては`absolute-lefttop`/`absolute-leftbottom`の明示的な指定を推奨します。

#### Box Model属性

| 属性 | 説明 | 変体 |
|------|------|------|
| `margin` | 外側余白＝**ボックス外側の距離**（1～4値、`px`/フォントサイズ比）：上下はブロック占有行に、左右は並びやボックス位置に影響 | EM+EE, Skia |
| `padding` | 内側余白（1～4値、`px`/フォントサイズ比） | |
| `border` | 境界線の幅（1～4値、`px`/フォントサイズ比） | EM+EE, Skia |
| `bcolor` | 境界線の色（1～4値、上右下左；省略時はテキスト色がデフォルト） | EM+EE, Skia |
| `radius` | 角丸（1～4値、`px`/フォントサイズ比）。Skia変体では解析してそのまま書き戻すが、`<div>` の描画には使われない（角丸にならない；`<shape>` の角丸は別途有効） | EM+EE, Skia |

**4値指定フォーマット**（`margin`/`padding`/`border`/`radius`共通）：

| 指定数 | 適用先 |
|--------|--------|
| 1値 | 全四辺/四角 |
| 2値 | 上下・左右 |
| 3値 | 上・左右・下 |
| 4値 | 上・右・下・左 |

**`radius`の特殊パターン**：

| 指定数 | 適用先 |
|--------|--------|
| 2値 | 左上右下・右上左下 |
| 3値 | 左上・右上左下・右下 |
| 4値 | 左上・右上・右下・左下 |

#### 自動高さとブロック占有（デスクトップ Skia エンジン開発版） { #auto-height-block-placeholder }

> 以下の挙動はデスクトップ Skia エンジン `1e554be8` 以降（Skiav19.0.1 より後の未リリースコミット）に属します。原版 Emuera / EM+EE / 初期の Skia 変体には含まれません。

- `height` を省略すると**内容**から自動で高さを決めます：`子行数 × 行高 + padding上下 + border上下`。入れ子や横並びコンテナでは、子ブロックの視覚的な下端（子ブロックの上下 `margin` を含む）も見て、より大きいほうを採用します。`height` を明示した場合は宣言値が優先されます。
- デスクトップ Skia エンジン `1e554be8` 以降、`<div>` の視覚的な高さは**文書フローに入る**ようになりました：後続の文字はボックスの下に自動で続き、重なりません。占有行数は `max(1, ceil((ボックス高さ − 1) / 行高))`（ボックス高さは上下 `margin` を含む）で、`LINECOUNT` に算入されます。
- `CLEARLINE` は行を消すとき、まだ実体化していない占有行を先に消費します。したがって複数行の `<div>` の後は `CLEARLINE LINECOUNT - 開始行番号` でボックスと占有行をまとめて消せます。
- 原版 Emuera / EM+EE / 初期の Skia 変体では従来どおり escaped overlay（フローに乗らない）です：複数行 div の後は手動で `PRINTL` の空行を補わないと、後続の文字がボックス下端と重なります。

```erb
; 自動高さ div：2 行＋padding/border で伸び、占有行は自動で LINECOUNT に算入
L_TARGET = LINECOUNT
HTML_PRINT "<div xpos='6px' width='360px' border='1px' padding='2px'>1 行目<br>2 行目</div>"
PRINTL "直後に続く文字（ボックスの下に自動で続く）"
; 使い終わったら div の占有行ごと消す
CLEARLINE LINECOUNT - L_TARGET
```

```erb
; 入れ子 div（最大 4 層）＋自動高さ：内側の箱は親の内容ボックス基準、子ブロックが親を押し広げる
HTML_PRINT "<div xpos='6px' width='440px' padding='2px' border='1px' color='#203040'>外側の文字<br><div xpos='8px' width='400px' padding='3px' border='2px' color='#304050'>内側の文字<br><div xpos='6px' width='300px' padding='1px' border='1px' color='#405060'>第 3 層</div></div></div>"
```

#### 隣接枠線の共有（デスクトップ Skia エンジン開発版） { #shared-adjacent-border }

`display='row'` コンテナの**直接の子ボックス**が隣り合うとき（`gap=0`、左ボックスの `margin.Right` と右ボックスの `margin.Left` がいずれも 0、かつ両ボックスの縦区間に重なりがある）、間の縦線は**1 本だけ**描かれます（単幅、太くもならず隙間もできない）：

- 幅は両側のうち太いほうを採用し、同じ幅なら左ボックスの右枠線を採用します。
- 色は太い側の `bcolor` を採用し、同じ幅なら左ボックスの右枠線の色を採用します。
- 非保持側は重なり区間で自分の枠線を描かず（譲り）、重なり区間の外では通常どおり自分の枠線を描きます。

!!! warning "透明枠線の制限"

    共有線の「透明フォールバック」は `Color.Transparent` の完全一致値（A=0、RGB=255,255,255）だけを認識します。`bcolor='#00000000'` などその他の alpha=0 の色はフォールバックを**起こさず**、保持側は不可視の線を描き、非保持側は譲るため、結果として中央の共有線は**描かれません**。透明枠線で共有を実現する前提にしないでください。

```erb
; 横並び 2 ボックス：gap=0・隣接マージン=0 ⇒ 中央に 1px の共有線 1 本。外枠が 2 ボックスを包む
HTML_PRINT "<div display='row' xpos='0px' width='400px' border='1px' bcolor='#FF0000' padding='4px'><div width='196px' height='60px' border='1px' bcolor='#00C000' color='#202020'>左ボックス</div><div width='196px' height='60px' border='1px' bcolor='#00C000' color='#202020'>右ボックス</div></div>"
```

```erb
; gap と margin：ボックス間隔 = 左の margin.Right + gap + 右の margin.Left；このとき子ボックスは枠線を共有しない
HTML_PRINT "<div display='row' xpos='0px' width='220px' gap='4px' border='0px'><div width='100px' height='30px' margin='4px' border='1px' bcolor='#00FFFF' color='#202020'>左</div><div width='100px' height='30px' margin='6px,10px' border='1px' bcolor='#00FFFF' color='#202020'>右</div></div>"
```

---

## その他

### 文字参照

`&amp;` `&gt;` `&lt;` `&quot;` `&apos;` `&nbsp;` `&#nn;` `&#xnn;` に対応。`&nbsp;` は改行しない空白ではなく、通常の半角スペース U+0020 として展開されます。

### コメント

`<!-- コメント -->` で囲まれた文字はHTML解釈時に無視されます。

---

## 属性サポート一覧

### `<img>` 属性対応表

| 属性 | Emuera | EM+EE | DotNet | Skia |
|------|--------|-------|--------|------|
| `src` | ✅ | ✅ | ✅ | ✅ |
| `srcb` | ✅ | ✅ | ✅ | ✅ |
| `srcm` | — | ✅ | — | ✅ |
| `height`（負値反転） | ✅ | ✅ | ✅ | ✅ |
| `width`（負値反転） | ✅ | ✅ | ✅ | ✅ |
| `ypos` | ✅ | ✅ | ✅ | ✅ |
| `px`表記 | — | ✅ | ✅ | ✅ |
| `xpos` | — | — | ✅ | ✅ |
| `display` | — | — | ✅ | ✅ |
| `cm` | — | — | — | ✅ |

### `<div>` 属性対応表

| 属性 | Emuera | EM+EE | DotNet | Skia |
|------|--------|-------|--------|------|
| `width` | — | ✅ | ✅ | ✅ |
| `height` | — | ✅ | ✅ | ✅ |
| `xpos` | — | ✅ | ✅ | ✅ |
| `ypos` | — | ✅ | ✅ | ✅ |
| `size` | — | ✅ | — | ✅ |
| `rect` | — | ✅ | — | ✅ |
| `depth` | — | ✅ | — | ✅ |
| `color` | — | ✅ | ✅ | ✅ |
| `display` | — | ✅ | ✅ | ✅ |
| `margin` | — | ✅ | — | ✅ |
| `padding` | — | ✅ | — | ✅ |
| `border` | — | ✅ | ✅ | ✅ |
| `bcolor` | — | ✅ | ✅ | ✅ |
| `radius` | — | ✅ | — | ✅ |
| `align` | — | — | — | ✅（受け付けるが無視） |
| `gap` | — | — | — | ✅（デスクトップ開発版） |

### `<div>` display値対応表

| 値 | EM+EE | DotNet | Skia |
|------|-------|--------|------|
| `relative` | ✅ | ✅ | ✅ |
| `absolute` | ✅ | ✅（互換） | ✅（互換） |
| `absolute-lefttop` | — | ✅ | ✅ |
| `absolute-leftbottom` | — | ✅ | ✅ |
| `row` | — | — | ✅（デスクトップ開発版） |

---

## リソース設定 { #resource-configuration }

画像リソースの準備方法、CSV定義フォーマット、Skia版リソース管理機構（遅延読み込みインデックス、SharedBitmapCache、AnimSpriteCache）および使用ガイドラインについては、[リソース設定 — 画像リソースの準備方法](resources.md)を参照してください。

---

## 関連項目

- [リソース設定 — 画像リソースの準備方法](resources.md) — CSV定義フォーマット、Skia版リソース管理機構
- [HTML_PRINT](../Reference/HTML_PRINT.md) — HTML出力命令
- [HTML_PRINT_ISLAND](../Reference/HTML_PRINT_ISLAND.md) — 独立HTMLレイヤー出力
- [SPRITECREATEFROMFILE](../Reference/SPRITECREATEFROMFILE.md) — 実行時画像読み込み（Skia）
- [リソースファイル（歴史）](../Emuera/resources.md) — 原版Emueraのリソース設定説明
