# charset module map

Import name: `charset`

| File | Contents |
|------|----------|
| `__init__.tg` | Public API: constants, `decode`, `encode`, `transcode`, re-exports |
| `_detect.tg` | `detect`, `sniff_bom`, `is_utf8` |
| `_utf8.tg` | `utf8_decode`, `utf8_encode`, `_utf8_check` |
| `_utf16.tg` | `utf16le_decode`, `utf16be_decode` |
| `_windows1252.tg` | `win1252_decode`, `win1252_encode`, `_WIN1252_HIGH` table |
| `docs/` | User documentation, start at [docs/README.md](docs/README.md) |

## Public API

```tigr
import charset

# Constants
charset.UTF_8      # "UTF-8"
charset.UTF_16LE   # "UTF-16LE"
charset.UTF_16BE   # "UTF-16BE"
charset.LATIN_1    # "windows-1252"
charset.GBK        # "GBK"

# Functions
charset.detect(data)               # -> str encoding name
charset.sniff_bom(data)            # -> str or ""
charset.is_utf8(data)              # -> bool
charset.decode(data, encoding)     # -> str
charset.encode(text, encoding)     # -> list[int]
charset.transcode(data, from, to)  # -> list[int]
```
