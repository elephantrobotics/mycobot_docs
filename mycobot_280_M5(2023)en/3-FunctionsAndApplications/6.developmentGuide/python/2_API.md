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

>>**Note:** Some function interfaces have return values, but if you enter the code directly, the result returned is no return value. You need to use the print function to print out the result. For example, if you want to get the current angle value of the robot arm, you can use get_angles(), but directly entering this function will not give you any result. The correct way to write it is: print(get_angles()) to print out the speed value. If the API description below indicates that there is no return value, you do not need to use the print function. Otherwise, you need to use the print function to print the result.

### 1. System Status

#### 1.1 `get_system_version()`

- **Function:** Read the Atom firmware version.
- **Return value:** `float` Atom firmware version.

#### 1.2 `get_basic_version()`

- **function：** Get basic firmware version for M5 version
- **Return value：** `float` firmware version

#### 1.3 `get_basic_modify_version()`

- **Function:** Read the M5 base firmware revision.
- **Return value:**
  - `int` Revision number.
  - `-1`: Read failed.

#### 1.4 `get_modify_version()`

- **Function:** Read the robot revision number.
- **Return value:** `int` Revision number.

#### 1.5 `get_error_information()`

- **function：** Obtaining robot error information

- **Return value：** 
    - 0: No error message.
    - 1 ~ 6: The corresponding joint exceeds the limit position.
    - 16 ~ 19: Collision protection.
    - 32: Kinematics inverse solution has no solution.
    - 33 ~ 34: Linear motion has no adjacent solution.

#### 1.6 `clear_error_information()`

- **function:** Clear robot error message

#### 1.7 `clear_queue()`

- **Function:** Clear the queue data
- **Return value:** 1

#### 1.8 `check_async_or_sync()`

- **Function:** Check whether it is synchronous or asynchronous
- **Return value:**
  - `1`: synchronous
  - `0`: asynchronous

#### 1.9 `get_reboot_count()`

- **function:** Get the number of times the machine has been restarted (calculated from the time the firmware is burned)
- **Return value:** `int` Number of restarts

### 2. Overall Status

#### 2.1 `power_on()`

- **function:** atom open communication (default open)

- **Return value:**
  - `1` - Power on completed.

#### 2.2 `power_off()`

- **Function:** Power off the robotic arm.
- **Return value:** `1`: Powered off.

#### 2.3 `is_power_on()`

- **function:** judge whether robot arms is powered on or not

- **Return value:**
  - `1`: power on
  - `0`: power off
  - `-1`: error

#### 2.4 `release_all_servos(data=None)`

- **Function:** Release all joints.
- **Parameters:**
  - `data (int | None)`: Optional. Releases the joints with damping by default. Use `1` to release them without damping.
- **Return value:** `1`: Released.

#### 2.5 `read_next_error()`

- **Function:** Read the joint error status.
- **Return value:**
  - `list` Status for the six joints.
  - `0`: No error.
  - `1`: Communication disconnected.
  - `2`: Unstable communication.
  - `3`: Servo error.

#### 2.6 `get_fresh_mode()`

- **function:** Query sports mode

- **Return value:** 
  - `0`: Interpolation mode
  - `1`: Refresh mode

#### 2.7 `set_fresh_mode(mode)`

- **Function:** Set the refresh mode.
- **Parameters:**
  - `mode (int)`: `0` runs queued commands in order; `1` prioritizes the latest command.
- **Return value:** `1`: Complete.

#### 2.8 `set_free_mode(flag)`

- **Function:** Set free-move mode.
- **Parameters:**
  - `flag (int)`: `0` disables free move; `1` enables it.
- **Return value:** `1`: Complete.

#### 2.9 `is_free_mode()`

- **function:** Check if it is free mode

- **Return value:** 
  - `1`: free mode
  - `0`: on-free mode

#### 2.10 `focus_all_servos()`

- **Function:** Power on all servos.
- **Return value:** `1`: Complete.

#### 2.11 `set_vision_mode(flag)`

- **Function:** Set vision tracking mode to restrict orientation flips when sending coordinates in refresh mode.
- **Parameters:**
  - `flag (int)`: `0` disables vision tracking; `1` enables it.
