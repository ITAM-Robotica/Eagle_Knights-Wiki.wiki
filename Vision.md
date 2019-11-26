### Starting ssl-vision
First, check that the cables are properly connected and the computer has access to the network (network access is necessary if publishing poses to other computers is required).

Execute the following to start ssl-vision:
```
$ cd /opt/ssl-vision/
$ ./bin/vision
```

On the left panel, open the dropdown menu: "Vision System -> RoboCup SSL Multi-Cam" 
* At "Camera 0 -> Image Capture -> start capture"
** click on the "Start" button. 
** the image should appear on the right pannel, "Camera 0" tab.


### Setting up of the vision system

When setting up the vision system, please check the documentation of the RoboCup SSL Vision [SSL Vision System](https://github.com/RoboCup-SSL/ssl-vision/wiki), and in particular the [Camera Calibration documentation](https://github.com/RoboCup-SSL/ssl-vision/wiki/camera-calibration). 

We use the software from 2011/2012 (Someone should look if we should change to a newer version). The main changes in newer versions is the support of more cameras.

When setting up the system, consider the following:
* We use the 2-camera setup although we only have camera 0 since we only have a half of the field
* The size of the field is smaller than the official for the RoboCup (even for 2014 which was 4m x 6m:
** width: 3510 mm
** length: 5400 mm (although our only half is 2700mm)
* The other parameters are to scale, although they should only be relevant for SSL games. Other applications do not really use them.
* the half of the field we have should have negative x coordinates

## ROS Integration
Clone the repository: https://github.com/ITAM-Robotica/ek-ssl.git 

Compile and source the repository:

    cd ek-ssl
    catkin_make
    source devel/setup.bash
    roscore


Run the vision_receiver:

``
rosrun vision_receiver vision_receiver_node
``

Now, there should be some topics showing the information provided by the vision:

``
rostopic list
rostopic echo -n1 /.../
``

(Add an example of the output of each command.

***

***
