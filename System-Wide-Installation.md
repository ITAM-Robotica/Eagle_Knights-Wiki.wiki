# System-Wide Installation of EKAutoNOMOS_Sym
The normal process for using the simulation involves having env variables that point to the shared libraries in the users workspace. It might be the case that a system-wide installation is needed (multiple users want to use the simulation) or that a single user wants to use the simulation in multiple machines (using a network file system for example). **ONLY** in these and similar cases, use the following:

Instead of using the install.sh script, use the below command. If administrator privileges are needed use sudo:

```
catkin_make install -DCMAKE_INSTALL_PREFIX=/PATH/TO/INSTALL/
```

Where /PATH/TO/INSTALL/ would usually be /opt/ros/DISTRO/ but check the actual path before attempting to install.

After the compilation and installation succeds, add the following variables to the global bashrc (usually /etc/bashrc):

```
source /usr/share/gazebo/setup.sh

export GAZEBO_PLUGIN_PATH=/opt/ros/kinetic/ros_catkin_ws/lib/:${GAZEBO_PLUGIN_PATH}
export GAZEBO_MODEL_PATH=/opt/ros/kinetic/ros_catkin_ws/share/models/:${GAZEBO_MODEL_PATH}
export GAZEBO_RESOURCE_PATH=/opt/ros/kinetic/ros_catkin_ws/share/worlds/:${GAZEBO_RESOURCE_PATH}
```

After adding those lines, either source the file or open a new terminal and check that all works.


