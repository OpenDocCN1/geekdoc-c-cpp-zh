```
```
&& ($numVals[4] == 1)
&& ($numVals[5] == 1))
print "You have a straight!<br />\n";
$payoff = 10;
) // end if
```
```

```
```
if (($numVals[2] == 1)
&& ($numVals[3] == 1)
&& ($numVals[4] == 1)
&& ($numVals[5] == 1)
&& ($numVals[6] == 1)){
print "You have a straight!<br />\n";
$payoff = 10;
```
```

Notice how each if statement has a condition made of several subconditions joined by the && operator? The && operator is called a Boolean and operator. You can read it as and. The condition is evaluated to TRUE only if all the subconditions are true.

# Cashing Out

The last part of the evaluate() code does some basic housekeeping:

```
```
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

```
```
//store cash back to session:
$_SESSION["cash"] = $cash;
} // end evaluate
```
```

The first task is to retrieve the $cash variable from the session. I then subtract two dollars for the current bet, then add the payoff calculated earlier in this function. I report the new balance to the user and store the new cash balance back to the session so it will be available in the next round.