To complete this program, you’ll need to add an if statement to check whether the user has input Y in response to the question. You can add that logic to the game at ➊. Remember that the user’s response is stored in the answer variable, so your if statement should check the answer variable. After you add your if statement, the program should only run the last three lines of code when the player inputs Y. To do this, you must indent these lines four spaces.

Keep in mind that the very last argument of the setBlocks() function should be the block type you want to set. Here, the last argument is 0, the block type for air. In other words, the crater is created using setBlocks() to set the blocks to air. By making it look like all the blocks around the player have been destroyed, by adding and subtracting 1 to the values of pos.x, pos.y, and pos.z, the code places air blocks around the player’s position as a 3 by 3 cube. This is the crater.

After you’ve made the changes to the program, save it and run it. The question Create a crater? Y/N will appear in the Python shell. Enter either Y or N. Make sure the Y is a capital letter, or the program won’t work properly. When the user enters Y, a crater will appear, as shown in Figure 6-1.

![](bbox=[0.23, 0.4, 0.9, 0.68])

Figure 6-1: Boom! There’s a crater around me.

**BONUS OBJECTIVE: BUILD A HOUSE**

What else can you make this program do? Try changing the program to build a house around the player instead of creating a crater.