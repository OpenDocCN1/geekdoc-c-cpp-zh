```
else
    validInput = false;
} while (!validInput);
}
System.out.println("\nThank you for playing!");
}
```

The following paragraphs describe some of the key lines in this program:

+   - -> 10 Defines a boolean variable named keepPlaying that's initialized to true and changed to false when the user indicates that he or she has had enough of this silly game.
+   - -> 13-58 Begins the main while loop for the game. The loop continues as long as keepPlaying is true. This loop ends on line 58.
+   - -> 15 Defines a boolean variable named validInput that's used to indicate whether the user's input is valid. The same variable is used for both the entry of the user's guess and the Y or N string at the end of each round.
+   - -> 20 Picks a random number between 1 and 10. For more information on random numbers, refer to Book II, Chapter 3.
+   - -> 26-36 Begins the do-while loop that gets a valid guess from the user. This loop ends on line 36. The statements in this loop read the user's guess from the console and then test to make sure it is between 1 and 10. If so, validInput is set to true. Otherwise, validInput is set to false, an error message is displayed, and the loop repeats so that the user is forced to guess again. The loop continues as long as validInput is false.
+   - -> 39 The if statement compares the user's guess with the computer's number. A message is displayed to indicate whether the user guessed right or wrong.
+   - -> 46-57 Begins the do-while loop that asks whether the user wants to play again. This loop ends on line 57. The statements in this loop read a string from the user. If the user enters Y or y, validInput is set to true. (KeepPlaying is already true, so it is left alone.) If the user enters N or n, validInput is set to true, and keepPlaying is set to false. And if the user enters anything else, validInput is set to false. The loop continues as long as validInput is false.
+   - -> 59 This statement is executed after the program's main while loop finishes; it thanks the user for playing the game.