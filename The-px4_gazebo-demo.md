## Prerequisites
- Basically, the relevant docker images should be built. please take a look at the [Easy start](https://github.com/orig74/DroneSimLab/wiki/Easy-start page) page. 

## How to run
    cd demos/px4_gazebo  

if you want it to work with the demo game (easier):  

    ./runtmux_game_docker.sh  

or if you want it to work with unreal engine 4 editor:  

    ./runtmux_full_docker.sh  


Here is a link to the youtube video to see how it is done using the unreal engine 4 editor:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/uSEW7nmyeJs/0.jpg)](https://www.youtube.com/watch?v=uSEW7nmyeJs)

Here is a link to the youtube video to see how it is done using stand alone game:
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/OCSKiNByFOY/0.jpg)](https://www.youtube.com/watch?v=OCSKiNByFOY)

## The simulation window 
The simulation window is a tmux in tmux windows.  
The outer tnux is 2 contain 2 windows 0 & 1 and controlled by ctrl-B  
0 - drone inner tmux controlled by ctrl-A  
1 - unreal window  

## the drone inner tmux
It contain the following panes to see thair number press: ctrl-a q  
0 - running the main ros demo  
1 - running ue4_bridge - this bridge publish the unreal engine video as ROS Images  
2 - running a ROS image_viewer   
3 - running a listener for udp castom position packets and published the to the unreal engine plugin  
4 - running gazebo simulation of the quad copter  
5 - running roscore  
6 - running mavros  

## running custom ROS code
### Setting a new catkin_ws 
    cd [DroneSimLabPath]/dockers/ros_image_indigo/

    mkdir -p ./catkin_ws/src
    cd ./catkin_ws/src
    catkin_init_workspace
    cd ..
    catkin_make
    cd src
cp -a /DroneLab/ros/catkin_ws/src/control_test .