- **Return value:** `1`: Complete.

### 3.MDI Mode and Operation

#### 3.1 `get_angles()`

- **function:** get the degree of all joints
- **Return value**: `list  `a float list of all degree

#### 3.2 `get_angles_plan()`

- **Function:** Get the planned angles of all joints
- **Return value**: `list` List of floating points of all degrees

#### 3.3 `get_radians()`

- **function:** Get the radians of all joints
- **Return value**: `list` a float list of all radians

#### 3.4 `send_angle(id, degree, speed, _async=False)`

- **function:** send one degree of joint to robot arm
- **Parameters:**
  - `id`: Joint id, range int 1-6
  - `degree`: degree value(`float`)

  >> **Note:** ⚠ This joint limit information function is only available on Atom firmware ≥ 7.3 and pymycobot library ≥ 4.0.2.
  
    <table>
      <tr>
             <th>Joint Id</th>
             <th>Range</th>
      </tr>
      <tr>
             <td text-align: center>1</td>
             <td>-168 ~ 168</td>
      </tr>
      <tr>
             <td>2</td>
             <td>-140 ~ 140</td>
      </tr>
      <tr>
             <td>3</td>
             <td>-150 ~ 150</td>
      </tr>
        <tr>
             <td>4</td>
             <td> -150 ~ 150</td>
      </tr>
      <tr>
             <td>5</td>
             <td>-155 ~ 160</td>
      </tr>
      <tr>
             <td>6</td>
             <td>-180 ~ 180</td>
      </tr>
    </table>

  - `speed`：the speed and range of the robotic arm's movement 1~100
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 3.5 `send_angles(angles, speed, _async=False)`

- **Function:** Send target angles to all six joints.
- **Parameters:**
  - `angles (list)`: Six target angles in degrees.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 3.6 `send_radians(radians, speed, _async=False)`

- **Function:** Send target angles in radians to all six joints.
- **Parameters:**
  - `radians (list)`: Six target angles in radians.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 3.7 `go_home()`

- **function:** Control the robotic arm to return to the zero position
- **Return value:**
  - `1`: complete

#### 3.8 `get_coords(angles=None)`

- **Function:** Read the arm coordinates in the base frame.
- **Parameters:**
  - `angles (list | None)`: Optional. Six joint angles. Omit to read the current coordinates.
- **Return value:** `list` Coordinates `[x, y, z, rx, ry, rz]`.

#### 3.9 `get_coords_plan()`

- **Function:** Read the planned coordinates in the base frame.
- **Return value:** `list` Planned coordinates `[x, y, z, rx, ry, rz]`.

#### 3.10 `send_coord(id, coord, speed, _async=False)`

- **function:** send one coord to robot arm
- **Parameters:**
  - `id`:send one coord to robot arm, 1-6 corresponds to [x, y, z, rx, ry, rz]
  - `coord`: coord value(`float`)

<table>
  <tr>
         <th>Coord ID</th>
         <th>Range</th>
  </tr>
  <tr>
         <td text-align: center>x</td>
         <td>-281.45 ~ 281.45</td>
  </tr>
  <tr>
         <td>y</td>
         <td>-281.45 ~ 281.45</td>
  </tr>
  <tr>
         <td>z</td>
         <td>-70 ~ 412.67</td>
  </tr>
    <tr>
         <td>rx</td>
         <td> -180 ~ 180</td>
  </tr>
  <tr>
         <td>ry</td>
         <td>-180 ~ 180</td>
  </tr>
  <tr>
         <td>rz</td>
         <td>-180 ~ 180</td>
  </tr>
</table>

  - `speed`: (`int`) 1-100
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 3.11 `send_coords(coords, speed, mode=None, _async=False)`

- **Function:** Send target coordinates and orientation.
- **Parameters:**
  - `coords (list)`: Target coordinates `[x, y, z, rx, ry, rz]`.
  - `speed (int)`: Movement speed, 1–100.
  - `mode (int | None)`: `0` for nonlinear movement; `1` for linear movement. Default: `None`.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 3.12 `pause()`

