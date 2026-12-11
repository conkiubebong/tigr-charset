# tigr-charset

Charset detection and transcoding for Tigr. Detect encoding from bytes, transcode between UTF-8, Latin-1 (windows-1252), UTF-16LE, UTF-16BE, and others. Port of [encoding_rs](https://github.com/nicowillis/encoding_rs) concepts (Mozilla, MIT/Apache-2.0).

## Install

```sh
daomai install tigr-charset
```

## Usage

```tigr
import charset

# Detect encoding from bytes
data: list[int] = [0xEF, 0xBB, 0xBF, 0x48, 0x65, 0x6C, 0x6C, 0x6F]
enc = charset.detect(data)   # "UTF-8" (BOM detected)

# Decode bytes to str
text = charset.decode(data, "UTF-8")

# Encode str to bytes
bytes_out = charset.encode("Hello", "UTF-8")

# Transcode windows-1252 to UTF-8
w1252_bytes: list[int] = [0x80]  # euro sign in windows-1252
utf8_bytes = charset.transcode(w1252_bytes, "windows-1252", "UTF-8")

# BOM sniffing
bom = charset.sniff_bom(data)   # "UTF-8"

# Validate UTF-8
ok = charset.is_utf8(data)
```

## API

### Constants

| Name | Value |
|------|-------|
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

### Functions

**`detect(data: list[int]) -> str`**
Returns the most likely encoding name. Checks BOM first; falls back to heuristics. Returns one of: `"UTF-8"`, `"UTF-16LE"`, `"UTF-16BE"`, `"windows-1252"`, `"GBK"`, `"Shift_JIS"`, `"EUC-KR"`, `"Big5"`.

**`sniff_bom(data: list[int]) -> str`**
Returns encoding name from leading BOM bytes, or `""` if no BOM.

**`is_utf8(data: list[int]) -> bool`**
Returns `True` if data is valid UTF-8.

**`decode(data: list[int], encoding: str) -> str`**
Decode bytes to a Tigr string. Supported encodings: `"UTF-8"`, `"windows-1252"`, `"UTF-16LE"`, `"UTF-16BE"`. Returns `""` for unsupported encodings.

**`encode(text: str, encoding: str) -> list[int]`**
Encode a Tigr string to bytes. Supported encodings: `"UTF-8"`, `"windows-1252"`. Returns `[]` for unsupported encodings. Characters not representable in windows-1252 are substituted with `?` (0x3F).

**`transcode(data: list[int], from_enc: str, to_enc: str) -> list[int]`**
Shorthand for `encode(decode(data, from_enc), to_enc)`.

## License

MIT OR Apache-2.0. See `charset/LICENSE-MIT`, `charset/LICENSE-APACHE`, and `charset/LICENSE-UPSTREAM` for details.
