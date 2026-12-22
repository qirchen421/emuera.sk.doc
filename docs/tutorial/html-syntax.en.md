# HTML Tag Syntax Reference

!!! info "Variant Differences"

    - **Reference Category**: [HTML related](../Reference/README.en.md#html-related) / [Image processing related](../Reference/README.en.md#image)

    This page provides an integrated explanation of Emuera's HTML tag syntax. Variant tags are appended to each attribute to indicate which variant added it.

    | Tag | Variant |
    |-----|---------|
    | *(none)* | Supported since original Emuera |
    | **EM+EE** | Added in EM+EE |
    | **DotNet** | Added in EmueraDotNet |
    | **Skia** | Added in Skia variant |

---

## Overview

This is the syntax reference for HTML tags usable with `HTML_PRINT`, `HTML_PRINTL`, and related commands.
Tags use the format `<tagname attribute='value'>text</tagname>`. Attribute values must be enclosed in `'～'` or `"～"` (single quotes recommended to distinguish from Emuera strings).

`HTML_PRINT` rendering is not affected by `ALIGNMENT`, `SETFONT`, `COLOR`, or `FONTSTYLE` commands. These effects must be specified via tags.

---

## Text Structure Tags

### `<p>` — Paragraph Alignment

```html
<p align='～'>text</p>
```

| Attribute | Required | Description |
|-----------|----------|-------------|
| `align` | ✅ | `left` / `center` / `right` |

`</p>` is optional. The `p` tag can only be placed before text, and `</p>` only at the end.

### `<nobr>` — No Break

```html
<nobr>text</nobr>
```

Equivalent to `PRINTSINGLE`. Prevents implicit line breaks when exceeding the drawing area (explicit `<br>` breaks still work). `</nobr>` is optional.

### `<br>` — Line Break

A display-line break. Multiple `<br>` tags still count as one line for `CLEARLINE`/`LINECOUNT`.

---

## Text Decoration Tags

### `<font>` — Font Specification

```html
<font face='～' color='～' bcolor='～' size='～' valign='～' render='～' edging='～' hinting='～'>text</font>
```

| Attribute | Description |
|-----------|-------------|
| `face` | Font name. Empty string uses the configured font |
| `color` | Text color (`#FF0080` / `red`) |
| `bcolor` | Button selection color |
| `size` ![](../assets/images/IconSK.webp) | Font size. Pixel value (e.g. `12px`) or plain number (interpreted as pixels). Must be greater than 0 |
| `valign` ![](../assets/images/IconSK.webp) | Inline vertical alignment (`top` / `middle` / `bottom`). Default is `top`. Inherited from outer tag when nested |
| `render` ![](../assets/images/IconSK.webp) | Rendering mode (`gdi` / `skia`) |
| `edging` ![](../assets/images/IconSK.webp) | Font edging mode (`alias` / `antialias` / `subpixel`) |
| `hinting` ![](../assets/images/IconSK.webp) | Font hinting mode (`none` / `slight` / `normal` / `full`) |

Nestable. Color names follow .NET's `Color` struct definitions (`Transparent` not allowed).

!!! info "ARGB Color Format"

    The `color`/`bcolor` attributes support 8-digit ARGB colors: `#AARRGGBB` (e.g., `#80FF0000` = semi-transparent red). The 6-digit `#RRGGBB` format defaults alpha to 255 (fully opaque).

### `<b>` / `<i>` / `<u>` / `<s>` — Text Decoration

```html
<b>bold</b> <i>italic</i> <u>underline</u> <s>strikethrough</s>
```

---

## Button Tags

### `<button>` / `<nonbutton>`

```html
<button value='～' title='～' pos='～'>text</button>
<nonbutton title='～' pos='～'>text</nonbutton>
```

| Attribute | Scope | Description |
|-----------|-------|-------------|
| `value` | `button` only | Button value. Omitting makes it non-clickable |
| `title` | Both | Tooltip |
| `pos` | Both | Position from left edge (%, only with `align='left'`+`nobr`) |

### `<clearbutton>` — Button Invalidation { data-toc-label="clearbutton" }

!!! tag-variant "EM+EE"

```html
<clearbutton>text</clearbutton>
```

Invalidates button functionality in the enclosed section (`title` and `pos` are preserved).

| Attribute | Description |
|-----------|-------------|
| `notooltip` | When `true`, tooltip is also invalidated |

### PRINTBUTTON — Explicit Button Creation

In addition to `[N]` auto-buttons and HTML `<button>` tags, ERABASIC provides the `PRINTBUTTON` instruction to explicitly create buttons:

```erb
PRINTBUTTON "[0] Yes", 0
PRINTS "     "
PRINTBUTTON "[1] No", 1
INPUT
```

`PRINTBUTTON` bypasses the engine's automatic button recognition and directly specifies the button's display text and value. Use cases:

| Scenario | Auto-button problem | PRINTBUTTON solution |
|----------|-------------------|---------------------|
| Multi-button line split errors | `[0] Yes [1] No` may split incorrectly | Each button created independently |
| Non-numeric button values | `[abc]` does not generate a button | `PRINTBUTTON "Option", "string_value"` |
| Display text differs from value | `[0]` must display the number | `PRINTBUTTON "Yes", 0` |

`PRINTBUTTON` can also create string buttons for use with `INPUTS`:

```erb
PRINTBUTTON "[HogeHoge] ", "HogeHoge"
PRINTBUTTON "[PugePuge] ", "PugePuge"
INPUTS
; Click → RESULTS = "HogeHoge" or "PugePuge"
```

> For the complete PRINTBUTTON API, see the [PRINTBUTTON Reference](../Reference/PRINTBUTTON.en.md).

---

## Image Tag

### `<img>` — Inline Image

```html
<img src='resourcename' srcb='～' srcm='～' height='～' width='～' ypos='～' xpos='～' display='～' cm='～'>
```

#### Basic Attributes

| Attribute | Required | Description | Variant |
|-----------|----------|-------------|---------|
| `src` | ✅ | Resource name | |
| `srcb` | | Resource name for button selection state | |
| `srcm` | | Resource name for button map | EM+EE, Skia |
| `height` | | Vertical size (%, `px`). **Negative value flips vertically** | DotNet, Skia |
| `width` | | Horizontal size (%, `px`). **Negative value flips horizontally** | DotNet, Skia |
| `ypos` | | Vertical position offset (%, `px`) | |
| `px` notation | | Append `px` to values for pixel specification | |

#### Absolute Positioning Attributes

!!! tag-variant "DotNet"

| Attribute | Description | Variant |
|-----------|-------------|---------|
| `xpos` | X coordinate for absolute positioning (%, `px`) | DotNet, Skia |
| `display` | Display mode specification | DotNet, Skia |

`display` attribute values:

| Value | Description | Variant |
|-------|-------------|---------|
| `relative` | Default. Follows text flow | DotNet, Skia |
| `absolute-lefttop` | Absolute positioning with window top-left as origin | DotNet, Skia |
| `absolute-leftbottom` | Absolute positioning with window bottom-left as origin | DotNet, Skia |

!!! note "Design rationale for xpos"

    Originally, `<img>` was an inline element embedded in the text flow, so the horizontal position was automatically determined by layout and `xpos` was unnecessary. However, when the `display` attribute switches to absolute positioning mode, the image leaves the text flow and the horizontal position is no longer determined by layout. This is why `xpos` was added.

#### Color Matrix Attribute

!!! tag-variant "Skia"

| Attribute | Description | Variant |
|-----------|-------------|---------|
| `cm` | 5×5 color matrix variable name (`"CM_GRAY:0:0"` format) | Skia |

The `cm` attribute specifies a 5×5 two-dimensional integer array variable name declared with `#DIM`. Values range from 0 to 256 and are applied as a SkiaSharp `SKColorFilter`.

---

## Shape Tag

### `<shape>` — Shape Drawing

```html
<shape type='rect' param='～～' color='～～' bcolor='～～'>
<shape type='space' param='～～'>
```

| Attribute | Required | Description |
|-----------|----------|-------------|
| `type` | ✅ | `rect` (rectangle) / `space` (blank space) |
| `param` | ✅ | Shape parameters (%, comma-separated) |
| `color` | | Shape color |
| `bcolor` | | Button selection color |

`type='rect'` `param`:

- 1 value: width only (`param='400'` = `param='0,0,400,100'`)
- 4 values: `x, y, width, height`

---

## Container Tag

### `<div>` — Sub-area

!!! tag-variant "EM+EE"

```html
<div width='～' height='～' xpos='～' ypos='～' display='～' color='～' ...>content</div>
```

Can be combined with other tags.

!!! note "Nesting (desktop Skia engine development build: unreleased)"

    - **Original Emuera / EM+EE and early Skia variants**: `<div>` does not support nesting; a nested `<div>` fails to parse.
    - **Desktop Skia engine `1e554be8` and later (unreleased commit after Skiav19.0.1)**: nesting `<div>` is supported within a single `HTML_PRINT` call. The root `<div>` counts as level 1, up to **4 levels**; opening another `<div>` inside level 4 raises the runtime error `<div> tag is being nested`.
    - For a nested child box, `xpos`/`ypos` are relative to the **parent div's content box** (after the parent's border/padding are inset, at the top of the child row that holds the child box).
    - Keeping a container unclosed across separate `HTML_PRINT` calls is **not supported**. Android (SkiaX) does not have this capability yet.

    Nesting and closing error reference:

    | Form | Result |
    |------|--------|
    | 1–4 levels of nesting, closed within the same `HTML_PRINT` call | ✅ OK |
    | Nesting at level 5 | Runtime error: `<div> tag is being nested` |
    | Extra `</div>` (no open `<div>`) | Runtime error: `There's no <div> before </div>` |
    | Unclosed `<div>` | Runtime error: `Non-closed tag detected (likely font or button)` |
    | Omitting `width` | Runtime error: `<div> tag doesn't have a "width" attribute set` |

