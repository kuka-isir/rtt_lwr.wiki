### Installation

Please follow [these installation instructions](https://github.com/kuka-isir/rtt_lwr/wiki/Installation). It will install ROS Indigo, Moveit, Gazebo7, and OROCOS

# Getting started with rtt_lwr 2.0

The main roslaunch file to deploy the components : 
```bash
roslaunch lwr_utils run.launch sim:=true ops_script:=$(rospack find lwr_utils)/scripts/utils.ops
```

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
global bool loadKRLTool(bool start_component)
global void setJointTorqueControlMode()
global void setCartesianImpedanceControlMode()
global void setJointImpedanceControlMode()
global bool connectPortsFromList(string controller_name,string robot_name,strings ports_list ,ConnPolicy cp)
global bool connectStandardPorts(string controller_name,string robot_name, ConnPolicy cp)
global bool connectLWRPorts(string controller_name,string robot_name, ConnPolicy cp)
global bool connectAllPorts(string controller_name,string robot_name, ConnPolicy cp)
global bool loadStatePublisher(bool start_component)
global bool loadConman()
global bool addComponentToStateEstimation(string component_name)
global bool addRobotToConman(string component_name)
global bool addControllerToConman(string component_name)
global bool loadFBSched()
global bool addControllerToFBSched(string component_name)
global void generateGraph()
global bool loadJointTrajectoryGeneratorKDL(bool start_component)
global bool loadROSControl(bool start_component)
global bool loadAtiFTSensor(bool start_component)
global string loadRobot(string robot_name,bool is_sim,bool start_component)
```
