# ETC (Image format)

## Header
| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x4    | Data size   |
| 0x04   | 0x2    | Mipmap count |
| 0x06   | 0x2    | Width       |
| 0x08   | 0x2    | Height      |
| 0x0A   | 0x2    | Width2?\*   |
| 0x0C   | 0x2    | Height2?\*  |
| 0x0E   | 0x2    | Flags?\*\*  |

__\*__ These fields appears to be copies of the Width and Height fields, however their
real purpose is currently unknown.

__\*\*__ This field appears to be flags. When the value is 0x20 the image format is
ETC1A4, while when the value is 0x18 the image format is ETC1.
