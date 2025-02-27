Several clock & timer registers are available to the CPU, mapped at h8000000 as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h8000000 | bit 0: rtc enable, bit 1: counter 0 enable, bit 2: counter 1 enable, bit 3: counter 0 reset, bit 4: counter 1 reset, bit 5: counter 0 intr enable, bit 6: counter 1 intr enable | Read/Write |
| TIME | h8000004 | Read to poll time, write to set time | Read/Write |
| DATE | h8000008 | Read to poll date, write to set date (0xYYYYMMDD) | Read/Write |
| CTR0LO | h800000C | Read to poll low 32 bits of counter 0 | Read |
| CTR0HI | h8000010 | Read to poll high 32 bits of counter 0 | Read |
| CTR1LO | h8000014 | Read to poll low 32 bits of counter 1 | Read |
| CTR1HI | h8000018 | Read to poll high 32 bits of counter 1 | Read |
| CTR0P | h800001C | Set interrupt period of counter 0 | Read/Write |
| CTR1P | h8000020 | Set interrupt period of counter 1 | Read/Write |

## Time & Date
If RTC bit of STATUS is enabled, the TIME register will count up at 1Hz. At 86400 seconds, the TIME value resets to 0 & the DATE register will increment.
If RTC bit of STATUS is disabled, the TIME and DATE registers can both be written to update the current date & time.

## Counters
A pair of 64-bit microsecond-precision counters are also available, each with an associated "enable" bit as well as a "reset" bit which will reset the counter to 0. Additionally, each counter can be set to generate interrupts at a given period - if the associated "interrupt enable" bit is set, and the associated CTR\*P register is set to a non-zero value, the counter will reset to zero on reaching the given value & generate an interrupt

NOTE: Reading CTR\*LO latches the internal counter value. When reading the full 64-bit pair, CTR\*LO must be read *first* otherwise CTR\*HI will not reflect the correct value.