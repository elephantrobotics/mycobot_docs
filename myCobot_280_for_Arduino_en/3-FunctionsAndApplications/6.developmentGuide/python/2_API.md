# MyCobot 280

[toc]

## Python API usage instaructions

API (Application Programming Interface), also known as Application Programming Interface functions, are predefined functions. When using the following function interfaces, please import our API library at the beginning by entering the following code, otherwise it will not run successfully:

```python
# Example
from pymycobot import MyCobot280

mc = MyCobot280('COM3')

# Gets the current angle of all joints
angles = mc.get_angles()
print(angles)

# Set 1 joint to move to 40 and speed to 20
mc.send_angle(1, 40, 20)
```

### 1. System Status

#### `get_modify_version()`

- **Function:** Read the robot revision number.
- **Return value:** `int` Revision number.

#### `clear_queue()`

- **Function:** Clear the queue data

- **Return value:** 1

#### `check_async_or_sync()`

- **Function:** Check whether it is synchronous or asynchronous

- **Return value:**

  - `1`: synchronous

  - `0`: asynchronous

#### `get_system_version()`

- **Function:** Read the Atom firmware version.
- **Return value:** `float` Atom firmware version.

#### `get_error_information()`

- **function：** Obtaining robot error information

- **Return value：** 
    - 0: No error message.
    - 1 ~ 6: The corresponding joint exceeds the limit position.
    - 16 ~ 19: Collision protection.
    - 32: Kinematics inverse solution has no solution.
    - 33 ~ 34: Linear motion has no adjacent solution.

#### `clear_error_information()`

- **function:** Clear robot error message

#### `get_reboot_count()`

- **function:** Get the number of times the machine has been restarted (calculated from the time the firmware is burned)
- **Return value:** `int` Number of restarts

### 2. Overall Status

#### `power_on()`

- **function:** atom open communication (default open)

- **Return value:**
  - `1` - Power on completed.

#### `power_off()`

- **Function:** Power off the robotic arm.
- **Return value:** `1`: Powered off.

#### `is_power_on()`

- **function:** judge whether robot arms is powered on or not

- **Return value:**
  - `1`: power on
  - `0`: power off
  - `-1`: error

#### `release_all_servos(data=None)`

- **Function:** Release all joints.
- **Parameters:**
  - `data (int | None)`: Optional. Releases the joints with damping by default. Use `1` to release them without damping.
- **Return value:** `1`: Released.

#### `read_next_error()`

- **Function:** Read the joint error status.
- **Return value:**
  - `list` Status for the six joints.
  - `0`: No error.
  - `1`: Communication disconnected.
  - `2`: Unstable communication.
  - `3`: Servo error.

#### `get_fresh_mode()`

- **function:** Query sports mode

- **Return value:** 
  - `0`: Interpolation mode
  - `1`: Refresh mode

#### `set_fresh_mode(mode)`

- **Function:** Set the refresh mode.
- **Parameters:**
  - `mode (int)`: `0` runs queued commands in order; `1` prioritizes the latest command.
- **Return value:** `1`: Complete.

#### `set_free_mode(flag)`

- **Function:** Set free-move mode.
- **Parameters:**
  - `flag (int)`: `0` disables free move; `1` enables it.
- **Return value:** `1`: Complete.

#### `is_free_mode()`

- **function:** Check if it is free mode

- **Return value:** 
  - `1`: free mode
  - `0`: on-free mode

#### `focus_all_servos()`

- **Function:** Power on all servos.
- **Return value:** `1`: Complete.

#### `set_vision_mode(flag)`

- **Function:** Set vision tracking mode to restrict orientation flips when sending coordinates in refresh mode.
- **Parameters:**
  - `flag (int)`: `0` disables vision tracking; `1` enables it.
- **Return value:** `1`: Complete.

### 3.MDI Mode and Operation

#### `get_angles()`

- **function:** get the degree of all joints
- **Return value**: `list  `a float list of all degree

#### `get_angles_plan()`

- **Function:** Get the planned angles of all joints

- **Return value**: `list` List of floating points of all degrees

#### `get_radians()`

- **function:** Get the radians of all joints
- **Return value**: `list` a float list of all radians

#### `send_angle(id, degree, speed, _async=False)`

