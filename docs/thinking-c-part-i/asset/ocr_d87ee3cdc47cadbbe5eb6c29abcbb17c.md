called the return value of the function and you can think of the function name as a sort of outlet that produces the result of the function.

At this stage of thinking about programming, a function is used as a means of breaking a program into smaller pieces. This is especially important when a program becomes large. When a function is defined that does a specific task it is easier to debug that function then if it was a self-contained bit of code as opposed to a bit of code embedded in a larger program. The smaller and more well-defined the function is, the easier it will be to debug.

An important part of thinking about functions of a program is to consider the logical parts of the program. Consider the Tic-Tac-Toe program we presented earlier. We can see how that may be broken down into several smaller, special purpose functions. These smaller functions will be easier to understand and necessarily easier to debug.

In the Tic-Tac-Toe game, there were a sequence of activities that took place in order that the player is able to play the game. Let's recall those activities.

+   1) The game begins by displaying the title of the game and the the instructions for the game are displayed.
+   2) Display the playing board identifying each space on the board.
+   3) Start a playing loop
+   4) Ask the player for their move
+   5) Make sure the player's move is valid
+      a. Check to see if the player has won the game
+      b. Update board display
+      c. if invalidMove()
+         i. displaymessage()
+         ii. return to step 4
+   6) If the player has won the game, end the game and announce the player has won
+   7) If there is no move for the computer to make,
+      a. Game is a tie
+      b. End the game
+   8) The computer chooses a move
+      a. Update the board
+      b. Display the board
+   9) If the computer won the game,
+      a. announce that the computer has won the game