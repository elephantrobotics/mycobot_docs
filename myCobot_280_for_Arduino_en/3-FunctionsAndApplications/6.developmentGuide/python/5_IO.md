## IO control
This page describes Atom IO on the end of the arm.

* **myCobot：**

<img src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/io/mycobotIO.jpg" style="zoom: 67%;" />

### Atom IO

**set_pin_mode(pin_no, pin_mode)**

- **Function:** Set the mode of an Atom pin.
- **Parameter description:**
  - `pin_no (int)`: Atom pin number.
  - `pin_mode (int)`: `0` for input, `1` for output, or `2` for pull-up input.
- **Return value:** `1`: Complete.

**set_digital_output(pin_no, pin_signal)**

- **Function:** Set the output level of an Atom pin.
- **Parameter description:**
  - `pin_no (int)`: Output pin `23` or `33`.
  - `pin_signal (int)`: `0` for low or `1` for high.
- **Return value:** `1`: Complete.

**get_digital_input(pin_no)**

- **Function:** Read the input level of an Atom pin.
- **Parameter description:**
  - `pin_no (int)`: Input pin `19` or `22`.
- **Return value:**
  - `0`: Low.
  - `1`: High.

### Case use

* **MyCobot 280-Arduino version:**

```python
from pymycobot.mycobot280 import MyCobot280
import time
# Import the required packages.

# MyCobot280 takes the serial port and baud rate.
# Serial port examples:
#       linux： "/dev/ttyUSB0"
#       windows: "COM3"
# Baud rate:
# Arduino baud rate: 115200, or 1000000 if configured.
#
# Examples:
#       mycobot-Arduino:
#           linux:
#              mc = MyCobot280("/dev/ttyUSB0", 115200)
#           windows:
#              mc = MyCobot280("COM3", 115200)

# Create a MyCobot280 instance.
# Connect using the Windows serial port.
arm = MyCobot280('COM3', 115200) # Use 115200 unless the board is configured for 1000000.

# Turn on the suction pump.
def pump_on():
    arm.set_digital_output(33, 0)
    time.sleep(0.05)

# Turn off the suction pump.
def pump_off():
    arm.set_digital_output(33, 1)
    time.sleep(0.05)
    arm.set_digital_output(23, 0)
    time.sleep(1)
    arm.set_digital_output(23, 1)
    time.sleep(0.05)

for i in range(2):
    pump_on()
    time.sleep(2)
    pump_off()
    time.sleep(2)
```
