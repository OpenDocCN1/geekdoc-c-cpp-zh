You can nest initializers as deep as necessary, too. For example:

```
int [] [] [] threeD = 
{ 
 { { 1, 2, 3}, { 4, 5, 6}, { 7, 8, 9 } }, 
 { {10, 11, 12}, {13, 14, 15}, {16, 17, 18} }, 
 { {19, 20, 21}, {22, 23, 24}, {25, 26, 27} } };
```

Here a three-dimensional array is initialized with the numbers 1 through 27.

You can also use multiple nested if statements to process an array with three or more dimensions. Here's another way to initialize a three-dimensional array with the numbers 1 to 27:

```
int [] [] [] threeD2 = new int [3] [3] [3];
int value = 1;
for (int i = 0; i < 3; i++)
 for (int j = 0; j < 3; j++)
  for (int k = 0; k < 3; k++)
   threeD2 [i] [j] [k] = value++;
```

# Working with a Fun but Complicated Example: A Chessboard

Okay, so much for the business examples. Here's an example that's more fun — assuming you think chess is fun. The program in Listing 2-2 uses a two-dimensional array to represent a chessboard. Its sole purpose is to figure out the possible moves for a knight (that's the horsey, for the non-chess players among us), given its starting position. The user is asked to enter a starting position (such as f1), and the program responds by displaying the possible squares. Then the program prints out a crude-but-recognizable representation of the board, with the knight's position indicated with an X and each possible move indicated with a question mark (?).

![](bbox=[0.15, 0.7, 0.25, 0.78])

In case you're not familiar with chess, it's played on a board that's 8 by 8 squares, with alternating light and dark squares. The normal way to identify each square is to use a letter and a number, where the letter represents the column (called a file) and the number represents the row (called a rank), as shown in Figure 2-1. The knight has an interesting movement pattern — He moves two squares in one direction and then makes a 90-degree turn and moves one square to the left or right. The possible moves for the knight, given a starting position of e4, are shaded dark. As you can see, this knight has eight possible moves: c3, c5, d6, f6, g5, g3, f2, and d2.