should be numbered 1 to 5, and the valid columns on row R are 1, 2, ..., R.) Assume that the entered values are valid. You should remove the peg in between the start and end locations of the jump and move the original peg from the start to end location. For example, at the beginning of the game, if we moved from row 5 column 4 to row 3 column 2, the resulting board would be:

```
P
P P
P P P
F P x P
P P P x P
```

+   6) Add error checking for the program from #5 so that if the user enters invalid information for a jump, they are reprompted to enter again. As an extra enhancement, have the user select which peg they want to jump, and then provide for them the possible locations to which he can jump.

+   7) Write a program that reads in two 3 x 3 matrices from a file and adds the matrices and prints the result out to the screen.

+   8) Write a program that reads in two 3 x 3 matrices from a file and multiplies the matrices and prints the result out to the screen.

+   9) Write a program that randomly generates 5 distinct spots on a 5 x 5 grid, fills those spots with the "*" character, fills the rest with the space character and prints out the grid to the screen. For clarity, print a space between squares on the same row.

+   10) Edit the program for #9 so that instead of putting space characters in all the spots without a bomb, marked by the asterick character, a single character reflecting the number of adjacent bombs to that square, as is done in the game Minesweeper. For example, one possible board that could be printed is as follows:

```
* 3 * 2 1
2 * 3 * 1
1 2 3 2 1
0 1 * 1 0
0 1 1 1 0
```