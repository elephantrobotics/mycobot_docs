# 坐标控制

主要用于实现智能规划路线让机械臂从一个位置到另一个指定位置。分为`[x,y,z,rx,ry,rz]`，其中`[x,y,z]`表示的是机械臂头部在空间中的位置（该坐标系为[直角坐标系](https://zhidao.baidu.com/question/2125035227927850747.html)），`[rx,ry,rz]`表示的是机械臂头部在该点的姿态（该坐标系为欧拉坐标）。算法的实现以及欧拉坐标的表示需要一定的学术知识，这里不对其过多的讲解，我们只要懂得直角坐标系就可以很好的使用这个函数了。

> **注意：** 在设置坐标时，不同系列的机械臂关节构造有所不同，同一组坐标，不同系列的机械臂会展示不同的姿态。
>
> <img src="../../../resources\3-FunctionsAndApplications\6.developmentGuide\python\axis/坐标.jpg" style="zoom: 67%;" />

## myCobot

###  单参数坐标

**send_coord(id,coord,speed)**

- **功能：** 设置单个坐标轴的目标值。
- **参数说明：**
  - `id(int)`: 坐标轴编号，1 - 6 依次对应 `[x, y, z, rx, ry, rz]`。
  - `coord(int | float)`: 目标坐标值：位置用毫米，姿态角用度。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值：** `1`- 表示完成



###  多参数坐标

**get_coords()**

- **功能：** 获取当前坐标和姿态。
- **返回值：** `list` 基坐标系下的六个坐标值 `[x, y, z, rx, ry, rz]`。


**send_coords(coords, speed, mode)**

- **功能：** 发送目标坐标和姿态。
- **参数说明：**
  - `coords(list)`: 6 个目标坐标值 `[x, y, z, rx, ry, rz]`。
  - `speed(int)`: 运动速度，范围 1 - 100。
  - `mode(int | None)`: `0` 为非线性运动，`1` 为直线运动，默认 `None`。
- **返回值：** `1`- 表示完成

**set_tool_reference(coords)**

- **功能：** 设置工具坐标系。
- **参数说明：**
  - `coords(list)`: `[x, y, z, rx, ry, rz]`，位置范围为 -280～280 mm，姿态范围为 -180～180°。
- **返回值：** `1`- 表示完成

**get_tool_reference()**

- **功能：** 获取工具坐标系。
- **返回值：** `list` 工具坐标 `[x, y, z, rx, ry, rz]`。

**get_world_reference()**

- **功能：** 获取世界坐标系。
- **返回值：** `list` 世界坐标 `[x, y, z, rx, ry, rz]`。

**set_world_reference(coords)**

- **功能：** 设置世界坐标系。
- **参数说明：**
  - `coords(list)`: `[x, y, z, rx, ry, rz]`，位置范围为 -280～280 mm，姿态范围为 -3.14～3.14 rad。
- **返回值：** `1`- 表示完成

**set_reference_frame(rftype)**

- **功能：** 设置参考坐标系。
- **参数说明：**
  - `rftype(int)`: `0` 为基坐标系（默认），`1` 为工具坐标系。
- **返回值：** `1`- 表示完成

**get_reference_frame()**

- **功能：** 获取参考坐标系。
- **返回值：**
  - `0`- 基坐标系
  - `1`- 工具坐标系
  - `-1`- 通信失败

**set_end_type(end)**

- **功能：** 设置末端坐标系。
- **参数说明：**
  - `end(int)`: `0` 为法兰（默认），`1` 为工具。
- **返回值：** `1`- 表示完成

**get_end_type()**

- **功能：** 获取末端坐标系。
- **返回值：**
  - `0`- 法兰（默认）
  - `1`- 工具
  - `-1`- 通信失败

### 案例使用

```python
from pymycobot.mycobot280 import MyCobot280
import time

# MyCobot280 类初始化需要两个参数：
#   第一个是串口字符串， 如：
#       linux： "/dev/ttyUSB0"
#       windows: "COM3"
#   第二个是波特率：
#       M5版本为： 115200
#   如:
#       mycobot-M5:
#           linux:
#              mc = MyCobot280("/dev/ttyUSB0", 115200)
#           windows:
#              mc = MyCobot280("COM3", 115200)
#
# 初始化一个MyCobot280对象
# 下面为 windows版本创建对象代码
mc = MyCobot280("COM3", 115200)

if mc.get_fresh_mode() != 1:
  mc.set_fresh_mode(1)
  
# 获取当前头部的坐标以及姿态
coords = mc.get_coords()
print(coords)

# # 智能规划路线，让头部以线性的方式到达[57.0, -107.4, 316.3]这个坐标，以及保持[-93.81, -12.71, -163.49]这个姿态，速度为80mm/s
mc.send_coords([57.0, -107.4, 316.3, -93.81, -12.71, -163.49], 80, 1)

# 设置等待时间1.5秒
time.sleep(1.5)

# 智能规划路线，让头部以线性的方式到达[-13.7, -107.5, 223.9]这个坐标，以及保持[165.52, -75.41, -73.52]这个姿态，速度为80mm/s
mc.send_coords([-13.7, -107.5, 223.9, 165.52, -75.41, -73.52], 80, 1)

# 设置等待时间1.5秒
time.sleep(1.5)

# 仅改变头部的x坐标，设置头部的x坐标为-40。让其智能规划路线让头部移动到改变后的位置，，速度为70mm/s
mc.send_coord(1, -40, 70)
```

