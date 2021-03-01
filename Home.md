Welcome to the Rover-motorctrl wiki!

The three files in this repo serve different function

`motorctrl.ino` will be flashed to the Arduino and listens for packets containing instructions over the serial connection

`absolute_control.py` will run as a script on the Jetson platform. It will read specific speed and direction from stdin for each motor and construct a packet to send to the Arduino over serial

`directional-control.py` will run as a script on the Jetson platform. It behaves much like `absolute_control.py` except that it will move in one of the 10 directions that the onmi directional wheels will allow. It will take the direction, speed, and duration from stdin and construct a packet to send to the Arduino over serial.
