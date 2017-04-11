## Just camera Demo
The purpose of this demo is to create a simple option to play with the camera model in the ROS environment without any robots. Just as you would probably test a real camera.

### Running the Demo
    cd [DroneSimLab Path]/demos/just_camera  
    ./runtmux_game_docker.sh  

### saving the data
You can use ROS bag to record the camera output

Another option is to use image_view package. just run the folowing lin inside one of the tmux panes:
    
    rosrun image_view video_recorder image:=rgb_camera_0depth_rgb8 ~fps=30

Press ctrl-c when finished. It will save an output.avi file inside the directory.

### changing the code   
you can manipulate the camera maneuver in the file fdm_pub.py which is in this demo library.
the code for the maneuver is in the reader function in that file.

 
