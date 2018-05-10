You should simultaneously run all of the modules used the previous steps.

 Once the voice command is executed, the program will speak the follow-up response (e.g. "Requested action executed" or "No command to execute").

The available commands are:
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

As a wrapper of Pocketsphinx module, the 'recognizer.py' file handles the conversion of the command from the voice to the text.

_recognizer.py_
* recognizer/output topic: publishes a command status to a subscriber in voice_cmd_vel.py
* recognizer/start service: starts the recognizer
* recognizer/stop service: stops the recognizer

```
class recognizer(object):
   def __init__(self): # this function starts a ros node with the name "recognizer" and initialize the peripheral device like a mic.
        ...
        # Use Publisher '/~output' topic
        self.pub = rospy.Publisher('~output', String)
        rospy.Service("~start", Empty, self.start)
        rospy.Service("~stop", Empty, self.start)
        ...
```

Class recognizer uses the topic 'recognizer/output' for the output of the command. When the output message published, the voice_cmd_vel gets the control of the robot. the  The omitted codes here are not relevant with this instruction.

_voice_cmd_vel.py_
* cmd_vel topic: Publishs the velocity message to the turtlebot in a Gazebo simulator
* voice_command topic: 
* recognizer/output: Subscribes the command status message coming from the recognizer.py

```
class voice_cmd_vel:
   def __init__(self):
        ...
        # publish to cmd_vel & voice_command messages, and subscribe to speech output
        self.pub_vel = rospy.Publisher('cmd_vel', Twist)
        self.pub_bool = rospy.Publisher('voice_command', Bool)
        rospy.Subscriber('recognizer/output', String, self.speechCb)
        ...

     def speechCb(self, speech_msg):
        rospy.loginfo(speech_msg.data)

        if speech_msg.data.find("full speed") > -1:
            if self.speed == 0.2:
                self.twist_msg.linear.x = self.twist_msg.linear.x*2
                self.twist_msg.angular.z = self.twist_msg.angular.z*2
                self.speed = 0.4
        if speech_msg.data.find("half speed") > -1:
            if self.speed == 0.4:
                self.twist_msg.linear.x = self.twist_msg.linear.x/2
                self.twist_msg.angular.z = self.twist_msg.angular.z/2
                self.speed = 0.2

        if speech_msg.data.find("forward") > -1:    
            self.twist_msg.linear.x = self.speed
            self.twist_msg.angular.z = 0
        elif speech_msg.data.find("left") > -1:
		self.twist_msg.linear.x = 0
                self.twist_msg.angular.z = self.speed*2
        elif speech_msg.data.find("right") > -1:   
		self.twist_msg.linear.x = 0         
                self.twist_msg.angular.z = -self.speed*2
        elif speech_msg.data.find("back") > -1:
            self.twist_msg.linear.x = -self.speed
            self.twist_msg.angular.z = 0
        elif speech_msg.data.find("stop") > -1 or speech_msg.data.find("halt") > -1:          
            self.twist_msg = Twist()
        
        self.pub_vel.publish(self.twist_msg)
        self.bool_msg.data = True
        self.pub_bool.publish(self.bool_msg)
```
This class subscribes the output of recognizer.py with String type and publishes two different messages, 'cmd_vel' to control the turtle bot and 'voice_command' to transfer the result of the command to 'tts.py' file. This file subscribes 'voice_command' topic that is published by 'voice_cmd_vel.py'. And, depending on the content of the message (True or False), it speaks differently.

As you can see we are defining angular velocities for robot to perform the action. We can get as creative as we want. For example, we can make robot perform various shapes etc.,
