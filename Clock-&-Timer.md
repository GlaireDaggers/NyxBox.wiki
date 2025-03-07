Several clock & timer registers are available to the CPU, mapped at h8000000 as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h8000000 | bit 0: counter 0 enable, bit 1: counter 1 enable, bit 2: counter 0 reset, bit 3: counter 1 reset, bit 4: counter 0 intr enable, bit 5: counter 1 intr enable | Read/Write |
| DT | h8000004 | Read to poll timestamp | Read |
| CTR0LO | h8000008 | Read to poll low 32 bits of counter 0 | Read |
| CTR0HI | h800000C | Read to poll high 32 bits of counter 0 | Read |
| CTR1LO | h8000010 | Read to poll low 32 bits of counter 1 | Read |
| CTR1HI | h8000014 | Read to poll high 32 bits of counter 1 | Read |
| CTR0P | h8000018 | Set interrupt period of counter 0 | Read/Write |
| CTR1P | h800001C | Set interrupt period of counter 1 | Read/Write |

## Time & Date
The DT register will count up at 1Hz at all times, even while the system is powered off. To arrive at the actual date & time, a user-configured bias value can be stored in battery-backed SRAM and added to the value retrieved from DT.

## Counters
A pair of 64-bit microsecond-precision counters are also available, each with an associated "enable" bit as well as a "reset" bit which will reset the counter to 0. Additionally, each counter can be set to generate interrupts at a given period - if the associated "interrupt enable" bit is set, and the associated CTR\*P register is set to a non-zero value, the counter will reset to zero on reaching the given value & generate an interrupt

NOTE: Reading CTR\*LO latches the internal counter value. When reading the full 64-bit pair, CTR\*LO must be read *first* otherwise CTR\*HI will not reflect the correct value.