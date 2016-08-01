# How to use ROS on Raspberry Pi
Here, we install [ROS](http://wiki.ros.org/)(Robot Operating System) to Raspberry Pi.
> ROS (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more. ROS is licensed under an open source, BSD license.

If you are not familiar with ROS, please read the [Start guide](http://wiki.ros.org/ROS/StartGuide) and [Tutorials](http://wiki.ros.org/ROS/Tutorials) first.

# Prerequisite
## Installation
It can be installed by following [Ubuntu ARM install of ROS Indigo](http://wiki.ros.org/indigo/Installation/UbuntuARM#Getting_rosinstall)

## Setup catkin
After you installed ROS, next step is setting up catkin workspace.  
Let's make catkin workspace by following [Creating a workspace for catkin](http://wiki.ros.org/catkin/Tutorials/create_a_workspace).

# Write a simple code to send and receive messages

## Creating a catkin Package
Then, let's make a new package on catkin_ws.
[Creating a ROS Package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)
After creating a catkin_ws, move to src folder.
```bash
# You should have created this in the Creating a Workspace Tutorial
$ cd ~/catkin_ws/src
```
Now use the catkin_create_pkg script to create a new package called 'beginner_tutorials' which depends on std_msgs, roscpp, and rospy:
```bash
$ catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
```
This will create a beginner_tutorials folder which contains a package.xml and a CMakeLists.txt, which have been partially filled out with the information you gave catkin_create_pkg.

### Building a catkin workspace and sourcing the setup file
Now you need to build the packages in the catkin workspace:
```bash
$ cd ~/catkin_ws
$ catkin_make
```
To add the workspace to your ROS environment you need to source the generated setup file:
```bash
$ . ~/catkin_ws/devel/setup.bash
```
It would be convenient to add this command to your ~/.bashrc
```bash
$ echo 'source ~/catkin_ws/devel/setup.bash' >> ~/.bashrc
```

Now, you have made a new package 'beginer_tutorial'  
Please see [Creating a ROS Package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)
 for more detailed information.

## Write a Simple Publisher and Subscriber(Python)
Next step is to make a simple program that send messages and receive messages. [Writing a Simple Publisher and Subscriber (Python)](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)

### Writing the Publisher Node
"Node" is the ROS term for an executable that is connected to the ROS network. Here we'll create the publisher ("talker") node which will continually broadcast a message.

Change directory into the beginner_tutorials package
```bashrc
$ roscd beginner_tutorials
```

#### The Code
First lets create a 'scripts' folder to store our Python scripts in:
```bash
$ mkdir scripts
$ cd scripts
```
Then download the example script talker.py to your new scripts directory and make it executable:
```bash
$ wget https://raw.github.com/ros/ros_tutorials/kinetic-devel/rospy_tutorials/001_talker_listener/talker.py
$ chmod +x talker.py
```
You can view and edit the file with  `$ rosed beginner_tutorials talker.py`  or just look below.
```python
#!/usr/bin/env python
# license removed for brevity
import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('chatter', String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    while not rospy.is_shutdown():
        hello_str = "hello world %s" % rospy.get_time()
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```
See the explanation of this code [here](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)
# Communicate with other PC
See [this page](http://wiki.ros.org/ROS/Tutorials/MultipleMachines)