## IO控制
IO即数据的输入与输出，在我们的机械臂的Basic和Atom上有多个pin脚，通过以下函数接口可以对其设置其输入输出模式。

* **myCobot：**

<img src="../../../resources\3-FunctionsAndApplications\6.developmentGuide\python\io/mycobotIO.jpg" style="zoom: 67%;" />


### Basic IO

**get_basic_input(pin_no)**

- **功能:** 读取底部引脚的输入电平，引脚须处于输入模式。
- **参数**：
  - `pin_no(int)`: 底部输入引脚编号。
- **返回值:**
  - `list` `[pin_no, pin_signal]`，`0` 为低电平，`1` 为高电平。
  - `-1`- 读取失败

**set_basic_output(pin_no, pin_signal)**

- **功能:** 设置底部引脚的输出电平，引脚须处于输出模式。
- **参数**：
  - `pin_no(int)`: 底部输出引脚编号。
  - `pin_signal(int)`: `0` 为低电平，`1` 为高电平。
- **返回值:**
  - `list` `[pin_no, pin_signal]`。
  - `-1`- 设置失败

**get_tof_distance()**

- **功能:** 读取板载 TOF 传感器检测到的距离。
- **返回值:** `int` 检测距离，单位为毫米。



### Atom IO

**set_pin_mode(pin_no, pin_mode)**

- **功能:** 设置末端引脚的输入或输出模式。
- **参数**：
  - `pin_no(int)`: 末端引脚编号。
  - `pin_mode(int)`: `0` 为输入，`1` 为输出，`2` 为上拉输入。
- **返回值:** `1`- 表示完成

**set_digital_output(pin_no, pin_signal)**

- **功能:** 设置末端引脚的输出电平。
- **参数**：
  - `pin_no(int)`: 末端输出引脚 `23` 或 `33`。
  - `pin_signal(int)`: `0` 为低电平，`1` 为高电平。
- **返回值:** `1`- 表示完成

**get_digital_input(pin_no)**

- **功能:** 读取末端引脚的输入电平。
- **参数**：
  - `pin_no(int)`: 末端输入引脚 `19` 或 `22`。
- **返回值:**
  - `0`- 低电平
  - `1`- 高电平

### 案例使用

* **MyCobot 280-M5版本：**

```python
from pymycobot.mycobot280 import MyCobot280
import time
#输入以上代码导入工程所需要的包

# MyCobot 类初始化需要两个参数：
#   第一个是串口字符串， 如：
#       linux： "/dev/ttyUSB0"
#       windows: "COM3"
#   第二个是波特率：
#       M5版本为： 115200
#
#   如:
#       mycobot-M5:
#           linux:
#              mc = MyCobot280("/dev/ttyUSB0", 115200)
#           windows:
#              mc = MyCobot280("COM3", 115200)

# 初始化一个MyCobot280对象
# 下面为 windows版本创建对象代码
mc = MyCobot280("COM3", 115200)
    
for count in range(5):
# 设置一个循环
    mc.set_basic_output(2,0)
    # 让basic2号位进入工作状态
    mc.set_basic_output(5,0)
    # 让basic5号位进入工作状态
    time.sleep(2)
    #等待两秒
    mc.set_basic_output(2,1)
    #让basic 2号位停止工作
    mc.set_basic_output(5,1)
    #让basic 2号位停止工作
```
