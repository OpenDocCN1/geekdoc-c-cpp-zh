I used filter_has_var() to determine if the $guess variable is empty. This will be the case if it is the first time the user has come to the program. If $guess is empty, I print a welcoming greeting. If $guess is equal to $numPetals, the user has guessed correctly, so I print an appropriate congratulations. If neither of these conditions is true (which is most of the time), the function prints out a slightly more complex string indicating the user's last guess and the correct answer. This should give the user enough information to eventually solve the riddle.

The else if structure turns out to be the easiest option for handling the three possible conditions I want to check.

# The printDice() Function

After the program prints a greeting, it does the important business of generating the random dice. It's relatively easy to generate random dice, as you saw earlier in this chapter. However, I also wanted to be efficient and calculate the correct number of petals. To make the printDice() function more efficient, it calls some other custom functions.

```
function printDice(){
	global $numPetals;

	print "<h3>New Roll:</h3>\n";
	$numPetals = 0;

	$die1 = rand(1,6);
	$die2 = rand(1,6);
	$die3 = rand(1,6);
	$die4 = rand(1,6);
	$die5 = rand(1,6);

	print "<p>\n";
	showDie($die1);
	showDie($die2);
	showDie($die3);
	showDie($die4);
	showDie($die5);
	print "</p>\n";

	calcNumPetals($die1);
	calcNumPetals($die2);
	calcNumPetals($die3);
```