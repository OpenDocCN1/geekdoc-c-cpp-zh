
In this book, we'll start the name of a subroutine with a capital letter. We'll also write all the subroutines at the bottom of every main program. We recommend you follow the same practice in your own programs: it'll help keep you organized!

## Subroutine Input and Output

You can think of a subroutine as a small program that provides a service to the main program. When the main program needs that service, it prepares the inputs that the subroutine needs and then calls the subroutine to start its job. The subroutine runs, saves its output(s) in some variables, and returns to the main program. When the main program continues, it looks at any new information from the subroutine and then uses that data to decide what to do next.

Small Basic doesn't let you pass arguments to subroutines between parentheses (like you do with an object method, such as the DrawLine() method of GraphicsWindow). And it doesn't define subroutines that directly return a value (like the Math.Round() method) does. So you need to use variables to pass data between the main program and your subroutines. Let's see how it works.

Great news! You inherited some land (Figure 10-3) from Uncle Moneybags. But you need to know the area of the land before you can sell it. The figure also shows Heron's formula, which computes the area of a triangle given the lengths of its three sides. Don't worry if you're not familiar with this formula; you don't need to fully understand something in order to use it (or most people wouldn't be allowed to use the toilet).

![](img/4f18c322037ed1f8f46837dd6e5e99d0_146_0.png)

Figure 10-3: Calculating the area of the piece of land you inherited

Because the land is made up of two triangles, you can compute the area of these triangles and then add them together. Follow Listing 10-3 and note how we put the code for calculating the triangle's area (Heron's formula) in a subroutine.

```
1 ' LandArea.sb
2 ' Calculates the area of the first triangle
3 side1 = 7
4 side2 = 20.6
5 side3 = 25
6 TriangleArea()
7 totalArea = area ' Saves the result from the subroutine call
8
9 ' Calculates the area of the second triangle
10 side1 = 30
11 side2 = 14
12 side3 = 22.3
13 TriangleArea()
14 totalArea = totalArea + area ' Adds the new area
15
16 totalArea = Math.Round(totalArea * 100) / 100 ' Rounds the answer
17 TextWindow.WriteLine("Area = " + totalArea + " square meters")
18
19 ' Subroutine: computes the area of a triangle given its three sides
20 ' Inputs: side1, side2, and side3; the length of the three sides
21 ' Outputs: area; the area of the triangle
22 ' Temporary variables: s; the semiperimeter
23 Sub TriangleArea
24   s = 0.5 * (side1 + side2 + side3)
25   area = Math.SquareRoot(s * (s - side1) * (s - side2) * (s - side3))
26 EndSub
```

## Listing 10-3: Calling a subroutine multiple times

Here's the output of this program:

```
Area = 208.63 square meters
```

The main program sets the lengths of the three sides of the first triangle (lines 3–5) and then calls the TriangleArea() subroutine (line 6). The subroutine (lines 23–26) saves the computed area in a variable named area. After the subroutine call, the main program stores this first area in the totalArea variable (line 17). Then the main program sets the values to compute the area of the second triangle (lines 10–12) and calls the subroutine again (line 13). When the subroutine ends, the main program adds the new area to totalArea (line 14). The main program then rounds the answer (line 16) and displays it (line 17).

The TriangleArea() subroutine uses a temporary variable named s to store the semiperimeter, the perimeter of the current shape (line 24). Note how this variable is used to compute the area in line 25. This variable isn't intended to be used by the main program, which just cares about the area variable. But the main program knows about it (for example, it can display the variable). Because your subroutines can change variables that belong to the main program, be sure to name your variables carefully and clearly. For example, if the s variable seems confusing, rename it to semiperimeter so you'll remember what it does.

## TRY IT OUT 10-2

Uncle Moneybags left you another piece of land (Figure 10-4)! Update the program in Listing 10-3 to compute its area (all dimensions are in meters).

![](img/4f18c322037ed1f8f46837dd6e5e99d0_148_0.png)

Figure 10-4: Your new piece of land

## Nesting Subroutines

If your chore is to clean the house, you might get help by making a deal with your sister to clean the windows and asking your dog to clean the floor under the table. Similarly, a subroutine might call other subroutines to help it do part of a larger job. In Figure 10-5, the main program calls a subroutine, SubA(), which then calls another subroutine, SubC(). Subroutines called from other subroutines are nested subroutines.

