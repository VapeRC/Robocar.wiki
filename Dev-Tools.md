This document is a quick guide to the development tools used for developing this project.  

### Docker
If you've checked out the **`Robocar`** repo, you'll find a script that handles docker for you at **`./setup.sh`**.  
This script automatically pulls the **`ros:kinetic-ros-base`** image, mounts your local **`Robocar`** repo at **`/home/Robocar/`** inside the docker container, then launches it.

`IMPORTANT:` If you decided to attach to the docker instead, run **`source /opt/ros/kinetic/setup.bash`**. This includes all the necessary **`ros`** commands in your path. Once you're done with your container, simply run **`exit`** to return to your terminal.

### Build Systems
##### CMake / Catkin

### Continous Integration
##### Travis CI
