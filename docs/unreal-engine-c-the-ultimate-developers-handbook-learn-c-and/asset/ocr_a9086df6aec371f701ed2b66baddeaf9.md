```
FInputModeGameOnly InputModeGameOnly;
SetInputMode(InputModeGameOnly);
}
}
```

Notice that we made these functions and marked them with BlueprintNativeEvent . This means we can implement part of their functionality in C++ and part in Blueprints. For Blueprint Native Events, the function definition gets _Implementation added to its name. When calling the function in C++ however, you simply use the function name without this extra appendix. We will learn shortly how to implement additional functionality for these functions in Blueprints. This will come in handy when we want to define some of the functionality in Blueprints for showing and hiding the menu.

The first thing we do in DisplayPauseMenu_Implementation is to check to see if PauseMenu is valid. Then we set bPauseMenuVisible to true . We set the pause menu widget's Visibility to true. Then, we wish to prevent the player from controlling the Character, since the game will be paused. To do this, we use the function SetInputMode and feed in a struct of the type FInputModeGameAndUI . This struct , when passed into the SetInputMode function, will result in the input for the game responding first to the UI elements, giving the game functionality second priority. We then access the inherited Boolean variable bShowMouseCursor and set it to true. This results in the mouse cursor being visible, which we will want when the pause menu is visible.

Next, in RemovePauseMenu_Implementation , we make sure PauseMenu is valid, then we set bShowMouseCursor to false , as well as bPauseMenuVisible . Then we call SetInputMode , this time passing in a struct of type FInputModeGameOnly , which allows inputs to only control game elements. This should return the normal control over the Character to the player.

Now, in order to easily open or close the pause menu based on its current state, we will create a toggle function – a function that will