A simple 8-bit bidirectional UART interface is available for debugging purposes. The following registers are memory mapped at h6000000:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS | h6000000 | bit 0: reset/ready, bit 1: tx fifo empty, bit 2: tx fifo full, bit 3: rx fifo empty, bit 4: rx fifo full | Read/Write |
| TX | h6000004 | Write to push bytes onto TX FIFO (truncated to low 8 bits) | Write |
| RX | h6000008 | Read to pull bytes from RX FIFO | Read |