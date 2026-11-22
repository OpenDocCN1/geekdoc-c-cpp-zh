
```
$numVals[$theVal]++;
} // end if
} // end dieNum for loop
} // end theVal for loop
```

```
//print out results
// for ($i = 1; $i <= 6; $i++){
// print "$i: $numVals[$i]<br />\n";
// } // end for loop
```

To build the $numVals array, I stepped through each possible value (1 through 6) with a for loop. I used another for loop to look at each die and determine if it showed the appropriate value. (In other words, I checked for 1s the first time through the outer loop, then 2s, then 3s, and so on.) If I found the current value, I incremented $numVals[$theVal] appropriately.

Notice the lines at the end of this segment that are commented out. Moving on with the scorekeeping code if the $numVals array did not work as expected was moot, so I put in a quick test that tells me how many of each value the program found. This ensures my program works properly before I add functionality.

It's smart to periodically check your work and make sure that things are working as you expected. When I determined things were working correctly, I placed comments in front of each line to temporarily turn the debugging code off. Doing this removes the code, but it remains if something goes wrong and I need to look at the $numVals array again.

## Counting Pairs, Twos, Threes, Fours, and Fives

The $numVals array has most of the information I need, but it's not quite in the right format. The user earns cash for pairs and for three, four, and five of a kind.

To check for these conditions, I use some other variables and another loop to look at $numVals.

```
//count how many pairs, threes, fours, fives
$numPairs = 0;
$numThrees = 0;
$numFours = 0;
$numFives = 0;

for ($i = 1; $i <= 6; $i++){
switch ($numVals[$i]){
case 2:
$numPairs++;
break;
case 3:
    $numThrees++;
    break;
case 4:
    $numFours++;
    break;
case 5:
    $numFives++;
    break;
} // end switch
} // end for loop
```

First, I created variables to track pairs, and three-, four-, and five of a kind. I initialized all these variables to 0. I then stepped through the $numVals array to see how many of each value occurred. If, for example, the user rolled 1, 1, 5, 5, 5, $numVals[1] equals 2 and $numVals[5] equals 3.

After the switch statement executes, $numPairs equals 1 and $numThrees equals 1. All the other $num variables still contain 0. Creating these variables makes it easy to determine which scoring situations (if any) have occurred.

## Looking for Two Pairs

All the work setting up the scoring variables pays off, because it’s now very easy to determine when a scoring condition has occurred. I award the user $1 for two pairs (and nothing for one pair). If the value of $numPairs is 2, the user has gotten two pairs; the $payoff variable is given the value 1.

```
//check for two pairs
if ($numPairs == 2){
    print "You have two pairs!<br />\n";
    $payoff = 1;
} // end if
```

Of course, you’re welcome to change the payoffs. As it stands, this game is somewhat generous, but that makes it fun for the user (and sadly, it isn’t real money).

## Looking for Three of a Kind and a Full House

I combine the checks for three of a kind and full house (which is three of a kind and a pair). The code first checks for three of a kind by looking at $numThrees. If the user has three of a kind, it then checks for a pair. If both these conditions are true, it’s a full house and the user is rewarded appropriately. If there isn't a pair, the user gets a meager reward for the three of a kind.

```php
//check for three of a kind and full house
if ($numThrees == 1){
    if ($numPairs == 1){
        //three of a kind and a pair is a full house
        print "You have a full house!<br />\n";
        $payout = 5;
    } else {
        print "You have three of a kind!<br />\n";
        $payout = 2;
    } // end 'pair' if
} // end 'three' if
```

## Checking For Four of a Kind and Five of a Kind

Checking for four and five of a kind is trivial. Looking at the appropriate variables is the only necessity.

```php
//check for four of a kind
if ($numFours == 1){
    print "You have four of a kind!<br />\n";
    $payout = 5;
} // end if

//check for five of a kind
if ($numFives == 1){
    print "You got five of a kind!<br />\n";
    $payout = 10;
} // end if
```

## Checking For Straights

Straights are a little trickier, because two are possible. The player could have the values 1-5 or 2-6. To check these situations, I used two compound conditions. A compound condition is made of a number of ordinary conditions combined with special logical operators. Look at the straight-checking code to see an example:

```php
//check for straights
if (($numVals[1] == 1)
    && ($numVals[2] == 1)
    && ($numVals[3] == 1)
    && ($numVals[4] == 1)
    && ($numVals[5] == 1))
print "You have a straight!<br />\n";
$payoff = 10;
) // end if

if (($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)
&& ($numVals[6] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
}
```

Notice how each if statement has a condition made of several subconditions joined by the && operator? The && operator is called a Boolean and operator. You can read it as and. The condition is evaluated to TRUE only if all the subconditions are true.

## Cashing Out

The last part of the evaluate() code does some basic housekeeping:

```php
$cash = $_SESSION["cash"];
//print "Cash: $cash<br />\n";
//subtract some money for this roll
$cash -= 2;
print "You bet 2<br />\n";
print "Payoff is $payoff<br />\n";
$cash += $payoff;
print "Cash: $cash<br />\n";
print "</p> \n";
```

```
//store cash back to session:
$_SESSION["cash"] = $cash;
} // end evaluate
```

The first task is to retrieve the $cash variable from the session. I then subtract two dollars for the current bet, then add the payoff calculated earlier in this function. I report the new balance to the user and store the new cash balance back to the session so it will be available in the next round.

## SUMMARY

You are rounding out your basic training as a programmer, adding rudimentary looping behavior to your bag of tricks. Your programs can repeat based on conditions you establish. You know how to build `for` loops that work forwards, backwards, and by skipping values. You also know how to create `while` loops. You know the guidelines for creating a well-behaved loop and how to form arrays manually and with the `array()` directive. Stepping through all elements of an array using a loop is possible, and your program can keep track of persistent variables by storing them in form fields in your output pages, as well as using session variables. You put all these skills together to build an interesting game. In Chapter 5, you extend your ability to work with arrays and loops by building more powerful arrays and using specialized looping structures.

## CHALLENGES

- 1. Modify the Poker Dice game in some way. Add your own graphics or background, modify the payoffs, or add a new rule.
- 2. Write the classic "I'm thinking of a number" game. Have the computer randomly generate a number and let the user guess its value. Tell the user if he is too high, too low, or correct. When he guesses correctly, tell how many turns it took. No arrays are necessary, but you will need to have persistent data with hidden fields or session variables.
- 3. Write "I'm thinking of a number" in reverse. This time the user generates a random integer between 1 and 100, and the computer guesses the number. Let the user pick from "too high," "too low," or "correct" each turn. Your algorithm should be able to guess in seven turns or fewer.
- 4. Write a program that deals a random poker hand. Use one of the many free card image sets available on the web. Your program does not need to score the hand. It simply needs to deal out a hand of five random cards. Use an array to handle the deck.
- 5. Enhance the program in number four so it ranks the card hand. Your ranking mechanism will be similar to the one used in the Poker Dice game, but you have to consider suits as well.
