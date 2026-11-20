Order is very important when you're using the time module and the sleep() function, which is part of the time module. The sleep() function will make a program wait a specified number of seconds before continuing. You must always import the time module before you use the sleep() function. If you don't, Python won't be able to find the sleep() function and will be so confused that it will stop your program from running. This is why it's best to import any module you use at the top of your code. All of your import statements will be grouped together at the top of the program. For example, I usually include the lines of code to connect to Minecraft first, and then add the import time statement on the third line.

Here is an example of how to use the sleep() function:

```
time.sleep(5)
```

This line of code pauses your program for five seconds. You can use any number, including integers and floats, as the following example shows:

```
time.sleep(0.2)
```

When your program reaches this line of code, it will wait 0.2 seconds. Now that you can control the flow of time, you're ready for the next mission!

# MISSION #3: TELEPORTATION TOUR

The beauty of teleportation in Minecraft is that you can send your player anywhere. Using all the skills you've learned so far, you'll send your player on an automated tour of your entire Minecraft world!

In this mission, you'll practice changing the values of variables by modifying the code from Mission #1 (page 31) to teleport the player to several locations across the map. The player will teleport to one location, wait a few seconds, and then teleport to another location.

+   1. In IDLE, open the teleport.py program (page 34) by clicking File ▶ Open and selecting the file from your variables folder.

+   2. Save a copy of the program as tour.py in your variables folder.

+   3. Just after the code that connects your program to Minecraft, add import time

+   4. At the end of the program, add time.sleep(10).

+   5. Copy the lines with the x, y, and z variables and the setTilePos() function and paste them at the end of the program, so those lines appear twice.