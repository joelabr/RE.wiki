# ARCH
An ARCH file is a type of archive. Each file in the archive is compressed with [Byte Pair
Encoding] [1] if compressed. (At the time this was written, no archive have been found
where the files are not compressed.)

## Header
| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x4    | Signature ("ARCH") |
| 0x04   | 0x4    | Number of files |
| 0x08   | 0x4    | Name Table offset |
| 0x0C   | 0x4    | File Allocation Table offset |
| 0x10   | 0x4    | Name Index Table offset |
| 0x14   | 0x4    | Data section offset |

## Name Table
| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x4    | Section size |
| 0x04   | 0x4    | Number of names |
| 0x08   | -      | List of all names\* |

__\*__ Each name is stored in a null-terminated string.


## File Allocation Table (FAT)
Each entry in the File Allocation Table has the following structure:

| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x4    | Compressed size |
| 0x04   | 0x4    | Uncompressed size |
| 0x08   | 0x4    | Data offset (relative to the data section offset) |
| 0x0C   | 0x2    | Name offset (in Name Table section) |
| 0x0E   | 0x2    | Unknown (Compressed/Not compresssed?) |

## Name Index Table
The purpose of the Name Index Table is currently unknown. It might be used to define the
loading/reading order of the files in the archive. The reason for this theory is that
the indices doesn't always correspond with the order the files appear in the archive.

Each entry in the Name Index Table has the following structure:

| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x2    | Index |
| 0x02   | 0x2    | Name offset (in Name Table section) |

[1]: https://en.wikipedia.org/wiki/Byte_pair_encoding "Byte Pair Encoding"
