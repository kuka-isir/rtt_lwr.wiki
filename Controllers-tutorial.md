## Beginners tuto

Using the lwr_project_creator utility, we can generate a (very) simple controller for our robot.

#### Create a new controller

```bash
cd ~/
lwr_create_pkg my_controller -C MyController
```

#### Build the controller

```bash
cd ~/my_controller
mkdir build ; cd build ; cmake ..
make

# add the controller to the ros package path
source devel/setup.bash
```
Launch it : 

```bash
roslaunch my_controller run.launch sim:=true
```
> Now you can **delete** this controller and create your own on your catkin worskpace with a better name :+1: 

#### 
This controller is "kuka-lwr-free" and as a general rule you should avoid to include kuka-lwr stuff in your code.

The controller uses rtt_ros_kdl_tools::ChainUtils to create an "arm" object. This arm loads the robot_description from the ROS parameter server (you can use the provided launch file that helps you start everything), then create a few KDL chain, solvers etc to compute forward kinematics, jacobians etc.

Functions available can be found [here](https://github.com/kuka-isir/rtt_ros_kdl_tools/blob/master/include/rtt_ros_kdl_tools/chain_utils.hpp)

Inverse Kinematics in not included in ChainUtils as there's not "perfect" solution for every problem. Meanwhile a few approches exists : 

* All the chainik in [KDL](https://github.com/orocos/orocos_kinematics_dynamics/tree/master/orocos_kdl/src)
* [Trac IK](https://bitbucket.org/traclabs/trac_ik.git) , same interface as KDL
* Simple Jacobian transpose method
    * Use the ChainUtils arm object to compute Jt * (K(q\*-q) + D(qdot\*-qdot))
    * Write into the kuka lwr CartesianPositionCommand port some cartesian position increments, but it is not recommended as it is kuka specific.