The Skia variant supports the empty sub-area form `<div width='200px' ... />`, which needs no `</div>` closing tag; `width` is still a required attribute.

!!! warning "Required attributes"

    `width` is a **required attribute**. Omitting it triggers a runtime error. Only integers or `Npx` format accepted (`"auto"` is not valid); a unitless integer scales with the font size (`100` = one character; `%` is not supported).

    `height` is optional. When omitted, it is auto-calculated from content (`lineCount × lineHeight + paddingTop/Bottom + borderTop/Bottom`); nested or row containers are also stretched by taller child blocks. See "Auto height and block placeholder" below.

!!! warning "align is ignored"

    The `align` attribute on `<div>` is accepted in the Skia variant (only `'left'` / `'center'` / `'right'`) but **silently ignored**: no error is raised and layout geometry is unaffected. Any other value causes an "attribute cannot be parsed" error. For text alignment, use `<p align='...'>` inside the `<div>`.

#### Layout Attributes

| Attribute | Description | Variant |
|-----------|-------------|---------|
| `width` | ✅ Sub-area width (`px` or a font-size ratio; `%` is not supported) | |
| `height` | Sub-area height (`px` or a font-size ratio). Auto-calculated when omitted | Skia |
| `xpos` | Horizontal distance from current position | |
| `ypos` | Vertical distance from current position | |
| `size` | Shorthand for `width,height` | EM+EE, Skia |
| `rect` | Shorthand for `xpos,ypos,width,height` | EM+EE, Skia |
| `depth` | Depth (negative=front, positive=back) | EM+EE, Skia |
| `color` | Background color | EM+EE, Skia |
| `gap` | Horizontal gap between adjacent child boxes in a row container (1–4 values, parsed like `margin`; only the left value `gap.Left` is used for the horizontal gap and other direction values do not affect layout; `px` or a font-size ratio). When `gap > 0`, adjacent child boxes do not share borders | Desktop Skia (unreleased) |

