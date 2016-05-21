# pack (.inc and .dat)
Archive format used in Ace Attorney Trilogy for Nintendo 3DS. The data is stored in
pack.dat. The information about each file in the pack.dat is stored in pack.inc.

## pack.inc structure
Each entry in pack.inc is structured as follows:

| Offset | Length | Description |
|--------|--------|-------------|
| 0x00   | 0x8?   | Offset in pack.dat |
| 0x08   | 0x4?   | Uncompressed size?  |
| 0x0C   | 0x4    | Compressed size |
| 0x10   | 0x4    | Checksum?   |
