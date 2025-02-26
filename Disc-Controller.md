Exposes a small set of commands for reading game discs. A pair of registers are exposed to the CPU, mapped at h5000000:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS | h5000000 | bit 0: reset/ready, bit 1: cmd tx fifo empty, bit 2: cmd tx fifo full, bit 3: cmd rx fifo empty, bit 4: cmd rx fifo full, bit 5: tray open/closed, bit 6: disc present | Read/Write |
| CMD | h5000004 | Write to push words into command FIFO, read to pull words from response FIFO | Read/Write |

## Commands
Command ID is encoded in low 8 bits of command word.

| Number | Command | Response |
| -------- | -------- | ----- |
| h00 | Get hardware info | 2 words (word 0: u16 hw revision, u16 firmware revision, word 1: manufacture date - u8 day, u8 month, u16 year) |
| h01 | Get disc capacity | 1 word - number of logical sectors (0 if no disc present or disc could not be read) |
| h02 (upper 24 bits: sector number) | Read sector | 1 word (0 = ok, 1 = no disc present, 2 = read error, 3 = seek error) |
| h03 | Eject disc tray | 1 word (0 = ok, 1 = error) |
| h04 | Close disc tray | 1 word (0 = ok, 1 = error) |
| h05 | Start motor | 1 word (0 = ok, 1 = error) |
| h06 | Stop motor | 1 word (0 = ok, 1 = error) |

## Disc Reading
When issuing a Read command to the disc controller, on success the contents of that sector will be read into a 2KiB cache. The DMA controller must be used to transfer the data from that cache into main RAM