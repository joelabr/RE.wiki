# ARC
An ARC file is a type of archive. The data of each file is compressed with [Zlib] [1].

## Header
| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x2    | Unknown1    |
| 0x02   | 0x4    | Number of files |

## File Entry
| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x40   | File name (Null-terminated string)  |
| 0x40   | 0x4    | File type\* |
| 0x44   | 0x4    | Compressed size |
| 0x48   | 0x4    | Uncompressed size |
| 0x4C   | 0x4    | Data offset |

__\*__ This seems to be some kind of identifier for different file types. The currently
known identifiers are listed below.

### File identifiers
The idetifiers look like some kind of checksum or hash, but this has not been confirmed.

| Identifier | File type |
|------------|-----------|
| 0x4E397417 | EAN       |
| 0x6D5AE854 | EFL       |
| 0x2d462600 | GFD       |
| 0x07F768AF | GII       |
| 0x242bb29a | GMD       |
| 0x22948394 | GUI       |
| 0x39C52040 | LCM       |
| 0x76820d81 | LMT       |
| 0x79C47B59 | MAD       |
| 0x58a15856 | MOD       |
| 0x2749c8a8 | MRL       |
| 0x272B80EA | PRP       |
| 0x51fc779f | SBC       |
| 0x15D782FB | SBK       |
| 0x4C0DB839 | SDL       |
| 0x1BCC4966 | SRQ       |
| 0x167DBBFF | STQ       |
| 0x241f5deb | TEX       |
| 0x0C41C74D | XFS       |
| 0x194BE415 | XFS       |
| 0x66B45610 | XFS       |
| 0x694348E3 | XFS       |

[1]: https://en.wikipedia.org/wiki/Zlib "Zlib"
