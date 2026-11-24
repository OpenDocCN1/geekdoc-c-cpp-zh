
```python
num_guesses = num_guesses + 1;
print("You won with", num_guesses, "guesses.")
main()
```

The key here is when we realize that the correct guess was made, we must set our flag done to True, to indicate that the loop is now done. This technique of using a Boolean variable to control a loop running is very common.

## Idea of a Simulation

Now that we can repeat statements many times and generate random numbers, we have the power to run basic simulations. One practical use of computers is that they can be used to simulate items from real life. A nice property of a simulation is that it can be done really quickly and often times is very cheap to do. Actually rolling dice a million times would take a great deal of time, and actually running a military training exercise may be costly in terms of equipment, for example. As you learn more programming tools, you'll be able to simulate more complicated behavior to find out answers to more questions. In this section we'll run a simple simulation from the game Monopoly™.

There are 40 squares on a Monopoly board and whenever a player rolls doubles, they get to go again. If they roll doubles three times in a row, they go to jail. There are a few more ways that affect movement, but these are more complicated to simulate. Let's say we wanted to know how many turns it would take on average to get around the board. We have the tools to simulate this. One simplification we'll make is that we'll stop a turn at three doubles in a row and we won't put the player in jail. We are making this simplification so that our code will be manageable. We will still get a reasonable result without having to add complicated code. Whenever writing simulations, we must make decisions about how accurately we want to carry out our simulations. If an extremely accurate answer is necessary, we must spend more time to make sure that the details of our simulation match reality. But, if we are running our simulation just to get a ballpark figure, as is the case in this simulation, certain simplifications are warranted. (It's relatively rare for us to roll three doubles in a row, so if our model is inaccurate in this one instance, it won't affect our overall results much. Technically, we'll roll three doubles in a row once every 216 rolls or so, which is less than 1% of the time.)

For our simulation, we want to run several trials, so we'll create an outside loop that loops through each trial. In a single trial we will accumulate rolls of the dice until the sum gets to 40. As we are running the trial, we will count each turn. After the first turn that exceeds a sum of 40 for all the dice rolls in that trial, we stop the trial and count the number of turns it took us to "get around the board." We add this to a variable and will use this sum to calculate our end average. Here is the program in full:

```python
# Arup Guha
# 7/6/2012
# Simulates how many turns it takes to go around a Monopoly board
# (without special squares...)
import random

def main():

    # Initialize necessary variables.
    i = 0
    NUMTRIALS = 100000
    numturns = 0

    # Run each trial
    while i < NUMTRIALS:

        # Set up one trip around the board.
        spot = 0
        turns = 0

        # Stop when we get around the board.
        while spot < 40:

            # Start this turn.
            turns = turns + 1

            # Make sure we don't go more than three times.
            doublecnt = 0
            doubles = True
            while doubles and doublecnt < 3:

                # Do this roll and update.
                roll1 = random.randint(1,6)
                roll2 = random.randint(1,6)
                roll = roll1 + roll2
                spot = spot + roll

                # Get out if we didn't get doubles.
                if roll1 != roll2:
                    doubles = False
                else:
                    doublecnt = doublecnt + 1

        # Update number of total turns.
        sumturns = sumturns + turns
        i = i + 1

    # Print out our final average.
    average = sumturns / NUMTRIALS
    print("Average is", average)

main()
```

Note: When we run this code, it takes several seconds to complete, since so much work is being done in the simulation. Also, it's important to note that python, due to its interpreted nature, runs slower than other languages. A comparable simulation in C takes less than a second.

Though this program is more complex than ones we've previously seen, if you take it apart line by line, there is nothing complicated in its logic. The key is to break down each subtask into logical steps and then convert those steps into code. In this program, we have three levels of loops. The outer most level takes care of multiple trials while the middle loop takes care of a single trial and the inner most loop takes care of a single turn, which can have multiple dice rolls, due to doubles. In regular Monopoly, when someone rolls doubles three times in a row, they go to square number 10, or jail. From there, they lose a turn and can start rolling again, if they pay $50. If we ignore the monetary consequence, we can simulate this relatively easily, by checking to see if doublecnt is 3, resetting spot to 10 in that case, and adding an extra one to turns.

A great way to improve your programming skills is to think about some event from real life and see if you can write a simulation for it. In this program, we found out that on average, it takes about 5.3 to 5.4 turns to circle the Monopoly board!

## 3.2 for loop

### Counting Loop

A while loop is a general purpose loop that can run either a specified number of times using a counting variable, or an unknown number of times, if it's controlled by some other condition. If the number of loop iterations is known, then a while loop is sometimes clunky, because the information needed to determine how many times it will run is located in three separate places in the code - where the counting variable is initialized, where the Boolean condition is checked, and where the counting variable is incremented.

The for loop provides a syntax where all of this information is provided within the same line, so that a programmer can easily see exactly how the loop will be controlled without scrolling all over the code.

The basic syntax of a for loop is as follows:

```
for <variable> in <range>:
    stmt1
    stmt2
    ...
    stmtn
```

A range can be specified in three different ways. The most simple way to specify a range is to provide a single number. For example, range(10) represents the set of integers [0, 1, 2, ..., 9]. In general, range(n) represents the set of integers [0, 1, 2, ..., n-1].

The way this loop works is as follows:

The variable is set to the first number specified in the range. Then, the statements stmt1 through stmtn are executed. Next, the variable is set to the second number in the range and the statements stmt1 through stmtn are executed again. The loop continues in this manner until the variable has been set to each number in the range, in order, and all the statements in the loop have been run each time. Here is the most simple loop:

```
for i in range(10):
    print("I love programming in Python!")
```

If we wanted a numbered list starting at 1, we could do the following:

```
for i in range(10):
    print((i+1), ". I love programming in Python!", sep="")
```

Now, we can express our sum program succinctly as follows:

```
def main():
    MAX_TERM = 100

    sum = 0
    for count in range(MAX_TERM):
        sum = sum + (count + 1)

    print("The total is ",sum,".", sep="")

main()
```

All the key logic is the same here as the while loop version, but the code is more succinct, since the counting information is represented all on the same line, more compactly.

Obviously, it is a bit limiting that so far we have been forced to start all of our loops at 0. But, we can specify ranges that don't start at 0 by adding a second parameter: For example, the expression range(a,b) represents the set of numbers {a, a+1, a+2, ..., b-1}. Thus, range(2, 6) represents the set of values {2, 3, 4, 5}. Notice that the first value is inclusive, meaning it's included in the range and the second value is exclusive, meaning it's not included in the range. While this seems strange, it's consistent with our intuitive notion that the number of values represented is b - a. In the given example, we have 6 - 2 = 4, and there are exactly 4 values in the set {2, 3, 4, 5}, but 5 values in the set {2, 3, 4, 5, 6}. Note that this specification is inconsistent with the specification of the random.randint method which allows both endpoints to be generated as random numbers. With this added flexibility in the range function, we can now write our sum program a bit more naturally, as follows:

```python
def main():
    MAX_TERM = 100
    sum = 0
    for count in range(1, MAX_TERM+1):
        sum = sum + count
    print("The total is ",sum,".", sep="")
main()
```

Finally, consider the situation where we want to add the odd integers from 1 to 99, inclusive. In our previous solution, we simply added 2 to our counting variable, each time through the loop. The range function allows us to specify integers that are equally spaced out as well with the addition of a third parameter. The function call range(a, b, c) specifies the numbers starting at a, with a step size of c, that are less than b. The step size simply specifies what to add to get to the next number. For example, range(12, 30, 4) represents the set {12, 16, 20, 24, 28} and range(30, 40, 2) represents the set {30, 32, 34, 36, 38}. Using this incarnation of the range function, we can very easily add the odd numbers less than 100:

```python
def main():
    MAX_TERM = 100
    sum = 0
    for count in range(1, MAX_TERM, 2):
        sum = sum + count
    print("The total is ",sum,".", sep="")
main()
```
