
# Installation of relevant dependencies/packages
## Installing required dependencies.
* ROS (indigo or kinetic): For the detailed instruction, follow this link [ROS Installation] (http://wiki.ros.org/indigo/Installation/Ubuntu)

* Python 2.7: Use the command below to check your Python version
```
python -V
```
* To implement this tutorial the user needs to install the packages listed below:

<b> gstreamer0.10-pocketsphinx </b>
```
sudo apt-get install gstreamer0.10-pocketsphinx
```
<b> python-gst0.10 </b>
```
sudo apt-get install python-gst0.10
```
<b> gstreamer0.10-gconf </b>
```
sudo apt-get install gstreamer0.10-gconf
```
<b> portaudio19-dev </b>
```
sudo apt-get install portaudio19-dev
```
<b> turtlebot simulator </b>
```
sudo apt-get install ros-indigo-turtlebot-simulator
```
## Cloning required code
simple ROS wrapper for using Pocketsphinx (via gstreamer) with ROS. Under your ~/catkin_ws/src folder, clone Pocketsphinx git repo using the following command:
```
$ git clone https://github.com/mikeferguson/pocketsphinx.git
```

Then, clone the voice control repo of this tutorial. Voice control is wrapper class that uses IBM TTY module and pocketsphinx.
```
$ git clone https://github.rcac.purdue.edu/ByungcheolMinGroup/RosVoiceControl_V1.git
```

Once, Cloned all the required repositories let's make sure all the packages are compiled without any error. Navigate to catkin workspace (~/catkin_ws) and run the following command:

```
$ catkin_make
```
All the files should be compiled without errors. catkin_make is a convenience tool for building code in a catkin workspace.
