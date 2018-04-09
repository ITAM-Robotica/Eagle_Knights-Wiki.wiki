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

Execute the installation script (make it executable first):

    chmod +x install.sh 
    ./install.sh


# ROS
Go into autonomos_gazebo_simulation/launch/ dir and open any of the launchfile examples. Copy the file in your own ros project and start using the simulator.
    

