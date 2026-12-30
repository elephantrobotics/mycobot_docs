# Demonstration code 

The following are various use cases and operation result videos. You can copy the code for use or modification (the robot arm model used in the following cases is MyCobot280 280. The parameters of different series of robot arms are different. Please pay attention to the modification).

**Note:** The corresponding baud rates of various devices are different. Please refer to the information to understand their baud rates when using them. The serial port number can be viewed through [Calculator Device Manager](https://docs.elephantrobotics.com/docs/gitbook/4-BasicApplication/4.1-myStudio/4.1.1-myStudio_download_driverinstalled.html#4113-%E5%A6%82%E4%BD%95%E5%8C%BA%E5%88%86cp210x%E5%92%8Ccp34x%E8%8A%AF%E7%89%87) or the serial port assistant.

## 1 Control RGB light board

```python
from pymycobot.mycobot280 import MyCobot280

import time
# Import the required packages.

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

# Create a MyCobot280 instance.
# Connect using the Windows serial port.
mc = MyCobot280("COM3", 115200) # Use 115200 unless the board is configured for 1000000.
time.sleep(2)

i = 7
# Repeat seven times.
while i > 0:
    mc.set_color(0,0,255)  # Turn on the blue LED.
    time.sleep(2)  # Wait two seconds.
    mc.set_color(255,0,0)  # Turn on the red LED.
    time.sleep(2)  # Wait two seconds.
    mc.set_color(0,255,0)  # Turn on the green LED.
    time.sleep(2)  # Wait two seconds.
    i -= 1
```

<video id="my-video-1" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.1python控制RGB灯板01.mp4" type="video/mp4">
</video>

## 2 Control the machine to return to the origin

```python
import time
from pymycobot.mycobot280 import MyCobot280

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
#
# Create a MyCobot280 instance.
# Connect to the Arduino version.
mc = MyCobot280("COM3", 115200) # Use 115200 unless the board is configured for 1000000.
time.sleep(2)

# Check that all six joint angles can be read.
angles = mc.get_angles()
if not isinstance(angles, list) or len(angles) != 6:
    raise RuntimeError("Cannot read joint angles. Check the robot connection.")

# Align the joint marks before calibration.
# Use the marks on your robot to align the joints.
mc.send_angles([0, 0, 0, 0, 0, 0], 30)

# At the calibration pose, all joint angles are 0 and all encoder values are 2048.
#for i in range(1, 7):
    #mc.set_servo_calibration(i)
```

<video id="my-video-2" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.2python控制机械回原点01.mp4" type="video/mp4">
</video>

## 3 Single joint movement

```python
from pymycobot import MyCobot280

import time

# MyCobot280 takes the serial port and baud rate.
# Serial port examples:
#    linux： "/dev/ttyUSB0"
#    windows: "COM3"
# Baud rate:
# Arduino baud rate: 115200, or 1000000 if configured.

#  Example:
#    mycobot-Arduino:
#      linux:
#        mc = MyCobot280("/dev/ttyUSB0", 115200)
#      windows:
#        mc = MyCobot280("COM3", 115200)

# Create a MyCobot280 instance.

# Connect to the Arduino version.
mc=MyCobot280('COM3',115200)
time.sleep(2)

# Move the arm to the zero position.
mc.send_angles([0, 0, 0, 0, 0, 0], 40)
time.sleep(3)

# Move joint 3 to 70 degrees.
mc.send_angle(3,70,40)
time.sleep(3)

# Move joint 4 to -70 degrees.
mc.send_angle(4,-70,40)
time.sleep(3)

# Move joint 1 to 90 degrees.
mc.send_angle(1,90,40)
time.sleep(3)

# Move joint 5 to -90 degrees.
mc.send_angle(5,-90,40)
time.sleep(3)

# Move joint 5 to 90 degrees.
mc.send_angle(5,90,40)
time.sleep(3)
```

<video id="my-video-3" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.3控制单关节运动01.mp4" type="video/mp4">
</video>



## 4 Multi-joint exercise

```python
import time
from pymycobot import MyCobot280
# MyCobot280 takes the serial port and baud rate.
# Serial port examples:
#       linux： "/dev/ttyUSB0"
#       windows: "COM3"
# Baud rate:
# Arduino baud rate: 115200, or 1000000 if configured.
#
#   Example:
#       mycobot-Arduino:
#           linux:
#              mc = MyCobot280("/dev/ttyUSB0", 115200)
#           windows:
#              mc = MyCobot280("COM3", 115200)

# Create a MyCobot280 instance.
# Connect to the Arduino version.
mc=MyCobot280('COM3',115200) # Use 115200 unless the board is configured for 1000000.
time.sleep(2)
# Move the arm to the zero position.
mc.send_angles([0,0,0,0,0,0],50)
time.sleep(2.5)
# Move multiple joints to different angles.
mc.send_angles([90,45,-90,90,-90,90],50)
time.sleep(2.5)
# Move the arm to the zero position.

mc.send_angles([0,0,0,0,0,0],50)
time.sleep(2.5)
# Move multiple joints to different angles.
mc.send_angles([-90,-45,90,-90,90,-90],50)
time.sleep(2.5)

```

<video id="my-video-4" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.4控制多个关节01.mp4" type="video/mp4">
</video>

##  5 Control the robot arm to swing left and right

```python
from pymycobot.mycobot280 import MyCobot280
import time
# Create a MyCobot280 instance.
# Connect to the Arduino version.
mc = MyCobot280("COM3", 115200) # Use 115200 unless the board is configured for 1000000.
time.sleep(2)
# Read the current coordinates and orientation.
angle_datas = mc.get_angles()
print(angle_datas)

# Send the target coordinates as a list.
mc.send_angles([0, 0, 0, 0, 0, 0], 50)
print(mc.is_paused())
# Wait for the movement to finish.
# while not mc.is_paused():
time.sleep(2.5)

# Move joint 1 to 90 degrees.
mc.send_angle(1, 90, 50)

# Wait for the movement to finish.
time.sleep(2)

# Repeat the movement.
num = 5

# Move the arm from side to side.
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

<video id="my-video-5" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.5python控制机械臂左右摆动01.mp4" type="video/mp4">
</video>

## 6 Controlling the robotic arm to dances

```python
from pymycobot.mycobot280 import MyCobot280
import time

if __name__ == '__main__':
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
    mc = MyCobot280("COM3", 115200) # Use 115200 unless the board is configured for 1000000.
    time.sleep(2)
    # Record the start time.
    start = time.time()
    # Move to the target position.
    mc.send_angles([-1.49, 115, -150, 30, -33.42, 137.9], 80)
    # Check whether the arm reached the target.
    while True:
        status = mc.is_in_position([-1.49, 115, -150, 30, -33.42, 137.9], 0)
        if status == 1:
            break
        if status == -1:
            raise RuntimeError("Cannot read the robot position status.")
        # Resume movement.
        mc.resume()
        # Allow movement for 0.5 seconds.
        time.sleep(0.5)
        # Pause movement.
        mc.pause()
        # Check for a movement timeout.
        if time.time() - start > 3:
            raise TimeoutError("The robot did not reach the target position in time.")
    # Record the start time.
    start = time.time()
    # Repeat the motion for 30 seconds.
    while time.time() - start < 30:
        # Move to the next position.
        mc.send_angles([-1.49, 115, -150, 30, -33.42, 137.9], 80)
        # Set the end light color.
        mc.set_color(0, 0, 50)
        time.sleep(0.7)
        # Move to the next position.
        mc.send_angles([-1.49, 55, -150, 80, 33.42, 137.9], 80)
        # Set the end light color.
        mc.set_color(0, 50, 0)
        time.sleep(0.7)
```

<video id="my-video-6" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.6控制机械臂跳舞01.mp4" type="video/mp4">
</video>

## 7 Gripper control

```python
from pymycobot.mycobot280 import MyCobot280
import time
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
    # mc.set_encoders([2048, 2900, 2048, 2048, 2048, 2048], 20)
    # mc.set_encoders([2048, 3000,3000, 3000, 2048, 2048], 50)
    time.sleep(3)
    # Read the encoder value of joint 1.
    print(mc.get_encoder(1))

    # Move the gripper to position 100 at speed 70.
    mc.set_gripper_value(100, 70)
    time.sleep(3)
    # Move the gripper to position 0 at speed 70.
    mc.set_gripper_value(0, 70)
    time.sleep(3)

    num=5
    while num>0:
        # Open the gripper at speed 70.
        mc.set_gripper_state(0, 70)
        time.sleep(3)
        # Close the gripper at speed 70.
        mc.set_gripper_state(1, 70)
        time.sleep(3)
        num-=1

    # Read the gripper position.
    print("")
    print(mc.get_gripper_value())
    # mc.release_all_servos()

if __name__ == "__main__":
    # MyCobot280 takes the serial port and baud rate.
    # Serial port examples:
    #       linux： "/dev/ttyUSB0"
    #       windows: "COM3"
    # Baud rate:
    # Arduino baud rate: 115200, or 1000000 if configured.
    #
    #   Example:
    #       mycobot-Arduino:
    #           linux:
    #              mc = MyCobot280("/dev/ttyUSB0", 115200)
    #           windows:
    #              mc = MyCobot280("COM3", 115200)

    # Create a MyCobot280 instance.
    # Connect to the Arduino version.
    mc = MyCobot280('COM3', 115200) # Use 115200 unless the board is configured for 1000000.
    time.sleep(2)
    # Move the arm to the zero position.
    mc.set_encoders([2048, 2048, 2048, 2048, 2048, 2048], 20)
    time.sleep(3)
    gripper_test(mc)

```

<video id="my-video-7" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.7夹爪的安装与使用01.mp4" type="video/mp4">
</video>

## 8 Suction pump control

280-Arduino

```python
from pymycobot.mycobot280 import MyCobot280
import time

# MyCobot280 takes the serial port and baud rate.
# Serial port examples:
#       linux： "/dev/ttyUSB0"
#       windows: "COM3"
# Baud rate:
# Arduino baud rate: 115200, or 1000000 if configured.
#
#   Example:
#       mycobot-Arduino:
#           linux:
#              mc = MyCobot280("/dev/ttyUSB0", 115200)
#           windows:
#              mc = MyCobot280("COM3", 115200)

# Create a MyCobot280 instance.
# Connect to the Arduino version.
mc =MyCobot280('COM3', 115200) # Use 115200 unless the board is configured for 1000000.
time.sleep(2)
# Set the target position.
angles = [
            [92.9, -10.1, -60, 5.8, -2.02, -37.7],
            [92.9, -53.7, -83.05, 50.09, -0.43, -38.75],
            [92.9, -10.1, -87.27, 5.8, -2.02, -37.7]
        ]


# Turn on the suction pump.
def pump_on():
    # Open the solenoid valve.
    mc.set_digital_output(33, 0)
    time.sleep(0.05)

# Turn off the suction pump.
def pump_off():
    # Close the solenoid valve.
    mc.set_digital_output(33, 1)
    time.sleep(0.05)
    # Open the vent valve.
    mc.set_digital_output(23, 0)
    time.sleep(1)
    mc.set_digital_output(23, 1)
    time.sleep(0.05)

# Move the arm to the zero position.
mc.send_angles([0, 0, 0, 0, 0, 0], 30)
time.sleep(3)

# Turn on the suction pump.
pump_on()
mc.send_angles(angles[2], 30)
time.sleep(2)

# Pick up the small block.
mc.send_angles(angles[1], 30)
time.sleep(2)
mc.send_angles(angles[0], 30)
time.sleep(2)
mc.send_angles(angles[1], 30)
time.sleep(2)

# Turn off the suction pump.
pump_off()
mc.send_angles(angles[0], 40)
time.sleep(1.5)

```

<video id="my-video-8" controls preload="metadata" width="100%">
  <source src="../../../resource/3-FunctionsAndApplications/6.developmentGuide/python/example/2.8吸泵的安装与使用01.mp4" type="video/mp4">
</video>
