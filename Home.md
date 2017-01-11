Welcome to the DroneLab wiki!
This Wiki Is Under Construction....

### prerequisiste
tmux, docker  
for ubuntu:  
> apt-get install tmux docker.io  

####UE4Pyserver
Folow instalation instractions of  [UE4Pyserver](https://github.com/orig74/UE4PyServer)  

### setup
- Clone DronLab
- Build Docker Images
The docker images are in the dockers directory. In each directory there is a build script that needs to be run.  
The unreal_engine_4 is a special case please look at the next section.

### Setup UnrealEngine
to compile the unreal engine you will need a git access to the unreal engine. please open an account.  
the build script will try to access the unreal engine git repository

### Adding KiteDemo Assets
for the kite demo assets I used windows machine to download the kitedemo assets and the compied the directory to the Content directory in the project.

### Setup Objects inside
- LOD set level of details to be always 0!! otherwise the scene is changing during different views. It is good for performance is games but bed for research.

