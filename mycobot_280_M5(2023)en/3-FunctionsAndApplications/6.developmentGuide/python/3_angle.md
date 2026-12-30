## Joint Control

For serial multi-joint robots, the control of joint space is to control the variables of each joint of the robot, and the goal is to make each joint of the robot reach the target position at a certain speed.

> **Note:** When setting the angle, the limit of different series of robot arms is different. For details, please refer to the parameter introduction of the corresponding model.


### Single joint control

**send_angle(id, degree, speed)**

- **Function:** Move one joint to the target angle.
- **Parameter description:**
  - `id (int)`: Joint ID, 1–6.
  - `degree (int | float)`: Target angle in degrees.
  - `speed (int)`: Movement speed, 1–100.
- **Return value:** `1`: Complete.

**set_encoder(joint_id, encoder, speed)**

- **Function:** Move one joint to the target encoder value.
- **Parameter description:**
  - `joint_id (int)`: Joint ID, 1–6.
  - `encoder (int)`: Target encoder value, 0–4096.
  - `speed (int)`: Movement speed, 1–100.
- **Return value:** `1`: Complete.

### Multi-joint control

**get_angles()**

- **Function:** Read the angles of all six joints.
- **Return value:** `list` Six joint angles in degrees.

**send_angles(angles, speed)**

- **Function:** Set the target angles for all six joints.
- **Parameter description:**
  - `angles (list)`: Six target joint angles in degrees.
  - `speed (int)`: Movement speed, 1–100.
- **Return value:** `1`: Complete.

**set_encoders(encoders, sp)**

- **Function:** Set the target encoder values for all six joints.
- **Parameter description:**
  - `encoders (list)`: Six target encoder values, each from 0 to 4096.
  - `sp (int)`: Movement speed, 1–100.
- **Return value:** `1`: Complete.

**sync_send_angles(degrees, speed, timeout=15)**

- **Function:** Send the target joint angles and wait for the arm to reach them.
- **Parameter description:**
  - `degrees (list)`: Six target joint angles in degrees.
  - `speed (int)`: Movement speed, 1–100.
  - `timeout (int | float)`: Wait timeout in seconds. Default: `15`.
- **Return value:** `1`: Complete.

**get_radians()**

- **Function:** Read the angles of all six joints in radians.
- **Return value:** `list` Six joint angles in radians.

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
