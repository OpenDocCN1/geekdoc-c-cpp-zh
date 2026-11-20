
![](img/4f18c322037ed1f8f46837dd6e5e99d0_171_0.png)

Every time you pick up a bag your score increases by 1.

Bags of gold will appear at random locations on the grid.

Use the arrow keys to move the turtle to pick up as much gold as possible. Hurry! You only have 2 seconds to get to the bag.

The background image shows squares that the player can move to.

Figure 11-8: Help the turtle grab as many bags of gold as possible

> NOTE The grid is part of the background image, but we added the x- and y-coordinates in Figure 11-8 to help you understand the numbers used in the code. Refer to this figure to picture how the turtle and the bag of gold move.

Open the file GoldRush_Incomplete.sb from this chapter's folder. The folder also has the three images you'll need for this game. Follow the next four steps to walk through the application's code.

### Step 1: Startup Code

The startup file contains the program's main code, as shown in Listing 11-5. It prepares the game's user interface, registers the event handlers, and initializes the game's variables. The file also contains empty placeholders (not shown in Listing 11-5) for all the subroutines you'll add.

```
' GoldRush_Incomplete.sb
GraphicsWindow.Title = "GOLD RUSH"
GraphicsWindow.CanResize = "False"
GraphicsWindow.Width = 480
GraphicsWindow.Height = 360

path = Program.Directory
grid = Shapes.AddImage(path + "\\Grid.png")
player = Shapes.AddImage(path + "\\Turtle.png")
gold = Shapes.AddImage(path + "\\Gold.png")

' Places the player (turtle) near the middle
XP = 4 ' X-position (from 0 to 7)
YP = 3 ' Y-position (from 0 to 5)
Shapes.Move(player, XP * 60, YP * 60)

' Creates the score text shape (over a black rectangle)
GraphicsWindow.BrushColor = "Black"
Shapes.AddRectangle(90, 20)
GraphicsWindow.FontSize = 14
GraphicsWindow.BrushColor = "Red"
scoreID = Shapes.AddText("Score: 0") ' For now

' Registers two event handlers
GraphicsWindow.KeyDown = OnKeyDown
Timer.Tick = OnTick

' Initializes variables
Timer.Interval = 2000 ' Ticks every 2 sec
score = 0 ' Keeps track of player's score
bagCount = 0 ' Counts how many bags so far
```

### Listing 11-5: Setting up the Gold Rush game

Lines 2–5 set the size of the graphics window to match the size of the background image (grid.png). Lines 7–10 use the Shapes object to load the three images (the background grid, the turtle, and the bag of gold) and save the returned identifiers. You’ll need the identifiers to move the turtle and the bag of gold later. Lines 13–15 place the turtle near the middle of the grid. Note that each square on the grid is 60×60 pixels.

Lines 18–22 create the text shape you’ll use to display the player’s score. The screen is displayed in red on a black background in the upper-left corner of the screen (see Figure 11-8). Lines 25–26 register two event handlers. The OnKeyDown handler checks the arrow keys and then moves the turtle as the player controls it. The OnTick handler handles the Timer object’s Tick event to limit the player’s time to reach each bag. Line 29 sets the timer interval to 2 seconds (2,000 milliseconds), telling the Timer object to raise a Tick event every 2 seconds. Then the code initializes the two variables score and bagCount to 0: score keeps track of the player’s score (line 30), and bagCount keeps track of how many bags have appeared so far (line 31).

Run the code; you should see the turtle in the middle of the grid, the bag of gold in the upper-left square of the grid, and the score text showing 0.

### Step 2: Moving the Turtle

To move the turtle when the player presses the arrow keys, add the code in Listing 11-6:

```
Sub OnKeyDown
  key = GraphicsWindow.LastKey
  If (key = "Up") And (YP > 0) Then
    YP = YP - 1
  ElseIf (key = "Down") And (YP < 5) Then
    YP = YP + 1
  ElseIf (Key = "Left") And (XP > 0) Then
    XP = XP - 1
  ElseIf (Key = "Right") And (XP < 7) Then
    XP = XP + 1
  EndIf
  Shapes.Move(player, XP * 60, YP * 60)
  CheckTouch() ' Checks if the player touched the bag
EndSub
```

