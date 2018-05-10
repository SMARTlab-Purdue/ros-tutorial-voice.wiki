* When ROS cannot find a package in your catkin_ws/src folder, update your 'setup.sh' file using the following command:
```
source ~/catkin_ws/devel/setup.sh
```

* If TTS module is not working, the access token might be expired. You should get the new access code and password to move forward. [IBM Watson](https://www.ibm.com/watson/developer/)

When your account is registered as a developer, you should see the user code and password in the account management page.

_config.yml_
```
url: https://stream.watsonplatform.net/text-to-speech/api
#Change user id and password as needed
user: YOUR ACCESS CODE
password: YOUR ACCESS PASSWORD
chunk: 2048 # chunk in byte to send to pyaudio to create the sound (reponse from watson is streamed) ** don't touch if you don't know what you do **
voice: en-US_MichaelVoice # voices can be found here: https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/text-to-speech/using.shtml#voices
```