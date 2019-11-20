The addresses used in our system correspond to I²C addresses as that is what our system bus is based on.
The address range for I²C ranges from 0x00 (0) to 0x7F (127)
**Addresses from 0 - 10 and 120 - 127 are reserved, so any new sensor module should NOT use these addresses**

You can see the currently used addresses in the `protocol.h` header file within the Node Sensor Base [repository](https://github.com/Tobalation/Universal-IoT-hardware-platform-for-sensor-data-collection/blob/master/Node%20sensor%20base/src/protocol.h).