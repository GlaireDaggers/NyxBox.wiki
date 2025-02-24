All peripherals for the NyxBox (gamepads, keyboards, mice, memory cards, rumble packs, etc) share a bidirectional serial communication bus, called "Morpheus".

From the CPU side, the serial interface is memory mapped at h2000000, exposing the following registers:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS   | h2000000 | bit 0: tx fifo empty, bit 1: tx fifo full, bit 2: rx fifo empty, bit 3: rx fifo full | Read |
| TX       | h2000004 | Write to push word into TX FIFO | Write |
| RX       | h2000008 | Read to pull word from RX FIFO | Read |

The communication protocol is very simple, and designed to cover a wide range of possible devices. Messages are divided into packets. Each packet begins with the following 32-bit header:

| Byte 0 (lsb) | Byte 1 | Byte 2 | Byte 3 (msb) |
| ---- | ---- | ---- | ---- |
| Number of words in payload | Sender ID | Target ID | Command Byte |

Followed immediately by the number of words specified in the header, and finally followed by the CRC32 of the header and payload.

## Peripheral ID

Sender ID and Target ID refer to a peripheral ID, and identifies which peripheral is sending the message and which peripheral should receive the message.
Sender ID h00 always refers to the CPU.
Starting with h10, the most significant nibble identifies the physical controller port which the peripheral is connected to:

| Target ID | Controller port |
| ---- | ---- |
| h10 | Port A |
| h20 | Port B |
| h30 | Port C |
| h40 | Port D |

The least significant nibble identifies a sub-device, allowing up to 16 devices to be connected to each port. For example, h10 may refer to a game controller connected to port A, while h11 could refer to a memory card plugged into the controller.

In order to discover sub-devices, the CPU may issue a device info request to the main device connected to each controller port and then check the "sender ID" of the returned response. For example, a gamepad connected to port A with a memory card plugged in will send back a device info response with a "sender ID" of h11. In this case, the value does not identify the gamepad as h11, but rather indicates that there is also a sub-device available.

## Device Commands
The command byte in the packet header may be one of the following values:

| Command byte | Description | Comments | Parameters |
| ---- | ---- | ---- | ---- |
| h00 | Device info request | Used to poll for device info | n/a |
| h01 | Reset device | Send hw reset request to device | n/a |
| h02 | Device info response | Received in response to h00 | Word 0: device caps, Word 1-8: Manufacturer ID, Word 9-16: Device ID |
| h03 | Get state request | Request device state | Word 0: state type |
| h04 | Get state response | Received in response to h03 | Word 0-n: state value |
| h05 | Get storage info request | Request device storage info | n/a |
| h06 | Get storage info response | Received in response to h05 | Word 0: size of storage in blocks |
| h07 | Read block request | Request to read given 512-byte block from storage device | Word 0: block number |
| h08 | Read block response | Received in response to h07 | 128 words: block data |
| h09 | Write block request | Request to write given 512-byte block to storage device | Word 0: block number, 128 words: block data |
| h0A | Write block response | Received in response to h09 | n/a |
| h0B | Set state request | Request to set device state | Word 0: state value |
| h0C | Set state response | Received in response to h0B | n/a |
| hFE | Error | Received from device if a previous request failed | n/a |
| hFF | Invalid command | Received from device if a command is not supported | n/a |

## Device caps
The "device caps" field in the device info response packet is a bitmask which identifies which commands a device is able to handle. The possible values are as follows:

| Bit number | Device type | Commands |
| ---- | ---- | ---- |
| 0 | Gamepad | Use h03 with state type "0" to poll controller state |
| 1 | Keyboard | Use h03 with state type "1" to poll keyboard state |
| 2 | Mouse | Use h03 with state type "2" to poll mouse state |
| 3 | Storage Device | Use h05 to retrieve size of storage device, h07 to read storage blocks, and h09 to write storage blocks |
| 4 | Rumble Pack | Use h0B to trigger vibration function |

Note that a single device is allowed to be any combination of the above - for example, a third party gamepad could include a built-in vibration function, and thus its device caps bitmask would signal that it is both a Gamepad *and* a Rumble Pack.

## Controller state
When polling a gamepad for state, the following response will be received:

| Word 0 | Word 1 | Word 2 |
| ---- | ---- | ---- |
| s16 lx, s16 ly | s16 rx, s16 ry | u32 button_bits |

The button bitmask is organized as follows:

| Bit number | Button
| ---- | ---- |
| 0 | A |
| 1 | B |
| 2 | X |
| 3 | Y |
| 4 | D-pad Up |
| 5 | D-pad Down |
| 6 | D-pad Left |
| 7 | D-pad Right |
| 8 | L1 |
| 9 | L2 |
| 10 | R1 |
| 11 | R2 |
| 12 | Start |
| 13 | Select |

## Keyboard state
When polling a keyboard for state, the following response will be received:

| Word 0 | Word 1 |
| ---- | ---- |
| u8 modifier keys, u8[0..3] pressed keys | u8[4..7] pressed keys |

Modifier keys are a bitmask arranged as follows:

| Bit number | Modifier key |
| ---- | ---- |
| 0 | Left CTRL |
| 1 | Left SHIFT |
| 2 | Left ALT |
| 3 | Right CTRL |
| 4 | Right SHIFT |
| 5 | Right ALT |

Pressed keys is an array of up to 7 simultaneously pressed keys on the keyboard. If more than 7 keys are held down, some keys will not be reported. Values in array correspond to USB HID key codes (refer to usage page 0x07)

## Mouse State
When polling a mouse for state, the following response will be received:

| Word 0 | Word 1 |
| ---- | ---- |
| s16 dx, s16 dy | s16 dz, u16 buttons |

The button bitmask is organized as follows:

| Bit number | Button
| ---- | ---- |
| 0 | Left mouse button |
| 1 | Right mouse button |
| 2 | Middle mouse button |
| 3 | Back |
| 4 | Forward |

## Rumble Pack State
When controlling a rumble pack, the set state request has a single word which is divided as follows:

| Lower 16 bits | Upper 16 bits |
| ---- | ---- |
| u16 rumble intensity | u16 rumble duration (milliseconds) |

## Device connect/disconnect
Note that there is no explicit device connect/disconnect mechanism - in other words, in order to detect issues such as the user removing a memory card or unplugging a controller, the device must be polled at regular intervals. A timeout can be implemented such that if a device fails to respond to a request within some time window, the device will be considered "disconnected".