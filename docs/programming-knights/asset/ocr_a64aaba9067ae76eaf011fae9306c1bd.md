```
int secret, num_guesses = 0, guess=-1;

srand(time(0));

secret = 1 + rand()%MAX_VAL;

while (guess != secret) {
	printf("Enter your guess.(1 to %d)\\n", MAX_VAL);
	scanf("%d", &guess);

	if (guess == secret)
		printf("You win!\\n");
	else if (guess < secret)
		printf("Your guess is too low. Try again!\\n");
	else
		printf("Your guess is too high. Try again!\\n");

	num_guesses = num_guesses + 1;
}

printf("You won with %d guesses.\\n", num_guesses);
return 0;
}
```

This is the first example with an if statement inside of a loop. Since an if statement is a regular statement, it's perfectly fine to place in a loop. In this particular example, we are guaranteed to initially enter the loop because guess is set to -1, which is guaranteed not to equal the secret number, which is guaranteed to be between 1 and 100.

When we read in the first guess, we need to decide which message to output to the user. There are three possibilities, so we use a nested if to output the appropriate message. Finally, we use num_guesses as a counting variable through the loop. When the user enters the correct guess, "You win!" will be printed, the total number of guesses will be updated and when the Boolean expression is checked again, the loop will exit and the correct number of total guesses will be printed.

# Example: Guessing Game Rewritten using a flag-controlled loop

Yet another technique often used to control a loop is a flag controlled loop. Simply put, a flag is a variable that keeps track of whether or not to enter a loop. A common method for using a flag is to set it to 0 while the task is not done, to indicate that the