# PACK
A PACK file is a type of archive found in the data of the game Virtue's Last Reward.

## Header
| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x4    | Magic header ("PACK") |
| 0x04   | 0x4    | Header size/Data offset |
| 0x08   | 0x4    | Number of files |

## File Entry
| Offset | Length | Description |
|--------|--------|-------------|
| 0x0    | 0x4    | File size   |
| 0x4    | 0x1?   | Character width?\* |
| 0x5    | 0x1    | Name length |
| 0x6    | [Name length] | File name |

__\*__ This field might represent the width of a character, i.e. how many bytes that are
needed to represent a character in the string. This is just an assumption based on
different string representations in different languages.
