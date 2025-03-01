The "Apollo" audio processing unit is made of three parts:

1. A hardware mixer which supports up to 64 mono PCM streams
2. An ARM7TDMI which can send commands to the hardware mixer & communicate with the main CPU via mailbox registers
3. 4MiB of dedicated audio RAM

The registers exposed to the main CPU are mapped at h9000000 as follows:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h9000000 | bit 0: audio cpu reset/ready, bit 1: tx fifo empty, bit 2: tx fifo full, bit 3: rx fifo empty, bit 4: rx fifo full, bit 5: rx intr enable | Read/Write |
| TX   | h9000004 | Write to push words onto mailbox FIFO | Write |
| RX   | h9000008 | Read to pull words from mailbox FIFO | Read |

In order to initialize the audio system, the main CPU should first write to STATUS register with bit 0 set to hold the audio CPU in reset, DMA program code into Audio RAM, then write to STATUS register with bit 0 unset to clear reset.

From the audio CPU:

- Audio RAM is mapped at the very beginning of the address space (from h000000 to h0FFFFF).
- Mailbox registers are mapped at h100000
- The hardware mixer registers are mapped beginning at h200000

## Mailbox registers
| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h100000 | bit 0: tx fifo empty, bit 1: tx fifo full, bit 2: rx fifo empty, bit 3: rx fifo full, bit 4: rx intr enable | Read/Write |
| TX | h100004 | Write to push words onto mailbox FIFO | Write |
| RX | h100008 | Read to pull words from mailbox FIFO | Read |

## Audio mixer registers
| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS | h200000 | bit 0: mixer busy/idle, bit 1: mix intr enable, bit 2: fifo intr enable, bit 3: surround enable, bit 4: timer intr enable | Read/Write |
| VLIST | h200004 | Write to begin processing voice list at given address | Write |
| VADDR | h200008 | Address of mixing buffer | Write |
| OADDR | h20000C | Address of output buffer | Write |
| VLEN | h200010 | Length of mixing buffer | Write |
| TIMER | h200014 | Period of timer interrupt in samples | Write |

If bit 1 of STATUS is set, the hardware mixer will generate an interrupt whenever it has finished processing a list of voices written to the VLIST register, indicating that a buffer of samples is now available at the address given by VADDR.

If bit 2 of STATUS is set, the hardware mixer will generate an interrupt when a full buffer of audio has been written to the output FIFO. This can be used to periodically wake the CPU to generate a new buffer of audio.

If bit 3 of STATUS is set, 4.0 surround sound is enabled. Normally, VLEN gives the length of a single mono buffer in samples - after a mix interrupt is triggered, there will actually be a pair of buffers in memory located at VADDR - one for the left channel, and one for the right channel. However, if surround sound processing the number of buffers is doubled (adding two additional channels for back left and back right).

If bit 4 of STATUS is set, an interrupt will be generated every n samples as configured by the TIMER register.

## Voice List Structure

Voices are presented to the mixer as a linked list of voice data. Each voice struct has the following layout:

- u32 loop (loop point of signed 16-bit sample data)
- u32 end (end of sample data)
- u32 offset (current offset from beginning of sample in Q12 fixed point format)
- u32 rate (sample step per output sample in Q12 fixed point format)
- u8 volfl (scale of left channel)
- u8 volfr (scale of right channel)
- u8 volbl (scale of back left channel)
- u8 volbr (scale of back right channel)
- u32 next (hFFFFFFFF to indicate last entry in list)

The mixer will iterate through each voice in the linked list (up to a maximum of 64) and mix PCM data into the output buffers. The voice's "offset" parameter will be updated in-place with each sample. If the voice's "offset" parameter points to an area of memory which is beyond the end of the sample data, it will be skipped (NOTE: this can be used to implement non-looping sounds - setting the "loop" parameter to be equal to the "end" parameter will cause playback of the voice to halt on reaching the end)

## Audio effects
There is no hardware support for adding effects such as reverb. However, the audio CPU can submit a list of voices to be mixed, wait for the mixing interrupt, and then perform its own arbitrary processing on the resulting audio buffers.

## Double buffering
In order to give enough leeway to both the audio CPU and the hardware mixer, the buffer that's being mixed should not be the same as the buffer that's being fed to the output FIFO. One way to accomplish this is by double buffering - two separate buffer regions are reserved in memory. As one buffer plays, the other buffer is processed and then the CPU goes to sleep. When the first buffer has finished playing & generates an interrupt, the CPU will set the OADDR register to the buffer that was just mixed, then mix and process the next buffer ahead of time before going back to sleep. This ensures that sample data is always available for output.