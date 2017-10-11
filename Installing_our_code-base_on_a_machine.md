 Minimum requirements: *ROS Hydro*, *Ubuntu 12.04 LTS*, *Gazebo 1.9*. You'll also need to ensure that your graphics card supports Gazebo and OpenGL. **Be careful while running these instructions on a machine on which you need/intend to use a different version of ROS or Gazebo**.

### System Setup

You need to install ROS and Gazebo on the system side for the machine. The following instructions will need superuser privileges. These instructions have been adapted from the [ROS Installation Guide](http://www.ros.org/wiki/hydro/Installation/Ubuntu) and the [Gazebo Installation Guide](http://gazebosim.org/wiki/1.9/install). You do not need to run these instructions on a lab machine. We are in the middle of releasing system packages, and when that happens these instructions will be greatly simplified.

#### ROS Installation

Ubuntu 14.04 Install:

`Download from: `[`http://releases.ubuntu.com/14.04/ubuntu-14.04.4-desktop-amd64.iso.torrent`](http://releases.ubuntu.com/14.04/ubuntu-14.04.4-desktop-amd64.iso.torrent)
`               `[`http://www.ubuntu.com/download/alternative-downloads`](http://www.ubuntu.com/download/alternative-downloads)
`**Note: lab experience has shown that ROS Indigo is only easily installed and run from Ubuntu 14.04. Using 14.04+ will most likely require building ROS Indigo from source and may cause other dependency issues and is not advised.`
`**Note: Do `**`NOT`**` check 'download updates during install' as this will automatically upgrade 14.04`
`**Note: RViz is most reliably run from an NVidia GPU.`
`After Ubuntu has booted to a usable desktop the NVidia GPU drivers should be installed:`
`  1) Install BumbleBee ( `[`https://wiki.debian.org/Bumblebee#Installation`](https://wiki.debian.org/Bumblebee#Installation)` )`
`    1a)Run from terminal: `“`sudo`` ``apt-get`` ``install`` ``bumblebee-nvidia`` ``primus`”

Setup the ROS repository:

`sudo sh -c 'echo `“`deb`` `[`http://packages.ros.org/ros/ubuntu`](http://packages.ros.org/ros/ubuntu)` ``$(lsb_release`` ``-sc)`` ``main`”` > /etc/apt/sources.list.d/ros-latest.list'`
`sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116`
`sudo apt-get update`

Now install all the necessary packages:

`sudo apt-get install git ros-indigo-desktop-full python-rosinstall ros-indigo-roslint ros-indigo-cmake-modules gringo flex ros-indigo-sound-play ros-indigo-control-toolbox ros-indigo-eband-local-planner ros-indigo-map-server ros-indigo-move-base-msgs ros-indigo-smart-battery-msgs ros-indigo-moveit-* ros-indigo-segway-rmp ros-indigo-gazebo-*`
`sudo rosdep init`
`rosdep update     `

**It is OK to see the error below while running rosdep init, it means that rosdep has already been initialized; run rosdep update instead.**

`ERROR: default sources list file already exists:`
`        /etc/ros/rosdep/sources.list.d/20-default.list`
`Please delete if you wish to re-initialize`

When setting up an actual robot, define some custom device names:

`$ source /opt/ros/indigo/setup.bash`
`$ sudo rosrun segbot_bringup udev_install`

Then, reboot the machine.

##### Testing Gazebo

The ROS installation should pull in the latest version of Gazebo as well. Test the gazebo installation:

`source /usr/share/gazebo/setup.sh`
`gazebo`

If gazebo does not work because of Nvidia Optimus issues, you should install [bumblebee](http://bumblebee-project.org/) and try gazebo through optirun.

##### Testing ROS

If you would like to test ROS, proceed to: [Set up your user account](./Set_up_your_user_account)

### Dependency Error Resolution

When running code, CMake might through dependency errors. If this happens, what you generally have to do is simply install the dependency. Suppose you're missing a package called **<package>**. To install it, you would run:

`sudo apt-get install ros-indigo-`**<package>**

If the package name has any underscores, replace those with hyphens. i.e. **package_name** would be installed by running:

`sudo apt-get install `**`ros-indigo-package-name`**

Not all packages can be installed this way. As a general rule, if a package can be located in the ROS wiki (http://wiki.ros.org/) then it can be installed using this method.
