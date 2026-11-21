the result in a vector. Create the original numbers using the `randi` function. Hint: add two numbers on paper first and pay attention to what you do!

46. Write a “Guess My Number Game” program. The program generates a random integer in a specified range and the user (the player) has to guess the number. The program allows the user to play as many times as he/she would like; at the conclusion of each game, the program asks whether the player wants to play again.

The basic algorithm is as follows.

+   1. The program starts by printing instructions on the screen.

+   2. For every game:

+   - the program generates a new random integer in the range from MIN to MAX. Treat MIN and MAX like constants; start by initializing them to 1 and 100
+   - loop to prompt the player for a guess until the player correctly guesses the integer
+   - for each guess, the program prints whether the player’s guess was too low, too high, or correct.

At the conclusion (when the integer has been guessed):

+   - print the total number of guesses for that game
+   - print a message regarding how well the player did in that game (e.g., the player took way too long to guess the number, the player was awesome, etc.); to do this, you will have to decide on ranges for your messages and give a rationale for your decision in a comment in the program.

+   3. After all games have been played, print a summary showing the average number of guesses.

47. A CD changer allows you to load more than one CD. Many of these have random buttons, which allow you to play random tracks from a specified CD or play random tracks from random CDs. You are to simulate a play list from such a CD changer using the `randi` function. The CD changer that we are going to simulate can load three different CDs. You are to assume that three CDs have been loaded. To begin with, the program should “decide” how many tracks there are on each of the three CDs by generating random integers in the range from MIN to MAX. You decide on the values of MIN and MAX. (Look at some CD. How many tracks do they have? What’s a reasonable range?). The program will print the number of tracks on each CD. Next, the program will ask the user for his or her favorite track; the user must specify which track and which CD it’s on. Next, the program will generate a “playlist” of the N random tracks that it will play, where N is an integer. For each of the N songs, the program will first randomly pick one of the three CDs and then randomly pick one of the tracks from that CD. Finally, the program will print whether the user’s favorite track was played or not. The output from the program will look something like this depending on the random integers generated and the user’s input: