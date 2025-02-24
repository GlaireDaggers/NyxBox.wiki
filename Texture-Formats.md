There are 6 possible formats for textures - four uncompressed formats, and two block-based compressed formats:
- RGB565 (uncompressed, 16bpp)
- RGBA5551 (uncompressed, 16bpp)
- RGBA4444 (uncompressed, 16bpp)
- RGBA8888 (uncompressed, 32bpp)
- NBTC0 (compressed, 4bpp)
- NBTC1 (compressed, 4bpp)

## Texture Compression: NBTC
NBTC ("Nyx-Box Texture Compression") is a block based compressed texture format inspired by Color Cell Compression. Textures are divided into 4x4 blocks, and each block encodes a pair of 24-bit colors plus a 16-bit mask, where each bit selects one of the two colors. There are two possible modes, which defines the format of the color pair: Mode 0 stores colors as RGB888, Mode 1 stores colors as RGBA6666.
The total size of each block is 64 bits.

## Texture Swizzle
Textures may optionally be swizzled, which is strongly encouraged to reduce cache misses & improve rendering speed. For uncompressed textures, swizzling is performed per pixel. For compressed textures, swizzling is performed per block.
When swizzling is enabled, column "x" and row "y" bits are simply interleaved as follows to obtain the actual in-memory index of a given pixel or block:

```
<-- msb                           lsb -->
y15|x15|y14|x14|y13|x13| ... |y1|x1|y0|x0
```