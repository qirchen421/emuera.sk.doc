---
hide:
  - toc
---

# STRFORM

| Function name                                                   | Arguments | Return   |
| :------------------------------------------------------------- | :-------- | :------- |
| ![](../assets/images/IconEmuera.webp)[`STRFORM`](./STRFORM.en.md) | `string`  | `string` |

!!! info "API"

    ```  { #language-erbapi }
	string STRFORM formedString
    ```
	Treats the given string as a formatted string similar to PRINTFORM, and returns the expanded string.  


!!! hint "Hint"

    Supported as both command and expression function.

---

# STRFORMCHECK ![](../assets/images/IconSK.webp)

| Function name | Arguments | Return |
| :--- | :--- | :--- |
| ![](../assets/images/IconSK.webp)[`STRFORMCHECK`](./STRFORM.en.md#strformcheck) | `string` | `integer` |

!!! info "API"

    ```  { #language-erbapi }
	int STRFORMCHECK formedString
    ```
    Treats the given string as a formatted string similar to STRFORM, and checks whether it can be expanded. Returns `1` if expandable, `0` if not.

    - Syntax errors (e.g., unclosed braces) → `0`
    - Runtime evaluation failures (e.g., non-existent variables) → `0`
    - Uses the same parser as STRFORM, ensuring semantic consistency

!!! warning "Note"

    Since `CanRestructure = false`, this function is not a candidate for constant folding.

!!! note "Skiav19+ version difference"

    `STRFORM` / `STRFORMCHECK` go through the same `StrForm.FromWordToken` parsing as `PRINTFORM`, so the FORM interpolation rules apply to runtime templates as well. Since **Skiav19+ (Skia variant, FRM-1)** the dual delimiters are generalized: `{string}` and `%number%` expand normally, and `STRFORMCHECK` returns `1` for such templates; original Emuera / pre-Skiav19 still accepts only integers in `{}` and only strings in `%%`, judging these forms non-expandable.

### See Also
- [GETVAR, GETVARS](GETSETVAR.en.md)
- [GETMETH, GETMETHS](GETMETH.en.md)
