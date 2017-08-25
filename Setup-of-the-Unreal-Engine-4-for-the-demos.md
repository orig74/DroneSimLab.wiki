This page explains how to setup a project in the Unreal Engine 4 Editor to communicate with DroneSimLab.

- To compile the unreal engine, you will need a git access to the Unreal engine. Please open an account. The build script will try to access the unreal engine git repository

- after successfully building the unreal docker image you will need to run the image.  
You will also need to create a directory of unreal image projects. This is the path where you unreal engine projects will be (if this path does not exist yet, please create it). You can do it by writing something like this in the shell.

```bash
    > cd  dockers/unreal_engine_4/
    > mkdir my_ue4_projects #or any other unreal engine project directory
    > export PROJECT_FILES_DIR=my_ue4_projects #or any other unreal engine project directory
    > ./run_image.sh # or ./attach.sh if already running
```

- If you are running the unreal engine for the first time, you will need to create a new project and save it in the /project_files directory. This directory is inside the Docker environment and is pointing to your my_ue4_projects directory.

To run the unreal engine for the first time inside the container (meanning after running ./run_image.sh ori ./attach.sh) run:
```bash
    > cd /local/UnrealEngine
    > Engine/Binaries/Linux/UE4Editor -nocore
```

follow the instructions in [unreal python bridge](https://github.com/orig74/UE4PyhtonBridge/wiki)
to install the python bridge for your project. Especially you will need to edit set_ue4_bridge.sh script.
The script set_ue4_bridge.sh is a demo script and you should edit it to fit your settings. Change it to fit you Unreal engine path. Pay attention you should run this script from the Unreal docker machine.  e.g., the project path should look like something like this:

/project_files/\<my unreal project\>/

and the Unreal path should be: /local/UnrealEngine, which is the guest machine installation of the Unreal engine. 





If you already have a project ready for DroneSimLab navigate to the project directory (in the guest machine) and run the run.sh script for example:
```bash
    > cd /project_files/myproject
    > ./run.sh
```




(the unreal docker image is the only image that keeps the container after exiting.) 



### Adding KiteDemo Assets (or any other assets) in unreal engine 4 
for the kite demo assets, I used Windows machine to download the kite demo assets, and the copied the directory to the Content directory in the project.

### Setup Objects inside
These settings are ment to be compatible with the existing unreal_proxy.py (you can change the proxy or add your own)
demos/unreal_proxies/two_drones/unreal_proxy.py

- LOD set level of details to be always 0!! Otherwise, the scene is changing during different views. It is good for performance is games but bad for research.
- For some reason I had to scale the ScreenCapture2D to 1x1x1 otherwise it didn't cast shadows correctly  
- In the Directional light setting "Dynamic shadow distance stationary" to 20000 otherwise dynamic shadows were not cast  

### running the demos
In the directory demos, there are running scripts for each demonstration. Currently, the px4_gazebo and two_drones are currently maintained. The running scripts are called run_tmux***.sh at the beginning of the scripts configure the PROJECT_NAME 



###import Parrot Drone to Unreal:
download https://github.com/orig74/wiki_data/raw/master/drone_lab/parrot.tgz 


cd to your project directory 
> cd [your project dir]/Content 


extract the parrot files: 
> tar xvzf [download path]/parrot.tgz 

Open The project 
Under Content->parrot you should see parrot Drone 
Drag The Drone into the Viewport window.
Important! Set the property of the Details->Transform to Mobility 

### setup drone cameras
- Open the project in unreal engine editor. 

under the modes tab search for Scene Capture 2D. 
- Drag it to the viewport window near the Parot Drone
- Under World Outliner Tab Drag the SceneCapture2D2 to be under the parrot_drone actor. (It is important that the camera coordinates will be relative to the drone!)
- Select The SceneCapture2D object
- Scale The Camera to a smaller size in the Details Tab under Transform.
- Under Details SceneCapture Select Create New Asset: Render Target 
![](https://raw.githubusercontent.com/orig74/wiki_data/master/drone_lab/create_SceneCapture2d.png)
- give it a name and save.
- DClick on The texture Target Image
- under Texture Render Target 2D set the Size X and Y to be 1024X1024 Respectively
- Uncheck the HDR box
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/texturerender2dsetup1.png?raw=true)
These are my settings for working SceneCapture2D 
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/scene_capture_2d_settings?raw=true)

### Additional settings for the px4_gazebo: 
To run the px4_gazebo demo and for the other later demos, these are the following setting I have made.


![](https://github.com/orig74/wiki_data/blob/master/drone_lab/world_outliner.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/scenecapture2d_depth.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/scenecapture2d_down.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/content_browser.png?raw=true)