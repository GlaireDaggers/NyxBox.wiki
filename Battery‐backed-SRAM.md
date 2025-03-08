A small 64-byte battery backed SRAM is mapped to the range hB000000-hB00003F. This is used to persist user settings such as clock configuration, language, etc. The NyxBox boot ROM maps this SRAM as follows:

| Value | Address  | Usage |
| -------- | -------- | ----- |
| CRC | hB000000 | CRC32 of settings fields (u32) |
| CBIAS | hB000004 | Value added to the RTC timer to get the current timestamp. This value is set when the user configures the date & time (u32) |
| CTYPE | hB000008 | Clock type (0 = 12 hour, 1 = 24 hour) (u8) |
| LANG | hB000009 | Language ID (u8) |

## CRC
The CRC field stores the CRC32 of the other settings fields in SRAM. On boot, if the stored CRC does not match the computed CRC, then the user will be guided through initial console setup (setting date & time, language, etc)