- **function:** send one degree of joint to robot arm
- **Parameters:**
  - `id`: Joint id(`genre.Angle`), range int 1-6
  - `degree`: degree value(`float`)
    | Joint Id | range |
    | ---- | ---- |
    | 1 | -168 ~ 168 |
    | 2 | -135 ~ 135 |
    | 3 | -150 ~ 150 |
    | 4 | -145 ~ 145 |
    | 5 | -155 ~ 160 |
    | 6 | -180 ~ 180 |

  - `speed`：the speed and range of the robotic arm's movement 1~100
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `send_angles(angles, speed, _async=False)`

- **Function:** Send target angles to all six joints.
- **Parameters:**
  - `angles (list)`: Six target angles in degrees.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `send_radians(radians, speed, _async=False)`

- **Function:** Send target angles in radians to all six joints.
- **Parameters:**
  - `radians (list)`: Six target angles in radians.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `go_home()`

- **function:** Control the robotic arm to return to the zero position
- **Return value:**
  - `1`: complete

#### `get_coords(angles=None)`

- **Function:** Read the arm coordinates in the base frame.
- **Parameters:**
  - `angles (list | None)`: Optional. Six joint angles. Omit to read the current coordinates.
- **Return value:** `list` Coordinates `[x, y, z, rx, ry, rz]`.

#### `get_coords_plan()`

- **Function:** Read the planned coordinates in the base frame.
- **Return value:** `list` Planned coordinates `[x, y, z, rx, ry, rz]`.

#### `send_coord(id, coord, speed, _async=False)`

- **function:** send one coord to robot arm
- **Parameters:**
  - `id`:send one coord to robot arm, 1-6 corresponds to [x, y, z, rx, ry, rz]
  - `coord`: coord value(`float`)
    | Coord Id | range |
    | ---- | ---- |
    | x | -281.45 ~ 281.45 |
    | y | -281.45 ~ 281.45 |
    | z | -70 ~ 412.67 |
    | rx | -180 ~ 180 |
    | ry | -180 ~ 180 |
    | rz | -180 ~ 180 |
  - `speed`: (`int`) 1-100
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `send_coords(coords, speed, mode=None, _async=False)`

- **Function:** Send target coordinates and orientation.
- **Parameters:**
  - `coords (list)`: Target coordinates `[x, y, z, rx, ry, rz]`.
  - `speed (int)`: Movement speed, 1–100.
  - `mode (int | None)`: `0` for nonlinear movement; `1` for linear movement. Default: `None`.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `pause()`

- **function:** Control the instruction to pause the core and stop all movement instructions
- **Return value**:
  - `1` - stopped
  - `0` - not stop
  - `-1` - error

#### `wait(t)`

- **Function:** Wait for the specified time.
- **Parameters:**
  - `t (int | float)`: Time in seconds, greater than or equal to 0.
- **Return value:** The current robot instance.

#### `sync_send_angles(degrees, speed, timeout=15)`

- **function：** Send the angle in synchronous state and return when the target point is reached
- **Parameters:**
  - `degrees`: a list of degree value(`List[float]`), length 6
  - `speed`: (`int`) 1 ~ 100
  - `timeout`: default 15 s
- **Return value:**
  - `1` - complete

#### `sync_send_coords(coords, speed, mode=0, timeout=15)`

- **function：** Send the coord in synchronous state and return when the target point is reached
- **Parameters:**
  - `coords`: a list of coord value(`List[float]`), length 6
  - `speed`: (`int`) 1 ~ 100
  - `mode`: (`int`) 0 - angular（default）, 1 - linear
  - `timeout`: default 15 s
- **Return value:**
  - `1` - complete

#### `get_angles_coords()`

- **function：** Get joint angles and coordinates

- **Return value:** A list with a length of 12. The first six digits are angle information, and the last six digits are coordinate information.

#### `is_paused()`

- **function:** Check if the program has paused the move command
- **Return value:**
  - `1` - paused
  - `0` - not paused
  - `-1` - error

#### `resume()`

- **function:** resume the robot movement and complete the previous command
- **Return value:**
  - `1` - complete

#### `stop()`

- **function:** stop all movements of robot
- **Return value**:
  - `1` - stopped
  - `0` - not stop
  - `-1` - error

#### `is_in_position(data, id=0)`

- **Function:** Check whether the arm has reached the target position.
- **Parameters:**
  - `data (list)`: Six joint angles or coordinates.
  - `id (int)`: `0` for angles (default); `1` for coordinates.
- **Return value:**
  - `1`: Reached.
  - `0`: Not reached.
  - `-1`: Error.

#### `is_moving()`

