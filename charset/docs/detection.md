# Detection

```tigr
import charset

def main() -> None:
    with_bom: list[int] = [0xEF, 0xBB, 0xBF, 0x48, 0x69]
    print(charset.sniff_bom(with_bom))                          # UTF-8
    print(charset.detect(with_bom))                             # UTF-8
    print(charset.detect([0x63, 0x61, 0x66, 0xC3, 0xA9]))       # UTF-8
    print(charset.detect([0x48, 0x69]))                         # windows-1252
    print(charset.is_utf8([0x63, 0x61, 0x66, 0xE9]))            # False

main()
```

## `sniff_bom(data: list[int]) -> str`

Looks only at the leading bytes and returns `""` when there is no byte order mark.

| Leading bytes | Result |
|---|---|
| `EF BB BF` | `UTF-8` |
| `FF FE` | `UTF-16LE` |
| `FE FF` | `UTF-16BE` |

## `detect(data: list[int]) -> str`

`detect` guesses, in this order:

1. If there is a BOM, it returns the BOM's encoding.
2. Empty input gives `UTF-8`.
3. If the input has non-ASCII bytes and well-formed UTF-8 multi-byte sequences are more than 30% of the count (each sequence counts once, each other non-ASCII byte counts once), it returns `UTF-8`.
4. Otherwise, if any adjacent pair of bytes looks like a GBK character (first byte `0x81` to `0xFE`, second `0x40` to `0xFE` except `0x7F`), it returns `GBK`.
5. Otherwise it returns `windows-1252`.

## Limits of the heuristics

Treat the result as a hint. If you know the encoding from a header or file format, use that.

- **Pure ASCII** is reported as `windows-1252`, not `UTF-8`.
- **UTF-16 without a BOM** is not recognised. ASCII text in UTF-16 is reported as `windows-1252`.
- **windows-1252 text with accented letters** is often reported as `GBK`: an accented letter followed by an ASCII letter, as in the bytes of `résumé`, forms a valid GBK pair.
- **Shift_JIS, EUC-KR and Big5 are never returned**, although the source has a score for each. Their byte pairs are subsets of the GBK pairs and a tie goes to GBK, so such input is usually reported as `GBK`, and sometimes as `UTF-8` under rule 3.
- `detect` can return `GBK`, which `decode` does not support.

## `is_utf8(data: list[int]) -> bool`

Checks the structure of the sequences: each lead byte is followed by the right number of continuation bytes. It is not a strict validator. It also returns `True` for overlong forms (such as `C0 AF`), encoded surrogates (`ED A0 80`) and values above U+10FFFF. See [error handling](transcoding.md#invalid-input) before decoding untrusted data.
