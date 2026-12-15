# tigr_charset

Charset detection and transcoding for Tigr: detect an encoding from bytes or a BOM, decode UTF-8, windows-1252 (Latin-1), UTF-16LE and UTF-16BE, and encode UTF-8 and windows-1252. A conceptual port of [encoding_rs](https://github.com/hsivonen/encoding_rs). CJK encodings cannot be decoded or encoded. Verified on Windows x64.

## Install

```sh
daomai install tigr_charset
```

## Quick start

```tigr
import charset

def main() -> None:
    data: list[int] = [0xEF, 0xBB, 0xBF, 0x48, 0x65, 0x6C, 0x6C, 0x6F]
    print(charset.detect(data))                                 # UTF-8
    print(charset.transcode([0x80], "windows-1252", "UTF-8"))   # [226, 130, 172]

main()
```

## Imports

| Import | Gives | Pages |
|---|---|---|
| `charset` | detection, BOM sniffing, decoding, encoding, transcoding, encoding names | [Detection](charset/docs/detection.md), [Transcoding](charset/docs/transcoding.md) |

Full index: [charset/docs/README.md](charset/docs/README.md). Licence: MIT or Apache-2.0, see [LICENSE-MIT](charset/LICENSE-MIT), [LICENSE-APACHE](charset/LICENSE-APACHE) and [LICENSE-UPSTREAM](charset/LICENSE-UPSTREAM).
