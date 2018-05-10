In this tutorial, we will use the packages cloned in the last tutorial. Before you test all of the modules together, test each module one by one following the instructions.

## **1. Run 'roscore' in a terminal**
```
$ roscore
```

## **2. Test voice recognition module**
Open another terminal to launch Pocketsphinx. The launch file is located in cloned voicecontrol package.
```
$ roslaunch voicecontrol turtlebot_voice_cmd.launch
```

Pocketsphinx takes a role of recognizing the user's speech. As you see below, once we launch the module and speak any commands, Pocketsphinx module detects and converts them to the text command.
 <!--- Following are the screenshots demonstrating the speech recognition engine recognizing 'left', 'forward', and echo capture of commands.  --->

<!---
![](https://github.com/SMARTlab-Purdue/ros-tutorial-voice/blob/master/images/voice1.png)
![](https://github.com/SMARTlab-Purdue/ros-tutorial-voice/blob/master/images/voice3.png)
--->

We can rostopic to see if the voice is recognized. This helps us to verify if the input voice is recognized.
Open another terminal to launch recognizer topic.
```
$ rostopic echo /recognizer/output
```
 
![](https://github.com/SMARTlab-Purdue/ros-tutorial-voice/blob/master/images/voice2.png)

Following are the list of commands the program understands
* forward
* left
* right
* back
* stop
* halt
* half speed
* full speed
* move one meter (Moves One meter forward)
* move two meters (Moves two meter forward)
* move three meters (Moves three meter forward)

## Testing using Gazebo simulator
In the previous step we tested if the speech is correctly recognized. In this step we will make gazebo follow the voice commands.
The next step is testing a speech recognizer in a Gazebo simulator. We are going to test driving the robot in a Gazebo simulator with the speech recognition engine mentioned above. Gazebo simulator is a useful tool for robotic experiment simulator and compatible with ROS. It offers physical simulation tools with its graphical user interface that provides various robotic platform 3D models and their features. A turtlebot is used for this example driving test in the simulator.

Let's start a gazebo simulator and voice command module for the turtlebot (In two different terminals).
```
$ roslaunch turtlebot_gazebo turtlebot_world.launch
```

Following screenshots demonstrate gazebo moving according to voice commands given.

<!---
1) Forward and Stop --->
![forward then stop](https://github.rcac.purdue.edu/ByungcheolMinGroup/ROS-tutorials/blob/master/images/Voice/voice4.png)
<!---
3) Backward
![backward](https://github.rcac.purdue.edu/ByungcheolMinGroup/ROS-tutorials/blob/master/images/Voice/voice5.png)
4) Left
![left](https://github.rcac.purdue.edu/ByungcheolMinGroup/ROS-tutorials/blob/master/images/Voice/voice6.png)
--->
