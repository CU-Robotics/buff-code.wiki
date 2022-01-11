## Docker

This section assumes you have installed docker. In a terminal run:

    docker run -it -e DISPLAY=host.docker.internal --net=host mdsdev0/buffbox:x86_64-dev

If you have our code you can also use the spinup alias:

    spinup mdsdev0/buffbox:x86_64-dev

Either of these commands should result in an interactive terminal in the container. Now you should be able to start our systems:

    run live.yaml

In another terminal check the container ID and connect to it:

    docker container list
    docker exec -it <container_ID> bash

Now we can use some of these commands to checkout the system:

    rostopic list # will list all rostopics, (all systems should have these)
    rostopic hz <topic> # will print the frequency of the topic
    rostopic echo <topic> # will print all messages on a topic
    rosrun rqt_graph rqt_graph # will open a graph of all the ros nodes and topics
    rosrun rqt_image_view rqt_image_view # will open a view that can display images from a topic


## Ubuntu

### Install

Clone the repo to your machine

	git clone git@github.com:/CU-Robotics/buff-code.git

or if you don't have ssh keys setup

	git clone https://github.com/CU-Robotics/buff-code.git

Load environment variables

	source buff.bash

Now run the install from the root of the project

	source scripts/install.bash 

  *the install has a bug that may require this additional command*

    sudo apt install --reinstall ros-melodic-desktop-full

After this installs the dependencies you will have full functionality.

To test the install run

	source buff.bash
	buffpy -h

you should see the output from above.

### Building

Now that we know buff works we can build the workspace. 

	buffpy --build debug

You can change the build by specifying a different profile.

	buffpy --build release

If you have issues building the workspace you probably need to source buff.bash or you can clean the workspace.

  	buffpy --clean

Be careful with this command because it can remove things you don't want it too. This function will remove whatever is at $PROJECT_ROOT/data and $PROJECT_ROOT/buffpy/lib. By changing the PROJECT_ROOT variable from bash or in buff.bash you will change what gets removed.

### Installing to the robot

The buff executable supports installing the workspace to a Jetson Nano (this is how you should always install). After building the workspace run:

  	buffpy --install

This will copy all of the lib and binary files as well as install scripts, buff.bash and config files. Make sure the $ROBOT_IP variable points to the machine you want or you might end up pushing to the work device. Adjust this variable in buff.bash if necessary.

### Launching

To launch the main cognition program use the launch binary (which is already on your path).

  	run

This script spawns the necessary threads for the vision pipeline (roscore, buffvision and other debug nodes)