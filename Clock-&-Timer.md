Several clock & timer registers are available to the CPU, mapped at h8000000 as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h8000000 | bit 0: rtc enable, bit 1: counter enable, bit 2: counter reset, bit 3: counter latch | Read/Write |
| TIME | h8000004 | Read to poll time, write to set time | Read/Write |
| DATE | h8000008 | Read to poll date, write to set date (0xYYYYMMDD) | Read/Write |
| CTRLO | h800000C | Read to poll low 32 bits of counter | Read |
| CTRHI | h8000010 | Read to poll high 32 bits of counter | Read |

## Time & Date
If RTC bit of STATUS is enabled, the TIME register will count up at 1Hz. At 86400 seconds, the TIME value resets to 0 & the DATE register will increment.
If RTC bit of STATUS is disabled, the TIME and DATE registers can both be written to update the current date & time.

## Counter
A 64-bit microsecond-precision counter is also available, with an associated "enable" bit as well as a "reset" bit which will reset the counter to 0.

NOTE: Reading CTRLO latches the internal counter value. When reading the full 64-bit pair, CTRLO must be read *first* otherwise CTRHI will not reflect the correct value.