#### Display Mode Attribute

| Attribute | Description | Variant |
|-----------|-------------|---------|
| `display` | Display mode specification | EM+EE, DotNet, Skia |

`display` attribute values:

| Value | Description | Variant |
|-------|-------------|---------|
| `relative` | Default. Draw at current text position | EM+EE, DotNet, Skia |
| `absolute` | Fixed window position. `(0,0)` is bottom-left, ypos positive upward | EM+EE, Skia |
| `absolute-lefttop` | Absolute positioning with window top-left as origin | DotNet, Skia |
| `absolute-leftbottom` | Absolute positioning with window bottom-left as origin; ypos positive upward (`WindowHeight − ypos − Height`) | DotNet, Skia |
| `row` | Row container: direct child `<div>` boxes are laid out left to right (child `xpos` is ignored; `ypos` is kept as a vertical offset) | Desktop Skia (unreleased) |

!!! note "Difference between `absolute` and `absolute-leftbottom`"

    EM+EE's `absolute` and DotNet's `absolute-leftbottom` both use a bottom-left origin coordinate system, but the ypos direction differs:

    - **EM+EE / Skia**: ypos positive upward (`WindowHeight - ypos - ElementHeight`)
    - **DotNet**: ypos positive downward (`WindowHeight + ypos`, negative values go upward)

    `absolute` is internally supported in DotNet/Skia as an EM+EE compatibility mode, but explicit specification of `absolute-lefttop`/`absolute-leftbottom` is recommended as HTML attribute values.

