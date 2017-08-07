# **Welcome to the Electron wiki!**

### For a description of the project, please go to the repo's main README. For more detailed descriptions, please visit the READMES of each respective folder.


***

## Setting up your catkin workspace and installing ROS Kinetic dependencies
First, successfully install ROS Kinetic by going to the following URL: http://wiki.ros.org/kinetic/Installation/Ubuntu

Now, to use ROS Kinetic with Turtlebot 2, you need to do the following:
```
sudo apt-get install -y linux-headers-generic
sudo sh -c 'echo "deb-src http://us.archive.ubuntu.com/ubuntu/ xenial main restricted
deb-src http://us.archive.ubuntu.com/ubuntu/ xenial-updates main restricted
deb-src http://us.archive.ubuntu.com/ubuntu/ xenial-backports main restricted universe multiverse
deb-src http://security.ubuntu.com/ubuntu xenial-security main restricted" > \
  /etc/apt/sources.list.d/official-source-repositories.list'
sudo apt-get update
#sudo apt-get install -y ros-kinetic-librealsense #for kinect
#sudo apt-get install -y ros-kinetic-librealsense-camera #for kinect
sudo apt-get install -y ros-kinetic-turtlebot
```

Then, go to this link and select kinetic to figure out how to create a catkin workspace: http://wiki.ros.org/catkin/Tutorials/create_a_workspace

Other ROS dependencies you need to install include the following:
  * amcl
  * slam_gmapping
  * rplidar_ros

Finally, go into the src folder of your workspace and clone this GitHub repo there.

## Setting up the Remote PC
Make sure that you have ROS installed on your remote PC.
//TODO(Nick): export ROS_MASTER
//TODO(Nick): Modify /etc/hosts

There are two different modes for the robot. One is mapping and the other is navigating.

# **Mapping Mode**

## Starting up turtlebot
Open one terminal:
```
#!
roslaunch turtlebot_bringup minimal.launch
```
Open up another terminal:
```
cd catkin_ws
source devel/setup.bash
roslaunch tb2_2dnav SLAM_gmapping.launch
```
Open up a final terminal so you can control your turtlebot with a keyboard:
```
cd catkin_ws
source devel/setup.bash
rosrun tb2_2dnav teleop_key_record.py
```
To save the map that you created, you can run the following command in another terminal:
```
rosrun map_server map_saver -f /save/map/to/this/location
```

Now visualize with RVIZ and you are set to map

# **Navigation Mode**

## Starting up navigation
Open one terminal:
```
#!
roslaunch turtlebot_bringup minimal.launch
```
Open another terminal and go to your catkin workspace:
```
source devel/setup.bash
roslaunch tb2_2dnav navigation.launch 
```
## Setting up ItemNet
Make sure that you cd into your ```catkin_ws``` and also make sure that you have run ```catkin_make```. Then, `cd catkin_ws/build/Electron/Turtlebot2/jetson-inference/aarch64/bin`.

Finally, run the following:
`./imagenet-camera`

Keep this running in the background because you will need it when you start up the navigation (next step)

## Getting the slackbot up and running
To create a slackbot, you will first need to create a slack team. Go to slack.com and create you own slack team.

Now go to https://my.slack.com/services/new/bot to create a new slackbot. After this, get the token from slack:

<p align="center">
  <img src="http://i.imgur.com/9NQbjPZ.png">
</p>

The above token has been hidden but when you normally go to the page, you'll find a token. Now copy that token and do the following.

```
cd catkin_ws/src/Electron/Turtlebot2/slackbot/scripts
export SLACK_BOT_TOKEN='ADD_YOUR_TOKEN_HERE'
python base_print_bot_id.py
```
From this, you will get a bot id which you will have to export as a variable later. Finally, run the following commands:
```
cd
gedit .bashrc
```
Now, edit the file by adding the following lines:
```
export SLACK_BOT_TOKEN='ADD_YOUR_TOKEN_HERE'
export BOT_ID='ADD_BOT_ID_FROM_THE_PYTHON_SCRIPT'
```
You are now ready to run the slackbot.
```
rosrun slackbot slackbot.py
```
You can now go to slack and message it by doing "@deliveryrobot LOCATION" and specifying the location based on what you added to `points.txt`

## Starting the Drive Script
```
cd catkin_ws
source devel/setup.bash
rosrun tb2_2dnav image_net_drive.py
```

## Launch RVIZ on the remote PC
To launch RVIZ, to visualize everything that is going on, you can do:
```
rosrun rviz rviz -d "catkin_ws/src/Electron/Turtlebot2/tb2_2dnav/tb2.rviz"
```
Instead of using the same path, you can change the path to wherever the catkin workspase is for you. 
