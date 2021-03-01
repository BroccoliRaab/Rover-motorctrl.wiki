# absolute_control.py

This is a testing script made to run on the Jetson board much like `directional-control.py`. This script is meant to allow the user to construct any valid Motor Instruction Packet they chose and send it to the Arduino. Unlike `directional-control.py`, this script allows every motor to receive a different speed and direction.

This script reads the speed to turn each motor from `stdin` as a signed integer value. The sign of this value determines the direction of the motor. If it is positive the motor will go forward, if it is negative the motor will turn backward, and the motor will stop if its speed is set to 0. After reading the 4 motors' speeds from `stdin`, it then reads the duration of the movement in seconds.

The variables in this script use abreviations following the following rules: `fr` = front right wheel, `fl` = front left wheel, `rr` = rear right wheel, `rl` = rear left wheel. 

The script combines all the direction bits as 1 byte: the first byte of the packet. It then constructs the packet while converting all the integer values into `numpy.uint8` values. This ensures that each number is represented as single byte in the packet. 

The script finally sends the packet over serial, then sleeps for `dur` seconds and send the stop packet. The stop packet contains 0 in all of its fields.