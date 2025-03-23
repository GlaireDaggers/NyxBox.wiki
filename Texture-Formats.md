There are 6 possible formats for textures - five uncompressed formats, and one block-based compressed formats:
- RGB565 (uncompressed, 16bpp)
- RGBA5551 (uncompressed, 16bpp)
- RGBA4444 (uncompressed, 16bpp)
- RGBA8888 (uncompressed, 32bpp)
- A8 (uncompressed, 8bpp)
- NXTC (compressed, 4bpp)

## Texture Compression: NXTC
NXTC ("NyX Texture Compression") is a block based compressed texture format inspired by Color Cell Compression. Textures are divided into 4x4 blocks, and each block encodes a single 24-bit RGB "median color", an 8-bit "luma deviation scale", and finally an array of 16 "luma selectors", each a 2-bit index into the table [-1.0, -0.25, 0.25, 1.0]. The selected value is multiplied against the luma deviation scale and added to each R,G,B channel of the median color, clamped to the [0..255] range.
The total size of each block is 64 bits.

NXTC cannot encode transparency - however, the dual texture pipeline can be used to combine an NXTC compressed texture with a separate A8 alpha mask.

## Texture Swizzle
Textures may optionally be swizzled, which is strongly encouraged to reduce cache misses & improve rendering speed. For uncompressed textures, swizzling is performed per pixel. For compressed textures, swizzling is performed per block.
When swizzling is enabled, column "x" and row "y" bits are simply interleaved as follows to obtain the actual in-memory index of a given pixel or block:

```
<-- msb                           lsb -->
y15|x15|y14|x14|y13|x13| ... |y1|x1|y0|x0
```