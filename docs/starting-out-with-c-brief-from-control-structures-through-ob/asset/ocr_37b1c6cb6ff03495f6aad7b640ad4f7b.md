The program should allow the user to enter each student's name and his or her four test scores. It should then calculate and display each student's average test score and a letter grade based on the average.

Input Validation: Do not accept test scores less than 0 or greater than 100.

# 14. Grade Book Modification

Modify the grade book application in Programming Challenge 13 so it drops each student's lowest score when determining the test score averages and letter grades.

# 15. Lottery Application

Write a program that simulates a lottery. The program should have an array of five integers named lottery, and should generate a random number in the range of 0 through 9 for each element in the array. The user should enter five digits which should be stored in an integer array named user. The program is to compare the corresponding elements in the two arrays and keep a count of the digits that match. For example, the following shows the lottery array and the user array with sample numbers stored in each. There are two matching digits (elements 2 and 4).

lottery array:

| 7 | 4 | 9 | 1 | 3 |

user array:

| 4 | 2 | 9 | 7 | 3 |

The program should display the random numbers stored in the lottery array and the number of matching digits. If all of the digits match, display a message proclaiming the user as a grand prize winner.

# 16. vector Modification

Modify the National Commerce Bank case study presented in Program 7-21 so pin1, pin2, and pin3 are vectors instead of arrays. You must also modify the testPIN function to accept a vector instead of an array.

# 17. Tic-Tac-Toe Game

Write a program that allows two players to play a game of tic-tac-toe. Use a two-dimensional char array with three rows and three columns as the game board. Each element of the array should be initialized with an asterisk (*). The program should run a loop that

+   - Displays the contents of the board array
+   - Allows player 1 to select a location on the board for an X. The program should ask the user to enter the row and column number.
+   - Allows player 2 to select a location on the board for an O. The program should ask the user to enter the row and column number.
+   - Determines whether a player has won, or a tie has occurred. If a player has won, the program should declare that player the winner and end. If a tie has occurred, the program should say so and end.