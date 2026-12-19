---
hide:
  - toc
---

# STRFORM

| 関数名                                                         | 引数     | 戻り値   |
| :------------------------------------------------------------- | :------- | :------- |
| ![](../assets/images/IconEmuera.webp)[`STRFORM`](./STRFORM.md) | `string` | `string` |

!!! info "API"

    ```  { #language-erbapi }
	string STRFORM formedString
    ```
    与えられた文字列をPRINTFORMなどと同様の書式付文字列とみなし、展開後の文字列を返します。  


!!! hint "ヒント"

    命令、式中関数両方対応しています。

---

# STRFORMCHECK ![](../assets/images/IconSK.webp)

| 関数名 | 引数 | 戻り値 |
| :--- | :--- | :--- |
| ![](../assets/images/IconSK.webp)[`STRFORMCHECK`](./STRFORM.md#strformcheck) | `string` | `integer` |

!!! info "API"

    ```  { #language-erbapi }
	int STRFORMCHECK formedString
    ```
    与えられた文字列をSTRFORMと同様の書式付文字列とみなし、展開可能かどうかを判定します。展開可能な場合は `1`、不可能な場合は `0` を返します。

    - 構文エラー（閉じ括弧の欠落など）→ `0`
    - 実行時評価エラー（存在しない変数など）→ `0`
    - STRFORMと同じパーサーを使用するため、セマンティクスの整合性が保証されます

!!! warning "注意"

    `CanRestructure = false` のため、定数畳み込みの対象になりません。

!!! note "Skiav19+ バージョン差異"

    `STRFORM` / `STRFORMCHECK` は `PRINTFORM` と同じく `StrForm.FromWordToken` を通るため、FORM補間のルールは実行時テンプレートでも同様に有効です。**Skiav19+（Skia変体、FRM-1）** 以降は `{}` と `%…%` の二重区切りが一般化され、`{文字列}`、`%数値%` も正常に展開でき、`STRFORMCHECK` はこれらを `1` と判定します。原版Emuera／Skiav19 以前は今も `{}` は整数のみ、`%%` は文字列のみで、これらの書き方は展開不可と判定されます。

### 関連項目
- [GETVAR,GETVARS](GETSETVAR.md)
- [GETMETH,GETMETHS](GETMETH.md)
