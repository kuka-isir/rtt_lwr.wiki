Beginners tuto
=====

Using the lwr_project_creator utility, we can generate a (very) simple controller for our robot.

#### Create a new controller

```bash
cd ~/
lwr_create_pkg my_controller -C MyController
```

#### Build the controller

<img src="media/run_example.png" alt="">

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

<img src="media/run_example2.png" alt="">

> Now you can **delete** this controller and create your own on your catkin worskpace with a better name :+1:

#### General note on Controllers

This generated controller is "kuka-lwr-free" and as a general rule you should avoid to include kuka-lwr stuff in your code.

You should just see the robot as an ***Effort interface***,i.e, you should only listen to the current state (q,qdot) and publish torques.

**Recommended** ports are :
```
Robot input / Controller output:   - JointTorqueCommand
                                   - (JointPositionCommand)

Robot Output / Controller intput:  - JointPosition
                                   - JointVelocity
                                   - (JointTorque)
```


The complete list of LWR ports :

```bash
curl --silent https://raw.githubusercontent.com/kuka-isir/lwr_hardware/indigo-devel/lwr_fri/src/FRIComponent.cpp  | grep -oP 'addPort\( *\"\K\w+'
```

```
CartesianImpedanceCommand
CartesianWrenchCommand
CartesianPositionCommand
JointImpedanceCommand
JointPositionCommand
JointTorqueCommand          --> To Controller
toKRL                       --> KRL Tool
KRL_CMD                     --> KRL Tool
fromKRL                     --> KRL Tool
CartesianWrench
RobotState                  --> KRL Tool
FRIState                    --> KRL Tool
JointVelocity               --> To Controller
CartesianVelocity
CartesianPosition
MassMatrix
Jacobian
JointTorque                 --> To Controller
JointTorqueAct
GravityTorque
JointPosition               --> To Controller
JointPositionFRIOffset
```


The controller uses [rtt_ros_kdl_tools::ChainUtils](https://github.com/kuka-isir/rtt_ros_kdl_tools/blob/master/src/chain_utils.cpp) to create an "arm" object. This arm loads the robot_description from the ROS parameter server (you can use the provided launch file that helps you start everything), then create a few KDL chain, solvers etc to compute forward kinematics, jacobians etc.

Functions available can be found [here](https://github.com/kuka-isir/rtt_ros_kdl_tools/blob/master/include/rtt_ros_kdl_tools/chain_utils.hpp).

Inverse Kinematics in not included in ChainUtils as there's not "perfect" solution for every problem. Meanwhile a few approches exists :

* All the chainik in [KDL](https://github.com/orocos/orocos_kinematics_dynamics/tree/master/orocos_kdl/src)
* [Trac IK](https://bitbucket.org/traclabs/trac_ik.git) , same interface as KDL
* Simple Jacobian transpose method
    * Use the ChainUtils arm object to compute Jt * (K(q\*-q) + D(qdot\*-qdot))
    * Write into the kuka lwr CartesianPositionCommand port some cartesian position increments, but it is not recommended as it is kuka specific.
