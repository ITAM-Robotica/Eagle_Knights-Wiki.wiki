# Execute the simulation

At the AutoNOMOS_simulation directory:

    source devel/setup.bash

Execute the following command

    roslaunch autonomos_gazebo empty_autonomous.launch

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
* `/tf`                                      
  * Topic to get the poses of the model and links
* `/AutoNOMOS_simulation/real_pose_from_gazebo`
  * Type: `geometry_msgs/Pose2D`
  * The actual pose of the robot, should only be used for comparing results.
* `/AutoNOMOS_mini/imu - '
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

    rosrun tf tf_echo /ground_plane /AutoNOMOS_mini

To get the steering angle:

    rosrun tf tf_echo/AutoNOMOS_mini /steer_link

# Test AutoNOMOS_mini controls
To test the steering angle use:

    rostopic pub /AutoNOMOS_mini/manual_control/steering /std_msgs/Float32 '{data: VALUE}'

To test the velocity use:

    rostopic pub /AutoNOMOS_mini/manual_control/speed /std_msgs/Float32 '{data: VALUE}'
