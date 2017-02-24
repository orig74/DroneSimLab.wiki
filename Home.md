Welcome to the DroneSimLab wiki!
This Wiki Is updated continuously.
 
### need help? / want to help?
contact me: 
oga13@uclive.ac.nz

### prerequisites
- git, tmux, docker > 1.9, Nvidia card!  
for ubuntu:  

    >> apt-get install tmux docker.io

 
- You should probably get familiar with docker and tmux environments
 a good place to start is [Docker getstarted page](https://docs.docker.com/engine/getstarted/) and [Tmux Guide](http://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/)

### setup
First, take a look at the Easy [start Page](wiki/Easy-start). Then continue for more advanced usage.

### Setup UnrealEngine
- To compile the unreal engine you will need a git access to the Unreal engine. Please open an account. the build script will try to access the unreal engine git repository

- after successfully building the unreal docker image you will need to run the image:  
update the PROJECT_FILES_DIR in the file dockers/unreal_engine_4/run_image.sh this is the path where you unreal engine projects will be (if this path does not exist yet, please create it).  
> ./run_image.sh

(the unreal docker image is the only image that keeps the container after exiting.) 



### Adding KiteDemo Assets (or any other assets) in unreal engine 4 
for the kite demo assets, I used Windows machine to download the kitedemo assets and the compiled the directory to the Content directory in the project.

### Setup Objects inside
- LOD set level of details to be always 0!! Otherwise, the scene is changing during different views. It is good for performance is games but bad for research.
- For some reason I had to scale the ScreenCapture2D to 1x1x1 otherwise it didn't cast shadows correctly  
- In the Directional light setting "Dynamic shadow distance stationary" to 20000 other wise dynamic shadows were not cast  

### running the demos
In the directory demos, there are running scripts for each demonstration. Currently, the px4_gazebo and two_drones are currently maintained. The running scripts are called run_tmux***.sh at the beginning of the scripts configure the PROJECT_NAME 
