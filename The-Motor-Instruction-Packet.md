# The Motor Instruction Packet

The Motor Instruction Packet is a 5 Byte packet sent to the Arduino from the Jetson board over serial. It contains all the information on how the motors will move. The Arduino interprets this packet and tells the motors how to move. 

It has the following structure.

|Byte 1|Byte 2|Byte 3|Byte 4|Byte 5|
|---|---|---|---|---|
Directional Control | Front Left Motor Speed | Front Right Motor Speed |  Rear Left Motor Speed |  Rear Left Motor Speed | 

## Directional Control Byte
The four least significant bits determine the direction the motors will turn.

1 means the motor will turn forward and 0 means the motor will turn backward.

In the following example all motors will be turning forward

|Unused|Unused|Unused|Unused| Front Left Motor| Front Right Motor|  Rear Left Motor|  Rear Right Motor| 
|---|---|---|---|---|---|---|---|
|0|0|0|0|1|1|1|1|

A packet that tells the rover to drive forward would look like this:
| |Byte 1|Byte 2|Byte 3|Byte 4|Byte 5|
|---|---|---|---|---|---|
|Binary| 00001111| 11111111 | 11111111 | 11111111| 11111111
|Hexadecimal| 0F | FF | FF | FF | FF 
|Decimal| 15 |255 |255 |255 |255