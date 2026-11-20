![](bbox=[0.1, 0.07, 0.65, 0.4])

Every time you pick up a bag your score increases by 1.

Bags of gold will appear at random locations on the grid.

Use the arrow keys to move the turtle to pick up as much gold as possible. Hurry! You only have 2 seconds to get to the bag.

The background image shows squares that the player can move to.

Figure 11-8: Help the turtle grab as many bags of gold as possible

> NOTE The grid is part of the background image, but we added the x- and y-coordinates in Figure 11-8 to help you understand the numbers used in the code. Refer to this figure to picture how the turtle and the bag of gold move.

Open the file GoldRush_Incomplete.sb from this chapter's folder. The folder also has the three images you'll need for this game. Follow the next four steps to walk through the application's code.

# Step 1: Startup Code

The startup file contains the program's main code, as shown in Listing 11-5. It prepares the game's user interface, registers the event handlers, and initializes the game's variables. The file also contains empty placeholders (not shown in Listing 11-5) for all the subroutines you'll add.

```
1 ' GoldRush_Incomplete.sb
2 GraphicsWindow.Title = "GOLD RUSH"
3 GraphicsWindow.CanResize = "False"
4 GraphicsWindow.Width = 480
5 GraphicsWindow.Height = 360
6
7 path = Program.Directory
8 grid = Shapes.AddImage(path + "\\Grid.png")
9 player = Shapes.AddImage(path + "\\Turtle.png")
10 gold = Shapes.AddImage(path + "\\Gold.png")
11
```