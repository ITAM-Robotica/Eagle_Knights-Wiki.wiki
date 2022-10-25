This is a simulator of the [AutoNOMOS Car](https://github.com/AutoModelCar/AutoModelCarWiki/wiki) developed by Raúl Rojas at Freie Universität Berlin

# Execute the simulation

At the AutoNOMOS_simulation directory:

    source devel/setup.bash

Execute the following command

    roslaunch autonomos_gazebo_simulation empty_autonomous.launch

A new gazebo window should open with the car at the world origin.

# Topics
Get the topics:

    rostopic list

There are many topics, the most relevant topics for the simulation are:
* `/AutoNOMOS_mini/manual_control/steering` 
  * Type: `std_msgs/Int16`
  * Publish to this topic the desired steering angle
* `/AutoNOMOS_mini/manual_control/speed`
  * Type: `std_msgs/Int16`
  * Publish to this topic the desired speed
* `/AutoNOMOS_mini/real_pose_from_gazebo`
  * Type: `geometry_msgs/Pose2D`
  * The actual pose of the robot, should only be used for comparing results.
* `/AutoNOMOS_mini/imu`
  * Type `sensor_msgs/Imu`

# Services
Get the services:

    rosservice list
 
Some useful services are:
* `/gazebo/reset_simulation`
* `/gazebo/reset_world`
* `/gazebo/get_model_state`
* `/gazebo/get_link_state`

# Simulation Poses
To get the pose of the model:

    rostopic echo /AutoNOMOS_mini/real_pose_from_gazebo

# Test AutoNOMOS_mini controls
To test the steering angle use:

    rostopic pub /AutoNOMOS_mini/manual_control/steering std_msgs/Int16 '{data: VALUE}'

To test the speed use (negative VALUE moves the car forward, try speeds in the range [-500,-50]):

    rostopic pub /AutoNOMOS_mini/manual_control/speed std_msgs/Int16 '{data: VALUE}'

Publishing a pose. 

    rostopic pub /Path/To/Pose/Topic geometry_msgs/Pose2D '{x: VALUE_X, y: VALUE_Y, theta: VALUE_THETA}'


