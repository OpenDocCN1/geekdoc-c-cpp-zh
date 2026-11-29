
Another situation that will arise in the Tic-Tac-Toe game is when we learn that one of the players has won the game. There is no reason to execute the other player's code – we can skip it.

Let's suppose that the program checks to see if the player has won. Then we do not need to execute the code for the opponent. We can accomplish this with the following code.

```
while (true)
{
  ... Tic-Tac-Toe code

  if (playerWins) continue;
  ... Rest of Tic-Tac-Toe code to allow the opponent to
  move
}
```

In this case, the continue sentence causes the program to “jump” to the end of the loop and then begin the loop again.

## Loop Exercises

For each of the following, write the loop-sentence as specified.

- 1) Write a for-loop sentence that counts from 1 to 100 in increments of 1.
- 2) Write a for-loop sentence that counts from 1 to 100 in increments of 10.
- 3) Write a for-loop sentence that counts backwards from 100 to 1 by increments of 3.14.
- 4) Write a while loop that ends when the variable end-of-loop becomes true.
- 5) Consider a container that will hold 3.4 gallons of water. The container is filled approximately .1 gallons each minute. Write a loop that will fill the container with water and stop when the container is filled with 3.4 gallons of water.
- 6) Write a loop that will read 15 values and compute the sum of these values.
- 7) Write a loop that will read values until a value of 999 is input by the user.

Let's continue with the Tic-Tac-Toe example we began earlier.

As a program Tic-Tac-Toe is more difficult than what you've seen so far. In the earlier discussion we used Tic-Tac-Toe to show some examples of if-sentences. Now we will tackle the whole program. There are still some things that you can learn to make a simpler program for the game. For now, though we will stick with what we know.

Whenever we write a program, we try to think about the program as a series of steps or parts. In the Tic-Tac-Toe game, one person usually takes the first move and the other person usually takes the next move and so on. In our case since the computer will be the opponent, it will always be the computer that takes the second move of each pair of moves. The following outline describes the steps of the game.

- 1) Game welcome
- 2) Game instructions
- 3) Repeat the following steps until there is a winner or until the game is tied
  - a. The player takes a move
  - b. The computer makes sure the move is a valid move
  - c. The computer checks to see if the player has won
  - d. If the player has won, skip the rest of the body of the loop because the game is over
  - e. If the game is a tie, skip the rest of the body of the loop because the game is over
  - f. The computer takes a move
  - g. The computer checks to see if the opponent has won
  - h. If the opponent has won, skip the rest of the body of the loop because the game is over
  - i. If the game is a tie, skip the rest of the body of the loop because the game is over
- 4) Announce the winner of the game

This outline represents the steps of the game and also the steps of the program that will implement the game. This step-by-step outline is called an **algorithm**. Algorithms are very important to computer scientists. The fundamental job of the computer scientist is to write algorithms and show that they do what they are supposed to do.

In step 1, we welcome the player to the game and in step 2 we tell the player what to do in order to take a move in the game.

## Step 1) Welcome and Step 2) Instructions

Output: Welcome to the game of Tic-Tac-Toe. You will be playing against the computer. You will take the first move in the game. To take a move you will select a cell in which to move. Cells are numbered from 1 to 9, from the top left, to the bottom right, as shown in the diagram below.

![](img/e9fd533c0546735e7c902de7b7a8f521_87_0.png)

You can only select a cell in which to move if the cell has not already been selected. Once you select your move the computer will check your move to see if you won the game or tied the game. If the game is won or tied, the game is over and the winner of tic will be announced. Otherwise the opponent will select their move. In this case the opponent is the computer.

Of course the greeting and the instructions will be displayed as a series of cout statements as follows.

```
cout << "Welcome to the game of Tic-Tac-Toe.\n";
cout << "You will be playing against the computer. You will\n";
cout << " take the first move in the game. To take a move you\n";
cout << " will select a cell in which to move.";
cout << " Cells are numbered from 1 to 9, from the top left, to\n";
cout << " the bottom right, as shown in the diagram below.\n";
cout << " Facsimile of board here \n";
cout << " You can only select a cell in which to move if the\n";
cout << " cell has not already been selected. Once you select your\n";
cout << " move the computer will check your move to see if you\n";
cout << " won; the game is tied; or the game is over. If the game is won or\n";
cout << " tied, the game is over and the winner of tic will be\n";
cout << " announced. Otherwise the opponent will select\n";
cout << " their move. In this case the opponent is the computer.\n";
```

