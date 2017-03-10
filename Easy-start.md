##Before you begin
make sure you have the following installations:

###Docker
Docker engine with Docker privileges for normal user [(instructions)](http://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo).
You can check your Docker installation by running:

    docker version
    docker images

###tmux and git
nothing spacial here:

    apt-get install tmux git

##clone & build

    git clone https://github.com/orig74/DroneSimLab.git
    cd DroneSimLab

You have two options with or without Unreal Engine 4 editor:  
to install with Unreal Engine 4 editor you will need a GitHub account connected to epic games account
[(instructions)](https://github.com/EpicGames/Signup).

after setting up the account just type:

    ./build.py

to skip the Unreal Engine 4 installation (you can always install it later):

    ./build.py --skip_ue4_editor
The build process takes time, it build docker images....

to run the demo:

    cd demos/px4_gazebo
    ./runtmux_game_docker.sh
the first run also takes time, the PX4 SITL script is building the environment.

##killing the demo
press ctrl-b d to exit the tmux environment

run:

    ./kill_demo.sh

###known issues:

please take a look at the open issues that might effect the first run of the script.
