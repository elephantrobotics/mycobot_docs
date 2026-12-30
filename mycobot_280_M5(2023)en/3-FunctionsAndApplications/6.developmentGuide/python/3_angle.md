## Joint Control

For serial multi-joint robots, the control of joint space is to control the variables of each joint of the robot, and the goal is to make each joint of the robot reach the target position at a certain speed.

> **Note:** When setting the angle, the limit of different series of robot arms is different. For details, please refer to the parameter introduction of the corresponding model.


### Single joint control

**send_angle(id, degree, speed)**

- **Function:** Send the specified single joint movement to the specified angle

- **Parameter description:**

  - `id`: Represents the joint of the robot arm. Use numbers 1-6 to represent it.

  - `degree`: Represents the angle of the joint

  - `speed`: Represents the speed of the robot arm movement, ranging from 1 to 100

- **Return value:** 1

**set_encoder(joint_id, encoder, speed)**

- **Function:** Send the specified single joint movement to the specified potential value

- **Parameter description:**

  - `joint_id`: Represents the joint of the robot arm. Use numbers 1-6 to represent it.
  - `encoder`: represents the potential value of the robot arm, the value range is 0 ~ 4096
  - `speed`: Indicates the speed of the robot arm movement, ranging from 1 to 100
- **Return value:** 1

### Multi-joint control

**get_angles()**

- **Function:** Get all joint angles

- **Return value:** `list` A list of floating point values, representing the angles of all joints

**send_angles(angles, speed)**

- **Function:** Send all angles to all joints of the robot arm
- **Parameter description:**
  - `angles`: `(List[float])` contains the angles of all joints. the representation  is: `[20,20,20,20,20,20]`
  - `speed`: Indicates the speed of the robot arm, the value range is 1-100
- **Return value:** 1

**set_encoders(encoders, sp)**

- **Function:** Send potential values ​​to all joints of the robot arm
- **Parameter description:**
  - `encoders (list)`: Six joint encoder values, each in the range 0–4096.
  - `sp`: Indicates the speed of the robot arm, the value range is 1-100
- **Return value:** 1

**sync_send_angles(degrees, speed, timeout=15)**

- **Function:** Synchronously send angles and return when reaching the target point
- **Parameter description:**
  - `degrees`: List of angle values ​​of each joint `List[float]`
  - `speed`: (`int`) The speed of the robot arm, the value range is 1-100
  - `timeout`: The default time is 15s
- **Return value:** 1

**get_radians()**

- **Function:** Get the radians of all joints
- **Return value:** `list` contains a list of all joint radian values

**send_radians(radians, speed)**

- **Function:** Send radian values ​​to all joints of the robot arm
- **Parameter description:**
  - `radians (list)`: Six target angles in radians, subject to each joint's angle limits.
  - `speed (int)`: Movement speed, 1–100.
- **Return value:** 1

### Example use

```python
from pymycobot.mycobot280 import MyCobot280
import time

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

# Move the arm to the zero position.
mc.send_angles([0, 0, 0, 0, 0, 0], 50)

# Wait for the movement to finish.
time.sleep(2.5)

# Move joint 1 to 90 degrees.
mc.send_angle(1, 90, 50)
# Wait for the movement to finish.
time.sleep(2)

# Move the arm from side to side.
# Repeat the movement.
num=5
while num > 0:
    # Move joint 2 to 50 degrees.
    mc.send_angle(2, 50, 50)

    # Wait for the movement to finish.
    time.sleep(1.5)

    # Move joint 2 to -50 degrees.
    mc.send_angle(2, -50, 50)

    # Wait for the movement to finish.
    time.sleep(1.5)

    num -= 1

# Move the arm to a folded position. Read the joint angles to choose another pose.
# Send the chosen joint angles.
mc.send_angles([88.68, -138.51, 150, -128.05, -9.93, -15.29], 50)

# Wait for the movement to finish.
time.sleep(2.5)

# Release the joints for manual movement.
mc.release_all_servos()
```
