The VDP in NyxBox, codenamed "Aphrodite", is responsible for processing user commands, drawing 3D graphics, & presenting the rendered framebuffer to the screen.

A handful of registers are visible to the CPU, memory mapped at h3000000. These registers are as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h3000000 | bit 0: reset/ready, bit 1: cmd FIFO empty, bit 2: cmd FIFO full, bit 3..4: error status | Read/Write |
| CMD      | h3000004 | Write to push address of command queue onto FIFO. Read to retrieve token of last processed command queue | Read/Write |
| DISPLAY  | h3000008 | bit 0..1: display cable type, bit 2: display enable, bit 3: enable anti-flicker filter, bit 4..7: display mode, bit 8: interlace lineskip | Read/Write |

## Reset/initialization
On startup or reset, the CPU should issue a reset to the VDP. This can be done by writing a value with bit 0 set to the STATUS register. The CPU should then poll the STATUS register - while bit 0 is set, the VDP is still in reset. Once bit 0 is unset, the VDP is ready to receive commands.

## Error mode
Bits 3 and 4 of STATUS can be used to check if the VDP has encountered an error. The possible values are as follows:
| Value | Error condition |
| ---- | ---- |
| 00 | None/OK |
| 01 | Address alignment error |
| 10 | Command error |
| 11 | Reserved |

## Display mode
The least significant 2 bits of DISPLAY indicate which type of cable is currently plugged in, and is one of the following values:
| Value | Cable type  |
| ---- | ---- |
| 00 | VGA |
| 01 | Composite |
| 10 | S-Video |

Bit 2 of DISPLAY can be used to enable or disable the display. Writing a value with bit 2 set enables the display, writing a value with bit 2 unset blanks the display.

Bit 3 of DISPLAY enables anti-flicker filtering. This applies a vertical smoothing filter to the image to reduce flickering artifacts when outputting interlaced video.

Bits 4..7 of DISPLAY indicate output display mode. This is one of the following values:

| Value | Display mode |
| ---- | ---- |
| 00 | VGA 320x240p 60Hz |
| 01 | VGA 640x480p 60Hz |
| 02 | VGA 800x600p 60Hz |
| 03 | VGA 1024x768p 60Hz |
| 04 | NTSC 320x240p 60Hz |
| 05 | NTSC 640x480p 30Hz |
| 06 | NTSC 640x480i 60Hz |
| 07 | PAL 320x240p 50Hz |
| 08 | PAL 640x480p 25Hz |
| 09 | PAL 640x480i 50Hz |

Bit 8 of DISPLAY controls lineskip when outputting interlaced video. For a 640x480i signal, the display signal actually expects a 640x240 buffer in VRAM to draw as a single field. However, for convenience, you can enable "lineskip" which will instead draw every other line of a 640x480 buffer. In order to properly alternate fields when using lineskip, when setting the address of the next display buffer you should offset the address by a single line.

NOTES:
- The display mode must be selected according to the type of cable connected (if a VGA cable is connected, but an NTSC or PAL mode is selected, no image will be displayed).  
- The dimensions of the rendered image pointed to by the internal DBADDR register must additionally the selected output mode, otherwise the image may appear corrupt or distorted.  
- NTSC or PAL modes should be selected based on the region a game is intended to be released in - attempting to use a mode incompatible with a user's television may produce a distorted image.

## Command Queues
The CMD register is used to push the address of a command queue onto an internal FIFO. A command queue is a sequential series of command packets, terminated by an "end of queue" command. Each command packet has a 32-bit header. The lower 8 bits of the header indicate the command type. The remaining bits can vary depending on the command type. Each command may be further followed by one or more parameter words.

The command types are as follows:
| Value | Command type | Header | Params |
| ---- | ---- | ---- | ---- |
| h00 | Write internal register | u8 cmd, u24 register index | Word 0: register value |
| h01 | Process vertex list | u8 cmd, u24 vertex count | Word 0: src address, Word 1: dst address |
| h02 | Draw triangle list | u8 cmd, u24 primitive count | Word 0: address |
| h03 | Draw triangle strip | u8 cmd, u24 primitive count | Word 0: address |
| h04 | Draw line list | u8 cmd, u24 primitive count | Word 0: address |
| h05 | Draw line strip | u8 cmd, u24 primitive count | Word 0: address |
| h06 | Clear color | u8 cmd | Word 0: color (RGBA) |
| h07 | Clear depth | u8 cmd | Word 0: depth (float) |
| hFF | End queue | u8 cmd, u24 token | n/a |

## Command Processing
As each command queue is processed by the VDP, an interrupt is generated. While handling this interrupt, the CPU can poll the contents of the CMD register to retrieve the "token" value of the command queue that was just processed - this is the same value which is encoded in the "end queue" command. This can be used to determine when a given command queue has been processed by the VDP, and can therefore be reused or freed.

Modifying memory belonging to a command queue after it has been submitted by the VDP, and before the VDP indicates that the queue has been processed, is undefined behavior and should be avoided.

## Internal VDP registers
These "registers" are used to control various aspects of how geometry is rendered. To avoid having to explicitly synchronize with the VDP, these registers can only be set from a command queue.

