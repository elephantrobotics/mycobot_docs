## Gripper control

Before using Python to control the gripper, you need to install and connect the gripper on the robot arm. Different grippers are compatible with different robots (for specific adaptation information, please refer to **[Product accessories](https://docs.elephantrobotics.com/docs/gitbook/2-serialproduct/2.7-accessories/2.7-accessories.html)**.)

> **Note:**
>
> MyCobot 280 adaptive gripper inserts the gripper into the pins on the Atom, see the following figure:
>
> <img src="../../../resource\3-FunctionsAndApplications\6.developmentGuide\python\Jaw/gripper1.jpg" style="zoom: 67%;" />
>

### Gripper control

**`is_gripper_moving()`**

- **Function:** Determine whether the gripper is running
- **Return value:**
  - `0`: Indicates that the gripper of the robot arm is not running
  - `1`: Indicates that the gripper of the robot arm is running
  - `-1`: Indicates an error

**`set_gripper_state(flag, speed, _type_1=None, is_torque=None)`**

- **function**: Adaptive gripper enable

- **Parameters**:

  - `flag (int) `: 0 - open 1 - close, 254 - release

  - `speed (int)`: 0 ~ 100

  - `_type_1 (int)`:

    - `1` : Adaptive gripper (default state is 1)

    - `2` : A nimble hand with 5 fingers

    - `3` : Parallel gripper

    - `4` : Flexible gripper
  - `is_torque (int)`: Whether the gripper is force-controlled. This parameter can be omitted if no type parameter is specified. (**Note: This parameter is only supported when the end-end Atom firmware version is ≥ 6.5**)

    - `0`: Non-force-controlled gripper

    - `1`: Force-controlled gripper
- **Return value**：
  - `1`: complete

**`set_gripper_value(gripper_value, speed, gripper_type=None, is_torque=None)`**

- **function**: Set the gripper value

- **Parameters**:

  - `gripper_value (int) `: 0 ~ 100

  - `speed (int)`: 0 ~ 100

  - `gripper_type (int)`:

    - `1` : Adaptive gripper (default state is 1)

    - `3` : Parallel gripper

    - `4` : Flexible gripper
  - `is_torque (int)`: Whether the gripper is force-controlled. This parameter can be omitted if no type parameter is specified. (**Note: This parameter is only supported when the end-end Atom firmware version is ≥ 6.5**)

    - `0`: Non-force-controlled gripper

    - `1`: Force-controlled gripper
- **Return value**：
  - `1`: complete

**`get_gripper_value(gripper_type=1)`**

- **Function:** Get the current position data information of the gripper
- **Parameter description:**
  - `gripper_type`: gripper type, the default is adaptive gripper
  - `1`: adaptive gripper
  - `3`: parallel gripper
  - `4`: flexible gripper
- **Return value:** Gripper data information

**`set_HTS_gripper_torque(torque)`**

- **Function:** Set adaptive gripper torque

- **Parameter description:**
  - `torque`: 150 ~ 900

- **Return value:** 0 - Setting failed; 1 - Setting successful

**`get_HTS_gripper_torque()`**

- **Function:** Get adaptive gripper torque

- **Return value:** 150 ~ 900

**`get_gripper_protect_current()`**

- **Function:** Get the gripper protection current
- **Return value:** 1 ~ 500

**`init_gripper()`**

- **Function:** Initialize the gripper
- **Return value:** 0 - Initialization failed; 1 - Initialization successful

**`set_gripper_protect_current(current)`**

- **Function:** Set the gripper protection current
- **Parameter description:**
  - `current`: 1 ~ 500
- **Return value:** 0 - Initialization failed; 1 - Initialization successful

### Example

```python
from pymycobot.mycobot280 import MyCobot280
import time
# Import the required packages.

def gripper_test(mc):
    print("Start check IO part of api\n")
    # Check whether the gripper is moving.
    flag = mc.is_gripper_moving()
    print("Is gripper moving: {}".format(flag))
    time.sleep(1)

    # Set the current position to (2048).
    # Use it when you are sure you need it.
    # Gripper has been initialized for a long time. Generally, there
    # is no need to change the method.
    # Set joint 1 to encoder value 2048.
    mc.set_encoder(1, 2048, 20)
    time.sleep(2)
    # Send target encoder values to all six joints.
    mc.set_encoders([1024, 1024, 1024, 1024, 1024, 1024], 20)
    time.sleep(3)


    # Move the gripper to position 100 at speed 70.
    mc.set_gripper_value(100, 70)
    time.sleep(3)
    # Move the gripper to position 0 at speed 70.
    mc.set_gripper_value(0, 70)
    time.sleep(3)

    # Open the gripper at speed 70.
    mc.set_gripper_state(0, 70)
    time.sleep(3)
    # Close the gripper at speed 70.
    mc.set_gripper_state(1, 70)
    time.sleep(3)

    # Read the gripper position.
    print("")
    print(mc.get_gripper_value())


if __name__ == "__main__":
    # MyCobot280 takes the serial port and baud rate.
    # Serial port examples:
    #       linux： "/dev/ttyUSB0"
    #       windows: "COM3"
    # Baud rate:
    # Arduino baud rate: 115200, or 1000000 if configured.
    #
    #   Example:
    #       mycobot-Arduino:
    #           linux:
    #              mc = MyCobot280("/dev/ttyUSB0", 115200)
    #           windows:
    #              mc = MyCobot280("COM3", 115200)

    # Create a MyCobot280 instance.
    # Connect to the Arduino version.
    mc = MyCobot280('COM3', 115200) # Use 115200 unless the board is configured for 1000000.
    time.sleep(2)
    # Move the arm to the zero position.
    mc.set_encoders([2048, 2048, 2048, 2048, 2048, 2048], 20)
    time.sleep(3)
    gripper_test(mc)
```
