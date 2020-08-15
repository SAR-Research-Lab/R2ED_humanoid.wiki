**Be sure you have completed the simulation installation steps**
# To run the simulation using MoveIt!:

`$ roslaunch grasping_sim one_arm_joint_control.launch`

Control the robot using MoveIt through rviz. This will generate collision-free paths for the arm from its current state to a goal state of the end effector, you will not have control over each individual joint.

There is also an example python script called moveit_test.py in simulation/grasping_sim/src that shows how moveit can be controlled programmatically. 

# To run the simulation WITHOUT MoveIt!:

`roslaunch grasping_sim arm_control.launch`

This will launch gazebo and the joint group position controller which will allow you to control the joint states individually by publishing a message to this topic: /arm/joint_group_position_controller/command

To test this out on the command line execute this command:
`rostopic pub /arm/joint_group_position_controller/command std_msgs/Float64MultiArray '{data: [1,1,1,1,1,1]}' --once`

This will set all the joints to 1 radian