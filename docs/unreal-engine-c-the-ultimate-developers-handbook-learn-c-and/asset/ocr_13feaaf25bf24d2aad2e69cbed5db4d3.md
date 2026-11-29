We now understand that action and axis mappings are used to bind functionality to user input, and provide us with the convenience of allowing for multiple inputs to trigger the same mappings, as we saw when we mapped the left and the right SHIFT keys to the SHIFT_Key axis mapping. We saw that an action mapping has “one-off” functionality – a function call is made when an input is fired (a button is pressed or released) as opposed to axis mappings which result in continuous (per frame) behavior.

Now we will learn how to test our code from this section by setting the Default Pawn to the Pawn class we created, namely the FirstPawn .

# The Game Mode and the Default Pawn

The explanation for why we still get a Pawn spawning in our world lies in the Game Mode .

# Setting the Game Mode in Project Settings

If you go back to Project Settings , which you should still have open in its own tab (if you closed it, re-open it with Edit -> Project Settings ), and in the left column, search for Maps and Modes , you will see the following:

![](bbox=[0.33, 0.59, 0.73, 0.665])

Figure 6.11: The Default Game Mode

This results in the FirstGame.GameMode class being selected as the Default Game Mode for the game. Now maneuver back to Visual Studio, and in the Solution Explorer, go to Games -> FirstGame -> Source -> FirstGame -> FirstGameGameMode.cpp . Alternatively, you could simply search for FirstGameGameMode.cpp in the Search Bar . Double-click on FirstGameGameMode.cpp . You will see code in this file inside the constructor which has to do with setting the Default Pawn class for the game.

# Setting the Default Pawn Class for the Game