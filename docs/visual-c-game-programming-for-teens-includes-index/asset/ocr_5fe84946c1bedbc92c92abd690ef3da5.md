# Incorporating Script Into the Engine

The great thing about the source code for the dungeon crawler is that all of the “big pieces” are in classes that are initialized in Form1_Load(). Furthermore, all of the real work is being done in the doUpdate() function, which calls doScrolling(), doMonsters(), doHero(), etc. This is a very clean way to build a game, because it is easy to add new things to it, and we can see easily what’s happening in this game at a glance without wading through hundreds of lines of code muddying up these main functions. The way this code is structured also makes it possible to script much of it with Lua.

In order to give the script something to work on, we have to call a function in the script file. When a script is opened, if there is no function, then it is simply parsed and no more processing takes place. You can continue to use the script global variables but no work takes place in the script unless you tell it to do something from the C# game code. In our Form1_Load() source code, we have a function called doUpdate() that does timing, calls all of the update functions, displays info on the screen, etc.—in other words, this is our workhorse function, the core loop of the game. We’re going to plug the Lua update into the game loop along with the other “do” functions.

# Hint

> The script.lua file must be in the \bin\Debug folder just like bitmap files and other assets.

All of the components of the game can be selectively loaded with script functions, and almost total control is given to the script to override what happens in the default C# code (in Form1_Load() and doUpdate()). Let’s briefly review the properties available. Note that most are all read-only properties. Making changes to them does not affect the game, as they are just intended to supply information to the script. The exception is Scroll1X and Scroll1Y, which are both sent to the script and back to C#, so you can change the player’s current location in the world with these properties. Open the final project to see these script functions in action.

+   - WindowTitle
+   - Scroll1X