This part of the tutorial guides you to add your own commands other than the ones that are listed in this tutorial.

1. **Creating Corpus File:** In the corpus file (/demo/voice_cmd.corpus) list all the commands you want to add. 
2. **Creating Language Model and Dictionary Files:** To create these files visit the <a href="http://www.speech.cs.cmu.edu/tools/lmtool-new.html">QUICKLM page.</a> Upload your corpus file (created in step 1). The software automatically creates the language model(.lm) and dictionary files(.dic).
3. **Change Your Launch Files:** In your launch files (/demos/voice_cmd.launch) specify the paths to the language model (/demos/voice_cmd2.lm) and dictionary files(/demos/voice_cmd2.dic) that are created in step 2.
4. **Adding logic:** The above three steps allows the program to identify the input commands. Once identified we need to add logic for actions to be performed. The logic needs to be added in voice_cmd_vel.py (src/voice_cmd_vel.py) file.