user enters 1 for once, the fee for the season is simply the seasonal total. If the customer requests two payments, each payment is half the seasonal fee plus a $5 service charge. If the user requests 20 separate payments, add a $3 service charge per week. Display the number of payments the customer must make, each payment amount, and the total for the season. Save the file as Lawn2.cs.

+   8. Write a console-based application that asks a user to enter an IQ score. If the score is a number less than 0 or greater than 200, issue an error message; otherwise, issue an “above average,” “average,” or “below average” message for scores over, at, or under 100, respectively. Save the file as IQ.cs.

+   9. a. You can create a random number that is at least min but less than max using the following statements:
+   ```
+   Random ranNumberGenerator = new Random();
+   int randomNumber;
+   randomNumber = ranNumberGenerator.Next(min, max);
+   ```
+   Write a console-based program that generates a random number between 1 and 10. (In other words, min is 1 and max is 11.) Ask a user to guess the random number, then display the random number and a message indicating whether the user’s guess was too high, too low, or correct. Save the file as GuessingGame.cs.

+   b. Create a GUI application that performs the same tasks as the program in Exercise 9a. Save the project as GuessingGameGUI.

+   10. a. In the game Rock Paper Scissors, two players simultaneously choose one of three options: rock, paper, or scissors. If both players choose the same option, then the result is a tie. However, if they choose differently, the winner is determined as follows:
+   * Rock beats scissors, because a rock can break a pair of scissors.
+   * Scissors beats paper, because scissors can cut paper.
+   * Paper beats rock, because a piece of paper can cover a rock.
+   
+   Create a console-based game in which the computer randomly chooses rock, paper, or scissors. Let the user enter a character, ‘r’, ‘p’, or ‘s’, each representing one of the three choices. Then, determine the winner. Save the application as RockPaperScissors.cs.