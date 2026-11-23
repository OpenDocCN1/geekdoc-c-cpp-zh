```
{
    println("You won!");
}
```

As a result, this statement block will now be performed *every time* the program is run, even when the roll is *not greater than 3*. For example,

```
Roll: 1
You won!
```

Thus, we need to be careful to avoid adding a semicolon at the end of the first line of an if statement. (Even experienced programmers occasionally make this mistake.) When you do, you will probably find that it is easy to keep *overlooking* this mistake as you try to figure out why your program is not producing the correct results. So, here's a good habit to adopt: whenever an if statement is not operating correctly, always check to see if you have accidentally added a semicolon to the end of the first line.

Check again to make sure that there is no semicolon at the end of the first line of your if statement in our current program. Then, save the Roll program. We will continue working with this program in the next section.

# Checking Equality: int Values

Now, suppose that we wish to change our game so that we win only if we roll a 6. In order to achieve this result, we need to change our if statement's condition to

```
if (roll == 6)
```

After making this change, our program is now

```
int roll;
roll = int( random(1, 7) );
println("Roll: " + roll);

if (roll == 6)
{
    println("You won!");
}
```

As a result, the condition in our if statement will now be true only if the value of roll is 6. Otherwise, the condition will be false.

![](bbox=[0.256, 0.823, 0.746, 0.913])