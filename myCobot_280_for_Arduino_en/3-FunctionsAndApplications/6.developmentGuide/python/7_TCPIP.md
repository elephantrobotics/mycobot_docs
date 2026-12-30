# TCP/IP

TCP/IP transmission protocol, namely transmission control/network protocol, is also called network communication protocol. It is the most basic communication protocol in the use of the network, and stipulates the standards and methods for communication between various parts of the Internet. Users can connect to the robot arm through the IP address of the robot arm, so that the robot arm can be remotely operated without connecting to the USB port.

## myCobot 280 Arduino remote connection

Connect the Arduino version of the arm to a Linux host over serial and run `Server_280.py` on that host. The client and server must be on the same network.

`Server_280.py` imports `RPi.GPIO` at startup. Use a Linux host that supports this module.

In the final `MycobotServer` call in [Server_280.py](https://github.com/elephantrobotics/pymycobot/blob/main/demo/Server_280.py), enter the serial port detected by the host, for example `/dev/ttyUSB0`. Use `115200` unless the board is configured for `1000000`.

Run `python3 Server_280.py` on the host. On the client, use `MyCobot280Socket` with the server IP address and port. The example port is `9000`.
