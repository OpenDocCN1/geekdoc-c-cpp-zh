**TRY IT OUT 10-3**

Play the Pepper Dare game several times to understand how it works. Come up with some ideas to improve it, and then try to implement those ideas.

# # Divide and Conquer: Create a Dragon Game

The previous example showed you how subroutines can add structure and clarity to your programs. You break your program into smaller pieces and tackle them one at a time. Although every problem is different and there’s no one size fits all solution, we recommend a few ways to think through any problem.

First, spend some time trying to fully understand the problem. You wouldn’t dive into a pool without looking at it first, right? (What if it was filled with pudding?) When you have a good idea of the problem you need to solve, plan a general solution. Then divide it into major tasks. As the solution planner, you decide what those tasks are. There’s no right or wrong answer; with practice you’ll get better at making these choices. But if you start with the general solution and break it down into smaller tasks, the logic of your program will be in good shape.

To show you this problem-solving strategy, let’s make the dragon game shown in Figure 10-6.

![](bbox=[0.1, 0.5, 0.85, 0.72])

Figure 10-6: The dragon game's user interface

In this game, you control the knight, and it’s your job to slay the dragon. On the screen you can see which variables we’ll display to keep score and where the player makes a choice of three actions to play.

When the game starts, Good Knight is on the right, some distance from Draggy the dragon. Good Knight has a bow and some arrows, and his shield has a certain strength level (the program picks these values at random). The knight makes the first move. He can move 1 step forward, shoot an arrow at the dragon, or stab the dragon with his sword (but only if he’s 1