### Listing 11-6: Moving the turtle as the player presses the arrow keys

The grid has eight horizontal and six vertical squares. Squares in the horizontal direction are numbered 0 to 7, and squares in the vertical direction are numbered 0 to 5. That means the XP variable (the player's x-position) takes any value between 0 and 7, and the YP variable (the player's y-position) takes any value between 0 and 5. The OnKeyDown subroutine uses an If/ElseIf ladder to check whether the pressed key is one of the four arrow keys. If one of the arrow keys is pressed while the turtle is in the graphics window, the subroutine adjusts XP or YP according to the pressed arrow key.

For example, lines 3 and 4 check if the player pressed the up arrow, and if the turtle hasn't reached the top edge yet, the turtle moves up one square. You can find the exact location on the grid (in pixels) by multiplying the square's number by 60 (because each square is 60 pixels), which is what line 12 does. The code then calls the CheckTouch() subroutine to check if the player touched the bag of gold.

Run the application again to check the code you just added. You should be able to move the turtle over the square grid using the arrow keys on the keyboard. It's alive!

### Step 3: Move the Bag of Gold

Now you'll add the OnTick handler to create a time limit and the code for moving the bag of gold to a new spot. Add the subroutine in Listing 11-7 to your program:

```
Sub OnTick ' Timer expires
  NewRound()
EndSub
```

### Listing 11-7: The OnTick subroutine

As mentioned earlier, the bag of gold appears at a random location and gives the player 2 seconds to grab it. If the timer expires, the player loses, because they didn't grab the bag in time. In this case, the OnTick handler calls the NewRound() subroutine (line 2) to start another round of the game. The NewRound() subroutine is shown in Listing 11-8. Add it to your program.

```
Sub NewRound
  bagCount = bagCount + 1
  If (bagCount < 20) Then
    XG = Math.GetRandomNumber(8) - 1   ' From 0 to 7
    YG = Math.GetRandomNumber(6) - 1   ' From 0 to 5
    Shapes.Move(gold, XG * 60, YG * 60)
    CheckTouch()
  Else
    Shapes.Remove(gold)   ' Deletes the gold bag shape
    GraphicsWindow.KeyDown = OnGameOver   ' Do nothing
    Timer.Tick = OnGameOver   ' Do nothing
  EndIf
EndSub
```

### Listing 11-8: Starting a new round when the timer expires

The NewRound subroutine starts by increasing bagCount by 1 (line 2); bagCount just counts how many bags have appeared so far. The plan is to show a total of 20 bags to the player. If 20 total bags have not been shown (line 3), the subroutine selects a random position for the bag (lines 4–5) and then moves the bag to that location in the graphics window (line 6). We use the variables XG and YG (for the x- and y-positions of the bag of gold) in the CheckTouch() subroutine. After moving the bag, the code calls CheckTouch() to see if the bag was placed right on top of the player (line 7)—how lucky! If bagCount is more than 20 (line 8), we delete the gold bag shape (line 9) and register the OnGameOver handler, which is a subroutine with no statements, for both the KeyDown and the Tick events to end the game. Then when the player presses the arrow keys or when the timer expires after bag 20 has appeared, nothing happens. Of course, this might surprise the user. There are other ways to end the game, but we’ll leave this to your imagination if you want to change it later.

```
Sub OnGameOver
EndSub
```

### Listing 11-9. The OnGameOver subroutine

If you run the game at this point, the bag of gold should move to random positions on the grid every 2 seconds. You can still move the turtle with the arrows. After 20 bags have appeared, the bag of gold disappears, and the arrow keys will no longer move the turtle. As you test this game, you might decide to give the user more time to pick up the bag or to remove the lucky feature where a bag could appear right on top of the player. Play around with this code until you think your game is fun to play.
