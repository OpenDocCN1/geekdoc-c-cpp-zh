```
calcNumPetals($die4);
calcNumPetals($die5);
} // end printDice
```

The printDice() function is very concerned with the $numPetals variable, but doesn't need access to $guess. It requests access to $numPetals from the main program. After printing out the "New Roll" message, it resets $numPetals to 0. The value of $numPetals is recalculated each time the dice are rolled.

I got new dice values by calling the rand(1, 6) function six times. I stored each result in a different variable, named $die1 to $die6. To print out an appropriate graphic for each die, I called the showDie() function. I then called the calcNumPetals() function once for each die.

# The showDie() Function

The showDie() function is used to simplify repetitive code. It accepts a die value as a parameter and generates the appropriate HTML code for drawing a die with the corresponding number of dots.

```
function showDie($value){
print <<<HERE
<img src = "die$value.jpg"
height = "100"
width = "100"
alt = "die: $value" />
HERE;
} // end showDie
```

![](bbox=[0.1, 0.71, 0.22, 0.77])

One advantage of using functions for repetitive HTML code is the ease with which you can modify large sections of code. For example, if you wish to change image sizes, change the img tag in this one function. All six die images are changed at once!

# The calcNumPetals Function

The printDice() function also calls calcNumPetals() once for each die. This function receives a die value as a parameter. It also references the $numPetals global variable. The function uses a switch statement to determine how much to add to $numPetals based on the current die's value.