#### Box Model Attributes

| Attribute | Description | Variant |
|-----------|-------------|---------|
| `margin` | Outer margin = **distance outside the box** (1–4 values, `px`/font-size ratio): top/bottom enter the block placeholder; left/right affect row layout and box position | EM+EE, Skia |
| `padding` | Inner padding (1–4 values, `px`/font-size ratio) | |
| `border` | Border width (1–4 values, `px`/font-size ratio) | EM+EE, Skia |
| `bcolor` | Border color (1–4 values: top, right, bottom, left; defaults to text color when omitted) | EM+EE, Skia |
| `radius` | Border radius (1–4 values, `px`/font-size ratio). The Skia variant parses and echoes it back, but `<div>` drawing does not use it (no rounded corners; `<shape>` radius is unaffected) | EM+EE, Skia |

**4-value specification format** (common to `margin`/`padding`/`border`/`radius`):

| Values | Applied to |
|--------|------------|
| 1 value | All four sides/corners |
| 2 values | Top-bottom / Left-right |
| 3 values | Top / Left-right / Bottom |
| 4 values | Top / Right / Bottom / Left |

**`radius` special patterns**:

| Values | Applied to |
|--------|------------|
| 2 values | Top-left+Bottom-right / Top-right+Bottom-left |
| 3 values | Top-left / Top-right+Bottom-left / Bottom-right |
| 4 values | Top-left / Top-right / Bottom-right / Bottom-left |

#### Auto Height and Block Placeholder (desktop Skia engine development build) { #auto-height-block-placeholder }

> The behaviors below belong to the desktop Skia engine `1e554be8` and later (unreleased commit after Skiav19.0.1). Original Emuera / EM+EE / early Skia variants do not include them.