- **function:** Control the instruction to pause the core and stop all movement instructions
- **Return value**:
  - `1` - stopped
  - `0` - not stop
  - `-1` - error

#### 3.13 `wait(t)`

- **Function:** Wait for the specified time.
- **Parameters:**
  - `t (int | float)`: Time in seconds, greater than or equal to 0.
- **Return value:** The current robot instance.

#### 3.14 `sync_send_angles(degrees, speed, timeout=15)`

- **function：** Send the angle in synchronous state and return when the target point is reached
- **Parameters:**
  - `degrees`: a list of degree value(`List[float]`), length 6
  - `speed`: (`int`) 1 ~ 100
  - `timeout`: default 15 seconds
- **Return value:**
  - `1`: complete

#### 3.15 `sync_send_coords(coords, speed, mode=0, timeout=15)`

- **function：** Send the coord in synchronous state and return when the target point is reached
- **Parameters:**
  - `coords`: a list of coord value(`List[float]`), length 6
  - `speed`: (`int`) 1 ~ 100
  - `mode`: (`int`) 0 - angular（default）, 1 - linear
  - `timeout`: default 15 seconds
- **Return value:**
  - `1`: complete

#### 3.16 `get_angles_coords()`

- **function：** Get joint angles and coordinates

- **Return value:** A list with a length of 12. The first six digits are angle information, and the last six digits are coordinate information.

#### 3.17 `is_paused()`

- **function:** Check if the program has paused the move command
- **Return value:**
  - `1` - paused
  - `0` - not paused
  - `-1` - error

#### 3.18 `resume()`

- **function:** resume the robot movement and complete the previous command
- **Return value:**
  - `1` - complete

#### 3.19 `stop()`

- **function:** stop all movements of robot
- **Return value**:
  - `1` - stopped
  - `0` - not stop
  - `-1` - error

#### 3.20 `is_in_position(data, id=0)`

- **Function:** Check whether the arm has reached the target position.
- **Parameters:**
  - `data (list)`: Six joint angles or coordinates.
  - `id (int)`: `0` for angles (default); `1` for coordinates.
- **Return value:**
  - `1`: Reached.
  - `0`: Not reached.
  - `-1`: Error.

#### 3.21 `is_moving()`

- **Function:** Check whether the arm is moving.
- **Return value:**
  - `1`: Moving.
  - `0`: Stationary.
  - `-1`: Error.

#### 3.22 `angles_to_coords(angles)`

- **Function** : Convert angles to coordinates.
- **Parameters:**
  - `angles`: `list` List of floating points for all angles.
- **Return value**: `list` List of floating points for all coordinates.

#### 3.23 `solve_inv_kinematics(target_coords, current_angles)`

- **Function** : Convert coordinates to angles.
- **Parameters:**
  - `target_coords`: `list` List of floating points for all coordinates.
  - `current_angles`: `list` List of floating points for all angles, current angles of the robot
- **Return value**: `list` List of floating points for all angles.

#### 3.24 `drag_start_record()`

- **Function** : Start trajectory recording.
- **Return value**: `int` Recording queue length.

#### 3.25 `drag_end_record()`

- **Function** : End trajectory recording.
- **Return value**: `int` Recording queue length.

#### 3.26 `drag_get_record_data()`

- **Function:** Read the recorded trajectory.
- **Return value:**
  - `list` The joint encoder values and movement speeds.
  - `-1`: The recording queue is empty.

#### 3.27 `drag_get_record_len()`

- **Function** : Get the total number of recording points.
- **Return value**: `int` Recording queue length.

#### 3.28 `drag_clear_record_data()`

- **Function** : Clear the recording track.
- **Return value**: `int` Recording queue length.

### 4. JOG Mode and Operation

#### 4.1 `jog_angle(joint_id, direction, speed, _async=False)`

- **Function:** Jog a joint.
- **Parameters:**
  - `joint_id (int)`: Joint ID, 1–6.
  - `direction (int)`: `0` for negative; `1` for positive.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 4.2 `jog_coord(coord_id, direction, speed, _async=False)`

