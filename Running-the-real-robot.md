So far we have been able to connect to the robot arm using ros_canopen and control it via Moveit. The following steps enable that functionality:

1. Setup your can device
    - After USB - CAN device is plugged into the computer make sure you have can0 in /dev
    - Execute these commands to setup can0
```
$ sudo ip link set dev can0 down
$ sudo ip link set can0 type can bitrate 500000
$ sudo ip link set dev can0 up
$ sudo ifconfig can0 txqueuelen 20
```
2. Run the ros drivers
```
cd ~/catkin_ws
source devel/setup.bash
roslaunch schunk_lwa4d_svh robot.launch
```
The last command should persist in your terminal. If it has an error, you have issues with your installation

To start the connection: `rosservice call /arm/driver/init`
You should see 
```
success: True 
message: ''
```

3. Launch MoveIt!
`roslaunch lwa4p_svh_moveit_config moveit_planning_execution.launch`