- **Function:** Check whether the arm is moving.
- **Return value:**
  - `1`: Moving.
  - `0`: Stationary.
  - `-1`: Error.

#### `angles_to_coords(angles)`

- **Function** : Convert angles to coordinates.
- **Parameters:**
  - `angles`: `list` List of floating points for all angles.
- **Return value**: `list` List of floating points for all coordinates.

#### `solve_inv_kinematics(target_coords, current_angles)`

- **Function** : Convert coordinates to angles.
- **Parameters:**
  - `target_coords`: `list` List of floating points for all coordinates.
  - `current_angles`: `list` List of floating points for all angles, current angles of the robot
- **Return value**: `list` List of floating points for all angles.

#### `drag_start_record()`

- **Function** : Start trajectory recording.

- **Return value**: `int` Recording queue length.

#### `drag_end_record()`

- **Function** : End trajectory recording.

- **Return value**: `int` Recording queue length.

#### `drag_get_record_data()`

- **Function:** Read the recorded trajectory.
- **Return value:**
  - `list` The joint encoder values and movement speeds.
  - `-1`: The recording queue is empty.

#### `drag_get_record_len()`

- **Function** : Get the total number of recording points.

- **Return value**: `int` Recording queue length.

#### `drag_clear_record_data()`

- **Function** : Clear the recording track.

- **Return value**: `int` Recording queue length.

### 4. JOG Mode and Operation

#### `jog_angle(joint_id, direction, speed, _async=False)`

- **Function:** Jog a joint.
- **Parameters:**
  - `joint_id (int)`: Joint ID, 1–6.
  - `direction (int)`: `0` for negative; `1` for positive.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `jog_coord(coord_id, direction, speed, _async=False)`

- **Function:** Jog a coordinate axis.
- **Parameters:**
  - `coord_id (int)`: Coordinate ID, 1–6.
  - `direction (int)`: `0` for negative; `1` for positive.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `jog_rpy(end_direction, direction, speed, _async=False)`

- **Function:** Jog the end effector around a fixed axis of the base frame.
- **Parameters:**
  - `end_direction (int)`: `1`–`3` select roll, pitch, and yaw.
  - `direction (int)`: `0` for reverse rotation; `1` for forward rotation.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `jog_increment_angle(joint_id, increment, speed, _async=False)`

- **Function:** Move a joint by an angle increment.
- **Parameters:**
  - `joint_id (int)`: Joint ID, 1–6.
  - `increment (int | float)`: Angle increment from the current position.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `jog_increment_coord(id, increment, speed, _async=False)`

- **Function:** Move along a coordinate axis by an increment.
- **Parameters:**
  - `id (int)`: Coordinate ID, 1–6.
  - `increment (int | float)`: Coordinate increment from the current position.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### `set_encoder(joint_id, encoder, speed)`

- **function**: Set a single joint rotation to the specified potential value

- **Parameters**

  - `joint_id`: (`int`) 1-6
  - `encoder`: 0 ~ 4096
  - `speed`: 1 ~ 100
- **Return value:**
  - `1`: complete

#### `get_encoder(joint_id)`

- **function**: Set a single joint rotation to the specified potential value

- **Parameters**

  - `joint_id`: (`int`) 1-6

- **Return value:** (`int`) Joint potential value

#### `set_encoders(encoders, sp)`

- **Function:** Send target encoder values to all six joints.
- **Parameters:**
  - `encoders (list)`: Six encoder values, each in the range 0–4096.
  - `sp (int)`: Movement speed, 1–100.
- **Return value:** `1`: Complete.

#### `get_encoders()`

- **function**: Get the six joints of the manipulator.

- **Return value:** (`list`) the list of encoders

### 5. Running status and Settings

#### `get_joint_min_angle(joint_id)`

- **function:** Gets the minimum movement angle of the specified joint
- **Parameters:**
  - ` joint_id` : Enter joint ID (range 1-6)
- **Return value**：`float` Angle value

#### `get_joint_max_angle(joint_id)`

- **function:** Gets the maximum movement angle of the specified joint
- **Parameters:**
  - ` joint_id` : Enter joint ID (range 1-6)
- **Return value:** `float` Angle value

#### `set_joint_min(id, angle)`

