There are up to 32 external interrupts connected to various peripherals. These can be enabled or disabled by configuring the external interrupt status register mapped at hA000000:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| INTMASK   | hA000000 | Each bit corresponds to one entry in the external interrupt table below | Read/Write |

The external interrupt numbers are as follows, beginning with interrupt 16:

| Interrupt Number | Source |
| -------- | -------- |
| 16 | Disc controller response |
| 17 | Audio CPU rx data available |
| 18 | Ethernet controller rx data available |
| 19 | DMA operation complete |
| 20 | Peripheral bus rx data available |
| 21 | UART rx data available |
| 22 | VDP vsync |
| 23 | VDP command queue processed |
| 24 | VDP fault |
| 25..48 | Reserved |