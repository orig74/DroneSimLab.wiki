## Prerequisites
- Basically, the relevant docker images should be built.  
- tmux

## How to run
>> cd demos/px4_gazebo  
>> ./runtmux_full_docker.sh  

Press Play in the unreal engine editor  
Goto the tmux main window and press ENTER (in tmux pane 0)  
Goto to the unreal engine editor (the unreal engine needs to be in focus during the simulation)  

Here is a link to the youtube video to see how it is done:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/uSEW7nmyeJs/0.jpg)](https://www.youtube.com/watch?v=uSEW7nmyeJs)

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