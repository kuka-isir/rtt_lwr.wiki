### Installation

Please follow [these installation instructions](https://github.com/kuka-isir/rtt_lwr/wiki/Installation). It will install ROS Indigo, Moveit, Gazebo7, and OROCOS

# Getting started with rtt_lwr 2.0

In lwr_utils, you'll find the main roslaunch to deploy the components : 
```bash
roslaunch lwr_utils run.launch sim:=true ops_script:=$(rospack find lwr_utils)/scripts/utils.ops
```

> Note : The ops script arguments is just here the utilities script utils.ops, but later it'll be your own !

Available global functions : 
```bash
curl --silent https://raw.githubusercontent.com/kuka-isir/rtt_lwr/rtt_lwr-2.0/lwr_utils/scripts/utils.ops | grep  global
```

```
global string getRobotName()
global string getRobotNs()
global string getTfPrefix()
global bool isSim()
global bool importRequiredPackages()
global bool setRobotInitialJointConfiguration(double q0,double q1,double q2,double q3,double q4,double q5,double q6)
global string loadKRLTool(bool start_component)
global void setJointTorqueControlMode()
global void setCartesianImpedanceControlMode()
global void setJointImpedanceControlMode()
global bool connectPortsFromList(string controller_name,string robot_name,strings ports_list ,ConnPolicy cp)
global bool connectStandardPorts(string controller_name,string robot_name, ConnPolicy cp)
global bool connectLWRPorts(string controller_name,string robot_name, ConnPolicy cp)
global bool connectAllPorts(string controller_name,string robot_name, ConnPolicy cp)
global string loadStatePublisher(bool start_component)
global string loadConman()
global bool addComponentToStateEstimation(string component_name)
global bool addRobotToConman(string component_name)
global bool addControllerToConman(string component_name)
global string loadFBSched()
global bool addControllerToFBSched(string component_name)
global void generateGraph()
global string loadJointTrajectoryGeneratorKDL(bool start_component)
global string loadROSControl(bool start_component)
global string getAtiFTSensorDataPort()
global bool connectToAtiFTSensorPort(string comp_name,string port_name,ConnPolicy cp)
global string loadAtiFTSensor(bool start_component)
global string loadRobot(string robot_name,bool is_sim,bool start_component)
```

### Writing your own deployment script (ops file)

A typical sequence for deploying components would be : 
```ruby
# Load rospack to find packages in the ros workspace
import("rtt_rospack")
# Load the utility script into the deployer
runScript(ros.find("lwr_utils")+"/scripts/utils.ops")
# Load the robot
loadRobot(getRobotName(),isSim(),true)
# Load the state publisher for rviz visualization
loadStatePublisher(true)

# Then you can load your component, connect it etc.
```

