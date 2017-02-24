This page explains how to setup a project in the Unreal Engine 4 Editor to communicate with DroneSimLab.

- To compile the unreal engine you will need a git access to the Unreal engine. Please open an account. the build script will try to access the unreal engine git repository

- after successfully building the unreal docker image you will need to run the image:  
update the PROJECT_FILES_DIR in the file dockers/unreal_engine_4/run_image.sh this is the path where you unreal engine projects will be (if this path does not exist yet, please create it).  
> ./run_image.sh

(the unreal docker image is the only image that keeps the container after exiting.) 



### Adding KiteDemo Assets (or any other assets) in unreal engine 4 
for the kite demo assets, I used Windows machine to download the kite demo assets and the copied the directory to the Content directory in the project.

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
- Under World Outliner Tab Drag the SceneCapture2D2 to be under the parrot_drone actor. (it is importent that the camera coordinates will be relative to the drone!)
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
For the purpose of running the px4_gazebo demo and for the other later demos, these are the following setting I have made.


![](https://github.com/orig74/wiki_data/blob/master/drone_lab/world_outliner.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/scenecapture2d_depth.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/scenecapture2d_down.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/content_browser.png?raw=true)