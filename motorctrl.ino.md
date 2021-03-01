# motorctrl.ino

This is the main code that will run Arduino side. 

The pins at which the motors are attached can be changed by the `#define` statements on lines 13 to 23. The only restriction is that the pins labelled MOTOR must be PWM capable GPIO pins on the Arduino. 

During setup the Arduino will set all `MOTOR` and `DIRECTION` pins to be output, open a serial connection with the Jetson Board and will set the counter variable to 0. This variable is used to determine which byte of the packet the Arduino has just received.

During the first iteration of the loop the Arduino will act as if it received the following packet: `[0,0,0,0,0]`. This will tell all of the motors to stop moving. Then every iteration it will check if it has received a byte over serial. Once it has it will store the byte and increment the `counter` variable. Once `counter` is equal to 5, it will reset to 0. This will trigger the command to be decoded and sent to the motors on the next iteration. 

The Motor Instruction packet that the Arduino received is decoded by a series of 4 ternary statement. For each motor, the bitwise AND operator (`&`) will be used to bitmask the bit of the first byte corresponding with the direction of the motor. If the bit in the first byte of the packet is high (`1`) the Arduino will send a `HIGH` signal to the direction pin of the motor. If the bit is low (`0`) the Arduino will send a `LOW` signal to the direction pin of the motor. Sending this is done by the `digitalWrite` function of the Arduino

The next 4 bytes will be sent to the 4 motors in order as PWM signals. PWM signals are sent via the `analogWrite` function of the Arduino. A signal of 255 will be full speed and a signal of 0 will be stopped.

