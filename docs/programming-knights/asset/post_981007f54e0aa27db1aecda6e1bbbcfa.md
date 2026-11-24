
that both users enter appropriate input. Your program should identify as soon as one of the players wins the game, print the appropriate message and end. If no user wins after the board is full, your program should print out that the outcome was a tie and end.

- 2) Add error checking to your program from question #1 so that if a user chooses an invalid square, your program states this and asks the user to re-enter their move. (Your program should continue to do this until the user enters a valid move.)

- 3) Write a program that creates a 5 x 5 game board and fills it with random integers between 0 and 4. When displayed, the user will only see underscores. The user starts at the top left corner of the board (row 0, column 0) and their goal is to get to the bottom right corner of the board (row 4, column 4). At each step, ask the user if they want to go up, down, left or right. Assume the user enters a valid move. On a typical move, the number on the square to which the user moves is the amount added to her score. If the user moves to a square storing a 4, the game ends and the user loses (with a score of 0). If the user moves to a square storing a 0, the game ends and the user's score is equal to however many points the user had acquired up until that point. Alternatively, if the user makes it all the way to (4,4) without the game ending, the user's score is however many points she acquired on the full journey, including the points earned for the last square. (Note: If this last square stores a 4, the user gets these points added to their score.)

- 4) Add error checking for the program from #3 so that if the user enters a direction that moves him off the board or to a square he's previously been to, the move is not allowed and the user is asked to re-enter. As an added bonus, when prompting the user to move, only present them with a list of valid moves out of the four possible moves.

- 5) The peg game involves starting with a triangular board with five rows of holes (1 hole on row one, 2 holes on row 2, etc.) with 14 of the 15 holes filled with pegs. You can jump one peg over another so long as it allows you to land in the empty square. The goal of the game is to finish with one peg left. The empty hole at the beginning of the game is the middle one, on row three. Here is how the initial game board looks:

```
P
P P
P x P
P P P P
P P P P P
```

In order to move, ask the user to enter a row and column of the peg to jump and the row and column of the end location of the jump. (Note: The rows should be numbered 1 to 5, and the valid columns on row R are 1, 2, ..., R.) Assume that the entered values are valid. You should remove the peg between the start and end locations of the jump and move the original peg from the start to end location. For example, at the beginning of the game, if we moved from row 5 column 4 to row 3 column 2, the resulting board would be:

```
P
P P
P P P
P P x P
P P P x P
```

- 6) Add error checking for the program from #5 so that if the user enters invalid information for a jump, they are reprompted to enter again. As an extra enhancement, have the user select which peg they want to jump, and then provide for them the possible locations to which he can jump.

- 7) Write a program that reads in two 3 x 3 matrices from a file and adds the matrices and prints the result out to the screen.

- 8) Write a program that reads in two 3 x 3 matrices from a file and multiplies the matrices and prints the result out to the screen.

- 9) Write a program that randomly generates 5 distinct spots on a 5 x 5 grid, fills those spots with the "*" character, fills the rest with the space character and prints out the grid to the screen. For clarity, print a space between squares on the same row.

- 10) Edit the program for #9 so that instead of putting space characters in all the spots without a bomb, marked by the asterisk character, a single character reflecting the number of adjacent bombs to that square, as is done in the game Minesweeper. For example, one possible board that could be printed is as follows:

```
* 3 * 2 1
2 * 3 * 1
1 2 3 2 1
0 1 * 1 0
0 1 1 1 0
```

## Writing Functions

### 13.1 Calling Functions: A Quick Review

### Common Functions

We already have a great deal of experience calling functions. Examples of some of the functions we have used are:

- printf
- scanf
- pow
- sqrt
- srand
- rand

### Information Needed to Call Functions

In order to call these functions, we need to know the function signature or prototype, as well as a description of the task the function performs. The function prototype includes the following information:

- 1) return type
- 2) name
- 3) formal parameter list

The prototype for the pow function (from the math library) is as follows:

```
double pow(double x, double y);
```

This information alone is enough for us to determine whether or not a call to the pow function is syntactically correct. Simply put, a syntactically correct call must use the correct name (pow) followed by parentheses. Inside the parentheses, two expressions must exist, separated by a comma, and both expressions must be of type double. These two expressions are known as actual parameters. Note that “double”, “x” and “y” do not need to be in either actual parameter. Finally, the function call must be located within a line of code where an expression of type double is permissible.

### Preconditions and Post-conditions

Of course, to evaluate whether or not a function call to pow has been used properly to solve a given problem, we must know the problem that the function solves and under which conditions it solves the problem. Those conditions are known as the “preconditions” that must be true at the time the function is called and the problems the function solves are known as the “post-conditions”. The precondition to the sqrt function, for example (prototype shown below) is that the formal parameter x must be greater than or equal to zero.

```
double sqrt(double x);
```

If a call is made to this function that provides an actual parameter that is non-negative, the function promises to return the square root of that actual parameter. This is the post-condition of the function.

An example previously shown that has function calls to both the pow and sqrt functions is the following line of code that determines the distance between two points on the Cartesian plane:

```
double dist = sqrt(pow(x1-x2,2)+pow(y1-y2,2));
```

The first function call to be evaluated is the first call to the pow function. Its two actual parameters are x1-x2 and 2, respectively. Both of these expressions are of type double. (x1 and x2 were defined as type double in the original example.)

In this particular example, the programmer has ensured that the pre-condition for the sqrt function will be met because all real numbers squared are non-negative. In other examples however, the programmer ought to check to make sure that the precondition will be met. Here is a second example utilizing the sqrt function that makes this check:

```
if (b*b - 4*a*c >= 0) {
    printf("The roots are %lf", (-b+sqrt(b*b-4*a*c))/(2*a));
    printf(" and %lf\n", (-b-sqrt(b*b-4*a*c))/(2*a));
}
else {
    printf("Sorry, your roots are complex.\n");
}
```

In this code segment, we assume that a, b and c are doubles that have already been assigned values. It's possible, however, that the expression b*b-4*a*c might have a negative value. Since this is the value for which we want to take the square root, we must be careful to do so only in situations where this quantity is non-negative. The if statement ensures this. The else clause allows us to gracefully deal with the situation when this condition isn't met.

### 13.2 Writing a Function

### Boss-Employee Analogy

A programmer's point of view when writing a function needs to be a bit different than when he calls a function. In calling a function, he doesn't care about how the
