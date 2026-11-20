Open the file RockPaper_Incomplete.sb from this chapter's folder and follow along. The folder includes all the images you need for this game.

# Step 1: Game Setup

The startup file, shown in Listing 14-4, contains the main part of the game. It also contains empty placeholders for all the subroutines you need to add.

```
' RockPaper_Incomplete.sb
GraphicsWindow.Title = "Rock, Paper, Scissors"
GraphicsWindow.CanResize = "False"
GraphicsWindow.Width = 480
GraphicsWindow.Height = 360

path = Program.Directory
GraphicsWindow.DrawImage(path + "\\Bkgnd.png", 0, 0)
choice1 = 0 ' 0 = Unknown; 1 = Rock; 2 = Paper; 3 = Scissors
GraphicsWindow.MouseDown = OnMouseDown

While ("True") ' Loops forever
    If (choice1 <> 0) Then ' If player made a choice
        If choice1 = path + "\\#3.png" ' Clears last result
            BlankImage.DrawImage(BlankImg, 115, 310)
        choice2 = Math.GetRandomNumber(3) ' 1 to 3
        SwitchImages() ' Shows player and computer choices
        ShowWinner() ' Shows image for the result
        choice1 = 0 ' Ready for another round
    EndIf
    Program.Delay(10) ' Waits a little, then checks again
EndWhile
```

# Listing 14-4: Setting up the window and choice

If you run the program now, all you'll see is the background image because you haven't created any of the subroutines yet. You'll get there, but first let's check out the setup and main loop of the game. First, the size of the graphics window is set, and the background image is drawn (lines 2–8). The variable choice1 holds the player's choice: 0 means unknown, 1 means rock, 2 means paper, and 3 means scissors. To start, we set choice1 to 0, because the player hasn't made a choice yet (line 9). Then we register a handler for the MouseDown event to be able to find out when the player clicks one of the three buttons (line 10). Then the game's main loop starts (lines 12–22).

The loop continuously checks the value of choice1. As you'll see in a moment, this variable is changed by the OnMouseDown() subroutine when the player makes a choice. If choice1 is 0, the loop waits for 10 milliseconds (line 21) and checks again. Using a loop makes the program wait for choice1 to become a value other than 0 (this is called polling; it's similar to when asking "Are we there yet?" during a long trip). When choice1 becomes a value other than 0 (line 13), the body of the If block is executed (lines 14–19). We draw image #3 to show a blank result (lines 14–15). Next, we set the computer's choice, choice2, to a random value between 1 and 3 (line 16). Then we call SwitchImages() to show the images that correspond to choice1