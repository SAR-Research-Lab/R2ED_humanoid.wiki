The humanoid robot consists of a body torso with arms, hands, head, and a mobile platform. The German company Schunk makes the arms and hands and the mobile platform is a Ridgeback from Clearpath. The head can have a camera installed in the visor and the Ridgeback has a laser scanner. The robot can be simulated in Gazebo and Rviz.

[[/images/Humanoid-Gazebo-1.png]]
### LWA 4P 6 DOF Arm
Both arms are the [Schunk LWA 4P](https://www.roscomponents.com/en/robotic-arms/119-lwa-4p.html) models which use a CAN USB card for connectivity.
[[/images/Schunk-LWA4P.png|right|100px]]
### Hands
There are two types of hands for the humanoid: five digit SVH, and three digit SDH. The [Schunk SVH](https://robots.ros.org/schunk-svh/) is a five digit hand that mimics a human hand however it is complex to use. The three digit hand is the [Schunk SDH](https://schunk.com/nl_en/gripping-systems/series/sdh/) and consists of two fingers and one thumb. The three digits are similar.<br>
[[/images/Schunk-SVH.jpg|right|100px]]
[[/images/Schunk-SDH.jpg|right|100px]]
### Ridgeback Mobile Platform
The [Clearpath Ridgeback](http://www.clearpathrobotics.com/assets/guides/kinetic/ridgeback/index.html) is an omnidirectional platform equipped with a front facing lidar.<br>
[[/images/Ridgeback.jpeg|right|100px]]
### Backlift
The humanoid body is mounted on a adjustable backlift which is connected to the top of the Ridgeback allowing for height adjustment.
### Neck 
The neck joint is vertically adjustable.
### Head Camera
The visor opening in the head can hold a camera such as a RGB or Kinetic camera for depth preception.
### Transform Frame Tree
The fully formed Humanoid involves a large number of joints. To gain a better understanding of how the Humanoid robot is constructed download the very large [TF frame tree(1.9MB)](https://github.com/SAR-Research-Lab/humanoid/wiki/images/Humanoid-TF-FrameTree.png)<br>
<a href="https://github.com/SAR-Research-Lab/humanoid/wiki/images/Humanoid-TF-FrameTree.png">
<img src="https://github.com/SAR-Research-Lab/humanoid/wiki/images/Humanoid-FrameTree-Thumbnail.jpg" width="200"/>
</a>

To see the humanoid robot links and joints in Rviz install the urdf tutorial and then display the urdf.

Install URDF tutorial if not already installed:

`sudo apt-get install ros-melodic-urdf-tutorial`

Display robot urdf:

`roslaunch urdf_tutorial display.launch model:='$(find grasping_sim)/urdf/full_robot.urdf.xacro`