| Register Number | Register | Usage |
| -------- | -------- | ----- |
| 0 | FBDIM | lower 16 bits: framebuffer width, upper 16 bits: framebuffer height |
| 1 | FBADDR | address of frame buffer |
| 2 | DBADDR | address of display buffer |
| 3 | VUSTRIDE | Size of each vertex in a submitted draw list (in words) |
| 4..11 | VULAYOUT0..VULAYOUT7 | bits 0..2: slot type, bits 3..31: offset from base address (in words) |
| 12..75 | VUCDATA0..VUCDATA15 | Array of 16 vec4 values which can be used by VU programs |
| 76 | VUPROGADDR | Address of 64-instruction VU program |
| 77 | FOGENCOL | bit 0: fog enable, bit 8..31: 24-bit RGB |
| 78..141 | FOGTBL0..FOGTBL63 | Array of 64 1-byte values for fog density lookup |
| 142 | CLIPXY | lower 16 bits: clip rect X, upper 16 bits: clip rect Y |
| 143 | CLIPWH | lower 16 bits: clip rect width, upper 16 bits: clip rect height |
| 144 | VPXY | lower 16 bits: viewport rect X, upper 16 bits: viewport rect Y |
| 145 | VPWH | lower 16 bits: viewport rect width, upper 16 bits: viewport rect height |
| 146 | DEPTH | bit 0: depth write enable, bit 1: depth test enable, bit 2..4: depth compare op |
| 147 | BLEND | bit 0: blend enable, bit 1..2: blend equation, bit 3..6: src factor, bit 7..10: dst factor |
| 148 | CULL | bit 0: enable backface culling, bit 1: winding order |
| 149 | TUCONF | bit 0: enable, bit 1: filter, bit 2: wrap U, bit 3: wrap V, bit 4..6: format, bit 7..9: log2(size x) - 1, bit 10..12: log2(size y) - 1, bit 13: swizzle enable, bit 14: mip enable, bit 15: reserved (repeat for remaining 16 bits - lower 16 bits correspond to TU0, upper 16 bits correspond to TU1 |
| 150 | TU0ADDR | Address of texture to be sampled by TU0 |
| 151 | TU1ADDR | Address of texture to be sampled by TU1 |
| 152 | TCOMBINE | bit 0..1: source 0, bit 2..3: source 1, bit 4..5: source 2, bit 6..7: source 3, bit 8..10: op 1, bit 11..13: op 2, bit 14..16: op 3 |

## VU Layout Slot Types
Allowed values for slot type (encoded in lower 3 bits of VU layout registers):
| Value | Type |
| -------- | -------- |
| 0 | FLOAT1 |
| 1 | FLOAT2 |
| 2 | FLOAT3 |
| 3 | FLOAT4 |
| 4 | UNORM4 |
| 5 | SNORM4 |

## Depth Compare Op
Allowed values for depth compare op (encoded in bits 2..4 of DEPTH register):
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

## Blend Equation
Allowed values for blend equation (encoded in bits 1..2 of BLEND register):
| Value | Type |
| -------- | -------- |
| 0 | ADD |
| 1 | SUBTRACT |
| 2 | INV_SUBTRACT |

## Blend Factor
Allowed values for src & dst factors (encoded in bits 3..6 and bits 7..10 of BLEND register):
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
| 4 | NBTC0 |
| 5 | NBTC1 |

## Texture Combine Source
Allowed values for tex combine source (encoded in bits 0..1, 2..3, 4..5, and 6..7 of TCOMBINE register):
| Value | Type |
| -------- | -------- |
| 0 | TU0 |
| 1 | TU1 |
| 2 | COL0 |
| 3 | COL1 |

## Texture Combine Op
Allowed values for tex combine op (encoded in bits 8..10, 11..13, and 14..16 of TCOMBINE register):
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
The draw commands (draw triangle list/strip, draw line list/strip) take as input a list of 40-byte vertices in the following format:

- vec4 position
- vec2 texcoord0
- vec2 texcoord1
- ubyte4 color0
- ubyte4 color1

The vertices are assumed to be in clip space. The Vertex Unit, or VU, may be used to transform vertices from another format as well as apply various effects like perspective projection, animation, etc.
In order to do this, the VU needs to be configured first (setting the stride of each vertex, the layout of each field, address of a 64-instruction VU program to execute per vertex, and constant data to provide to the VU program). After this is done, the "process vertex list" command can be issued - it takes a source address of vertices to transform, and a destination address to write the transformed results to.

## Texture Combine Pipeline
The VDP features a three-step texture combine pipeline - each step combines a pair of sources into a single color before passing the results to the next step:

```
┌────┐  ┌─────┐  ┌────┐
│ S1 │═>A op1 B<═│ S2 │
└────┘  └─────┘  └────┘
           ║
   ╔═══════╝
   ║    ┌─────┐  ┌────┐
   ╚═══>A op2 B<═│ S3 │
        └─────┘  └────┘
           ║
   ╔═══════╝
   ║    ┌─────┐  ┌────┐
   ╚═══>A op3 B<═│ S4 │
        └─────┘  └────┘
           ║
           ╨
         (out)
```

Each source can be one of: the output of TU0, the output of TU1, vertex color "color0", or vertex color "color1".