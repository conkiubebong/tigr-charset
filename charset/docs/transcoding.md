# Decoding, encoding and transcoding

```tigr
import charset

def main() -> None:
    text = charset.decode([0x80, 0x35], charset.LATIN_1)        # euro sign, then "5"
    print(len(text))                                            # 2
    print(charset.encode(text, charset.UTF_8))                  # [226, 130, 172, 53]
    print(charset.transcode([0x80], "windows-1252", "UTF-8"))   # [226, 130, 172]
    print(charset.decode([0xFF, 0xFE, 0x41, 0x00], charset.UTF_16LE))   # A

main()
```

## Encoding names

Names are matched exactly, including case: `"utf-8"` or `"latin1"` are not recognised.

| Constant | Value |
|---|---|
| `charset.UTF_8` | `"UTF-8"` |
| `charset.UTF_16LE` | `"UTF-16LE"` |
| `charset.UTF_16BE` | `"UTF-16BE"` |
| `charset.LATIN_1` | `"windows-1252"` |
| `charset.GBK` | `"GBK"` |
| `charset.GB18030` | `"gb18030"` |
| `charset.SHIFT_JIS` | `"Shift_JIS"` |
| `charset.EUC_JP` | `"EUC-JP"` |
| `charset.EUC_KR` | `"EUC-KR"` |
| `charset.BIG5` | `"Big5"` |

## `decode(data: list[int], encoding: str) -> str`

Supports `UTF-8`, `windows-1252`, `UTF-16LE` and `UTF-16BE`. Any other name returns `""`.

- UTF-16 decoding skips a leading BOM. UTF-8 decoding keeps it, as a U+FEFF character at the start of the result.
- UTF-16 decoding handles surrogate pairs and ignores an odd trailing byte.

## `encode(text: str, encoding: str) -> list[int]`

Supports `UTF-8` and `windows-1252`. Any other name, including UTF-16, returns `[]`. For windows-1252, a character that the encoding cannot represent becomes `?` (`0x3F`).

## `transcode(data: list[int], from_enc: str, to_enc: str) -> list[int]`

The same as `encode(decode(data, from_enc), to_enc)`. An unsupported source encoding therefore gives `[]`, the same result as empty input.

## Invalid input

An unsupported encoding name gives an empty result, not an error.

In UTF-8 input, an invalid lead byte or a missing continuation byte becomes U+FFFD. In UTF-16 input, a lone or unpaired surrogate becomes U+FFFD.

**`decode` with `UTF-8` raises `ValueError`** when the bytes encode a surrogate (such as `ED A0 80`) or a value above U+10FFFF. [`is_utf8`](detection.md#is_utf8data-listint---bool) does not reject these, so checking with it first does not prevent the error.
