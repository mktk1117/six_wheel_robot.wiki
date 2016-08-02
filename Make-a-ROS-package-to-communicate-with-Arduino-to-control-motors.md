## Arduino Code

Arduino has to receive messages from raspberry pi and decode it.
Move to the directory where you want to work with Arduino.
Then, download the code.
```bash
$ cd /path/to/your/workplace
$ wget https://raw.githubusercontent.com/mktk1117/six_wheel_robot/master/Arduino/motor_driver/motor_driver.ino
```
or you can copy and paste from [here](https://github.com/mktk1117/six_wheel_robot/blob/master/Arduino/motor_driver/motor_driver.ino).

Then, write this code to the Arduino.

## ROS Code

Then, Raspberry Pi should receive the control command from `/cmd_vel` and translate it to the rotation of each motor and send it to Arduino.
If you are not familiar with `cmd_vel` please see [Understanding ROS Topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

Please move to `catkin_ws/src` and download and make the code.
```bash
pi@raspberry$ cd ~/catkin_ws/src
pi@raspberry$ svn export https://github.com/mktk1117/six_wheel_robot/trunk/ROS/motor_driver
pi@raspberry$ cd ~/catkin_ws
pi@raspberry$ catkin_make
```
The python script would be like this
```python
#!/usr/bin/env python
# license removed for brevity
import rospy
from std_msgs.msg import String
from geometry_msgs.msg import Twist
import serial


class driver:
    def __init__(self):
        # init ros
        rospy.init_node('car_driver', anonymous=True)
        rospy.Subscriber('/cmd_vel', Twist, self.get_cmd_vel)
        self.ser = serial.Serial('/dev/ttyUSB0', 115200)
        self.get_arduino_message()

    # get cmd_vel message, and get linear velocity and angular velocity
    def get_cmd_vel(self, data):
        x = data.linear.x
        angular = data.angular.z
        self.send_cmd_to_arduino(x, angular)

    # translate x, and angular velocity to PWM signal of each wheels, and send to arduino
    def send_cmd_to_arduino(self, x, angular):
        # calculate right and left wheels' signal
        right = int((x + angular) * 50)
        left = int((x - angular) * 50)
        # format for arduino
        message = "{},{},{},{},{},{}*".format(right, left, right, left, right, left)
        print message
        # send by serial 
        self.ser.write(message)

    # receive serial text from arduino and publish it to '/arduino' message
    def get_arduino_message(self):
        pub = rospy.Publisher('arduino', String, queue_size=10)
        r = rospy.Rate(10)
        while not rospy.is_shutdown():
            message = self.ser.readline()
            pub.publish(message)
            r.sleep()

if __name__ == '__main__':
    try:
        d = driver()
    except rospy.ROSInterruptException: 
        pass
```

This script receives messages from `cmd_vel` and translates them to the rotation signal of each motor.
Then, it sends to Arduino. At the same time, it receives the messages from Arduino and publishes to `/arduino`.

# Run the program