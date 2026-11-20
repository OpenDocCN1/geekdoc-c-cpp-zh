In the last line of the while loop, the program asks for input from the user. If the user presses anything besides “y” in response, the loop will exit. The user can repeatedly press Y and y and Y, and each time the value of the coins variable will increase by 1.

Notice that the variable being checked, continueAnswer, is created before the loop starts. If it wasn’t, the program would display an error. That’s why the variable we use to test the condition must exist before we try to use it, and it must be True when the program reaches the while loop the first time; otherwise, the condition won’t be met, and the while loop’s body statement will never execute.

# MISSION #36: DIVING CONTEST

Let’s have some fun with while loops and the equal to (==) comparator. In this mission, you’ll create a mini-game in which the player dives underwater for as long as they can. The program will record how many seconds they stay underwater and display their score at the end of the program. To congratulate the player, the program will shower them with flowers if they stay underwater longer than 6 seconds.

Here is some code to get you started:

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import time

score = 0
pos = mc.player.getPos()
blockAbove = mc.getBlock(pos.x, pos.y + 2, pos.z)

# Add a while loop here
time.sleep(1)
pos = mc.player.getPos()
blockAbove = mc.getBlock(pos.x, pos.y + 2, pos.z)
score = score + 1
mc.postToChat("Current score: " + str(score))
mc.postToChat("Final score: " + str(score))

if score > 6:
    finalPos = mc.player.getPos()
    mc.setBlocks(finalPos.x - 5, 5, finalPos.y + 10, finalPos.z - 5,
                 finalPos.x + 5, finalPos.y + 10, finalPos.z + 5, 38)
```

Save the program as divingContest.py in your whileLoops folder. The score variable keeps track of how many seconds the player is underwater.

Run the code to see what happens. At the moment, the program isn’t complete: it only checks whether the player is underwater once and then finishes.