(Figure 1-7) from true to false. Save the changes. Then go back to your Minecraft Tools folder and double-click Start_Server to start the server again. Now you'll be able to play offline.

![](bbox=[0.23, 0.13, 0.86, 0.5])

Figure 1-7: Change the highlighted setting from true to false.

# SWITCHING TO SURVIVAL MODE

I've set the default game mode for your Minecraft server to Creative Mode. This will make things easier for you when you're writing and running Python programs because you won't have to worry about the player losing health, getting hungry, or being attacked.

But you might want to test some programs in Survival Mode just for fun. It's easy to switch the server from Creative Mode to Survival Mode and back.

To switch the server from Creative Mode to Survival Mode, follow these steps:

+   1. Open the Minecraft Tools folder. Inside this folder open the server folder.
+   2. Find the server.properties file and open it with a text editor, such as Notepad.
+   3. In the file, find the line that says gamemode=1 and change it to gamemode=0, as shown in Figure 1-8.