## Coordinate control

It is mainly used to realize intelligent route planning to let the robot arm move from one position to another specified position. It is divided into `[x, y, z, rx, ry, rz]`, where `[x, y, z]` represents the position of the robot head in space (the coordinate system is the [rectangular coordinate system](https://zhidao.baidu.com/question/2125035227927850747.html)), and `[rx, ry, rz]` represents the posture of the robot head at this point (the coordinate system is the Euler coordinate system). The implementation of the algorithm and the representation of Euler coordinates require certain academic knowledge. We will not explain it too much here. As long as we understand the rectangular coordinate system, we can use this function well.

> **Note:** When setting coordinates, different series of robot arm joint structures are different. For the same set of coordinates, different series of robot arms will show different postures.
>
> <img src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/axis/coordinate.jpg" style="zoom: 67%;" />


### Single parameter coordinate

**send_coord(id,coord,speed)**

- **Function:** Send a single coordinate value to the robot for movement
- **Parameter description:**
  - `id`: Represents the coordinate of the robot. Represented by numbers 1-6,for example, the X axis can be filled in 1, the Y can be filled in 2, and so on

  - `coord`: Enter the coordinate value you want to reach

  - `speed`: Indicates the speed of the robot movement, the range is 1-100
- **Return value:** 1

### Multi-parameter coordinates

**get_coords()**

- **Function:** Get current coordinates and posture
- **Return value:** `list` contains a list of coordinates and postures, length is 6, in order `[x, y, z, rx, ry, rz]`

**send_coords(coords, speed, mode)**

- **Function:** Send the overall coordinates and posture, and let the robot head move from the original point to the point you specify.
- **Parameter description:**
  - `coords`: [x,y,z,rx,ry,rz] coordinate value, length is 6

  - `speed`: Indicates the speed of the robot movement, the range is 1-100
  - `mode`: ( `int`): The value is limited to 0 and 1.
    - `0`: Nonlinear movement.
    - `1`: Linear movement.
- **Return value:** 1

**set_tool_reference(coords)**

- **Function:** Set the tool coordinate system.
- **Parameter description:**
  - `coords`:
    - Six values `[x, y, z, rx, ry, rz]`. Position range: −280 to 280 mm. Orientation range: −180 to 180°.
- **Return value:** 1

**get_tool_reference()**

- **Function:** Get the tool coordinate system.
- **Return value:** Return a coordinate list with a length of 6

**get_world_reference()**

- **Function:** Get the world coordinate system.
- **Return value:** Return a coordinate list with a length of 6

**set_world_reference(coords)**

- **Function:** Set the world coordinate system.
- **Parameter description:**
  - `coords`:
    - Six values `[x, y, z, rx, ry, rz]`. Position range: −280 to 280 mm. Orientation range: −3.14 to 3.14 rad.
- **Return value:** 1

**set_reference_frame(rftype)**

- **Function:** Set the reference frame.
- **Parameter description:**
  - `rftype`: 0 - base coordinate system (default), 1 - tool coordinate system
- **Return value:** 1

**get_reference_frame()**

- **Function:** Read the reference frame.
- **Return value:** 0 - base coordinate system, 1 - tool coordinate system, -1 - communication failed

**set_end_type(end)**

- **Function:** Set the end coordinate system.
- **Parameter description:**
  - `end`: 0 - flange (default), 1 - tool
- **Return value:** 1

**get_end_type()**

- **Function:** Get the end coordinate system.
- **Return value:** 0 - flange (default), 1 - tool, -1 - communication failed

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