![](img/4f18c322037ed1f8f46837dd6e5e99d0_148_1.png)

Figure 10-5: Illustrating nested subroutines

> NOTE If your program contains many subroutines, you can place these subroutines at the end of your program in any order you like. For example, it doesn't matter if you put the code for SubA() before or after SubB(). What matters is the order in which you call these subroutines, not where you place them in your code!

To try out this concept, you'll play against the computer in Pepper Dare, an exciting game of chance. When the game starts, the player is handed 10 imaginary cards face down. One of those cards has a jalapeño pepper on it; the rest are blank. The player picks a card and hopes for a blank one. If the player picks the card with the jalapeño, the player has to eat a hot pepper and the computer wins! If the player doesn't get the pepper card, the computer takes a turn. The game ends when either the player or computer eats the pepper and runs for a drink of water. Enter the main program in Listing 10-4 into Small Basic. You'll add the subroutines in a moment.

```
' PepperDare.sb
player = 1 ' 1 for player, 2 for computer
pepper = Math.GetRandomNumber(10) ' Which card has the pepper

Again:
' Pick() ' Updates the two variables: card and name
If (card = pepper) Then
TextWindow.WriteLine("Hot tamale, it's a pepper! ")
TextWindow.WriteLine(name + " wins!")
Goto Again
Else
TextWindow.WriteLine("The card is blank. ")
TextWindow.WriteLine("You put it back in and shuffle the deck. ")
TextWindow.WriteLine("")
player = 3 - player ' Switches the player
Goto Again
EndIf
```

## Listing 10-4: Setting up Pepper Dare

The game starts by setting the player variable to 1 to give you the first turn (line 2). It then randomly picks 1 of the 10 cards to be the card that has the jalapeño pepper (line 3). Then it starts a loop (lines 5–17) to take turns. In each round, the game picks one card at random for the player (or the computer) by calling the Pick() subroutine (line 6). If the picked card has a pepper on it (line 7), the game displays the winner's name (line 9). Otherwise, it displays "The card is blank. You put it back in and shuffle the deck." (lines 12–13) to indicate that the player (or the computer) picked a blank card. The game then switches to the next player (line 15) and goes back to start a new round (line 16). This is how the statement on line 12 works: if player is 1 (you, the user), then 3 – 1 is 2 (switching to the computer's turn), and if player is 2 (the computer), then 3 – 2 is 1 (switching back to the user's turn). Next, you'll add the Pick() subroutine in Listing 10-5 to the bottom of your program:

```
1 Sub Pick
2 If (player = 1) Then
3 name = "The computer"
4 TextWindow.WriteLine("Your turn. Pick a card.")
5 Else
6 name = "The player"
7 TextWindow.WriteLine("The computer picks a card.")
8 TextWindow.WriteLine("")
9 EndIf
10 TextWindow.Write("Press any key...")
11 TextWindow.PauseWithoutMessage()
12 TextWindow.WriteLine("")
13
14 card = Math.GetRandomNumber(10) ' Picks a random card
15 Animate() ' Animates the delay in picking a card
16 EndSub
```

## Listing 10-5: The Pick() subroutine for Pepper Dare

The subroutine starts by checking the current player (either you or the computer) and then sets the name variable (lines 5 and 6). Next, it asks you to press any key to have you or the computer pick a card (lines 10–12). Then it randomly picks a card (line 14) and calls the nested Animate() subroutine to animate an arrow in the text window.

Now add the Animate() subroutine in Listing 10-6 to the bottom of your program:

```
1 Sub Animate
2 For N = 1 To card
3 TextWindow.Write("")
4 Program.Delay(100)
5 EndFor
6 TextWindow.Write("-> ")
7 EndSub
```

## Listing 10-6: Subroutine to animate the delay

Don't worry about the For loop here. You'll learn about it in depth in Chapter 13. For now, this code just slowly prints a variable-length arrow. Here is a sample run of the completed Pepper Dare program:

```
Your turn. Pick a card.
Press any key...
----> The card is blank. You put it back in and shuffle the deck.

The computer picks a card.
[Press any key...]
-------> The card is blank. You put it back in and shuffle the deck.

Your turn. Pick a card.
[Press any key...]
--------> Hot tamale, it's a pepper! The computer wins!
```

> NOTE Not only can a subroutine call other subroutines, but it can also call itself (this is called recursion)! See the online resources to learn more.
