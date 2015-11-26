# TEX (TEXture)

## Header
| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x4    | Signature ("TEX\0") |
| 0x04   | 0x2?   | Unknown1 |
| 0x06   | 0x1?   | Unknown2 |
| 0x07   | 0x1?   | Unknown3 |
| 0x08   | 0x1    | Number of mipmaps (per sub-image) |
| 0x09   | 0x3    | The texture size represented by 2\*3 nibbles (see note below) |
| 0x0C   | 0x1    | Number of sub-images |
| 0x0D   | 0x2    | Texture type (see table below) |
| 0x0E   | 0x1    | Padding? |


**Note on texture size:**
The width and height are each stored in 3 nibbles (12 bits). If the 3 bytes (0x09 -
0xB) are read in little endian order, the height can be found in the first 3 nibbles and
the width in the lower 3 nibbles.

To get the height of the texture the first 3 nibbles have to be shifted 1 time to the
left. To get the width of the texture, the last 3 nibbles have to be shifted 2 times.

Example:

    40 00 08 (The order of the bytes in the TEX file)
    
    08 00 40 (After reading the bytes in little endian order)

    Height = 0x080 << 1 = 256
    Width  = 0x040 << 2 = 256

    Thus the texture dimensions are 256 x 256 (Width x Height)

### Texture types
| Type  | Description |
|-------|-------------|
| 0x102 | RGB565? |
| 0x103 | RGBA8888 |
| 0x105 | I8/A8 |
| 0x107 | IA8 |
| 0x10B | ETC1 Compressed Texture|
| 0x10C | ETC1A4 Compressed Texture|
| 0x10E | I4/A4 |
| 0x10F | I4/A4 |
| 0x110 | I8/A8 |
| 0x111 | RGB888 |

I = Luminance, A = Alpha
The numbers represent number of bits, eg. RGB888 means 8-bits per Red, Green and Blue
channel.

The '/' in some of the descriptions above means that the type has not been fully
determined yet and could be either of the given types.

## Unknown section
This section follows directly after the header. It is only present if Unknown2 is not 0.

## Sub-image and Mipmap offset table
This table contains the offset to each sub-image and mipmap in the TEX file.  The table
starts with the offset to the first sub-image and the offsets to its mipmaps,

For example, the table in a TEX file with 2 sub-images and 3 mipmaps/sub-image will have
the following structure:

    Mipmap 1-1, Mipmap 1-2, Mipmap 1-3, Mipmap 1-4,
    Mipmap 2-1, Mipmap 2-2, Mipmap 2-3, Mipmap 2-4

Mipmap X-1 is the texture with the dimensions specified by the texture size in the header.
