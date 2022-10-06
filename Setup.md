The repo where the files are saved is EagleKnights/EK_AutoNOMOS_Sim

# Copy the repo
Get to any desired directory and clone the repo:

    git clone https://github.com/ITAM-Robotica/EK_AutoNOMOS_Sim.git -b master

# Gazebo setup
First, verify that gazebo is version 5.x.x or above:

    gazebo --version

Then, open gazebo. If this is the first time gazebo is opening, this could take a while

    gazebo

---
**For Gazebo 9 on Ubuntu 18:**

When running the simulation, the following error message is shown:

    [Err] [REST.cc:205] Error in REST request
    
    libcurl: (6) Cound not resolve host: api.ignitionfuel.org

This is fixed by changing a line in ~/.ignition/fuel/config.yaml:
* `url: https://api.ignitionfuel.org` to
* `url: https://api.ignitionrobotics.org`

---

Close gazebo. Now, check if gazebo can open with ROS
```
    roscore
    rosrun gazebo_ros gazebo
```

# Plugin setup
The plugin is a library that enables communication between ROS nodes and Gazebo

Execute the installation script (make it executable first):

```
    chmod +x install.sh 
    ./install.sh
```

# ROS
Go into autonomos_gazebo_simulation/launch/ dir and open any of the launchfile examples. Copy the file in your own ros project and start using the simulator.
    

