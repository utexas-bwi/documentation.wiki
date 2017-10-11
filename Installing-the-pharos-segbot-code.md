This tutorial assumes successful completion of the tutorial [Installing our code-base on a machine](./Installing-our-code-base-on-a-machine), and will allow you to download and build the segbot code, as well as teleoperate the robot. To operate the segbot as well as perform autonomous navigation, follow the tutorial [Setting up the Segbot](./Setting-up-the-Segbot).

Installing the Segbot code
--------------------------

Change directories into an appropriate workspace. In this tutorial, we'll use our default `~/ros` workspace.

`cd ~/ros`

Install Git if not currently installed on the machine

`sudo apt-get install git`

Obtain the utexas fork of the Segway RMP ROS driver by using the appropriate rosinstall file. **Restart the terminal after performing these steps.**

`rosws merge `[`http://utexas-ros-pkg.googlecode.com/svn/trunk/rosinstall/segway_rmp.rosinstall`](http://utexas-ros-pkg.googlecode.com/svn/trunk/rosinstall/segway_rmp.rosinstall)
`rosws update segway-rmp-ros-pkg`

Install a few missing ROS dependencies on the robot that may not be available

`sudo apt-get install ros-fuerte-joystick-drivers ros-fuerte-openni-kinect ros-fuerte-turtlebot ros-fuerte-brown-remotelab`

Check and install any missing system dependencies

`rosdep install segway_rmp`

Building the Segbot code
------------------------

`rosmake segway_rmp`

### Troubleshooting: segway_rmp package not found

If the `segway_rmp` package is not found, try resetting your terminal by logging off and back on. You can verify whether the package is detected by executing:

` roscd segway_rmp`

Teleoperating the robot
-----------------------

Run the following commands over SSH. For convenience, we recommend SSHing into the robot once and then creating three terminals using [GNU Screen](http://www.gnu.org/software/screen/).

On the first screen, run `roscore`:

`roscore`

On the second screen, run the `segway_rmp` driver via a launch script:

`roslaunch segbot_run segway.launch`

On the third screen, run the `teleop_twist_keyboard` node. Use this node to control the robot. If the robot does not move, then try rebooting the segway and restarting the segway driver:

`rosrun teleop_twist_keyboard teleop_twist_keyboard.py`
