![](bbox=[0.42, 0.08, 0.57, 0.16])

In the current version of our program, we have defined the while loop in terms of the condition under which we would like the performance of the statements in the loop's body to continue: specifically, we would like the repetition to continue as long as (while) the roll is not equal to 6.

```
int roll;
roll = int( random(1, 7) );
println("First roll: " + roll);

while (roll != 6)
{
  roll = int( random(1, 7) );
  println("Roll again: " + roll);
}

println("Game over.");
```

However, we might be more inclined to think of the loop as repeating until a 6 is rolled. If so, then we are thinking of the stop condition for the loop rather than of a condition for the loop to continue. Specifically, if we would like the loop to stop when a 6 is rolled, then the stop condition we have in mind is

![](bbox=[0.47, 0.57, 0.53, 0.6])

```
roll == 6
```

We can easily convert a stop condition into the kind of continue condition required by a while statement simply by putting the logical NOT (!) operator in front of the stop condition. For example,

![](bbox=[0.46, 0.75, 0.54, 0.8])

```
! (roll == 6)
```

If we use this expression as the condition in our while statement