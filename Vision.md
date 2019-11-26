To setup the vision, check the SSL Vision docs. We have usually used the software from 2011/2012 since the main difference in newer versions is the use of more cameras. (Someone should look if we should change to a newer version).

Check that the cables are properly connected and the computer has access to the network (network access is necessary if publishing poses to other computers is required).

To use the vision:
```
$ cd /opt/ssl-vision/
$ ./bin/vision
```

On the left panel at "Vision System -> RoboCup SSL Multi-Cam -> Camera 0 -> Image Capture ":
* At " -> Capture Control -> start capture". 
** Click on the "Start" button. 
** The camera image should appear on "Camera 0" tab.
* At " -> DC13954 "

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
