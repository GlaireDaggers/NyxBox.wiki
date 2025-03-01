There are up to 32 external interrupts connected to various peripherals. These can be enabled or disabled by configuring the external interrupt status register mapped at hA000000:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| INTMASK   | hA000000 | Each bit corresponds to one entry in the external interrupt table below | Read/Write |

The external interrupt numbers are as follows, beginning with interrupt 16:

| Interrupt Number | Source |
| -------- | -------- |
| 16 | Clock timer 0 |
| 17 | Clock timer 1 |
| 18 | Disc controller response |
| 19 | Audio CPU rx data available |
| 20 | Ethernet controller rx data available |
| 21 | DMA operation complete |
| 22 | Peripheral bus rx data available |
| 23 | UART rx data available |
| 24 | VDP vsync |
| 25 | VDP command queue processed |
| 26 | VDP fault |
| 27..48 | Reserved |