- **function:** Set minimum joint angle limit
- **Parameters:**
  - `id` : Enter joint ID (range 1-6)
  - `angle`: Refer to the limit information of the corresponding joint in the [send_angle()](#send_angleid-degree-speed) interface, which must not be less than the minimum value
- **Return value:**
  - `1`: complete

#### `set_joint_max(id, angle)`

- **function:** Set maximum joint angle limit
- **Parameters:**
  - `id` : Enter joint ID (range 1-6)
  - `angle`: Refer to the limit information of the corresponding joint in the [send_angle()](#send_angleid-degree-speed) interface, which must not be greater than the maximum value
- **Return value:**
  - `1`: complete

### 6. Joint motor control

#### `is_servo_enable(servo_id)`

- **function:** Detecting joint connection status
- **Parameters:** `servo id` 1-6
- **Return value:**
  - `1`: Connection successful
  - `0`: not connected
  - `-1`: error

#### `is_all_servo_enable()`

- **function:** Detect the status of all joint connections
- **Return value:**
  - `1`: Connection successful
  - `0`: not connected
  - `-1`: error

#### `set_servo_calibration(servo_id)`

- **Function:** Set the current joint position as the angle zero point, corresponding to encoder value 2048.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6.
- **Return value:** `1`: Complete.

#### `release_servo(servo_id, mode=None)`

- **Function:** Release a joint servo.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6.
  - `mode (int | None)`: Releases with damping by default. Use `1` to release without damping.
- **Return value:**
  - `1`: Released.
  - `0`: Release failed.
  - `-1`: Error.

#### `focus_servo(servo_id)`

- **Function:** Power on a joint servo.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6.
- **Return value:**
  - `1`: Powered on.
  - `0`: Power-on failed.
  - `-1`: Error.

#### `set_servo_data(servo_id, data_id, value, mode=None)`

- **Function:** Set the parameter at a servo data address.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6. Use `7` for the gripper.
  - `data_id (int)`: Data address.
  - `value (int)`: Parameter value, 0–4096.
  - `mode (int | None)`: `None` (default) or `0` for one byte; `1` for two bytes.
- **Return value:** `1`: Complete.

#### `get_servo_data(servo_id, data_id, mode=None)`

- **Function:** Read the parameter at a servo data address.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6. Use `7` for the gripper.
  - `data_id (int)`: Data address.
  - `mode (int | None)`: `None` (default) or `0` for one byte; `1` for two bytes.
- **Return value:** `int` Parameter value, 0–4096.

#### `joint_brake(joint_id)`

- **Function:** Stop a moving joint. The braking distance increases with the current speed.
- **Parameters:**
  - `joint_id (int)`: Joint ID, 1–6.
- **Return value:** `1`: Complete.

### 7. 9g Servo

#### `move_round()`

- **function**：Drive the 9g steering gear clockwise for one revolution
- **Return value**：
  - `1`: complete

#### `set_four_pieces_zero()`

- **function**：Set the zero position of the four-piece motor
- **Return value**：
  - `1`: success
  - `0`: failed

### 8. Servo state value

#### `get_servo_speeds()`

- **function**：Get the movement speed of all joints
- **Return value**： A list unit step/s

#### `get_servo_voltages()`

- **function**：Get joint voltages
- **Return value**： A list volts < 24 V

#### `get_servo_status()`

- **function**：Get the movement status of all joints
- **Return value**： A list,[voltage, sensor, temperature, current, angle, overload], a value of `0` means no error, a value of `1` indicates an error

#### `get_servo_temps()`

- **function**：Get joint temperature
- **Return value**： A list unit ℃

#### `backup_servo_params(servo_id)`

- **Function:** Back up servo parameters. Requires firmware later than 7.4.0.
- **Parameters:**
  - `servo_id (int)`: Servo ID, 1–6. Use `254` for all servos.
- **Return value:** `1`: Complete.

#### `restore_servo_params(servo_id)`

- **Function:** Restore backed-up servo parameters. Requires firmware later than 7.4.0.
- **Parameters:**
  - `servo_id (int)`: Servo ID, 1–6. Use `254` for all servos.
- **Return value:** `1`: Complete.

### 9. Robotic arm end IO control

#### `set_color(r=0, g=0, b=0)`

- **Function:** Set the end light color.
- **Parameters:**
  - `r (int)`: Red component, 0–255.
  - `g (int)`: Green component, 0–255.
  - `b (int)`: Blue component, 0–255.
- **Return value:** `1`: Complete.

#### `set_digital_output(pin_no, pin_signal)`

- **Function:** Set the output level of an Atom pin.
- **Parameters:**
  - `pin_no (int)`: Atom output pin `23` or `33`.
  - `pin_signal (int)`: `0` for low; `1` for high.
- **Return value:** `1`: Complete.

#### `get_digital_input(pin_no)`

- **Function:** Read the input level of an Atom pin.
- **Parameters:**
  - `pin_no (int)`: Atom input pin `19` or `22`.
- **Return value:**
  - `0`: Low.
  - `1`: High.

#### `set_pin_mode(pin_no, pin_mode)`

- **Function:** Set the mode of an Atom pin.
- **Parameters:**
  - `pin_no (int)`: Atom pin number.
  - `pin_mode (int)`: `0` for input, `1` for output, or `2` for pull-up input.
- **Return value:** `1`: Complete.

### 10. Robotic arm end gripper control

#### `set_gripper_state(flag, speed, _type_1=None, is_torque=None)`

- **Function:** Open, close, or release the gripper at the specified speed.
- **Parameters:**
  - `flag (int)`: `0` opens, `1` closes, and `254` releases the gripper.
  - `speed (int)`: Gripper speed, 0–100.
  - `_type_1 (int | None)`: `1` adaptive (default), `2` five-finger dexterous hand, `3` parallel, `4` flexible.
  - `is_torque (int | None)`: `0` for a non-force-controlled gripper; `1` for a force-controlled gripper. Requires Atom firmware 6.5 or later.
- **Return value:** `1`: Complete.

#### `set_gripper_value(gripper_value, speed, gripper_type=None, is_torque=None)`

- **Function:** Move the gripper to the target position at the specified speed.
- **Parameters:**
  - `gripper_value (int)`: Target position, 0–100.
  - `speed (int)`: Gripper speed, 0–100.
  - `gripper_type (int | None)`: `1` adaptive (default), `3` parallel, `4` flexible.
  - `is_torque (int | None)`: `0` for a non-force-controlled gripper; `1` for a force-controlled gripper. Requires Atom firmware 6.5 or later.
- **Return value:** `1`: Complete.

#### `gripper_stop()`

- **Function**: Stop gripper movement
- **Return value**:
  - `1`: Completed

#### `set_gripper_calibration()`

- **function**: Set the current position of the gripper to zero
- **Return value**：
  - `1`: complete

#### `is_gripper_moving()`

- **function**: Judge whether the gripper is moving or not
- **Return value**：
  - `0`: not moving
  - `1`: is moving
  - `-1`: error data

#### `get_gripper_value(gripper_type=1)`

- **Function:** Read the current gripper position.
- **Parameters:**
  - `gripper_type (int)`: Optional. `1` adaptive (default), `3` parallel, `4` flexible.
- **Return value:** `int` Current gripper position.

#### `set_pwm_output(channel, frequency, pin_val)`

- **function**: PWM control
- **Parameters**:
  - `channel` : (int): IO number.
  - `frequency`: (int): clock frequency
  - `pin_val`: (int) Duty cycle 0 ~ 256; 128 means 50%
- **Return value**：
  - `1`: complete

#### `set_HTS_gripper_torque(torque)`

- **function**: Set new adaptive gripper torque
- **Parameters**: 
  - `torque`: (int): 150 ~ 980
- **Return value**:
  - `0`: Set failed
  - `1`: Set successful

#### `get_HTS_gripper_torque()`

- **function**: Get gripper torque
- **Return value**:  (int) 150 ~ 980

#### `get_gripper_protect_current()`

- **function**: Get the gripper protection current
- **Return value**:  (int) 1 ~ 500

#### `set_gripper_protect_current(current)`

- **function**: Set the gripper protection current
- **Parameters**: 
  - `current`: (int): 1 ~ 500
- **Return value**:
  - `1`: complete

#### `init_gripper()`

- **function**: Initialize gripper
- **Return value**: 
  - `1`: complete

#### `is_torque_gripper()`

- **Function:** Check whether the gripper is force-controlled.
- **Return value:**
  - `1`: Force-controlled gripper.
  - `0`: Non-force-controlled gripper.
  - `-1`: Unknown gripper type or firmware version read failed.

### 11. Communication mode

#### `set_transponder_mode(mode)`

- **function:** Set basic communication mode
- **Parameters:**
  - `mode` : 0 - Turn off transparent transmission，1 - Open transparent transmission
- **Return value:**
   - `1`: complete

#### `get_transponder_mode()`

- **Function:** Read the serial transmission mode.
- **Return value:**
  - `1`: Transparent transmission enabled; checks all data.
  - `0`: Transparent transmission disabled.

### 12. Cartesian space coordinate parameter setting

#### `set_tool_reference(coords)`

- **function:** Set tool coordinate system.
- **Parameters**：
  - `coords`: (`list`) [x, y, z, rx, ry, rz].
- **Return value:** 
  - `1`: complete

#### `get_tool_reference()`

- **function:** Get tool coordinate system.
- **Return value:** (`list`) [x, y, z, rx, ry, rz]

#### `set_world_reference(coords)`

- **function:** Set world coordinate system.
- **Parameters**：
  - `coords`: (`list`) [x, y, z, rx, ry, rz].
- **Return value:** 
  - `1`: complete

#### `get_world_reference()`

- **function:** Get world coordinate system.
- **Return value:** `list` [x, y, z, rx, ry, rz].

#### `set_reference_frame(rftype)`

- **Function:** Set the reference frame.
- **Parameters:**
  - `rftype (int)`: `0` for the base frame (default); `1` for the tool frame.
- **Return value:** `1`: Complete.

#### `get_reference_frame()`

- **Function:** Read the reference frame.
- **Return value:**
  - `0`: Base frame.
  - `1`: Tool frame.

#### `set_movement_type(move_type)`

- **function:** Set movement type.
- **Parameters**：
  - `move_type`: 1 - movel, 0 - moveJ.
- **Return value:**
   - `1`: complete

#### `get_movement_type()`

- **function:** Get movement type.
- **Return value:**
  - `1` - movel
  - `0` - moveJ

#### `set_end_type(end)`

- **function:** Set end coordinate system
- **Parameters:**
  - `end (int)`: `0` - flange, `1` - tool
- **Return value:**
   - `1`: complete

#### `get_end_type()`

- **function:** Obtain the end coordinate system
- **Return value:**
  - `0` - flange
  - `1` - tool

### 13. Local GPIO

These methods control GPIO on the host running Python. The host must support `RPi.GPIO`.

#### `gpio_init()`

- **Function:** Initialize the GPIO module in BCM mode.
- **Return value:** `None`: No return value.

#### `gpio_output(pin, v)`

- **Function:** Set a local GPIO output level.
- **Parameters:**
  - `pin (int)`: Pin number.
  - `v (int)`: `0` for low; `1` for high.
- **Return value:** `None`: No return value.

### 14. utils (module)

This module supports some helper methods. Use the code entered at the beginning of the file to import the module:

```python
from pymycobot import utils
```

#### `utils.get_port_list()`

- **Function**: Get a list of all current serial port numbers

- **Return value:** Serial port list (`list`)

#### `utils.detect_port_of_basic()`

- **Function:** Find the serial port of the first detected M5 Basic.
- **Return value:**
  - `str` Serial port of the detected M5 Basic.
  - `None`: No port detected.

## MyCobot 280 Socket

> Note:
> The robotic arm that uses this class of premise has a server and has been turned on.

Use TCP/IP to control the robotic arm

### Client

```python
# demo
from pymycobot import MyCobot280Socket
# Port 9000 is used by default
mc = MyCobot280Socket("192.168.10.10", 9000, timeout=1.0)

res = mc.get_angles()
print(res)

mc.send_angles([0,0,0,0,0,0],20)
...
```

### Server

The server uses `Server_280.py`. See the [TCP/IP guide](7_TCPIP.md) for setup.

### socket control

These methods control the host GPIO on a Socket server that supports GPIO.


> Note:
> Most of the methods are the same as the class MyCobot280, only the new methods are listed here.


#### `set_gpio_mode(mode)`

- **Function:** Set the pin numbering mode on the Socket server.
- **Parameters:**
  - `mode (str)`: `BCM` or `BOARD`.

#### `set_gpio_out(pin_no, mode)`

- **function**: Set the pin as input or output.

- **Parameters**

  - `pin_no` (`int`) pin id.
  - `mode` (`str`) "in" or "out"

#### `set_gpio_output(pin_no, state)`

- **function**: Set the pin to high or low level.

- **Parameters**

  - `pin_no` (`int`) pin id.
  - `state` (`int`) 0 or 1

#### `get_gpio_in(pin_no)`

- **function**: Get pin level status.

- **Parameters**

  - `pin_no` (`int`) pin id.
- **Return value:** `0` is low level `1` is high level
