As a program Tic-Tac-Toe is more difficult then what you've seen so far. In the earlier discussion we used Tic-Tac-Toe to show some examples of if-sentences. Now we will tackle the whole program. There are still some things that you can learn to make a simpler program for the game. For now, though we will stick with what we know.

Whenever we write a program, we try to think about the program as a series of steps or parts. In the Tic-Tac-Toe game, one person usually takes the first move and the other person usually takes the next move and so on. In our case since the computer will be the opponent, it will always be the computer that takes the second move of each pair of moves. The following outline describes the steps of the game.

+   1) Game welcome
+   2) Game instructions
+   3) Repeat the following steps until there is a winner or until the game is tied
+      a. The player takes a move
+      b. The computer makes sure the move is a valid move
+      c. The computer checks to see if the player has won
+      d. If the player has won, skip the rest of the body of the loop because the game is over
+      e. If the game is a tie, skip the rest of the body of the loop because the game is over
+      f. The computer takes a move
+      g. The computer checks to see if the opponent has won
+      h. If the opponent has won the skip the rest of the body of the loop because the game is over
+      i. If the game is a tie, skip the rest of the body of the loop because the game is over
+   4) Announce the winner of the game

This outline represents the steps of the game and also the steps of the program that will implement the game. This step-by-step outline is called an **algorithm**. Algorithms are very important to computer scientists. The fundamental job of the computer scientist is to write algorithms and show that they do what they are supposed to do).

In step 1, we welcome the player to the game and in step 2 we tell the player what to do in order to take a move in the game.