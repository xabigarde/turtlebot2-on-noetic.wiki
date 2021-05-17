# Adding support for the YDLIDAR x4 laser

Loosely based on instructions from http://wiki.ros.org/turtlebot/Tutorials/indigo/Adding%20a%20lidar%20to%20the%20turtlebot%20using%20hector_models%20%28Hokuyo%20UTM-30LX%29

## Install the YDLIDAR SDK from source

Following instructions from: https://github.com/YDLIDAR/YDLidar-SDK
Detailed instructions: https://github.com/YDLIDAR/YDLidar-SDK/blob/master/doc/howto/how_to_build_and_install.md

```bash
git clone https://github.com/YDLIDAR/YDLidar-SDK.git
cd YDLidar-SDK/build
cmake ..
make
sudo make install
```

Test the installation with the YDLIDAR X4
Plug in the laser to USB and run `./ydlidar_test`. Select baud rate: 128000, and "one-way communication" to `yes`.
If you get any errors at this stage, like I did:
```
[CYdLidar] Error, cannot bind to the specified serial port[/dev/ttyUSB0] and baudrate[128000]
[CYdLidar::initialize] Error initializing YDLIDAR check Comms.
Unknown error
```
In my case, the above error raised because I had not configured the port alias. To fix it, just ignore the error for now, and keep on with the next step: installing the ROS driver package from source.

##Install the YDLIDAR sources for ROS

Following instructions from: https://github.com/YDLIDAR/ydlidar_ros_driver
~Following instructions from: https://github.com/YDLIDAR/ydlidar_ros~
IMPORTANT NOTICE: there are two different ROS driver repositories in github for YDLIDAR. Although not explicitly stated, ydlidar_ros_driver seems to be the correct choice, as it is being actively updated, while ydlidar_ros is not.

```bash
cd ~/
mkdir -p ydlidar_ws/src
cd ydlidar_ws/src
git clone https://github.com/YDLIDAR/ydlidar_ros_driver
cd ../
catkin_make
source ./devel/setup.bash

#optionally:
#echo 'source devel/setup.bash' > ~/.bashrc
```

Create serial port Alias (this should fix the error from before):
```bash
chmod 0777 src/ydlidar_ros_driver/startup/*
sudo sh src/ydlidar_ros_driver/startup/initenv.sh
```

Note: After completing the previous operation, unplug and replug the LiDAR again.

Test your installation:
```
roslaunch ydlidar_ros_driver X4.launch
```

Now, running `./ydlidar_test` (located at `~/YDLidar-SDK/build`) should also work.