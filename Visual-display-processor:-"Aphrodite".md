The VDP in NyxBox, codenamed "Aphrodite", is responsible for drawing 3D graphics to a framebuffer, which can later be presented to the screen. It is a tile based fixed function renderer - each tile core can independently render a 32x32 portion of the screen.

A handful of registers are visible to the CPU, memory mapped at h3000000. These registers are as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h3000000 | bit 0..3: tile core N reset, bit 4..7: tile core N cmd fifo empty, bit 8..11: tile core N cmd fifo full, bit 12..15: tile core N busy | Read/Write |
| CMD0     | h3000004 | Write to push word onto tile core 0 command FIFO | Read/Write |
| CMD1     | h3000008 | Write to push word onto tile core 1 command FIFO | Read/Write |
| CMD2     | h300000C | Write to push word onto tile core 2 command FIFO | Read/Write |
| CMD3     | h3000010 | Write to push word onto tile core 3 command FIFO | Read/Write |

## Reset/initialization
On startup or reset, the CPU should reset each tile core. This can be done by setting the first four bits of STATUS to b0000, waiting for a bit, and then setting the first four bits to b1111.

## Commands
There are four tile cores available, and commands can be issued to each of them by writing to the associated command port (as long as the tile core's command FIFO is not full - you should first poll bits 8..11 in STATUS before writing to the register)

| Value | Operation | Header (low 24 bits) | Parameters |
| -------- | -------- | ----- | ----- |
| h00 | Set Register | Register number | word 0: Value |
| h01 | Clear tile color | n/a | word 0: RGBA color |
| h02 | Clear tile depth+stencil | n/a | word 0: 24-bit depth, 8-bit stencil |
| h03 | Read tile color from framebuffer | n/a | n/a |
| h04 | Write tile color to framebuffer | n/a | n/a |
| h05 | Draw triangles | Number of triangles | word 0: triangle start address |

## Tile core registers
Each tile core has the following registers:

| Number | Name | Usage |
| -------- | -------- | ----- |
| 0 | FBADDR | Address of the framebuffer in shared memory |
| 1 | FBDIM | Size of the framebuffer in pixels (low 16 bits: width, high 16 bits: height) |
| 2 | TOFFS | Position of the tile within the framebuffer (low 16 bits: x offset, high 16 bits: y offset) |
| 3 | BLCONF | Blend configuration (1 bit: blend_enable, 4 bits: blend_src, 4 bits: blend_dst, 1 bit: blend_op, 1 bit: alpha_test_enable, 8 bits: alpha_ref) |
| 4 | DSCONF | Depth+stencil configuration (1 bit: depth_test_enable, 1 bit: depth_write_enable, 3 bits: depth_cmp, 1 bit: stencil_test_enable, 3 bits: stencil_cmp, 8 bits: stencil_mask, 8 bits: stencil_ref, 3 bits: stencil_fail, 3 bits: stencil_pass) |
| 5 | TXCONF | Texture configuration (1 bit: tex_enable, 3 bits: tex_fmt, 1 bit: swizzle_enable, 4 bits: tex_size, 1 bit: enable_mip, 1 bit: enable_filter, 1 bit: wrap_s, 1 bit: wrap_t) |
| 6 | TXADDR | Address of texture in shared memory |
| 7 | FCONF | Fog config (1 bit: fog enable, 24 bits: fog color) |
| 8..23 | FTBL | Fog density table (64 bytes) |

## Triangle Layout
When submitting triangles to be drawn by a tile core, each triangle is 21 words (84 bytes) and has the following layout:

| Byte offset | Name | Usage |
| -------- | -------- | ----- |
| 0 | POS0 | Vertex 0 screen position (low 16 bits: X, high 16 bits: Y) |
| 4 | POS1 | Vertex 1 screen position (low 16 bits: X, high 16 bits: Y) |
| 8 | POS2 | Vertex 2 screen position (low 16 bits: X, high 16 bits: Y) |
| 12 | SR | Starting R color (12.12 fixed point) |
| 15 | SG | Starting G color (12.12 fixed point) |
| 18 | SB | Starting B color (12.12 fixed point) |
| 21 | SA | Starting A color (12.12 fixed point) |
| 24 | SZ | Starting Z coord (12.12 fixed point) |
| 27 | SSW | Starting S/W coord (12.12 fixed point) |
| 30 | STW | Starting T/W coord (12.12 fixed point) |
| 33 | SWR | Starting 1/W coord (12.12 fixed point) |
| 36 | DRDX | R delta wrt X (12.12 fixed point) |
| 39 | DRDY | R delta wrt Y (12.12 fixed point) |
| 42 | DGDX | G delta wrt X (12.12 fixed point) |
| 45 | DGDY | G delta wrt Y (12.12 fixed point) |
| 48 | DBDX | B delta wrt X (12.12 fixed point) |
| 51 | DBDY | B delta wrt Y (12.12 fixed point) |
| 54 | DADX | A delta wrt X (12.12 fixed point) |
| 57 | DADY | A delta wrt Y (12.12 fixed point) |
| 60 | DZDX | Z delta wrt X (12.12 fixed point) |
| 64 | DZDY | Z delta wrt Y (12.12 fixed point) |
| 67 | DSWDX | S/W coord delta wrt X (12.12 fixed point) |
| 70 | DSWDY | S/W coord delta wrt Y (12.12 fixed point) |
| 73 | DTWDX | T/W coord delta wrt X (12.12 fixed point) |
| 76 | DTWDY | T/W coord delta wrt Y (12.12 fixed point) |
| 79 | DWRDX | 1/W coord delta wrt X (12.12 fixed point) |
| 82 | DWRDY | 1/W coord delta wrt Y (12.12 fixed point) |

The "starting" values are actually given as relative to an AABB encompassing the triangle, not the first vertex of the triangle. These values should be computed for the top left corner of the triangle's bounds using barycentric interpolation, and the delta X/Y values give the change in the associated value for each 1-pixel step along X or Y.

## BLEND FACTOR
Source/destination blend factors as configured in the BLCONF register may be given as one of the following:
| Value | Name |
| -------- | -------- |
| 0 | ZERO |
| 1 | ONE |
| 2 | SRC_ALPHA |
| 3 | DST_ALPHA |
| 4 | SRC_COLOR |
| 5 | DST_COLOR |
| 6 | INV_SRC_ALPHA |
| 7 | INV_DST_ALPHA |
| 8 | INV_SRC_COLOR |
| 9 | INV_DST_COLOR |

## BLEND OP
The blend operation as configured in the BLCONF register is either 0 (result = dst + src) or 1 (result = dst - src)

## COMPARE OP
The depth and stencil compare ops as configured in the DSCONF register may be given as one of the following:
| Value | Name |
| -------- | -------- |
| 0 | NEVER |
| 1 | ALWAYS |
| 2 | EQUAL |
| 3 | NOTEQUAL |
| 4 | LESS |
| 5 | GREATER |
| 6 | LEQUAL |
| 7 | GEQUAL |

## STENCIL FAIL/PASS OP
The stencil fail/pass op as configured in the DSCONF register determines what value is written to the stencil buffer and may be given as one of the following:
| Value | Name |
| -------- | -------- |
| 0 | KEEP |
| 1 | REPLACE |
| 2 | INC |
| 3 | DEC |
| 4 | INC_SAT |
| 5 | DEC_SAT |

## TEXTURE FORMAT
The texture format as configured in the TXCONF register may be given as one of the following:
| Value | Name |
| -------- | -------- |
| 0 | RGB565 |
| 1 | RGBA5551 |
| 2 | RGBA8888 |
| 3 | L8 |
| 4 | A8 |
| 5 | NXTC |

## TEXTURE SIZE
Texture size is given as log2 of texture size. For example, a 512x512 texture would give a texture size of "9".