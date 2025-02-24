The VDP in NyxBox, codenamed "Aphrodite", is responsible for processing user commands, drawing 3D graphics, & presenting the rendered framebuffer to the screen.

A handful of registers are visible to the CPU, memory mapped at h3000000. These registers are as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h3000000 | bit 0: reset/ready, bit 1: cmd FIFO empty, bit 2: cmd FIFO full, bit 3..4: error status | Read/Write |
| CMD      | h3000004 | Write to push address of command queue onto FIFO. Read to retrieve token of last processed command queue | Read/Write |
| DISPLAY  | h3000008 | bit 0..1: display cable type, bit 2: display enable, bit 3: interlaced/progressive | Read/Write |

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
| 11 | Component |

Bit 2 of DISPLAY can be used to enable or disable the display. Writing a value with bit 2 set enables the display, writing a value with bit 2 unset blanks the display.

Bit 3 of DISPLAY can be used to switch between interlaced or progressive scan (only Composite and S-Video). Writing a value with bit 3 set enables interlaced scan, writing a value with bit 3 unset enables progressive scan. When progressive scan is used, a 480p output resolution will drop the allowed VSync interval to 30Hz (or 25Hz for PAL).

## Command Queues
The CMD register is used to push the address of a command queue onto an internal FIFO. A command queue is a sequential series of command packets, terminated by an "end of queue" command. Each command packet has a 32-bit header. The lower 8 bits of the header indicate the command type. The remaining bits can vary depending on the command type. Each command may be further followed by one or more parameter words.

The command types are as follows:
| Value | Command type | Header | Params |
| ---- | ---- | ---- | ---- |
| 00 | Write internal register | u8 cmd, u24 register index | Word 0: register value |
| 01 | Draw list | u8 cmd, u2 topology, u22 vertex count | Word 0: address |
| 02 | Clear color | u8 cmd | Word 0: color (RGBA) |
| 03 | Clear depth | u8 cmd | Word 0: depth (float) |
| 04 | Swap buffers | u8 cmd, u1 copy | Word 0: copy address |
| 05 | End queue | u8 cmd, u24 token | n/a |

## Command Processing
As each command queue is processed by the VDP, an interrupt is generated. While handling this interrupt, the CPU can poll the contents of the CMD register to retrieve the "token" value of the command queue that was just processed - this is the same value which is encoded in the "end queue" command. This can be used to determine when a given command queue has been processed by the VDP, and can therefore be reused or freed.

Modifying memory belonging to a command queue after it has been submitted by the VDP, and before the VDP indicates that the queue has been processed, is undefined behavior and should be avoided.

## Internal VDP registers
TODO