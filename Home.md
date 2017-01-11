Welcome to the DroneLab wiki!
This Wiki Is Under Construction....

### prerequisiste
- tmux, docker 
for ubuntu: 
> apt-get install tmux docker.io 

### setup
- Clone DronLab
git clone --recursive https://github.com/orig74/DroneLab.git
- Build Docker Images
The docker images are in the dockers directory. In each directory, there is a build script that needs to be run. 
The unreal_engine_4 is a special case please look at the next section.  
in the file run_image.sh and run_instance.sh change PROJECT_FILES_DIR to the path of your unreal engine projects

### Setup UnrealEngine
- to compile the unreal engine you will need a git access to the unreal engine. please open an account. the build script will try to access the unreal engine git repository
- after successfully bulding the unreal docker image you will need to run the image: 
update the PROJECT_FILES_DIR in the file dockers/unreal_engine_4/run_image.sh this is the path where you unreal engine projects will be (if this path does not exists yet please create it).  
> ./run_image.sh

(the unreal docker image is the only image that keeps the container after exiting.)  

- UE4Pyserver
Follow installation instructions of [UE4Pyserver](https://github.com/orig74/UE4PyServer) 

### Adding KiteDemo Assets (or any other assets) in unreal engine 4 
for the kite demo assets, I used Windows machine to download the kitedemo assets and the compiled the directory to the Content directory in the project.

### Setup Objects inside
- LOD set level of details to be always 0!! otherwise the scene is changing during different views. It is good for performance is games but bad for research.

### running the demos
In the directory demos there are running scripts for each demonstration, currently, the px4_gazebo and two_drones are currently maintained. the running scripts are caled run_tmux***.sh in the beginning of the scripts configure the PROJECT_NAME  
