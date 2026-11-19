The total asset of bank 3 is (75 + 125), which is under 201. So bank 3 is unsafe. After bank 3 becomes unsafe, the total asset of bank 1 becomes 125 + 40. So bank 1 is also unsafe. The output of the program should be

Unsafe banks are 3 1

(Hint: Use a two-dimensional array borrowers to represent loans. loan[i][j] indicates the loan that bank i loans to bank j. Once bank j becomes unsafe, loan[i][j] should be set to 0.)

# ***8.20 (TicTacToe game) In a game of TicTacToe, two players take turns marking an available cell in a 3 x 3 grid with their respective tokens (either X or O). When a player has placed three tokens in a horizontal, vertical, or diagonal row on the grid, the game is over and that player has won. A draw (no winner) occurs when all the cells on the grid have been filled with tokens and neither player has achieved a win. Create a program for playing TicTacToe. The program prompts the first player to enter an X token, and then prompts the second player to enter an O token. Whenever a token is entered, the program redispays the board on the console and determines the status of the game (win, draw, or unfinished). Here is a sample run:

```
-------------
| | | |
-------------
| | | |
-------------
| | | |
-------------
Enter a row (0, 1, or 2) for player X: 1
Enter a column (0, 1, or 2) for player X: 1
-------------
| | | |
| | X | |
| | | |
-------------
Enter a row (0, 1, or 2) for player O: 1
Enter a column (0, 1, or 2) for player O: 2
-------------
| | | |
| | X | O |
| | | |
-------------
Enter a row (0, 1, or 2) for player X:
...
-------------
| X | | |
| O | X | O |
| | | X |
-------------
X player won
```