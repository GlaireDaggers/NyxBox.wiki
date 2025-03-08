The NyxBox ethernet controller is responsible for sending & receiving data encoded in Ethernet frames over an RJ-45 connection. It exposes a simple bidirectional serial interface to the CPU. The following registers are memory mapped beginning at h4000000:

| Register | Address  | Usage | R/W   |
| -------- | -------- | ----- | ----- |
| STATUS | h4000000 | bit 0: reset/ready, bit 1: enable unicast, bit 2: enable multicast, bit 3: tx FIFO empty, bit 4: tx FIFO full, bit 5: rx FIFO empty, bit 6: rx FIFO full | Read/Write (u8) |
| TX | h4000001 | Write to push bytes into TX buffer | Write (u8) |
| RX | h4000002 | Read to pull bytes from RX buffer | Read (u8) |
| MACO..MAC5 | h4000003 .. h4000008 | 6-byte MAC address | Read (u8) |

To send a packet, data must be wrapped in the following frame format:

- Source MAC address (6 bytes)
- Destination MAC address (6 bytes)
- Payload length (2 bytes)
- Payload (46..1500 bytes)

Received packets will be in the same frame format.

## Reset
To reset the network interface, write a word to the STATUS register with bit 0 set, then poll the STATUS register until bit 0 is unset (indicates the interface is initialized & ready to receive data)

## Receiving data
The "enable unicast" and "enable multicast" bits control receiving packets. "Enable unicast" enables receiving packets with this device's MAC address as the destination. "Enable multicast" enables receiving packets with the "multicast" bit set.