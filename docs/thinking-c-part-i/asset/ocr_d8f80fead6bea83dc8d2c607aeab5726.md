not accounted for. The first of these is that we never display the Tic-Tac-Toe board as it develops. This would be extremely useful. And of course at the end of the game we did not say anything about who won or if the game was a tie. An important detail to say the least.

Let's now consider how this program works. We have written the program as one large block of code. Later on we will see how to break code like this into smaller pieces, but for now it is a good lesson to work with such a large block of code.

At the beginning of this code the program will display some text that explains how this game works. This is simply a display of some text that occurs as a result of a series of couts. After the couts is where the fun begins. The first thing that we do is to declare and initialize some variables. We will make a table of these variables so that we can keep track of the values of the variables.

| isPlayerWinner | isOpponentWinner | isTie | playersMove | opponentsMove | badMove |
|---|---|---|---|---|---|
| false | false | false | 0 | 0 | true |

In addition to these variables we have variables to keep track if a cell is occupied and what it is occupied by. There are nine such variables in all. The cells are labeled first from the top leftmost cell down to the bottom rightmost cell.

| topLeftOccupied | topCenterOccupied | topRightOccupied |
|---|---|---|
| 0 | 0 | 0 |

| centerLeftOccupied | centerCenterOccupied | centerRightOccupied |
|---|---|---|
| 0 | 0 | 0 |

| bottomLeftOccupied | bottomCenterOccupied | bottomRightOccupied |
|---|---|---|
| 0 | 0 | 0 |

There variables are defined to specifically keep track of whether or not a cell is occupied and what it is occupied by. If the cell is unoccupied, its value is 0. If the cell is a player's cell (occupied by an X) then the cell will be assigned a value of 1. Finally if the cell is an opponents cell (occupied by an O) then the cell will be assigned a -1. Given these values, how would you set the variables for the following TicTacToe board?