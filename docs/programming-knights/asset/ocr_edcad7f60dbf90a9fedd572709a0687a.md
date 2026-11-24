```
# Print out the winner.
if score1 > score2:
    print("Player 1, you win!")
else:
    print("Player 2, you win!")

# Returns the sum of rolling two dice labeled 1 to numSides.
def rollPairDice(numSides):
    return random.randint(1,numSides) + random.randint(1,numSides)

main()
```

In this example, we can see the mechanics of functions working. After the second line of code in main, the picture of memory in main is as follows, assuming that the user enters 20 for the number of sides on a die:

![](bbox=[0.51, 0.36, 0.68, 0.45])

Now, consider what occurs when we make the following function call:

```
score1 = rollPairDice(sides)
```

Before the rollPairDice function runs, the first task is assigning each parameter to the appropriate value. Each function gets its own memory for each time it runs. Thus, our picture for the function is as follows:

![](bbox=[0.51, 0.6, 0.7, 0.68])

Essentially, what has happened is that the value of sides in main (20), has been copied into the box for numSides in the function rollPairDice. From here, we run the function, which itself calls the randint function, which will return a random integer in between 1 and 20, inclusive. This function gets called a second time and the second random integer returned is added to the first, and then this sum is returned to main and stored in score1.

This whole process is repeated again. For our purposes, we call the rollPairDice function a second time with the same parameter (sides), but there's no reason why we couldn't call it with a different parameter.