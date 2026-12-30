## IO control
This page describes base IO and Atom IO.

* **myCobot：**

<img src="../../../resources\3-FunctionsAndApplications\6.developmentGuide\python\io/mycobotIO.jpg" style="zoom: 67%;" />

### Basic IO

**get_basic_input(pin_no)**

- **Function:** Read the level of a base pin in input mode.
- **Parameter description:**
  - `pin_no (int)`: Base input pin number.
- **Return value:**
  - `list` `[pin_no, pin_signal]` on success. `0` is low; `1` is high.
  - `-1`: Read failed.

**set_basic_output(pin_no, pin_signal)**

- **Function:** Set the level of a base pin in output mode.
- **Parameter description:**
  - `pin_no (int)`: Base output pin number.
  - `pin_signal (int)`: `0` for low or `1` for high.
- **Return value:**
  - `list` `[pin_no, pin_signal]` on success.
  - `-1`: Write failed.

**get_tof_distance()**

- **Function:** Read the distance measured by the onboard TOF sensor.
- **Return value:** `int` Distance in millimeters.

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

* **MyCobot 280-M5 version:**

```python
from pymycobot.mycobot280 import MyCobot280
import time
# Import the required packages.

# MyCobot280 takes the serial port and baud rate.
# Serial port examples:
#       linux： "/dev/ttyUSB0"
#       windows: "COM3"
# Baud rate:
# M5 baud rate: 115200.
#
# Examples:
#       mycobot-M5:
#           linux:
#              mc = MyCobot280("/dev/ttyUSB0", 115200)
#           windows:
#              mc = MyCobot280("COM3", 115200)

# Create a MyCobot280 instance.
# Connect using the Windows serial port.
mc = MyCobot280("COM3", 115200)

for count in range(5):
# Repeat the movement.
    mc.set_basic_output(2,0)
    # Set base pin 2 low.
    mc.set_basic_output(5,0)
    # Set base pin 5 low.
    time.sleep(2)
    # Wait two seconds.
    mc.set_basic_output(2,1)
    # Set the base pin high.
    mc.set_basic_output(5,1)
    # Set the base pin high.
```
