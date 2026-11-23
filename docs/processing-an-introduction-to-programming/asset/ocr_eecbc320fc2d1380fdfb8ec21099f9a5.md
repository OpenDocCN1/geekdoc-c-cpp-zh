However, now, not only the measure of the angle but also its type is displayed in the console:

```
angle: 135°
obtuse angle
```

Save and close the AngleTypes program.

# Logical Operations: AND (&&), OR (||)

Recall that a condition is an example of what is known as a Boolean expression in that it always evaluates to either true or false.

In Processing, we can combine Boolean expressions together into what are known as compound Boolean expressions. We can do this using two logical operators:

+   1) && The logical AND operator

+   2) || The logical OR operator

# Using Logical AND (&&) : Rolling Two Dice

Given two conditions, we can require both of them to be true by joining them together using the && operator, which represents a logical AND operation. As an example of the logical AND (&&) operation, let's modify our Roll program so that we can roll a pair of dice. Return to the Roll program. Select File > Save As and save this program as RollDouble.

![](bbox=[0.42, 0.49, 0.58, 0.55])

We'll start by renaming our roll variable to roll1 and updating the console output accordingly:

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

if ( roll1 == 6)
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

We'll use copy and paste to duplicate the first three lines of code. Next, we'll rename the roll1 variable in the duplicate lines of code to roll2 and update the console output accordingly so that our program is now the following: