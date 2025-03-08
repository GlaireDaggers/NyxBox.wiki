The VDP in NyxBox, codenamed "Aphrodite", is responsible for processing user commands, drawing 3D graphics, & presenting the rendered framebuffer to the screen.

A handful of registers are visible to the CPU, memory mapped at h3000000. These registers are as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h3000000 | bit 0: reset/ready, bit 1: cmd FIFO empty, bit 2: cmd FIFO full, bit 3: sync FIFO empty, bit 4: sync FIFO full, bit 5: error status | Read/Write |
| CMD      | h3000004 | Write to push word onto command FIFO. Read to pull word from sync FIFO | Read/Write |
| DISPLAY  | h3000008 | bit 0..1: display cable type, bit 2: display enable, bit 3: enable anti-flicker filter, bit 4..7: display mode | Read/Write |

## Reset/initialization
On startup or reset, the CPU should issue a reset to the VDP. This can be done by writing a value with bit 0 set to the STATUS register. The CPU should then poll the STATUS register - while bit 0 is set, the VDP is still in reset. Once bit 0 is unset, the VDP is ready to receive commands.

## Error mode
Bit 3 of STATUS can be polled to check if an error has been encountered. In this case the VDP will need to be reset.

## Display mode
The least significant 2 bits of DISPLAY indicate which type of cable is currently plugged in, and is one of the following values:
| Value | Cable type  |
| ---- | ---- |
| 00 | VGA |
| 01 | Composite |
| 10 | S-Video |

Bit 2 of DISPLAY can be used to enable or disable the display. Writing a value with bit 2 set enables the display, writing a value with bit 2 unset blanks the display.

Bit 3 of DISPLAY enables anti-flicker filtering. This applies a vertical lowpass filter to the image to reduce flickering artifacts when outputting interlaced video.

Bits 4..6 of DISPLAY indicate output display mode. This is one of the following values:

| Value | Display mode |
| ---- | ---- |
| 0 | VGA 320x240p 60Hz |
| 1 | VGA 640x480p 60Hz |
| 2 | NTSC 320x240p 60Hz |
| 3 | NTSC 640x480p 30Hz |
| 4 | NTSC 640x480i 60Hz |
| 5 | PAL 320x288p 50Hz |
| 6 | PAL 640x576p 25Hz |
| 7 | PAL 640x576i 50Hz |

NOTES:
- The display mode must be selected according to the type of cable connected (if a VGA cable is connected, but an NTSC or PAL mode is selected, no image will be displayed).
- NTSC or PAL modes should be selected based on the region a game is intended to be released in - attempting to use a mode incompatible with a user's television may produce a distorted image.

## Command Queues
The CMD register is used to push command packets onto the command FIFO. Each command packet begins with a 32-bit header, optionally followed by parameter words.

The command types are as follows:
| Value | Command type | Header | Params |
| ---- | ---- | ---- | ---- |
| h00 | Write internal register | u8 cmd, u24 register index | Word 0: register value |
| h01 | Draw triangle list | u8 cmd, u24 primitive count | Word 0: address |
| h02 | Draw triangle strip | u8 cmd, u24 primitive count | Word 0: address |
| h03 | Draw line list | u8 cmd, u24 primitive count | Word 0: address |
| h04 | Draw line strip | u8 cmd, u24 primitive count | Word 0: address |
| h05 | Clear color | u8 cmd | Word 0: color (RGBA) |
| h06 | Clear depth+stencil | u8 cmd | Word 0: depth (u24) + stencil (u8) |
| h07 | Copy EFB -> VRAM | u8 cmd | Word 0: VRAM address |
| h08 | Copy EFB -> XFB | u8 cmd | n/a |
| hFF | Sync | u8 cmd, u24 token | n/a |

## Command Synchronization
When a "Sync" command is processed, a token is pushed onto the sync FIFO and an interrupt is generated. Reading from the CMD register will pull words from the sync FIFO. This can be used to synchronize the CPU and GPU, wait until specific workloads have been processed on the GPU, etc. For example, if a list of commands renders into the EFB and then copies into VRAM, the CPU can use the Sync command to wait until rendering is finished and then DMA the copied framebuffer data into main RAM.

## Internal VDP registers
These "registers" are used to control various aspects of how geometry is rendered. To avoid having to explicitly synchronize with the VDP, these registers can only be set from a command queue.

