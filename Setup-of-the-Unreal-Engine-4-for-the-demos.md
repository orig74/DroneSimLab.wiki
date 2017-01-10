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
- Scale The Camera to smaller size in the Details Tab under Transform.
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
For the purpose of running the px4_gazebo demo and for the other later demos, these are the folowing setting I have made.
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/world_outliner.png?raw=true)

![](https://github.com/orig74/wiki_data/blob/master/drone_lab/scenecapture2d_depth.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/scenecapture2d_down.png?raw=true)
![](https://github.com/orig74/wiki_data/blob/master/drone_lab/content_browser.png?raw=true)
