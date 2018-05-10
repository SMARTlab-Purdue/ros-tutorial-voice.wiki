The main idea behind this step is to acknowledge with a voice after the command is executed.

The main flow of this part (TTS module) is getting voice command from the user, recognizing it (recognizer.py), converting it into appropriate message (voice_cmd_vel.py), and responding to the executed command using TTS module (tts.py).
The TTS module is from IBM Watson team's open API. To use the API, we need the access token (config.yml). If this token is expired or not accessible, you have to create your own access code and password and edit 'config.yml' file in their webpage [IBM Watson](https://www.ibm.com/watson/developer/).

First, change the permission to the file and start tts module with the following command:
```
$ rosrun voicecontrol src/tts.py
```
Then, the class 'TtsWatsonRos' starts subscribing the topic 'voice_command' and waits for the message.
To test this module, let's publish any message to this topic.
```
rostopic pub /voice_command std_msgs/Bool true
```
With this command, we can publish a message 'true' with the Bool type to '/voice_command' topic. This topic receives 'true' or 'false' message, and makes different responses depending on the value of the data. 

Let's see how it works in detail. In the 'tts.py' file,
```
def listen():
    ttsWatsonRos = TtsWatsonRos()
    rospy.init_node('listener', anonymous=True)
    rospy.Subscriber("voice_command", Bool, ttsWatsonRos.playSound)
    print 'Ready to transform text into sound'
    # spin() simply keeps python from exiting until this node is stopped
    rospy.spin()
```
This process contains a subscriber with a topic 'voice_command' with a Bool type. And, once it gets any message, it executes 'playSound' function of the instance 'ttsWatsonRos' as a callback method.

See the callback function below,
```
class TtsWatsonRos:
   def playSound(self, data):
        if data.data == True:
            self.ttsWatson.play("Requested action executed")
        else:
            self.ttsWatson.play("No command to execute")
```
This function checks the value of data received and plays different message using the TTS module. 
Once the command is executed the program acknowledges by "Request action executed" voice.