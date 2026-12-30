## IO control
This page describes Atom IO and local GPIO.

* **myCobot：**

<img src="../../../resource\3-FunctionsAndApplications\6.developmentGuide\python\io/mycobotIO.jpg" style="zoom: 67%;" />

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

### Raspberry Pi local GPIO

The following `MyCobot280` methods control the GPIO on the Raspberry Pi. The environment must support `RPi.GPIO`.

**gpio_init()**

- **Function:** Initialize the GPIO module in BCM mode.
- **Return value:** `None`: No return value.

**gpio_output(pin, v)**

- **Function:** Set the output level of a local GPIO pin.
- **Parameter description:**
  - `pin (int)`: Pin number.
  - `v (int)`: `0` for low or `1` for high.
- **Return value:** `None`: No return value.

See the Socket control section of the [API description](2_API.md) for server-side GPIO.

### Case use

```python
from pymycobot.mycobot280 import MyCobot280
import time
import RPi.GPIO as GPIO
# Import the required packages.

# MyCobot280 takes the serial port and baud rate.
# Create a MyCobot280 instance.
# Connect to the Raspberry Pi.
mc = MyCobot280("/dev/ttyAMA0", 1000000)

# Initialize GPIO.
GPIO.setmode(GPIO.BCM)
GPIO.setup(20, GPIO.OUT)
GPIO.setup(21, GPIO.OUT)
# Turn on the suction pump.
GPIO.output(20, 0)

# Wait two seconds.
time.sleep(2)
# Turn off the suction pump.
GPIO.output(20, 1)
time.sleep(0.05)
# Open the vent valve.
GPIO.output(21, 0)
time.sleep(1)
GPIO.output(21, 1)
time.sleep(0.05)
```
