
Now, we go and check the Boolean expression and see that count is still less than or equal to MAX_TERMS (both are 100), so we enter the loop one last time. We add sum and count to get 5050 and then update count to be 101:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_83_0.png)

Now, when we check the Boolean expression, it's false. We exit the loop and print sum.

To better understand this example, add the line:

```
print("count =",count,"sum =", sum)
```

as the last line of the body of the loop and adjust MAX_TERM as necessary:

```
while count < MAX_TERM:
    sum = sum + count;
    count = count + 1;
    print("count =",count,"sum =", sum)
```

When programs aren't working properly, inserting simple print statements like this one can help uncover the problem. This process of finding mistakes is called debugging. Though inserting print statements isn't the ideal way to debug, it's the most simple way and recommended for beginners. More will be mentioned about debugging later. In this particular example, the print is to aid understanding, so that we can see what each variable is equal to at the end of each loop iteration.

Now, consider editing this program so it calculated the sum of the numbers 1, 3, 5, ..., 99. We just change MAX_TERM to 99 and change our loop as follows:

```
while count < MAX_TERM:
    sum = sum + count
    count = count + 2
```

The key difference here is that count no longer represents how many times the loop has run. Rather, count simply represents the next number to add.

Yet another approach edits the loop as follows:

```
while 2*count-1 < MAX_TERM:
    sum = sum + (2*count - 1)
    count = count + 1
```

In this approach, count keeps track of how many times the loop has run, but when we need to access the current term, we use an expression in terms of count (2*count - 1) that equals it.

As previously mentioned, programming problems can be solved in many different ways. It's important to get comfortable manipulating counting variables in loops as shown in these examples so that a programmer can solve different types of problems.

## Sentinel Controlled Loop

Each of the loops we've seen so far is a counting loop. Namely, a variable is used to keep track of how many times the loop has run, and the loop is terminated once it has run a particular number of times.

Now consider a slightly different problem: adding up a list of numbers until 0 is entered. In this problem, 0 is considered the sentinel value, since it represents the trigger for ending the loop. (The loop exits not because it's run a particular number of times, but because some value, known as the sentinel value, has been triggered.)

Just like the previous problem, we'll require the use of an accumulator variable, sum. We will also need to use a second variable to read in each number. Let's call this number. Now, we must read in each value into the variable number until this variable equals 0 (which means our loop runs so long as number doesn't equal 0). Let's take a look at the program:

```
def main():
    sum = 0
    number = int(input("Enter your list, ending with 0.\n"))
    while number != 0:
        sum = sum + number
        number = int(input(""))
    print("The sum of your numbers is ", sum, ".", sep="")
main()
```

Let's trace through the example where the user enters 7, 5, 14, and 0. After the very first input, the state of the variables is as follows:

| number | 7 |
| --- | --- |
| sum | 0 |

Since number isn't 0, the loop is entered. Adding the current values of sum and number yields 7, and we set sum to 7. Then, we read in the next number, 5:

| number | 5 |
| --- | --- |
| sum | 7 |

Once again, number isn't 0, so we enter the loop again. Adding sum and number yields 12, and we set sum to 12. Then we read in 14 to number:

| number | 14 |
| --- | --- |
| sum | 12 |

Since number isn't 0, the loop is entered again and sum and number are added to obtain 26, which is stored in sum and the next value read into number is 0:

| number | 0 |
| --- | --- |
| sum | 26 |

Now, when we check the Boolean condition, it is evaluated as false and the loop is exited. Then, the value of sum, 26, is printed.

## Guessing Game Example

A common game many young kids play is guessing a number from 1 to 100. After each guess, the person who chose the secret number tells the guesser whether their guess was too low or too high. The game continues until the guesser gets the number. The natural goal of the game is to minimize the number of guesses to get the number.

In this example, the "computer" will play the role of the person generating the secret number and user will be the guesser. We'll simply output the number of guesses it took to get the number.

Just like the previous example, since we don't know how many times the loop will run, we will check for a trigger condition to exit the loop. In particular, so long as the user's guess doesn't equal the secret number, our loop must continue.

A variable will be needed to store both the secret number and the user's guess. The rand function discussed in the previous chapter will be used to help generate the random number.

The basic strategy is as follows:

- 1) Generate a secret number
- 2) Set the number of guesses the user has made
- 3) Loop until the user's guess equals the secret number
  - a) Prompt the user for a guess
  - b) Read in a guess
  - c) Output an appropriate message
  - d) Update the guess counter
- 4) Output the number of moves the user took to guess the secret number.

Note: In an input prompt, since we need to provide a single string, we can use the str function that converts other types to a string to help us compose a single string via concatenation. This technique is used in the first line inside the while loop in the program below. Here's the program:

```
import random

def main():

    MAX_VAL = 100

    num_guesses = 0
    guess = -1

    secret = 1 + random.randint(1, MAX_VAL)

    while guess != secret:

        guess = int(input("Enter your guess.(1 to " +
                          str(MAX_VAL)+")\n"))

        if guess == secret:
            print("You win!")
        elif guess < secret:
            print("Your guess is too low. Try again!")
        else:
            print("Your guess is too high. Try again!")

        num_guesses = num_guesses + 1;

    print("You won with",num_guesses,"guesses.")

main()
```

This is the first example with an if statement inside of a loop. Since an if statement is a regular statement, it's perfectly fine to place in a loop. In this particular example, we are guaranteed to initially enter the loop because guess is set to -1, which is guaranteed not to equal the secret number, which is guaranteed to be in between 1 and 100.

When we read in the first guess, we need to decide which message to output to the user. There are three possibilities, so we use an if with multiple branches to output the appropriate message. Finally, we use num_guesses as a counting variable through the loop. When the user enters the correct guess, "You win!" will be printed, the total number of guesses will be updated and when the Boolean expression is checked again, the loop will exit and the correct number of total guesses will be printed.

## Example: Guessing Game Rewritten using a flag-controlled loop

Yet another technique often used to control a loop is a flag controlled loop. Simply put, a flag is a variable that keeps track of whether or not to enter a loop. A common method for using a flag is to set it to False while the task is not done, to indicate that the loop should continue and then set it to True when the task is done. This general technique can be used in many settings.

Here is the guessing game rewritten to use a flag to control the loop. A couple other changes have been made to streamline this version:

```
import random

def main():
    MAX_VAL = 100

    num_guesses = 0
    guess = -1
    done = False

    secret = 1 + random.randint(1, MAX_VAL)

    while not done:
        guess = int(input("Enter your guess (1 to " +
                          str(MAX_VAL) + ")\n"))
        if guess == secret:
            done = True
        elif guess < secret:
            print("Your guess is too low. Try again!")
        else:
            print("Your guess is too high. Try again!")
```