- When `height` is omitted, the box auto-sizes from its **content**: `childLineCount × lineHeight + paddingTop/Bottom + borderTop/Bottom`. Nested and row containers also aggregate the visual bottom edge of child blocks (including the child's top/bottom `margin`) and take the larger value. An explicit `height` overrides this.
- Since desktop Skia engine `1e554be8`, the visual height of a `<div>` **enters the document flow**: following text continues below the box automatically instead of overlapping it. The placeholder row count is `max(1, ceil((boxHeight − 1) / lineHeight))` (box height includes top/bottom `margin`), and it is counted in `LINECOUNT`.
- `CLEARLINE` consumes not-yet-materialized placeholder rows first. After printing a multi-line `<div>`, you can clear the box and its placeholder rows together with `CLEARLINE LINECOUNT - startLine`.
- Original Emuera / EM+EE / early Skia variants remain escaped overlays (not in flow): after a multi-line div you must add blank `PRINTL` lines manually, or following text overlaps the bottom of the box.

```erb
; Auto-height div: 2 lines + padding/border; placeholder rows count in LINECOUNT automatically
L_TARGET = LINECOUNT
HTML_PRINT "<div xpos='6px' width='360px' border='1px' padding='2px'>Line 1<br>Line 2</div>"
PRINTL "Text that follows (continues below the box automatically)"
; Clear the div and its placeholder rows when done
CLEARLINE LINECOUNT - L_TARGET
```

```erb
; Nested div (up to 4 levels) + auto height: child boxes are placed relative to the parent content box and stretch the parent
HTML_PRINT "<div xpos='6px' width='440px' padding='2px' border='1px' color='#203040'>Outer text<br><div xpos='8px' width='400px' padding='3px' border='2px' color='#304050'>Inner text<br><div xpos='6px' width='300px' padding='1px' border='1px' color='#405060'>Level 3</div></div></div>"
```

#### Shared Adjacent Border (desktop Skia engine development build) { #shared-adjacent-border }

When **direct child boxes** of a `display='row'` container are adjacent (`gap=0`, left box `margin.Right` and right box `margin.Left` are both 0, and their vertical ranges overlap), only **one** vertical line is drawn between them (single width: no doubled stroke and no gap):

- Width: the thicker of the two sides; on a tie, the left box's right border.
- Color: the thicker side's `bcolor`; on a tie, the left box's right-border color.
- The non-owner skips its own border in the overlap range and still draws its border outside the overlap range.

!!! warning "Transparent border limitation"

    The "transparent fallback" for shared edges only recognizes the exact `Color.Transparent` value (A=0, RGB=255,255,255). Other alpha=0 colors such as `bcolor='#00000000'` do **not** trigger the fallback: the owner draws an invisible line and the non-owner yields, so the shared line ends up **not drawn**. Do not rely on transparent borders for shared edges.

```erb
; Two row boxes: gap=0, adjacent margins=0 ⇒ a single shared 1px line in the middle; the outer frame encloses both
HTML_PRINT "<div display='row' xpos='0px' width='400px' border='1px' bcolor='#FF0000' padding='4px'><div width='196px' height='60px' border='1px' bcolor='#00C000' color='#202020'>Left</div><div width='196px' height='60px' border='1px' bcolor='#00C000' color='#202020'>Right</div></div>"
```

```erb
; gap and margin: box spacing = left margin.Right + gap + right margin.Left; child boxes no longer share borders
HTML_PRINT "<div display='row' xpos='0px' width='220px' gap='4px' border='0px'><div width='100px' height='30px' margin='4px' border='1px' bcolor='#00FFFF' color='#202020'>L</div><div width='100px' height='30px' margin='6px,10px' border='1px' bcolor='#00FFFF' color='#202020'>R</div></div>"
```

---

## Miscellaneous

### Character References

Supports `&amp;` `&gt;` `&lt;` `&quot;` `&apos;` `&nbsp;` `&#nn;` `&#xnn;`. `&nbsp;` expands to an ordinary half-width space (U+0020), not a non-breaking space.

### Comments

Text enclosed in `<!-- comment -->` is ignored during HTML parsing.

---

## Attribute Support Matrix

### `<img>` Attribute Support

| Attribute | Emuera | EM+EE | DotNet | Skia |
|-----------|--------|-------|--------|------|
| `src` | ✅ | ✅ | ✅ | ✅ |
| `srcb` | ✅ | ✅ | ✅ | ✅ |
| `srcm` | — | ✅ | — | ✅ |
| `height` (negative flip) | ✅ | ✅ | ✅ | ✅ |
| `width` (negative flip) | ✅ | ✅ | ✅ | ✅ |
| `ypos` | ✅ | ✅ | ✅ | ✅ |
| `px` notation | — | ✅ | ✅ | ✅ |
| `xpos` | — | — | ✅ | ✅ |
| `display` | — | — | ✅ | ✅ |
| `cm` | — | — | — | ✅ |

### `<div>` Attribute Support

| Attribute | Emuera | EM+EE | DotNet | Skia |
|-----------|--------|-------|--------|------|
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
| `align` | — | — | — | ✅ (accepted and ignored) |
| `gap` | — | — | — | ✅ (desktop dev build) |

### `<div>` display Value Support

| Value | EM+EE | DotNet | Skia |
|-------|-------|--------|------|
| `relative` | ✅ | ✅ | ✅ |
| `absolute` | ✅ | ✅ (compat) | ✅ (compat) |
| `absolute-lefttop` | — | ✅ | ✅ |
| `absolute-leftbottom` | — | ✅ | ✅ |
| `row` | — | — | ✅ (desktop dev build) |

---

## Resource Configuration { #resource-configuration }

For image resource preparation, CSV definition format, Skia resource management (lazy-load index, SharedBitmapCache, AnimSpriteCache), and usage guidelines, see [Resource Configuration — Preparing Image Resources](resources.en.md).

---

## See Also

- [Resource Configuration — Preparing Image Resources](resources.en.md) — CSV definition format, Skia resource management
- [HTML_PRINT](../Reference/HTML_PRINT.en.md) — HTML output command
- [HTML_PRINT_ISLAND](../Reference/HTML_PRINT_ISLAND.en.md) — Independent HTML layer output
- [SPRITECREATEFROMFILE](../Reference/SPRITECREATEFROMFILE.en.md) — Runtime image loading (Skia)
- [Resource Files (Legacy)](../Emuera/resources.en.md) — Original Emuera resource configuration
