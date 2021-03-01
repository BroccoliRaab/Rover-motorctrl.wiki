# Features Yet To Be Implemented

Checksum:

By adding a 6th byte to the Instruction Packet, we can allow for a simple checksum to verify the integrity of the data the Arduino receives over Serial. This 6th byte would be a bitwise `XOR` of the first 5 bytes of the packet. The Arduino can quickly perform its own `XOR` operation and compare the result. If this differs with the 6th byte of the packet the Arduino knows the information in the Packet is incorrect and can request another packet or wait and do nothing. 

Timeout:

If a packet is lost in transmission the counter variable in `motorctrl.ino` will be incorrect. This will result in a the Arduino always awaiting another byte to complete the packet and can result in unexpected behavior when the next packet arrives. By implementing a timeout, the Arduino will wait a reasonable amount of time for the next byte to arrive. Should the byte not arrive in this time frame it will clear the partial packet in memory and reset the counter to 0. 