| Register Number | Register | Usage |
| -------- | -------- | ----- |
| 0 | FBDIM | lower 16 bits: framebuffer width, upper 16 bits: framebuffer height |
| 1 | VSTRIDE | Size of each vertex in a submitted draw list (in words) |
| 2 | VPOS | Offset of "position" field from start of vertex |
| 3 | VNRM | Offset of "normal" field from start of vertex |
| 4 | VTX0 | Offset of "tex0" field from start of vertex |
| 5 | VTX1 | Offset of "tex1" field from start of vertex |
| 6 | VCL0 | Offset of "col0" field from start of vertex |
| 7 | VCL0 | Offset of "col1" field from start of vertex |
| 8..23 | PMTX00 .. PMTX33 | 4x4 column major transform matrix applied to "position" |
| 24..39 | NMTX00 .. NMTX33 | 4x4 column major transform matrix applied to "normal" |
| 40..51 | T0MTX00 .. T0MTX21 | 3x2 column major transform matrix applied to "tex0" |
| 52..63 | T1MTX00 .. T1MTX21 | 3x2 column major transform matrix applied to "tex1" |
| 64 | LBASE | Base lighting RGB |
| 65 | L0FLAG | Light 0 flags (bit 0: enable, bit 1: omni, bit 2: dist atten, bit 3: angle atten) |
| 66..68 | L0POSX/Y/Z | Light 0 position |
| 69..71 | L0DIRX/Y/Z | Light 0 direction |
| 72 | L0DC | Light 0 distance attenuation (constant) |
| 73 | L0DL | Light 0 distance attenuation (linear) |
| 74 | L0DQ | Light 0 distance attenuation (quadratic) |
| 75 | L0A0 | Light 0 cos inner angle |
| 76 | L0A1 | Light 0 cos outer angle |
| 77 | L0A1 | Light 0 color |
| 78..175 | (L1..L7 params) | (see L0 params above) |
| 176 | FOGENCOL | bit 0: fog enable, bit 8..31: 24-bit RGB |
| 177..192 | FOGTBL0..FOGTBL63 | Array of 64 1-byte values for fog density lookup |
| 193 | CLIPXY | lower 16 bits: clip rect X, upper 16 bits: clip rect Y |
| 194 | CLIPWH | lower 16 bits: clip rect width, upper 16 bits: clip rect height |
| 195 | VPXY | lower 16 bits: viewport rect X, upper 16 bits: viewport rect Y |
| 196 | VPWH | lower 16 bits: viewport rect width, upper 16 bits: viewport rect height |
| 197 | DSCONF | bit 0: depth write enable, bit 1: depth test enable, bit 2..4: depth compare op, bit 5: stencil write enable, bit 6: stencil test enable, bit 7..14: stencil mask, bit 15..22: stencil ref, bit 23..25: stencil compare op, bit 26..28: stencil pass op, bit 29..31: stencil fail op |
| 198 | BCONF | bit 0: blend enable, bit 1..2: blend equation, bit 3..6: src factor, bit 7..10: dst factor |
| 199 | CULL | bit 0: enable backface culling, bit 1: winding order |
| 200 | TUCONF | bit 0: enable, bit 1: filter, bit 2: wrap U, bit 3: wrap V, bit 4..6: format, bit 7..9: log2(size x) - 1, bit 10..12: log2(size y) - 1, bit 13: swizzle enable, bit 14: mip enable, bit 15: reserved (repeat for remaining 16 bits - lower 16 bits correspond to TU0, upper 16 bits correspond to TU1 |
| 201 | TU0ADDR | Address of texture to be sampled by TU0 |
| 202 | TU1ADDR | Address of texture to be sampled by TU1 |
| 203 | TCOMBINE | bit 0..2: tex combine, bit 3..5: vtx combine |

## EFB, XFB, and VRAM
There are three pieces of memory associated with the VDP.
- The EFB contains the framebuffer that is currently being rendered. The FBDIM register is used to set the dimensions of this framebuffer, up to a maximum of 640x576.
- The XFB contains the framebuffer that is scanned to the video output hardware. When a frame has finished rendering, it must be copied to the XFB in order to present it to the screen. The dimensions of this buffer are controlled via the mode bits of the DISPLAY register.
- VRAM contains both vertex & data.

## Fog Lookup
When fog is enabled (bit 0 of FOGENCOL), a fog density will be calculated per pixel and used to blend a fog color with the final output color. The fog density is calculated by using the interpolated z/w coordinate to index into the 64-entry "fog table", linearly interpolating between neighboring table entries as needed.

Thus, in order to implement fog effects, fog density values across the entire depth range must be precalculated. You may compute a "distance" value for each table entry using the following formula:

```
for (int i = 0; i < 64; i++) {
    float depth = (float)i / 64.0;
    float dist = 2.0 * z_near * z_far / (z_far + z_near - depth * (z_far - z_near));
    // compute fog density from 'dist' coordinate
}
```

## Depth Compare Op
Allowed values for depth compare op (encoded in bits 2..4 of DCONF register):
| Value | Type |
| -------- | -------- |
| 0 | NEVER |
| 1 | ALWAYS |
| 2 | EQUAL |
| 3 | NOTEQUAL |
| 4 | LESS |
| 5 | LEQUAL |
| 6 | GREATER |
| 7 | GEQUAL |

## Stencil Op
Allowed values for stencil pass/fail ops (encoded in bits 26..28 and 29..31 of DCONF register):
| Value | Type |
| -------- | -------- |
| 0 | KEEP |
| 1 | REPLACE |
| 2 | ZERO |
| 3 | INC |
| 4 | DEC |
| 5 | INC_WR |
| 6 | DEC_WR |
| 7 | INVERT |

## Blend Equation
Allowed values for blend equation (encoded in bits 1..2 of BCONF register):
| Value | Type |
| -------- | -------- |
| 0 | ADD |
| 1 | SUBTRACT |
| 2 | INV_SUBTRACT |

## Blend Factor
Allowed values for src & dst factors (encoded in bits 3..6 and bits 7..10 of BCONF register):
| Value | Type |
| -------- | -------- |
| 0 | ZERO |
| 1 | ONE |
| 2 | SRC_COLOR |
| 3 | SRC_ALPHA |
| 4 | INV_SRC_COLOR |
| 5 | INV_SRC_ALPHA |
| 6 | DST_COLOR |
| 7 | DST_ALPHA |
| 8 | INV_DST_COLOR |
| 9 | INV_DST_ALPHA |

## Texture Format
Allowed values for texture format (encoded in bits 4..6 and bits 20..22 of TUCONF register):
| Value | Type |
| -------- | -------- |
| 0 | RGB565 |
| 1 | RGBA5551 |
| 2 | RGBA4444 |
| 3 | RGBA8888 |
| 4 | A8 |
| 5 | NXTC |

## Texture/Vertex Combine Op
Allowed values for tex combine op (encoded in bits 0..2 and 3..5 of TCOMBINE register):
| Value | Type |
| -------- | -------- |
| 0 | NONE |
| 1 | ADD |
| 2 | SUB |
| 3 | MIX |
| 4 | MUL |
| 5 | DOT3 |

## Addressing
Note: All address & stride values provided to the VDP are in units of **32-bit words**, not bytes.

## Vertex Unit
The draw commands (draw triangle list/strip, draw line list/strip) take as input a list of vertices in the following format:

- vec3 position
- vec3 normal
- vec2 texcoord0
- vec2 texcoord1
- ubyte4 color0
- ubyte4 color1

The exact layout of each vertex can be configured by the vertex layout registers - controlling stride of each vertex in words as well as offset of each individual field above from a given vertex address. Note that technically "normal" is optional - all lights can be disabled & "lbase" can be set to pure white to disable lighting, and the normal field will therefore be unused. Additionally, "texcoord0" and "texcoord1" will be similarly unused if the associated texture unit is disabled.

Position will be transformed by the matrix specified in the PMTX* registers. Normal will be transformed by the matrix specified in the NMTX* registers. Texcoord 0 and 1 will be modified by the matrices specified in T0MTX* and T1MTX*, respectively. Finally, up to 8 lights specified in the L* light param registers will be used along with the normal to shade the vertex, the results of which are multiplied against color0.

## Texture Combine Pipeline
The VDP features a three-step texture combine pipeline - first, the output of TU0 and TU1 are combined. Next, this is combined with color0. Finally, this is summed with color1. This pipeline can be visualized as follows:

```
┌──────┐    ┌──────┐
│ TU0  │    │ TU1  │
└──────┘    └──────┘
   ║  ┌──────┐  ║
   ╚═>A (OP) B<═╝
      └──────┘
┌──────┐  ║
│ COL0 │  ╚═════╗
└──────┘        ║
   ║  ┌──────┐  ║  ┌──────┐
   ╚═>A (OP) B<═╝  │ COL1 │
      └──────┘     └──────┘
          ║  ┌─────┐  ║
          ╚═>A  +  B<═╝
             └─────┘
                ║
                ╨
              (out)
```
Note that the output of a texture unit will be plain white (255, 255, 255) if the unit is disabled.