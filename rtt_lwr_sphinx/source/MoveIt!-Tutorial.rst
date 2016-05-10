# How to use MoveIt! 

As the other packages, we'll use the run.launch from lwr_utils that we duplicate in the lwr_moveit_config package for custom arguments.

```
roslaunch lwr_moveit_config run.launch sim:=true
```

Then you can list available ros_control controllers :

```
rosrun controller_manager controller_manager list
```

And start controllers :

```
rosrun controller_manager controller_manager start joint_state_controller joint_trajectory_controller
```

[[media/move_it.png]]
