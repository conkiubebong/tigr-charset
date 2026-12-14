# tigr-charset documentation

- [Detection](detection.md): `detect`, `sniff_bom`, `is_utf8`, and the limits of the heuristics.
- [Decoding, encoding and transcoding](transcoding.md): `decode`, `encode`, `transcode`, the encoding names, and error handling.

Import the module with `import charset`. Bytes are a `list[int]` with values 0 to 255.

## What is supported

| Encoding name | `decode` | `encode` | `sniff_bom` | `detect` can return it |
|---|---|---|---|---|
| `UTF-8` | yes | yes | yes | yes |
| `windows-1252` | yes | yes | no | yes |
| `UTF-16LE`, `UTF-16BE` | yes | no | yes | only with a BOM |
| `GBK` | no | no | no | yes |
| `gb18030`, `Shift_JIS`, `EUC-JP`, `EUC-KR`, `Big5` | no | no | no | no |

The module has a name constant for every encoding in the table, including the ones it cannot convert.

## Platforms

Verified on Windows x64. Other targets have not been verified.

## Where the code is

The [module map](../MODULE_MAP.md) lists each file and its contents.
