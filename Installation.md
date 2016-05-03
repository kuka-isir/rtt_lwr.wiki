### Requirements

* Ubuntu 14.04
* [ROS Indigo - Desktop (**not desktop-full**)](http://wiki.ros.org/indigo/Installation/Ubuntu)
* OROCOS 2.8 ```(from the ros debian repos if not on xenomai)```
* Gazebo 7 ```(you can work with older version, but please prefer the latest)```

> Note : If you are working on Xenomai, you need to compile the OROCOS toolchain from source to build the ```deployer-xenomai``` executable.

#### Install ROS Indigo

From http://wiki.ros.org/indigo/Installation/Ubuntu.

```bash
sudo sh -c "echo 'deb http://packages.ros.org/ros/ubuntu $(lsb_release -cs) main' > /etc/apt/sources.list.d/ros-latest.list"
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y python-rosdep python-catkin-tools ros-indigo-catkin python-wstool python-vcstool
# ROS Desktop
sudo apt-get install -y ros-indigo-desktop
# MoveIt! (Optional)
sudo apt-get install -y ros-indigo-moveit-full

# Load The environment
source /opt/ros/indigo/setup.bash
sudo rosdep init
rosdep update 
```

#### Install OROCOS 2.8
> Note : version 2.9 was released recently (April 2016) , but no tests have been done yet. It is soon-to-be-supported.


```bash
sudo apt-get install ros-indigo-orocos-toolchain ros-indigo-rtt-*
```

#### Gazebo 7

From http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install.

> Note : If you already have gazebo 2.2 installed, please remove it : ```sudo apt-get remove gazebo libgazebo-dev ros-indigo-gazebo-*```

```bash
# Gazebo 7
curl -ssL http://get.gazebosim.org | sh
# The ros packages
sudo apt-get install ros-indigo-gazebo7-*
```

#### Install ROS Control

Just an extra feature for the whole rtt_lwr package.

```bash
sudo apt-get install ros-indigo-ros-control* ros-indigo-control*
```

### Build rtt_lwr

First create a workspace for all the packages :  

```bash
mkdir -p ~/lwr_ws/src/
```

Then you can initialize it :

```bash
cd ~/lwr_ws/
catkin init
```

> Note : We'll use the nice [catkin tools](http://catkin-tools.readthedocs.org/en/latest/) instead of catkin_make, but of course you can use catkin_make if you want to.


Now we can download all the packages :
```bash
cd ~/lwr_ws/src
# We use wstool to download everything
wstool init
# Get rtt_lwr base
curl https://raw.githubusercontent.com/kuka-isir/rtt_lwr/rtt_lwr-2.0/lwr_utils/config/rtt_lwr.rosinstall | wstool merge -
# Get the extra packages
curl https://raw.githubusercontent.com/kuka-isir/rtt_lwr/rtt_lwr-2.0/lwr_utils/config/rtt_lwr_extras.rosinstall | wstool merge -

# Download
wstool update -j$(nproc)

# Create some extra ros messages (optional, only for ros control)
source /opt/ros/indigo/setup.bash

rosrun rtt_roscomm create_rtt_msgs control_msgs
rosrun rtt_roscomm create_rtt_msgs controller_manager_msgs
```

Get the kuka friComm.h file (description of the data passing on the ethernet port) :
```bash
curl https://raw.githubusercontent.com/IDSCETHZurich/re_trajectory-generator/master/kuka_IK/include/friComm.h >> ~/lwr_ws/src/rtt_lwr/lwr_hardware/kuka_lwr_fri/include/kuka_lwr_fri/friComm.h
```

Let's build the entire workspace :
```bash
# Loading ROS
source /opt/ros/indigo/setup.bash
cd ~/lwr_ws
# Building the packages (takes ~10min)
catkin build
```

Once it's done, load the workspace :
```bash
source ~/lwr_ws/devel/setup.bash
```
> Tip : Put it in you bashrc : ```echo `source ~/lwr_ws/devel/setup.bash` >> ~/.bashrc```

Now we can test the installation.
