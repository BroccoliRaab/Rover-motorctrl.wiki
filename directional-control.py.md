# directional-control.py

This is a testing script that can test the onmidirectional controls of the rover. This script will run on the Jetson board and send motor instruction packets to the Arduino. The script establishes a serial connection with the Arduino and begins a loop.

In this loop, the script will read 3 values from `stdin`: `speed`, duration (the variable `dur`) and `direction`. The `speed` variable is an integer between 0-255 and is the speed the script will send to each of the motors.  `dur` is the duration of time in seconds that the motors will move in that direction. `direction` refers to the direction that the rover will move in numpad notation (See Numpad Notation).

First the script will construct the packet according to the number entered for `direction`. See Packets for all of the packets this script will send to the Arduino. Using the numpy library we will convert all the numbers in the list to the type `numpy.uint8`. This ensures that the numbers used to denote speed and direction in the packet are single byte vales as unsigned 8 bit integers. The script will sleep for the time specified by `dur` and after will send the Stop packet to the Arduino.

### Numpad Notation

Numpad notation refers to the directions as if they were laid out on a keyboard numpad. This means that 8 is forward, 2 is backward, 4 is left, and 6 is right. For the purposes of this script I assigned rotate clockwise to 5 and rotate counterclockwise to 0. 

<table>
<tr><th>Numpad</th><th>Movement</th></tr>
<tr><td>

||||
|---|---|---|  
|7|8|9|
|4|5|6|
|1|2|3|
|0|||
</td><td>


||||
|---|---|---|  
|Forward Left|Forward|Forward Right|
|Left|Rotate Clockwise|Right|
|Backward Left|Backward|Backward Right|
|Rotate Counterclockwise|||

</td></tr> </table>

### Packets
|Direction|Motor Instruction Packet|
|---|---|
|Stop|`[0b0000, 0, 0, 0, 0,]`|
|1|`[0b0000, speed, 0, 0, speed]` |
|2|`[0b0000, speed, speed, speed, speed]` |
|3|`[0b0000, 0, speed, speed, 0`|
|4|`[0b0110, speed, speed, speed, speed]`|
|5|`[0b0101, speed, speed, speed, speed]`|
|6|`[0b1001, speed, speed, speed, speed]`|
|7|`[0b1111, speed, speed, speed, speed]`|
|8|`[0b1111, speed, speed, speed, speed]`|
|9|`[0b1111, speed, speed, speed, speed]`|
|0|`[0b1010, speed, speed, speed, speed]`|