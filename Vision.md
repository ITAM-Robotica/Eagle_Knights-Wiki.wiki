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
* At "Vision System -> RoboCup SSL Multi-Cam -> Global -> Field Configuration"
** The size of our artificial grass field is smaller than the official one:
*** width: 3530 mm
*** length: 5400 mm (we only one half with 2700mm in lenght)
* We use one camera (camera 0), although we can use 2 for a whole field
** the coordinates of the corners of the half of the field we have are:
*** upper left: -2700, 1765
*** upper center: 0, 1765
*** lower center: 0, -1765
*** lower right: -2700, -1765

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
