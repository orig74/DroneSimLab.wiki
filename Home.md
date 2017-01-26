Welcome to the DroneSimLab wiki!
This Wiki Is Under Construction....
### need help? / want to help?
contact me: 
oga13@uclive.ac.nz

### prerequisites
- git, tmux, docker > 1.9, Nvidia card!  
for ubuntu:  
> apt-get install tmux docker.io 

### setup
First take a look at the Easy [start Page](wiki/Easy-start).

- Clone DronLab
git clone --recursive https://github.com/orig74/DroneSimLab.git
- Build Docker Images 
The Docker images are in the dockers directory. In each directory, there is a build script that needs to be run. 
The unreal_engine_4 is a special case please look at the next section. 
In the file run_image.sh and run_instance.sh change PROJECT_FILES_DIR to the path of your unreal engine projects

### Setup UnrealEngine
- To compile the unreal engine you will need a git access to the Unreal engine. Please open an account. the build script will try to access the unreal engine git repository

- after successfully building the unreal docker image you will need to run the image:  
update the PROJECT_FILES_DIR in the file dockers/unreal_engine_4/run_image.sh this is the path where you unreal engine projects will be (if this path does not exist yet, please create it).  
> ./run_image.sh

(the unreal docker image is the only image that keeps the container after exiting.) 

### setup unreal engine Project and plugin (UE4Pyserver)
- Create a project in unreal engine (inside docker container):
> cd [DroneSimLab path]/dockers/unreal_engine_4 
> ./attach.sh 
> cd /local/UnrealEngine 
> ./Engine/Binaries/Linux/UE4Editor 
- Create a project under /project_files/[YOUR PROJECT NAME] (project_files is the directory shared by docker) 
- Add an empty c++ class so the project will be a code project 
- Close the project 
- In the project dir, create Plugins dir e.g.  
> mkdir /project_files/[YOUR PROJECT NAME]/Plugins   
- Clone UE4PyServer to that dir  
> cd /project_files/[YOUR PROJECT NAME]/Plugins  
> git clone https://github.com/orig74/UE4PyServer.git  
- Enable the Plugin (if it is not enabled meanning you dont see a PyServer Button):  
Goto Edit->Plugins  
under the plugins pane chose Project->Other  
You will see the PyServer, plugin check the Enabled checkbox  
Close the window  
Click on the PyServer Button  

if all goes well you should see a PyServer button in the toolbar and a PyServerTickActor in the World outliner pane:  
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/plugin_setup.png?raw=true)


### Adding KiteDemo Assets (or any other assets) in unreal engine 4 
for the kite demo assets, I used Windows machine to download the kitedemo assets and the compiled the directory to the Content directory in the project.

### Setup Objects inside
- LOD set level of details to be always 0!! Otherwise, the scene is changing during different views. It is good for performance is games but bad for research.
- For some reason I had to scale the ScreenCapture2D to 1x1x1 otherwise it didn't cast shadows correctly  
- In the Directional light setting "Dynamic shadow distance stationary" to 20000 other wise dynamic shadows were not cast  

### running the demos
In the directory demos, there are running scripts for each demonstration. Currently, the px4_gazebo and two_drones are currently maintained. The running scripts are called run_tmux***.sh at the beginning of the scripts configure the PROJECT_NAME 
