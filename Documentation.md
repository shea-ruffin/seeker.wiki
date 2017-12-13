Objective:
The objective of this code is to create a node to direct a turtlebot to seek out and then drive into a ball in simulation.

Features:
- The ball-seeking behavior can be turned on/off with a std_srvs/SetBool ROS service call
- The relative displacement to the object is published as a ROS geometry_msgs/Vector3 message to the /displacement topic

Set Up:

To set up the catkin workspace - 

mkdir -p ~/catkin_ws/src

cd ~/catkin_ws

catkin_make

source devel/setup.bash

To clone the repository - 

cd src

git clone https://github.com/shea-ruffin/seeker.git

cd ..

catkin_make

Future Modifications:
One future modification to this project would be to modify the turtlebot to gradually drive into the ball during the simulation instead of the current setup where the turtlebot instantly drives into the ball.