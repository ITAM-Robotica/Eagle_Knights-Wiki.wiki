The repo where the files are saved is EagleKnights/EK_AutoNOMOS

# Copy the repo
Get to any desired directory and clone the repo:

    git clone https://github.com/EagleKnights/EK_AutoNOMOS.git -b master

# Gazebo setup
First, verify that gazebo is version 5.x.x or above:

    gazebo --version

Then, open gazebo. If this is the first time gazebo is opening, this could take a while

    gazebo

Close gazebo. Now, check if gazebo can open with ROS

    roscore
    rosrun gazebo_ros gazebo


# Plugin setup
The plugin is a library that enables communication between ROS nodes and Gazebo

Go into the Gazebo_plugin/ directory, make a new directory called build and compile the plugin

    mkdir build
    cd build
    cmake ../
    make 

Add the following line at the end of ~/.bashrc (replace /PATH/TO/PROJECT)

    export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/PATH/TO/PROJECT/Gazebo_plugin/build
    source ~/.bashrc

# ROS setup
Go into the AutoNOMOS_simulation directory and compile the project (it might take a while)
 
    catkin_make

After compilation completes, you have to tell gazebo where to find the models. Add the following line at the end of ~/.bashrc (replace /PATH/TO/PROJECT)

 
    export GAZEBO_MODEL_PATH=/PATH/TO/PROJECT/AutoNOMOS/src/autonomos_gazebo_simulation/models
    source ~/.bashrc
    