At step 3 we begin a loop that will end when there is a winner or when there is a tie.

```
bool isPlayerWinner = false; // set to true when there is a winner
bool isOpponentWinner = false; // set to true when there is a winner
bool isTie = false; // set to true when there is a tie

do
{
} while ((isPlayerWinner || isOpponentWinner || isTie));
```

At Step 3a, the player takes a move. He or she does so by selecting the location of where he or she would like to move.

```
bool isPlayerWinner = false; // set to true when the player wins
bool isOpponentWinner = false; // set to true when the opponent wins
bool isTie = false; // set to true when there is a tie
int playersMove = 0;
int opponentsMove = 0;
bool badMove = true; // Assume badMove is true. Let the
// program verify that in fact the move
// is a good one

int topLeftOccupied = 0; // is not zero when this cell is selected
int topCenterOccupied = 0; // is not zero when this cell is selected
int topRightOccupied = 0; // is not zero when this cell is selected
int centerLeftOccupied = 0; // is not zero when this cell is selected
int centerCenterOccupied = 0; // is not zero when this cell is selected
int centerRightOccupied = 0; // is not zero when this cell is selected
int bottomLeftOccupied = 0; // is not zero when this cell is selected
int bottomCenterOccupied = 0; // is not zero when this cell is selected
int bottomRightOccupied = 0; // is not zero when this cell is selected
do
{
  // Step 3a)
  cout << "Enter the number of the cell in which you would\n";
  cout << "like to move (0 if there is no place to move): ";

  // Step 3b)
  cin >> playersMove;

  // Make sure the number entered is between 1 and 9 and also make
  // sure the cell isn't taken

  while (true) // We loop until the player has entered an
  // acceptable move
  {
    if (playersMove < 0 || playersMove > 9) badMove = true;
    // Now check each of the cells to see if the player selected an
    // occupied cell

    // Step 3c)
    if (playersMove == 0)
    {
      isTie = true;
      continue;
    }

    if ((playersMove == 1) && topLeftOccupied != 0)
      badMove = true;
    if ((playersMove == 2) && topCenterOccupied != 0)
      badMove = true;
    if ((playersMove == 3) && topRightOccupied != 0)
      badMove = true;
    if ((playersMove == 4) && centerLeftOccupied != 0)
      badMove = true;
    if ((playersMove == 5) && centerCenterOccupied != 0)
      badMove = true;
    if ((playersMove == 6) && centerRightOccupied != 0)
      badMove = true;
    if ((playersMove == 7) && bottomLeftOccupied != 0)
      badMove = true;
    if ((playersMove == 8) && bottomCenterOccupied != 0)
      badMove = true;
    if ((playersMove == 9) && bottomRightOccupied != 0)
      badMove = true;

    // If the player made a bad move then we need to ask the player to
    // choose another move
    if (badMove)
    {
      cout << "The move you selected is invalid.\n";
      cout << "Please choose another cell in which to move.\n";
      cin >> playersMove;
      badMove = false;
      continue;
    }

    // Set the cell selected by the player as occupied by the player
    if (playersMove == 1) topLeftOccupied = 1;
    if (playersMove == 2) topCenterOccupied = 1;
    if (playersMove == 3) topRightOccupied = 1;
    if (playersMove == 4) centerLeftOccupied = 1;
    if (playersMove == 5) centerCenterOccupied = 1;
    if (playersMove == 6) centerRightOccupied = 1;
    if (playersMove == 7) bottomLeftOccupied = 1;
    if (playersMove == 8) bottomCenterOccupied = 1;
    if (playersMove == 9) bottomRightOccupied = 1;

    // See if the player is the winner of the game or if the game is
    // now a tie
    isPlayerWinner = false;
    isTie = false;

    // Look for a row of player occupied cells
  }
}
