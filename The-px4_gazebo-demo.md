## Prerequisites
- You should probably get familiar with docker and tmux environment
 a good place to start is [Docker get started page](https://docs.docker.com/engine/getstarted/) and [Tmux Guide](http://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/)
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

## The drone inner tmux
It contain the following panes to see thair number press: ctrl-a q 
0 - running the main ros demo 
1 - running ue4_bridge - this bridge publish the unreal engine video as ROS Images 
2 - running a ROS image_viewer 
3 - running a listener for udp castom position packets and published the to the unreal engine plugin 
4 - running gazebo simulation of the quad copter 
5 - running roscore 
6 - running mavros 

## Running custom ROS code
### Setting a new catkin_ws  

    cd [Your installation of DroneSimLabPath]/dockers/ros_image_indigo/
    ./run_image.sh

  you are now supposed to be in a docker container (if the container exist kill it using docker ps and rm commands) 

    cd /DroneLab
    mkdir -p shared/catkin_ws/src
    cd shared/catkin_ws/src
    catkin_init_workspace 
    exit

The DroneSimLab dir is shared between the host and the container so you can edit and copy files in the host environment. (the shared lib inside DroneSimLab is not tracked by DroneSimLab git revision control)
run_rosmain.shrun_rosmain.sh
after setting the catkin_ws in the docker container you can copy/clone your packages to the catkin_ws dir. for example: 

    cp -a [my package path] [DroneSimLab path]/shared/catkin_ws/src

Reenter the container:

    cd [Your installation of DroneSimLabPath]/dockers/ros_image_indigo/
    ./run_image.sh

    cd /DroneLab/shared/catkin_ws/
    catkin_make

### Setting environment 
There are two environment variables for custom workspace: 
CATKIN_WS_PATH - path to your workspace in the Docker container if you followed the steps it should be 
/DroneLab/shared/catkin_ws

ROS_MAIN_SCRIPT - this is path to the script that runs the code for the simulation

The default values for those variables when you run ./runtmux_game_docker.sh are:  
CATKIN_WS_PATH=/DroneLab/demos/px4_gazebo/demo_catkin_ws   
ROS_MAIN_SCRIPT=/DroneLab/demos/px4_gazebo/run_rosmain.sh   

you can look at my run_rosmain.sh file as a reference. In my case, I am launching an image_view (line 3) sending play commands to the UE4 editor using xdotool to start the play mode (if you are using the stand alone game ignore it). and running my demo package in line 7.


### some considerations:
when running python3 scripts make sure to define the right PYTHONPATH variable e.g.:

    export PYTHONPATH=/usr/local/lib/python3.5/dist-packages

(I had some problems when trying to import cv2 it finds the /opt/ros/kinetics..../cv2.so)




