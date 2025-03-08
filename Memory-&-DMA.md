Memory in the NyxBox is divided into the following groups:

- Boot ROM (4MiB)
- Main RAM (16MiB)
- Audio RAM (4MiB)
- Video RAM (8MiB)
- Disc read buffer (2KiB)

Of these, the CPU only has direct access to Boot ROM & Main RAM - meanwhile, other components often do not have any direct access to main RAM (for example, the VDP only has access to Video RAM). In order to move data between each type of RAM, the CPU must use the DMA controller.

The DMA controller's registers are mapped at h7000000 as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS | h7000000 | bit 0: reset/ready, bit 1: busy/idle | Read/Write (u8) |
| TMODE | h7000001 | Selects transfer mode | Write (u8) |
| SIZE | h7000002 | Selects transfer size in words | Write (u16) |
| SRCADDR | h7000004 | Selects source address | Write (u32) |
| DSTADDR | h7000008 | Selects destination address & begins the transfer | Write (u32) |

The available modes are as follows:
| Value | Type  |
| -------- | -------- |
| 0 | Main RAM -> Audio RAM |
| 1 | Main RAM -> Video RAM |
| 2 | Audio RAM -> Main RAM |
| 3 | Video RAM -> Main RAM |
| 4 | Disc Read Buffer -> Main RAM |
| 5 | Boot ROM -> Main RAM |