- **Function:** Jog a coordinate axis.
- **Parameters:**
  - `coord_id (int)`: Coordinate ID, 1–6.
  - `direction (int)`: `0` for negative; `1` for positive.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 4.3 `jog_rpy(end_direction, direction, speed, _async=False)`

- **Function:** Jog the end effector around a fixed axis of the base frame.
- **Parameters:**
  - `end_direction (int)`: `1`–`3` select roll, pitch, and yaw.
  - `direction (int)`: `0` for reverse rotation; `1` for forward rotation.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 4.4 `jog_increment_angle(joint_id, increment, speed, _async=False)`

- **Function:** Move a joint by an angle increment.
- **Parameters:**
  - `joint_id (int)`: Joint ID, 1–6.
  - `increment (int | float)`: Angle increment from the current position.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 4.5 `jog_increment_coord(id, increment, speed, _async=False)`

- **Function:** Move along a coordinate axis by an increment.
- **Parameters:**
  - `id (int)`: Coordinate ID, 1–6.
  - `increment (int | float)`: Coordinate increment from the current position.
  - `speed (int)`: Movement speed, 1–100.
  - `_async (bool)`: `True` sends the command asynchronously. Default: `False`.
- **Return value:**
  - `1`: Complete.
  - `None`: Asynchronous command sent.

#### 4.6 `set_encoder(joint_id, encoder, speed)`

- **function**: Set a single joint rotation to the specified potential value

- **Parameters**

  - `joint_id`: (`int`) 1-6
  - `encoder`: 0 ~ 4096
  - `speed`: 1 ~ 100
- **Return value:**
  - `1`: complete

#### 4.7 `get_encoder(joint_id)`

- **function**: Set a single joint rotation to the specified potential value

- **Parameters**

  - `joint_id`: (`int`) 1-6

- **Return value:** (`int`) Joint potential value

#### 4.8 `set_encoders(encoders, sp)`

- **Function:** Send target encoder values to all six joints.
- **Parameters:**
  - `encoders (list)`: Six encoder values, each in the range 0–4096.
  - `sp (int)`: Movement speed, 1–100.
- **Return value:** `1`: Complete.

#### 4.9 `get_encoders()`

- **function**: Get the six joints of the manipulator.

- **Return value:** (`list`) the list of encoders

### 5. Running status and Settings

#### 5.1 `get_joint_min_angle(joint_id)`

- **function:** Gets the minimum movement angle of the specified joint
- **Parameters:**
  - ` joint_id` : Enter joint ID (range 1-6)
- **Return value**：`float` Angle value

#### 5.2 `get_joint_max_angle(joint_id)`

- **function:** Gets the maximum movement angle of the specified joint
- **Parameters:**
  - ` joint_id` : Enter joint ID (range 1-6)
- **Return value:** `float` Angle value

#### 5.3 `set_joint_min(id, angle)`

