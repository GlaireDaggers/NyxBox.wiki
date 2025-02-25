Exposes a small set of commands for reading game discs. A small set of registers are exposed to the CPU, mapped at h5000000:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS | h5000000 | bit 0: reset/ready, bit 1: cmd tx fifo empty, bit 2: cmd tx fifo full, bit 3: cmd rx fifo empty, bit 4: cmd rx fifo full, bit 5: tray open/closed, bit 6: disc present | Read/Write |
| CMDTX | h5000004 | Write to push words into command FIFO | Write |
| CMDRX | h5000008 | Read to pull words from response FIFO | Write |

## Commands
Command ID is encoded in low 8 bits of command word.

| Number | Command | Parameters | Response |
| -------- | -------- | ----- | ----- |
| h00 | Get hardware info | n/a | 2 words (word 0: u16 hw revision, u16 firmware revision, word 1: manufacture date - u8 day, u8 month, u16 year) |
| h01 | Get disc capacity | n/a | 1 word - number of logical sectors (0 if no disc present or disc could not be read) |
| h02 (upper 24 bits: sector number) | Read sector | 1 word - buffer address | 1 word (0 = ok, 1 = no disc present, 2 = read error, 3 = seek error) |
| h03 | Eject disc tray | n/a | 1 word (0 = ok, 1 = error) |
| h04 | Close disc tray | n/a | 1 word (0 = ok, 1 = error) |

## Disc Reading
When a Read Sector command is issued, an address is given in main RAM - when data has been read from the disc, 2048 bytes are copied into RAM starting at this address