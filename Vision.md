To setup the vision, check the SSL Vision docs. We have usually used the software from 2011/2012 since the main difference in newer versions is the use of more cameras. (Someone should look if we should change to a newer version).

Check that the cables are properly connected and the computer has access to the network (network access is necessary if publishing poses to other computers is required).

To use the vision:
```
$ cd /opt/ssl-vision/
$ ./bin/vision
```

On the left panner, open "Camera 0 -> Image Capture -> start capture" and click on the "Start" button. The image should appear on the right pannel, "Camera 0" tab.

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