- **function:** Set minimum joint angle limit
- **Parameters:**
  - `id` : Enter joint ID (range 1-6)
  - `angle`: Refer to the limit information of the corresponding joint in the [send_angle()](#32-send_angleid-degree-speed) interface, which must not be less than the minimum value
- **Return value:**
  - `1`: complete

#### 5.4 `set_joint_max(id, angle)`

- **function:** Set maximum joint angle limit
- **Parameters:**
  - `id` : Enter joint ID (range 1-6)
  - `angle`: Refer to the limit information of the corresponding joint in the [send_angle()](#32-send_angleid-degree-speed) interface, which must not be greater than the maximum value
- **Return value:**
  - `1`: complete

### 6. Joint motor control

#### 6.1 `is_servo_enable(servo_id)`

- **function:** Detecting joint connection status
- **Parameters:** `servo id` 1-6
- **Return value:**
  - `1`: Connection successful
  - `0`: not connected
  - `-1`: error

#### 6.2 `is_all_servo_enable()`

- **function:** Detect the status of all joint connections
- **Return value:**
  - `1`: Connection successful
  - `0`: not connected
  - `-1`: error

#### 6.3 `set_servo_calibration(servo_id)`

- **Function:** Set the current joint position as the angle zero point, corresponding to encoder value 2048.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6.
- **Return value:** `1`: Complete.

#### 6.4 `release_servo(servo_id, mode=None)`

- **Function:** Release a joint servo.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6.
  - `mode (int | None)`: Releases with damping by default. Use `1` to release without damping.
- **Return value:**
  - `1`: Released.
  - `0`: Release failed.
  - `-1`: Error.

#### 6.5 `focus_servo(servo_id)`

- **Function:** Power on a joint servo.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6.
- **Return value:**
  - `1`: Powered on.
  - `0`: Power-on failed.
  - `-1`: Error.

#### 6.6 `set_servo_data(servo_id, data_id, value, mode=None)`

- **Function:** Set the parameter at a servo data address.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6. Use `7` for the gripper.
  - `data_id (int)`: Data address.
  - `value (int)`: Parameter value, 0–4096.
  - `mode (int | None)`: `None` (default) or `0` for one byte; `1` for two bytes.
- **Return value:** `1`: Complete.

#### 6.7 `get_servo_data(servo_id, data_id, mode=None)`

- **Function:** Read the parameter at a servo data address.
- **Parameters:**
  - `servo_id (int)`: Joint ID, 1–6. Use `7` for the gripper.
  - `data_id (int)`: Data address.
  - `mode (int | None)`: `None` (default) or `0` for one byte; `1` for two bytes.
- **Return value:** `int` Parameter value, 0–4096.

#### 6.8 `joint_brake(joint_id)`

- **Function:** Stop a moving joint. The braking distance increases with the current speed.
- **Parameters:**
  - `joint_id (int)`: Joint ID, 1–6.
- **Return value:** `1`: Complete.

### 7. 9g Servo

#### 7.1 `move_round()`

- **function**：Drive the 9g steering gear clockwise for one revolution
- **Return value**：
  - `1`: complete

#### 7.2 `set_four_pieces_zero()`

- **function**：Set the zero position of the four-piece motor
- **Return value**：
  - `1`: success
  - `0`: failed

### 8. Servo state value

#### 8.1 `get_servo_speeds()`

- **function**：Get the movement speed of all joints
- **Return value**： A list unit step/s

#### 8.2 `get_servo_voltages()`

- **function**：Get joint voltages
- **Return value**： A list volts < 24 V

#### 8.3 `get_servo_status()`

- **function**：Get the movement status of all joints
- **Return value**： A list,[voltage, sensor, temperature, current, angle, overload], a value of `0` means no error, a value of `1` indicates an error

#### 8.4 `get_servo_temps()`

- **function**：Get joint temperature
- **Return value**： A list unit ℃

#### 8.5 `backup_servo_params(servo_id)`

- **Function:** Back up servo parameters. Requires firmware later than 7.4.0.
- **Parameters:**
  - `servo_id (int)`: Servo ID, 1–6. Use `254` for all servos.
- **Return value:** `1`: Complete.

#### 8.6 `restore_servo_params(servo_id)`

- **Function:** Restore backed-up servo parameters. Requires firmware later than 7.4.0.
- **Parameters:**
  - `servo_id (int)`: Servo ID, 1–6. Use `254` for all servos.
- **Return value:** `1`: Complete.

### 9. Robotic arm end IO control

#### 9.1 `set_color(r=0, g=0, b=0)`

- **Function:** Set the end light color.
- **Parameters:**
  - `r (int)`: Red component, 0–255.
  - `g (int)`: Green component, 0–255.
  - `b (int)`: Blue component, 0–255.
- **Return value:** `1`: Complete.

#### 9.2 `set_digital_output(pin_no, pin_signal)`

- **Function:** Set the output level of an Atom pin.
- **Parameters:**
  - `pin_no (int)`: Atom output pin `23` or `33`.
  - `pin_signal (int)`: `0` for low; `1` for high.
- **Return value:** `1`: Complete.

#### 9.3 `get_digital_input(pin_no)`

- **Function:** Read the input level of an Atom pin.
- **Parameters:**
  - `pin_no (int)`: Atom input pin `19` or `22`.
- **Return value:**
  - `0`: Low.
  - `1`: High.

#### 9.4 `set_pin_mode(pin_no, pin_mode)`

- **Function:** Set the mode of an Atom pin.
- **Parameters:**
  - `pin_no (int)`: Atom pin number.
  - `pin_mode (int)`: `0` for input, `1` for output, or `2` for pull-up input.
- **Return value:** `1`: Complete.

### 10. Robotic arm end gripper control

#### 10.1 `set_gripper_state(flag, speed, _type_1=None, is_torque=None)`

- **Function:** Open, close, or release the gripper at the specified speed.
- **Parameters:**
  - `flag (int)`: `0` opens, `1` closes, and `254` releases the gripper.
  - `speed (int)`: Gripper speed, 0–100.
  - `_type_1 (int | None)`: `1` adaptive (default), `2` five-finger dexterous hand, `3` parallel, `4` flexible.
  - `is_torque (int | None)`: `0` for a non-force-controlled gripper; `1` for a force-controlled gripper. Requires Atom firmware 6.5 or later.
- **Return value:** `1`: Complete.

#### 10.2 `set_gripper_value(gripper_value, speed, gripper_type=None, is_torque=None)`

- **Function:** Move the gripper to the target position at the specified speed.
- **Parameters:**
  - `gripper_value (int)`: Target position, 0–100.
  - `speed (int)`: Gripper speed, 0–100.
  - `gripper_type (int | None)`: `1` adaptive (default), `3` parallel, `4` flexible.
  - `is_torque (int | None)`: `0` for a non-force-controlled gripper; `1` for a force-controlled gripper. Requires Atom firmware 6.5 or later.
- **Return value:** `1`: Complete.

#### 10.3 `set_gripper_calibration()`

- **function**: Set the current position of the gripper to zero
- **Return value**：
  - `1`: complete

#### 10.4 `is_gripper_moving()`

- **function**: Judge whether the gripper is moving or not
- **Return value**：
  - `0`: not moving
  - `1`: is moving
  - `-1`: error data

#### 10.5 `get_gripper_value(gripper_type=1)`

- **Function:** Read the current gripper position.
- **Parameters:**
  - `gripper_type (int)`: Optional. `1` adaptive (default), `3` parallel, `4` flexible.
- **Return value:** `int` Current gripper position.

#### 10.6 `set_pwm_output(channel, frequency, pin_val)`

- **function**: PWM control
- **Parameters**:
  - `channel` : (int): IO number.
  - `frequency`: (int): clock frequency
  - `pin_val`: (int) Duty cycle 0 ~ 256; 128 means 50%
- **Return value**：
  - `1`: complete

#### 10.7 `set_HTS_gripper_torque(torque)`

- **function**: Set new adaptive gripper torque
- **Parameters**: 
  - `torque`: (int): 150 ~ 980
- **Return value**:
  - `0`: Set failed
  - `1`: Set successful

#### 10.8 `get_HTS_gripper_torque()`

- **function**: Get gripper torque
- **Return value**:  (int) 150 ~ 980

#### 10.9 `get_gripper_protect_current()`

- **function**: Get the gripper protection current
- **Return value**:  (int) 1 ~ 500

#### 10.10 `set_gripper_protect_current(current)`

- **function**: Set the gripper protection current
- **Parameters**: 
  - `current`: (int): 1 ~ 500
- **Return value**:
  - `1`: complete

#### 10.11 `init_gripper()`

- **function**: Initialize gripper
- **Return value**: 
  - `1`: complete

#### 10.12 `gripper_stop()`

>> **Note:** Atom firmware version 7.3 or higher is required.

- **Function**: Stop gripper movement
- **Return value**:
  - `1`: Completed

#### 10.13 `is_torque_gripper()`

- **Function:** Check whether the gripper is force-controlled.
- **Return value:**
  - `1`: Force-controlled gripper.
  - `0`: Non-force-controlled gripper.
  - `-1`: Unknown gripper type or firmware version read failed.

### 11. Set bottom IO input/output status

Pins `1` and `3` are available as GPIO only when using Wi-Fi or Bluetooth. Disconnect the USB Type-C cable before using these pins as GPIO. At power-on, they have no GPIO mode or default level. Leaving Wi-Fi or Bluetooth mode restores their USB Type-C serial function.

Base I2C uses `GPIO21` for SDA and `GPIO22` for SCL. The onboard TOF sensor uses these pins by default at power-on. Base I2C or GPIO operations take over the shared pins.

#### 11.1 `set_basic_output(pin_no, pin_signal)`

- **Function:** Set the level of a base pin in output mode.
- **Parameters:**
  - `pin_no (int)`: Output pin `1`, `2`, `3`, `5`, `19`, `21`, `22`, or `26`.
  - `pin_signal (int)`: `0` for low; `1` for high.
- **Return value:**
  - `list` `[pin_no, pin_signal]` on success.
  - `-1`: Write failed.

#### 11.2 `get_basic_input(pin_no)`

- **Function:** Read the level of a base pin in input mode.
- **Parameters:**
  - `pin_no (int)`: Input pin `1`, `2`, `3`, `5`, `19`, `21`, `22`, `26`, `35`, or `36`.
- **Return value:**
  - `list` `[pin_no, pin_signal]` on success. `0` is low; `1` is high.
  - `-1`: Read failed.

#### 11.3 `set_basic_io_mode(pin_no, pin_mode)`

- **Function:** Set a base pin to input or output mode.
- **Parameters:**
  - `pin_no (int)`: Base pin number. In input mode: `1`, `2`, `3`, `5`, `19`, `21`, `22`, `26`, `35`, or `36`. In output mode: `1`, `2`, `3`, `5`, `19`, `21`, `22`, or `26`.
  - `pin_mode (int)`: `0` for input; `1` for output. Pins `35` and `36` are input only.
- **Return value:**
  - `list` `[pin_no, pin_mode]` on success.
  - `-1`: Write failed.

#### 11.4 `get_basic_io_mode(pin_no)`

- **Function:** Read the input or output mode of a base pin.
- **Parameters:**
  - `pin_no (int)`: Base pin `1`, `2`, `3`, `5`, `19`, `21`, `22`, `26`, `35`, or `36`.
- **Return value:**
  - `list` `[pin_no, pin_mode]` on success. `0` is input, `1` is output, and `255` is unset.
  - `-1`: Read failed.

#### 11.5 `get_i2c_data(addr, reg, data_len)`

- **Function:** Read data from a base I2C device.
- **Parameters:**
  - `addr (int)`: 7-bit I2C device address, `0x00`–`0x7D`.
  - `reg (int)`: Register address. `0x00`–`0xFF` uses 8 bits; other valid addresses use 16 bits. `0xFFFF` omits the register address.
  - `data_len (int)`: Number of bytes to read, 1–32.
- **Return value:**
  - `list` Bytes read.
  - `1`: No response from the device.
  - `2`: Timeout.
  - `3`: Invalid parameters.
  - `-1`: Missing or invalid reply.

#### 11.6 `set_i2c_data(addr, reg, data)`

- **Function:** Write data to a base I2C device.
- **Parameters:**
  - `addr (int)`: 7-bit I2C device address, `0x00`–`0x7D`.
  - `reg (int)`: Register address. `0x00`–`0xFF` uses 8 bits; other valid addresses use 16 bits. `0xFFFF` omits the register address.
  - `data (list)`: 1–32 bytes, each in the range 0–255.
- **Return value:**
  - `1`: Complete.
  - `list` Device error: `[0, 1]` no device response; `[0, 2]` timeout; `[0, 3]` invalid parameters.
  - `-1`: Missing or invalid reply.

### 12. WLAN Setting

#### 12.1 `set_ssid_pwd(account, password)`

- **function:** Change connected wifi. (Apply to m5)
- **Parameters:**
  - `account` (`str`) new wifi account
  - `password` (`str`) new wifi password
- **Return value:**
   - `1`: complete

#### 12.2 `get_ssid_pwd()`

- **Function:** Read the Wi-Fi network name and password (M5).
- **Return value:** `tuple` Wi-Fi network name and password `(account, password)`.

#### 12.3 `set_server_port(port)`

- **Function:** Set the server port.
- **Parameters:**
  - `port (int)`: New server port, 1–32767.
- **Return value:** `1`: Complete.

### 13. TOF

#### 13.1 `get_tof_distance()`

- **Function:** Read the distance measured by the onboard TOF sensor.
- **Return value:** `int` Distance in millimeters.

### 14. Communication mode

#### 14.1 `set_transponder_mode(mode)`

- **function:** Set basic communication mode
- **Parameters:**
  - `mode` : 0 - Turn off transparent transmission，1 - Open transparent transmission
- **Return value:**
   - `1`: complete

#### 14.2 `get_transponder_mode()`

- **Function:** Read the serial transmission mode.
- **Return value:**
  - `1`: Transparent transmission enabled; checks all data.
  - `0`: Transparent transmission disabled.

### 15. Cartesian space coordinate parameter setting

#### 15.1 `set_tool_reference(coords)`

- **function:** Set tool coordinate system.
- **Parameters**：
  - `coords`: (`list`) [x, y, z, rx, ry, rz].
- **Return value:** 
  - `1`: complete

#### 15.2 `get_tool_reference()`

- **function:** Get tool coordinate system.
- **Return value:** (`list`) [x, y, z, rx, ry, rz]

#### 15.3 `set_world_reference(coords)`

- **function:** Set world coordinate system.
- **Parameters**：
  - `coords`: (`list`) [x, y, z, rx, ry, rz].
- **Return value:** 
  - `1`: complete

#### 15.4 `get_world_reference()`

- **function:** Get world coordinate system.
- **Return value:** `list` [x, y, z, rx, ry, rz].

#### 15.5 `set_reference_frame(rftype)`

- **Function:** Set the reference frame.
- **Parameters:**
  - `rftype (int)`: `0` for the base frame (default); `1` for the tool frame.
- **Return value:** `1`: Complete.

#### 15.6 `get_reference_frame()`

- **Function:** Read the reference frame.
- **Return value:**
  - `0`: Base frame.
  - `1`: Tool frame.

#### 15.7 `set_movement_type(move_type)`

- **function:** Set movement type.
- **Parameters**：
  - `move_type`: 1 - movel, 0 - moveJ.
- **Return value:**
   - `1`: complete

#### 15.8 `get_movement_type()`

- **function:** Get movement type.
- **Return value:**
  - `1` - movel
  - `0` - moveJ

#### 15.9 `set_end_type(end)`

- **function:** Set end coordinate system
- **Parameters:**
  - `end (int)`: `0` - flange, `1` - tool
- **Return value:**
   - `1`: complete

#### 15.10 `get_end_type()`

- **function:** Obtain the end coordinate system
- **Return value:**
  - `0` - flange
  - `1` - tool

### 16. GPIO

These methods control GPIO on the host running Python. The host must support `RPi.GPIO`.

#### 16.1 `gpio_init()`

- **Function:** Initialize the GPIO module in BCM mode.
- **Return value:** `None`: No return value.

#### 16.2 `gpio_output(pin, v)`

- **Function:** Set a local GPIO output level.
- **Parameters:**
  - `pin (int)`: Pin number.
  - `v (int)`: `0` for low; `1` for high.
- **Return value:** `None`: No return value.

### 17. utils (module)

This module supports some helper methods. Use the code entered at the beginning of the file to import the module:

```python
from pymycobot import utils
```

#### 17.1 `utils.get_port_list()`

- **Function**: Get a list of all current serial port numbers

- **Return value:** Serial port list (`list`)

#### 17.2 `utils.detect_port_of_basic()`

- **Function:** Find the serial port of the first detected M5 Basic.
- **Return value:**
  - `str` Serial port of the detected M5 Basic.
  - `None`: No port detected.

## MyCobot 280 Socket

> Note:
> The robotic arm that uses this class of premise has a server and has been turned on.

Use TCP/IP to control the robotic arm

### 1. Client

```python
# demo
from pymycobot import MyCobot280Socket
# Port 9000 is used by default
mc = MyCobot280Socket("192.168.10.10",9000)

res = mc.get_angles()
print(res)

mc.send_angles([0,0,0,0,0,0],20)
...
```

### 2. Server

For details, please refer to the [TCP/IP](7_TCPIP.md) section.
