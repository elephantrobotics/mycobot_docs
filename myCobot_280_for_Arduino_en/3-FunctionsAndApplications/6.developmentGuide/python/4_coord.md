## Coordinate control

It is mainly used to realize intelligent route planning to let the robot arm move from one position to another specified position. It is divided into `[x, y, z, rx, ry, rz]`, where `[x, y, z]` represents the position of the robot head in space (the coordinate system is the [rectangular coordinate system](https://zhidao.baidu.com/question/2125035227927850747.html)), and `[rx, ry, rz]` represents the posture of the robot head at this point (the coordinate system is the Euler coordinate system). The implementation of the algorithm and the representation of Euler coordinates require certain academic knowledge. We will not explain it too much here. As long as we understand the rectangular coordinate system, we can use this function well.

> **Note:** When setting coordinates, different series of robot arm joint structures are different. For the same set of coordinates, different series of robot arms will show different postures.
>
> <img src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/axis/coordinate.jpg" style="zoom: 67%;" />


### Single parameter coordinate

**send_coord(id,coord,speed)**

- **Function:** Set the target value for one coordinate axis.
- **Parameter description:**
  - `id (int)`: Axis ID, 1–6, in the order `[x, y, z, rx, ry, rz]`.
  - `coord (int | float)`: Target position in millimeters or orientation in degrees.
  - `speed (int)`: Movement speed, 1–100.
- **Return value:** `1`: Complete.

### Multi-parameter coordinates

**get_coords()**

- **Function:** Read the current position and orientation.
- **Return value:** `list` Six coordinates in the base frame: `[x, y, z, rx, ry, rz]`.

**send_coords(coords, speed, mode)**

- **Function:** Set the target position and orientation.
- **Parameter description:**
  - `coords (list)`: Six target coordinates: `[x, y, z, rx, ry, rz]`.
  - `speed (int)`: Movement speed, 1–100.
  - `mode (int | None)`: Motion mode: `0` for nonlinear motion or `1` for linear motion. Default: `None`.
- **Return value:** `1`: Complete.

**set_tool_reference(coords)**

- **Function:** Set the tool coordinate frame.
- **Parameter description:**
  - `coords (list)`: `[x, y, z, rx, ry, rz]`. Position: −280 to 280 mm; orientation: −180 to 180°.
- **Return value:** `1`: Complete.

**get_tool_reference()**

- **Function:** Read the tool coordinate frame.
- **Return value:** `list` Tool frame coordinates: `[x, y, z, rx, ry, rz]`.

**get_world_reference()**

- **Function:** Read the world coordinate frame.
- **Return value:** `list` World frame coordinates: `[x, y, z, rx, ry, rz]`.

**set_world_reference(coords)**

- **Function:** Set the world coordinate frame.
- **Parameter description:**
  - `coords (list)`: `[x, y, z, rx, ry, rz]`. Position: −280 to 280 mm; orientation: −3.14 to 3.14 rad.
- **Return value:** `1`: Complete.

**set_reference_frame(rftype)**

- **Function:** Set the reference frame.
- **Parameter description:**
  - `rftype (int)`: `0` for the base frame (default) or `1` for the tool frame.
- **Return value:** `1`: Complete.

**get_reference_frame()**

- **Function:** Read the selected reference frame.
- **Return value:**
  - `0`: Base frame.
  - `1`: Tool frame.
  - `-1`: Communication failed.

**set_end_type(end)**

- **Function:** Set the end-effector frame.
- **Parameter description:**
  - `end (int)`: `0` for the flange (default) or `1` for the tool.
- **Return value:** `1`: Complete.

**get_end_type()**

- **Function:** Read the selected end-effector frame.
- **Return value:**
  - `0`: Flange (default).
  - `1`: Tool.
  - `-1`: Communication failed.

### Example use

```python
from pymycobot.mycobot280 import MyCobot280
import time

# MyCobot280 takes the serial port and baud rate.
# Serial port examples:
#       linux： "/dev/ttyUSB0"
#       windows: "COM3"
# Baud rate:
# Arduino baud rate: 115200, or 1000000 if configured.
# Examples:
#       mycobot-Arduino:
#           linux:
#              mc = MyCobot280("/dev/ttyUSB0", 115200)
#           windows:
#              mc = MyCobot280("COM3", 115200)
#
# Create a MyCobot280 instance.
# Connect using the Windows serial port.
mc = MyCobot280("COM3", 115200) # Use 115200 unless the board is configured for 1000000.
time.sleep(2)

if mc.get_fresh_mode() != 1:
  mc.set_fresh_mode(1)

# Read the current coordinates and orientation.
coords = mc.get_coords()
print(coords)

# Move to the target coordinates and orientation along a straight line.
mc.send_coords([57.0, -107.4, 316.3, -93.81, -12.71, -163.49], 80, 1)

# Wait 1.5 seconds.
time.sleep(1.5)

# Move to the target coordinates and orientation along a straight line.
mc.send_coords([-13.7, -107.5, 223.9, 165.52, -75.41, -73.52], 80, 1)

# Wait 1.5 seconds.
time.sleep(1.5)

# Change only the end-effector X coordinate.
mc.send_coord(1, -40, 70)
```
