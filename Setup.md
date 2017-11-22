The repo where the files are saved is EagleKnights/EK_AutoNOMOS

# Copy the repo
Get to any desired directory and clone the repo:

    git clone https://github.com/EagleKnights/EK_AutoNOMOS.git -b master

# Gazebo setup
First, check the version of gazebo

    gazebo --version
Then, open gazebo. If this is the first time gazebo is opening, this could take a while

    gazebo
Close gazebo. Now, check if gazebo can open with ROS

    roscore
    rosrun gazebo_ros gazebo